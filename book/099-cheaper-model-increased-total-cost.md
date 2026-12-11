# Chapter 99. The Cheaper Model Increased Total Cost

> **Context in brief.** [Chapter 98](098-cost-of-one-resolution.md) produced a cost for every case. This chapter uses it for the most common economic decision in an agent fleet: which model to use. A model with a lower price per token looks like a saving on the invoice. In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the model is one of five cost components, and a cheaper model can raise the others: more steps and tool calls, more escalations to humans, more wrong decisions to remediate. This chapter requires that model choices in the **X6 Model Gateway and Router** be evaluated on cost per successful resolution, measured by **F7 Cost Metering and Attribution** over the evaluation set and a controlled online test.

---

## 99.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A team switched its exception workflow to a model priced at well under half the current model's price per token. The provider invoice fell by about half in the first month, and the change was reported as a success. Three months later, the review team asked for more staff: escalations had nearly doubled because the new model's proposals more often fell below the auto-approval confidence threshold. Finance noticed that goodwill credits issued to correct wrong remedies had risen. The workflow's cost per successful resolution, once [Chapter 98](098-cost-of-one-resolution.md)'s attribution was in place, turned out to be about 12% higher than before the switch.

| Item | Detail |
| :--- | :--- |
| Symptom | A model with lower token prices raised total cost through rework and review. |
| Expected behavior | Model choices are compared on cost per successful resolution over the evaluation set and a controlled online test, including all five cost components. |
| Observed behavior | Decision made on price per token and the model invoice line. |
| Business exposure | Higher total cost; review overload; lower quality. |
| Urgency | High whenever a model change is motivated by price. |
| Accountable decision-maker | Head of AI, with the workflow's business owner. |
| Recommended first action | Recompute the comparison with full cost per successful resolution. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F7 Cost Metering and Attribution; X6 Model Gateway and Router; F4; X10. |

---

## 99.2 Diagnosis

### 99.2.1 Full-Cost Comparison

*Calculated expectation, illustrative, in the normalized units of Chapters [74](074-surge-cost-four-times-forecast.md) and [98](098-cost-of-one-resolution.md). The current model A has the baseline split. For the cheaper model B, extra assumptions: token price about 40% of A's, with about 30% more tokens per case from extra steps (model 0.52); 20% more tool calls and compute; escalations to human review rising from 10% to 18% of cases (human 0.60 to 1.08); and correct resolutions falling from 0.95 to 0.91, with remediation per wrong decision unchanged. Code in 99.4.3.*

| Component | Model A | Model B |
| :--- | :--- | :--- |
| Model | 1.00 | 0.52 |
| Tools | 0.20 | 0.24 |
| Compute | 0.10 | 0.12 |
| Human review | 0.60 | 1.08 |
| Remediation | 0.10 | 0.18 |
| **Cost per case** | **2.00** | **2.14** |
| Correct resolutions per case | 0.95 | 0.91 |
| **Cost per successful resolution** | **2.105** | **2.352** |

Model B cuts the model line by 48% and raises cost per successful resolution by about 12%. Every component except the model moved the wrong way, and the denominator shrank.

### 99.2.2 Where the Cheaper Model Is Cheaper

The comparison changes by case type. Many exceptions are simple: a single delayed parcel with a standard remedy. If, on those cases, model B matches model A's correctness and escalation rate, it is cheaper. Routing by case difficulty ([Chapter 23](023-routing-hard-case-cheap-model.md)) uses that.

*Calculated expectation, illustrative, extra assumptions: 60% of cases are easy; on easy cases model B uses fewer tokens (model 0.40) and matches A's correctness and escalation rate; hard cases stay on A.*

| Option | Cost per case | Correct | Cost per successful resolution |
| :--- | :--- | :--- | :--- |
| All on A | 2.00 | 0.95 | 2.105 |
| All on B | 2.14 | 0.91 | 2.352 |
| Routed: easy on B, hard on A | 1.64 | 0.95 | 1.726 |

The routed mix is about 18% cheaper per successful resolution than all-on-A, and about 27% cheaper than all-on-B. The assumption that does the work is that B matches A on easy cases; that must be shown by evaluation on easy cases specifically, not assumed.

### 99.2.3 Why the Invoice Misleads

| What the invoice shows | What it hides |
| :--- | :--- |
| Model spend fell | Human review spend rose (payroll, not invoice) |
| Per-token price fell | Tokens per case rose |
| Nothing about quality | Remediation cost (refunds, credits) in a different ledger |
| Monthly total | Delayed outcomes arriving in later months ([Chapter 92](092-canary-healthy-outcomes-days-later.md)) |

Each hidden effect lands in a different budget, owned by a different team, often months later. Without per-case attribution across components, the saving and the cost are never seen together.

### 99.2.4 Break-Even for the Cheaper Model

*Calculated expectation, illustrative, using the model A split in 99.2.1.* How much may the other components rise before a cheaper model stops being cheaper? Holding correctness at 0.95, model B's model line of 0.52 saves 0.48 units per case. That saving is consumed by any combination of extra human review, tools, compute and remediation that adds 0.48 units: for example, escalations rising from 10% to 18% alone add 0.48 units in the illustrative split. Correctness matters even more, because it changes the denominator for every component: at the same cost per case of 2.00, a fall in correctness from 0.95 to 0.91 raises cost per successful resolution by about 4.4%.

| Change from model A, other things equal | Effect on cost per successful resolution |
| :--- | :--- |
| Model line −0.48 | −24% |
| Escalations from 10% to 18% (human +0.48) | +24% |
| Correctness 0.95 to 0.91 | +4.4% |
| Remediation +0.08 | +4% |

A team considering a cheaper model can use this table before any test: if early evaluation shows the escalation rate rising by more than about eight points, the saving is gone.

### 99.2.5 Competing Explanations for a Cost Rise After a Model Change

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **More steps per case** | Model needs more calls to finish | Calls per case by model | F5 |
| **More escalations** | Confidence below threshold more often | Escalation rate by model | X10 |
| **More wrong decisions** | Lower correctness | Sampled review by model ([Chapter 82](082-agent-up-but-quietly-wrong.md)) | F4 |
| **Case mix change** | Harder cases arrived at the same time | Mix by period; holdback comparison | X1; [Chapter 92](092-canary-healthy-outcomes-days-later.md) |
| **Threshold not recalibrated** | Confidence scale differs between models | Calibration curve by model ([Chapter 46](046-confident-and-wrong.md)) | F4 |

### 99.2.6 Evidence Query

```sql
-- Full cost and success by model route, per case, for the comparison period
SELECT c.model_route,
       count(*) AS cases,
       avg(c.cost_model) AS model, avg(c.cost_tools) AS tools,
       avg(c.cost_compute) AS compute, avg(c.cost_human) AS human,
       avg(c.cost_remediation) AS remediation,
       avg(c.cost_total) AS cost_per_case,
       avg(CASE WHEN c.resolved_correctly THEN 1.0 ELSE 0.0 END) AS correct_rate,
       sum(c.cost_total) / nullif(sum(CASE WHEN c.resolved_correctly THEN 1 ELSE 0 END), 0)
         AS cost_per_successful_resolution
FROM f7_case_costs c
WHERE c.resolved_ts BETWEEN :start AND :end
GROUP BY c.model_route;
```

---

## 99.3 Prescriptive Solution

### 99.3.1 Immediate Containment

1. Recompute the comparison with full cost per successful resolution using the last three months.
2. If the cheaper model is worse overall, route hard cases back to the previous model while the evaluation runs.
3. Recalibrate the auto-approval threshold for the new model if it stays ([Chapter 46](046-confident-and-wrong.md)).

### 99.3.2 Durable Fix: Decide on the Full-Cost Metric

**1. The decision metric is cost per successful resolution**, from F7, including all five components, by case type.

**2. Offline evaluation first.** Run both models on the evaluation set (paired, [Chapter 96](096-platform-upgrade-every-team-retests.md)) with recorded tool outputs. Measure correctness, escalation rate (from confidence and policy), steps and tokens per case, by case type. Estimate full cost with the unit prices and loaded rates of [Chapter 98](098-cost-of-one-resolution.md).

**3. Controlled online test second.** Randomly assign a share of cases (by customer hash, as in [Chapter 92](092-canary-healthy-outcomes-days-later.md)) to the candidate. Measure actual cost components and outcomes, including delayed outcomes, for long enough to capture remediation.

**4. Route by case type where models differ.** Use the cheaper model where it matches on the full-cost metric; keep the stronger model where it does not.

**5. Recalibrate on switch.** Confidence thresholds and escalation rules are model-specific; a model switch includes their recalibration.

```mermaid
flowchart TD
    C["Candidate model"] --> OF["Offline paired evaluation<br/>by case type"]
    OF --> EST["Estimated full cost<br/>per successful resolution"]
    EST --> D1{"Better on any case type?"}
    D1 -->|No| STOP["Do not switch"]
    D1 -->|Yes| ON["Online test by customer hash<br/>for those case types"]
    ON --> MEAS["Measured cost components<br/>and delayed outcomes"]
    MEAS --> D2{"Confirmed better?"}
    D2 -->|Yes| RT["Route those case types<br/>to candidate, recalibrate thresholds"]
    D2 -->|No| STOP
```

**Figure 99.1 Model choice on the full-cost metric.**

### 99.3.3 How Long the Online Test Runs

Remediation for a wrong decision can arrive weeks later, and repeat contacts take seven days to observe ([Chapter 92](092-canary-healthy-outcomes-days-later.md)). An online test that ends after a week sees the model and escalation costs, but not all of the remediation. The test runs for the enrollment period plus the longest outcome window that matters, and its interim results are labeled as incomplete.

### 99.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Full-cost evaluation | Slower model decisions | Offline estimate filters most candidates quickly |
| Online tests | Some customers on a worse model temporarily | Small share; stop rules |
| Routing by case type | Two models to qualify and support | Usually worth it when savings are large |
| Recalibration | Work per switch | Required for correctness anyway |

### 99.3.5 Residual Risk

- Loaded human rates and remediation estimates carry uncertainty; decisions near break-even should not be made on small differences.
- Easy-case classification can drift; hard cases routed to the cheaper model raise cost again.
- Provider prices change; comparisons should be recomputed when they do.

### 99.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Model cost dominates (no human review, low remediation) | Token price matters more; still measure correctness. |
| Committed capacity already paid | Marginal token cost near zero; choose on correctness and human cost. |
| Latency-critical workflow | Add latency as a constraint; cost per success among models that meet it. |

### 99.3.7 The Decision Leadership Must Make

1. **Require cost per successful resolution** as the metric for model choices.
2. **Require offline and online evidence** before a price-motivated switch.
3. **Approve routing by case type** where it is cheaper on the full metric.

---

## 99.4 Engineering Execution

### 99.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Full-cost report by model route | Platform team (F7) |
| 2 | Offline comparison template by case type | Evaluation team |
| 3 | Online test assignment and analysis | Release team; evaluation team |
| 4 | Case-type routing in X6 | Gateway team |
| 5 | Threshold recalibration procedure | Evaluation team |

### 99.4.2 Model Comparison Configuration

```yaml
model_comparison:
  workflow: carrier_delay_exceptions
  candidates: [model_a_pinned, model_b_pinned]
  metric: cost_per_successful_resolution
  components: [model, tools, compute, human, remediation]
  offline:
    suite: f4_carrier_delay
    paired: true
    by_case_type: [easy_single_parcel, multi_parcel, policy_exception]
    estimate_human_from: escalation_rate_x_handling_time
    estimate_remediation_from: wrong_rate_x_mean_remediation
  online:
    share: 0.10
    assignment: hash(customer_id)
    enrollment_days: 14
    outcome_window_days: 30
    stop_rule: correctness_drop_significant
  on_switch:
    recalibrate: [auto_approval_threshold, escalation_rules]
```

### 99.4.3 Full-Cost Comparison Code

```python
"""Cost per successful resolution for two models and a routed mix (normalized units)."""

PROFILES = {
    # per-case costs by component, and share of cases resolved correctly (assumptions)
    "A (current)":       {"model": 1.00, "tools": 0.20, "compute": 0.10, "human": 0.60, "remediation": 0.10, "correct": 0.95},
    "B (cheaper)":       {"model": 0.52, "tools": 0.24, "compute": 0.12, "human": 1.08, "remediation": 0.18, "correct": 0.91},
    "B on easy cases":   {"model": 0.40, "tools": 0.20, "compute": 0.10, "human": 0.60, "remediation": 0.10, "correct": 0.95},
    "A on hard cases":   {"model": 1.00, "tools": 0.20, "compute": 0.10, "human": 0.60, "remediation": 0.10, "correct": 0.95},
}


def per_case(p):
    return sum(v for k, v in p.items() if k != "correct")


for name, p in PROFILES.items():
    c = per_case(p)
    print(f"{name:16s} cost per case {c:.2f}, correct {p['correct']:.2f}, "
          f"cost per successful resolution {c / p['correct']:.3f}")

EASY = 0.6
mix_cost = EASY * per_case(PROFILES["B on easy cases"]) + (1 - EASY) * per_case(PROFILES["A on hard cases"])
mix_correct = EASY * PROFILES["B on easy cases"]["correct"] + (1 - EASY) * PROFILES["A on hard cases"]["correct"]
print(f"routed mix (60% easy on B): cost per case {mix_cost:.2f}, "
      f"cost per successful resolution {mix_cost / mix_correct:.3f}")
```

### 99.4.4 Online Test Sequence

```mermaid
sequenceDiagram
    autonumber
    participant F3 as F3 Release
    participant X6 as X6 Router
    participant F7 as F7 Cost
    participant F4 as F4 Evaluation
    participant OWN as Workflow owner
    F3->>X6: route 10% of easy cases (by customer hash) to model B
    loop 14 days enrollment plus 30 days outcomes
        X6->>F7: costs by route
        F4->>F7: correctness by route
    end
    F7->>OWN: cost per successful resolution with interval
    OWN->>F3: route easy cases to B, recalibrate threshold
```

**Figure 99.2 Online confirmation of a routed model choice.**

### 99.4.5 Runbook: Price-Motivated Model Change Request

1. Reject comparisons based on price per token alone.
2. Run the offline paired comparison by case type; estimate full cost.
3. If promising for some case types, start an online test for those types.
4. Decide on measured cost per successful resolution with its interval, after the outcome window.
5. Recalibrate thresholds; monitor escalation and correctness for a month.

---

## 99.5 Verification

### 99.5.1 Reproducible Test

1. Re-run the incident's comparison with full-cost attribution for the months before and after the switch.
2. Run the offline comparison by case type; then the online test for the recommended routing.
3. Confirm the decision record contains the full-cost metric and both evidence sources.

### 99.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Model decisions with full-cost metric | 100% of model changes |
| Offline evaluation covers all case types | Yes |
| Online test supports the decision | Cost per successful resolution better with stated confidence |
| Thresholds recalibrated on switch | Yes |

### 99.5.3 Sign-Off Evidence

- Comparison report with component breakdown.
- Online test result with interval.
- Recalibration record.

### 99.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Escalation rate by route | Rise above pre-switch level |
| Cost per successful resolution by route | Above comparison estimate by 10% |
| Easy-case classifier drift | Hard cases on cheap route above threshold |

### 99.5.5 What the Test Does Not Prove

The online test measures cost and outcomes for the period and case mix it observed. Surge conditions ([Chapter 74](074-surge-cost-four-times-forecast.md)) can change the comparison, because escalations are more expensive when reviewers are overloaded. A model choice made on baseline data should be checked against surge cost in the next load test.

---

## 99.6 Leadership Directive

> **Directive: models are chosen on cost per successful resolution across all cost components, by case type, with offline and online evidence.**
>
> **Owner:** Head of AI, with the workflow's business owner.
>
> **Deliver:** full-cost recomputation of recent model changes now; comparison template, online test procedure and case-type routing within one quarter.
>
> **Evidence to bring to review:** comparison reports, online test results, escalation and correctness by route.
>
> **Escalate immediately if:** a model change is made on token price alone; escalations rise after a switch without recalibration; or cost per successful resolution rises after a change justified as a saving.
