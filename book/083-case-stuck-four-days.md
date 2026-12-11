# Chapter 83. A Case Has Been Stuck for Four Days

> **Context in brief.** Durable workflows in the **X2 Workflow Orchestrator** of the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) are designed never to lose a case. The flip side is that a case can wait forever: for a callback that will never arrive, in a state that no longer matches the order system, or on a workflow version that no longer exists. This chapter covers how to detect stuck cases within an objective, and how to give operators repair tools that are safe, typed and audited in the **F6 Decision Record Ledger**, so that fixing a stuck case does not create a second incident.

---

## 83.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A customer escalated after four days without a response to a P2 delay exception, which has a 24-hour deadline. The case was waiting for a booking confirmation callback from the alternate carrier. The carrier had confirmed the booking by its synchronous response, but a configuration change had pointed callbacks to an old endpoint, so the workflow's wait never ended. Searching found about thirty similar cases. An engineer fixed them by editing workflow state directly in the orchestrator's database. Two of the edits moved cases past a step that had not happened, and those customers were told their parcel was rebooked when it was not.

| Item | Detail |
| :--- | :--- |
| Symptom | Cases wait indefinitely; manual repair introduces errors. |
| Expected behavior | Every waiting state has a dwell limit; stuck cases are detected within an objective; repairs use typed, checked, audited operations. |
| Observed behavior | No dwell limits; detection by customer escalation; repair by direct database edits. |
| Business exposure | Missed deadlines; wrong customer communications; untraceable state changes. |
| Urgency | High; stuck cases accumulate silently in every durable workflow system. |
| Accountable decision-maker | Head of AI platform engineering, with operations. |
| Recommended first action | Prohibit direct state edits; add dwell-limit detection for every waiting state. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X2 Workflow Orchestrator; F6 Decision Record Ledger; S1 Order management system; X10. |

---

## 83.2 Diagnosis

### 83.2.1 Kinds of Stuck

| Kind | Description | Example |
| :--- | :--- | :--- |
| Waiting for an event that will not come | Signal, callback or human action lost | Callback sent to old endpoint |
| Impossible state | Workflow state contradicts the system of record | Workflow waiting for booking; S1 shows order cancelled |
| Orphaned version | Workflow definition removed or incompatible ([Chapter 9](009-framework-upgrade-broke-production.md)) | Code for the waiting step was deleted in a release |
| Livelock | Workflow keeps retrying a step that cannot succeed | Retry with no attempt limit against a rejected request |
| Parked and forgotten | Case sent to a human queue no one watches | Queue retired, cases still in it |

### 83.2.2 How Many Stuck Cases to Expect

*Calculated expectation, illustrative, using assumption A1 and an extra assumption that 0.05% of cases become stuck for any of the reasons above.*

| Quantity | Value |
| :--- | :--- |
| Cases per day at 12 per minute | 17,280 |
| Stuck cases per day at 0.05% | About 8.6 |
| Accumulated after four days without detection | About 35 |
| During a surge day at 120 per minute for 3 hours (A2, A3) | About 11 additional |

The rate is small, which is why it goes unnoticed. But each stuck case is a missed deadline for a customer, and the count grows linearly until something detects it.

### 83.2.3 Detection Objective

Detection must come before the deadline, not after. For each waiting state, the dwell limit is set from two quantities: the normal dwell time (for example, the 99.9th percentile of observed dwell in that state) and the case's remaining deadline. A case is flagged when either is exceeded.

| Waiting state | Normal dwell (p99.9, illustrative) | Dwell limit | Reason |
| :--- | :--- | :--- | :--- |
| Booking confirmation callback | 10 minutes | 30 minutes | Far beyond normal |
| Approval in X10 | Depends on queue ([Chapter 72](072-approval-queue-eight-hundred.md)) | Remaining deadline minus handling time | Deadline-driven |
| Customer reply | Days | Policy timeout, then close or escalate | Business rule |
| Retry backoff | Minutes | Attempt limit | Livelock prevention |

Every waiting state in every workflow definition must declare its limit. A state without a limit fails the definition's validation at registration in F1.

### 83.2.4 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Lost external event** | Callback or signal not delivered | System shows the event happened (S2 booking exists) | System records vs X2 history |
| **Configuration change** | Endpoint or route changed | Onset aligns with a config release | F3 release log |
| **Workflow version incompatibility** | Running instance cannot resume | Replay or resume errors | X2 worker logs |
| **External state diverged** | Order changed or cancelled meanwhile | S1 state contradicts workflow | Reconciliation ([Chapter 34](034-acted-on-changed-order.md)) |
| **Abandoned queue** | Human queue unmonitored | Queue has no assigned team | X10 queue registry |

### 83.2.5 Evidence Query

```sql
-- Cases in a waiting state beyond its declared dwell limit
SELECT w.case_id, w.workflow_type, w.state, w.entered_state_ts,
       now() - w.entered_state_ts AS dwell,
       d.dwell_limit,
       c.priority, c.deadline_ts
FROM x2_workflow_states w
JOIN x2_state_definitions d
  ON d.workflow_type = w.workflow_type AND d.state = w.state AND d.version = w.definition_version
JOIN cases c ON c.case_id = w.case_id
WHERE w.is_waiting
  AND (now() - w.entered_state_ts > d.dwell_limit
       OR c.deadline_ts - now() < d.handling_time_needed)
ORDER BY c.deadline_ts;
```

---

## 83.3 Prescriptive Solution

### 83.3.1 Immediate Containment

1. Freeze direct database edits to workflow state; revoke write access outside the repair tool.
2. Find all cases past dwell limits; reconcile each against S1 and S2 before any repair.
3. Correct the two wrong customer communications and remediate under [Chapter 77](077-undo-yesterdays-decisions.md).

### 83.3.2 Durable Fix: Detect, Then Repair Through Typed Operations

**1. Dwell limits on every waiting state**, enforced at registration (83.2.3).

**2. Stuck-case detector.** Runs every few minutes, flags cases beyond limits, opens a work item with the case, state, dwell, deadline and a reconciliation of the case against systems of record.

**3. Self-repair where safe.** For the most common kind, a lost callback, the workflow's wait has a timeout that triggers a lookup: ask S2 whether the booking exists. If it does, continue; if not, follow the normal failure path. Many stuck cases never need an operator.

**4. Typed repair operations.** Operators repair cases only through a tool that offers a fixed set of operations, each with preconditions checked against current state and systems of record.

| Operation | What it does | Preconditions | Approval |
| :--- | :--- | :--- | :--- |
| Re-check external state | Run the lookup the workflow is waiting for | None | None |
| Retry step | Re-run the current step with the same idempotency key | Step's tool is idempotent or guarded ([Chapter 78](078-region-down-in-flight-cases.md)) | None |
| Deliver missing signal | Deliver the event the workflow waits for, with evidence | Evidence that the event happened (for example, S2 booking reference) | One operator |
| Skip step | Move past a step that is no longer needed | Justification; the step's effect is not required for later steps | Two people |
| Move to state | Set the workflow to another defined state | Target state reachable in definition; S1 consistent with it | Two people |
| Cancel with compensation | End the workflow and run compensations ([Chapter 33](033-rebooking-succeeded-refund-failed.md)) | Compensations defined | Two people |
| Hand to human | Route to a reviewer with full context | None | None |

**5. Every repair is a decision record.** F6 records the operator, the operation, the preconditions checked and their results, the evidence, the approval, and the state before and after.

**6. Repairs are dry-run first.** The tool shows what the workflow will do next after the repair, including any external actions, before it is applied.

```mermaid
flowchart TD
    DET["Detector: dwell limit exceeded"] --> REC["Reconcile with S1, S2, S6"]
    REC --> AUTO{"Self-repair possible?<br/>(event can be looked up)"}
    AUTO -->|Yes| LK["Lookup and continue"]
    AUTO -->|No| WI["Work item for operator"]
    WI --> OP["Choose typed operation"]
    OP --> PRE{"Preconditions pass?"}
    PRE -->|No| OP
    PRE -->|Yes| DRY["Dry run: show next actions"]
    DRY --> APP{"Approval required?"}
    APP -->|Yes| SEC["Second person approves"]
    APP -->|No| DO["Apply"]
    SEC --> DO
    DO --> F6[("F6 repair record")]
    DO --> VER["Verify S1 consistent after next step"]
```

**Figure 83.1 Detection and audited repair.**

### 83.3.3 Why Direct Edits Are Prohibited

A direct database edit changes what the workflow believes without checking what is true. In the incident, two cases were moved past "booking confirmed" when the booking had not happened, because the engineer inferred the state from the other cases. A typed "deliver missing signal" operation would have required the booking reference as evidence, and the lookup would have shown it missing. Direct edits also bypass the workflow's history, so the next engineer cannot tell what happened. And they can produce states the workflow definition cannot resume from, creating a new stuck case.

### 83.3.4 Fixing the Cause, Not Only the Cases

Each detected cluster of stuck cases has a cause: the callback configuration in the incident. The detector groups stuck cases by workflow type, state and onset time, so that a cluster appears as one problem. The cluster's cause is fixed with an ordinary change, and the cases are repaired in bulk through the same typed operations, with a bulk approval that lists every case.

### 83.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Typed operations only | Some unusual repairs need a new operation | Add operations through review; emergency path with two-person approval and full record |
| Two-person approval | Slower repairs | Applied only to operations that change state without evidence |
| Dwell limits everywhere | Definition work for every workflow | Defaults by state kind; registration check |
| Self-repair lookups | Extra calls to systems | Only on timeout, rare |

### 83.3.6 Residual Risk

- A stuck case in a state whose dwell limit is too generous is detected late.
- Repairs with wrong evidence can still produce wrong outcomes; the dry run and second approver reduce but do not remove this.
- An emergency path outside typed operations will be used under pressure; its records must be reviewed after every use.

### 83.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Orchestrator provides built-in signal and reset operations | Wrap them in the typed tool with the same preconditions and records. |
| Very low volume | Detection by daily report may suffice; repair rules unchanged. |
| Regulated workflows | Repairs reviewed by compliance; records retained per [Chapter 56](056-auditors-ask-why-refund.md). |

### 83.3.8 The Decision Leadership Must Make

1. **Prohibit direct state edits** in production and fund the repair tool.
2. **Set the detection objective** (for example, within one hour of exceeding a dwell limit, and always before the deadline).
3. **Assign ownership** of the stuck-case work queue to operations, with platform engineering as escalation.

---

## 83.4 Engineering Execution

### 83.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Revoke direct write access to workflow state | Platform security |
| 2 | Dwell limits in definitions; registration check in F1 | Orchestrator team |
| 3 | Stuck-case detector with reconciliation and clustering | Orchestrator team |
| 4 | Self-repair lookups on wait timeouts | Workflow owners |
| 5 | Typed repair tool with dry run, approval and F6 records | Platform tooling team |
| 6 | Operations runbook and on-call queue | Operations |

### 83.4.2 Waiting State Declaration

```yaml
workflow: carrier_delay_exception
version: 14
states:
  await_booking_confirmation:
    kind: external_event
    dwell_limit_minutes: 30
    on_timeout:
      action: lookup
      tool: s2_get_booking
      found: continue
      not_found: booking_failed_path
  await_approval:
    kind: human
    dwell_limit: remaining_deadline_minus_handling
    on_timeout: escalate_queue
  await_customer_reply:
    kind: external_event
    dwell_limit_hours: 72
    on_timeout: close_with_notice
repair_operations_allowed:
  - recheck_external_state
  - retry_step
  - deliver_signal
  - skip_step
  - move_to_state
  - cancel_with_compensation
  - hand_to_human
```

### 83.4.3 Repair Operation With Preconditions

```python
"""Typed repair: deliver a missing signal only with evidence that the event happened."""


def deliver_signal(case, signal, evidence, lookup, approve, record, apply, dry_run):
    if signal["type"] == "booking_confirmed":
        booking = lookup("s2_get_booking", evidence["booking_ref"])
        if booking is None or booking["order_id"] != case["order_id"]:
            return {"status": "rejected", "reason": "evidence_not_found"}
    preview = dry_run(case, signal)               # next actions the workflow will take
    approval = approve(case, "deliver_signal", preview, required_approvers=1)
    if not approval["granted"]:
        return {"status": "not_approved"}
    before = case["state"]
    apply(case, signal)
    record({"case_id": case["case_id"], "operation": "deliver_signal",
            "evidence": evidence, "preview": preview, "approval": approval,
            "state_before": before, "operator": approval["operator"]})
    return {"status": "applied"}
```

### 83.4.4 Repair Record

```json
{
  "record_type": "operator_repair",
  "case_id": "case-…",
  "operation": "deliver_signal",
  "signal": "booking_confirmed",
  "evidence": {"booking_ref": "bk-…", "lookup_result": "found", "lookup_ts": "…"},
  "preview_next_actions": ["notify_customer(rebooked)", "close_case"],
  "state_before": "await_booking_confirmation",
  "state_after": "booking_confirmed",
  "operator": "operator-role:ops-l2",
  "approvals": [],
  "cluster_id": "stuck-cluster-…"
}
```

### 83.4.5 Detector Sequence

```mermaid
sequenceDiagram
    autonumber
    participant DET as Stuck detector
    participant X2 as X2 Orchestrator
    participant SYS as Systems of record S1 S2
    participant Q as Ops work queue
    participant OP as Operator
    participant F6 as F6 Ledger
    DET->>X2: scan waiting states beyond limits
    DET->>SYS: reconcile each case
    DET->>DET: cluster by type, state, onset
    DET->>Q: cluster work item with cases and evidence
    OP->>Q: pick up cluster
    OP->>X2: typed bulk repair with dry run
    X2->>F6: repair records per case
    DET->>X2: confirm cases resumed and completed
```

**Figure 83.2 Detection, clustering and repair.**

### 83.4.6 Runbook: Stuck-Case Cluster

1. Open the cluster; read the reconciliation for each case.
2. Identify the cause (configuration, external event loss, version, divergence); fix it with an ordinary change.
3. For each case, choose the typed operation that the evidence supports; prefer re-check and retry over move or skip.
4. Dry-run the bulk repair; obtain approval for state-changing operations.
5. Apply; confirm each case resumes and that S1 is consistent after its next step.
6. Check deadlines; route any case past deadline to human handling and customer contact.

---

## 83.5 Verification

### 83.5.1 Reproducible Test

1. In staging, create stuck cases of each kind in 83.2.1 (drop a callback, cancel an order in S1 mid-workflow, retire a queue, remove a workflow version).
2. Measure detection time against the objective.
3. Repair each with the tool; verify records, approvals and S1 consistency.
4. Attempt a direct state edit; confirm it is blocked.

### 83.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Stuck-case detection | Within the objective (for example, one hour past dwell limit, always before deadline) |
| Waiting states without a dwell limit | Zero; registration rejects them |
| Repairs with a complete F6 record | 100% |
| S1 consistent after repair and next step | 100% of test cases |
| Direct state edits possible outside the tool | None |

### 83.5.3 Sign-Off Evidence

- Test report per stuck kind.
- Access review showing no direct write path.
- Sample repair records.

### 83.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Cases beyond dwell limit | Any P1; clusters of P2 and P3 |
| Repair operations by type | Rise in skip or move operations |
| Emergency path uses | Any; reviewed |
| Stuck rate per workflow | Above baseline |

### 83.5.5 What the Test Does Not Prove

Seeded stuck cases are of known kinds. Real ones include combinations nobody anticipated, and the repair tool will sometimes lack the right operation. The test proves that detection is complete for the declared states and that repairs are checked and recorded. A rising share of emergency-path or move-to-state repairs is the production signal that workflow design, not repair tooling, needs attention.

---

## 83.6 Leadership Directive

> **Directive: no case waits silently past its limit, and no operator changes workflow state except through typed, checked and recorded operations.**
>
> **Owner:** Head of AI platform engineering, with operations.
>
> **Deliver:** direct-edit freeze and cluster repair now; dwell limits, detector, self-repair lookups and the repair tool within one quarter.
>
> **Evidence to bring to review:** stuck rate, detection times, repairs by type, emergency path uses.
>
> **Escalate immediately if:** a case is found by a customer before the detector; a repair leaves S1 inconsistent; or direct state edits recur.
