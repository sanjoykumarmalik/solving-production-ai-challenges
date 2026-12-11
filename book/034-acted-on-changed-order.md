# Chapter 34. The Agent Acted on an Order That Had Already Changed

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the agent reasons over facts read from the **S1 Order Management System** and acts through the **X9 Tool Gateway**. Between reading and acting, the order can change: the customer edits the address, a colleague cancels a line, another workflow updates the status ([Chapter 5](005-two-workflows-same-order.md) addresses two platform workflows; this chapter addresses changes from anywhere). This chapter makes every consequential write conditional on the version of the facts the decision used, defines what happens on a conflict, and makes in-flight decisions aware of changes that invalidate them.

---

## 34.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A customer whose parcel was delayed changed the delivery address on the website to their workplace, so they could receive it the next day. Four minutes earlier, the agent had read the order, decided to rebook the parcel with the alternate carrier, and queued the rebooking behind an approval that took six minutes. When the approval arrived, the workflow rebooked the parcel to the old home address, and the order update step then wrote the old address back to the order, overwriting the customer's change. The parcel went to the wrong place, and the customer's edit vanished from the order history.

| Item | Detail |
| :--- | :--- |
| Symptom | A remedy was applied to an order that had changed after the agent read it; a customer's update was overwritten. |
| Expected behavior | Consequential writes are conditional on the order version the decision used; conflicts stop the write and trigger re-evaluation; customer changes are never silently overwritten. |
| Observed behavior | Unconditional writes based on a stale snapshot; full-record update overwrote a newer field. |
| Business exposure | Wrong deliveries, lost customer edits, distrust ("your system ignored my change"). |
| Urgency | High. |
| Accountable decision-maker | Head of platform engineering, with the S1 owner. |
| Recommended first action | Change order updates to field-level, conditional writes, and find cases where agent writes overwrote newer changes. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X9 Tool Gateway; S1 Order Management System; X2 Workflow Orchestrator; F6 Decision Record Ledger. |

---

## 34.2 Diagnosis

### 34.2.1 Time of Check and Time of Use

Every agent decision is made on a snapshot of facts. The longer the gap between reading and acting, the more likely the facts have changed. Agent workflows have long gaps by nature: model calls take seconds, approvals take minutes ([Chapter 35](035-approval-after-offer-expired.md)), and durable waits can take hours.

> **Calculated expectation, illustrative.** Suppose 3% of orders are modified by someone other than the agent in any given hour during an active exception, and modifications arrive at a constant rate. For a decision that waits 10 minutes before acting, the probability of an intervening change is about 1 − (1 − 0.03)^(10/60) ≈ 0.5%. At the baseline of 12 cases per minute (assumption A1), that is roughly 0.06 conflicted cases per minute, or about 87 per day. For decisions that wait an hour for approval, the probability rises to about 3%. The rates here are assumptions for illustration.

### 34.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Unconditional writes** | Writes did not check whether the order had changed. | Write requests lack a version or precondition. | X9 request logs. |
| **Full-record updates** | The adapter wrote the whole order, including fields it did not intend to change. | Request payloads contain unchanged fields. | X9 logs; adapter code. |
| **Stale snapshot in a long wait** | The decision waited for approval and acted on old facts. | Time between fact read and write. | F6 evidence timestamps; X2 history. |
| **No change notification** | The workflow did not learn of the customer's change while waiting. | No subscription to order change events. | X1 ingress configuration. |
| **Provider lacks conditional writes** | S1 API offers no version checks. | S1 API documentation. | Integration contract ([Chapter 32](032-order-api-changed-old-way.md)). |

### 34.2.3 Evidence Query

```sql
-- Agent writes that overwrote a newer change by another actor
SELECT w.case_id, w.order_id, w.field, w.written_at,
       h.changed_by AS other_actor, h.changed_at AS other_change_at
FROM x9_order_writes w
JOIN s1_order_history h
  ON h.order_id = w.order_id
 AND h.field = w.field
 AND h.changed_at > w.facts_read_at
 AND h.changed_at < w.written_at
 AND h.changed_by <> 'agent-platform'
WHERE w.written_at >= now() - interval '90 days'
ORDER BY w.written_at DESC;
```

The `facts_read_at` timestamp comes from the decision's evidence in F6. Each row is a lost update.

```mermaid
sequenceDiagram
    autonumber
    participant AG as Agent (X3)
    participant S1 as Order system
    participant CU as Customer (website)
    participant X10 as Approval
    participant X9 as X9 Gateway

    AG->>S1: read order (version 7, home address)
    AG->>X10: request approval for rebooking
    CU->>S1: change address to workplace (version 8)
    X10-->>AG: approved (6 minutes later)
    AG->>X9: rebook to home address
    X9->>S1: update order (full record, home address)
    Note over S1: customer's change overwritten
```

**Figure 34.1 Reconstruction.** The write carried the old address in a full-record update.

---

## 34.3 Prescriptive Solution

### 34.3.1 Immediate Containment

1. Change the order update adapter to write only the fields the action intends to change.
2. Find overwritten customer changes with the evidence query; restore them and correct affected shipments.
3. Before any rebooking after an approval wait, re-read the order and compare with the decision's evidence.

### 34.3.2 Durable Fix: Conditional Writes and Change-Aware Decisions

**1. Record the version of every fact a decision used.** The decision record (K3) stores the version or last-modified marker of each source record in its evidence, not just the values.

**2. Make every consequential write conditional.** The write carries a precondition: "apply only if the order is still at version 7." HTTP defines a standard mechanism for this. RFC 9110 specifies entity tags (Section 8.8.3), the `If-Match` precondition header (Section 13.1.1), and the `412 Precondition Failed` status for a request whose precondition does not hold (Section 15.5.13) [1]. Where S1 offers a version field instead, the adapter uses it. Where S1 offers neither, the platform asks for it as part of the integration agreement ([Chapter 32](032-order-api-changed-old-way.md)) and uses a compare-before-write check in the meantime, accepting that it narrows the window rather than closing it.

**3. Write fields, not records.** Updates name only the fields the action changes. A remedy that rebooks a parcel does not write the address unless changing the address is the remedy.

**4. A conflict means re-evaluate, not retry.** When a conditional write fails, the workflow does not retry with the new version. It re-reads the facts and asks whether the decision still holds. If the relevant facts are unchanged (for example, the change was to an unrelated field), the decision is re-confirmed and the write proceeds with the new version. If they changed, the decision is re-made, which may mean a new approval.

**5. Subscribe to changes during waits.** Cases in a durable wait subscribe to change events for their order through X1. A relevant change wakes the case and triggers re-evaluation before the wait ends, so the approval is not wasted on a decision that is already invalid.

**6. Define which facts invalidate which decisions.** Not every change matters. A relevance map lists, for each decision type, the fields whose change invalidates it.

```mermaid
flowchart TD
    DEC["Decision with evidence<br/>(values + versions)"] --> WAIT{"Wait before acting?<br/>(approval, timer)"}
    WAIT -- "yes" --> SUB["Subscribe to order change events"]
    SUB --> EVT{"Relevant field changed<br/>during wait?"}
    EVT -- "yes" --> REEVAL["Re-evaluate decision"]
    EVT -- "no" --> ACT
    WAIT -- "no" --> ACT["Conditional write<br/>(If-Match / version)"]
    ACT --> RES{"Precondition held?"}
    RES -- "yes" --> DONE["Write applied"]
    RES -- "no (412 / version mismatch)" --> REREAD["Re-read facts"]
    REREAD --> REL{"Relevant fields changed?"}
    REL -- "no" --> ACT2["Re-confirm, write with new version"]
    REL -- "yes" --> REEVAL
    REEVAL --> DEC
```

**Figure 34.2 Conditional writes and re-evaluation.** A conflict sends the case back to the decision, not straight to a retry.

### 34.3.3 Relevance Map

| Decision type | Fields whose change invalidates it | Fields whose change does not |
| :--- | :--- | :--- |
| Rebook parcel | Delivery address, order lines, order status, shipment status | Marketing preferences, internal notes |
| Refund shipping charge | Order total, payment status, refund history | Delivery address |
| Goodwill credit | Customer tier (if policy depends on it), prior credits | Delivery address |
| Cancel shipment | Shipment status (collected), order status | Customer contact preferences |
| Notify customer | Contact channel, language preference | Internal notes |

### 34.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| More conflicts surfaced | Some writes fail and need re-evaluation | Conflicts were happening anyway, silently; now they are handled |
| Re-evaluation costs model calls | Extra cost on conflicted cases | Relevance map avoids re-evaluation for unrelated changes |
| Re-approval delays | Approvals may need repeating | Only when relevant facts changed; approvals bound to parameters ([Chapter 35](035-approval-after-offer-expired.md)) |
| Provider support needed | Conditional writes require S1 support | Integration agreement; interim compare-before-write |

### 34.3.5 Residual Risk

- Systems without conditional writes leave a race window even with compare-before-write.
- The relevance map can be wrong; a field omitted from it can cause a stale decision to proceed. The map is reviewed when incidents occur.
- Changes in systems other than S1 (for example, warehouse status in S3) need the same treatment for their records.

### 34.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Decision and write happen within one short step on a rarely changed record | Conditional write alone is sufficient; no subscription needed. |
| Customer changes are blocked while an exception is open | Fewer conflicts, but internal actors still change orders; keep conditional writes. |
| Write is append-only (adding a note) | Conflicts are harmless; no precondition needed. |

### 34.3.7 The Decision Leadership Must Make

1. **Mandate conditional, field-level writes** for agent actions on systems of record.
2. **Require conditional-write support** in integration agreements with system-of-record owners.
3. **Approve the principle** that customer changes are never overwritten by agent actions without re-evaluation.

---

## 34.4 Engineering Execution

### 34.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Field-level updates in the adapter | Platform team |
| 2 | Restore overwritten changes; correct shipments | Workflow team; operations |
| 3 | Record source versions in K3 evidence | Platform team (X4, F6) |
| 4 | Conditional writes with If-Match or version field | Platform team; S1 team |
| 5 | Conflict handling and re-evaluation in workflow library | Platform team (X2) |
| 6 | Order change subscription during waits | Platform team (X1, X2) |
| 7 | Relevance map per decision type | Workflow team |

### 34.4.2 Conditional Write With Re-Evaluation

```python
"""Conditional, field-level write with conflict handling."""


class Conflict(Exception):
    def __init__(self, current):
        super().__init__("precondition failed")
        self.current = current


def conditional_update(http, order_id, fields, etag):
    resp = http.patch(f"/orders/{order_id}", json=fields, headers={"If-Match": etag})
    if resp.status == 412:
        raise Conflict(http.get(f"/orders/{order_id}"))
    resp.raise_for_status()
    return resp


def act_on_decision(ctx, decision, relevance_map, http, redecide):
    ev = decision["evidence"]["order"]
    fields = decision["write_fields"]                     # only fields the action changes
    for attempt in range(3):
        try:
            return ctx.step("write", conditional_update, http, ev["order_id"], fields, ev["etag"])
        except Conflict as c:
            current = c.current.json()
            relevant = relevance_map[decision["type"]]
            changed = [f for f in relevant if current.get(f) != ev["values"].get(f)]
            if changed:
                new_decision = ctx.step("redecide", redecide, decision["case_id"], current, changed)
                return {"status": "re_evaluated", "changed": changed, "decision": new_decision["decision_id"]}
            ev = {"order_id": ev["order_id"], "etag": c.current.headers["ETag"], "values": current}
    return {"status": "escalate", "reason": "repeated conflicts on irrelevant fields"}
```

The re-decision creates a new decision record linked to the original, with the changed fields listed as the reason ([Chapter 85](085-cannot-reconstruct-what-agent-did.md) relies on these links).

### 34.4.3 Change Subscription During Waits

```yaml
# Workflow wait configuration (illustrative)
wait: approval
subscribe:
  source: s1.order_changed
  filter: "event.order_id == case.order_id"
  on_event:
    if_fields_changed_in: relevance_map[decision.type]
    action: cancel_pending_approval_and_reevaluate
    notify_approver: true          # approver sees that the request was withdrawn and why
```

### 34.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Unconditional writes to S1 from agent actions | Refused by X9 once S1 supports preconditions |
| Full-record updates | Refused by X9 adapter linter |
| Conflict rate dashboard | By decision type and wait length |
| Interim compare-before-write | Enabled where conditional writes are unavailable, with a ticket for provider support |

Recovery for lost updates: the evidence query identifies them; each is restored from S1 history and the customer is informed if a shipment was affected.

### 34.4.5 Beyond the Order System

The same pattern applies to every record an agent decision depends on. The platform's integration inventory ([Chapter 32](032-order-api-changed-old-way.md)) records, for each system, how it supports concurrency control.

| System | Records decisions depend on | Concurrency mechanism | Interim measure if absent |
| :--- | :--- | :--- | :--- |
| S1 Order management | Orders, lines, addresses | Entity tags or version field | Compare-before-write |
| S3 Warehouse management | Parcel location, hold status | Version field | Re-read immediately before write |
| S6 Payments and credits | Refund history, credit balance | Idempotency plus balance check | Read-back after write ([Chapter 32](032-order-api-changed-old-way.md)) |
| S8 Returns management | Return authorization status | Status transition rules | Re-read and reject illegal transitions |
| S4 Customer case system | Case status, assigned agent | Version field | Append-only notes where possible |

Where a system enforces legal state transitions (for example, a return cannot go from "received" back to "authorized"), the transition rules act as a coarse precondition: a write based on stale state fails because the transition is no longer legal. That is useful but not sufficient, because many stale writes are legal transitions with wrong values.

### 34.4.6 Runbook: Conflict Spike

| Step | Action |
| :--- | :--- |
| 1 | Identify the decision type and source of conflicting changes (customer, internal user, another workflow) |
| 2 | If another platform workflow is the source, check subject claims ([Chapter 5](005-two-workflows-same-order.md)) |
| 3 | If waits have lengthened (approval backlog, [Chapter 72](072-approval-queue-eight-hundred.md)), expect more conflicts; prioritize reducing wait time |
| 4 | Confirm re-evaluation capacity (model tokens, reviewers) can absorb the extra work |
| 5 | Review the relevance map if re-evaluations are triggered by fields that should not matter |


---

## 34.5 Verification

### 34.5.1 Reproducible Test

**Concurrent-modification tests** in staging:

1. Read an order, modify a relevant field from another actor, then attempt the agent's write: the write must fail its precondition and trigger re-evaluation.
2. Modify an irrelevant field: the write must proceed after re-confirmation, without re-decision.
3. During an approval wait, change a relevant field: the pending approval must be withdrawn and the case re-evaluated.
4. Field-level check: an agent write must not alter any field it did not intend to change.

```mermaid
flowchart LR
    T1["Relevant change<br/>before write"] --> E1["Expect: 412 → re-evaluate"]
    T2["Irrelevant change<br/>before write"] --> E2["Expect: re-confirm → write"]
    T3["Relevant change<br/>during approval wait"] --> E3["Expect: approval withdrawn,<br/>re-evaluate"]
    T4["Any agent write"] --> E4["Expect: only intended fields changed"]
```

**Figure 34.3 Concurrent-modification test cases.**

### 34.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Lost updates in concurrent-modification tests | Zero |
| Agent writes to S1 without precondition | Zero (after S1 support) |
| Agent writes changing unintended fields | Zero |
| Relevant changes during waits triggering re-evaluation | 100% in tests |
| Decisions with source versions recorded in evidence | 100% of consequential decisions |

### 34.5.3 Sign-Off Evidence

- Concurrent-modification test results.
- Adapter linter results showing field-level writes.
- Lost-update query over the period after release, showing none.

### 34.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Precondition failures by decision type | Rise (more concurrent activity, or longer waits) |
| Re-evaluations caused by conflicts | Rise |
| Lost-update query (daily) | Any result |
| Approvals withdrawn due to changes | Informational; rising rate suggests waits are too long |

---

## 34.6 Leadership Directive

> **Directive: the agent never overwrites a change it did not see. Every consequential write is conditional on the facts the decision used.**
>
> **Owner:** Head of platform engineering, with the S1 owner.
>
> **Deliver:** field-level writes and restoration of overwritten changes now; source versions in decision records, conditional writes, conflict re-evaluation, change subscriptions during waits and a relevance map within one release cycle.
>
> **Evidence to bring to review:** concurrent-modification tests, the daily lost-update query, and conflict rates by decision type.
>
> **Escalate immediately if:** any lost update is found; a system of record cannot support conditional writes; or conflict rates rise sharply during a surge.

---

## References

Retrieved 2026-12-11.

1. Fielding, R., M. Nottingham, and J. Reschke, eds. *HTTP Semantics*. RFC 9110, June 2022. Sections 8.8.3 (ETag), 13.1.1 (If-Match), and 15.5.13 (412 Precondition Failed). <https://datatracker.ietf.org/doc/html/rfc9110>
