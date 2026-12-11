# Chapter 42. Offline Scores Improved but the Resolution Rate Fell

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **F4 Evaluation Service** gates releases offline (Chapters [20](020-prompt-edit-broke-forty.md) and [40](040-cannot-tell-agent-better.md)), and the **F5 Telemetry and Trace Store** together with outcome data from the **S1 Order Management System** show what happens in production. This chapter addresses a release that passed every offline gate and still made production outcomes worse. It requires online validation tied to the business outcome, the correctly resolved case, before full rollout, and explains why offline and online results diverge.

---

## 42.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A new bundle for the investigation and remedy steps improved the offline correct-resolution score on the held-out set from 88% to 92%, with no protected slice worse. It was rolled out to all tenants over two days. Over the following three weeks, the share of exception cases that ended correctly resolved within deadline (measured from S1 and S6 outcomes) fell by several points. Reopen rates rose.

The investigation found that the new bundle called the carrier tracking tool more often to confirm facts, which offline evaluation (with stubbed tools returning instantly) rewarded with better decisions. In production, the tracking tool was slow under load, so investigation steps took longer, more P1 cases missed their two-hour deadline, and step budgets ([Chapter 26](026-agent-loops-forty-tool-calls.md)) stopped more investigations as incomplete, sending them to human review queues that were already near capacity.

| Item | Detail |
| :--- | :--- |
| Symptom | A release that improved offline scores reduced the production rate of correctly resolved cases. |
| Expected behavior | Releases are validated online against the business outcome (correct resolution within deadline) in a controlled comparison before full rollout. |
| Observed behavior | Offline gate only; rollout by schedule; production outcome not compared with a control. |
| Business exposure | Lower resolution rate across all tenants for weeks; missed P1 deadlines; reviewer overload. |
| Urgency | High. |
| Accountable decision-maker | Order exception workflow owner. |
| Recommended first action | Roll back to the previous bundle and establish a controlled online comparison for the next attempt. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F4 Evaluation Service; F5 Telemetry and Trace Store; F3 Release and Configuration Service; S1; S6. |

---

## 42.2 Diagnosis

### 42.2.1 Why Offline and Online Diverge

Offline evaluation holds everything constant except the bundle. Production does not. The gap between them has recurring causes.

| Gap | Offline | Production | Example |
| :--- | :--- | :--- | :--- |
| **Tool latency and failures** | Stubbed tools respond instantly | Real tools are slow and fail under load | More tool calls → missed deadlines |
| **System interactions** | Single case in isolation | Shared capacity, queues, quotas | More escalations → reviewer backlog ([Chapter 72](072-approval-queue-eight-hundred.md)) |
| **Distribution** | Sample from the past | Current mix, including new types | New carrier codes ([Chapter 47](047-new-exception-type-improvised.md)) |
| **Outcome vs. label** | Expert label of the decision | Real outcome in S1 and S6 | A correct decision that is executed late is not a correct resolution |
| **Customer behavior** | Absent | Customers react to messages | Vague messages → more contacts → reopens |
| **Overfitting to the set** | Tuning may fit the set | New cases | Gains on held-out cases that do not generalize |

The north-star metric for this workflow ([Chapter 1](001-enterprise-agent-fleet-platform.md)) is the percentage of arrivals resolved correctly within deadline, by tenant and priority. Offline scores measure one input to it: decision correctness. Online validation measures the metric itself.

### 42.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **More tool calls under real latency** | Better decisions, but slower. | Step duration and tool calls per case rose; deadline misses rose. | F5 traces; X2 durations. |
| **More incomplete steps** | Budgets stopped more investigations. | Stopped-step rate by bundle. | X3 metrics ([Chapter 26](026-agent-loops-forty-tool-calls.md)). |
| **Review queue saturation** | More escalations exceeded reviewer capacity. | X10 queue depth and wait. | X10 metrics. |
| **Distribution shift** | Production mix differed from held-out set. | Slice mix comparison. | F4; F6. |
| **Overfitting** | Held-out set leaked into tuning. | Held-out gains not reproduced on fresh sample. | Fresh expert sample. |
| **Coincident external change** | A carrier or system change in the same period. | Control group (if any) shows same decline. | Online comparison. |

The last row shows why a **control** is essential. Without one, any external change in the rollout window is indistinguishable from the release's effect.

### 42.2.3 Evidence Query

```sql
-- Outcome by bundle version: correct resolution within deadline, by priority
SELECT d.bundle_version,
       c.priority,
       count(*) AS cases,
       avg(CASE WHEN o.resolved_correctly AND o.resolved_at <= c.deadline_at THEN 1.0 ELSE 0.0 END) AS correct_within_deadline,
       avg(CASE WHEN o.reopened_within_14d THEN 1.0 ELSE 0.0 END) AS reopen_rate,
       percentile_cont(0.9) WITHIN GROUP (ORDER BY extract(epoch FROM o.resolved_at - c.created_at) / 60) AS p90_minutes
FROM k1_cases c
JOIN f6_decisions d ON d.case_id = c.case_id AND d.step = 'decide-remedy'
JOIN case_outcomes o ON o.case_id = c.case_id
WHERE c.created_at >= :window_start
GROUP BY 1, 2
ORDER BY 2, 1;
```

`case_outcomes.resolved_correctly` combines the S1 and S6 end state with sampled expert review; [Chapter 48](048-complaints-metrics-fine.md) describes how outcome-linked labels flow.

### 42.2.4 How Extra Tool Calls Turned Into Missed Deadlines

> **Calculated expectation, illustrative.** Suppose the old bundle made 3 tracking calls per investigation and the new one 5. Offline, stubbed calls return instantly, so the difference is invisible. In production, suppose the tracking tool's latency under normal load is about 2 seconds and rises to about 12 seconds during busy periods. Two extra calls then add about 4 seconds normally and about 24 seconds when busy. If the investigation step's budget is 60 seconds for P1 cases ([Chapter 26](026-agent-loops-forty-tool-calls.md)), steps that were already near the budget are pushed over it, ending as incomplete and moving to human review. Each case that moves to review waits in the reviewer queue, and if that queue is near capacity, the wait can exceed the two-hour P1 deadline. A per-case cost of a few seconds becomes a deadline miss for the cases at the margin. The latencies and budgets here are assumptions for illustration.

The mechanism is general: changes that are correct in isolation can push a system across a capacity threshold. Offline evaluation sees the isolated case; only production, or a realistic load model ([Chapter 61](061-will-platform-survive-surge.md)), sees the threshold.


---

## 42.3 Prescriptive Solution

### 42.3.1 Immediate Containment

1. Roll back to the previous bundle ([Chapter 93](093-rollback-prompt-not-behavior.md)).
2. Review cases that missed deadlines during the rollout for remedy adjustments.
3. Record the release's offline and online results side by side as a case study for the release bar ([Chapter 49](049-approve-agent-for-release.md)).

### 42.3.2 Durable Fix: Online Validation Against the Business Outcome

**1. Every consequential release goes through a controlled online comparison.** A share of eligible cases (randomized by case, stratified by tenant and priority) runs on the candidate bundle; the rest run on the current bundle. Both groups share the same period, so external changes affect both.

**2. The primary metric is the north-star outcome.** Correct resolution within deadline, by priority. Secondary metrics: cost per successful resolution ([Chapter 98](098-cost-of-one-resolution.md)), reopen rate, escalation rate, step duration, deadline misses.

**3. Guardrail metrics stop the comparison early.** Severe errors, P1 deadline misses, reviewer queue depth, tool error rates. Breaching a guardrail stops the candidate immediately.

**4. Sample size is planned.** The comparison runs until it has enough cases to detect the smallest effect that matters, not until a calendar date.

**5. Shadow mode first where effects are irreversible.** Before the controlled comparison, the candidate can run in shadow (decisions recorded but not executed) to measure step durations, tool load and decision agreement under real conditions ([Chapter 2](002-demo-agent-replace-workflow.md)). Shadow mode cannot measure outcomes, because the candidate's decisions are not executed, but it catches latency and load effects like the incident's.

**6. Offline tests include realistic tool behavior.** Stubbed tools replay recorded latency distributions and error rates, so offline evaluation reports step duration and deadline risk alongside correctness.

```mermaid
flowchart LR
    OFF["Offline gate passed<br/>(Chapter 20)"] --> SH["Shadow mode:<br/>latency, tool load,<br/>decision agreement"]
    SH --> SHOK{"Load and latency<br/>acceptable?"}
    SHOK -- "no" --> FIX["Fix before online test"]
    SHOK -- "yes" --> AB["Controlled online comparison:<br/>randomized share on candidate"]
    AB --> GR{"Guardrails breached?"}
    GR -- "yes" --> STOP["Stop, roll back"]
    GR -- "no" --> N{"Planned sample reached?"}
    N -- "no" --> AB
    N -- "yes" --> DEC{"Primary outcome at or<br/>above control, by priority?"}
    DEC -- "yes" --> PROMOTE["Promote to all"]
    DEC -- "no" --> STOP
```

**Figure 42.1 From offline gate to promotion.** Promotion depends on the production outcome compared with a concurrent control.

### 42.3.3 How Many Cases Are Needed?

> **Calculated expectation, illustrative.** Suppose the control's correct-within-deadline rate is 85%, and leadership wants to detect a drop to 83% (2 points) with a two-sided significance level of 5% and 80% power. The standard formula for comparing two proportions gives roughly (1.96 + 0.84)² × (0.85 × 0.15 + 0.83 × 0.17) ÷ 0.02² ≈ 5,300 cases per group. At the baseline of 12 cases per minute (assumption A1) with 10% of cases on the candidate, the candidate group receives 1.2 cases per minute, so reaching 5,300 cases takes about 4,400 minutes, or about three days. Detecting a 1-point drop would need roughly four times as many cases. Outcome delay (cases take time to resolve) adds to the duration ([Chapter 92](092-canary-healthy-outcomes-days-later.md)).

| Effect to detect | Cases per group (approximate) | Days at 10% share, baseline volume |
| :--- | :--- | :--- |
| 3 points (85% → 82%) | about 2,400 | about 1.4 |
| 2 points (85% → 83%) | about 5,300 | about 3.1 |
| 1 point (85% → 84%) | about 20,600 | about 11.9 |

Leadership chooses the smallest effect that matters. That choice sets how long releases take to validate.

### 42.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Slower rollouts | Days per release instead of hours | Bundle changes batched; small, frequent comparisons |
| Some customers get the worse variant | Candidate may be worse for its group | Guardrails stop early; small share |
| Engineering for randomization | Case-level assignment and analysis | Platform capability in F3 and F4 |
| Delayed outcomes | Some outcomes take days | Leading indicators plus full outcome window ([Chapter 92](092-canary-healthy-outcomes-days-later.md)) |

### 42.3.5 Residual Risk

- Effects that appear only at surge volume (Part VIII) may not show at baseline; load tests complement online comparisons.
- Long-tail outcomes (chargebacks weeks later) arrive after promotion; post-promotion monitoring continues.
- Interference between groups (shared reviewers, shared quotas) can blur differences; capacity metrics are monitored per group.

### 42.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Change cannot affect latency, tools or escalation (wording of internal notes) | Offline gate may suffice. |
| Volume is too low to reach the planned sample in reasonable time | Accept a larger detectable effect, or extend with sequential monitoring and guardrails. |
| Change is a fix for a severe error | Expedited path ([Chapter 20](020-prompt-edit-broke-forty.md)) with post-release online comparison. |

### 42.3.7 The Decision Leadership Must Make

1. **Require online validation against the north-star outcome** for consequential releases.
2. **Choose the smallest effect that matters**, which sets validation duration.
3. **Approve guardrails** that stop a comparison automatically.

---

## 42.4 Engineering Execution

### 42.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Roll back; review deadline misses | Workflow team |
| 2 | Case-level randomized assignment in F3 | Platform team |
| 3 | Outcome join (K1, F6, S1, S6) per case | Platform team (F5) |
| 4 | Comparison analysis with guardrails in F4 | Platform team; evaluation lead |
| 5 | Shadow mode with latency and load reporting | Platform team |
| 6 | Realistic tool stubs (recorded latency and errors) offline | Platform team |
| 7 | Sample size planning in release template | Evaluation lead |

### 42.4.2 Comparison Configuration

```yaml
# Online comparison (F3 + F4), illustrative
release: remedy-bundle@5.4.0
control: remedy-bundle@5.3.2
assignment:
  unit: case
  share_candidate: 0.10
  stratify_by: [tenant, priority]
primary_metric:
  name: correct_within_deadline
  min_detectable_drop_pts: 2
  alpha: 0.05
  power: 0.80
  planned_cases_per_group: 5300
secondary_metrics: [cost_per_successful_resolution, reopen_rate_14d, escalation_rate, p90_case_minutes]
guardrails:
  severe_errors: {max: 0}
  p1_deadline_miss_rate: {max_increase_pts: 1.0, check_every_minutes: 30}
  x10_queue_wait_p90_minutes: {max: 45}
  tool_error_rate: {max_increase_pts: 2.0}
outcome_window_days: 7
on_guardrail_breach: stop_and_rollback
```

### 42.4.3 Analysis

```python
"""Two-proportion comparison for the primary outcome, by stratum."""
from math import sqrt
from statistics import NormalDist


def two_prop_z(success_c, n_c, success_t, n_t):
    p_c, p_t = success_c / n_c, success_t / n_t
    p = (success_c + success_t) / (n_c + n_t)
    se = sqrt(p * (1 - p) * (1 / n_c + 1 / n_t))
    z = (p_t - p_c) / se if se else 0.0
    p_value = 2 * (1 - NormalDist().cdf(abs(z)))
    return {"control": round(p_c, 4), "candidate": round(p_t, 4),
            "diff_pts": round(100 * (p_t - p_c), 2), "z": round(z, 2), "p": round(p_value, 4)}


def decide(strata, min_drop_pts):
    """strata: {stratum: (success_c, n_c, success_t, n_t)}"""
    results = {k: two_prop_z(*v) for k, v in strata.items()}
    worse = [k for k, r in results.items() if r["diff_pts"] < 0 and r["p"] < 0.05]
    large_drop = [k for k, r in results.items() if r["diff_pts"] <= -min_drop_pts]
    promote = not worse and not large_drop
    return {"promote": promote, "worse_strata": worse, "large_drop_strata": large_drop, "results": results}
```

The decision checks every priority stratum, not just the pooled result, because a pooled improvement can hide a P1 decline.

### 42.4.4 Rollout Controls and Recovery

```mermaid
gantt
    title Release validation timeline (illustrative, baseline volume)
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Validation
    Offline gate            :a1, 2027-01-04, 1d
    Shadow mode             :a2, after a1, 2d
    Online comparison (10%) :a3, after a2, 4d
    Outcome window          :a4, after a3, 7d
    section Promotion
    Promote if passed       :a5, after a4, 1d
```

**Figure 42.2 Validation timeline.** The outcome window means a release is fully validated about two weeks after the offline gate.

| Control | Setting |
| :--- | :--- |
| Promotion without online comparison | Not permitted for consequential bundles |
| Guardrail checks | Automated, every 30 minutes during comparison |
| Rollback | Automatic on guardrail breach |

### 42.4.5 Runbook: Guardrail Breach During Comparison

| Step | Action |
| :--- | :--- |
| 1 | Confirm automatic stop: new cases assigned to control only |
| 2 | Identify the breached guardrail and the strata affected |
| 3 | Check whether the control group shows the same movement (external cause) or not (candidate cause) |
| 4 | Review in-flight candidate cases for deadline risk; prioritize them in review queues |
| 5 | Record the result in the release record; the candidate needs a new offline and shadow cycle before retrying |


---

## 42.5 Verification

### 42.5.1 Reproducible Test

1. **Replay the incident:** run the incident's candidate in shadow mode with realistic tool latency; the shadow report must show the step-duration increase and projected deadline misses.
2. **Guardrail test:** inject a P1 deadline-miss increase in a staging comparison; the comparison stops and rolls back.
3. **Assignment test:** verify randomization balance across tenants and priorities.

### 42.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Consequential releases with online comparison | 100% |
| Comparisons reaching planned sample before promotion | 100%, unless stopped by guardrail |
| Promotions with any priority stratum significantly worse | Zero |
| Offline reports including step duration from realistic stubs | 100% |

### 42.5.3 Sign-Off Evidence

- Shadow and online comparison reports.
- Guardrail configuration and test results.
- Post-promotion outcome monitoring for the outcome window.

### 42.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Correct-within-deadline by priority after promotion | Drop beyond threshold |
| Offline vs online gap by release | Growing gap (offline set or stubs unrealistic) |
| Reopen rate | Rise after promotion |

---

## 42.6 Leadership Directive

> **Directive: a release is not better until production outcomes say so against a concurrent control.**
>
> **Owner:** Order exception workflow owner.
>
> **Deliver:** rollback now; shadow mode with load reporting, randomized online comparison on correct resolution within deadline, guardrails, sample size planning and realistic offline tool stubs within one quarter.
>
> **Evidence to bring to review:** online comparison results by priority, guardrail history, and the offline–online gap by release.
>
> **Escalate immediately if:** a release is promoted without online validation; a guardrail breach is overridden; or the offline–online gap grows across releases.
