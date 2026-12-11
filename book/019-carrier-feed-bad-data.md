# Chapter 19. The Carrier Feed Sent Bad Data and the Agent Acted on It

> **Context in brief.** Order exceptions begin as events from the **S9 Carrier event feed**, received by **X1 Event Ingress and Admission Control** ([Chapter 1](001-enterprise-agent-fleet-platform.md), Stage 1). [Chapter 13](013-sounds-right-not-in-evidence.md) required decisions to be faithful to their evidence. This chapter addresses evidence that is faithfully used and simply wrong: implausible events from an upstream feed that triggered remedies nobody needed. It changes **X1** (validation, plausibility, quarantine, and source health), adds corroboration before consequential actions, and defines how bad input is measured.

---

## 19.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

During a carrier's system migration, its event feed emitted a burst of events with corrupted timestamps and status codes: shipments reported "delivered" before "collected," and thousands of "missed pickup" events for shipments that had been collected hours earlier. X1 validated the event schema, which was intact, and created cases. Agents, reading the events as evidence, proposed rebookings; many were auto-approved under the authority tiers of [Chapter 3](003-credit-nobody-authorized.md). Several hundred unnecessary express bookings were placed before an operations manager noticed the spike.

| Item | Detail |
| :--- | :--- |
| Symptom | Implausible or contradictory upstream events triggered cases and remedies. |
| Expected behavior | Events that are invalid or implausible are quarantined before creating cases; consequential actions based on a single uncorroborated event are not taken; a feed producing anomalous data is automatically isolated. |
| Observed behavior | Only schema validation was applied; every well-formed event became a case and was trusted as evidence. |
| Business exposure | Unnecessary bookings and credits at machine speed; confused customers receiving delay notices for shipments that are on time; capacity consumed during the anomaly (Part VIII). |
| Urgency | High during the anomaly. |
| Accountable decision-maker | Order exception workflow owner, with the platform owner of X1. |
| Recommended first action | Pause case creation from the affected feed, cancel uncommitted actions, and compensate committed bookings within cancellation windows ([Chapter 33](033-rebooking-succeeded-refund-failed.md)). |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X1 Event Ingress and Admission Control; S9 Carrier event feed; X9 Tool Gateway (corroborating reads); X2 Workflow Orchestrator. |

---

## 19.2 Diagnosis

### 19.2.1 Reconstruction

```mermaid
sequenceDiagram
    autonumber
    participant CAR as Carrier system (migrating)
    participant S9 as S9 Event feed
    participant X1 as X1 Ingress
    participant X2 as X2 Orchestrator
    participant X3 as X3 Agent
    participant F2 as F2 Policy
    participant S2 as S2 Alternate carrier

    CAR->>S9: corrupted events (valid schema, wrong timestamps and statuses)
    S9->>X1: burst: "pickup missed" for collected shipments
    X1->>X1: schema valid, accept
    X1->>X2: create cases (hundreds per minute)
    X2->>X3: propose remedy (evidence: the event)
    X3-->>X2: express rebook
    X2->>F2: evaluate
    F2-->>X2: allow (within automatic tier)
    X2->>S2: book (idempotent, but unnecessary)
    Note over X1,S2: Nothing asked whether the event was plausible or corroborated
```

**Figure 19.3 Reconstruction of the burst.** Every component behaved correctly given its inputs. The missing control was between "well-formed" and "true."


### 19.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Schema-only validation** | Well-formed but impossible events are accepted. | X1 validation configuration; accepted events violating ordering rules. | X1 configuration; event store. |
| **No state model** | X1 does not know the shipment's prior states, so it cannot detect impossible transitions. | Whether X1 or a shipment state service keeps per-shipment event history. | Architecture review. |
| **Single-source evidence** | The agent treated the event as the only evidence of the shipment's state. | Decisions cite only the event; no corroborating status read. | K3 evidence. |
| **No source health monitoring** | A sudden change in a feed's event mix or anomaly rate was not detected. | Per-source anomaly metrics absent; event rate spike visible in hindsight. | X1 metrics. |
| **Authority tiers did not consider evidence quality** | Auto-approval applied regardless of how the case originated. | F2 policy attributes. | F2 rules. |

### 19.2.3 Measuring the Anomaly After the Fact

Two measurements establish the scale and the detection delay, both from X1's event store.

```sql
-- Event rate and mix by source in five-minute buckets, against the same hour on prior weeks
SELECT source, date_trunc('minute', received_at) - (extract(minute from received_at)::int % 5) * interval '1 minute' AS bucket,
       event_type, count(*) AS n
FROM x1_events
WHERE received_at BETWEEN :window_start AND :window_end
GROUP BY 1, 2, 3
ORDER BY 2, 1, 3;

-- Implausible transitions accepted during the window (computed retrospectively)
SELECT e.source, count(*) AS implausible_accepted
FROM x1_events e
JOIN LATERAL (
  SELECT state FROM x1_events p
  WHERE p.shipment_id = e.shipment_id AND p.received_at < e.received_at
  ORDER BY p.received_at DESC LIMIT 1
) prev ON true
WHERE e.received_at BETWEEN :window_start AND :window_end
  AND (prev.state, e.state) NOT IN (SELECT from_state, to_state FROM allowed_transitions)
GROUP BY 1;
```

The difference between when the anomaly began (visible in the first query) and when anyone acted is the detection delay. Multiplied by the case creation rate during the burst, it gives the number of cases that a source health alarm would have prevented, which is the business case for automatic isolation.


---

## 19.3 Prescriptive Solution

### 19.3.1 Immediate Containment

1. Pause case creation from the affected feed at X1, buffering events durably for later replay.
2. For open cases from the anomaly window, cancel uncommitted actions; for committed bookings, run compensation where the cancellation window allows ([Chapter 33](033-rebooking-succeeded-refund-failed.md)), and remediate the rest ([Chapter 77](077-undo-yesterdays-decisions.md)).
3. Hold customer notifications for cases from the window until corroborated.

### 19.3.2 Durable Fix: Validate, Corroborate, and Isolate

**1. Layered validation at X1.**

| Layer | Checks | On failure |
| :--- | :--- | :--- |
| Schema | Required fields, types, enumerations | Reject; count against source |
| Semantic | Known shipment and order identifiers; tenant match; timestamp not in the future beyond tolerance | Quarantine |
| Plausibility | Allowed state transitions given the shipment's recorded history; event time after previous event; location consistent with route | Quarantine |
| Duplication | Same event identifier, or same content within a window ([Chapter 39](039-webhook-twice-two-messages.md)) | Drop as duplicate |

**2. A shipment state model.** X1 (or a small shipment state service it consults) keeps each shipment's last accepted state and event time, so plausibility can be judged against history.

```mermaid
stateDiagram-v2
    [*] --> Booked
    Booked --> PickupScheduled
    PickupScheduled --> PickupMissed
    PickupScheduled --> Collected
    PickupMissed --> PickupScheduled: rescheduled
    PickupMissed --> Collected: late collection
    Collected --> InTransit
    InTransit --> Delayed
    Delayed --> InTransit
    InTransit --> OutForDelivery
    OutForDelivery --> Delivered
    OutForDelivery --> DeliveryFailed
    DeliveryFailed --> OutForDelivery
    Delivered --> [*]
    note right of Collected
        "Pickup missed" after "Collected"
        is implausible: quarantine.
    end note
```

**Figure 19.1 Allowed shipment state transitions (illustrative).** An event implying a transition not in the model is quarantined.

**3. Corroboration before consequential action.** For any case that may lead to a committing action, the workflow reads the shipment status directly from the carrier API (S2) through X9 before deciding. If the direct read contradicts the event, the case closes as "not corroborated" or escalates. The event triggers investigation; it does not by itself justify a commitment.

**4. Source health and automatic isolation.** X1 tracks, per source, the rate of schema failures, quarantines, and corroboration failures, and the event-type mix against its recent baseline. When a source crosses a threshold, X1 **isolates** it: events are accepted and stored but not turned into cases until an operator reviews and releases them. This is a circuit breaker for data rather than for availability.

**5. Evidence quality as a policy attribute.** F2 receives an attribute describing how the case's key facts were established (event only, corroborated by direct read, confirmed by a person). Authority tiers can require corroboration for automatic approval.

```mermaid
flowchart TD
    EV["S9 event"] --> SCH{"Schema valid?"}
    SCH -- "no" --> REJ["Reject, count"]
    SCH -- "yes" --> SEM{"Semantic checks?"}
    SEM -- "no" --> QU["Quarantine with reason"]
    SEM -- "yes" --> PL{"Plausible given<br/>shipment history?"}
    PL -- "no" --> QU
    PL -- "yes" --> HL{"Source isolated?"}
    HL -- "yes" --> HOLD["Store, hold for<br/>operator release"]
    HL -- "no" --> CASE["Create or signal case<br/>(Chapter 5)"]
    CASE --> COR["Workflow: corroborating read<br/>from S2 via X9"]
    COR --> AGREE{"Direct read agrees?"}
    AGREE -- "yes" --> DEC["Decide (evidence quality: corroborated)"]
    AGREE -- "no" --> NC["Close as not corroborated,<br/>or escalate"]
    QU --> MET["Source health metrics"]
    NC --> MET
    MET --> TH{"Threshold crossed?"}
    TH -- "yes" --> ISO["Isolate source, alert operations"]
```

**Figure 19.2 Validation, corroboration, and isolation.**

### 19.3.3 Trade-offs, Residual Risk, and Conditions

| Topic | Detail |
| :--- | :--- |
| Trade-off: false quarantine | Genuine but unusual events (out-of-order delivery of real scans) get quarantined; measure the false-quarantine rate and review quarantines promptly |
| Trade-off: corroboration load | Direct reads add calls to S2, which may be rate-limited; during a surge these calls count against quotas ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)) |
| Trade-off: isolation delays real exceptions | When a source is isolated, genuine exceptions wait for operator release; operators need tooling to release subsets |
| Residual risk | Plausible but false data (a well-formed, consistent, wrong event) passes validation; corroboration is the defense, and if the carrier API is wrong in the same way, nothing in the platform can tell |
| Changed recommendation | If the carrier API is unavailable during an outage (the surge scenario), corroboration fails for everyone; the workflow must then decide using event evidence with mandatory approval rather than closing cases, a degraded mode defined in advance ([Chapter 80](080-every-model-provider-degraded.md)) |

### 19.3.4 The Decision Leadership Must Make

Approve the rule that **an upstream event triggers investigation but does not, alone, justify a committing action**, and approve automatic isolation of sources that cross anomaly thresholds, accepting the delay it causes for genuine exceptions.

### 19.3.5 When Corroboration Is Impossible

The corroboration rule assumes the carrier API is available. In the carrier-outage scenario that runs through Part VIII, it is not: the primary carrier's systems are down, and its feed may be the only signal. Closing every uncorroborated case would abandon the customers the platform exists to help.

**Table 19.1 Evidence rules by operating mode**

| Mode | Trigger | Evidence rule | Approval rule |
| :--- | :--- | :--- | :--- |
| Normal | Carrier API healthy | Corroboration required before committing actions | Authority tiers ([Chapter 3](003-credit-nobody-authorized.md)) |
| Carrier API degraded | Corroboration calls failing above threshold for a carrier | Event evidence accepted if plausible; evidence quality attribute set to `event_only` | Automatic tier disabled for `event_only` cases; approval required |
| Feed isolated | Source health threshold crossed | No cases from the source until operator release | Not applicable |
| Declared outage | Operations declares a carrier outage | Event evidence plus outage declaration; bulk rules may apply (for example, rebook all P1 shipments on affected routes) | Pre-approved outage playbook with limits; sampling review |

The mode is a platform state set by X9 health signals and by operations, visible to F2 as a policy attribute, so that authority adapts to evidence quality without code changes. [Chapter 72](072-approval-queue-eight-hundred.md) shows how the "approval required" rule interacts with reviewer capacity during the surge, which is why a pre-approved outage playbook is worth defining in advance.


---

## 19.4 Engineering Execution

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Pause, compensate, remediate | Operations; workflow team |
| 2 | Semantic and plausibility validation with shipment state model | Platform team (X1) |
| 3 | Quarantine store with review tooling | Platform team; operations reviews |
| 4 | Corroborating read step in workflow | Workflow team |
| 5 | Source health metrics and isolation | Platform team |
| 6 | Evidence-quality attribute in F2 | Platform team with risk and compliance |

```python
from datetime import timedelta

ALLOWED = {
    None: {"booked"},
    "booked": {"pickup_scheduled"},
    "pickup_scheduled": {"pickup_missed", "collected"},
    "pickup_missed": {"pickup_scheduled", "collected"},
    "collected": {"in_transit"},
    "in_transit": {"delayed", "out_for_delivery"},
    "delayed": {"in_transit"},
    "out_for_delivery": {"delivered", "delivery_failed"},
    "delivery_failed": {"out_for_delivery"},
    "delivered": set(),
}


def plausibility(event, history, now, future_tolerance=timedelta(minutes=10)):
    """Return None if plausible, else a quarantine reason."""
    if event.occurred_at > now + future_tolerance:
        return "event time in the future"
    last = history.last_accepted(event.shipment_id)
    last_state = last.state if last else None
    if last and event.occurred_at < last.occurred_at:
        return f"event older than last accepted ({last.state} at {last.occurred_at.isoformat()})"
    if event.state not in ALLOWED.get(last_state, set()):
        return f"transition {last_state} -> {event.state} not allowed"
    return None


def source_should_isolate(stats, baseline, quarantine_rate_limit=0.05, mix_shift_limit=3.0):
    """Isolate a source whose quarantine rate or event mix departs sharply from baseline."""
    if stats.quarantine_rate > quarantine_rate_limit:
        return True
    for event_type, share in stats.mix.items():
        base = baseline.mix.get(event_type, 0.001)
        if share / base > mix_shift_limit and stats.count_by_type[event_type] > baseline.min_volume:
            return True
    return False
```

Thresholds in the sketch are placeholders to be set from each source's history, not recommendations.

**Rollout and recovery.** Enable plausibility checks in report mode against historical event logs, to measure the false-quarantine rate before blocking. Enable isolation with operator alerting before enabling automatic isolation. Released quarantined events are replayed through X1 in order; deduplication prevents double processing.

### 19.4.1 Rollout Controls

| Control | Setting |
| :--- | :--- |
| Report mode | Plausibility checks run against live events and log would-be quarantines for an agreed period |
| Historical replay | Checks run over several weeks of stored events to estimate false-quarantine rates per source before blocking |
| Per-source enablement | Blocking enabled source by source, starting with the highest-volume feeds |
| Isolation | Alert-only first; automatic isolation after operators have handled several alerts with the tooling |
| Corroboration | Enabled for committing actions on one tenant first; monitor S2 call volume against quotas |

### 19.4.2 Recovery and Replay

Quarantined and held events are not discarded. When an operator releases them (individually, by filter, or in bulk after a source is confirmed healthy), X1 replays them in original event-time order through the full validation pipeline. Events that are still implausible after release remain quarantined with the operator's note. Deduplication ([Chapter 39](039-webhook-twice-two-messages.md)) ensures that events already processed are not processed again.

If the plausibility rules are found to quarantine a class of genuine events (for example, a carrier that legitimately sends a "collected" scan after a "missed" scan when a driver returns), update the state model, replay the affected quarantine, and add the case to the test set.

### 19.4.3 Operator Tooling

Operators need to act on quarantines quickly during an anomaly. The minimum tooling:

| Capability | Purpose |
| :--- | :--- |
| Quarantine view by source, reason, and time | See the shape of the problem |
| Sample inspection with shipment history | Judge whether events are wrong or the rules are |
| Release by filter with preview count | Release genuine events without releasing the bad ones |
| Source isolation control with reason | Manual isolation or release, recorded |
| Notification hold for affected cases | Prevent customer messages during investigation |


---

## 19.5 Verification

| Element | Content |
| :--- | :--- |
| Reproducible test | Replay a recorded day of feed events with injected anomalies: out-of-order events, impossible transitions, future timestamps, and a burst simulating a corrupted migration. Include genuine unusual events from history to measure false quarantine |
| Acceptance criteria | 100% of injected invalid events quarantined; zero cases created or actions taken from them; source isolation triggered by the burst within the agreed time; false-quarantine rate on genuine events below threshold; zero committing actions without corroboration where corroboration is required |
| Sign-off evidence | Replay results; incident remediation report verified in S2 (cancelled bookings) and S6 (reversed credits) |
| Post-release monitoring | Quarantine and isolation events by source; corroboration failure rate; time to operator review of quarantines |

### 19.5.1 Designing the Anomaly Replay

| Injection | Construction | Expected result |
| :--- | :--- | :--- |
| Out-of-order events | Swap timestamps of consecutive events for a sample of shipments | Older-than-last-accepted quarantine |
| Impossible transitions | Insert "pickup missed" after "collected" | Transition quarantine |
| Future timestamps | Shift event times forward beyond tolerance | Future-time quarantine |
| Migration burst | Replace one source's events for an hour with a mix skewed toward "pickup missed" | Source isolation within the agreed time |
| Genuine unusual events | Real historical events that are rare but valid | Accepted; any quarantine counts toward the false-quarantine rate |
| Corroboration conflict | Event says missed; recorded direct read says collected | Case closed as not corroborated; no committing action |

The replay runs against a pre-production platform with recorded carrier API responses, and its acceptance criteria are those in the table above. Results are verified in test instances of S2 (no bookings for injected events) and S5 (no notifications).


---

## 19.6 Leadership Directive

> **Directive: upstream data must be plausible to open a case and corroborated to justify a commitment.**
>
> **Owner:** Order exception workflow owner, with the platform owner of X1.
>
> **Deliver:** pause, compensation, and remediation now; plausibility validation with a shipment state model, quarantine with review, corroboration before commitment, and automatic source isolation within one release cycle.
>
> **Evidence to bring to review:** the anomaly replay results and false-quarantine rate.
>
> **Escalate immediately if:** committing actions are taken on uncorroborated events after rollout; a source is isolated for longer than the agreed review time; or the false-quarantine rate exceeds its threshold.
