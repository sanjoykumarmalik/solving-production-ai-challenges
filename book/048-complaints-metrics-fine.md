# Chapter 48. Customers Complain, but the Metrics Look Fine

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **F4 Evaluation Service** produces quality measures and the **F5 Telemetry and Trace Store** feeds operational dashboards. Customers, meanwhile, express their view of quality through reopened cases, complaints, repeat contacts and payment disputes recorded in the **S4 Customer Case System** and **S6 Payments and Credits**. This chapter addresses dashboards that stay green while those downstream signals rise. It connects downstream outcomes to decision records, turns them into evaluation labels within an agreed lag, and segments them by customer cohort so that quality measures reflect what customers experience.

---

## 48.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

For two months, the platform's quality dashboard showed a stable correct-resolution rate, a stable override rate, and sampled review error rates within target. Over the same period, the customer service team reported more reopened exception cases and more complaints that "the agent closed my case but nothing happened." Payment disputes on orders with delay remedies also rose.

The investigation found that the dashboard's "resolved" meant the workflow closed the case with a decided remedy. Sampled review judged the decision, not the customer's experience. Reopens were recorded in S4 as new contacts linked to the order, not to the original case, so no join connected them to agent decisions. Many reopens came from customers whose rebooked delivery windows were missed by the alternate carrier ([Chapter 43](043-steps-pass-case-fails.md)'s downstream failures), and a cluster came from one region where the notification template used a date format customers misread.

| Item | Detail |
| :--- | :--- |
| Symptom | Reopens, complaints and disputes rise while quality dashboards stay green. |
| Expected behavior | Downstream outcomes are linked to decision records and flow into evaluation labels within an agreed lag; reopen and complaint rates by segment appear on the quality dashboard. |
| Observed behavior | Quality measured at case closure; downstream signals in separate systems with no linkage. |
| Business exposure | Unseen deterioration in customer experience; cost of repeat contacts; disputes and chargebacks; misleading reports to leadership. |
| Urgency | High. |
| Accountable decision-maker | Order exception workflow owner, with the head of customer operations. |
| Recommended first action | Link S4 reopens and complaints and S6 disputes to the originating case and decision; publish rates by segment. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F4 Evaluation Service; F5 Telemetry and Trace Store; F6 Decision Record Ledger; S4; S6. |

---

## 48.2 Diagnosis

### 48.2.1 What "Resolved" Should Mean

| Measure | What it captures | What it misses |
| :--- | :--- | :--- |
| Case closed by workflow | The process ended | Whether the remedy happened and satisfied the customer |
| Decision judged correct by review | The decision matched policy | Execution, communication, customer understanding |
| Remedy in effect in systems of record ([Chapter 43](043-steps-pass-case-fails.md)) | The action happened | Whether the customer was satisfied or confused |
| **No reopen, complaint or dispute within a window** | The customer did not come back | Silent dissatisfaction (partly visible in later behavior) |

The north-star metric ([Chapter 1](001-enterprise-agent-fleet-platform.md)) is correct resolution within deadline. "Correct" must include the absence of downstream signals that the resolution failed, measured within a window long enough for them to appear.

### 48.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No linkage** | Reopens and complaints not joined to decisions. | S4 contacts lack case or decision references. | S4 data model. |
| **Closure-based metrics** | Dashboards count closure, not outcome. | Metric definitions. | F5 dashboards. |
| **Downstream execution failures** | Remedies did not happen as decided. | Reopens on cases with failed rebookings. | S2 delivery outcomes; [Chapter 43](043-steps-pass-case-fails.md) reconciliation. |
| **Communication problems** | Customers misunderstood messages. | Complaint text themes; segment concentration. | S4 complaint text. |
| **Segment concentration** | Problems concentrated in one region, language or channel. | Rates by segment. | Joined data. |
| **Policy itself unpopular** | Decisions are correct but customers dislike policy. | Complaints on correct decisions. | Joined data with review labels. |

The last row matters: some complaints are about policy, not agent quality. Linking them to decisions lets the workflow owner tell the policy owner with evidence.

### 48.2.3 Linking Downstream Outcomes

```sql
-- Downstream outcomes linked to decisions within 30 days, by segment
WITH linked AS (
  SELECT d.decision_id, d.case_id, c.region, c.customer_language, c.contact_channel, c.priority,
         EXISTS (SELECT 1 FROM s4_contacts x
                 WHERE x.order_id = c.order_id
                   AND x.created_at BETWEEN d.decided_at AND d.decided_at + interval '30 days'
                   AND x.topic IN ('delivery', 'refund', 'credit', 'exception')) AS reopened,
         EXISTS (SELECT 1 FROM s4_complaints p
                 WHERE p.order_id = c.order_id
                   AND p.created_at BETWEEN d.decided_at AND d.decided_at + interval '30 days') AS complained,
         EXISTS (SELECT 1 FROM s6_disputes q
                 WHERE q.order_id = c.order_id
                   AND q.created_at BETWEEN d.decided_at AND d.decided_at + interval '60 days') AS disputed
  FROM f6_decisions d
  JOIN k1_cases c ON c.case_id = d.case_id
  WHERE d.step = 'decide-remedy' AND d.decided_at < now() - interval '30 days'
)
SELECT region, customer_language, contact_channel,
       count(*) AS decisions,
       round(100.0 * avg(reopened::int), 2) AS reopen_pct,
       round(100.0 * avg(complained::int), 2) AS complaint_pct,
       round(100.0 * avg(disputed::int), 2) AS dispute_pct
FROM linked
GROUP BY 1, 2, 3
HAVING count(*) >= 200
ORDER BY reopen_pct DESC;
```

Joining by order and time window is a stopgap; the durable fix records the case and decision reference on every downstream contact (Section 48.3.2).

### 48.2.4 How Green Dashboards Hide Problems

> **Calculated expectation, illustrative.** Suppose decision accuracy is 95% and stays there. Suppose 3% of decisions involve a rebooking whose window the alternate carrier misses, and that most of these customers contact the company again. A closure-based dashboard shows 95% throughout. An outcome-based measure shows about 95% − 3% ≈ 92% of cases resolved without a downstream failure, if the two problems do not overlap. If the carrier's miss rate rises to 6% during a busy period, the closure dashboard still shows 95%, while the outcome measure falls to about 89%. A drop of six points in customer-experienced quality would be invisible. The rates are assumptions for illustration.

The arithmetic shows why the dashboards must measure outcomes. Every failure that happens after the decision, in execution, in delivery or in the customer's understanding, sits outside a closure-based metric, however accurate the decisions are.


---

## 48.3 Prescriptive Solution

### 48.3.1 Immediate Containment

1. Run the linkage query and publish reopen, complaint and dispute rates by segment alongside existing dashboards.
2. Investigate the top segments: in the incident, the regional date format and missed rebooked windows.
3. Fix the notification template and add a read-back of rebooked delivery outcomes ([Chapter 43](043-steps-pass-case-fails.md)).

### 48.3.2 Durable Fix: Outcome-Linked Labels and Segment Dashboards

**1. Every downstream contact carries a reference.** When a customer contacts customer service about an order with an open or recently closed exception case, S4 records the case and decision identifiers. Complaints and disputes do the same.

**2. Outcome windows are defined.** For each remedy type, the workflow owner defines how long after the decision downstream signals count (for example, 14 days for reopens, 30 days for complaints, 60 days for disputes).

**3. Downstream signals become labels.** A decision followed by a reopen, complaint or dispute within its window is flagged for review. Review determines the cause: decision error, execution failure, communication problem, policy dissatisfaction, or unrelated. The resulting labels flow into the evaluation set ([Chapter 40](040-cannot-tell-agent-better.md)) and into calibration ([Chapter 46](046-confident-and-wrong.md)).

**4. The quality dashboard shows outcome measures by segment.** Correct resolution within deadline is reported with and without downstream signals, and reopen, complaint and dispute rates appear by region, language, channel, priority and tenant ([Chapter 45](045-segments-get-worse-remedies.md) uses the same segments for fairness).

**5. Leading indicators bridge the lag.** Because outcome windows delay labels, the dashboard also shows leading indicators: customer replies to notifications, early contacts within 48 hours, and notification bounce rates.

```mermaid
flowchart LR
    DEC["F6 decision"] --> CLOSE["Case closed"]
    CLOSE --> W["Outcome window<br/>(14 / 30 / 60 days)"]
    S4["S4 contacts and complaints<br/>(with case and decision refs)"] --> JOIN["Outcome linkage"]
    S6["S6 disputes"] --> JOIN
    S2["S2 delivery outcomes"] --> JOIN
    W --> JOIN
    JOIN --> FLAG{"Downstream signal<br/>in window?"}
    FLAG -- "yes" --> REV["Cause review:<br/>decision, execution,<br/>communication, policy, unrelated"]
    REV --> LAB["Outcome-linked labels<br/>to F4 sets and calibration"]
    FLAG -- "no" --> OK["Counted as clean outcome"]
    JOIN --> DASH["Quality dashboard by segment"]
    LAB --> DASH
```

**Figure 48.1 Outcome-linked quality.** Downstream signals become labels and segment measures.

### 48.3.3 Cause Categories and Owners

| Cause | Example | Owner of the fix |
| :--- | :--- | :--- |
| Decision error | Wrong remedy under policy | Workflow team (harness, evaluation) |
| Execution failure | Rebooked window missed by alternate carrier | Workflow team; carrier management |
| Communication problem | Date format misread; vague message | Customer communications; notification harness |
| Policy dissatisfaction | Correct remedy, customer wants more | Policy owner |
| Unrelated | Contact about a different matter | None (excluded) |

### 48.3.4 Lag and How to Live With It

> **Calculated expectation, illustrative.** With a 30-day complaint window, a release on day 0 has full complaint labels for its first day's decisions on day 30, and for its first two weeks' decisions on day 44. If the release decision must happen within two weeks ([Chapter 42](042-offline-improved-resolution-fell.md)), complaint labels cannot gate it. Leading indicators can: if historically about 60% of eventual complaints arrive within 7 days, a 7-day early-complaint rate gives a partial but timely signal. The 60% share is an assumption; each organization measures its own arrival curve.

| Signal | Typical lag (assumed) | Use |
| :--- | :--- | :--- |
| Customer reply to notification | Hours | Leading indicator for communication problems |
| Early contact (48 hours) | 2 days | Leading indicator for execution and communication |
| Reopen (14 days) | 2 weeks | Outcome label; post-release monitoring |
| Complaint (30 days) | 1 month | Outcome label; quarterly quality |
| Dispute (60 days) | 2 months | Outcome label; financial risk |

### 48.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| S4 changes needed | Case references on contacts | Small schema change with high value |
| Cause review effort | Reviewers classify flagged cases | Sample when volume is high |
| Lagged labels | Slow feedback | Leading indicators; release monitoring windows |
| Segment data handling | Access controls for analytics | Same controls as fairness monitoring ([Chapter 45](045-segments-get-worse-remedies.md)) |

### 48.3.6 Residual Risk

- Dissatisfied customers who do not contact the company are invisible; churn analysis is beyond this chapter but complements it.
- Linkage depends on representatives recording references correctly; automatic linking by order reduces this dependency.
- Some downstream signals have causes outside the exception workflow.

### 48.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Customer feedback survey exists after resolution | Include survey results as another outcome signal, with care for response bias. |
| Very low contact volume | Longer aggregation windows to reach meaningful counts per segment. |
| Disputes handled by an external processor | Obtain dispute data feeds with order references. |

### 48.3.8 The Decision Leadership Must Make

1. **Redefine "resolved"** on leadership dashboards to include the absence of downstream signals within agreed windows.
2. **Require downstream linkage** in S4 and S6 for exception cases.
3. **Assign owners** for each cause category.

---

## 48.4 Engineering Execution

### 48.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Linkage query and segment rates | Analytics; platform team (F5) |
| 2 | Fix template and rebooked-window read-back | Workflow team; customer communications |
| 3 | Case and decision references in S4 and S6 | S4 and S6 owners |
| 4 | Outcome windows per remedy | Workflow owner |
| 5 | Flagging and cause review workflow | Evaluation lead; customer operations |
| 6 | Outcome labels into F4 | Platform team |
| 7 | Segment quality dashboard with leading indicators | Platform team (F5) |

### 48.4.2 Outcome Label Record

```json
{
  "decision_id": "dec-…",
  "case_id": "case-…",
  "signals": [
    {"type": "reopen", "source": "S4", "at": "2026-12-03T10:12:00Z", "days_after_decision": 4},
    {"type": "complaint", "source": "S4", "at": "2026-12-09T16:40:00Z", "days_after_decision": 10}
  ],
  "cause_review": {
    "cause": "execution_failure",
    "detail": "alternate carrier missed rebooked window",
    "reviewer_role": "customer-operations-senior",
    "reviewed_at": "2026-12-11T09:00:00Z"
  },
  "label_for_eval": {"resolution_correct": false, "decision_correct": true},
  "segments": {"region": "region-b", "language": "lang-2", "channel": "app", "priority": "P2"}
}
```

`decision_correct` and `resolution_correct` are separate: the decision can be right while the resolution failed, which points the fix at execution rather than at the agent.

### 48.4.3 Segment Alerting

```python
"""Alert when a segment's downstream rate departs from the overall rate."""
from math import sqrt


def segment_alerts(rows, metric, min_n=200, z_alert=3.0):
    """rows: [{'segment': str, 'n': int, metric: float (share)}]"""
    total_n = sum(r["n"] for r in rows)
    overall = sum(r[metric] * r["n"] for r in rows) / total_n
    alerts = []
    for r in rows:
        if r["n"] < min_n:
            continue
        se = sqrt(overall * (1 - overall) / r["n"])
        z = (r[metric] - overall) / se if se else 0.0
        if z >= z_alert:
            alerts.append({"segment": r["segment"], metric: round(r[metric], 4),
                           "overall": round(overall, 4), "z": round(z, 2)})
    return alerts
```

### 48.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Dashboard definition of resolved | Includes downstream signals within windows |
| Segment alerts | Weekly; z-score threshold and minimum sample per segment |
| Cause review | All flagged tier 1 cases; sample for others |
| Release monitoring | Leading indicators watched for two weeks after each release |

```mermaid
sequenceDiagram
    autonumber
    participant CU as Customer
    participant S4 as S4 Case system
    participant F5 as F5 Linkage
    participant RV as Cause reviewer
    participant F4 as F4 Evaluation

    CU->>S4: contact about delayed order
    S4->>S4: record case and decision reference
    S4->>F5: contact event
    F5->>F5: link to decision within window
    F5->>RV: flagged decision
    RV-->>F4: cause and outcome-linked label
    F4->>F4: update evaluation set and calibration
```

**Figure 48.2 From customer contact to evaluation label.**

### 48.4.5 Runbook: Segment Reopen Alert

| Step | Action |
| :--- | :--- |
| 1 | Confirm the segment's sample size and that the alert persists for two consecutive periods |
| 2 | Sample flagged cases from the segment and classify causes |
| 3 | If communication: check templates, language and format for that segment |
| 4 | If execution: check carrier or system performance for the segment's region |
| 5 | If decision: check fairness tests ([Chapter 45](045-segments-get-worse-remedies.md)) and evaluation coverage for the segment ([Chapter 40](040-cannot-tell-agent-better.md)) |
| 6 | Track the fix's effect with leading indicators, then confirm with lagging ones |


---

## 48.5 Verification

### 48.5.1 Reproducible Test

1. **Linkage completeness:** sample S4 contacts about orders with recent exception cases; confirm references are present in at least the target share.
2. **Label flow:** confirm that flagged decisions produce cause-reviewed labels in F4 within the agreed lag.
3. **Alert test:** inject a synthetic segment with elevated reopen rate; the alert fires.

### 48.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| S4 contacts on exception orders with case references | At or above target (example: 95%) |
| Outcome-linked labels in F4 | Within agreed lag of window close |
| Segment reopen and complaint rates on quality dashboard | Present and current |
| Flagged tier 1 decisions with cause review | 100% |

### 48.5.3 Sign-Off Evidence

- Linkage completeness report.
- Segment dashboard with leading and lagging indicators.
- Cause review summary for the incident period.

### 48.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Reopen and complaint rates by segment | Segment departs from overall beyond threshold |
| Early-contact rate after releases | Rise within two weeks |
| Share of flagged cases by cause | Shift (new problem class) |
| Linkage completeness | Below target |

---

## 48.6 Leadership Directive

> **Directive: measure quality by what customers experience after the case closes, linked to the decisions that caused it, by segment.**
>
> **Owner:** Order exception workflow owner, with the head of customer operations.
>
> **Deliver:** linkage query, segment rates and the incident fixes now; case references in S4 and S6, outcome windows, cause review, outcome-linked labels and a segment dashboard with leading indicators within one quarter.
>
> **Evidence to bring to review:** reopen, complaint and dispute rates by segment, cause breakdown, and linkage completeness.
>
> **Escalate immediately if:** downstream rates rise while closure-based metrics stay flat; a segment departs from the overall rate; or linkage completeness falls below target.
