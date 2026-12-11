# Chapter 39. A Webhook Arrived Twice and the Customer Got Two Messages

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), external events enter through the **X1 Event Ingress and Admission** service, including carrier status webhooks from the **S9 Carrier Event Feed**, and customer messages leave through the **S5 Customer Notification Service**. This chapter addresses duplicate and out-of-order events: the same webhook delivered twice, or a later event arriving before an earlier one. It makes inbound deduplication and ordering a property of X1, and uses an outbox pattern so that each intended customer message is sent exactly once, even when events, workers or relays repeat.

---

## 39.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

During a period of network instability, the carrier's event feed retried webhook deliveries for which it had not received an acknowledgement in time. Many "delivery exception" events arrived two or three times, seconds apart. Each delivery started a new case in the workflow, and each case sent the customer a "your parcel is delayed" message. Some customers received three identical messages. Worse, a few "delivered" events arrived before the "out for delivery" events that preceded them, and the workflow sent "your parcel is out for delivery" after the parcel had already been delivered.

| Item | Detail |
| :--- | :--- |
| Symptom | Duplicate inbound events produced duplicate cases and duplicate customer messages; reordered events produced messages that contradicted reality. |
| Expected behavior | Each distinct event is processed once; events are applied in a valid order for the shipment's state; each intended customer message is sent exactly once. |
| Observed behavior | No deduplication at ingress; no ordering logic; notifications sent directly from workflow steps without an outbox. |
| Business exposure | Customer annoyance and confusion; contact-center load; erosion of trust in communications; wasted model and worker capacity on duplicate cases. |
| Urgency | Medium-high, rising with event volume (surges multiply retries). |
| Accountable decision-maker | Head of platform engineering. |
| Recommended first action | Deduplicate inbound events by the provider's event identifier at X1, and add a per-case message key at S5 to suppress duplicate sends. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X1 Event Ingress and Admission; S5 Customer Notification Service; S9 Carrier Event Feed; X2 Workflow Orchestrator; K1 Case Contract. |

---

## 39.2 Diagnosis

### 39.2.1 At-Least-Once Is the Normal Case

Webhook senders and message systems generally deliver at least once: when they are not sure a delivery succeeded, they retry. Duplicates are therefore normal, not exceptional, and they increase when networks are unstable or receivers are slow, which is exactly what happens during surges. Ordering is also not guaranteed across retries or parallel deliveries.

The same is true inside the platform. The outbox pattern, which this chapter recommends for sending messages, itself notes that "the Message relay might publish a message more than once," for example after a crash between publishing and recording that it published, and that consumers must therefore be idempotent [1]. Exactly-once *delivery* is not available end to end; exactly-once *effects* are achieved by deduplicating at each boundary.

### 39.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No inbound deduplication** | Each delivery became a new case. | Multiple cases with the same provider event identifier. | X1 logs; K1 case source. |
| **Case identity by event, not by shipment** | New event created a new case rather than updating the open case. | Multiple open cases for one shipment. | K1 records. |
| **No ordering rules** | Events applied in arrival order. | State transitions that are impossible in sequence (delivered → out for delivery). | Case event history. |
| **Direct sends** | Workflow steps called S5 directly without a message key. | Duplicate messages with identical content. | S5 logs. |
| **Slow acknowledgement** | X1 acknowledged after processing, causing sender retries. | Ack latency above sender timeout. | X1 metrics. |

### 39.2.3 Evidence Query

```sql
-- Duplicate messages per shipment and the inbound events behind them
SELECT n.shipment_id,
       n.template_id,
       count(*) AS messages,
       count(DISTINCT n.case_id) AS cases,
       count(DISTINCT e.provider_event_id) AS distinct_events,
       count(e.delivery_id) AS deliveries
FROM s5_notifications n
JOIN k1_cases c ON c.case_id = n.case_id
JOIN x1_inbound_events e ON e.event_id = c.source_event_id
WHERE n.sent_at BETWEEN :t0 AND :t1
GROUP BY n.shipment_id, n.template_id
HAVING count(*) > 1
ORDER BY messages DESC;
```

If `distinct_events` is 1 and `deliveries` is greater than 1, the duplicates came from redelivery of the same event.

```mermaid
sequenceDiagram
    autonumber
    participant S9 as Carrier event feed
    participant X1 as X1 Ingress
    participant X2 as X2 Orchestrator
    participant S5 as Notification

    S9->>X1: event E1 (delivery exception)
    X1->>X2: start case A
    Note over S9: no ack within sender timeout
    S9->>X1: event E1 again
    X1->>X2: start case B
    X2->>S5: case A: send delay message
    X2->>S5: case B: send delay message
    Note over S5: customer receives two messages
```

**Figure 39.1 Reconstruction.** One event, two cases, two messages.

### 39.2.4 What Duplicates Cost in a Surge

Duplicate messages are the visible harm. Duplicate cases also consume capacity at the moment it is scarcest.

> **Calculated expectation, illustrative, using assumptions A3, A5, A6 and A7 ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.10).** During the outage, 120 cases arrive per minute. If 5% of exception events are delivered twice and each duplicate starts a case, about 6 duplicate cases start per minute. Each case makes 7.7 model calls of 6,000 input and 400 output tokens, so duplicates consume about 6 × 7.7 × 6,000 ≈ 277,000 input tokens and 18,500 output tokens per minute. Against the gateway limits of 5,000,000 input and 400,000 output tokens per minute, that is about 5.5% and 4.6% of capacity spent on work that should not exist, at the point where input tokens are already the binding constraint ([Chapter 65](065-token-rate-limit-twenty-percent.md)). The 5% duplicate rate is an illustrative assumption.

Deduplication at ingress is therefore a capacity control as well as a customer-experience control.


### 39.2.5 Where Duplicates Come From

Duplicates enter at several points, not only at the provider's webhook. Each needs its own key.

| Source | Mechanism | Key that deduplicates it |
| :--- | :--- | :--- |
| Provider retries | Sender did not see acknowledgement in time | Provider event identifier (or stable digest) |
| Multiple providers reporting the same fact | Primary and alternate carrier both report delivery | Subject plus event type plus event time window |
| Platform redelivery | Queue redelivers after worker crash ([Chapter 29](029-worker-crash-case-started-over.md)) | Step identity in the orchestrator |
| Workflow re-decision | A case re-decides after a conflict ([Chapter 34](034-acted-on-changed-order.md)) and decides to send the same notice | Message key by intent |
| Outbox relay | Relay crashes after send, before mark | Message key at S5 |
| Human action | A representative resends manually from S4 | Message key shown in S4, with warning on resend |

---

## 39.3 Prescriptive Solution

### 39.3.1 Immediate Containment

1. Deduplicate inbound events by provider event identifier at X1, with a retention window longer than the sender's retry period.
2. Route events for a shipment with an open case to that case rather than starting a new one.
3. Suppress duplicate sends at S5 with a per-case message key.
4. Acknowledge webhooks as soon as the event is durably recorded, before processing.

### 39.3.2 Durable Fix: Deduplicate In, Order Correctly, Send Through an Outbox

**1. Inbound deduplication at X1.** X1 records each inbound event's provider identifier (or, where the provider gives none, a digest of the stable fields) in a deduplication store, and drops repeats within the retention window. It acknowledges the sender once the event is durably recorded.

**2. Case identity by business subject.** An event is routed to the open case for its subject (shipment or order). A new case starts only if none is open. This uses the subject claims from [Chapter 5](005-two-workflows-same-order.md).

**3. Ordering by shipment state.** Events carry the provider's event time and, where available, a sequence number. The case applies events through a state machine that rejects impossible transitions (delivered → out for delivery) and holds briefly for missing predecessors when sequence numbers show a gap. Late events that would move state backward are recorded but not acted on.

**4. Outbox for customer messages.** A workflow step that decides to notify writes a message record to an outbox, in the same transaction as the case state update, with a message key derived from the case and the message's purpose (for example, `msg:{case_id}:delay_notice:v1`). A relay sends outbox records to S5. Because the relay may send a record more than once [1], S5 (or the relay's sending adapter) deduplicates by message key.

**5. Message keys express intent.** The key identifies the intended message, not the attempt. Two different intended messages (a delay notice and a later delivery confirmation) have different keys. A repeated decision to send the same notice has the same key.

```mermaid
flowchart LR
    S9["S9 event feed<br/>(at-least-once)"] --> X1["X1: record event,<br/>ack, dedupe by event id"]
    X1 --> ROUTE{"Open case for<br/>shipment?"}
    ROUTE -- "yes" --> CASE["Apply to case via<br/>state machine (ordering rules)"]
    ROUTE -- "no" --> NEW["Start case (subject claim)"]
    NEW --> CASE
    CASE --> TX["Same transaction:<br/>case state + outbox record<br/>(message key)"]
    TX --> RELAY["Outbox relay<br/>(may repeat)"]
    RELAY --> S5["S5: dedupe by message key,<br/>send once"]
```

**Figure 39.2 Exactly-once effects from at-least-once parts.** Each boundary deduplicates by a stable key.

### 39.3.3 Event Ordering State Machine

```mermaid
stateDiagram-v2
    [*] --> Booked
    Booked --> InTransit
    InTransit --> Exception
    Exception --> InTransit: recovered
    InTransit --> OutForDelivery
    Exception --> OutForDelivery
    OutForDelivery --> Delivered
    OutForDelivery --> Exception: failed attempt
    Delivered --> [*]
```

**Figure 39.3 Allowed shipment transitions.** An event that implies a transition not in this diagram, such as Delivered to OutForDelivery, is recorded and ignored for decisions and messages.

### 39.3.4 Retention and Window Choices

| Parameter | Guidance |
| :--- | :--- |
| Inbound dedupe retention | Longer than the sender's maximum retry period, with margin; obtained from provider documentation or measured |
| Message key retention at S5 | At least the case lifetime plus margin |
| Hold for missing predecessors | Short (seconds to a few minutes); after that, apply with the gap recorded |
| Acknowledgement latency | Well below the sender's timeout; acknowledge after durable record, not after processing |

### 39.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Dedupe stores | Storage and lookups at ingress | Small keys with expiry |
| Holding for predecessors | Slight delay on some events | Short hold; most events arrive in order |
| Outbox adds a relay | Messages are sent asynchronously | Relay latency is typically seconds |
| Providers without event identifiers | Digest-based dedupe may merge distinct identical events | Include timestamps and sequence in the digest |

### 39.3.6 Residual Risk

- Events redelivered after the dedupe retention window are processed again; the case state machine and message keys limit the effect.
- Providers that change event identifiers on retry defeat identifier-based dedupe; digests help.
- Messages sent through channels outside S5 bypass message-key deduplication.

### 39.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Provider guarantees exactly-once delivery with ordering | Keep deduplication anyway; guarantees break under failures. |
| Messages are idempotent by nature (status page update) | Outbox optional; dedupe still reduces load. |
| Very high event volume | Partition dedupe store by subject; same design. |

### 39.3.8 The Decision Leadership Must Make

1. **Adopt the principle** that every boundary deduplicates by a stable key, and that customer messages are sent only through the outbox.
2. **Set the standard** that a customer receives each intended message once.

---

## 39.4 Engineering Execution

### 39.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | X1 dedupe by provider event identifier; early ack | Platform team |
| 2 | Route events to open case by subject | Platform team (X1, X2) |
| 3 | Message key suppression at S5 | Notification team |
| 4 | Shipment state machine with ordering rules | Workflow team |
| 5 | Outbox table and relay | Platform team |
| 6 | Remove direct S5 calls from workflow code | Workflow team |
| 7 | Duplicate and reorder test harness | Platform team |

### 39.4.2 Ingress Deduplication and Routing

```python
"""X1 ingress: record, acknowledge, deduplicate, route by subject."""
import hashlib
import json


def event_key(evt):
    if evt.get("provider_event_id"):
        return f"{evt['provider']}:{evt['provider_event_id']}"
    stable = {k: evt.get(k) for k in ("provider", "shipment_id", "event_type", "event_time", "sequence")}
    return "digest:" + hashlib.sha256(json.dumps(stable, sort_keys=True).encode()).hexdigest()


def receive(evt, dedupe_store, durable_log, ack, route):
    key = event_key(evt)
    if not dedupe_store.add_if_absent(key, ttl_hours=72):
        ack()                                   # duplicate: acknowledge, do nothing
        return "duplicate"
    durable_log.append(key, evt)
    ack()                                       # ack after durable record, before processing
    route(evt)                                  # asynchronous: to open case or new case
    return "accepted"
```

### 39.4.3 Outbox Write and Relay

```sql
-- Outbox table, written in the same transaction as the case state change
CREATE TABLE notification_outbox (
  message_key   text PRIMARY KEY,          -- e.g. msg:{case_id}:delay_notice:v1
  case_id       text NOT NULL,
  template_id   text NOT NULL,
  payload       jsonb NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now(),
  relayed_at    timestamptz
);

-- In the workflow step's transaction:
-- UPDATE k1_cases SET state = 'customer_notified_delay' WHERE case_id = :case_id;
-- INSERT INTO notification_outbox (message_key, case_id, template_id, payload)
-- VALUES (:key, :case_id, 'delay_notice', :payload)
-- ON CONFLICT (message_key) DO NOTHING;
```

The primary key on `message_key` makes the insert idempotent: a repeated decision to send the same notice does not create a second record. The relay reads unrelayed records, sends each to S5 with its message key, and marks it relayed. S5 deduplicates by key, covering relay repeats.

### 39.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Direct calls to S5 from workflow code | Prohibited; linted in CI |
| Dedupe retention | Configured per provider from documented retry periods |
| Out-of-order events | Recorded; ignored for decisions if transition invalid |
| Duplicate message audit | Daily, by shipment and template |

Recovery for affected customers: where contradictory messages were sent (out for delivery after delivered), a short correction is sent through the outbox with its own key.

### 39.4.5 Message Frequency Guard

Even with exact-once sends per intended message, a case can legitimately decide to send many different messages in a short time during a chaotic outage (delay notice, rebooking confirmation, new window, refund confirmation). The notification step applies a frequency guard per customer: messages within a short window are combined into one where the templates allow, and a cap on messages per customer per day applies, with exceptions for messages the customer must receive (for example, a changed delivery address confirmation). The guard's settings are owned by customer communications and recorded in the notification bundle.

### 39.4.6 Runbook: Inbound Duplicate Storm

| Step | Action |
| :--- | :--- |
| 1 | Check X1 acknowledgement latency; slow acks cause sender retries |
| 2 | Confirm deduplication is dropping repeats (duplicate rate counter rising, case starts flat) |
| 3 | If dedupe store is under pressure, scale it before raising retention |
| 4 | Check outbox backlog; confirm S5 key suppression is active |
| 5 | Contact the provider if duplicates persist after acknowledgement latency is normal |


---

## 39.5 Verification

### 39.5.1 Reproducible Test

**Duplicate and reorder injection.** A test harness replays a recorded event stream through X1 with:

1. Each event duplicated two or three times at random intervals.
2. Pairs of events swapped in order.
3. Relay crashes injected after sending and before marking relayed.

For each shipment, the test checks that exactly one case exists, the final state matches the true final state, and exactly one message was sent for each intended message.

### 39.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Messages per intended message under injection | Exactly one |
| Cases per shipment exception | Exactly one |
| Messages contradicting the true shipment state | Zero |
| Acknowledgement latency | Below sender timeout at surge volume |
| Direct S5 calls in workflow code | Zero |

### 39.5.3 Sign-Off Evidence

- Injection test results.
- Daily duplicate audit after release.
- Ingress acknowledgement latency at surge load ([Chapter 61](061-will-platform-survive-surge.md) capacity tests).

### 39.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Inbound duplicate rate by provider | Spike (provider retry storm; check ack latency) |
| Out-of-order events | Spike (provider issue) |
| Outbox backlog age | Above threshold |
| Duplicate messages in audit | Any |

---

## 39.6 Leadership Directive

> **Directive: customers receive each intended message exactly once, whatever the senders and our own components repeat.**
>
> **Owner:** Head of platform engineering.
>
> **Deliver:** inbound deduplication, early acknowledgement, subject routing and S5 message keys now; shipment ordering state machine and outbox for all customer messages within one release cycle.
>
> **Evidence to bring to review:** injection test results, duplicate audit, and acknowledgement latency at surge load.
>
> **Escalate immediately if:** any customer receives duplicate or contradictory messages; acknowledgement latency approaches sender timeouts; or a workflow sends messages outside the outbox.

---

## References

Retrieved 2026-12-11.

1. Richardson, C. "Pattern: Transactional outbox." microservices.io. <https://microservices.io/patterns/data/transactional-outbox.html>
