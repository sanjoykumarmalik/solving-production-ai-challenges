# Chapter 102. Is the Agent Fleet Worth It?

> **Context in brief.** The last chapter answers the question the board eventually asks about the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)): is it worth what it costs? The earlier chapters of Part XII made cost measurable per case ([Chapter 98](098-cost-of-one-resolution.md)), comparable across models ([Chapter 99](099-cheaper-model-increased-total-cost.md)), controllable ([Chapter 100](100-token-spend-faster-than-volume.md)) and attributable to tenants ([Chapter 101](101-charge-tenants-for-ai-usage.md)). Value is harder, because it is the difference between what happened and what would have happened without the fleet. This chapter commits to a value measurement method with a control group, a holdout or a staggered rollout, measuring incremental effect on business outcomes in the order system (S1) and elsewhere, using **F7 Cost Metering and Attribution** for cost and the **F4 Evaluation Service** for quality, with stated confidence.

---

## 102.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A year after launch, the board asked for evidence of value. The program presented a before-and-after comparison: average handling cost per exception had fallen, resolution time had fallen, and customer satisfaction scores had risen. A board member pointed out that the same year had seen a quieter carrier season, a new customer-service tool for human agents, and a change in which exceptions were routed to the program at all. Every number could be explained without the agents. The program could not separate its effect from everything else that had changed, and the board deferred the next year's expansion.

| Item | Detail |
| :--- | :--- |
| Symptom | The board asks for evidence of business value; before-and-after comparisons are not credible. |
| Expected behavior | A control group (holdout or staggered rollout) measures incremental effect on cost and outcomes, with stated confidence, continuously. |
| Observed behavior | Before-and-after comparison confounded by season, other initiatives and scope changes. |
| Business exposure | Investment decisions without evidence; expansion deferred or made on faith. |
| Urgency | High for any program seeking continued investment. |
| Accountable decision-maker | Chief executive sponsor, with the chief financial officer and head of AI. |
| Recommended first action | Establish a persistent holdout of cases handled by the previous process. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F7 Cost Metering and Attribution; F4 Evaluation Service; S1 Order management system; S4 Case system. |

---

## 102.2 Diagnosis

### 102.2.1 Why Before-and-After Fails

| Change in the same period | Effect on before-and-after comparison |
| :--- | :--- |
| Quieter carrier season | Fewer and simpler exceptions; costs and times fall anyway |
| New tool for human agents | Human baseline improves; or the comparison mixes both |
| Scope change (which cases go to the agents) | Different case mix before and after |
| Measurement changes (survey design, contact classification) | Metrics shift without real change |
| Regression to the mean after a bad year | Improvement that would have happened anyway |

A control group handles all of these at once: it experiences the same season, tools, scope and measurement, without the fleet.

### 102.2.2 Two Designs

| Design | How it works | Strength | Weakness |
| :--- | :--- | :--- | :--- |
| Persistent holdout | A random share of cases (by customer hash) is handled by the previous process | Cleanest comparison; continuous | Some customers do not get the benefit; previous process must be maintained |
| Staggered rollout | The fleet is introduced to regions or tenants at different times; compare those with and without, before and after (difference-in-differences) | No permanent holdout; natural for new workflows | Requires similar trends across groups; groups are few |

For an operating fleet, a small persistent holdout is the default; for a new workflow or tenant, a staggered rollout measures its first effect.

### 102.2.3 What a Holdout Can Measure

*Calculated expectation, illustrative. A 5% holdout for 90 days at assumption A1 gives 77,760 holdout cases and 1,477,440 fleet cases. The differences below are assumed values; the intervals are what a holdout of this size would give if the true differences were as assumed. Code below.*

| Outcome | Fleet | Holdout (previous process) | Difference | 95% interval |
| :--- | :--- | :--- | :--- | :--- |
| Cost per case (units, sd 1.5 per case) | 2.00 | 3.00 | −1.000 | −1.011 to −0.989 |
| Correct resolution | 0.95 | 0.94 | +0.010 | +0.008 to +0.012 |
| 7-day repeat contact | 0.080 | 0.090 | −0.010 | −0.012 to −0.008 |
| P1 within 2-hour deadline (A4) | 0.97 | 0.90 | +0.070 | +0.065 to +0.075 |

```python
"""Holdout measurement of incremental value: estimates with 95% intervals (illustrative)."""
import math

PER_DAY, DAYS, HOLD = 17_280, 90, 0.05           # A1 volume; 90-day holdout of 5%
n_h = PER_DAY * DAYS * HOLD
n_t = PER_DAY * DAYS * (1 - HOLD)

# assumed true values: treatment (agent fleet) vs holdout (previous process)
COST_T, COST_H, COST_SD = 2.00, 3.00, 1.5       # cost units per case, sd per case
SUCC_T, SUCC_H = 0.95, 0.94                      # correct resolution rate
REPEAT_T, REPEAT_H = 0.080, 0.090                # 7-day repeat contact
P1_T, P1_H = 0.97, 0.90                          # P1 resolved within deadline
P1_SHARE = 0.20                                  # A4

def diff_prop(p1, n1, p2, n2):
    se = math.sqrt(p1 * (1 - p1) / n1 + p2 * (1 - p2) / n2)
    d = p1 - p2
    return d, d - 1.96 * se, d + 1.96 * se

se_cost = math.sqrt(COST_SD**2 / n_t + COST_SD**2 / n_h)
d_cost = COST_T - COST_H
print(f"holdout cases {n_h:,.0f}, treatment cases {n_t:,.0f}")
print(f"cost per case diff {d_cost:+.3f} [{d_cost - 1.96*se_cost:+.3f}, {d_cost + 1.96*se_cost:+.3f}]")
for name, a, b, share in (("correct resolution", SUCC_T, SUCC_H, 1.0),
                          ("repeat contact 7d", REPEAT_T, REPEAT_H, 1.0),
                          ("P1 within deadline", P1_T, P1_H, P1_SHARE)):
    d, lo, hi = diff_prop(a, n_t * share, b, n_h * share)
    print(f"{name:20s} diff {d:+.4f} [{lo:+.4f}, {hi:+.4f}]")
```

At this volume, a 5% holdout measures differences of a point or less with narrow intervals. Statistical precision is not the hard part. The hard parts are keeping the comparison clean (102.2.4) and agreeing in advance what each outcome is worth (102.3.3).

### 102.2.4 Threats to a Clean Comparison

| Threat | What happens | Guard |
| :--- | :--- | :--- |
| Contamination | Holdout cases receive fleet help indirectly (shared tools, agent drafts used by humans) | Holdout process defined and audited |
| Selective routing | Easy cases sent to the fleet, hard ones to humans, outside randomization | Assignment by customer hash before routing |
| Neglected holdout | Previous process degrades because attention moved | Holdout process has an owner and objectives |
| Novelty or learning effects | Early effects differ from steady state | Measure continuously, not once |
| Spillover to customers | Customers with cases in both groups | Assignment by customer, not by case |

### 102.2.5 Competing Explanations for Measured Value

| Candidate explanation | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Fleet effect** | Agents improve outcomes | Holdout difference persists | F7, F4 by cohort |
| **Season or market** | External change | Both groups moved together | Cohort trends |
| **Other initiatives** | New tools for humans | Holdout improved too | Holdout trend |
| **Assignment flaw** | Groups not comparable | Pre-period differences between groups | Balance checks |

### 102.2.6 Evidence Query

```sql
-- Outcomes by value cohort for the quarter
SELECT c.value_cohort,                          -- 'fleet' or 'holdout', by customer hash
       count(*) AS cases,
       avg(c.cost_total) AS cost_per_case,
       avg(CASE WHEN c.resolved_correctly THEN 1.0 ELSE 0.0 END) AS correct_rate,
       avg(CASE WHEN c.repeat_contact_7d THEN 1.0 ELSE 0.0 END) AS repeat_contact,
       avg(CASE WHEN c.priority = 'P1' THEN CASE WHEN c.within_deadline THEN 1.0 ELSE 0.0 END END)
         AS p1_within_deadline
FROM f7_case_costs c
WHERE c.resolved_ts BETWEEN :quarter_start AND :quarter_end - interval '7 days'
GROUP BY c.value_cohort;
```

---

## 102.3 Prescriptive Solution

### 102.3.1 Immediate Containment

1. Establish a holdout now, even if small; the next board question should be answered with it.
2. Present past before-and-after figures as unattributed trends, not as fleet value.
3. Agree with finance and business owners which outcomes count and how they are valued.

### 102.3.2 Durable Fix: A Value Measurement Method

**1. A persistent holdout** of a fixed share of customers (for example, 5%), assigned by customer hash, handled by the previous process, with an owner and objectives so it remains a fair comparison.

**2. Staggered rollout for new scope.** New workflows, tenants or regions are introduced in stages with a difference-in-differences analysis and a pre-period trend check.

**3. Pre-registered outcomes and values.** Before the measurement period, the program, finance and business owners agree on the outcomes (cost per successful resolution, repeat contact, P1 deadline adherence, remediation, customer retention where measurable) and the value per unit of each.

**4. Fully loaded costs.** Fleet cost includes per-case cost ([Chapter 98](098-cost-of-one-resolution.md)), shared platform cost and the platform team; the holdout's cost includes its own staff and tools.

**5. Quarterly value statement** with point estimates, intervals, assumptions and threats checked.

**6. The holdout shrinks only by decision.** Ending the holdout ends the ability to measure; it is a recorded leadership decision, usually replaced by periodic short holdouts.

```mermaid
flowchart TD
    A["Customers"] --> H{"Hash assignment"}
    H -->|95%| F["Fleet process"]
    H -->|5%| P["Previous process<br/>(owned, audited)"]
    F --> O["Outcomes: cost, correctness,<br/>repeat contact, P1 deadlines"]
    P --> O
    O --> D["Differences with intervals"]
    V["Pre-registered values<br/>per outcome unit"] --> VS["Quarterly value statement"]
    D --> VS
    C["Fully loaded costs<br/>F7, platform, team"] --> VS
```

**Figure 102.1 Value measurement with a persistent holdout.**

### 102.3.3 An Illustrative Value Statement

*Calculated expectation, illustrative, per month at A1 volume (518,400 cases), using the differences in 102.2.3 and extra assumptions: a repeat contact costs 1.5 units to handle; shared platform cost of 60,000 units ([Chapter 101](101-charge-tenants-for-ai-usage.md)); platform team and evaluation cost of 150,000 units per month.*

| Line | Basis | Units per month |
| :--- | :--- | :--- |
| Direct cost saving | 1.0 unit × 518,400 cases | +518,400 |
| Fewer repeat contacts | 1 point × 518,400 × 1.5 units | +7,776 |
| Shared platform cost | [Chapter 101](101-charge-tenants-for-ai-usage.md) | −60,000 |
| Platform team and evaluation | Assumption | −150,000 |
| **Net measured value** | | **+316,176** |
| P1 deadlines met: about 7,260 more per month (7 points × 103,680 P1 cases) | Valued by business owner | Not in units |

The statement separates what is measured from what is valued. The P1 improvement is measured precisely; its value depends on the business's view of a missed P1 commitment, which the business owner states and owns. A board can disagree with a valuation, but not with a measured difference and its interval.

### 102.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Holdout customers miss improvements | 5% receive the previous process | Small share; previous process maintained well |
| Maintaining the previous process | Cost and staff | Holdout cost is the price of evidence |
| Pre-registration | Less flexibility in choosing metrics | Prevents choosing metrics after seeing results |
| Staggered rollout | Slower expansion | Fewer, clearer decisions |

### 102.3.5 Residual Risk

- Long-run effects (customer retention over years) exceed any holdout window; they are estimated, not measured.
- Valuation of non-cost outcomes is a judgment; sensitivity to it should be shown.
- A holdout cannot measure strategic value (capability, speed of change) that the fleet may provide; that argument is made separately and labeled as such.

### 102.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| No previous process exists (new capability) | Staggered rollout or comparison with a simpler alternative (rules, [Chapter 2](002-demo-agent-replace-workflow.md)). |
| Regulation requires identical treatment | Short, approved holdouts or staggered rollout across units. |
| Very small volume | Longer measurement periods; wider intervals stated plainly. |

### 102.3.7 The Decision Leadership Must Make

1. **Commit to a value measurement method** with a control group, and fund the holdout.
2. **Pre-register outcomes and their values** with finance and business owners.
3. **Use the quarterly value statement** as the basis for expansion decisions.

---

## 102.4 Engineering Execution

### 102.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Customer-hash assignment before routing | Platform team (X1) |
| 2 | Holdout process ownership and objectives | Operations |
| 3 | Outcome measures by cohort | Evaluation team; data team |
| 4 | Fully loaded cost by cohort | Platform team (F7); finance |
| 5 | Pre-registration document | Finance; business owners; head of AI |
| 6 | Quarterly value statement | Finance; head of AI |

### 102.4.2 Value Measurement Plan

```yaml
value_measurement:
  design: persistent_holdout
  assignment: {key: hash(customer_id), holdout_share: 0.05, before_routing: true}
  holdout_process: {owner: operations, objectives: same_as_pre_fleet}
  period: quarterly
  outcomes:
    - {name: cost_per_case, source: f7, value_per_unit: 1.0}
    - {name: correct_resolution, source: f4}
    - {name: repeat_contact_7d, source: s4, value_per_unit: 1.5}
    - {name: p1_within_deadline, source: s1, value: business_owner_statement}
  costs:
    fleet: [f7_per_case, shared_platform, platform_team, evaluation]
    holdout: [staff, tools, remediation]
  checks: [balance_pre_period, contamination_audit, assignment_integrity]
  reporting: {intervals: 0.95, sensitivity: [valuation_low, valuation_high]}
  end_holdout: leadership_decision_recorded
```

### 102.4.3 Balance Check

```python
"""Check that fleet and holdout cohorts were comparable before the fleet launched."""
import math


def balance(pre_fleet, pre_holdout, name, threshold_sd=3):
    # pre_*: (mean, sd, n) of a pre-period metric for customers later in each cohort
    (m1, s1, n1), (m2, s2, n2) = pre_fleet, pre_holdout
    se = math.sqrt(s1**2 / n1 + s2**2 / n2)
    z = (m1 - m2) / se
    return {"metric": name, "diff": round(m1 - m2, 4), "z": round(z, 2), "balanced": abs(z) < threshold_sd}
```

A large pre-period difference means assignment is broken (for example, routing before assignment), and results are not credible until it is fixed.

### 102.4.4 Quarterly Value Review

```mermaid
sequenceDiagram
    autonumber
    participant DATA as Data team
    participant F7 as F7 Cost
    participant FIN as Finance
    participant BO as Business owners
    participant BRD as Board
    DATA->>DATA: outcomes by cohort, intervals, checks
    F7->>FIN: fully loaded costs by cohort
    BO->>FIN: pre-registered values, P1 statement
    FIN->>FIN: value statement with sensitivity
    FIN->>BRD: measured differences, valued lines, net, threats checked
    BRD->>FIN: expansion decision recorded
```

**Figure 102.2 From measurement to board decision.**

### 102.4.5 Runbook: Quarterly Value Statement

1. Confirm assignment integrity and balance checks.
2. Compute outcome differences with intervals; confirm outcome windows are complete.
3. Compute fully loaded costs for both cohorts.
4. Apply pre-registered values; add sensitivity ranges.
5. Document threats checked and any found.
6. Present measured and valued lines separately.

---

## 102.5 Verification

### 102.5.1 Reproducible Test

1. Run an A/A test first: two random cohorts, both on the fleet, for a month. Differences should be within intervals.
2. Run the holdout for a quarter; produce the value statement.
3. Audit holdout process for contamination.

### 102.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Control group in place | Holdout or staggered rollout active |
| A/A test | No significant differences beyond chance |
| Balance checks | Passing |
| Value statement | Differences with stated confidence; measured and valued lines separated |
| Pre-registration | Signed before the measurement period |

### 102.5.3 Sign-Off Evidence

- A/A test report.
- Pre-registration document.
- Quarterly value statement with checks.

### 102.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Holdout share drift | Outside 4.5–5.5% |
| Cases routed before assignment | Any |
| Holdout process objectives | Missed for a month |
| Value statement overdue | Beyond quarter close plus one month |

### 102.5.5 What the Measurement Does Not Prove

A holdout proves the incremental effect of the fleet on the measured outcomes, for the cases and period observed. It does not prove effects the outcomes do not capture, and it does not price outcomes; people do. Its value is that the debate moves from whether there is an effect to what the effect is worth, and that is a debate leadership can resolve.

---

## 102.6 Leadership Directive

> **Directive: the value of the agent fleet is measured against a control group, on pre-registered outcomes, with stated confidence, every quarter.**
>
> **Owner:** Chief executive sponsor, with the chief financial officer and head of AI.
>
> **Deliver:** holdout and pre-registration now; fully loaded costs by cohort, balance checks and the first quarterly value statement within two quarters.
>
> **Evidence to bring to review:** the value statement with intervals, checks and sensitivity.
>
> **Escalate immediately if:** assignment integrity fails; the holdout is ended without a decision; or value is presented without a control group.
