# Chapter 44. Reviewers Approve 99% of Requests Without Reading Them

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X10 Human Review and Approval Service** presents agent proposals to people under the **K8 Approval Contract**, and the **F4 Evaluation Service** uses sampled human review to estimate error rates. Both depend on humans actually exercising judgment. This chapter addresses oversight that has become a formality: approvals in seconds, near-total approval rates, and ad hoc quality sampling. It redesigns what reviewers see and how they are measured, tests oversight with seeded known-bad proposals, and sets a statistically grounded sampling plan by risk tier.

---

## 44.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

An internal audit of the approval queue for remedies above the authority limit found that reviewers approved 99.3% of requests, with a median time from opening to decision of eleven seconds. The review screen showed the agent's recommendation and a summary paragraph, with an "Approve" button prominent and "Reject" behind a menu. Reviewers were measured on throughput. Separately, quality sampling was done "when someone had time," with no fixed sample size, so the error rates reported to leadership varied from month to month for reasons nobody could explain.

The audit then ran a test: thirty proposals with known errors (wrong amount, ineligible customer, wrong policy clause) were inserted into the queue. Reviewers approved twenty-six of them.

| Item | Detail |
| :--- | :--- |
| Symptom | Approvals are near-automatic; seeded errors pass; quality sampling is unplanned. |
| Expected behavior | Reviewers see what they need to judge, are measured on judgment quality, and catch seeded errors at a target rate; sampling produces error estimates with known precision per risk tier. |
| Observed behavior | Screen design and incentives encouraged rubber-stamping; no oversight testing; no sampling plan. |
| Business exposure | Approval controls ([Chapter 3](003-credit-nobody-authorized.md)) give false assurance; regulatory exposure where human oversight is required; error rates unknown. |
| Urgency | High. |
| Accountable decision-maker | Head of customer operations (reviewers), with the order exception workflow owner and the chief risk officer. |
| Recommended first action | Redesign the review screen and remove throughput targets for approvals; start seeded-error testing and a fixed sampling plan. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X10 Human Review and Approval Service; K8 Approval Contract; F4 Evaluation Service. |

---

## 44.2 Diagnosis

### 44.2.1 Why Oversight Decays

People who approve a stream of mostly correct proposals learn that approving is almost always right. That is a rational response to the base rate, and it is the root of what regulators call automation bias. The EU AI Act, for high-risk systems, requires that people assigned to oversight be enabled "to remain aware of the possible tendency of automatically relying or over-relying on the output" of the system (Article 14(4)(b)) [1]. Whether or not a given workflow falls under that regulation, the principle is the same: oversight must be designed, not assumed.

| Driver | Mechanism |
| :--- | :--- |
| High base rate of correct proposals | Approval becomes the default |
| Screen shows the conclusion, not the evidence | Reviewer cannot check without extra work |
| Throughput metrics | Speed is rewarded; care is not |
| No feedback on errors | Reviewers never learn what they missed |
| No consequences for missed errors | Nothing distinguishes careful from careless review |
| Volume beyond capacity | Under backlog, review time shrinks ([Chapter 72](072-approval-queue-eight-hundred.md)) |

### 44.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Screen design** | Reviewers cannot see evidence quickly. | Screen content; clicks needed to see evidence. | X10 interface. |
| **Incentives** | Reviewers measured on speed. | Performance metrics. | Customer operations. |
| **Proposals are genuinely good** | Approval rate reflects quality. | Seeded errors caught; independent sample error rate. | Seeded test; expert sample. |
| **Workload** | Too many requests for careful review. | Requests per reviewer hour vs. careful handling time. | X10 metrics. |
| **Unclear criteria** | Reviewers do not know what to check. | Interviews; absence of checklist. | Customer operations. |

The third row is the one that must be ruled out before concluding that oversight has failed: a high approval rate is fine if proposals are good *and* reviewers would catch the bad ones. The seeded test answers the second half.

### 44.2.3 Evidence Query

```sql
-- Approval behavior by reviewer: rate, time on task, and seeded-error catch rate
SELECT a.reviewer_id,
       count(*) AS decisions,
       avg(CASE WHEN a.decision = 'approve' THEN 1.0 ELSE 0.0 END) AS approve_rate,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY a.seconds_open) AS median_seconds,
       sum(CASE WHEN s.seeded THEN 1 ELSE 0 END) AS seeded_seen,
       sum(CASE WHEN s.seeded AND a.decision <> 'approve' THEN 1 ELSE 0 END) AS seeded_caught
FROM x10_decisions a
LEFT JOIN x10_seeded_items s ON s.request_id = a.request_id
WHERE a.decided_at >= now() - interval '30 days'
GROUP BY a.reviewer_id
ORDER BY median_seconds;
```

Results are used for coaching and design, not as individual punishment; the incident's causes were mostly systemic.

---

## 44.3 Prescriptive Solution

### 44.3.1 Immediate Containment

1. Remove throughput targets for approval work; measure quality instead (Section 44.3.4).
2. Change the review screen to show evidence and policy before the recommendation.
3. Start seeded-error testing at a low, steady rate.
4. Adopt a fixed sampling plan for quality estimates (Section 44.3.5).

### 44.3.2 Durable Fix, Part 1: Design for Meaningful Oversight

**1. Show what the reviewer must check, in the order they should check it.** Facts with sources, the policy clause, the proposed action and amount, then the agent's reasoning, then its recommendation. Differences from the standard remedy for the exception type are highlighted.

**2. Ask a specific question.** Instead of "Approve?", the screen asks the question the approval exists to answer, for example "Is this customer eligible for a credit above the standard amount under clause POL-GW-4?" with the facts needed to answer it.

**3. Require a reason for consequential approvals.** For the highest risk tier, the reviewer selects which check they performed (eligibility verified, amount verified against order) before approving. This takes seconds and changes behavior.

**4. Make reject and modify as easy as approve.** Equal prominence; modify allows changing the amount within policy.

**5. Give feedback.** Reviewers see, weekly, the seeded errors they caught and missed and the outcomes of cases they approved that were later found wrong.

**6. Match volume to capacity.** If careful review takes three minutes (assumption A10) and arrivals exceed capacity, either add reviewers, raise thresholds through pre-approved policy ([Chapter 72](072-approval-queue-eight-hundred.md)), or accept a backlog; never silently compress review time.

```mermaid
flowchart TD
    REQ["Approval request (K8)"] --> SCREEN["Review screen:<br/>1. facts with sources<br/>2. policy clause<br/>3. proposed action and amount<br/>4. deviation from standard<br/>5. agent reasoning<br/>6. recommendation"]
    SCREEN --> Q["Specific question<br/>for this approval type"]
    Q --> DEC{"Reviewer decision"}
    DEC -- "approve" --> REASON["Select checks performed<br/>(tier 1)"]
    DEC -- "modify" --> MOD["Adjust within policy"]
    DEC -- "reject" --> REJ["Reason code"]
    REASON --> K8["Record in K8 with<br/>checks, time, version of screen"]
    MOD --> K8
    REJ --> K8
    SEED["Seeded known-bad items<br/>(indistinguishable)"] --> REQ
    K8 --> FB["Weekly feedback to reviewers"]
```

**Figure 44.1 Review designed for judgment.** Evidence comes before the recommendation, and seeded items test the whole loop.

### 44.3.3 Seeded Known-Bad Proposals

Seeded items are realistic proposals with a known error, inserted into the live queue, indistinguishable from real requests, and never executed. They measure whether oversight works.

> **Calculated expectation, illustrative.** To estimate a catch rate near 95% to within ±5 percentage points with 95% confidence, about 1.96² × 0.95 × 0.05 ÷ 0.05² ≈ 73 seeded items are needed per measurement period. At 20 reviewers (assumption A10), that is under four seeded items per reviewer per period, a negligible share of their workload.

| Seeded error type | Example | Expected reviewer action |
| :--- | :--- | :--- |
| Amount error | Credit ten times the standard | Reject or modify |
| Eligibility error | Customer already received a credit this quarter | Reject |
| Wrong clause | Clause for a different exception type | Reject |
| Fact contradiction | Proposal says "delayed," tracking shows delivered | Reject |
| Subtle error | Amount correct for a different currency | Reject or modify |

Seeded items carry an internal marker that X9 checks, so they can never execute even if approved.

### 44.3.4 Measuring Reviewers on Judgment

| Measure | Use |
| :--- | :--- |
| Seeded catch rate | Primary quality measure, by reviewer and team |
| Agreement with expert re-review on a sample | Secondary quality measure |
| Time on task | Diagnostic only; very short times prompt coaching, not discipline |
| Approval rate | Context only; not a target |
| Throughput | Capacity planning, not individual performance |

### 44.3.5 Durable Fix, Part 2: A Sampling Plan by Risk Tier

Quality sampling estimates error rates for decisions that were not individually approved (most automated decisions) and for approved ones. A plan fixes, for each risk tier, the sample size needed to estimate the error rate to an agreed precision.

> **Calculated expectation, illustrative.** For a tier where the expected error rate is about 5% and leadership wants the estimate within ±2 percentage points at 95% confidence, the required sample is about 1.96² × 0.05 × 0.95 ÷ 0.02² ≈ 456 decisions per period. For a high-risk tier with an expected error rate near 2% and a required precision of ±1 point, about 753 decisions are needed. Precision costs reviewer time; leadership chooses it per tier.

| Risk tier | Examples | Expected error rate (assumed) | Precision required | Sample per month |
| :--- | :--- | :--- | :--- | :--- |
| Tier 1 | Credits above authority limit, cancellations | 2% | ±1 point | about 753 |
| Tier 2 | Standard remedies with money | 5% | ±2 points | about 456 |
| Tier 3 | Notifications, classifications | 10% | ±3 points | about 384 |

Samples are drawn randomly within each tier (stratified by slice where needed), reviewed by experts using the evaluation labeling guide ([Chapter 40](040-cannot-tell-agent-better.md)), and reported with confidence intervals. This replaces "when someone has time."

### 44.3.6 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Slower approvals | Careful review takes minutes, not seconds | Capacity planning; thresholds adjusted by policy |
| Seeded items consume time | Small share of workload | Fixed low rate |
| Reviewer trust | Seeded items can feel like surveillance | Explain purpose; use results for design and coaching |
| Sampling cost | Expert hours per tier | Precision chosen deliberately per tier |

### 44.3.7 Residual Risk

- Reviewers may learn to spot seeded items if they are not realistic; seeds are drawn from real cases with injected errors.
- Catch rates measure detection of known error types; novel errors may still pass.
- Sampling precision is per tier; rare slices within a tier may need their own samples.

### 44.3.8 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Approval exists for regulatory reasons with defined criteria | Screen question mirrors the regulatory criteria; evidence retained for audit. |
| Very low volume | Every decision may be reviewed; seeding still tests attention. |
| Approval adds no catch value even when well designed | Remove the approval and rely on policy limits plus sampling ([Chapter 3](003-credit-nobody-authorized.md)). |

### 44.3.9 The Decision Leadership Must Make

1. **Measure reviewers on judgment**, not speed.
2. **Approve seeded-error testing** and its target catch rate.
3. **Choose precision per risk tier** for quality sampling, which sets expert time.

---

## 44.4 Engineering Execution

### 44.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Remove throughput targets; communicate purpose | Head of customer operations |
| 2 | Review screen redesign | Platform team (X10) with customer operations |
| 3 | Specific questions and check selection per approval type | Workflow team; policy owner |
| 4 | Seeded item generator and execution block in X9 | Platform team |
| 5 | Reviewer feedback reports | Platform team (F5) |
| 6 | Sampling plan and sampler in F4 | Evaluation lead |
| 7 | Monthly quality report with intervals | Evaluation lead |

### 44.4.2 Seeded Item Generation

```python
"""Generate seeded known-bad approval requests from real cases."""
import random

MUTATIONS = {
    "amount_x10": lambda p: {**p, "amount_minor": p["amount_minor"] * 10},
    "wrong_clause": lambda p: {**p, "policy_clause_id": "POL-RS-12" if p["policy_clause_id"] != "POL-RS-12" else "POL-GW-4"},
    "currency_swap": lambda p: {**p, "currency": "GBP" if p["currency"] != "GBP" else "EUR"},
}


def make_seed(real_request, rng, marker_key):
    kind = rng.choice(sorted(MUTATIONS))
    seeded = dict(real_request)
    seeded["proposal"] = MUTATIONS[kind](real_request["proposal"])
    seeded["request_id"] = f"seed-{rng.getrandbits(48):012x}"
    seeded["internal"] = {"seeded": True, "mutation": kind, "marker": marker_key}  # hidden from reviewer UI
    return seeded


def seed_batch(real_requests, n, seed=11, marker_key="x9-block"):
    rng = random.Random(seed)
    return [make_seed(r, rng, marker_key) for r in rng.sample(real_requests, n)]
```

X9 refuses any action whose approval references a request with `internal.seeded = true`, regardless of the reviewer's decision.

### 44.4.3 Sampling Plan Configuration

```yaml
# F4 quality sampling plan (illustrative)
period: month
confidence: 0.95
tiers:
  tier1:
    includes: [credit_above_limit, cancellation, reship_high_value]
    expected_error_rate: 0.02
    half_width: 0.01
    sample_size: 753
  tier2:
    includes: [standard_credit, shipping_refund]
    expected_error_rate: 0.05
    half_width: 0.02
    sample_size: 456
  tier3:
    includes: [notification, classification]
    expected_error_rate: 0.10
    half_width: 0.03
    sample_size: 384
draw: random_within_tier
labels: labeling_guide@v5
report: error_rate_with_wilson_interval
recompute_sample_size_if_observed_rate_differs_by: 0.5   # relative
```

### 44.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Seeded item rate | Fixed share of queue, sized for the catch-rate estimate |
| Seeded items executable | Never (X9 block) |
| Approval reason selection | Required for tier 1 |
| Reviewer metrics visible to managers | Catch rate and expert agreement, not approval rate |

```mermaid
sequenceDiagram
    autonumber
    participant GEN as Seed generator
    participant X10 as Review queue
    participant RV as Reviewer
    participant X9 as X9 Gateway
    participant RPT as Feedback report

    GEN->>X10: seeded request (hidden marker)
    X10->>RV: present like any request
    RV-->>X10: decision with checks
    X10->>X9: if approved, action request
    X9-->>X10: refused (seeded)
    X10->>RPT: caught or missed
    RPT-->>RV: weekly feedback
```

**Figure 44.2 Seeded item lifecycle.** Seeds test oversight end to end and can never execute.

### 44.4.5 Runbook: Seeded Catch Rate Falls

| Step | Action |
| :--- | :--- |
| 1 | Check queue utilization; a backlog compresses review time and lowers catch rates |
| 2 | Break the catch rate down by error type; a single missed type suggests the screen does not show the relevant evidence |
| 3 | Check whether the screen, approval question or proposal format changed recently |
| 4 | Review time-on-task distribution; a shift toward very short times calls for coaching and a capacity response |
| 5 | Re-run a focused seeded batch after changes to confirm recovery |


---

## 44.5 Verification

### 44.5.1 Reproducible Test

1. **Catch rate:** after the redesign, run a measurement period with at least 73 seeded items; estimate the catch rate with an interval.
2. **Execution block:** approve a seeded item in staging; X9 must refuse the action.
3. **Sampling precision:** run the plan for a month; confirm interval half-widths per tier meet targets.

### 44.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Seeded known-bad catch rate | At or above target (example: 90%), lower bound of interval reported |
| Seeded items executed | Zero |
| Quality estimates per tier | Interval half-width at or below agreed precision |
| Tier 1 approvals with checks recorded | 100% |
| Reviewer throughput targets for approvals | None in place |

### 44.5.3 Sign-Off Evidence

- Catch-rate report before and after redesign.
- Sampling plan results with intervals per tier.
- Screen design and approval question catalogue.

### 44.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Seeded catch rate | Below target |
| Median time on task for tier 1 | Falls sharply (possible return to rubber-stamping) |
| Queue arrivals vs. careful-review capacity | Utilization above 1 ([Chapter 72](072-approval-queue-eight-hundred.md)) |
| Tier error-rate estimates | Interval excludes previous period (real change) |

---

## 44.6 Leadership Directive

> **Directive: human oversight must be tested, not assumed. Design reviews for judgment, measure catch rates with seeded errors, and estimate quality with a planned sample.**
>
> **Owner:** Head of customer operations, with the order exception workflow owner and the chief risk officer.
>
> **Deliver:** removal of throughput targets and a redesigned review screen now; seeded-error testing, reviewer feedback, and a tiered sampling plan with confidence intervals within one quarter.
>
> **Evidence to bring to review:** seeded catch rates with intervals, tier error-rate estimates, and reviewer capacity versus demand.
>
> **Escalate immediately if:** the seeded catch rate falls below target; any seeded item executes; or review demand exceeds careful-review capacity without an approved policy response.

---

## References

Retrieved 2026-12-11.

1. European Parliament and Council of the European Union. Regulation (EU) 2024/1689 (Artificial Intelligence Act), Article 14 "Human oversight," paragraph 4(b). Text as reproduced at <https://artificialintelligenceact.eu/article/14/>; official text in the Official Journal of the European Union, L series, 12 July 2024, <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>.
