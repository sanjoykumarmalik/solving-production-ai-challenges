# Chapter 74. The Surge Cost Four Times the Forecast

> **Context in brief.** The **F7 Cost Metering and Attribution** service in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) records the cost of every model call, tool call, compute second and human review, and attributes it to cases, tenants and priorities. Part VIII's final chapter follows the carrier-outage surge to the bill. Cost per successful resolution, one of the book's three tracked measures, spiked during the surge far beyond the forecast. This chapter explains where the multiple comes from, sets cost guardrails that hold under load, and decides which work to defer when cost and capacity are both under pressure.

---

## 74.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The finance team's forecast for the outage assumed that cost would scale with volume: ten times the cases, ten times the cost, the same cost per case. After the event, F7 showed that cost per successful resolution for the surge window was about four times the baseline figure. The model provider's invoice was higher than the arrivals justified; reviewer overtime was higher than the approval count justified; and a line for "remediation", refunds issued instead of rebookings, duplicate bookings cancelled and expired offers re-proposed, had appeared at a scale nobody had planned. At the same time, fewer cases than expected had been resolved correctly, so the cost was spread over a smaller denominator.

| Item | Detail |
| :--- | :--- |
| Symptom | Cost per successful resolution spiked during the surge. |
| Expected behavior | Cost per successful resolution stays within an agreed band under load; retries, waste, review and remediation are attributed; guardrails trigger deferral or cheaper paths before the band is breached. |
| Observed behavior | Cost forecast by volume only; waste invisible until the invoice; no guardrails. |
| Business exposure | Unbudgeted spend; leadership loses confidence in the platform's economics. |
| Urgency | Medium during the event, high in the review after it. |
| Accountable decision-maker | Chief financial officer's delegate for technology spend, with the head of platform engineering. |
| Recommended first action | Attribute surge cost by component and cause; set a cost-per-resolution band with live guardrails. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F7 Cost Metering and Attribution; X6; X9; X10; F6 (remediation links). |

---

## 74.2 Diagnosis

### 74.2.1 The Measure

[Chapter 1](001-enterprise-agent-fleet-platform.md) defines cost per successful resolution as (model + tool + compute + human review + remediation cost) ÷ correct resolutions, with prices expressed as symbols, for example *p*ᵢₙ and *p*ₒᵤₜ per million input and output tokens, unless a chapter cites a current published price. The definition matters: a surge raises the numerator through waste and lowers the denominator through failures, and both move cost per resolution in the same direction.

### 74.2.2 Where a Fourfold Increase Comes From

*Calculated expectation, illustrative. Costs are in normalized units where baseline cost per correct resolution is 2.0, split by component as an additional assumption. The multipliers draw on earlier chapters: stacked retries ([Chapter 67](067-retries-doubled-carrier-load.md)), polling waits ([Chapter 63](063-fifty-thousand-workflows-waiting.md)), overtime and wasted reviews (Chapters [66](066-queue-growing-backlog-or-spiral.md) and [72](072-approval-queue-eight-hundred.md)), remedy switches and duplicate bookings (Chapters [28](028-timeout-after-booking-retry.md) and [69](069-alternate-carrier-sixty-per-minute.md)). Each multiplier is an assumption for illustration.*

| Component | Baseline units | Surge driver (illustrative) | Surge units |
| :--- | :--- | :--- | :--- |
| Model | 1.00 | Retry factor up from 1.1 to 2.0 (× 1.82) plus polling calls (+1.20) | 3.02 |
| Tools | 0.20 | Retries double tool calls | 0.40 |
| Compute | 0.10 | Blocked slots and scaling | 0.30 |
| Human review | 0.60 | Overtime premium (× 1.5) plus wasted reviews of expired offers (+0.60) | 1.50 |
| Remediation | 0.10 | Refunds instead of rebookings, duplicate bookings, rework | 1.00 |
| **Cost per case** | **2.00** | | **6.22** |
| Correct resolutions per case | 1.00 | Failures and wrong outcomes | 0.78 |
| **Cost per correct resolution** | **2.00** | | **7.97, about 4.0×** |

No single component explains the multiple. Model waste contributes most, review and remediation together nearly as much, and the smaller denominator multiplies everything. Every driver in the table is a defect addressed in an earlier chapter of Part VIII.

```mermaid
flowchart LR
    B["Baseline: 2.0 units<br/>per correct resolution"] --> M["Model waste<br/>retries, polling: +2.0"]
    M --> R["Review overtime<br/>and waste: +0.9"]
    R --> X["Remediation: +0.9"]
    X --> O["Tools and compute: +0.4"]
    O --> D["Fewer correct resolutions<br/>(÷ 0.78): +1.75"]
    D --> S["Surge: about 8.0 units<br/>about 4×"]
```

**Figure 74.1 Building the fourfold increase.** Each step corresponds to a failure mode covered earlier in Part VIII.

### 74.2.3 Competing Explanations

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Volume only** | Cost scaled with cases. | Cost per case flat. | F7. |
| **Waste** | Calls and reviews that produced nothing. | Retry share, polling calls, wasted reviews. | F7 tagged by cause. |
| **Price changes** | Different tier or overage rates during surge. | Unit prices on invoice vs. contract. | Procurement. |
| **Remediation** | Wrong or duplicate actions reversed. | Remediation linked to decisions. | F6; S6. |
| **Lower success** | Denominator fell. | Correct resolutions per case. | Reconciliation ([Chapter 1](001-enterprise-agent-fleet-platform.md) measures). |

### 74.2.4 Evidence Query

```sql
-- Cost per correct resolution by component and cause, surge vs. baseline
SELECT w.window, f.component, f.cause,          -- cause: first_attempt, retry, poll, wasted_review, remediation
       sum(f.cost_units) AS cost_units
FROM f7_cost_events f
JOIN windows w ON f.ts BETWEEN w.start AND w.end   -- 'baseline', 'surge'
GROUP BY 1, 2, 3;

SELECT w.window, count(*) FILTER (WHERE r.correct) AS correct_resolutions
FROM reconciled_resolutions r
JOIN windows w ON r.resolved_at BETWEEN w.start AND w.end
GROUP BY 1;
```

### 74.2.5 Why Volume-Based Forecasts Miss

A forecast that multiplies baseline cost per case by surge volume assumes that each case behaves the same way under load as it does on a quiet day. Part VIII has shown repeatedly that it does not. Under load, cases wait longer, and waiting creates work: polls, expired offers, stale context, re-contacts. Dependencies fail more often, and failures create work: retries, fallbacks, remediation. Humans are stretched, and stretched humans cost more per hour and make more errors. None of these effects appears in baseline data, because at baseline the queues are short and the dependencies healthy. The cost forecast therefore has to come from the same place as the capacity forecast, a model of the case path under load, calibrated by a load test in which waste rates are measured rather than assumed to be zero.

---

## 74.3 Prescriptive Solution

### 74.3.1 Immediate Steps

1. Attribute the surge's cost by component and cause, and share the table above with real figures.
2. Link remediation costs to the decisions that caused them (F6).
3. Agree a band for cost per correct resolution under load, for example no more than 1.5 times baseline.

### 74.3.2 Durable Fix: Cost Guardrails Under Load

**1. Attribute every cost to case, tenant, priority and cause.** F7 tags each model call, tool call and review with the case, and with whether it was a first attempt, a retry, a poll or a wasted review. Remediation actions carry the decision record they reverse.

**2. Measure live, not only on the invoice.** F7 publishes cost per correct resolution in near real time during an event, using counted tokens ([Chapter 65](065-token-rate-limit-twenty-percent.md)) and contract prices.

**3. Set guardrails per priority.** Each priority has a band. When the rolling cost per resolution for a class exceeds its band, a predefined action follows.

| Priority | Band (illustrative, × baseline) | Action when exceeded |
| :--- | :--- | :--- |
| P1 | 2.0 | Investigate waste; no deferral |
| P2 | 1.5 | Route eligible steps to smaller models ([Chapter 23](023-routing-hard-case-cheap-model.md)); tighten retry budget |
| P3 | 1.2 | Defer to post-surge ([Chapter 68](068-accept-everything-or-shed-load.md)) |

**4. Remove waste first.** Retry budgets ([Chapter 67](067-retries-doubled-carrier-load.md)), event-driven waits ([Chapter 63](063-fifty-thousand-workflows-waiting.md)), offer refresh before review ([Chapter 66](066-queue-growing-backlog-or-spiral.md)), quota scheduling ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)) and idempotency ([Chapter 28](028-timeout-after-booking-retry.md)) remove most of the multiple in 74.2.2 without any trade-off against service.

**5. Decide which work to defer.** Deferral reduces cost during the surge only if deferred work is cheaper later: it is, when the surge's costs are driven by contention (overtime, retries, throttling) rather than by the work itself.

**6. Forecast cost with the capacity model.** The [Chapter 61](061-will-platform-survive-surge.md) model gains a cost layer: per-case cost by stage under the forecast, including expected waste rates measured in load tests.

```mermaid
flowchart TD
    E["Every call, review, action"] --> T["F7 tags: case, tenant,<br/>priority, cause"]
    T --> L["Live cost per correct<br/>resolution by priority"]
    L --> G{"Within band?"}
    G -->|Yes| OK["Continue"]
    G -->|"No, P3"| DF["Defer P3 (Ch 68)"]
    G -->|"No, P2"| SM["Smaller model for eligible steps;<br/>tighter retry budget"]
    G -->|"No, P1"| INV["Investigate waste;<br/>no deferral"]
```

**Figure 74.2 Cost guardrails by priority.**

### 74.3.3 The Same Surge With Waste Removed

*Calculated expectation, illustrative, in the same normalized units, assuming the fixes from Chapters [63](063-fifty-thousand-workflows-waiting.md), [66](066-queue-growing-backlog-or-spiral.md), [67](067-retries-doubled-carrier-load.md), [69](069-alternate-carrier-sixty-per-minute.md) and [72](072-approval-queue-eight-hundred.md) remove polling and wasted reviews, return the retry factor to 1.1, keep the overtime premium for call-in reviewers, reduce remediation to twice baseline, and raise correct resolutions to 0.97 per case.*

| Component | Surge units after fixes |
| :--- | :--- |
| Model | 1.00 |
| Tools | 0.22 |
| Compute | 0.12 |
| Human review | 0.90 (overtime premium retained) |
| Remediation | 0.20 |
| Cost per case | 2.44 |
| Cost per correct resolution (÷ 0.97) | About 2.52, about 1.26× baseline |

The remaining premium is mostly overtime for reviewers, which is a deliberate choice to protect deadlines ([Chapter 72](072-approval-queue-eight-hundred.md)). The temporary authority policy reduces it further by reducing approvals.

### 74.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Live cost guardrails | Actions triggered by cost during an incident | Bands set in advance; P1 never deferred for cost |
| Smaller models for P2 steps | Possible quality loss | Only for steps evaluated as adequate |
| Deferral | Customer wait | Deadlines absorb it; messages |
| Attribution detail | Telemetry cost | Tags on existing events; no extra calls |

### 74.3.5 Residual Risk

- Live cost estimates differ from invoices (discounts, rounding, overage terms); reconciliation after each event closes the gap.
- Remediation costs can arrive weeks later (chargebacks, reorders); attribution must allow late linkage.
- Cost guardrails could conflict with fairness or deadline objectives; P1 and contractual objectives take precedence.

### 74.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Reserved capacity paid regardless of use | Marginal model cost near zero during surge; guardrails focus on review and remediation. |
| Contract with surge pricing | Include surge prices in the cost model and bands. |
| Cost not material relative to service | Bands wider; attribution still needed for waste. |

### 74.3.7 The Decision Leadership Must Make

1. **Adopt cost per correct resolution** as the cost measure, with bands per priority under load.
2. **Approve guardrail actions** in advance, with P1 protected.
3. **Require cost forecasts from the capacity model**, including measured waste rates.

---

## 74.4 Engineering Execution

### 74.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Cause tags on cost events (first attempt, retry, poll, wasted review) | Telemetry team; gateway teams |
| 2 | Remediation linked to decision records | Platform team; finance operations |
| 3 | Live cost per correct resolution by priority | F7 team |
| 4 | Guardrail actions wired to X1, X6, X9 | Platform team |
| 5 | Cost layer in the capacity model | Platform analyst; finance |
| 6 | Post-event reconciliation with invoices | Finance operations |

### 74.4.2 Cost Event Schema

```json
{
  "ts": "2026-12-10T14:32:07Z",
  "case_id": "case-…",
  "tenant": "tenant-a",
  "priority": "P2",
  "component": "model",
  "cause": "retry",
  "units": {"input_tokens_counted": 1800, "output_tokens": 410},
  "price_ref": "contract-2026-model-a",
  "cost": {"symbolic": "1800*p_in/1e6 + 410*p_out/1e6"},
  "decision_ref": null
}
```

Field values are illustrative.

### 74.4.3 Guardrail Evaluation

```python
"""F7: rolling cost per correct resolution by priority, with guardrail actions."""


def rolling_cost_per_resolution(events, resolutions, priority, window_min):
    cost = sum(e["cost_value"] for e in events if e["priority"] == priority and e["age_min"] <= window_min)
    good = sum(1 for r in resolutions if r["priority"] == priority and r["correct"] and r["age_min"] <= window_min)
    return cost / good if good else float("inf")


def evaluate(bands, baseline, events, resolutions, act, window_min=30):
    for priority, band in bands.items():
        value = rolling_cost_per_resolution(events, resolutions, priority, window_min)
        if value > band * baseline[priority]:
            act(priority, value)
```

The `act` function triggers the predefined action for the priority, records it, and notifies the incident channel.

### 74.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Cause tags | Required on all cost events before next surge season |
| Guardrails | Shadow mode for one event (report only), then active |
| Reconciliation | Within two weeks of each event |
| Bands | Reviewed after each event |

### 74.4.5 Runbook: Cost Guardrail Triggered

1. Read the cost breakdown by cause for the priority that breached.
2. If waste (retry, poll, wasted review) dominates, fix the source first (Chapters [63](063-fifty-thousand-workflows-waiting.md), [66](066-queue-growing-backlog-or-spiral.md), [67](067-retries-doubled-carrier-load.md)).
3. If P3 breached and waste is not the cause, confirm deferral activated.
4. If P2 breached, confirm smaller-model routing for eligible steps and tightened retry budget.
5. If P1 breached, investigate; do not defer.
6. Record the action and its effect for the post-event review.


### 74.4.6 Post-Event Cost Review

Each surge ends with a cost review that uses the same structure as 74.2.2, with measured figures.

| Section | Content |
| :--- | :--- |
| Forecast vs. actual | Cost per correct resolution forecast by the capacity model and measured by F7 |
| Decomposition | Component and cause table, baseline vs. surge |
| Waste | Retry, poll, wasted review, remediation, each with the chapter whose control should have prevented it |
| Guardrail activations | When, which priority, what action, effect |
| Denominator | Correct resolutions per case and the main causes of incorrect ones |
| Actions | Fixes with owners, and changes to bands or the cost layer |

---

## 74.5 Verification

### 74.5.1 Reproducible Test

1. During the surge load test, compute cost per correct resolution by priority from F7 with contract prices.
2. Inject waste (stacked retries, polling) and confirm guardrails trigger the configured actions.
3. Compare the test's cost figures with the capacity model's cost layer.

### 74.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Cost per correct resolution during load test | Within the agreed band per priority |
| Attribution | Retries, polls, review, and remediation attributed for at least 99% of cost |
| Guardrail actions | Trigger correctly in injected-waste test |
| Live vs. invoice reconciliation | Within agreed tolerance |

### 74.5.3 Sign-Off Evidence

- Load test cost report by priority and cause.
- Guardrail test results.
- Reconciliation from the last real event.

### 74.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Cost per correct resolution by priority | Above band |
| Waste share of cost (retry, poll, wasted review) | Above threshold |
| Remediation cost per case | Above threshold |
| Unattributed cost | Above 1% |

### 74.5.5 What the Measure Does Not Capture

Cost per correct resolution counts the organization's own costs. It does not count the customer's cost of a late parcel, or the long-term cost of a customer who leaves after a poor experience. A guardrail that defers P3 work to save money is sound only because P3 deadlines absorb the delay; if deferral starts to break customer commitments, the saving is illusory. That is why cost guardrails sit below deadline objectives in this book's order of protection, never above them.

---

## 74.6 Leadership Directive

> **Directive: surge cost is forecast with the capacity model, measured as cost per correct resolution by priority, and held within an agreed band by removing waste first and deferring low-priority work second.**
>
> **Owner:** Chief financial officer's delegate for technology spend, with the head of platform engineering.
>
> **Deliver:** cause attribution and remediation linkage within one quarter; live measure, guardrails and cost layer in the capacity model before the next surge season.
>
> **Evidence to bring to review:** cost per correct resolution by priority and cause for each event, guardrail activations and reconciliation results.
>
> **Escalate immediately if:** cost per correct resolution exceeds band for P1 or P2; waste share rises above threshold; or more than 1% of cost is unattributed.
