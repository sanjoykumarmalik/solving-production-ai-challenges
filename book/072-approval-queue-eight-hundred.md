# Chapter 72. The Approval Queue Is Eight Hundred Cases Deep

> **Context in brief.** The **X10 Human Review and Approval Service** in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) routes high-impact remedies to people, and the **F2 Policy Decision Service** decides which remedies need them. [Chapter 61](061-will-platform-survive-surge.md) identified human approval as the resource with the highest utilization during the surge (1.80) and the slowest to drain. This chapter sets the three levers leadership controls: reviewer staffing from a model, deadline-ordered queues, and a temporary authority policy that changes what needs approval during a declared incident without abandoning oversight.

---

## 72.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

Two and a half hours into the outage, the approval queue passed 800 cases. Twenty reviewers were on shift, each taking about three minutes per approval. The operations manager asked three questions: how many more reviewers are needed, how long until the queue clears, and can some approvals be skipped? Nobody had a staffing model. The approval threshold, remedies above a set value, had been chosen for normal days. During the outage, ordinary shipping-fee refunds for large orders crossed the threshold and joined the queue alongside genuinely unusual remedies. P1 cases waited behind them in arrival order.

| Item | Detail |
| :--- | :--- |
| Symptom | Human review cannot keep up during the surge. |
| Expected behavior | Reviewer staffing follows a model tied to the forecast; queues are deadline-ordered; a pre-approved temporary authority policy reduces approval demand during declared incidents while preserving oversight. |
| Observed behavior | Fixed staffing, arrival-order queue, normal-day thresholds. |
| Business exposure | P1 deadlines missed; offers expiring while waiting ([Chapter 66](066-queue-growing-backlog-or-spiral.md)); reviewer fatigue and errors. |
| Urgency | High. |
| Accountable decision-maker | Head of customer operations, with the chief risk officer for authority changes. |
| Recommended first action | Deadline-order the queue; call in reviewers per the staffing model; activate the temporary authority policy if pre-approved. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X10 Human Review and Approval Service; F2 Policy Decision Service; K8 Approval Contract. |

---

## 72.2 Diagnosis

### 72.2.1 The Staffing Arithmetic

*Calculated expectation, illustrative, using assumption A10 and the [Chapter 61](061-will-platform-survive-surge.md) simulated flow.* Reviewers needed to keep pace equal approval demand per minute times handling time.

| Situation | Approval demand per minute | Reviewers needed to keep pace (× 3 min) | Reviewers on shift (A10) |
| :--- | :--- | :--- | :--- |
| Baseline (A1, 12 cases per min) | 1.2 | 3.6 | 20 |
| Surge, all arrivals reach approval decision (120 per min) | 12.0 | 36 | 20 |
| Surge, flow limited upstream by tokens (108.2 per min, [Chapter 61](061-will-platform-survive-surge.md)) | 10.8 | 32.5 | 20 |

Twenty reviewers are generous at baseline and far short during the surge. Approval demand changes tenfold in minutes; staffing that changes over days cannot follow it without a plan.

### 72.2.2 Simulated Policies

*Simulated result, from the code in 72.4.2, a per-minute fluid model of the approval queue fed by the [Chapter 61](061-will-platform-survive-surge.md) agent-stage flow, using assumption A10. "Temporary authority" assumes, as an additional assumption, that the incident policy reduces the share of cases needing approval from 10% to 6%.*

| Policy | Queue at minute 180 | Peak queue | Queue empties at minute |
| :--- | :--- | :--- | :--- |
| As staffed (20 reviewers, 10%) | 748 | 856 | 359 |
| Call-in: 32 reviewers from minute 60 | 268 | 288 | 233 |
| Temporary authority from minute 30 (6%) | 98 | 125 | 220 |
| Both | 0 | 125 | Before the outage ends |

Each lever alone shrinks the peak by a factor of three or more. Together, the queue never exceeds about two hours of work and clears before the outage ends. Ordering, the third lever, does not change these totals; it decides who waits (72.2.3).

### 72.2.3 P1 Within Deadline

*Calculated expectation, illustrative, using assumptions A4 and A10.* P1 approval demand during the surge is 20% of 12, or 2.4 per minute. Twenty reviewers at three minutes each provide 6.67 per minute, so P1 alone uses about 36% of capacity. Under strict deadline ordering, a P1 approval waits only for the next reviewer to become free, typically well under a minute. Under arrival order, a P1 approval arriving at minute 150 waits behind roughly 620 others, about 93 minutes at 6.67 per minute, on top of the time it already spent in the agent queue ([Chapter 61](061-will-platform-survive-surge.md)).

### 72.2.4 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Staffing below demand** | Expected surge deficit. | Demand × handling time vs. reviewers on shift. | X10; workforce system. |
| **Handling time above plan** | Reviewers slower under stress or with poor evidence. | Measured handling time distribution. | X10 timestamps. |
| **Thresholds tuned for normal days** | Ordinary remedies need approval during surges. | Approval reasons during event. | F2 decision logs. |
| **Arrival-order queue** | Urgent items wait. | Queue ordering. | X10 configuration. |
| **Waste from expired items** | Reviews produce nothing ([Chapter 66](066-queue-growing-backlog-or-spiral.md)). | Waste share. | X10 outcomes. |

### 72.2.5 Why "Approve Faster" Is the Wrong Lever

The instinctive response to a deep queue is to ask reviewers to go faster. *Calculated expectation, illustrative, using assumption A10.* Cutting handling time from three minutes to two would raise capacity from 6.67 to 10 approvals per minute, still below the 10.8 per minute arriving during the surge, so the queue would still grow, more slowly. The cost is less visible: [Chapter 44](044-reviewers-approve-without-reading.md) showed that reviewers under time pressure approve without reading, and a reviewer who approves in a third less time is a reviewer whose approval means less. The three levers in this chapter change demand (temporary authority), capacity (staffing) and who waits (ordering), and none of them asks a person to give less attention to a decision that was put in front of them precisely because it needed attention.

### 72.2.6 Evidence Query

```sql
-- Approval demand, handling time and reasons by 15-minute window
SELECT date_trunc('hour', a.created_at) + interval '15 min' * floor(extract(minute FROM a.created_at) / 15) AS window,
       count(*) AS approvals_requested,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY a.handling_s) / 60 AS median_handling_min,
       count(DISTINCT a.reviewer_id) AS reviewers_active,
       mode() WITHIN GROUP (ORDER BY a.reason_code) AS top_reason
FROM x10_approvals a
WHERE a.created_at BETWEEN :start AND :end
GROUP BY 1
ORDER BY 1;
```

---

## 72.3 Prescriptive Solution

### 72.3.1 Immediate Containment

1. Switch the approval queue to deadline order.
2. Call in reviewers according to the staffing model, starting with those trained on delay remedies.
3. If a temporary authority policy has been pre-approved, activate it through F2 and record the activation.

### 72.3.2 Lever 1: A Staffing Model Tied to the Forecast

The staffing model takes the [Chapter 60](060-forecast-outage-exceptions.md) forecast and the [Chapter 61](061-will-platform-survive-surge.md) flow, multiplies approval demand by measured handling time, and produces reviewers needed per 15-minute interval, with a margin for breaks and handling-time variability. It is used before a forecast event to schedule call-ins, and during the event to adjust them.

| Input | Source |
| :--- | :--- |
| Arrivals and mix | [Chapter 60](060-forecast-outage-exceptions.md) forecast |
| Flow reaching approval | [Chapter 61](061-will-platform-survive-surge.md) simulation |
| Approval share | F2 policy in force (normal or incident) |
| Handling time | Measured from X10 over recent periods, not assumed |
| Shrinkage (breaks, training, handovers) | Workforce data |

### 72.3.3 Lever 2: Deadline-Ordered Queues

The approval queue orders by case deadline, with approval validity ([Chapter 35](035-approval-after-offer-expired.md)) as a second constraint: an item whose offer will expire before a reviewer reaches it is refreshed automatically, not reviewed stale ([Chapter 66](066-queue-growing-backlog-or-spiral.md)). Reviewers do not choose items; X10 assigns the next item.

### 72.3.4 Lever 3: Temporary Authority Policy

A temporary authority policy is a pre-approved change to F2 rules that applies only during a declared incident and expires automatically.

| Element | Example |
| :--- | :--- |
| Trigger | Incident declared by operations lead for a named carrier outage |
| Change | Shipping-fee refunds and rebooking up to a raised value are auto-approved; goodwill credits keep normal thresholds |
| Oversight retained | Post-hoc sampling of auto-approved decisions at a higher rate ([Chapter 44](044-reviewers-approve-without-reading.md)); all decisions recorded ([Chapter 56](056-auditors-ask-why-refund.md)) |
| Limits | Maximum duration; maximum total value per tenant per day |
| Expiry | Automatic at incident close or maximum duration |
| Approval | Pre-approved by chief risk officer; activation recorded |

The policy is designed in calm conditions, not invented during the incident. It changes what needs a person, based on risk, rather than asking people to approve faster.

```mermaid
flowchart TD
    D["Incident declared"] --> A["Activate temporary authority<br/>F2 rule set: incident-v3"]
    A --> F2{"F2: remedy needs approval<br/>under incident rules?"}
    F2 -->|No| AUTO["Auto-approve,<br/>record, sample post-hoc"]
    F2 -->|Yes| Q["X10 queue<br/>deadline order"]
    Q --> R["Reviewers<br/>staffing per model"]
    D --> S["Call-in per staffing model"]
    S --> R
    E["Incident closed or<br/>max duration reached"] --> X["Expire incident rules<br/>automatically"]
```

**Figure 72.1 Three levers during a declared incident.**

### 72.3.5 Reviewer Throughput Under Stress

Handling time is not a constant. Under a surge, evidence may be thinner (fallback carrier data), reviewers are newer (call-ins), and fatigue rises over a long shift. The staffing model uses measured handling time and is updated during the event. X10 presents evidence designed for fast, correct review ([Chapter 44](044-reviewers-approve-without-reading.md)): the policy clause, the case facts, the proposed remedy and its value, in a consistent layout. Reviewer accuracy is sampled during the incident, not only after it, because faster approvals that are wrong are worse than slower ones.

### 72.3.6 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Call-ins | Cost; reviewer availability | Pre-arranged rota; training |
| Temporary authority | More automated decisions without prior review | Limited scope, value caps, post-hoc sampling, expiry |
| Deadline order | Low-priority approvals wait longer | Their deadlines absorb it |
| Measured handling time | Staffing plans change during the event | Fifteen-minute review cadence |

### 72.3.7 Residual Risk

- Temporary authority may approve some remedies a reviewer would have rejected; post-hoc sampling measures how many.
- Call-in reviewers may be less accurate; their decisions are sampled at a higher rate.
- Regulatory oversight requirements may limit what can be auto-approved for high-risk decisions; legal confirms scope ([Chapter 44](044-reviewers-approve-without-reading.md)).

### 72.3.8 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Approval is legally required for a remedy class | That class is excluded from temporary authority. |
| Reviewers can be pooled across business units | Larger pool lowers call-in needs. |
| Approval share is already low | Staffing and ordering levers dominate. |

### 72.3.9 The Decision Leadership Must Make

1. **Approve the staffing model and call-in rota** tied to forecasts.
2. **Pre-approve a temporary authority policy** with scope, limits, sampling and expiry.
3. **Require deadline ordering** for the approval queue.

---

## 72.4 Engineering Execution

### 72.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Deadline ordering and automatic offer refresh in X10 | Review platform team |
| 2 | Staffing model from forecast and measured handling time | Workforce planning; platform analyst |
| 3 | Call-in rota and training | Customer operations |
| 4 | Incident F2 rule set with activation and expiry | Policy engineering; chief risk officer |
| 5 | Post-hoc sampling rates for incident decisions | Quality team |
| 6 | Surge test with reviewer stand-ins and real reviewers | Platform team; operations |

### 72.4.2 Simulation Code

```python
"""Approval queue under staffing and temporary-authority policies (fluid, per minute; illustrative).

Cases reach the approval decision at the Chapter 61 simulated agent-stage flow: 108.2 per min
for 180 min, about 116 per min for the next 22 min while the agent queue drains, then 12 per min.
Base approval share 10% (A10); handling time 3 min; reviewers 20 (A10).
"""


def flow(t):
    if t < 180:
        return 108.2
    if t < 202:
        return 116.0
    return 12.0


def run(reviewers_at, share_at, horizon=900, handle=3.0):
    q, peak, empty, log = 0.0, 0.0, None, {}
    for t in range(horizon):
        q += flow(t) * share_at(t)
        q = max(0.0, q - reviewers_at(t) / handle)
        peak = max(peak, q)
        log[t + 1] = q
        if t >= 180 and empty is None and q < 0.5:
            empty = t + 1
    return round(log[180]), round(peak), empty


POLICIES = {
    "as staffed (20 reviewers, 10%)": (lambda t: 20, lambda t: 0.10),
    "call-in: 32 reviewers from minute 60": (lambda t: 32 if t >= 60 else 20, lambda t: 0.10),
    "temporary authority from minute 30: share 6%": (lambda t: 20, lambda t: 0.06 if 30 <= t < 360 else 0.10),
    "both": (lambda t: 32 if t >= 60 else 20, lambda t: 0.06 if 30 <= t < 360 else 0.10),
}

if __name__ == "__main__":
    for name, (r, s) in POLICIES.items():
        at180, peak, empty = run(r, s)
        print(f"{name}: queue at 180 = {at180}, peak = {peak}, empties at minute {empty}")
```

### 72.4.3 Incident Rule Set

```yaml
f2_rule_sets:
  incident-v3:
    activation:
      requires: incident_declared
      declared_by_role: operations_lead
      preapproved_by: chief_risk_officer
      max_duration_hours: 12
    changes:
      shipping_fee_refund:
        approval_required_above: raised_value     # set by risk, not engineering
      rebooking_alternate_carrier:
        approval_required: false
      goodwill_credit:
        approval_required_above: normal_value     # unchanged
    limits:
      max_auto_approved_value_per_tenant_per_day: set_by_risk
    oversight:
      post_hoc_sample_rate: 0.10
      reviewer_sample_rate_callins: 0.20
    expiry: automatic
```

### 72.4.4 Staffing Calculation

```python
"""Reviewers needed per 15-minute interval from forecast flow and measured handling time."""
import math


def reviewers_needed(flow_per_min, approval_share, handling_min, shrinkage=0.15, margin=1.10):
    demand = flow_per_min * approval_share            # approvals per minute
    busy = demand * handling_min                      # reviewers busy on average
    return math.ceil(busy * margin / (1 - shrinkage))


# Example (illustrative): surge flow 108.2 per min, 10% approvals, 3.0 min handling
# reviewers_needed(108.2, 0.10, 3.0) -> 43 on shift to keep pace with margin and shrinkage
```

The margin and shrinkage values are illustrative; workforce planning sets them from data.

### 72.4.5 Runbook: Approval Queue Growing in a Surge

1. Confirm deadline ordering and offer refresh are active.
2. Read the queue-health indicators ([Chapter 66](066-queue-growing-backlog-or-spiral.md)); confirm waste near zero.
3. Compare reviewers on shift with the staffing model; trigger call-ins.
4. If the incident is declared and the policy pre-approved, activate the incident rule set; record activation.
5. Every 15 minutes: update handling time, staffing need and drain prediction; publish to operations.
6. At incident close: confirm the rule set expired; run post-hoc sampling.

---

## 72.5 Verification

### 72.5.1 Reproducible Test

1. Run the surge load test with reviewer stand-ins at measured handling time, then a shorter exercise with real reviewers to measure handling time under surge conditions.
2. Test each lever separately and together.
3. Measure queue depth, P1 approval time, waste, reviewer accuracy on sampled items.

### 72.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Measured reviewer throughput vs. staffing model | Within tolerance (for example, 10%) |
| P1 approvals within deadline under surge | Meets objective |
| Temporary authority activation and expiry | Recorded; expires automatically |
| Sampled accuracy of incident decisions | At or above agreed level |

### 72.5.3 Sign-Off Evidence

- Staffing model and test comparison.
- Incident rule set approval record.
- Post-hoc sampling results from the exercise.

### 72.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Reviewers on shift vs. model need | Shortfall above threshold |
| P1 approval wait | Beyond objective |
| Incident rule set active beyond max duration | Any |
| Accuracy of sampled incident decisions | Below agreed level |

### 72.5.5 What the Test Does Not Prove

A surge exercise with real reviewers lasts an hour or two; a real event may last a whole shift or longer, and handling time and accuracy change with fatigue. The staffing model's handling-time input is therefore refreshed every 15 minutes from live X10 data during a real event, and the post-event review compares the model's assumptions with what reviewers actually experienced.

---

## 72.6 Leadership Directive

> **Directive: approval capacity follows a staffing model tied to the forecast, urgent approvals go first, and a pre-approved temporary authority policy reduces approval demand during declared incidents without removing oversight.**
>
> **Owner:** Head of customer operations, with the chief risk officer.
>
> **Deliver:** deadline ordering and offer refresh now; staffing model, call-in rota and incident rule set within one quarter.
>
> **Evidence to bring to review:** staffing model vs. measured throughput, P1 approval times, incident rule activations and sampling results.
>
> **Escalate immediately if:** P1 approvals miss deadlines; the incident rule set stays active beyond its limit; or sampled accuracy falls below the agreed level.
