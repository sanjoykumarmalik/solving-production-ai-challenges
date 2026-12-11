# Chapter 63. Fifty Thousand Workflows Are Waiting on Carrier Replies

> **Context in brief.** The **X2 Workflow Orchestrator** in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) holds the state of every open case and resumes it when something happens: a carrier event arrives, a customer replies, an approval completes, or a timer fires. [Chapter 62](062-workers-idle-cases-not-moving.md) moved waits out of worker slots and into the orchestrator. This chapter designs those waits so that tens of thousands of waiting cases cost storage, not compute, and so that timers fire on time and resumptions do not overwhelm the platform when the carrier recovers.

---

## 63.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The primary-carrier outage, forecast for 180 minutes, extended. Seven hours in, about 50,000 cases were waiting for carrier status updates from the S9 feed. Each waiting case had been implemented as a polling loop: every five minutes, a timer fired, a worker slot picked up the case, the agent harness loaded the case context, called the carrier status tool, found nothing new, and set another timer. The orchestrator's timer queue fell behind, firing timers up to 40 minutes late, which delayed the resumption of P1 cases that had their own deadline timers. When the carrier feed resumed, it delivered a backlog of status events in a few minutes, and every waiting case tried to resume at once, saturating the agent stage and the model gateway.

| Item | Detail |
| :--- | :--- |
| Symptom | Long waits consume resources, timers fire late, and recovery causes a resumption storm. |
| Expected behavior | Waiting cases consume storage only; they resume on events, not polling; timers fire within objective; resumptions are admitted by priority. |
| Observed behavior | Polling loops using slots and model calls; overloaded timer queue; simultaneous resumption. |
| Business exposure | Surge capacity consumed by waiting cases; P1 deadline timers late; recovery slower than the outage. |
| Urgency | High for surge readiness. |
| Accountable decision-maker | Head of platform engineering. |
| Recommended first action | Replace polling with event-driven resumption; add priority admission for resumptions. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X2 Workflow Orchestrator; X1; X3; S9 Carrier Event Feed. |

---

## 63.2 Diagnosis

### 63.2.1 How Many Waiting Cases to Design For

*Calculated expectation, illustrative, using assumptions A2 and A3.* During the 180-minute outage at 120 arrivals per minute, 21,600 cases arrive. If most of them wait for the carrier, the orchestrator holds about 21,600 waiting workflows at the end of the window. Outages extend; the forecast in [Chapter 60](060-forecast-outage-exceptions.md) flagged extension risk. At the same rate, an outage of about seven hours (an additional assumption) produces about 50,000 waiting cases. The design target in this chapter is therefore 50,000 concurrent waiting workflows, about 2.3 times the forecast window.

### 63.2.2 The Cost of Polling

*Calculated expectation, illustrative, using assumptions A5, A6 and A11, with additional assumptions of a five-minute poll interval and one model call of A6 size per poll.*

| Quantity | Polling (incident) | Event-driven wait |
| :--- | :--- | :--- |
| Resumptions per minute for 50,000 waiting cases | 50,000 ÷ 5 = 10,000 | Only when an event arrives |
| Worker slot time per minute | 10,000 × 40 s = about 6,700 slot-minutes, far above the 400 slots available | Zero while waiting |
| Model input tokens per minute | 10,000 × 6,000 = 60 million, 12 times the A7 limit | Zero while waiting |
| Timer firings per minute | 10,000 | Deadline timers only (far fewer) |

Polling at this scale is not slow; it is impossible. The platform can only appear to poll because most polls are delayed, which is why timers fired 40 minutes late.

### 63.2.3 Competing Causes of Late Timers

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Timer volume from polling** | Timer service overloaded by poll timers. | Timer firings per minute by timer type. | X2 metrics. |
| **Workers unavailable to run fired timers** | Timers fire but continuations wait for slots. | Fire-to-start latency. | X2; X3. |
| **Orchestrator persistence latency** | State writes slow ([Chapter 71](071-case-database-bottleneck.md)). | Write latency during surge. | X2 store metrics. |
| **Clock-aligned timers** | Many timers set to the same instant. | Distribution of due times. | X2. |

### 63.2.4 Evidence Query

```sql
-- Timer lateness by timer type during the incident
SELECT t.timer_type,                 -- poll, deadline, customer_reply, approval_expiry
       count(*) AS fired,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY extract(epoch FROM t.fired_at - t.due_at)) AS p50_late_s,
       percentile_cont(0.99) WITHIN GROUP (ORDER BY extract(epoch FROM t.fired_at - t.due_at)) AS p99_late_s
FROM x2_timers t
WHERE t.due_at BETWEEN :incident_start AND :incident_end
GROUP BY t.timer_type
ORDER BY fired DESC;
```

### 63.2.5 Why Polling Gets Built

Polling is rarely a deliberate design choice. It is what an agent does naturally when given a status tool and an instruction to "check whether the parcel has moved." The agent calls the tool, sees no change, and the harness, lacking a wait primitive, schedules the same step again. At baseline (A1, 12 cases per minute), only a few hundred cases wait at any time and polling every five minutes costs a few dozen slot-minutes and model calls per minute, which nobody notices. The cost scales with the number of waiting cases, not with arrivals, and the number of waiting cases scales with how long the outage lasts. A design that is invisible at baseline becomes the largest consumer of capacity during exactly the event it was meant to handle.

The structural fix is to give the harness a first-class wait primitive (wait for event, with a deadline) and to make the agent's tool for carrier status return "no change; subscribe for updates" rather than inviting a retry.

---

## 63.3 Prescriptive Solution

### 63.3.1 Immediate Containment

1. Stop polling for cases whose carrier is known down (circuit breaker state, [Chapter 67](067-retries-doubled-carrier-load.md)); convert them to event waits.
2. Raise the priority of deadline timers above any remaining poll timers.
3. Gate resumptions through priority admission (63.3.4) before the carrier recovers.

### 63.3.2 Durable Fix: Event-Driven Durable Waits

**1. A waiting case is a stored record, not a running process.** The case's state, what it is waiting for (a carrier event for a shipment, a customer reply, an approval) and its deadline are stored in X2. No slot, no model call, no poll.

**2. Resumption is driven by events.** X1 receives S9 carrier events and routes each to the cases waiting on that shipment by an index (shipment → waiting case). A case resumes only when an event relevant to it arrives.

**3. Timers are for deadlines and escalation, not for checking.** Each waiting case has at most a few timers: its decision deadline, an escalation point and an expiry for offers or approvals ([Chapter 35](035-approval-after-offer-expired.md)). Timer due times are jittered where exact timing does not matter, to avoid alignment.

**4. Wait policy depends on priority.** Waiting for the primary carrier is cheap and often correct for P2 and P3 cases with 24- and 72-hour deadlines. P1 cases, with two hours, cannot afford to wait for an outage of unknown length; their wait has a short bound, after which they proceed with an alternate action (rebooking, [Chapter 69](069-alternate-carrier-sixty-per-minute.md), or human handling).

**5. Resumptions are admitted, not released.** When many waiting cases become ready at once, X1 admits them into the agent stage by priority and deadline at a rate the capacity model allows.

```mermaid
stateDiagram-v2
    [*] --> Analyzed
    Analyzed --> WaitingCarrier: P2 or P3, carrier down
    Analyzed --> AlternateAction: P1, carrier down
    WaitingCarrier --> ReadyToResume: S9 event for shipment
    WaitingCarrier --> Escalated: deadline timer minus margin
    ReadyToResume --> Admitted: X1 priority admission
    Admitted --> Resolving: worker slot
    Escalated --> AlternateAction
    AlternateAction --> Resolving
    Resolving --> [*]
```

**Figure 63.1 Waiting-case lifecycle.** Waiting costs storage; slots are used only after admission.

### 63.3.3 Sizing the Waiting State

*Calculated expectation, illustrative, with additional assumptions of 20 KB of workflow state per waiting case and three timers per case.*

| Quantity | Value at 50,000 waiting cases |
| :--- | :--- |
| Stored state | About 1 GB |
| Timers outstanding | About 150,000 |
| Timer firings per minute, if deadlines spread across 24 to 72 hours | Tens to low hundreds per minute |
| Index entries (shipment → case) | 50,000 |
| Worker slots used by waiting | Zero |

These numbers are modest for any durable store. The design risk is not the storage; it is the burst when waiting ends.

### 63.3.4 The Recovery Burst

*Calculated expectation, illustrative, using assumptions A4, A5, A6 and A7.* When the carrier feed resumes and delivers its backlog, most of the 50,000 cases become ready within minutes. The agent stage can process about 108 cases per minute under the A7 token limit ([Chapter 61](061-will-platform-survive-surge.md)). Processing all 50,000 takes about 462 minutes, nearly eight hours, no matter how the platform admits them. The admission order decides who waits: by deadline, P2 cases nearing their 24-hour deadline go first and P3 cases last; first-come order would serve whichever events the feed happened to deliver first.

```mermaid
flowchart LR
    S9["S9 feed resumes<br/>backlog of events"] --> X1["X1 routes events<br/>to waiting cases"]
    X1 --> R[("Ready set<br/>~50,000")]
    R --> AD{"Admission by deadline<br/>rate = capacity model"}
    AD -->|"~108 per min"| AG["Agent stage"]
    AD -->|"hold"| R
    AG --> OUT["Resolved, approval,<br/>or booking"]
```

**Figure 63.2 Admitting the recovery burst.** The ready set drains at the capacity of the agent stage, in deadline order.

An eight-hour recovery has a customer side. Cases at the back of the ready set are mostly P3, whose 72-hour deadlines can absorb the delay, but their customers do not know that. A single proactive message through S5 when a case enters the wait ("your delivery is affected by a carrier disruption; we will update you by a stated time") costs one notification per case and removes much of the inbound contact that would otherwise arrive as new chat cases and add to the surge. The stated time comes from the drain estimate, not from a hopeful guess, and is updated if the estimate moves.

### 63.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Event-driven waits | Depends on S9 feed completeness | Escalation timer as backstop; periodic reconciliation for stale waits |
| P1 bounded wait | More alternate bookings, which consume quota | Allocate booking quota by priority ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)) |
| Admission of resumptions | Slower start for some cases after recovery | Deadline ordering protects the urgent ones |
| Jittered timers | Less precise timing | Jitter only non-deadline timers |

### 63.3.6 Residual Risk

- If S9 misses events, cases wait until their escalation timer; the reconciliation job catches stale waits.
- Recovery takes hours even when admission is right; customers need honest communication about expected times.
- Orchestrator persistence under write bursts is covered in [Chapter 71](071-case-database-bottleneck.md).

### 63.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| No event feed for the dependency | Poll at the dependency level (one poll for many cases), not per case. |
| Outage known to be short | Waiting with a short bound may suffice for all priorities. |
| Token capacity raised ([Chapter 65](065-token-rate-limit-twenty-percent.md)) | Recovery admission rate rises; recompute drain time. |

### 63.3.8 The Decision Leadership Must Make

1. **Waiting cases must not poll.** Waits are event-driven with deadline timers only.
2. **Approve wait policies by priority**, including the bound after which P1 cases take an alternate action.
3. **Approve the recovery admission policy**, and the customer communication that goes with a multi-hour recovery.

---

## 63.4 Engineering Execution

### 63.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Remove per-case polling; event waits for carrier status | Orchestrator team; harness team |
| 2 | Shipment-to-case wait index in X1/X2 | Orchestrator team |
| 3 | Wait policy by priority in F3 bundle | Platform team; operations |
| 4 | Resumption admission in X1 | Ingress team |
| 5 | Timer priority classes and jitter | Orchestrator team |
| 6 | Stale-wait reconciliation job | Orchestrator team |
| 7 | Load test with 50,000 waiting workflows | Platform team |

### 63.4.2 Wait Policy

```yaml
wait_policies:
  carrier_status_when_carrier_down:
    P1:
      max_wait_min: 20
      on_expiry: alternate_action      # rebook with alternate carrier or route to human
    P2:
      max_wait_min: 720
      escalate_before_deadline_min: 240
      on_expiry: alternate_action
    P3:
      max_wait_min: 2880
      escalate_before_deadline_min: 600
      on_expiry: alternate_action
  resume_on: [s9_event_for_shipment, carrier_circuit_closed]
  timers:
    deadline: {class: critical, jitter_s: 0}
    escalation: {class: high, jitter_s: 60}
    stale_check: {class: low, jitter_s: 600}
```

### 63.4.3 Event Routing and Admission

```python
"""X1/X2: route carrier events to waiting cases; admit resumptions by deadline."""
import heapq


class ReadySet:
    def __init__(self):
        self._heap = []

    def add(self, case):
        heapq.heappush(self._heap, (case["deadline_ts"], case["case_id"]))

    def take(self, n):
        out = []
        while self._heap and len(out) < n:
            out.append(heapq.heappop(self._heap)[1])
        return out


def on_carrier_event(event, wait_index, cases, ready):
    for case_id in wait_index.pop(event["shipment_id"], []):
        case = cases[case_id]
        case["carrier_event"] = event
        ready.add(case)


def admit_tick(ready, admission_rate_per_min, tick_s, start_case):
    n = int(admission_rate_per_min * tick_s / 60)
    for case_id in ready.take(n):
        start_case(case_id)
```

The admission rate comes from the capacity model ([Chapter 61](061-will-platform-survive-surge.md)) and is reduced if downstream stages report saturation.

### 63.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Poll timers | Prohibited for per-case dependency checks |
| Timer lateness objective | For example, 99% of critical timers within 60 seconds of due |
| Resumption admission | Deadline order; rate from capacity model |
| Stale-wait reconciliation | Hourly; cases waiting beyond policy escalated |

### 63.4.5 Runbook: Carrier Recovery After a Long Outage

1. Confirm the carrier circuit breaker has closed ([Chapter 67](067-retries-doubled-carrier-load.md)) and S9 is delivering.
2. Watch the ready set size and admission rate; confirm deadline ordering.
3. Publish expected drain time (ready set ÷ admission rate) to operations and customer communication.
4. Watch downstream: approval and booking queues will grow as resumed cases reach them (Chapters [69](069-alternate-carrier-sixty-per-minute.md) and [72](072-approval-queue-eight-hundred.md)).
5. After drain, run stale-wait reconciliation to find cases whose events never arrived.


### 63.4.6 Stale-Wait Reconciliation

Event-driven waits depend on events arriving. Feeds drop messages, shipments are relabeled, and routing indexes can miss entries. The reconciliation job finds cases whose wait has outlived what the evidence justifies.

```sql
-- Waiting cases whose shipment has newer carrier events than the case has seen
SELECT w.case_id, w.shipment_id, w.waiting_since, max(e.event_ts) AS latest_event
FROM x2_waits w
JOIN s9_events e ON e.shipment_id = w.shipment_id
WHERE w.wait_type = 'carrier_status'
  AND e.event_ts > w.last_event_seen_ts
GROUP BY 1, 2, 3
HAVING max(e.event_ts) < now() - interval '10 minutes';
```

Each row is a case that should have resumed and did not. The job resumes it through normal admission and records the routing miss, so that the index or feed defect behind it can be fixed.

---

## 63.5 Verification

### 63.5.1 Reproducible Test

1. Create 50,000 waiting workflows with realistic deadlines and timers.
2. Measure worker slot usage, model calls and timer lateness while they wait for one hour.
3. Release 50,000 carrier events within five minutes; measure admission order, agent-stage load and P2 deadline outcomes.

### 63.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Worker occupancy for waiting workflows | Zero slots used by waits |
| Model calls by waiting workflows | Zero |
| Timer lateness | Within objective (for example, 99% of critical timers within 60 seconds) |
| Resumption admission | Deadline order; agent stage within capacity |
| Stale waits | All detected by reconciliation |

### 63.5.3 Sign-Off Evidence

- Load test report at 50,000 waiting workflows.
- Timer lateness distribution by class.
- Recovery burst admission trace.

### 63.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Waiting workflow count | Above planning target |
| Critical timer lateness | Beyond objective |
| Poll-pattern detection (repeated tool calls with no state change) | Any |
| Ready set size and drain estimate | Published during recovery |

### 63.5.5 What the Test Does Not Prove

The test shows the orchestrator holds 50,000 waits cheaply and admits a burst in order. It does not show that every dependency the cases reach after admission can absorb the flow; approval and booking queues will grow during recovery, as [Chapter 61](061-will-platform-survive-surge.md)'s simulation predicts for the outage itself. Recovery planning therefore uses the whole case path, not the orchestrator alone.

---

## 63.6 Leadership Directive

> **Directive: waiting cases cost storage, not compute; they resume on events, and recovery is admitted by deadline at the rate the platform can sustain.**
>
> **Owner:** Head of platform engineering.
>
> **Deliver:** polling removed and resumption admission now; wait policies by priority, timer classes, reconciliation and a 50,000-workflow load test within one quarter.
>
> **Evidence to bring to review:** waiting-workflow load test, timer lateness and recovery drain estimates.
>
> **Escalate immediately if:** critical timers fire late beyond objective; waiting cases consume slots or model calls; or recovery admission is bypassed.
