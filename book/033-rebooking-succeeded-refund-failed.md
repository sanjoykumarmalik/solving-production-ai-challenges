# Chapter 33. Rebooking Succeeded but the Refund Failed

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), a remedy often spans several systems: a rebooking with the carrier (S2), a refund or credit (S6), an order update (S1) and a customer notification (S5). The **X2 Workflow Orchestrator** coordinates these steps, and each tool's **K2 Tool Contract** describes its effects. This chapter addresses a remedy that completed partially and then stopped. It defines, for each multi-step remedy, which end states are acceptable, how each step is completed or compensated, which steps are points of no return, and how the workflow guarantees that every case reaches an acceptable end state.

---

## 33.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The standard remedy for a P1 carrier delay was three actions: rebook the parcel with the alternate carrier, refund the shipping charge, and notify the customer of the new delivery date and the refund. During a payments service maintenance window, the refund step failed with a "service unavailable" error. The workflow logged the error and marked the case as failed, but did not undo the rebooking or retry the refund later. The notification step had been placed before the refund step, so customers had already been told that a refund was on its way.

Customers received their parcels on the new date and never received the promised refund. The cases sat in a "failed" state that no dashboard counted as open. The gap appeared weeks later as a cluster of complaints.

| Item | Detail |
| :--- | :--- |
| Symptom | A multi-step remedy completed some actions and not others; the customer was told the remedy was complete. |
| Expected behavior | Each multi-step remedy has defined acceptable end states; failed steps are retried until they succeed or the remedy is compensated to another acceptable state; customers are told only what has happened. |
| Observed behavior | Partial completion treated as terminal failure; no retry, no compensation; notification sent before the refund. |
| Business exposure | Broken promises to customers; complaints; regulatory exposure where refunds are owed; hidden backlog of incomplete remedies. |
| Urgency | High. |
| Accountable decision-maker | Order exception workflow owner. |
| Recommended first action | Find every case with a partial remedy and complete it, starting with refunds already promised to customers. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X2 Workflow Orchestrator; K2 Tool Contract; X9 Tool Gateway; S2, S5, S6. |

---

## 33.2 Diagnosis

### 33.2.1 Multi-System Remedies Cannot Be One Transaction

The carrier, the payments service and the notification service are separate systems. There is no transaction that spans them. The established pattern for long-lived operations across systems is the **saga**: a sequence of steps, each a local transaction in one system, where each step has a defined compensating action that semantically undoes it if the saga cannot complete. The term and pattern were introduced by Garcia-Molina and Salem in 1987 for long-lived database transactions [1], and they now describe most multi-service business processes.

The saga pattern adds two ideas that matter for remedies.

| Idea | Meaning | Remedy example |
| :--- | :--- | :--- |
| **Forward recovery** | Retry the failed step until it succeeds | Retry the refund after the payments maintenance window |
| **Backward recovery** | Run compensations for completed steps in reverse | Cancel the rebooking, reverse any credit |

For customer remedies, forward recovery is almost always preferable: the customer wants the remedy, not its undoing. Backward recovery is for cases where the remedy has become invalid (for example, the order was cancelled meanwhile, [Chapter 34](034-acted-on-changed-order.md)).

### 33.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Failure treated as terminal** | A transient error ended the workflow. | Cases marked failed after a single "unavailable" error. | X2 history. |
| **No completion semantics** | The workflow did not define what a complete remedy is. | No end-state definition in workflow code or bundle. | Workflow design. |
| **Notification before completion** | Customer told of actions not yet done. | Step order in workflow. | X2 definition. |
| **No compensation defined** | Even if backward recovery were right, no compensations existed. | K2 contracts lack compensation entries. | X9 registry. |
| **Failed state not visible** | "Failed" cases were not counted as open work. | Dashboards count only open and closed. | Operations dashboards. |

### 33.2.3 Evidence Query

```sql
-- Cases whose remedy actions are incomplete: decided actions vs. confirmed effects
SELECT d.case_id,
       d.decision_id,
       array_agg(a.action_type ORDER BY a.action_type) FILTER (WHERE l.state = 'succeeded') AS done,
       array_agg(a.action_type ORDER BY a.action_type) FILTER (WHERE l.state IS DISTINCT FROM 'succeeded') AS not_done,
       bool_or(n.mentions_refund) AS customer_told_refund
FROM f6_decisions d
JOIN f6_actions a ON a.decision_id = d.decision_id
LEFT JOIN x9_action_ledger l ON l.idempotency_key = a.idempotency_key
LEFT JOIN s5_notifications n ON n.case_id = d.case_id
WHERE d.decided_at >= now() - interval '90 days'
GROUP BY d.case_id, d.decision_id
HAVING count(*) FILTER (WHERE l.state IS DISTINCT FROM 'succeeded') > 0;
```

Cases where `customer_told_refund` is true and the refund is in `not_done` are the first to remediate.

```mermaid
sequenceDiagram
    autonumber
    participant X2 as X2 Orchestrator
    participant S2 as Carrier
    participant S5 as Notification
    participant S6 as Payments

    X2->>S2: rebook parcel
    S2-->>X2: booked
    X2->>S5: notify new date and refund
    S5-->>X2: sent
    X2->>S6: refund shipping charge
    S6-->>X2: 503 unavailable (maintenance)
    X2->>X2: mark case failed (terminal)
    Note over X2,S6: no retry, no compensation, customer already told
```

**Figure 33.1 Reconstruction.** The customer was promised a refund that the workflow then abandoned.

---

## 33.3 Prescriptive Solution

### 33.3.1 Immediate Containment

1. Query all partial remedies and complete them: issue promised refunds first, then other missing actions.
2. Change the error handling so that transient errors on remedy steps are retried with backoff, not treated as terminal.
3. Move notification after the remedy actions it describes.

### 33.3.2 Durable Fix: Defined End States, Forward Recovery, Compensation

**1. Each remedy declares its acceptable end states.** For the P1 delay remedy: (a) rebooked, refunded, notified; or (b) not rebooked, refunded, notified with an alternative; or (c) fully compensated, with the customer informed and the case routed for human handling. Any other combination is an unacceptable state that the workflow must move out of.

**2. Each action declares its recovery properties.** For each action: whether retry is safe (idempotent, [Chapter 28](028-timeout-after-booking-retry.md)), its compensation if any, and whether it is a **point of no return** after which compensation is impossible or harmful (for example, a rebooked parcel after carrier collection).

**3. Order steps to reduce exposure.** Actions that are most likely to fail and easiest to reverse go first; points of no return go as late as possible; customer notification goes last, describing only completed actions. Where a provider supports it, reserve-then-commit helps: authorize the refund before the rebooking, then capture it after.

**4. Forward recovery by default, with deadlines.** A failed step is retried durably ([Chapter 63](063-fifty-thousand-workflows-waiting.md)) until it succeeds or a deadline passes. The deadline is set by the business: a refund promised to a customer may be retried for days, with escalation along the way.

**5. Backward recovery when the remedy becomes invalid.** If, during forward recovery, the remedy becomes invalid (order cancelled, customer withdrew, policy changed), the workflow runs compensations in reverse order for completed steps that are before the point of no return, and routes the rest to a human.

**6. Remedy state is visible.** Every case's remedy has a state (in progress, completed, compensating, compensated, stuck), and operations dashboards count anything not completed or compensated as open work.

```mermaid
stateDiagram-v2
    [*] --> Authorizing: reserve refund (if supported)
    Authorizing --> Rebooking: authorized
    Authorizing --> Compensated: authorization refused, route to alternative
    Rebooking --> Capturing: booked (point of no return after collection)
    Rebooking --> Compensating: booking failed permanently
    Capturing --> Notifying: refund captured
    Capturing --> RetryingCapture: transient failure
    RetryingCapture --> Capturing: retry
    RetryingCapture --> Escalated: deadline passed
    Notifying --> Completed: notification of completed actions
    Compensating --> Compensated: release authorization, inform customer
    Escalated --> Completed: human completes
    Completed --> [*]
    Compensated --> [*]
```

**Figure 33.2 Remedy state machine for the P1 delay remedy.** Every path ends in Completed or Compensated; transient failures lead to retries, not abandonment.

### 33.3.3 Action Recovery Table

| Action | Retry safe? | Compensation | Point of no return | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Authorize refund (S6) | Yes, with key | Release authorization | No | Authorization holds may expire; capture before expiry |
| Rebook parcel (S2) | Yes, with key ([Chapter 28](028-timeout-after-booking-retry.md)) | Cancel booking | Carrier collection | After collection, only forward recovery |
| Capture refund (S6) | Yes, with key | Reverse refund (rarely appropriate) | Once funds settle, reversal is a new customer interaction | Forward recovery strongly preferred |
| Issue goodwill credit (S6) | Yes, with key | Void credit if unused | Customer uses credit | |
| Update order (S1) | Yes, with version check ([Chapter 34](034-acted-on-changed-order.md)) | Restore previous values | No | |
| Notify customer (S5) | Yes, with key ([Chapter 39](039-webhook-twice-two-messages.md)) | Corrective message | Message sent | Send only after actions complete |

### 33.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Notification later | Customer hears later | Seconds to minutes in normal operation; correctness matters more |
| Long-running retries | Cases stay open longer | Visible state and escalation deadlines |
| Reserve-then-commit not always available | Ordering alone must reduce exposure | Pick order by failure likelihood and reversibility |
| More workflow design per remedy | Each remedy's states and compensations must be specified | Templates for common remedy shapes |

### 33.3.5 Residual Risk

- Compensations can themselves fail; they are retried like any action, and stuck compensations escalate.
- Some actions have no clean compensation (a message sent); corrective actions are the best available.
- During provider outages longer than retry deadlines, many cases escalate at once; human capacity must be planned ([Chapter 72](072-approval-queue-eight-hundred.md)).

### 33.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| All actions live in one system that supports transactions | Use a transaction; sagas are unnecessary. |
| Remedy is a single action | End-state definition is trivial; retry and visibility still apply. |
| Regulation requires refund within a fixed time | Retry deadline and escalation tied to that time. |

### 33.3.7 The Decision Leadership Must Make

1. **Approve acceptable end states** for each standard remedy.
2. **Set retry deadlines and escalation** for each action type, in business terms.
3. **Require that "failed" is never a terminal state** for a customer remedy; it is either completed, compensated or escalated to a named owner.

---

## 33.4 Engineering Execution

### 33.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Find and complete partial remedies | Workflow team; operations |
| 2 | Retry transient errors durably | Platform team (X2) |
| 3 | Reorder steps; notification last | Workflow team |
| 4 | End-state declarations per remedy | Workflow owner |
| 5 | Compensation and point-of-no-return in K2 | Tool owners |
| 6 | Saga runner in workflow library | Platform team |
| 7 | Remedy state dashboard | Platform team (F5) |

### 33.4.2 Remedy Declaration

```yaml
# Remedy definition (illustrative)
remedy: p1_delay_rebook_and_refund
steps:
  - id: authorize_refund
    tool: payments.authorize_refund
    compensation: payments.release_authorization
    retry: {backoff: exponential, max_elapsed: 30m}
  - id: rebook
    tool: carrier.book_shipment
    compensation: carrier.cancel_booking
    point_of_no_return: carrier_collected
    retry: {backoff: exponential, max_elapsed: 45m}
  - id: capture_refund
    tool: payments.capture_refund
    compensation: null                    # forward recovery only
    retry: {backoff: exponential, max_elapsed: 72h, escalate_after: 4h}
  - id: notify
    tool: notification.send
    template_from_completed_steps: true
    retry: {backoff: exponential, max_elapsed: 24h}
acceptable_end_states:
  - [authorize_refund, rebook, capture_refund, notify]
  - compensated_and_notified
on_invalidated: compensate_before_point_of_no_return_then_escalate
```

### 33.4.3 Saga Runner

```python
"""Saga runner with forward recovery and compensation (engine-neutral sketch)."""


class Transient(Exception):
    pass


class Permanent(Exception):
    pass


class Invalidated(Exception):
    pass


def run_remedy(ctx, remedy, case, decision):
    completed = []
    try:
        for step in remedy["steps"]:
            if step["id"] == "notify":
                ctx.step("notify", send_completed_summary, case, decision, completed)
                completed.append(step["id"])
                continue
            ctx.retry_until(
                lambda: ctx.step(step["id"], execute_action, step["tool"], case, decision),
                retry_on=Transient,
                max_elapsed=step["retry"]["max_elapsed"],
                escalate_after=step["retry"].get("escalate_after"),
                check_valid=lambda: ctx.step("revalidate", remedy_still_valid, case, decision),
            )
            completed.append(step["id"])
        return {"state": "completed", "steps": completed}
    except (Permanent, Invalidated) as reason:
        return compensate(ctx, remedy, case, decision, completed, reason)


def compensate(ctx, remedy, case, decision, completed, reason):
    by_id = {s["id"]: s for s in remedy["steps"]}
    pending_human = []
    for step_id in reversed(completed):
        step = by_id[step_id]
        if step.get("point_of_no_return") and ctx.step(f"check:{step_id}", passed_point, case, step):
            pending_human.append(step_id)
            continue
        if step.get("compensation"):
            ctx.retry_until(lambda: ctx.step(f"comp:{step_id}", execute_action,
                                             step["compensation"], case, decision),
                            retry_on=Transient, max_elapsed="24h")
        else:
            pending_human.append(step_id)
    ctx.step("notify_compensated", send_compensation_summary, case, decision, reason)
    state = "compensated" if not pending_human else "escalated"
    return {"state": state, "pending_human": pending_human, "reason": str(reason)}
```

`retry_until` uses durable timers ([Chapter 63](063-fifty-thousand-workflows-waiting.md)), so long retry periods do not hold workers. `remedy_still_valid` re-checks the order's state before each retry, which turns an order cancellation during the retry window into an `Invalidated` signal.

### 33.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Terminal "failed" for remedy workflows | Prohibited; states are completed, compensated or escalated |
| Notification content | Generated from completed steps only |
| Escalation queue | Owned, with deadline from remedy definition |
| Remedy state dashboard | Counts in-progress, retrying, compensating and escalated as open |

### 33.4.5 The Agent Decides, the Workflow Executes

A tempting design gives the agent all the remedy tools and lets it call them in whatever order its reasoning suggests. That design makes the saga implicit: the order of actions, the handling of failures and the compensations all depend on what the model decides in the moment, and they differ from case to case. When a step fails, the agent may retry inappropriately ([Chapter 28](028-timeout-after-booking-retry.md)), move on and tell the customer anyway, or invent a compensation.

The platform separates the two responsibilities. The agent's output is a **remedy decision** (which remedy, which parameters, with justification), recorded in K3. The workflow then executes the declared saga for that remedy, with its ordering, retries and compensations defined in code and tested by the fault-injection matrix. The agent may be consulted again if the remedy becomes invalid (for example, to choose an alternative), but it never orchestrates the multi-system actions itself.

| Responsibility | Agent | Workflow |
| :--- | :--- | :--- |
| Choose remedy and parameters | Yes | No |
| Order actions | No | Yes, from remedy declaration |
| Retry transient failures | No | Yes, durably |
| Decide compensation | No | Yes, from declaration |
| Choose alternative when remedy invalid | Yes, as a new decision | Triggers the request |
| Compose notification of completed actions | Drafts text from completed-steps facts | Provides the facts and sends |

### 33.4.6 Runbook: Remedy Retries Accumulating

| Step | Action |
| :--- | :--- |
| 1 | Identify the action and system with rising retries on the remedy state dashboard |
| 2 | Check the system's status and any announced maintenance |
| 3 | Confirm that notifications are not being sent for incomplete remedies |
| 4 | If the outage will exceed escalation deadlines, inform customer service and reviewers of expected escalation volume |
| 5 | After recovery, watch the retry drain and confirm reconciliation shows no gaps |


---

## 33.5 Verification

### 33.5.1 Reproducible Test

**Fault injection at each step.** For each step in each remedy, inject (a) a transient failure that clears after a delay, (b) a permanent failure, and (c) an invalidation (order cancelled) during retries. For each combination:

1. The case ends in an acceptable end state.
2. S1, S2 and S6 records are consistent with that end state.
3. The customer notification describes only completed actions.

```mermaid
flowchart LR
    MATRIX["Steps × failure types<br/>(transient, permanent, invalidated)"] --> RUN["Run remedy in staging<br/>with injected faults"]
    RUN --> CHECK["Check end state in S1, S2, S6<br/>and notification content"]
    CHECK --> RESULT{"Acceptable end state<br/>in every cell?"}
    RESULT -- "yes" --> PASS["Pass"]
    RESULT -- "no" --> FAIL["Fail: fix ordering,<br/>compensation or retries"]
```

**Figure 33.3 Fault-injection matrix.**

### 33.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Matrix cells ending in an acceptable end state | 100% |
| Notifications mentioning actions not completed | Zero |
| Remedy cases in terminal "failed" state | Zero |
| Escalated remedies with owner and deadline | 100% |
| Partial remedies older than retry deadline without escalation | Zero |

### 33.5.3 Sign-Off Evidence

- Fault-injection matrix results.
- Remediation report for incident cases (refunds issued).
- Remedy state dashboard with open counts.

### 33.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Remedies in retrying state by action | Rise (dependency trouble, [Chapter 75](075-slow-dependency-took-down-everything.md)) |
| Escalated remedies | Any past deadline |
| Compensations executed | Rise (remedy validity problems) |
| Decision-versus-effect reconciliation | Any incomplete remedy beyond deadline |

---

## 33.6 Leadership Directive

> **Directive: every customer remedy reaches a defined end state, completed or compensated, and customers hear only about what has happened.**
>
> **Owner:** Order exception workflow owner.
>
> **Deliver:** complete incident remedies now; durable retries, notification last, end-state declarations, compensations, points of no return, and a remedy state dashboard within one release cycle.
>
> **Evidence to bring to review:** fault-injection matrix, remedy state dashboard, and partial-remedy reconciliation.
>
> **Escalate immediately if:** any notification describes an action that did not happen; any remedy sits in an unacceptable state past its deadline; or a dependency outage pushes escalations beyond reviewer capacity.

---

## References

Retrieved 2026-12-11.

1. Garcia-Molina, H., and K. Salem. "Sagas." In *Proceedings of the 1987 ACM SIGMOD International Conference on Management of Data*, 249–259. Also issued as Princeton University Department of Computer Science Technical Report TR-070-87, January 1987, freely available: <https://www.cs.princeton.edu/research/techreps/598>
