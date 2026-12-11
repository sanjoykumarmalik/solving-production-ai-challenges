# Chapter 82. The Agent Is Up but Quietly Wrong

> **Context in brief.** The Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) has availability and latency objectives (Table 1.12), and its dashboards show them. None of those signals turns red when the agent starts issuing the wrong remedy for a class of exceptions. This chapter treats correctness as a service-level objective in its own right: indicators built from the **F4 Evaluation Service** and the **F5 Telemetry and Trace Store**, an objective with an error budget, and a policy that says what happens when the budget is spent.

---

## 82.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A prompt change intended to shorten responses also removed an instruction about partial deliveries. For about two weeks, the agent treated partially delivered multi-parcel orders as fully delayed and offered the full remedy. Availability was above objective throughout, latency improved, and the resolution rate rose, which was reported as good news. The error surfaced when finance noticed remedy spend rising for one region. Sampled human review had seen some of the wrong decisions, but its results went into a weekly report that nobody had connected to a threshold or an action.

| Item | Detail |
| :--- | :--- |
| Symptom | Correctness degrades while availability and latency look healthy. |
| Expected behavior | Correctness indicators with an objective; budget burn alerts within days; a policy that halts changes and restores correctness. |
| Observed behavior | Correctness measured weekly, reported, never acted on; detection by finance after two weeks. |
| Business exposure | Systematic over-remedy (or under-remedy) at full fleet volume until noticed. |
| Urgency | High; this is the default failure mode of a fleet that measures only operational signals. |
| Accountable decision-maker | Head of AI, with the business owner of the workflow. |
| Recommended first action | Publish a correctness objective and connect sampled review to it. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F4 Evaluation Service; F5 Telemetry and Trace Store; X10 Human Review; F3 Release and Configuration Service. |

---

## 82.2 Diagnosis

### 82.2.1 Why Operational Signals Miss It

| Signal | What it measures | What it says during the incident |
| :--- | :--- | :--- |
| Availability | Requests succeed | Healthy |
| Latency | Requests are fast | Improved |
| Resolution rate | Cases closed without a human | Rose, because wrong remedies need no escalation |
| Error rate | Exceptions and failed calls | Unchanged |

A wrong but well-formed decision is a success to every operational signal. The resolution rate actually moves in the wrong direction: an agent that gives too much away escalates less.

### 82.2.2 Three Layers of Correctness Indicators

| Layer | Indicator | Coverage | Speed | Cost |
| :--- | :--- | :--- | :--- | :--- |
| Automated checks | Share of decisions passing deterministic checks: policy conformance against F2, evidence grounding ([Chapter 13](013-sounds-right-not-in-evidence.md)), remedy within limits | 100% of decisions, but only the errors checks can see | Minutes | Low |
| Sampled review | Share of a random sample judged correct by trained reviewers ([Chapter 44](044-reviewers-approve-without-reading.md)) | All error types, on a sample | Days | Reviewer time |
| Outcome signals | Reversal rate, repeat contact within 7 days, complaint rate | All decisions, lagging | Weeks | Low |

The incident's error, a remedy that was within limits but wrong for a partial delivery, passed every automated check. Only sampled review could see it quickly. Outcome signals saw it, slowly, as spend.

### 82.2.3 How Fast Sampled Review Can Detect a Regression

*Calculated expectation, illustrative, with extra assumptions: a normal error rate of 2%, a regressed error rate of 5%, 200 decisions sampled for review per day, and an alert threshold with at most 2.5% false-alarm probability. Poisson approximation; code below.*

| Window | Sample | Expected errors, normal vs regressed | Alert threshold | False alarm | Detection probability |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 day | 200 | 4 vs 10 | 9 or more | 0.021 | 0.67 |
| 2 days | 400 | 8 vs 20 | 15 or more | 0.017 | 0.90 |
| 3 days | 600 | 12 vs 30 | 20 or more | 0.021 | 0.98 |

```python
"""Detection power of a sampled-review correctness SLI (Poisson approximation)."""
import math


def sf(k, mu):
    """P(X >= k) for X ~ Poisson(mu)."""
    return 1.0 - sum(math.exp(-mu) * mu**i / math.factorial(i) for i in range(k))


BASE_ERR, REGRESSED_ERR, SAMPLE_PER_DAY = 0.02, 0.05, 200
for days in (1, 2, 3):
    n = SAMPLE_PER_DAY * days
    mu0, mu1 = n * BASE_ERR, n * REGRESSED_ERR
    t = next(k for k in range(1000) if sf(k, mu0) <= 0.025)   # false alarm at most 2.5%
    print(f"{days} day(s): sample {n}, expected errors {mu0:.0f} vs {mu1:.0f}, "
          f"alert at >= {t}, false alarm {sf(t, mu0):.3f}, detection {sf(t, mu1):.2f}")
```

At 200 reviews a day, a regression of this size is detected within two to three days with high probability. The incident took two weeks because the same data existed but was not tested against a threshold. Smaller regressions, or regressions confined to one category, need larger or stratified samples (82.3.5).

### 82.2.4 Competing Causes of Quiet Degradation

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Our change** (prompt, policy, tool) | Regression introduced by a release | Onset aligns with a F3 release | Release log |
| **Provider model change** | Behavior shift without our release | Onset without our release; model version metadata ([Chapter 21](021-provider-updated-model.md)) | X6 records |
| **Input drift** | New case mix the agent handles poorly | Error concentrated in new categories | F4 by category |
| **Data change** | Source system or policy content changed | Retrieval or tool output differences | X7, X9 traces |
| **Reviewer drift** | Measurement changed, not the agent | Inter-rater agreement fell ([Chapter 40](040-cannot-tell-agent-better.md)) | Review calibration |

### 82.2.5 Evidence Query

```sql
-- Sampled-review correctness by day and category, with release markers
SELECT date_trunc('day', r.decided_ts) AS day,
       r.category,
       count(*) AS reviewed,
       avg(CASE WHEN r.judged_correct THEN 1.0 ELSE 0.0 END) AS correct_rate,
       max(rel.release_id) FILTER (WHERE rel.ts::date = r.decided_ts::date) AS release_that_day
FROM f4_sampled_reviews r
LEFT JOIN f3_releases rel ON rel.ts::date = r.decided_ts::date
WHERE r.decided_ts BETWEEN :start AND :end
GROUP BY 1, 2
ORDER BY 1, 2;
```

---

## 82.3 Prescriptive Solution

### 82.3.1 Immediate Containment

1. Roll back the change aligned with the onset (F3).
2. Identify affected decisions and remediate under [Chapter 77](077-undo-yesterdays-decisions.md).
3. Connect the existing sampled review to a daily threshold now, before the full objective exists.

### 82.3.2 Durable Fix: A Correctness Objective With an Error Budget

**1. Define the correctness SLI.** The primary indicator is the share of sampled decisions judged correct by calibrated reviewers. Automated-check pass rate and outcome signals are secondary indicators with their own thresholds.

**2. Set the objective.** For example, 98% of consequential decisions correct over a rolling 28-day window. The objective is a business decision: it states how many wrong decisions per thousand the business accepts.

**3. Compute the budget.** *Calculated expectation, illustrative, using assumption A1.* At 12 cases per minute, the fleet makes about 17,280 decisions a day and 483,840 in 28 days. A 2% budget is about 9,700 wrong decisions in the window. In the review sample of 200 a day, it is about 112 errors in 28 days.

**4. Alert on burn rate.** A regression from 2% to 5% wrong burns budget 2.5 times as fast as allowed, exhausting the 28-day budget in about 11 days. Detection in two to three days (82.2.3) spends roughly a fifth to a quarter of the budget.

**5. Adopt an error-budget policy.** The SRE Workbook's example error budget policy states its goals as "Protect customers from repeated SLO misses" and "Provide an incentive to balance reliability with other features", and says that when the budget is exceeded, "we will halt all changes and releases other than P0 issues or security fixes until the service is back within its SLO" [1]. This book adapts that policy to correctness:

| Budget state | Policy |
| :--- | :--- |
| Healthy | Normal releases with evaluation gates (Chapters [20](020-prompt-edit-broke-forty.md) and [49](049-approve-agent-for-release.md)) |
| Burn alert | Investigate within one business day; hold releases to the affected workflow |
| Budget exhausted | Halt behavior changes (prompts, policies, models) to the workflow except fixes; route the affected category to human review if the cause is not found within the agreed time |
| Repeated exhaustion | Leadership review of the workflow's autonomy level ([Chapter 3](003-credit-nobody-authorized.md)) |

```mermaid
flowchart LR
    D["Decisions"] --> A["Automated checks<br/>100%, minutes"]
    D --> S["Random sample<br/>200 per day"]
    D --> O["Outcomes<br/>reversals, repeat contact"]
    S --> R["Calibrated reviewers"]
    A --> F4["F4 correctness SLIs"]
    R --> F4
    O --> F4
    F4 --> B["Error budget<br/>28-day window"]
    B --> P{"Burn rate"}
    P -->|Normal| N["Releases continue"]
    P -->|High| H["Hold releases, investigate"]
    P -->|Exhausted| X["Halt behavior changes<br/>route category to humans"]
```

**Figure 82.1 Correctness indicators feeding the error budget.**

### 82.3.3 Burn-Rate Alerts

| Alert | Condition | Detects | Action |
| :--- | :--- | :--- | :--- |
| Fast | Sampled errors over 2 days above threshold (15 at 400 reviewed) | Regressions of about 2.5× or more | Page workflow owner |
| Slow | Sampled errors over 7 days above 1.5× expected | Smaller sustained regressions | Ticket, investigate this week |
| Automated | Check failure rate above baseline for 30 minutes | Errors checks can see | Page; consider rollback |
| Outcome | Reversal or repeat-contact rate above control limit | Lagging confirmation | Review in weekly quality meeting |

### 82.3.4 Releases and the Budget

Every release to a workflow records its expected effect on correctness from the evaluation gate. After release, the first days of sampled review are compared with that expectation. A release that consumes more budget than its gate predicted is a finding about the evaluation set, not just about the release, and it feeds the evaluation-set maintenance of [Chapter 40](040-cannot-tell-agent-better.md).

```mermaid
sequenceDiagram
    autonumber
    participant F3 as F3 Release
    participant F4 as F4 Evaluation
    participant X10 as Reviewers
    participant OWN as Workflow owner
    F3->>F4: release R with expected correctness
    loop daily
        X10->>F4: sampled judgments
        F4->>F4: compare with expectation and budget
    end
    F4->>OWN: fast burn alert after 2 days
    OWN->>F3: roll back R and hold releases
    F4->>OWN: budget recovering
```

**Figure 82.2 A release that burns budget faster than its gate predicted.**

### 82.3.5 Stratification

A regression confined to one category (partial deliveries in the incident) may be invisible in the overall sample. Sampling is stratified by category, with a minimum per category, and burn rate is computed per category as well as overall. Categories that are rare but high-impact receive a higher sampling rate, with results reweighted for the overall indicator ([Chapter 44](044-reviewers-approve-without-reading.md)).

### 82.3.6 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Review cost | 200 reviews a day at a few minutes each is a part-time team | Reviews also serve calibration and training data |
| Release holds | Slower delivery when budget is low | The policy is the agreed incentive |
| False alarms | About 2% per window at the chosen threshold | Investigation is cheap compared with two weeks of wrong decisions |
| Lagging outcome signals | Slow | Used for confirmation, not detection |

### 82.3.7 Residual Risk

- Errors that reviewers also miss are invisible to the SLI; reviewer calibration ([Chapter 40](040-cannot-tell-agent-better.md)) bounds this.
- A regression in a category too small to sample adequately may take longer to detect.
- An objective set too loose makes the budget meaningless; one set too tight halts releases constantly.

### 82.3.8 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Very low volume workflow | Review a larger share, or all, consequential decisions; budget in counts, not rates. |
| High-impact irreversible decisions | Tighter objective and pre-commit review, not only after-the-fact sampling. |
| Strong automated checks covering most error types | More weight on automated SLI; smaller sample. |

### 82.3.9 The Decision Leadership Must Make

1. **Approve the correctness objective** per workflow, as a business statement of acceptable wrong decisions.
2. **Adopt the error-budget policy**, including the release halt when the budget is exhausted.
3. **Fund the sampled review** at the size that detects the regressions that matter.

---

## 82.4 Engineering Execution

### 82.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Stratified daily sampling and review workflow | Evaluation team; review operations |
| 2 | SLI computation and budget tracking in F4 | Evaluation team |
| 3 | Burn-rate alerts | Observability team |
| 4 | Release hold integration with F3 | Release team |
| 5 | Error-budget policy document signed | Head of AI; business owner |
| 6 | Seeded regression test | Evaluation team |

### 82.4.2 Objective Definition

```yaml
correctness_slo:
  workflow: carrier_delay_exceptions
  sli: sampled_review_correct_rate
  objective: 0.98
  window_days: 28
  sampling:
    per_day: 200
    stratify_by: category
    min_per_category_per_week: 30
  alerts:
    fast:   {window_days: 2, threshold_errors_per_400: 15, action: page_owner}
    slow:   {window_days: 7, multiple_of_expected: 1.5, action: ticket}
  secondary_slis:
    automated_check_pass_rate: {objective: 0.995, window_minutes: 30}
    reversal_rate_7d: {control_limit: "baseline + 3 sigma"}
  policy:
    burn_alert: hold_workflow_releases
    exhausted: halt_behavior_changes_except_fixes
    unresolved_after_days: 3
    then: route_category_to_human_review
```

### 82.4.3 Budget Tracking

```python
"""F4: remaining correctness budget over a rolling window of sampled reviews."""


def budget_status(reviews, objective=0.98):
    n = len(reviews)
    errors = sum(1 for r in reviews if not r["judged_correct"])
    allowed = (1 - objective) * n
    remaining = allowed - errors
    burn = errors / allowed if allowed else float("inf")
    return {"reviewed": n, "errors": errors, "allowed": round(allowed, 1),
            "remaining": round(remaining, 1), "budget_consumed": round(burn, 2)}
```

### 82.4.4 Runbook: Correctness Burn Alert

1. Identify the category and onset; check the release log and provider model metadata.
2. If a release aligns, roll back; if not, check input drift and data changes.
3. Hold releases to the workflow; inform the business owner.
4. If budget is exhausted and cause unknown after the agreed time, route the category to human review.
5. Estimate affected decisions; start remediation ([Chapter 77](077-undo-yesterdays-decisions.md)).
6. Add the failure pattern to the evaluation set and, if possible, to automated checks.

---

## 82.5 Verification

### 82.5.1 Reproducible Test

1. Seed a quality regression in production-like conditions: a release that makes a known category wrong at a known rate, applied to shadow traffic or a limited cohort.
2. Run sampling and review as normal, with reviewers unaware of the seed.
3. Measure time to burn alert, budget consumed, and whether the policy actions happen.

### 82.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Correctness objective published | Per workflow, signed |
| Seeded 2.5× regression | Fast alert within 3 days |
| Policy actions on alert | Release hold applied automatically |
| Budget visible | Dashboard alongside availability |
| Category regression | Detected through stratified sampling |

### 82.5.3 Sign-Off Evidence

- Signed objective and policy.
- Seeded regression report.
- Sampling and stratification design.

### 82.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Budget consumed | Above 50% mid-window |
| Reviews completed per day | Below plan |
| Inter-rater agreement | Below threshold |
| Category with no samples this week | Any |

### 82.5.5 What the Test Does Not Prove

The seeded regression is of a known size, in a known category, with reviewers who can recognize it. A real regression may be smaller, spread across categories, or of a kind reviewers do not recognize as wrong, such as a remedy that is permitted but less fair ([Chapter 45](045-segments-get-worse-remedies.md)). The objective measures what reviewers can judge; evaluation-set coverage and reviewer guidance determine what that is.

---

## 82.6 Leadership Directive

> **Directive: correctness has a published objective, an error budget, and a policy with consequences, shown next to availability.**
>
> **Owner:** Head of AI, with the business owner of each workflow.
>
> **Deliver:** daily threshold on existing sampled review now; full objective, stratified sampling, burn alerts and release integration within one quarter.
>
> **Evidence to bring to review:** budget status per workflow, burn alerts and their resolution, seeded regression results.
>
> **Escalate immediately if:** a workflow exhausts its budget; reviews fall below plan; or a regression is found by finance or customers before the SLI.

---

## References

[1] Thurgood, S. "Example Error Budget Policy." In *The Site Reliability Workbook*, Google. https://sre.google/workbook/error-budget-policy/. Retrieved 2026-12-11.
