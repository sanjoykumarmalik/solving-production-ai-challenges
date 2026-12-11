# Chapter 28. The Agent Timed Out After Booking a Shipment. Should It Retry?

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), every action on an external system passes through the **X9 Tool Gateway**, the **X2 Workflow Orchestrator** decides when steps run and retry, and the **F6 Decision Record Ledger** records what was decided and done. This chapter addresses the most common source of duplicate side effects: a call that times out after the external system may have acted. It introduces an explicit "outcome unknown" state, idempotency keys that the gateway carries to systems that support them, an action ledger and reconciliation for systems that do not, and retry rules that never repeat an action whose result is unknown.

---

## 28.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

During a carrier outage, the workflow rebooked delayed parcels with an alternate carrier (S2). The alternate carrier's booking API slowed under the extra load. The tool call to book a shipment had a 30-second timeout; many calls exceeded it. The workflow's retry policy treated the timeout as a failure and retried the booking up to three times.

The following week, the warehouse (S3) reported pallets of parcels with two or three shipping labels each from the alternate carrier, and the carrier's invoice showed bookings that had been paid for but never collected. The carrier had completed many of the "timed-out" bookings; the platform had never learned of them, and each retry created another booking. During the same surge, the duplicate bookings also consumed the alternate carrier's booking quota (assumption A9, 60 bookings per minute), crowding out cases that had not been booked at all.

| Item | Detail |
| :--- | :--- |
| Symptom | Timed-out booking calls were retried; the carrier had completed many of them; duplicate shipments and charges followed. |
| Expected behavior | A timeout on a side-effecting call leaves the action in an "outcome unknown" state; the platform determines the outcome before deciding whether to act again; retries reuse an idempotency key. |
| Observed behavior | Timeout treated as failure; blind retry with new requests. |
| Business exposure | Duplicate carrier charges; warehouse confusion; quota wasted during the surge when it was scarcest; customer notifications with conflicting tracking numbers. |
| Urgency | High. |
| Accountable decision-maker | Head of platform engineering (X9 and retry policy), with the order exception workflow owner. |
| Recommended first action | Stop automatic retries of side-effecting tool calls on timeout; reconcile recent bookings against the carrier's records and cancel duplicates. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X9 Tool Gateway; X2 Workflow Orchestrator; F6 Decision Record Ledger; S2 Carrier APIs; S3 Warehouse Management. |

### 28.1.1 Why the Surge Made It Worse

> **Calculated expectation, illustrative, using assumptions A2, A3, A8 and A9 ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.10).** During the outage, 120 cases arrive per minute, 70% need rebooking, and each needs about 1.05 booking attempts, giving 120 × 0.70 × 1.05 = 88.2 booking attempts per minute against a quota of 60. Suppose 10% of booking calls time out under load and the carrier actually completed half of those. With three blind retries, each completed-but-timed-out booking can produce up to three extra bookings. Even if only one extra booking results on average, 88.2 × 0.10 × 0.5 ≈ 4.4 duplicate bookings per minute consume quota. Over a 180-minute outage, that is about 790 duplicate bookings and about 790 quota slots lost to cases that were already booked. The percentages here are illustrative assumptions, not measurements.

---

## 28.2 Diagnosis

### 28.2.1 Three Outcomes, Not Two

A call to an external system that changes state can end in three ways from the caller's point of view.

| Outcome | What the caller knows | Safe next step |
| :--- | :--- | :--- |
| **Succeeded** | The system confirmed the action | Record and continue |
| **Failed** | The system confirmed it did not act (for example, validation error before processing) | Fix and retry, or route |
| **Unknown** | No confirmation either way (timeout, connection reset, gateway error after send) | Determine the outcome before acting again |

The incident treated "unknown" as "failed." The rule that prevents duplicates is simple to state: **never repeat a side-effecting action whose outcome is unknown unless the repeat is guaranteed to be idempotent.**

### 28.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Timeout treated as failure** | Retry policy did not distinguish unknown outcomes. | Retries after timeouts on side-effecting tools. | X2 retry history; X9 logs. |
| **No idempotency key** | Each retry was a new request to the carrier. | Carrier records show distinct bookings with the same order reference. | S2 booking records; X9 request logs. |
| **Carrier lacks idempotency support** | The carrier API offers no idempotency mechanism. | Carrier API documentation. | Integration contract. |
| **No reconciliation lookup** | The platform did not query the carrier before retrying. | No lookup calls between timeout and retry. | X9 logs. |
| **Timeout too short under load** | Calls took longer than the timeout but succeeded. | Carrier-side processing times above the platform timeout. | S2 response metadata; carrier reports. |
| **Agent retried at the reasoning level** | The model, seeing an error, called the booking tool again. | Repeated booking tool calls within one agent step. | K6 traces ([Chapter 26](026-agent-loops-forty-tool-calls.md)). |

The last cause matters in agent systems specifically. Even if the orchestrator does not retry, an agent that receives a timeout error may decide to "try again." Retries must be governed at the gateway, not left to the model.

### 28.2.3 Evidence Query

```sql
-- Duplicate bookings per case in the carrier's records, joined with platform timeouts
SELECT b.order_ref,
       count(*) AS carrier_bookings,
       sum(CASE WHEN x.outcome = 'timeout' THEN 1 ELSE 0 END) AS platform_timeouts,
       min(b.created_at) AS first_booking,
       max(b.created_at) AS last_booking
FROM s2_booking_export b
LEFT JOIN x9_tool_calls x
  ON x.tool = 'carrier.book_shipment'
 AND x.args ->> 'order_ref' = b.order_ref
 AND x.started_at BETWEEN b.created_at - interval '5 minutes' AND b.created_at + interval '5 minutes'
WHERE b.created_at BETWEEN :outage_start AND :outage_end + interval '6 hours'
GROUP BY b.order_ref
HAVING count(*) > 1
ORDER BY carrier_bookings DESC;
```

### 28.2.4 Reconstruction

```mermaid
sequenceDiagram
    autonumber
    participant X2 as X2 Orchestrator
    participant X9 as X9 Tool Gateway
    participant S2 as Alternate carrier API

    X2->>X9: book_shipment(order, parcel)
    X9->>S2: POST booking (no idempotency key)
    Note over S2: booking created, response slow
    X9-->>X2: timeout after 30 s
    X2->>X9: retry book_shipment
    X9->>S2: POST booking (new request)
    S2-->>X9: booking 2 confirmed
    X9-->>X2: success (booking 2)
    Note over S2: booking 1 exists, unknown to platform
```

**Figure 28.1 Reconstruction.** The first booking succeeded; the platform recorded only the second.

---

## 28.3 Prescriptive Solution

### 28.3.1 Immediate Containment

1. Disable automatic retries on timeout for all side-effecting tools at X9 and X2.
2. Reconcile bookings since the outage began against carrier records; cancel duplicates within the carrier's cancellation window; correct tracking numbers in S1 and notify customers who received conflicting information.
3. Remove the booking tool from the agent's direct retry path: the tool returns "outcome unknown" with an instruction not to retry, and the gateway refuses a second booking for the same case and parcel while one is unresolved.

### 28.3.2 Durable Fix: Idempotent Actions With Explicit Unknown State

**1. Every side-effecting action has an idempotency key derived from business identity.** The key is derived from what makes the action unique in business terms: for a booking, the case, the parcel and the booking intent version (for example, `book:{case_id}:{parcel_id}:v{n}`). The key is generated before the first attempt and reused on every retry. It is not a random value per attempt.

**2. X9 records intent before calling.** The gateway writes an action-ledger entry (key, tool, arguments digest, state `pending`) before sending the request, and updates it to `succeeded`, `failed` or `unknown` after. The ledger is the platform's source of truth about what it attempted.

**3. Use the external system's idempotency mechanism where it exists.** Many APIs accept a client-supplied request identifier and treat repeats as duplicates. One engineering article describes this pattern: "Requests from the same caller with the same client request identifier can be considered duplicate requests" [1]. The IETF draft for an `Idempotency-Key` HTTP header standardizes a similar mechanism ([Chapter 8](008-chat-front-end-times-out.md)). When the external system supports it, X9 sends the key, and a retry with the same key is safe.

**4. Where no idempotency mechanism exists, reconcile before retrying.** The gateway queries the external system for an action matching the business identity (for example, bookings with this order reference and parcel identifier), within a window after the attempt. If one exists, it records it as the result. If none exists after a reasonable delay, the action is marked failed and may be retried.

**5. Unknown outcomes block conflicting actions.** While an action is `unknown`, the gateway refuses new actions with the same business identity. The workflow waits durably ([Chapter 63](063-fifty-thousand-workflows-waiting.md)) for reconciliation, rather than proceeding.

**6. Orchestrator retries call idempotent activities.** Workflow engines commonly retry activities on failure. Temporal's documentation, for example, notes that "because Activities may be retried, these functions may be executed more than once," and that "Temporal recommends that Activities be idempotent" [2]. The tool-calling activity is made idempotent by the mechanisms above, so engine retries are safe.

```mermaid
stateDiagram-v2
    [*] --> Pending: ledger entry written with key
    Pending --> Succeeded: confirmed by system
    Pending --> Failed: system confirmed no action
    Pending --> Unknown: timeout or reset after send
    Unknown --> Reconciling: lookup by business identity
    Reconciling --> Succeeded: matching action found
    Reconciling --> Failed: none found after settle window
    Reconciling --> Unknown: lookup unavailable, retry lookup later
    Failed --> Pending: retry allowed (same key if supported)
    Succeeded --> [*]
```

**Figure 28.2 Action ledger states.** No path leads from Unknown back to Pending without passing through reconciliation.

### 28.3.3 Choosing Timeouts and Settle Windows

| Parameter | Guidance |
| :--- | :--- |
| Call timeout | Above the external system's normal p99 processing time with margin; for degraded dependencies, see [Chapter 75](075-slow-dependency-took-down-everything.md) |
| Settle window | Time after which the external system's records reliably reflect a completed action; obtained from the system owner or measured |
| Lookup retries | Bounded, with backoff; a lookup that cannot be performed leaves the action unknown and the case waiting |
| Escalation | Actions unknown beyond a limit go to a human with the evidence |

Longer timeouts reduce the number of unknown outcomes but hold worker capacity longer ([Chapter 62](062-workers-idle-cases-not-moving.md)). During the surge, the platform's outage timeout is 30 seconds × 3 attempts (assumption A12); with idempotency keys, those attempts are safe. Without them, they are the cause of this incident.

### 28.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Reconciliation delays progress | Cases with unknown outcomes wait for the settle window | Durable waits free workers; P1 cases get shorter settle windows if the system allows |
| Ledger is another store | More writes per action | Small records; same store as K3 where possible |
| Integration work per system | Each external system's idempotency or lookup must be implemented | Prioritize systems with money or physical consequences |
| Lookups add load | Extra calls to a stressed system | Bounded lookups; batch reconciliation |

### 28.3.5 Residual Risk

- External systems that offer neither idempotency nor lookups leave a gap; human confirmation or a contract change is needed.
- Idempotency key retention windows vary; a retry after the window expires may create a duplicate.
- An idempotency key derived from the wrong business identity can merge distinct actions (two legitimate bookings for two parcels with the same key).

### 28.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Action is naturally idempotent (setting a status to a value) | Retry freely; no ledger needed beyond normal records. |
| External system offers strong idempotency with long retention | Retry with key; reconciliation becomes a background audit. |
| Action is cheap and easily reversed (draft creation) | Lighter controls; periodic cleanup. |

### 28.3.7 The Decision Leadership Must Make

1. **Adopt the rule:** no side-effecting action is repeated while its outcome is unknown.
2. **Require idempotency or lookup support** in contracts with external systems that receive agent actions, especially carriers and payment services.
3. **Accept that some cases will wait** for reconciliation rather than move faster with duplicates.

---

## 28.4 Engineering Execution

### 28.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Disable retries on timeout for side-effecting tools | Platform team |
| 2 | Reconcile and cancel duplicates; customer corrections | Workflow team; operations |
| 3 | Action ledger in X9 with states | Platform team |
| 4 | Business-identity key derivation per tool | Tool owners |
| 5 | Idempotency header support per external system | Tool owners; integration team |
| 6 | Lookup-based reconciliation where no idempotency exists | Tool owners |
| 7 | Gateway refusal of conflicting actions while unknown | Platform team |
| 8 | Tool response "outcome unknown, do not retry" for agents | Platform team (X9) |

### 28.4.2 Tool Declaration

```yaml
# K2 tool contract excerpt: carrier booking
tool: carrier.book_shipment
side_effect: true
idempotency:
  key_template: "book:{case_id}:{parcel_id}:v{intent_version}"
  external_mechanism: header        # header | body_field | none
  header_name: Idempotency-Key
  external_retention_hours: 24
reconciliation:
  lookup_tool: carrier.find_bookings
  match_on: [order_ref, parcel_id]
  settle_window_seconds: 120
  max_lookup_attempts: 5
timeouts:
  call_seconds: 30
  attempts_when_key_supported: 3
  attempts_when_no_key: 1
on_unknown_beyond_minutes: 30
unknown_escalation_queue: booking-reconciliation
```

### 28.4.3 Gateway Logic

```python
"""X9 action ledger with idempotency and reconciliation (simplified)."""


class OutcomeUnknown(Exception):
    pass


def execute(tool_cfg, args, ledger, send, lookup, now):
    key = tool_cfg["idempotency"]["key_template"].format(**args)
    entry = ledger.get(key)
    if entry and entry["state"] == "succeeded":
        return entry["result"]
    if entry and entry["state"] in ("pending", "unknown"):
        resolved = reconcile(tool_cfg, args, key, ledger, lookup, now)
        if resolved is not None:
            return resolved
        raise OutcomeUnknown(key)
    ledger.put(key, {"state": "pending", "args": args, "sent_at": now()})
    mech = tool_cfg["idempotency"]["external_mechanism"]
    attempts = (tool_cfg["timeouts"]["attempts_when_key_supported"]
                if mech != "none" else tool_cfg["timeouts"]["attempts_when_no_key"])
    for _ in range(attempts):
        try:
            result = send(args, idempotency_key=key if mech != "none" else None,
                          timeout=tool_cfg["timeouts"]["call_seconds"])
            ledger.update(key, state="succeeded", result=result)
            return result
        except TimeoutError:
            ledger.update(key, state="unknown")
            if mech == "none":
                break
        except ValueError as rejected:
            ledger.update(key, state="failed", error=str(rejected))
            raise
    raise OutcomeUnknown(key)


def reconcile(tool_cfg, args, key, ledger, lookup, now):
    entry = ledger.get(key)
    rc = tool_cfg["reconciliation"]
    if (now() - entry["sent_at"]).total_seconds() < rc["settle_window_seconds"]:
        return None
    try:
        found = lookup({k: args[k] for k in rc["match_on"]})
    except Exception:
        return None
    if found:
        ledger.update(key, state="succeeded", result=found[0], reconciled=True)
        return found[0]
    ledger.update(key, state="failed", reconciled=True)
    return None
```

`OutcomeUnknown` is returned to the agent as a tool response with an explicit instruction that the action is pending confirmation and must not be retried; the workflow places the case in a durable wait and re-invokes reconciliation on a schedule.

### 28.4.4 Rollout Controls and Recovery

```mermaid
flowchart LR
    A["Inventory side-effecting tools"] --> B["Classify: external idempotency,<br/>lookup only, neither"]
    B --> C["Implement ledger + keys<br/>for highest-consequence tools first<br/>(carrier booking, payments)"]
    C --> D["Fault-injection test<br/>(timeouts after commit)"]
    D --> E["Enable per tool"]
    B --> F["Neither: human confirmation path<br/>and contract change request"]
```

**Figure 28.3 Rollout by tool.** Tools are enabled individually after fault-injection testing.

| Control | Setting |
| :--- | :--- |
| Retries on unknown | Only with a supported external idempotency key |
| Conflicting actions while unknown | Refused by the gateway |
| Unknown escalation | After the configured time, to a human queue with evidence |
| Reconciliation audit | Daily comparison of ledger with external records for tools that support export |

---

## 28.5 Verification

### 28.5.1 Reproducible Test

A **commit-then-timeout fault injection** proves the design. A test double of the carrier API commits the booking and then delays its response beyond the timeout. The test checks:

1. With external idempotency: retries with the same key return the original booking; exactly one booking exists.
2. Without external idempotency: no retry is sent; reconciliation finds the booking after the settle window; exactly one booking exists.
3. Agent-level retry: the agent receives "outcome unknown," and a second booking request for the same case and parcel is refused by the gateway.
4. Lookup unavailable: the action remains unknown and escalates after the configured time.

### 28.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Duplicate bookings in fault-injection runs | Zero |
| Side-effecting tools with declared key template and mechanism | 100% |
| Retries of unknown actions without external idempotency | Zero |
| Ledger entries left `unknown` beyond escalation time without escalation | Zero |
| Daily reconciliation mismatches | Zero unexplained |

### 28.5.3 Sign-Off Evidence

- Fault-injection results per tool.
- Inventory of side-effecting tools with mechanism classification.
- Reconciliation report for the incident period showing duplicates cancelled.

### 28.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Unknown outcomes by tool | Rise (dependency slowing, [Chapter 75](075-slow-dependency-took-down-everything.md)) |
| Time in unknown state | Approaching escalation limit |
| Duplicate detection in reconciliation audit | Any |
| Refused conflicting actions | Rise (agent or workflow attempting repeats) |

---

## 28.6 Leadership Directive

> **Directive: never repeat an action whose outcome is unknown, and make every side-effecting action idempotent or reconcilable.**
>
> **Owner:** Head of platform engineering, with the order exception workflow owner and tool owners.
>
> **Deliver:** retry stop and duplicate reconciliation now; action ledger, business-identity keys, external idempotency where supported, lookup reconciliation elsewhere, and gateway refusal of conflicting actions within one release cycle, starting with carrier booking and payments.
>
> **Evidence to bring to review:** fault-injection results, tool inventory with mechanisms, and daily reconciliation audit.
>
> **Escalate immediately if:** any duplicate side effect is found; an external system that receives agent actions offers neither idempotency nor lookup; or unknown outcomes accumulate during a dependency slowdown.

---

## References

Retrieved 2026-12-11.

1. Featonby, M. "Making retries safe with idempotent APIs." Amazon Builders' Library. <https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/>
2. Temporal Technologies. "Activity Definition." Temporal Documentation. <https://docs.temporal.io/activity-definition>
