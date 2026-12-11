# Chapter 5. Two Workflows Claimed the Same Order

> **Context in brief.** The Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) now runs two workflows: order exception resolution and returns resolution. Each starts a case (K1) when its trigger arrives, and each commits changes to the same order in the order management system (S1). This chapter decides who owns an order when both workflows want to act on it. It changes the **K1 Case Contract** (subject ownership), the **X2 Workflow Orchestrator** (claims and signals), **X1 Event Ingress** (routing events to an owning case), and the write discipline at the **X9 Tool Gateway**.

---

## 5.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A customer's order was delayed by a missed pickup. The order exception workflow opened a case and rebooked the shipment with an alternate carrier. Eleven minutes earlier, the same customer, frustrated by the delay notice, had asked a service representative to cancel the order, and the representative started a returns-and-cancellation case. Both cases ran. The returns workflow cancelled the order in S1 and issued a refund. The exception workflow, working from evidence gathered before the cancellation, booked the express shipment and updated the promised date. The goods left the warehouse for a cancelled order, and the customer received a refund confirmation and a delivery confirmation within minutes of each other.

| Item | Detail |
| :--- | :--- |
| Symptom | Two cases from different workflows made conflicting commitments on the same order: a cancellation and refund, and a rebooking with a new promised date. |
| Expected behavior | At any moment, one case owns the decisions for an order. Events that affect an owned order are delivered to the owning case, which re-plans. Conflicting commitments are impossible. |
| Observed behavior | Each workflow created its own case for its own trigger, with no awareness of the other. |
| Business exposure | Wasted shipping and reverse logistics; a refund paid for goods that may now be delivered; contradictory customer messages; records in S1, S2, and S6 that disagree. The exposure grows with the number of workflows sharing subjects. |
| Urgency | High once a second workflow is live on shared subjects. |
| Accountable decision-maker | Platform principal architect for the mechanism; the accountable owners of both workflows jointly for the conflict policy. |
| Recommended first action | Introduce an interim guard: before any commit on an order, X9 checks S1 for an order state change since the case's evidence snapshot and refuses the commit if one occurred. Then design single-owner subject claims. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | K1 Case Contract; X2 Workflow Orchestrator; X1 Event Ingress and Admission Control; X9 Tool Gateway; S1 Order management system. |

---

## 5.2 Diagnosis

### 5.2.1 Reconstruction

```mermaid
sequenceDiagram
    autonumber
    participant REP as Representative channel
    participant S9 as S9 Carrier event feed
    participant X1 as X1 Ingress
    participant RW as Returns case (X2)
    participant DW as Delay case (X2)
    participant X9 as X9 Tool Gateway
    participant S1 as S1 Order management
    participant S2 as S2 Carrier APIs
    participant S6 as S6 Payments

    S9->>X1: missed_pickup (order 55120)
    X1->>DW: start delay case
    DW->>X9: read order
    X9->>S1: get order
    S1-->>DW: open, version v17
    REP->>X1: cancel request (order 55120)
    X1->>RW: start returns case
    RW->>X9: cancel order
    X9->>S1: cancel
    S1-->>RW: cancelled, version v18
    RW->>X9: refund
    X9->>S6: refund posted
    DW->>X9: book express shipment (evidence v17)
    X9->>S2: booking accepted
    DW->>X9: update promised date
    X9->>S1: update (no version check)
    S1-->>DW: accepted on cancelled order
    Note over DW,S1: The delay case acted on v17 facts after v18 existed
```

**Figure 5.1 Reconstruction of the conflicting cases.** Neither case knew the other existed; the final update succeeded because it was not conditional on the order version.

### 5.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No subject-level ownership** | Cases are keyed by trigger, not by the business subject they act on. Nothing prevents two cases on one order. | Count of orders with more than one open case across workflows over a period. | X2 case index by `subject.order_id`. |
| **Events not routed to the owning case** | The cancellation request created a new case instead of being delivered to the existing delay case. | X1 routing logs: new case created while an open case existed for the subject. | X1 logs; K1 records. |
| **Unconditional writes to the system of record** | The delay case's final update did not assert the order version it was based on. | S1 write request lacks a version precondition. | X9 adapter request logs. |
| **Stale evidence at commit** | The delay case did not re-read S1 before committing. | Time between evidence read and commit; no re-read span before commit. | F5 traces. |
| **Conflicting business policy** | Even with perfect coordination, no rule says whether a customer cancellation supersedes an in-flight delay remedy. | Absence of a documented precedence rule; both workflow owners believe their workflow should win. | Workflow documentation; interviews with owners. |

All five are usually present together. The first two are architectural; the third and fourth are write discipline (developed fully in [Chapter 34](034-acted-on-changed-order.md)); the fifth is a business decision that no amount of engineering can make on the business's behalf.

### 5.2.3 Sizing the Exposure

Before designing, measure how often subjects are shared. A simple query against X2's case index answers it.

```sql
-- Orders touched by more than one case within a window, by workflow pair
SELECT a.workflow AS first_workflow, b.workflow AS second_workflow, count(*) AS overlapping_orders
FROM cases a
JOIN cases b
  ON a.tenant_id = b.tenant_id
 AND a.subject_order_id = b.subject_order_id
 AND a.case_id < b.case_id
 AND b.opened_at < coalesce(a.closed_at, now())
 AND a.opened_at < coalesce(b.closed_at, now())
WHERE a.opened_at >= :since
GROUP BY 1, 2
ORDER BY 3 DESC;
```

The result tells leadership whether this is a rare edge case to handle with a guard, or a structural property of the fleet that needs a full design. In a fleet with several workflows touching orders (delays, returns, address changes, fraud holds), overlap is structural.

---

## 5.3 Prescriptive Solution

### 5.3.1 Immediate Containment

1. **Conditional commit guard at X9.** For every write to S1 and every irreversible commit related to an order, X9 first reads the current order version and compares it with the version in the case's evidence snapshot. If the order changed, X9 refuses the commit and returns a *subject changed* error. The orchestrator then re-gathers evidence and re-plans, or escalates.
2. **Reconcile existing overlaps.** Run the query in section 5.2.3 for the period since the returns workflow went live. For each overlapping pair, check S1, S2, and S6 for contradictory commitments and route them to remediation ([Chapter 77](077-undo-yesterdays-decisions.md)).

The guard is crude. It converts silent conflicts into refusals and re-plans, which costs time and tokens, and it cannot prevent two cases from both doing expensive work before one of them is refused. It is the right first step because it is small and safe.

### 5.3.2 Durable Fix: Subject Claims, Event Routing, and a Precedence Policy

The durable design makes the **business subject** (here, the order) the unit of ownership.

**1. Subject claims in the orchestrator.** Every case declares its subject in K1 (`tenant_id`, `subject_type`, `subject_id`). X2 maintains a **subject registry**: at most one *owning* case per subject at a time. A case acquires the claim when it starts. The claim carries a monotonically increasing **fencing token**. The claim is released when the case closes, and has a lease so that a crashed case cannot hold it forever.

**2. Events for an owned subject become signals.** When X1 receives an event or request whose subject has an owning case, it does not start a new case. It delivers the event to the owning case as a **signal** (a durable message into the running workflow). The owning case handles the signal according to the precedence policy.

**3. A cross-workflow precedence policy.** For each pair of workflows that can share a subject, the workflow owners agree what happens when the second trigger arrives. Possible outcomes are:

| Outcome | Meaning |
| :--- | :--- |
| **Absorb** | The owning case incorporates the new event into its plan (for example, an address correction during a delay case). |
| **Hand over** | The owning case compensates or abandons uncommitted work and transfers the claim to a new case of the other workflow, passing its evidence and commitments (for example, a customer cancellation during a delay case). |
| **Queue** | The new request waits until the owning case closes, then starts (for example, a non-urgent return request on an order still in transit). |
| **Reject** | The new request is refused with a reason (for example, a second cancellation of an already cancelled order). |

**Table 5.1 Illustrative precedence policy for orders**

| Owning case | Arriving trigger | Outcome | Rationale |
| :--- | :--- | :--- | :--- |
| Delay resolution | Customer cancellation | Hand over to cancellation | The customer's explicit instruction supersedes the platform's remedy. Uncommitted remedies are abandoned; committed bookings are compensated if within the cancellation window ([Chapter 33](033-rebooking-succeeded-refund-failed.md)). |
| Delay resolution | Address correction | Absorb | Changes the evidence; the delay case re-plans with the new address. |
| Delay resolution | Return request on undelivered order | Hand over to cancellation | An undelivered order cannot be returned; treat as cancellation by policy. |
| Returns resolution | Carrier delay event on the return shipment | Absorb | The returns case owns the return logistics. |
| Any case | Fraud hold | Hand over to fraud review | Risk controls supersede service remedies. |
| Cancellation | Delay event | Reject | No remedy needed for a cancelled order; record and close. |

**4. Fenced writes.** Every write to S1 by a case carries the fencing token of the case's claim, and either S1 checks it (if it supports conditional writes on a custom field) or X9 checks it against the registry immediately before the write, together with the order version precondition. A case that has lost its claim, for example after a lease expired during a long pause, cannot write. The idea of attaching a sequence number to lock-protected requests so that a recipient can reject requests from a stale holder appears in the design of the Chubby lock service, which calls these numbers *sequencers* [1].

```mermaid
stateDiagram-v2
    [*] --> Unclaimed
    Unclaimed --> Owned: case starts, claim granted (token n)
    Owned --> Owned: signal absorbed, case re-plans
    Owned --> HandingOver: precedence says hand over
    HandingOver --> Owned: new case claims (token n+1), evidence and commitments passed
    Owned --> Queued: precedence says queue
    Queued --> Owned: owning case closes, queued case claims (token n+1)
    Owned --> LeaseExpired: owner unresponsive past lease
    LeaseExpired --> Owned: owner recovers and renews (same token) or new owner claims (token n+1)
    Owned --> Unclaimed: case closes, claim released
```

**Figure 5.2 Lifecycle of a subject claim.** Every transfer increments the fencing token, so writes from a previous owner are refused.

```mermaid
flowchart TD
    EV["Event or request<br/>for order O"] --> X1{"X1: subject registry:<br/>owning case for O?"}
    X1 -- "none" --> NEW["Start case, claim O<br/>(token n)"]
    X1 -- "yes" --> SIG["Deliver as signal<br/>to owning case"]
    SIG --> POL{"Precedence policy<br/>(owning workflow, trigger)"}
    POL -- "absorb" --> RP["Owning case re-gathers<br/>evidence and re-plans"]
    POL -- "hand over" --> CMP["Owning case: stop new commits,<br/>compensate where policy says,<br/>write handover record"]
    CMP --> NC["Start case of target workflow,<br/>claim O (token n+1),<br/>with handover record"]
    POL -- "queue" --> QQ["Queue request on subject;<br/>start when owner closes"]
    POL -- "reject" --> RJ["Refuse with reason;<br/>notify requester"]
    RP --> W["Writes to S1 via X9<br/>with fencing token and<br/>order version precondition"]
    NC --> W
```

**Figure 5.3 Routing a new trigger for a subject that already has an owning case.**

### 5.3.3 Prerequisites

- Every workflow declares its subject types in K1. A case without a declared subject cannot commit to systems of record.
- A precedence policy exists for every pair of workflows that share a subject type, signed by both workflow owners. A missing pair defaults to **queue**, the safest outcome that does not lose the request.
- X2 supports durable signals to running cases. Durable-execution engines generally do; if the engine in use does not, signals are implemented as a per-case inbox in the orchestrator's store.
- Compensation actions exist for committed actions that a handover may need to undo ([Chapter 33](033-rebooking-succeeded-refund-failed.md)).

### 5.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Serializing work on a subject | A queued request waits, even if it would not have conflicted | Use *absorb* generously where the owning case can incorporate the event; use *queue* only for genuinely independent work |
| Registry as a hot path | Every case start and every write consults the registry | Partition the registry by tenant and subject; it is a small key-value structure ([Chapter 71](071-case-database-bottleneck.md)) |
| Handover complexity | Passing evidence and commitments between workflows requires a shared contract | Define a handover record in K1: commitments made, compensations pending, evidence references |
| Lease tuning | Short leases risk spurious transfers during long waits; long leases delay recovery | Leases are renewed by the orchestrator, not the worker, so a case waiting durably for approval keeps its claim ([Chapter 63](063-fifty-thousand-workflows-waiting.md)) |

### 5.3.5 Residual Risk

- **Actors outside the platform.** A representative who edits S1 directly, or another system that changes the order, does not participate in claims. The order version precondition remains necessary to catch those changes.
- **Subjects at different granularity.** One workflow may act on an order and another on a shipment or an order line. The registry must define the relationship (an order claim covers its shipments) or conflicts will slip between granularities.
- **Policy gaps.** New workflows will introduce new pairs. The default to *queue* prevents conflicts but may delay urgent work until a policy is written.

### 5.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Overlap is measured as extremely rare and the workflows never share irreversible actions | The containment guard plus conditional writes ([Chapter 34](034-acted-on-changed-order.md)) may suffice; revisit when a third workflow arrives. |
| S1 itself offers subject-level reservations or holds | Use S1's mechanism as the authoritative claim and mirror it in X2 for routing. |
| Workflows are owned by different organizations with no shared orchestrator | Claims must live in the system of record or a shared coordination service both use; the precedence policy becomes a cross-organization agreement. |

### 5.3.7 The Decision Leadership Must Make

1. **Approve the precedence policy** for every pair of workflows that share orders, starting with Table 5.1. This is a business decision about whose instruction wins, and it belongs to the workflow owners jointly, with a tie-breaker named.
2. **Mandate subject declaration** in K1 for every workflow as a condition of registration in F1 ([Chapter 57](057-agent-live-without-approval.md)).
3. **Accept the serialization cost** of single ownership in exchange for eliminating contradictory commitments.

---

## 5.4 Engineering Execution

### 5.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Conditional commit guard at X9 and reconciliation of past overlaps | Platform team; workflow teams for remediation |
| 2 | K1 version adding `subject` and `handover` fields | Platform team |
| 3 | Subject registry with leases and fencing tokens in X2 | Platform team |
| 4 | X1 routing: signal owning case instead of creating a new case | Platform team |
| 5 | Precedence policy, as configuration, per workflow pair | Workflow owners jointly; platform team reviews |
| 6 | Signal handlers in each workflow implementing absorb, hand over, queue, reject | Workflow teams |
| 7 | Fenced writes at X9 (token and version preconditions) | Platform team |

### 5.4.2 Contract and Configuration

```json
{
  "case_id": "case-7f3c2a",
  "contract_version": "2.0",
  "tenant_id": "tenant-a",
  "workflow": "order-exception-resolution",
  "subject": { "type": "order", "id": "ord-55120", "covers": ["shipment", "order_line"] },
  "claim": { "fencing_token": 41, "lease_expires_at": "2026-03-03T07:10:00Z" },
  "handover": null
}
```

```yaml
# Precedence policy: configuration owned jointly by workflow owners, versioned in F3
subject_type: order
default_outcome: queue
rules:
  - owning: order-exception-resolution
    trigger: customer_cancellation
    outcome: hand_over
    target_workflow: cancellation
    compensate: [uncommitted_actions, bookings_within_cancel_window]
  - owning: order-exception-resolution
    trigger: address_correction
    outcome: absorb
  - owning: order-exception-resolution
    trigger: return_request
    when: { order_state: not_delivered }
    outcome: hand_over
    target_workflow: cancellation
  - owning: any
    trigger: fraud_hold
    outcome: hand_over
    target_workflow: fraud-review
  - owning: cancellation
    trigger: carrier_delay_event
    outcome: reject
    reason: order_cancelled
approved_by: [order-exception workflow owner, returns workflow owner]
tie_breaker: head of customer operations
```

### 5.4.3 Fenced Write at the Gateway

```python
class SubjectChanged(Exception):
    pass


class ClaimLost(Exception):
    pass


def fenced_write(call, registry, s1_client):
    """Write to S1 only if this case still owns the subject and the order is unchanged."""
    claim = registry.current_claim(call.tenant_id, "order", call.order_id)
    if claim is None or claim.case_id != call.case_id or claim.fencing_token != call.fencing_token:
        raise ClaimLost(f"case {call.case_id} no longer owns order {call.order_id}")

    current = s1_client.get_order(call.order_id)
    if current.version != call.evidence_version:
        raise SubjectChanged(f"order changed from v{call.evidence_version} to v{current.version}")

    # Prefer a conditional write in S1 if it supports one; the check above narrows but does not
    # close the race on its own (Chapter 34 covers conditional writes in depth).
    return s1_client.update_order(call.order_id, call.changes, if_version=call.evidence_version)
```

### 5.4.4 Rollout and Recovery

1. Deploy the registry in **record-only mode**: it records claims and reports would-be conflicts without routing or blocking. Compare its conflict counts with the query in section 5.2.3 to validate it.
2. Enable **routing** in X1 for one tenant, so that triggers for owned subjects become signals. Verify signal handling by workflow.
3. Enable **fenced writes** at X9.
4. Expand by tenant.

If routing misbehaves (for example, a signal handler fails), the safe fallback is to *queue* all signals for that workflow pair until the handler is fixed. Requests are delayed, not lost, and not executed in conflict. If the registry is unavailable, case starts and writes fail closed and are retried durably by X2; X1 continues to accept and persist events.

---

## 5.5 Verification

### 5.5.1 Reproducible Test

Build a **concurrency test harness** that, for each workflow pair and each trigger in the precedence policy, starts the owning case, pauses it at each step boundary in turn (before evidence, after evidence, after proposal, after approval, after each commit), injects the second trigger, and lets both run to completion. Repeat with the second trigger arriving first. Repeat with a forced lease expiry during the pause.

### 5.5.2 Acceptance Criteria

| Criterion | Measurement | Threshold |
| :--- | :--- | :--- |
| Single ownership | Subjects with more than one owning case at any instant, in the harness and in production | Zero |
| No contradictory commitments | For every harness run, S1, S2, and S6 end states are consistent with the precedence outcome | 100% of runs |
| Fenced writes | Writes attempted by a case without the current claim or with a stale order version | All refused |
| Event routing | Triggers for owned subjects delivered as signals rather than new cases | 100% |
| No lost requests | Every queued or rejected request has a recorded outcome and requester notification | 100% |

Verification is in the systems of record: for each harness run, the test asserts the order state in S1, the bookings in S2, and the refunds and credits in S6, not the case's own view.

### 5.5.3 Sign-Off Evidence

- The precedence policy signed by both workflow owners and the named tie-breaker.
- Concurrency harness results for every rule and every step boundary.
- Production query (section 5.2.3) showing zero overlapping owning cases since enablement.
- Remediation report for overlaps found before the fix.

### 5.5.4 Post-Release Monitoring

| Signal | Source | Alert |
| :--- | :--- | :--- |
| Overlapping owning cases | Registry invariant check | Any occurrence |
| Writes refused for stale claim or version | X9 | Rising trend indicates a workflow that does not re-plan correctly |
| Queued requests by age | X2 subject queues | Age beyond service level for the request type |
| Handovers by pair | X2 | Sudden change in volume (may signal an upstream process change) |

---

## 5.6 Leadership Directive

> **Directive: one owner per order at a time, and a written rule for whose instruction wins.**
>
> **Owner:** Platform principal architect for the mechanism; the owners of the order exception and returns workflows jointly for the precedence policy.
>
> **Deliver:**
> 1. Immediately: a conditional commit guard on every order write and a reconciliation of past overlaps.
> 2. Within one release cycle: subject claims with fencing tokens, event routing to owning cases, and fenced writes.
> 3. A signed precedence policy for every workflow pair that shares orders, with a named tie-breaker.
>
> **Evidence to bring to review:** the overlap measurement before and after, concurrency harness results, and the signed policy.
>
> **Escalate immediately if:** contradictory commitments are found in systems of record after the guard is in place; a new workflow is registered without declaring its subject; or workflow owners cannot agree a precedence rule within one review cycle.

---

## References

Retrieved 2026-12-11.

1. Burrows, M. "The Chubby lock service for loosely-coupled distributed systems." *Proceedings of the 7th USENIX Symposium on Operating Systems Design and Implementation (OSDI '06)*, 2006. Section 2.4, "Locks and sequencers." <https://www.usenix.org/legacy/event/osdi06/tech/full_papers/burrows/burrows_html/>
