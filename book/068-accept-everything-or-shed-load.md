# Chapter 68. Accept Everything or Shed Load?

> **Context in brief.** **X1 Event Ingress and Admission Control** in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) decides what enters the platform, in what order, and what is deferred. Chapters [61](061-will-platform-survive-surge.md) and [66](066-queue-growing-backlog-or-spiral.md) showed that during the surge every stage after X1 builds a backlog. This chapter decides what X1 does about it: accept everything, reorder, defer or refuse. It defines admission control and priority shedding by deadline and tenant, and shows with simulation that ordering by deadline, not refusal, is what protects urgent cases in the scenario, while setting the conditions under which deferral becomes necessary.

---

## 68.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

During an extended carrier outage, the platform accepted every exception and processed them in arrival order. Six hours in, an operations analyst found that P1 cases, customers whose delivery promises expired within two hours, were waiting behind thousands of P3 cases with 72-hour deadlines. Fewer than half of the P1 cases were being resolved within deadline. Every priority was degrading at the same rate, and the cases with the least slack were the ones failing. The platform had no admission policy: it did not know a case's priority until the agent had analyzed it, and by then the case had already waited in the same queue as everything else.

| Item | Detail |
| :--- | :--- |
| Symptom | During overload, all priorities degrade equally. |
| Expected behavior | Priority is known at admission; every queue serves by deadline; when even that cannot meet deadlines, low-priority work is deferred deliberately, recorded and recoverable. |
| Observed behavior | Arrival-order processing; priority assigned after the longest wait; no deferral policy. |
| Business exposure | Urgent customer commitments broken while non-urgent work is served; contractual penalties; complaints. |
| Urgency | High. |
| Accountable decision-maker | Head of customer operations, with the head of platform engineering. |
| Recommended first action | Add triage at X1 so priority is known on arrival; order every surge queue by deadline. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X1 Event Ingress and Admission Control; X2; X10; X9; K1 Case Contract. |

---

## 68.2 Diagnosis

### 68.2.1 What the Guidance Says

Overload guidance distinguishes requests by criticality and sheds the least critical first. The Google SRE book describes a highest criticality tier "Reserved for the most critical requests, those that will result in serious user-visible impact if they fail" [1], and defines load shedding as dropping "some proportion of load by dropping traffic as the server approaches overload conditions" [2]. For an agent platform resolving customer exceptions, "dropping" a case is rarely acceptable: the customer still has a late parcel. Shedding here means deferring work to a recorded backlog with a commitment to return to it, not discarding it.

### 68.2.2 Simulated Comparison: Arrival Order Versus Deadline Order

*Simulated result, from the code in 68.4.2, a multi-class fluid model of the case path (agent stage 108.2 cases per minute, approval 6.67 per minute for 10% of cases, booking 57.1 cases per minute for 70% of cases), using assumptions A1–A4 and A8–A10, with outage length and intensity varied. Values are the share of each priority's outage-window arrivals completed within deadline.*

| Outage length and intensity | Order | P1 within 2 h | P2 within 24 h | P3 within 72 h |
| :--- | :--- | :--- | :--- | :--- |
| 180 min at 120 per min (central) | Arrival order | 98.3% | 100.0% | 100.0% |
| 180 min at 120 per min (central) | Deadline order | 100.0% | 100.0% | 100.0% |
| 180 min at 150 per min | Arrival order | 84.8% | 100.0% | 100.0% |
| 180 min at 150 per min | Deadline order | 100.0% | 100.0% | 100.0% |
| 300 min at 120 per min | Arrival order | 89.2% | 100.0% | 100.0% |
| 300 min at 120 per min | Deadline order | 100.0% | 100.0% | 100.0% |
| 420 min at 150 per min | Arrival order | 44.8% | 100.0% | 100.0% |
| 420 min at 150 per min | Deadline order | 100.0% | 100.0% | 100.0% |
| 720 min at 150 per min | Arrival order | 26.1% | 100.0% | 100.0% |
| 720 min at 150 per min | Deadline order | 100.0% | 100.0% | 100.0% |

Three observations:

- **In the central scenario, arrival order misses about 1.7% of P1 cases**, about 73 of 4,320. They are mostly P1 cases that need approval, which wait behind the approval backlog ([Chapter 61](061-will-platform-survive-surge.md)).
- **The damage from arrival order grows quickly with outage length and intensity.** At seven hours and 150 per minute, fewer than half of P1 cases finish in time, matching the incident.
- **Deadline order protects P1 in every scenario tested**, and the long P2 and P3 deadlines absorb the backlog without any refusal. In this model, ordering, not shedding, is the decision that matters.

The model assumes correct resolution and stable capacity; it measures timeliness only.

### 68.2.3 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Priority unknown at admission** | Cases wait unclassified. | Time from arrival to priority assignment. | X1; K1 timestamps. |
| **Queues ordered by arrival** | Urgent cases behind non-urgent. | Queue ordering configuration. | X1, X10, X9. |
| **No deferral policy** | Overload absorbed uniformly. | Absence of deferral records. | X1. |
| **Capacity genuinely insufficient for P1** | Even P1 alone exceeds a stage. | P1 demand vs. stage capacity. | Capacity model ([Chapter 61](061-will-platform-survive-surge.md)). |

### 68.2.4 Evidence Query

```sql
-- Deadline attainment by priority and hour of the incident, with time to priority assignment
SELECT date_trunc('hour', c.created_at) AS hour, c.priority,
       count(*) AS arrivals,
       avg(extract(epoch FROM c.priority_assigned_at - c.created_at) / 60) AS min_to_priority,
       avg((c.resolved_at <= c.deadline_at AND c.outcome_correct)::int) AS in_deadline_correct
FROM k1_cases c
WHERE c.created_at BETWEEN :start AND :end
GROUP BY 1, 2
ORDER BY 1, 2;
```

---

## 68.3 Prescriptive Solution

### 68.3.1 Immediate Containment

1. Reorder the approval and booking queues by deadline (Chapters [69](069-alternate-carrier-sixty-per-minute.md) and [72](072-approval-queue-eight-hundred.md)).
2. Add a rules-based triage at X1 that assigns provisional priority from case data (delivery promise date, customer tier, product type) before analysis.
3. Defer new P3 arrivals into a recorded backlog while P1 attainment is below objective.

### 68.3.2 Durable Fix: Admission Control by Deadline and Tenant

**1. Triage on arrival.** X1 assigns a provisional priority and deadline from structured data, cheaply and without the full agent. The agent may revise priority after analysis, and revisions are recorded.

**2. Every queue orders by deadline.** Earliest deadline first, with ties broken by arrival. This applies at the agent stage, approval and booking.

**3. Admission states.** X1 places each arrival in one of four states.

| State | Meaning | Used when |
| :--- | :--- | :--- |
| Admitted | Enters the case path now | Capacity available for its deadline |
| Queued | Waits in deadline order | Normal surge backlog |
| Deferred | Recorded in a durable backlog with a review time; customer informed | Drain prediction shows its deadline class at risk, or a lower class is crowding a higher one |
| Refused | Not accepted, sender told to retry later | Only for non-customer traffic or abusive sources |

**4. Defer by policy, not by accident.** Deferral starts when the drain predictor ([Chapter 66](066-queue-growing-backlog-or-spiral.md)) shows that a deadline class will miss its objective, and applies from the lowest priority up. Deferral is lifted automatically when the prediction recovers.

**5. Tenant fairness inside each priority.** Within a priority, admission respects tenant reservations and weights ([Chapter 70](070-one-tenant-starved-everyone.md)), so one tenant's surge does not crowd others.

**6. Nothing is lost.** Deferred cases are stored with their deadline, a review time and the reason; customers receive an honest message; a dashboard shows deferred counts by tenant and priority.

```mermaid
flowchart TD
    A["Arrival"] --> T["X1 triage<br/>provisional priority and deadline"]
    T --> P{"Drain prediction<br/>for this class within objective?"}
    P -->|Yes| AD["Admit or queue<br/>in deadline order"]
    P -->|No| L{"Lowest class<br/>at risk or crowding?"}
    L -->|"Yes, this case's class"| DF["Defer: durable backlog,<br/>review time, customer message"]
    L -->|No| AD
    DF --> R["Re-admit when<br/>prediction recovers"]
    R --> AD
    AD --> F["Tenant fairness<br/>within priority (Ch 70)"]
```

**Figure 68.1 Admission control by deadline, with deferral as the policy lever.**

### 68.3.3 When Deferral Is Needed

The simulation shows that deadline order alone protects P1 across the scenarios tested. Deferral becomes necessary when:

| Condition | Why ordering alone fails |
| :--- | :--- |
| P1 demand at any stage exceeds that stage's capacity | Ordering cannot create capacity for P1 itself |
| P2 backlog drain exceeds 24 hours | P2 deadlines at risk; defer P3 to protect P2 |
| Queues threaten platform resources (memory, orchestrator state) | Platform stability (Chapters [63](063-fifty-thousand-workflows-waiting.md) and [71](071-case-database-bottleneck.md)) |
| Downstream partners ask for reduced traffic | Partner capacity ([Chapter 67](067-retries-doubled-carrier-load.md)) |

*Calculated expectation, illustrative, using assumptions A4, A8, A9 and A10.* P1 demand is 20% of arrivals. At the approval stage, P1 alone would exceed capacity when 0.2 × 0.1 × λ > 6.67, which is λ above about 333 arrivals per minute; at booking, when 0.2 × 0.7 × λ > 57.1, λ above about 408. Both are far above the scenarios in this book, so in this model, refusal is never needed to protect P1.

### 68.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Triage before analysis | Provisional priority can be wrong | Agent revises; revisions monitored |
| Deadline order | Low-priority cases wait longer | Their deadlines absorb it; deferral messages |
| Deferral | Customer experience for deferred cases | Honest message with time; automatic re-admission |
| Complexity at X1 | More logic at the edge | Simple rules; tested policies |

### 68.3.5 Residual Risk

- Triage errors (a P1 classed as P3) put individual urgent cases at risk; triage accuracy is measured against agent-assigned priority.
- Deadline order can starve P3 indefinitely in a very long event; age-based promotion prevents unbounded waits.
- Deferral depends on the drain predictor's accuracy ([Chapter 66](066-queue-growing-backlog-or-spiral.md)).

### 68.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Priority cannot be inferred before analysis | Run a short, cheap classification step first, with its own reserved capacity. |
| Contracts set per-tenant deadlines | Deadlines come from the tenant contract (K7), not a global mix. |
| Regulatory handling-time rules | Those cases form their own class with protected capacity. |

### 68.3.7 The Decision Leadership Must Make

1. **Order by deadline everywhere**; arrival order is prohibited for surge queues.
2. **Approve the deferral policy**: triggers, order, customer messages and re-admission.
3. **Fund triage at admission** so that priority is known before the longest wait.

---

## 68.4 Engineering Execution

### 68.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Deadline ordering in X1, X10 and X9 queues | Ingress, review and gateway teams |
| 2 | Rules-based triage at X1 | Ingress team; operations |
| 3 | Admission states and deferral backlog | Ingress team |
| 4 | Link to drain predictor ([Chapter 66](066-queue-growing-backlog-or-spiral.md)) | Platform analyst |
| 5 | Deferral customer messages | Customer operations |
| 6 | Overload load test | Platform team |

### 68.4.2 Simulation Code

```python
"""Multi-class fluid simulation of the case path: FIFO vs. deadline-priority ordering.

Stages: agent (108.2 cases/min, token-bound), approval (6.67/min, 10% of cases),
booking (57.1 cases/min, 70% of cases). Arrivals 120/min for 180 min, then 12/min (A1-A3).
Priority mix A4: P1 20% (deadline 120 min), P2 60% (1440), P3 20% (4320).
Outputs: share of each priority's outage-window arrivals completed within deadline (simulated result).
"""
from collections import defaultdict

DEADLINE = {"P1": 120, "P2": 1440, "P3": 4320}
MIX = {"P1": 0.2, "P2": 0.6, "P3": 0.2}
CAP = {"agent": 108.23, "approval": 20 / 3, "booking": 60 / 1.05}
RANK = {"P1": 0, "P2": 1, "P3": 2}


def serve(queue, cap, order):
    """queue: list of [arrival_min, prio, amount]; returns served list of (arrival, prio, amount)."""
    if order == "priority":
        queue.sort(key=lambda c: (RANK[c[1]], c[0]))
    else:
        queue.sort(key=lambda c: c[0])
    served, left = [], cap
    while queue and left > 1e-9:
        a, p, amt = queue[0]
        take = min(amt, left)
        served.append((a, p, take))
        left -= take
        if take >= amt - 1e-12:
            queue.pop(0)
        else:
            queue[0][2] = amt - take
    return served


def run(order, horizon=3000, outage=180, surge=120.0, base=12.0):
    q = {"agent": [], "approval": [], "booking": []}
    done_in = defaultdict(float)
    arrived = defaultdict(float)
    for t in range(horizon):
        lam = surge if t < outage else base
        for p, s in MIX.items():
            q["agent"].append([t, p, lam * s])
            if t < outage:
                arrived[p] += lam * s
        finished = []
        for a, p, amt in serve(q["agent"], CAP["agent"], order):
            q["approval"].append([a, p, amt * 0.10])
            direct = amt * 0.90
            q["booking"].append([a, p, direct * 0.70])
            finished.append((a, p, direct * 0.30))
        for a, p, amt in serve(q["approval"], CAP["approval"], order):
            q["booking"].append([a, p, amt * 0.70])
            finished.append((a, p, amt * 0.30))
        for a, p, amt in serve(q["booking"], CAP["booking"], order):
            finished.append((a, p, amt))
        for a, p, amt in finished:
            if a < outage and t + 1 - a <= DEADLINE[p]:
                done_in[p] += amt
    return {p: done_in[p] / arrived[p] for p in MIX}, {p: arrived[p] for p in MIX}


if __name__ == "__main__":
    for outage, surge in [(180, 120), (180, 150), (300, 120), (420, 150), (720, 150)]:
        for order in ("fifo", "priority"):
            share, _ = run(order, horizon=6000, outage=outage, surge=surge)
            print(outage, surge, order, {p: f"{100 * v:.1f}%" for p, v in share.items()})
```

The model ignores variability and capacity changes during the event; [Chapter 61](061-will-platform-survive-surge.md)'s load test supplies the measured comparison.

### 68.4.3 Admission Policy

```yaml
admission:
  triage:
    method: rules
    inputs: [promise_date, customer_tier, product_type, tenant]
    output: [priority, deadline_at]
  ordering: earliest_deadline_first
  age_promotion:
    P3_after_hours: 48
  deferral:
    trigger: drain_prediction_misses_objective
    order: [P3, P2]          # never P1
    review_every_min: 15
    customer_message: deferral_template_v2
    readmit: when_prediction_within_objective
  refusal:
    allowed_for: [non_customer_sources_over_quota, abusive_sources]
  objectives:
    P1_in_deadline_correct: 0.98
    P2_in_deadline_correct: 0.98
```

Objectives are illustrative and set by operations.

### 68.4.4 Overload Test

```mermaid
sequenceDiagram
    autonumber
    participant GEN as Generator (Ch 60, upper scenario)
    participant X1 as X1 Admission
    participant PL as Case path
    participant DP as Drain predictor (Ch 66)
    participant MON as Metrics
    GEN->>X1: 150 per min for 420 min, mixed priorities and tenants
    X1->>X1: triage, deadline order
    X1->>PL: admitted cases
    PL->>DP: queue indicators per minute
    DP-->>X1: P2 class at risk?
    X1->>X1: defer P3 if triggered
    PL->>MON: in-deadline correct by priority and tenant
    X1->>MON: deferred counts, re-admissions
```

**Figure 68.2 Overload test.** The test checks P1 attainment and that deferred work is recorded and re-admitted.

### 68.4.5 Runbook: Overload in Progress

1. Check P1 in-deadline attainment by hour; if below objective, find the stage where P1 waits.
2. Confirm deadline ordering at that stage.
3. Check drain prediction per class; if a class is at risk, confirm deferral is active from the lowest class.
4. Confirm deferred counts and customer messages by tenant.
5. After the event, confirm every deferred case was re-admitted and resolved.

---

## 68.5 Verification

### 68.5.1 Reproducible Test

1. Run the central and upper surge scenarios through the load test environment with deadline ordering.
2. Run again with arrival ordering as a control.
3. Measure correct-within-deadline by priority and tenant, deferred counts and re-admission.

### 68.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| P1 arrivals resolved correctly within deadline under overload | Meets objective (for example, 98%) |
| Shed (deferred) work | 100% recorded with reason, deadline and review time; 100% re-admitted |
| Triage accuracy | Provisional priority matches agent priority at agreed rate |
| Silent drops | Zero |

### 68.5.3 Sign-Off Evidence

- Load test results with and without deadline ordering.
- Deferral records and re-admission trace.
- Triage accuracy report.

### 68.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| P1 in-deadline attainment per hour | Below objective |
| Deferred backlog age | Beyond review time |
| Triage revisions (priority raised by agent) | Above threshold |
| Queues not in deadline order | Any configuration drift |

### 68.5.5 What the Simulation Does Not Show

The simulation assumes that every case is resolved correctly once served and that stage capacities are fixed. Under real overload, error rates can rise (tired reviewers, degraded data from fallbacks), and capacities fluctuate. That is why the acceptance criterion counts correct resolutions within deadline, measured in the load test and in real events, rather than relying on the model's timeliness figures alone.

---

## 68.6 Leadership Directive

> **Directive: under overload, urgent cases are served first everywhere, and any work set aside is deferred deliberately, recorded and brought back, never dropped silently.**
>
> **Owner:** Head of customer operations, with the head of platform engineering.
>
> **Deliver:** deadline ordering and triage now; admission states, deferral policy and overload test within one quarter.
>
> **Evidence to bring to review:** P1 attainment in tests and events, deferral and re-admission records, triage accuracy.
>
> **Escalate immediately if:** P1 attainment falls below objective; deferred cases age beyond review time; or any queue serves in arrival order during a surge.

---

## References

Retrieved 2026-12-11.

1. Forero Cuervo, A. "Handling Overload," [Chapter 21](021-provider-updated-model.md) in Beyer, B., C. Jones, J. Petoff and N. R. Murphy (eds.), *Site Reliability Engineering: How Google Runs Production Systems*. O'Reilly, 2016. <https://sre.google/sre-book/handling-overload/>
2. Ulrich, M. "Addressing Cascading Failures," [Chapter 22](022-invalid-json-one-in-two-hundred.md) in the same volume. <https://sre.google/sre-book/addressing-cascading-failures/>
