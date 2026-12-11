# Chapter 69. The Alternate Carrier Caps Us at Sixty Bookings a Minute

> **Context in brief.** When the primary carrier fails, the delay agent in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) rebooks affected parcels with an alternate carrier through the **X9 Tool Gateway** and the alternate carrier's booking API (S2). That API accepts 60 booking requests per minute from the organization (A9). [Chapter 61](061-will-platform-survive-surge.md) found that booking is the largest backlog by count during the surge. This chapter makes the platform quota-aware: it schedules bookings within the quota so that no case fails because of it, allocates the quota by priority, and sets out the commercial options to raise or diversify capacity.

---

## 69.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

During the surge, the alternate carrier's booking API began returning "quota exceeded" errors within ten minutes. Each agent submitted its booking as soon as it decided to rebook. About a quarter of requests were rejected. X9 retried them ([Chapter 67](067-retries-doubled-carrier-load.md)), which consumed quota that would otherwise have gone to new bookings. Some agents, after repeated rejections, concluded that rebooking was impossible and offered customers a refund instead, at higher cost and against the customers' interest in receiving their parcels. P1 cases competed for quota on equal terms with P3 cases whose deadlines were three days away.

| Item | Detail |
| :--- | :--- |
| Symptom | Quota rejections cause failed or delayed rebookings. |
| Expected behavior | Bookings are scheduled within the quota; none fail because of it; quota is allocated by priority; capacity options are pursued before the next event. |
| Observed behavior | Uncoordinated submissions; rejections and retries; agents choosing worse remedies after rejections; no priority. |
| Business exposure | Customers refunded instead of delivered; P1 commitments missed; partner relationship strained. |
| Urgency | High during surges. |
| Accountable decision-maker | Head of logistics partnerships, with the head of platform engineering. |
| Recommended first action | Put a quota scheduler in X9 that admits bookings at the quota rate in deadline order. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X9 Tool Gateway; S2 Carrier APIs; X4 harness; F2 remedy policy. |

---

## 69.2 Diagnosis

### 69.2.1 Demand Versus Quota

*Calculated expectation, illustrative, using assumptions A3, A4, A8 and A9, and the agent-stage throughput of 108.2 cases per minute from [Chapter 61](061-will-platform-survive-surge.md).*

| Quantity | Value |
| :--- | :--- |
| Cases reaching the booking decision per minute | 108.2 (limited upstream by tokens) |
| Of which need rebooking (70%) | 75.7 |
| Booking attempts per minute (× 1.05) | 79.5 |
| Quota | 60 per minute |
| Excess attempts per minute | 19.5 |
| If tokens were not limiting (120 arrivals) | 88.2 attempts per minute, excess 28.2 |
| P1 booking attempts per minute (20% of 120 × 0.70 × 1.05) | 17.6 |

The quota is insufficient for the surge on its own, so a backlog of bookings is unavoidable without more capacity. But P1 demand alone is well within the quota. A booking failure caused by the quota is therefore never necessary for P1, and for other priorities it is a scheduling failure, not a capacity one: the case should wait its turn, not fail.

### 69.2.2 Why Uncoordinated Submission Is Worse Than Waiting

| Behavior | Effect on quota | Effect on cases |
| :--- | :--- | :--- |
| Submit immediately, reject on excess | Rejections may count against quota, depending on the provider | Random winners, regardless of deadline |
| Retry rejected requests | Retries consume quota needed for first attempts ([Chapter 67](067-retries-doubled-carrier-load.md)) | Failures cluster on unlucky cases |
| Agent gives up after rejections | No quota impact | Worse remedy (refund) chosen for capacity reasons |
| Scheduled admission at quota rate | Quota used fully, no rejections | Deadline order; predictable waits |

### 69.2.3 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No quota awareness** | Requests sent regardless of quota. | Rejections with quota code. | X9 logs; S2 responses. |
| **Burst submission** | Quota enforced over short windows. | Rejections clustered within seconds. | X9 timing. |
| **Retries consume quota** | Retry share of attempts. | Attempts per case. | X9. |
| **Agent policy on rejection** | Agent switches remedy after failures. | Remedy changes following booking errors. | F6 decision records. |
| **Quota genuinely too small** | Demand exceeds quota at surge. | Demand calculation above. | Capacity model. |

### 69.2.4 Evidence Query

```sql
-- Booking outcomes per minute and remedy changes after quota rejections
SELECT date_trunc('minute', b.ts) AS minute,
       count(*) AS attempts,
       count(*) FILTER (WHERE b.error_code = 'quota_exceeded') AS quota_rejections,
       count(*) FILTER (WHERE b.attempt > 1) AS retries,
       count(DISTINCT d.case_id) FILTER (WHERE d.remedy = 'refund' AND d.prior_error = 'quota_exceeded') AS switched_to_refund
FROM x9_tool_calls b
LEFT JOIN f6_decision_records d ON d.case_id = b.case_id
WHERE b.tool = 'book_alternate_carrier' AND b.ts BETWEEN :start AND :end
GROUP BY 1
ORDER BY 1;
```

### 69.2.5 The Hidden Cost of Giving Up

When an agent switched from rebooking to refunding after quota rejections, each switch looked like a reasonable local decision: the tool kept failing, the case had a deadline, and a refund was within policy. In aggregate it was the wrong trade. A refund costs the parcel's value or the shipping fee, the customer does not receive the goods on time, and many such customers reorder later, creating new work. A rebooking that waits 40 minutes in a scheduler costs nothing extra and delivers what the customer wanted. Because the switch was made by the agent, not by policy, it did not show up in any capacity report; it appeared weeks later as a rise in refund cost per case for the surge period.

This is why the tool contract must distinguish "scheduled, with estimate" from "failed," and why the decision to change remedy for capacity reasons belongs to F2 policy, with a rule leadership has approved, rather than to the agent's judgment after a run of errors.

---

## 69.3 Prescriptive Solution

### 69.3.1 Immediate Containment

1. Route all alternate-carrier bookings through one scheduler in X9 that releases requests at slightly below the quota rate.
2. Order the scheduler queue by case deadline.
3. Change the agent's instructions and F2 policy so that "booking queued" is not a failure and does not trigger a remedy change.

### 69.3.2 Durable Fix: Quota-Aware Scheduling by Priority

**1. One scheduler per downstream quota.** All agents, tenants and workflows that use the alternate carrier's booking API submit to one X9 scheduler. No component calls the API directly.

**2. Release at a steady rate below the quota.** The scheduler releases requests at, for example, 57 per minute (95% of quota), spread evenly across the minute, leaving headroom for clock differences and the provider's window boundaries.

**3. Allocate by priority with reservation and borrowing.** A share of the rate is reserved for P1, sized above P1's demand; P2 and P3 use the rest; unused reservation is borrowed.

| Priority | Reserved per minute (illustrative) | Demand at surge | Can borrow? |
| :--- | :--- | :--- | :--- |
| P1 | 20 | 17.6 | Yes |
| P2 | 30 | 52.9 | Yes, from P3 and unused P1 |
| P3 | 7 | 17.6 | Only unused capacity |

**4. Deadline order within priority.** Within each class, earliest deadline first.

**5. Queued is a state, not an error.** The agent receives "booking scheduled, expected within N minutes" with an estimate from the scheduler. It does not retry, and it does not switch remedy unless the estimate exceeds the case's deadline, in which case F2 offers the next-best remedy.

**6. Idempotent bookings.** Each booking carries an idempotency key ([Chapter 28](028-timeout-after-booking-retry.md)), so a timeout does not create a second booking.

```mermaid
flowchart LR
    subgraph AGENTS["Agents (all tenants)"]
        A1["Case: rebook P1"]
        A2["Case: rebook P2"]
        A3["Case: rebook P3"]
    end
    A1 --> S["X9 booking scheduler<br/>queues by priority and deadline"]
    A2 --> S
    A3 --> S
    S --> R["Release at 57 per min,<br/>evenly spaced<br/>P1 reserve 20, P2 30, P3 7"]
    R --> C["Alternate carrier API<br/>quota 60 per min"]
    C --> RES["Booking result"]
    S -.->|"estimate"| A2
    S -.->|"estimate exceeds deadline"| F2["F2: next-best remedy"]
```

**Figure 69.1 Quota-aware booking scheduler.** All bookings pass through one scheduler that never exceeds the quota.

### 69.3.3 Raising or Diversifying Capacity

Scheduling removes quota failures; it does not remove the backlog. *Calculated expectation, illustrative, using assumptions A8 and A9 and [Chapter 61](061-will-platform-survive-surge.md)'s simulated booking queue.* At 60 per minute, the booking queue reaches about 2,800 by the end of the outage and empties about 93 minutes after it ([Chapter 61](061-will-platform-survive-surge.md)). Options:

| Option | Effect (illustrative) | Considerations |
| :--- | :--- | :--- |
| Temporary quota increase to 90 per minute during declared incidents | Capacity 85.7 cases per minute exceeds 75.7 demand; no booking backlog | Contract clause; partner's own capacity during the same event |
| Second alternate carrier at 30 per minute | Combined 90 per minute; same effect | Integration, evaluation of service quality, contracts |
| Batch booking API | Fewer requests for the same parcels, if quota counts requests | Depends on partner offering and how quota counts |
| Pre-booked capacity for forecast events | Parcels booked in advance when an outage is announced | Cost of unused bookings |
| Accept the backlog | P2 and P3 wait within deadlines | Customer communication |

The decision is commercial. The capacity model makes its value visible: with 90 per minute, the largest surge backlog in [Chapter 61](061-will-platform-survive-surge.md) disappears.

### 69.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Central scheduler | Single component on the critical path | High availability; simple design |
| Release below quota | 5% of quota unused | Small price for zero rejections |
| P1 reservation | P2 and P3 wait longer when P1 is high | Borrowing returns unused reservation |
| Extra carrier | Cost and quality variation | Evaluate and contract before the event |

### 69.3.5 Residual Risk

- The partner may reduce quota during its own incidents; the scheduler reads limits from configuration that can change in minutes.
- Booking failures for reasons other than quota (no capacity at the carrier, invalid address) still occur; they are handled as booking outcomes, not quota errors.
- Estimates may be wrong if upstream flow changes; the scheduler recomputes estimates continuously.

### 69.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Quota enforced per tenant by the partner | Scheduler per tenant quota, with the same priority logic. |
| Partner offers priority lanes | Map P1 to the partner's priority lane. |
| Demand always below quota | Scheduler still recommended to prevent bursts. |

### 69.3.7 The Price of Headroom

*Calculated expectation, illustrative, using assumptions A8 and A9.* Releasing at 57 requests per minute instead of 60 lowers booking capacity from about 57.1 to about 54.3 cases per minute. Over a 180-minute surge, that adds about 2.9 cases per minute, roughly 510 cases, to the end-of-outage booking backlog. In exchange, the platform never receives a quota rejection, never retries against the quota and never presents a rejected booking to an agent. The headroom can be reduced once load tests show how strictly the partner enforces its window; it should not be removed entirely, because the partner's clock and the platform's clock are not the same clock.

### 69.3.8 The Decision Leadership Must Make

1. **No component calls a quota-limited partner API except through the scheduler.**
2. **Approve the priority allocation** of downstream quota.
3. **Decide the commercial option**: incident quota increase, second carrier, pre-booking, or accept the backlog.

---

## 69.4 Engineering Execution

### 69.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Booking scheduler in X9 with steady release | Gateway team |
| 2 | Priority reservations and deadline ordering | Gateway team; operations |
| 3 | "Scheduled" result and estimate in the tool contract | Gateway team; delay-agent team |
| 4 | F2 rule for estimate beyond deadline | Policy engineering |
| 5 | Commercial options with partners | Logistics partnerships |
| 6 | Quota load test | Platform team |

### 69.4.2 Scheduler Configuration

```yaml
booking_scheduler:
  dependency: alternate_carrier_booking
  partner_quota_per_min: 60
  release_rate_per_min: 57
  spacing: even
  reservations:
    P1: 20
    P2: 30
    P3: 7
  borrowing:
    P1: [P2, P3]
    P2: [P3, P1_unused]
    P3: [unused_only]
  order_within_class: earliest_deadline
  idempotency: required
  on_estimate_beyond_deadline: f2_next_best_remedy
  incident_quota_override:
    enabled: true
    max_per_min: 90       # only if contracted
```

### 69.4.3 Scheduler Core

```python
"""X9: release bookings at a steady rate within quota, by priority reservation and deadline."""
import heapq


class BookingScheduler:
    def __init__(self, rate_per_min, reservations, borrow):
        self.rate = rate_per_min
        self.res = reservations
        self.borrow = borrow
        self.queues = {p: [] for p in reservations}

    def submit(self, case_id, priority, deadline_ts):
        heapq.heappush(self.queues[priority], (deadline_ts, case_id))

    def release_minute(self):
        """Return the case ids to release this minute, honoring reservations then borrowing."""
        released, used = [], {p: 0 for p in self.res}
        for p in self.res:
            while used[p] < self.res[p] and self.queues[p]:
                released.append(heapq.heappop(self.queues[p])[1])
                used[p] += 1
        spare = self.rate - len(released)
        for p in self.res:                      # borrowing in priority order
            while spare > 0 and self.queues[p]:
                released.append(heapq.heappop(self.queues[p])[1])
                spare -= 1
        return released

    def estimate_minutes(self, priority, position):
        share = self.res[priority] or 1
        return position / share
```

In production, the minute's releases are spaced evenly across the minute.

### 69.4.4 Quota Load Test

```mermaid
sequenceDiagram
    autonumber
    participant GEN as Surge generator
    participant AG as Agents
    participant SCH as X9 scheduler
    participant ST as Partner stub (60 per min, rejects excess)
    participant MON as Metrics
    GEN->>AG: 120 arrivals per min, A4 mix
    AG->>SCH: booking requests with priority and deadline
    SCH->>ST: 57 per min, evenly spaced
    ST-->>SCH: booked, never quota_exceeded
    SCH-->>AG: results and estimates
    SCH->>MON: releases by priority, queue by priority, estimate accuracy
```

**Figure 69.2 Quota load test.** The stub enforces the quota strictly, including over short windows.

### 69.4.5 Runbook: Partner Quota Pressure

1. Confirm all bookings go through the scheduler (no direct calls in X9 logs).
2. Check quota rejections: any rejection means release rate or spacing is wrong, or the partner changed the quota.
3. Check P1 releases per minute vs. P1 demand.
4. If the incident clause allows, request the quota increase through the partnership owner; update the scheduler rate when confirmed.
5. Publish booking wait estimates by priority to operations.

---

## 69.5 Verification

### 69.5.1 Reproducible Test

1. Run the surge load test with the strict quota stub.
2. Measure quota rejections, bookings by priority per minute, booking wait by priority, and remedy switches.
3. Repeat with a temporary quota of 90 per minute.

### 69.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Quota-induced failures | Zero |
| Allocation by priority | P1 releases meet P1 demand every minute; borrowing as configured |
| Remedy switches caused by quota | Zero |
| Estimate accuracy | Within agreed tolerance |

### 69.5.3 Sign-Off Evidence

- Load test results with strict stub.
- Scheduler configuration and partner contract terms.
- Decision record of the commercial option chosen.

### 69.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Quota rejections | Any |
| Direct calls bypassing scheduler | Any |
| P1 booking wait | Beyond objective |
| Booking queue drain prediction ([Chapter 66](066-queue-growing-backlog-or-spiral.md)) | Beyond objective |

### 69.5.5 What the Test Does Not Prove

The test shows that the platform never exceeds the quota as configured. It does not show that the partner will honor the quota during its own busy periods, or that the partner can physically carry the rebooked parcels. Booking confirmations, not just acceptances, are reconciled after each event, and partner capacity is part of the commercial discussion in 69.3.3.

---

## 69.6 Leadership Directive

> **Directive: no case fails because of a partner's quota; bookings are scheduled within it by priority, and capacity is raised or diversified by decision, not discovered during the event.**
>
> **Owner:** Head of logistics partnerships, with the head of platform engineering.
>
> **Deliver:** scheduler with priority allocation now; tool contract changes, F2 rule and quota load test within one quarter; commercial option decided before the next forecast season.
>
> **Evidence to bring to review:** load test results, quota rejection count, P1 booking waits, and the chosen capacity option.
>
> **Escalate immediately if:** any quota-induced failure occurs; a component calls the partner directly; or the partner reduces quota without notice.
