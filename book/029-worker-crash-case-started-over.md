# Chapter 29. A Worker Crashed Mid-Workflow and the Case Started Over

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X2 Workflow Orchestrator** owns the durable state of each case, the **X3 Agent Runtime** runs agent steps on workers, and the **X9 Tool Gateway** performs external actions. This chapter addresses what happens when a worker dies partway through a case. If case progress lives only in the worker's memory, the case restarts and repeats steps that had external effects. The chapter makes durable execution with checkpointed steps the standard for every workflow, separates the decision to act from the act, and tests recovery by terminating workers at every step boundary.

---

## 29.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A routine infrastructure rotation terminated a group of worker nodes during business hours. The cases those workers were processing were picked up by other workers from the intake queue, because the queue message had not yet been acknowledged. Each case started again from the beginning: it re-ran classification and investigation, re-decided the remedy, and re-sent the customer notification that had already gone out. About four hundred customers received a second message; some received a second message with a different remedy, because the remedy decision had varied between runs ([Chapter 25](025-same-input-different-decision.md)). A smaller number had their goodwill credit issued twice, because the credit step's idempotency key had been generated randomly inside the worker.

| Item | Detail |
| :--- | :--- |
| Symptom | After worker termination, cases restarted from the beginning and repeated steps with external effects. |
| Expected behavior | Case progress is persisted after each step; a replacement worker resumes from the last completed step; no external effect is repeated. |
| Observed behavior | Progress held in worker memory; queue redelivery restarted cases; random idempotency keys allowed duplicate credits. |
| Business exposure | Duplicate and contradictory customer messages; duplicate credits; customer confusion and complaints; erosion of trust in the agent program. |
| Urgency | High. Worker failures are routine. |
| Accountable decision-maker | Head of platform engineering. |
| Recommended first action | Identify duplicated effects (messages, credits) from the incident and correct them; pause infrastructure rotations that terminate workers until drain-before-terminate is in place. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X2 Workflow Orchestrator; X3 Agent Runtime; X9 Tool Gateway; S5 Notification Service; S6 Payments and Credits. |

---

## 29.2 Diagnosis

### 29.2.1 Where Progress Lived

The workflow had been built as a long function running on a worker: pull a case from a queue, call each step in sequence, acknowledge the queue message at the end. Every intermediate result lived in local variables. That design is common in prototypes and works until a worker dies.

```mermaid
sequenceDiagram
    autonumber
    participant Q as Intake queue
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant S5 as Notification service
    participant S6 as Payments

    Q->>W1: case (unacknowledged)
    W1->>W1: classify, investigate, decide
    W1->>S6: issue credit (random key)
    W1->>S5: send notification
    Note over W1: node terminated before ack
    Q->>W2: redeliver case
    W2->>W2: classify, investigate, decide again
    W2->>S6: issue credit (new random key)
    W2->>S5: send notification again
    W2->>Q: ack
```

**Figure 29.1 Reconstruction.** The queue's redelivery was correct behavior; the workflow had no memory of what it had done.

### 29.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No durable step state** | Progress existed only in worker memory. | No persisted record of completed steps per case. | X2 design; case store. |
| **Acknowledge-at-end pattern** | Queue redelivered the whole case. | Queue acknowledgement after all steps. | Worker code. |
| **Non-deterministic idempotency keys** | Keys generated per attempt, not per business action. | Duplicate credits with different keys for the same case. | S6 records; X9 ledger. |
| **Decision re-made on restart** | The model re-decided, producing different remedies. | Two decision records for one case with different outcomes. | F6. |
| **Termination without drain** | Rotation killed workers with work in progress. | Infrastructure logs. | Platform operations. |

All five contributed. The first is the root: with durable step state, the queue redelivery would have resumed the case at the right point, and the decision would not have been re-made.

### 29.2.3 Evidence Query

```sql
-- Cases with duplicated external effects in the incident window
SELECT n.case_id,
       count(DISTINCT n.message_id) AS notifications,
       count(DISTINCT c.credit_id) AS credits,
       count(DISTINCT d.decision_id) AS decisions,
       count(DISTINCT d.remedy_type) AS distinct_remedies
FROM s5_notifications n
LEFT JOIN s6_credits c ON c.case_id = n.case_id AND c.created_at BETWEEN :t0 AND :t1
LEFT JOIN f6_decisions d ON d.case_id = n.case_id AND d.step = 'decide-remedy'
WHERE n.sent_at BETWEEN :t0 AND :t1
GROUP BY n.case_id
HAVING count(DISTINCT n.message_id) > 1 OR count(DISTINCT c.credit_id) > 1;
```

Cases with more than one distinct remedy need the most careful customer correction, since the customer may have been told two different things.

### 29.2.4 How Much Work Is Exposed to a Single Failure

> **Calculated expectation, illustrative, using assumptions A3 and A11 ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.10).** The platform has 400 worker slots, and a step holds a slot for about 40 seconds. During the surge the slots are close to fully used, so about 400 steps are in progress at any moment. If an infrastructure event removes 10% of worker nodes, about 40 steps are interrupted. With durable execution, the cost is 40 repeated steps, each safe to repeat. With the incident's design, the cost is 40 *cases* restarted from the beginning, each repeating every earlier step, including any external effects already performed. At baseline volume the exposure is smaller, but routine rotations happen far more often than surges, so the cumulative exposure is similar.

### 29.2.5 Why a Queue Alone Is Not Enough

| Pattern | Behavior on worker crash | Suitable for |
| :--- | :--- | :--- |
| Queue, acknowledge at end | Whole case redelivered and restarted | Short, idempotent, single-effect tasks |
| Queue, acknowledge at start | Case lost | Nothing with business consequence |
| Queue per step with persisted state | Step redelivered; state must be managed by hand | Simple pipelines, with care |
| Durable execution engine | Step reassigned; history and results preserved | Multi-step workflows with external effects and waits |

Queues are part of most durable systems, but a queue gives at-least-once delivery of messages, not memory of what a multi-step process has already done. That memory must be stored somewhere, and the orchestrator is the right place.


---

## 29.3 Prescriptive Solution

### 29.3.1 Immediate Containment

1. Correct duplicated effects: reverse duplicate credits, and send a single clarifying message where customers received contradictory remedies, honoring the more favorable one if policy allows.
2. Configure infrastructure rotation to drain workers (stop accepting new work, finish or checkpoint current work) before termination.
3. Replace random idempotency keys with business-identity keys ([Chapter 28](028-timeout-after-booking-retry.md)).

### 29.3.2 Durable Fix: Durable Execution With Checkpointed Steps

**1. The orchestrator persists case progress after every step.** X2 records each step's start, completion and result durably. A worker holds only the step it is executing. When a worker dies, the orchestrator reassigns the step, and the case resumes from the last completed step. Workflow engines built for durable execution provide this behavior. Temporal's documentation, for example, states that "a Workflow Execution is reliable, because it is fully recoverable after a failure," and that after a failure it "picks up where the last recorded event occurred in the Event History" [1]. The book's design is engine-neutral; what matters is the property.

**2. Steps are the unit of retry, and side-effecting steps are idempotent.** A step that is interrupted may run again. Steps that only compute are safe to re-run. Steps that act on external systems carry business-identity idempotency keys and use the action ledger ([Chapter 28](028-timeout-after-booking-retry.md)), so a re-run after a crash finds the earlier result instead of acting again.

**3. Decisions are recorded once and reused.** The remedy decision is a step whose result (the decision record, K3) is persisted. On resume, downstream steps read the recorded decision; they do not ask the model again. This removes the contradictory-remedy failure even when the model's outputs vary between runs.

**4. Separate deciding from acting.** "Decide remedy" and "issue credit" are distinct steps. The decision step's output is persisted before the action step begins. If a crash happens between them, the action step runs on resume with the recorded decision.

**5. Workers drain before termination.** Planned terminations allow in-flight steps to finish or checkpoint within a grace period. Unplanned failures are handled by the durable state above; drain reduces how often that path is exercised.

```mermaid
flowchart LR
    subgraph X2["X2 Orchestrator (durable state)"]
        S1["Step 1: classify<br/>result persisted"] --> S2["Step 2: investigate<br/>result persisted"]
        S2 --> S3["Step 3: decide remedy<br/>K3 persisted"]
        S3 --> S4["Step 4: issue credit<br/>(idempotent, ledger)"]
        S4 --> S5["Step 5: notify<br/>(idempotent, ledger)"]
    end
    W["Any worker"] -. "executes one step,<br/>reports result" .-> X2
    CRASH["Worker dies<br/>during step 4"] -. "orchestrator reassigns<br/>step 4 only" .-> S4
```

**Figure 29.2 Durable execution.** A crash costs the current step, not the case, and the current step is safe to repeat.

### 29.3.3 Choosing Step Boundaries

Where to draw step boundaries is a design decision with consequences for cost, recovery and correctness.

| Guideline | Reason |
| :--- | :--- |
| Each external side effect is its own step | Allows idempotent retry of exactly that effect |
| Each model decision whose result others depend on is its own step | Recorded once, reused on resume |
| Group pure computations with the step that consumes them | Fewer checkpoints, no correctness cost |
| Agent loops ([Chapter 26](026-agent-loops-forty-tool-calls.md)) are one step, with tool calls going through X9's ledger | A resumed agent step may re-run reasoning, but its tool actions are deduplicated |
| Long waits are durable waits, not sleeping workers ([Chapter 63](063-fifty-thousand-workflows-waiting.md)) | Waits survive crashes and free capacity |

The fourth guideline needs care. When an agent step that made several tool calls is interrupted, the resumed step re-runs the agent loop. Read-only tool calls repeat harmlessly; side-effecting calls are deduplicated by the ledger, which returns the earlier result. The agent may reason differently the second time, but it cannot act twice.

### 29.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Persistence on every step | More writes, some latency per step | Small step results; store large artifacts by reference |
| Engine adoption or build | A durable execution engine is a significant platform dependency | Adopt a proven engine rather than building one |
| Step design discipline | Teams must structure workflows as steps | Platform templates and review |
| Agent loops resume imprecisely | Reasoning may differ on resume | Ledger guarantees actions are not repeated |

### 29.3.5 Residual Risk

- A step that has an external effect without going through X9 (a direct call from workflow code) bypasses the ledger.
- Effects in external systems that are not idempotent and offer no lookup remain at risk on crash ([Chapter 28](028-timeout-after-booking-retry.md)).
- The orchestrator itself must be highly available; its own recovery objectives are set in [Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.9.

### 29.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Workflow has no side effects (read-only analysis) | Restart on crash is acceptable. |
| Workflow completes in under a second and is fully idempotent | Simple queue with redelivery may be enough. |
| Regulatory record of each step required | Durable execution plus F6 records per step is mandatory. |

### 29.3.7 The Decision Leadership Must Make

1. **Make durable execution the platform standard** for all workflows with external effects.
2. **Fund the engine** (adoption, operation, training) as core platform infrastructure.
3. **Require crash testing** (Section 29.5) before any workflow goes to production.

---

## 29.4 Engineering Execution

### 29.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Correct duplicate effects; customer clarifications | Workflow team; operations |
| 2 | Drain-before-terminate for worker pools | Platform operations |
| 3 | Business-identity idempotency keys | Tool owners ([Chapter 28](028-timeout-after-booking-retry.md)) |
| 4 | Adopt durable execution engine in X2 | Platform team |
| 5 | Restructure workflow into checkpointed steps | Workflow team with platform templates |
| 6 | Decision and action separation | Workflow team |
| 7 | Crash test harness in CI and staging | Platform team |

### 29.4.2 Workflow Structure

The following sketch shows the structure engine-neutrally. Each `step` call is persisted by the orchestrator before the next begins; on resume, completed steps return their recorded results without re-executing.

```python
"""Order exception workflow as checkpointed steps (engine-neutral sketch)."""


def order_exception_workflow(ctx, case_id):
    case = ctx.step("load_case", load_case, case_id)
    classification = ctx.step("classify", classify_exception, case)
    findings = ctx.step("investigate", run_investigation_agent, case, classification)
    decision = ctx.step("decide_remedy", decide_remedy, case, findings)   # K3 persisted
    if decision["requires_approval"]:
        approval = ctx.wait_for("approval", approval_request(case, decision),
                                timeout=ctx.deadline_for(case))           # durable wait
        if not approval["approved"]:
            decision = ctx.step("decide_after_rejection", fallback_remedy, case, approval)
    for action in decision["actions"]:
        ctx.step(f"act:{action['type']}", execute_via_gateway, case, action,
                 idempotency_key=f"{action['type']}:{case_id}:{decision['decision_id']}")
    ctx.step("notify", send_notification, case, decision,
             idempotency_key=f"notify:{case_id}:{decision['decision_id']}")
    return ctx.step("close_case", close_case, case, decision)
```

Idempotency keys include the decision identifier. If a later decision supersedes the first (for example, after a rejected approval), its actions get new keys, which is correct: they are different business actions.

### 29.4.3 Worker Drain Configuration

```yaml
# Worker pool lifecycle (illustrative)
worker_pool: order-exception-workers
termination:
  drain_on_signal: true
  stop_polling_new_steps: immediate
  grace_period_seconds: 120          # longer than p99 step duration excluding waits
  on_grace_expiry: abandon_step       # orchestrator reassigns, step is idempotent
rotation:
  max_unavailable: 10%
  wait_for_drain: true
```

### 29.4.4 Rollout Controls and Recovery

```mermaid
flowchart TD
    A["Identify workflows with<br/>external effects"] --> B["Migrate highest-volume<br/>workflow to durable engine"]
    B --> C["Crash test at every<br/>step boundary in staging"]
    C --> D{"Zero duplicated effects?"}
    D -- "no" --> FIX["Fix step boundaries,<br/>keys or gateway bypass"]
    FIX --> C
    D -- "yes" --> E["Canary in production<br/>with chaos termination enabled"]
    E --> F["Migrate remaining workflows"]
```

**Figure 29.3 Migration path.** Crash testing is the gate for each workflow.

| Control | Setting |
| :--- | :--- |
| Direct external calls from workflow code | Prohibited; all effects through X9 |
| Chaos termination in staging | Continuous |
| Chaos termination in production | Low-rate, on canary tenant after migration |
| Duplicate-effect audit | Daily, from X9 ledger and S5/S6 records |

### 29.4.5 Runbook: Worker Loss Event

| Step | Action |
| :--- | :--- |
| 1 | Confirm the scope: nodes lost, steps reassigned (X2 metrics) |
| 2 | Check the deduplicated-action count in the X9 ledger; a spike is expected and healthy |
| 3 | Run the duplicate-effect audit for the event window ahead of the daily schedule |
| 4 | Check for cases with more than one decision record; investigate any found |
| 5 | If capacity is reduced, confirm admission control is protecting P1 deadlines ([Chapter 68](068-accept-everything-or-shed-load.md)) |

### 29.4.6 Correcting Customer-Facing Duplicates

When duplicates reach customers, the correction is itself a customer communication and follows policy. The workflow owner decides, with the customer service lead, which of two contradictory remedies stands (commonly the more favorable one, to preserve trust), and a single clarifying message is sent through the normal notification step with its own idempotency key. Duplicate credits are reversed only where policy and local consumer rules allow, and the reversal is recorded as a compensating action linked to the original ([Chapter 33](033-rebooking-succeeded-refund-failed.md)).


---

## 29.5 Verification

### 29.5.1 Reproducible Test

The **step-boundary crash test** terminates the worker at each step boundary and at points inside each side-effecting step (before send, after send before response, after response before persistence). For each termination point:

1. The case completes.
2. Each external effect (credit, booking, notification) occurs exactly once.
3. Exactly one remedy decision is recorded and used.

The test runs over a sample of evaluation cases covering each path (approval, no approval, rejection).

### 29.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Cases completing after termination at any tested point | 100% |
| Duplicated external effects | Zero |
| Cases with more than one remedy decision used | Zero |
| Workflows with external effects on durable execution | 100% before production |
| Planned terminations without drain | Zero |

### 29.5.3 Sign-Off Evidence

- Crash test matrix results per workflow.
- Duplicate-effect audit for the period after migration.
- Worker pool termination configuration.

### 29.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Step re-executions after worker loss | Rise (infrastructure instability) |
| Ledger hits on resume (deduplicated actions) | Informational; spikes indicate crash events |
| Duplicate effects in daily audit | Any |
| Cases with multiple decision records | Any outside defined re-decision paths |

---

## 29.6 Leadership Directive

> **Directive: a worker failure must cost at most one step, never a case, and never a repeated external effect.**
>
> **Owner:** Head of platform engineering.
>
> **Deliver:** effect correction, drain-before-terminate and business-identity keys now; durable execution with checkpointed steps, decision and action separation, and crash testing for every workflow with external effects within one quarter.
>
> **Evidence to bring to review:** the crash test matrix, the daily duplicate-effect audit, and migration status by workflow.
>
> **Escalate immediately if:** any duplicated external effect is found; a workflow with external effects goes to production without crash testing; or workflow code calls an external system outside the tool gateway.

---

## References

Retrieved 2026-12-11.

1. Temporal Technologies. "Temporal Workflow Execution overview." Temporal Documentation. <https://docs.temporal.io/workflow-execution>
