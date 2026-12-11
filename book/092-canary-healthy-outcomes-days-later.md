# Chapter 92. The Canary Looked Healthy, but Wrong Outcomes Arrived Days Later

> **Context in brief.** Part XI turns to release engineering, fleet operations and team ownership. Its first problem is time. The **F3 Release and Configuration Service** of the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) rolls out behavior bundles through a canary: a small share of traffic gets the new version, and if the canary's signals are healthy, rollout continues. Many of the outcomes that matter for exception handling (a customer contacting again, a refund reversed, a parcel not arriving after rebooking) appear days after the decision, long after a canary of hours has passed. This chapter decides canary duration, the leading indicators a canary can rely on, and the holdback cohort that confirms delayed outcomes before the old version is retired.

---

## 92.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A new behavior bundle shortened the agent's customer messages and changed how it explained rebooking options. The 24-hour canary at 5% of traffic showed unchanged latency, error rate, correctness on sampled review and action mix, and a slightly higher resolution rate. Rollout completed on day two. Over the following week, the share of customers who contacted the company again within seven days of a resolved case rose from about 8% to about 10%. The shorter messages omitted the new delivery window, and customers called to ask for it. By the time the rise was visible, the old bundle had been retired from every cohort, and there was no group to compare against: the rise might have been the release, or the week's case mix.

| Item | Detail |
| :--- | :--- |
| Symptom | Canary passes; the outcome that matters worsens days later. |
| Expected behavior | Canary uses leading indicators validated against outcomes; a holdback cohort on the previous version confirms delayed outcomes before full retirement. |
| Observed behavior | Canary on operational and immediate quality signals only; no holdback; old version retired on day two. |
| Business exposure | Higher contact volume and cost; customer dissatisfaction; uncertain attribution. |
| Urgency | Medium; affects every release whose effects are delayed. |
| Accountable decision-maker | Head of AI, with the business owner of each workflow. |
| Recommended first action | Keep a small holdback on the previous bundle for every behavior release. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F3 Release and Configuration Service; F4 Evaluation Service; F5; S4 Case system. |

---

## 92.2 Diagnosis

### 92.2.1 Signals by Delay

| Signal | Available after | Measures |
| :--- | :--- | :--- |
| Latency, errors, action mix | Minutes | Operation and behavior distribution |
| Automated checks, sampled review | Hours to days | Decision correctness as judged now |
| Customer reply in the same case | Hours | Immediate acceptance or dispute |
| Repeat contact within 7 days | 7 days | Whether the resolution actually resolved |
| Refund reversal, chargeback | Weeks | Whether the remedy held |
| Delivery after rebooking | Days | Whether the action achieved its purpose |

A canary of 24 hours sees only the first two rows and part of the third. The outcome that worsened in the incident belongs to the fourth row.

### 92.2.2 Leading Indicators Must Be Validated

A leading indicator is a fast signal that moves when the delayed outcome will move. "Message length fell" is not a leading indicator unless shorter messages have been shown to raise repeat contact. Candidate indicators are validated against history: for past releases and incidents where the delayed outcome changed, did the indicator move in the same direction within the canary window?

| Candidate leading indicator | Plausible link to repeat contact | Validation |
| :--- | :--- | :--- |
| Same-case customer follow-up within 24 hours | Confusion shows up first in the same case | Check correlation with 7-day repeat contact across past releases |
| Message contains required facts (delivery window, reference) | Missing facts cause calls | Automated check; compare with past outcomes |
| Sampled-review "clarity" judgment | Reviewers can spot unclear messages | Calibrate against outcomes |
| Resolution rate | Can rise when messages are less complete | Not a valid leading indicator for this outcome |

In the incident, a required-facts check on messages would have failed in the canary. Resolution rate, used as reassurance, moved in the wrong direction.

### 92.2.3 Holdback Power

*Calculated expectation, illustrative, using assumption A1 (17,280 decisions a day), an assumed current 7-day repeat-contact rate of 8%, and a two-sided test at 5% significance. Code below.*

| Holdback share | Enrollment days | Holdback cases | Power to detect 8.0% → 8.5% | 8.0% → 9.0% | 8.0% → 10.0% |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2% | 7 | 2,419 | 0.14 | 0.43 | 0.95 |
| 2% | 14 | 4,838 | 0.24 | 0.72 | 1.00 |
| 5% | 7 | 6,048 | 0.29 | 0.80 | 1.00 |
| 5% | 14 | 12,096 | 0.51 | 0.98 | 1.00 |
| 10% | 7 | 12,096 | 0.48 | 0.97 | 1.00 |
| 10% | 14 | 24,192 | 0.77 | 1.00 | 1.00 |

```python
"""Holdback power: detect a rise in 7-day repeat-contact rate (two-proportion z-test)."""
import math


def norm_sf(z):
    return 0.5 * math.erfc(z / math.sqrt(2))


PER_DAY = 12 * 60 * 24          # decisions per day at baseline (A1)
P_OLD = 0.08                    # repeat-contact rate under current bundle (assumption)
Z_CRIT = 1.96                   # two-sided 5%
for hold in (0.02, 0.05, 0.10):
    for days in (7, 14):
        n_h = hold * PER_DAY * days
        n_t = (1 - hold) * PER_DAY * days
        for p_new in (0.085, 0.09, 0.10):
            se = math.sqrt(P_OLD * (1 - P_OLD) / n_h + p_new * (1 - p_new) / n_t)
            power = norm_sf(Z_CRIT - (p_new - P_OLD) / se)
            print(f"holdback {hold:.0%}, {days:2d} d, holdback n {n_h:7.0f}: "
                  f"{P_OLD:.1%} -> {p_new:.1%} power {power:.2f}")
```

A 5% holdback for 7 days of enrollment detects the incident's rise (8% to 10%) with near certainty, and a one-point rise with power 0.80. A half-point rise needs a larger or longer holdback. Because the outcome is measured 7 days after each decision, results for 7 days of enrollment are complete on day 14. The model treats decisions as independent; customers with several cases make the effective sample somewhat smaller.

### 92.2.4 Competing Explanations for a Post-Rollout Outcome Change

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **The release** | New bundle worsens outcomes | Holdback differs from treatment | Holdback comparison |
| **Case mix** | Different exceptions this week | Holdback moved equally | Holdback comparison; X1 mix |
| **External event** | Carrier or seasonal effect | Both cohorts moved | Holdback comparison |
| **Measurement change** | Contact classification changed | Change in S4 categorization | S4 release log |

Without a holdback, the first three rows cannot be told apart.

### 92.2.5 Evidence Query

```sql
-- 7-day repeat contact by bundle cohort for cases resolved in the window
SELECT c.bundle_version,
       count(*) AS resolved,
       avg(CASE WHEN EXISTS (
             SELECT 1 FROM s4_contacts k
             WHERE k.customer_id = c.customer_id
               AND k.ts > c.resolved_ts AND k.ts <= c.resolved_ts + interval '7 days')
           THEN 1.0 ELSE 0.0 END) AS repeat_contact_7d
FROM cases c
WHERE c.resolved_ts BETWEEN :start AND :end - interval '7 days'
GROUP BY c.bundle_version;
```

### 92.2.6 Why Not Simply a Longer Canary

A canary of 5% held for 14 days would collect the same comparison data as a 5% holdback, with the proportions reversed. Statistically the two are similar: the smaller group limits power either way. The differences are in risk and benefit.

| Design | Customers exposed to an unknown regression for two weeks | Customers waiting for an improvement for two weeks |
| :--- | :--- | :--- |
| Long canary (5% new, 95% old) | 5% | 95% |
| Holdback (95% new, 5% old) | 95% | 5% |

The holdback is the better choice when the canary's fast signals and leading indicators give reasonable confidence, which is the common case: most customers get the improvement, and the holdback catches the rare delayed regression. The long canary is the better choice for releases with high potential harm and weak leading indicators, such as a change in remedy policy, where exposing 95% of customers to an unconfirmed effect is not acceptable. The rollout policy names which design applies to which kind of change.

---

## 92.3 Prescriptive Solution

### 92.3.1 Immediate Containment

1. Restore the previous bundle for a holdback cohort now, to measure the effect.
2. If the holdback confirms the regression, roll back ([Chapter 93](093-rollback-prompt-not-behavior.md)) and remediate customer communication.
3. Add a required-facts check to message outputs.

### 92.3.2 Durable Fix: Staged Rollout With Leading Indicators and Holdback

**1. Rollout stages.**

| Stage | Traffic on new bundle | Duration | Gate |
| :--- | :--- | :--- | :--- |
| Canary | 5% | 24 hours | Operational signals; action mix; automated checks; validated leading indicators |
| Expansion | 95% | Until outcome window closes | Leading indicators; sampled review ([Chapter 82](082-agent-up-but-quietly-wrong.md)) |
| Holdback | 5% remains on previous bundle | 7 days enrollment plus 7 days outcome window | Delayed outcome comparison |
| Retirement | 100% | After holdback gate passes | Previous bundle archived, still restorable |

**2. Leading indicators are validated** per workflow against past outcome changes, and reviewed when they fail to predict.

**3. Holdback assignment is random and sticky.** Cases are assigned to cohort by a hash of the customer, so a customer's cases stay in one cohort and comparisons are not contaminated.

**4. Holdback size is chosen by power.** The workflow owner states the smallest outcome change that matters; the holdback size and duration are set from the power calculation.

**5. Releases that cannot be held back** (a legal policy change that must apply to all customers) are marked as such, and their outcome change is measured against the pre-release period instead, with that weakness recorded.

```mermaid
flowchart LR
    R["New bundle"] --> C["Canary 5%<br/>24 h<br/>fast signals and<br/>leading indicators"]
    C -->|pass| E["Expansion 95%"]
    C -->|fail| RB["Roll back"]
    E --> H["Holdback 5% on previous bundle<br/>14 days"]
    H --> O{"Delayed outcomes<br/>new vs holdback"}
    O -->|no material difference| RT["Retire previous bundle"]
    O -->|worse| RB
```

**Figure 92.1 Staged rollout with holdback.**

```mermaid
gantt
    title Release timeline in days
    dateFormat X
    axisFormat %s
    section Rollout
    Canary 5 percent            :a1, 0, 1
    Expansion 95 percent        :a2, 1, 14
    section Holdback
    Holdback enrollment         :b1, 1, 8
    Outcome window closes       :b2, 8, 15
    section Decision
    Holdback gate and retirement :milestone, 15, 0
```

**Figure 92.2 Release timeline.** Retirement waits for the outcome window of the last holdback enrollment.

### 92.3.3 Overlapping Releases

With a two-week holdback, a team releasing weekly has two releases in flight. Each release's holdback compares the new bundle with its immediate predecessor; the cohorts must be nested, or releases batched, so that comparisons stay clean. Many teams batch behavior changes into a weekly train to keep this manageable.

### 92.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Holdback on old bundle | 5% of customers do not get improvements for two weeks | Size chosen by need; urgent fixes exempt |
| Two bundles in production | Operational complexity | F3 supports concurrent bundles by cohort |
| Slower retirement | Old versions live longer | Archived and restorable anyway ([Chapter 93](093-rollback-prompt-not-behavior.md)) |
| Leading indicator validation | Analysis effort | Reused across releases |

### 92.3.5 Residual Risk

- Outcomes slower than the holdback window (chargebacks after weeks) are not covered; they are tracked by period comparison.
- Small regressions below the holdback's power pass; sampled review and leading indicators remain the defense.
- A fix shipped to all customers urgently has no holdback; its effects are measured less reliably.

### 92.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Low volume | Longer holdbacks or larger shares; or period comparisons with caveats. |
| Outcomes immediate | Canary alone may suffice. |
| Regulatory requirement to treat customers identically | No holdback for that change; pre-release evaluation carries more weight. |

### 92.3.7 The Decision Leadership Must Make

1. **Approve holdbacks** as standard for behavior releases, including that some customers receive the previous version for two weeks.
2. **Name the delayed outcomes** each workflow is judged on, and the smallest change that matters.
3. **Fund leading-indicator validation.**

---

## 92.4 Engineering Execution

### 92.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Cohort assignment by customer hash in F3 | Release team |
| 2 | Concurrent bundles by cohort | Release team; harness team |
| 3 | Outcome metrics by bundle version | Evaluation team; data team |
| 4 | Leading indicator validation | Evaluation team |
| 5 | Holdback gate in release pipeline | Release team |

### 92.4.2 Rollout Policy

```yaml
rollout_policy:
  workflow: carrier_delay_exceptions
  stages:
    canary: {share: 0.05, hours: 24,
             gates: [operational, action_mix, automated_checks, leading_indicators]}
    expansion: {share: 0.95}
    holdback: {share: 0.05, enrollment_days: 7, outcome_window_days: 7,
               assignment: hash(customer_id), sticky: true}
  leading_indicators:
    - same_case_followup_24h
    - required_facts_present
  delayed_outcomes:
    - name: repeat_contact_7d
      min_detectable_change: 0.01
      test: two_proportion
      alpha: 0.05
  retire_previous_after: holdback_gate_pass
  exemptions: [urgent_fix, legal_change]   # recorded with reason
```

### 92.4.3 Holdback Gate

```python
"""Compare a delayed outcome between new bundle and holdback."""
import math


def holdback_gate(new_hits, new_n, old_hits, old_n, max_harm=0.0, z_crit=1.96):
    p_new, p_old = new_hits / new_n, old_hits / old_n
    se = math.sqrt(p_new * (1 - p_new) / new_n + p_old * (1 - p_old) / old_n)
    diff = p_new - p_old                       # positive is worse for repeat contact
    lower = diff - z_crit * se
    return {"diff": round(diff, 4), "lower_bound": round(lower, 4),
            "pass": lower <= max_harm}         # fail only if clearly worse
```

The gate fails when the new bundle is worse with confidence. A team that wants stronger assurance can require the upper bound to be below a tolerated harm instead, at the cost of larger holdbacks.

### 92.4.4 Runbook: Holdback Result

1. On day 15, run the gate for each delayed outcome.
2. If the gate fails, roll back the release ([Chapter 93](093-rollback-prompt-not-behavior.md)) and open triage ([Chapter 88](088-model-prompt-data-or-tool.md)).
3. If it passes, retire the previous bundle and archive it.
4. Record result, sizes and confidence interval in the release record.

---

## 92.5 Verification

### 92.5.1 Reproducible Test

1. Replay the incident's release history with a holdback: assign 5% of customers to the old bundle in a simulation using recorded outcomes, or run a seeded release that degrades a delayed outcome in a limited cohort.
2. Confirm the canary's leading indicators flag it, or the holdback gate fails.
3. Validate leading indicators against past releases.

### 92.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Canary gates use validated leading indicators | Each indicator validated against past outcome changes |
| Holdback cohort for behavior releases | Every release unless exempted with reason |
| Previous bundle retired only after holdback gate | 100% |
| Seeded delayed-outcome regression | Detected by leading indicator or holdback before retirement |

### 92.5.3 Sign-Off Evidence

- Leading indicator validation report.
- Release records with holdback results.
- Seeded test report.

### 92.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Releases retired without holdback result | Any |
| Exemptions | Any; reviewed monthly |
| Leading indicator failing to predict outcome | Review validity |
| Holdback contamination (customers in both cohorts) | Above 1% |

### 92.5.5 What the Test Does Not Prove

The holdback detects outcome changes of the size it was powered for, over its window. It cannot detect small or very delayed effects, and it measures the release against its predecessor, not against an ideal. Long-run drift across many releases, each passing its own holdback, is measured by the fleet-level value measurement of [Chapter 102](102-is-the-agent-fleet-worth-it.md).

---

## 92.6 Leadership Directive

> **Directive: no previous behavior version is retired until delayed outcomes confirm the new one is not worse.**
>
> **Owner:** Head of AI, with the business owner of each workflow.
>
> **Deliver:** holdback for the next release now; cohort assignment, outcome metrics, validated leading indicators and the holdback gate within one quarter.
>
> **Evidence to bring to review:** holdback results per release, exemptions, leading indicator validity.
>
> **Escalate immediately if:** a release is retired without its holdback result; a holdback gate fails; or a delayed outcome worsens with no holdback in place.
