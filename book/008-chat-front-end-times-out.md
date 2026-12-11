# Chapter 8. The Chat Front End Times Out While the Agent Works

> **Context in brief.** Requests enter the Enterprise Agent Fleet Platform through **X1 Event Ingress and Admission Control**, which creates a case (K1) and hands it to the **X2 Workflow Orchestrator** ([Chapter 1](001-enterprise-agent-fleet-platform.md)). Carrier events arrive asynchronously, but representatives and customers increasingly reach the platform through interactive channels that expect an answer on screen. This chapter decides how each entry point should interact with work that takes seconds to days. It changes **X1** (acknowledgement, idempotency, status), the **K1 Case Contract** (client request identity), and the interaction contract of every channel.

---

## 8.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The representative console was connected to the platform through a synchronous request: the representative typed a request ("customer wants to change delivery to Friday"), the console called the platform, and the call returned when the agent had a proposal. Most requests returned within the console's timeout. During a carrier disruption, model and carrier latency rose, and a growing share of calls timed out. Representatives saw an error and pressed the button again. Each retry created a new case. Some orders ended up with three cases, two of which proposed remedies; one customer received two notifications with different dates. Retries also added load to a platform that was already slow, which made more calls time out.

| Item | Detail |
| :--- | :--- |
| Symptom | Interactive requests time out while the agent is still working; users resubmit; duplicate cases and duplicate effects follow; load rises as latency rises. |
| Expected behavior | Every interactive request is acknowledged quickly with a case reference; the user sees progress and the outcome without resubmitting; a resubmission of the same request returns the existing case. |
| Observed behavior | Acknowledgement only arrives with the result; a timeout is indistinguishable from failure; resubmissions are new requests. |
| Business exposure | Duplicate remedies and contradictory customer messages; representative time wasted; retry amplification during exactly the periods when capacity is scarce ([Chapter 67](067-retries-doubled-carrier-load.md)). |
| Urgency | High during disruptions; latent otherwise. |
| Accountable decision-maker | Head of platform engineering, with the owner of each channel (representative console, customer chat, partner API). |
| Recommended first action | Make X1 deduplicate on a client-supplied request key so that resubmissions return the existing case. Then change the console to acknowledge immediately and show case status asynchronously. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X1 Event Ingress and Admission Control; K1 Case Contract; X2 Workflow Orchestrator (status); channel clients. |

---

## 8.2 Diagnosis

### 8.2.1 Reconstruction

```mermaid
sequenceDiagram
    autonumber
    participant REP as Representative
    participant UI as Console
    participant X1 as X1 Ingress
    participant X2 as X2 Orchestrator
    participant X3 as X3 Runtime

    REP->>UI: submit request
    UI->>X1: POST request (synchronous, timeout T)
    X1->>X2: start case A
    X2->>X3: propose remedy
    Note over X3: model and carrier latency elevated
    UI-->>REP: error after T (case A still running)
    REP->>UI: submit again
    UI->>X1: POST request (no shared key)
    X1->>X2: start case B
    X3-->>X2: case A proposal ready (nobody waiting)
    X2->>X2: case A continues to approval and commit
    Note over X2: case B also proceeds to a proposal
```

**Figure 8.1 How a synchronous timeout becomes a duplicate case.** The first case did not fail; only the connection waiting for it did.

### 8.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Synchronous coupling to long work** | The interaction waits for work whose duration is set by models, carriers, and approvals, none of which the channel controls. | Distribution of time from request to proposal versus the client timeout; share of cases still running when the client timed out. | X1 request logs; X2 case timelines. |
| **No request identity** | Resubmissions cannot be recognized as the same request. | Requests from the same user and order within a short window, with identical content, creating separate cases. | X1 logs; K1 records. |
| **Timeout misalignment** | The client times out before an intermediate proxy or the server, or retries automatically. | Client, load balancer, and server timeout settings; automatic retry configuration in the client library. | Configuration review. |
| **Retry amplification** | Each timeout produces a retry, raising load and latency, producing more timeouts. | Request rate rising faster than distinct user intents during latency spikes; ratio of requests to distinct cases. | X1 metrics. |
| **Genuinely slow steps on the interactive path** | Some work that could be fast (status lookups, simple answers) is routed through the full agent workflow. | Request types whose median latency is dominated by model calls that are not needed for the answer. | F5 traces by request type. |

### 8.2.3 The Arithmetic of Waiting

> **Calculated expectation, illustrative.** Suppose interactive requests arrive at a constant rate and each holds a connection for its full duration. By Little's law, the average number of connections held equals the arrival rate multiplied by the average time each is held. If latency doubles at constant arrival rate, the number of held connections doubles. If each timeout also triggers one retry, the arrival rate rises too, compounding the effect.

The point for leadership is not the specific numbers but the shape: a synchronous design turns latency into concurrency, and a retrying client turns concurrency into load. Asynchronous acknowledgement breaks both links. [Chapter 66](066-queue-growing-backlog-or-spiral.md) develops Little's law for the platform's queues.

---

## 8.3 Prescriptive Solution

### 8.3.1 Immediate Containment

1. **Deduplicate at X1 on a request key.** Each channel generates a request key when the user initiates an action (for example, a console form instance identifier) and sends it with every attempt. X1 stores the key with the case it created; a repeated key returns the existing case instead of creating a new one. Where a channel cannot send a key quickly, X1 derives one from tenant, user, order, request type, and a short time window as a stopgap; derived keys can merge genuinely distinct requests, so they are a containment measure only.
2. **Route resubmissions on an owned subject to the owning case.** With subject claims in place ([Chapter 5](005-two-workflows-same-order.md)), a second request about the same order becomes a signal to the existing case, not a new case.
3. **Disable automatic client retries** for case-creating requests until request keys are in place.

### 8.3.2 Durable Fix: Acknowledge, Track, and Notify

The durable design separates **acceptance** of a request from **completion** of the work.

1. **Acknowledge quickly.** X1 validates the request, applies admission control ([Chapter 68](068-accept-everything-or-shed-load.md)), deduplicates on the request key, creates or finds the case, and responds within a short acknowledgement objective with the case reference and a status location. In HTTP terms this is a *202 Accepted* response, which RFC 9110 defines as indicating that a request has been accepted for processing but processing has not been completed [1].
2. **Expose status as a resource.** The case status (K1 lifecycle state, current step, any request for input, the outcome when available) is readable at the status location. Status is derived from X2, which owns case state ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.5).
3. **Push progress and outcome.** Channels that can hold a connection subscribe to case updates (for example, server-sent events or a websocket in the console); channels that cannot receive a callback or notification. Polling is the fallback, with server-provided intervals.
4. **Carry the request key end to end.** The request key becomes part of K1 (`origin.client_request_key`). It is the basis for deduplication at X1 and, combined with the action sequence, for idempotency keys at X9 ([Chapter 28](028-timeout-after-booking-retry.md)).

The emerging Idempotency-Key HTTP header field, an active Internet-Draft in the IETF HTTP APIs working group at the time of writing, describes one way to carry such a key on HTTP requests [2]. Its status as a draft means the platform should treat the header name as a convention it controls, not a standard it depends on.

```mermaid
sequenceDiagram
    autonumber
    participant REP as Representative
    participant UI as Console
    participant X1 as X1 Ingress
    participant X2 as X2 Orchestrator
    participant X3 as X3 Runtime

    REP->>UI: submit request (form instance key K)
    UI->>X1: POST request with key K
    X1->>X1: validate, admit, dedupe on K
    X1->>X2: start or find case for K
    X2-->>X1: case A
    X1-->>UI: 202 Accepted, case A, status location
    UI->>X1: subscribe to case A updates
    X2->>X3: propose remedy
    X2-->>UI: update: gathering evidence
    X3-->>X2: proposal
    X2-->>UI: update: awaiting approval
    Note over REP,UI: Representative sees progress, no reason to resubmit
    REP->>UI: (accidental) submit again
    UI->>X1: POST request with key K
    X1-->>UI: 202 Accepted, existing case A
    X2-->>UI: update: completed, booking confirmed, date unchanged
```

**Figure 8.2 Acknowledge, track, and notify.** The interaction finishes quickly; the work finishes when it finishes; a resubmission returns the same case.

### 8.3.3 Choosing an Interaction Pattern per Entry Point

Not every interaction should be asynchronous. Some requests are answerable from current state without running the workflow, and those can stay synchronous.

**Table 8.1 Interaction patterns by entry point and request type (illustrative assignment)**

| Entry point | Request type | Pattern | Acknowledgement objective | Completion delivery |
| :--- | :--- | :--- | :--- | :--- |
| Carrier event feed (S9) | Shipment events | Asynchronous, at-least-once delivery with deduplication | Event persisted | No response needed beyond acknowledgement |
| Representative console | Status of an existing case | Synchronous read from X2 status | Fast read objective | Immediate |
| Representative console | New request (change, cancel, remedy) | Acknowledge, track, notify | Short, fixed objective | Push to console; notification if console closed |
| Customer chat | Question answerable from case status or policy | Synchronous, bounded time; falls back to acknowledgement if bound exceeded | Bounded | Immediate or follow-up message |
| Customer chat | Request that may commit (rebook, refund) | Acknowledge, track, notify | Short | Chat message when complete; notification via S5 if chat closed |
| Partner API | Bulk or programmatic requests | Acknowledge with status location; callback optional | Short | Callback or polling |

Two rules govern the table:

- **A request that can lead to a commit is always asynchronous.** Its duration includes approvals and external systems the channel cannot bound.
- **A synchronous request has a time bound and a defined fallback.** If the bound is exceeded, the request converts to an acknowledged case rather than failing.

### 8.3.4 Timeouts and Retries Across Layers

**Table 8.2 Timeout alignment rules**

| Layer | Rule |
| :--- | :--- |
| Client | Timeout for acknowledgement only; never for completion. Retries reuse the request key, with backoff and a small maximum. |
| Intermediate proxies | Timeout longer than X1's acknowledgement objective plus margin, so that the server's acknowledgement is not lost in transit. |
| X1 | Acknowledgement objective well below any upstream timeout. Work beyond acknowledgement is never performed while the client waits, except for bounded synchronous reads. |
| X2 and beyond | Governed by step budgets and deadlines (Chapters [26](026-agent-loops-forty-tool-calls.md), [35](035-approval-after-offer-expired.md)), not by client timeouts. |

### 8.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Asynchronous experience is less immediate | Users see "accepted, working" before the outcome | Progress updates with meaningful states; most outcomes still arrive within seconds when the platform is healthy |
| Status and notification infrastructure | Subscriptions, callbacks, and notification routing must be built and operated | Status derived from X2 events; one notification path via S5 |
| Request keys require client changes | Every channel must generate and persist keys | Containment uses derived keys until clients are updated |
| Key retention | X1 must remember keys long enough to catch late resubmissions | Retain for at least the maximum case duration for case-creating requests; size storage accordingly |

### 8.3.6 Residual Risk

- Users can still create a *different* request about the same order (a new form instance). Subject claims ([Chapter 5](005-two-workflows-same-order.md)) route it to the owning case; the precedence policy decides what happens.
- Notifications can fail. Status remains readable, and the console shows open cases on reload.
- Asynchronous acceptance can hide overload: X1 can keep accepting while the backlog grows. Admission control ([Chapter 68](068-accept-everything-or-shed-load.md)) and honest status ("queued, expected within…") prevent acceptance from becoming a promise the platform cannot keep.

### 8.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| The channel is a voice interaction that cannot defer | Hold the line with progress prompts for a bounded period, then convert to callback or message. |
| The work is genuinely sub-second and never commits | Synchronous is fine; keep a bound and a fallback. |
| A partner requires synchronous semantics contractually | Provide a synchronous facade that waits up to a bound on the asynchronous case, returning the case reference on timeout. |

### 8.3.8 The Decision Leadership Must Make

1. **Adopt the rule** that any request that can lead to a commit is acknowledged and tracked, never held synchronously.
2. **Fund channel changes** for request keys and status subscriptions, and set acknowledgement objectives per entry point ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.12 includes an ingress acknowledgement objective).
3. **Decide the user experience** for long waits, with channel owners: what users see while a case is in progress, and when they are notified.

---

## 8.4 Engineering Execution

### 8.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | X1 deduplication on request keys (with derived-key stopgap) | Platform team |
| 2 | Disable automatic client retries for case-creating calls | Channel owners |
| 3 | K1 `origin.client_request_key`; status resource derived from X2 | Platform team |
| 4 | Console: request keys, 202 handling, subscription to updates | Console owner |
| 5 | Customer chat: bounded synchronous answers with fallback; async for commits | Chat channel owner with workflow team |
| 6 | Partner API: status locations and callbacks | Platform team |
| 7 | Timeout alignment across layers | Platform team with channel owners |

### 8.4.2 Ingress Handler

```python
from dataclasses import dataclass


@dataclass
class Accepted:
    status_code: int
    case_id: str
    status_url: str
    created: bool


def handle_case_request(req, idempotency_store, admission, orchestrator, now):
    """X1 handler for case-creating requests from interactive channels."""
    key = req.headers.get("Idempotency-Key") or derive_stopgap_key(req, now)
    scope = (req.tenant_id, req.channel, key)

    existing = idempotency_store.get(scope)
    if existing:
        if existing.request_fingerprint != fingerprint(req.body):
            # Same key, different content: a client defect, not a retry.
            return error(422, "request key reused with different content")
        return Accepted(202, existing.case_id, status_url(existing.case_id), created=False)

    decision = admission.check(req.tenant_id, req.priority, now)     # Chapter 68
    if not decision.admitted:
        return error(429, decision.reason, retry_after=decision.retry_after_s)

    # Creating the case and recording the key must be atomic, or two concurrent
    # attempts with the same key could both create cases.
    case_id = orchestrator.start_or_signal(
        tenant_id=req.tenant_id,
        subject=req.subject,                       # routes to an owning case if one exists (Chapter 5)
        origin={"channel": req.channel, "client_request_key": key},
        payload=req.body,
        idempotency_scope=scope,
        request_fingerprint=fingerprint(req.body),
    )
    return Accepted(202, case_id, status_url(case_id), created=True)


def derive_stopgap_key(req, now):
    """Containment only: merges identical requests from the same user within a short window."""
    window = int(now.timestamp() // 120)
    return f"derived:{req.user_id}:{req.subject.get('order_id')}:{req.request_type}:{window}"
```

The key property is in the comment: recording the request key and starting the case must be a single atomic operation. Durable-execution engines typically allow a caller to supply the workflow identifier when starting a workflow and refuse a duplicate start; deriving the case identifier from the request key scope achieves the atomicity without a separate store.

### 8.4.3 Status Resource

```json
{
  "case_id": "case-91b7e0",
  "state": "awaiting_approval",
  "step": "approval",
  "updated_at": "2026-03-03T09:14:22Z",
  "expected_by": "2026-03-03T09:30:00Z",
  "needs_input": null,
  "outcome": null,
  "links": { "self": "/cases/case-91b7e0", "events": "/cases/case-91b7e0/events" }
}
```

```mermaid
stateDiagram-v2
    [*] --> Accepted: X1 acknowledges
    Accepted --> Queued: admitted, waiting for capacity
    Accepted --> InProgress: admitted, started
    Queued --> InProgress
    InProgress --> NeedsInput: user or approver input required
    NeedsInput --> InProgress: input received
    InProgress --> AwaitingApproval
    AwaitingApproval --> InProgress: approved or re-proposed
    InProgress --> Completed: outcome confirmed in system of record
    InProgress --> Escalated: handed to human queue
    Escalated --> Completed
    Accepted --> Rejected: admission refused
    Completed --> [*]
    Rejected --> [*]
```

**Figure 8.3 States visible to the channel.** *Completed* means confirmed in the system of record ([Chapter 1](001-enterprise-agent-fleet-platform.md), Stage 7), not merely proposed.

### 8.4.4 Rollout and Recovery

Deduplication ships first and is safe to enable everywhere: it can only reduce cases. The console's asynchronous mode rolls out behind a per-team flag, so representatives can be trained on the new flow. If the subscription path fails, the console falls back to polling the status resource; if the status resource fails, the console shows the case reference and directs the representative to the case view, never to resubmit.

---

## 8.5 Verification

### 8.5.1 Reproducible Test

A **latency and resubmission test** in a pre-production environment:

1. Inject latency into model calls and carrier APIs so that time to proposal exceeds the client's former synchronous timeout for most requests.
2. Drive interactive requests at a fixed rate, with a scripted user that resubmits after a timeout and a second script that double-clicks.
3. Measure acknowledgement time, cases created per distinct request, request rate at X1 versus distinct intents, and final effects in test instances of S1, S2, S5, and S6.

### 8.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Acknowledgement time | Within the objective for the agreed percentile, under injected latency |
| Cases per distinct request | Exactly one |
| Effects per distinct request | Exactly one booking, credit, and notification where applicable, verified in S2, S6, and S5 |
| Request amplification | Ratio of requests at X1 to distinct intents remains near one under injected latency |
| Status availability | Every accepted request has a readable status until retention expiry |

### 8.5.3 Sign-Off Evidence

- Test results under injected latency, with system-of-record verification.
- Timeout configuration across layers, reviewed against Table 8.2.
- Channel owners' confirmation of request key generation and retry behavior.

### 8.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Acknowledgement latency by entry point | Objective breach |
| Duplicate key hits | Sudden rise indicates user confusion or a client retry defect |
| Key reused with different content | Any occurrence: client defect |
| Requests per distinct case during latency spikes | Rising ratio indicates amplification |
| Status resource errors | Objective breach |

---

## 8.6 Leadership Directive

> **Directive: accept quickly, finish durably, and never let a timeout create a second case.**
>
> **Owner:** Head of platform engineering, with each channel owner.
>
> **Deliver:**
> 1. Immediately: deduplication at X1 on request keys and no automatic client retries for case-creating calls.
> 2. Within one release cycle: acknowledgement with case reference and status for every request that can commit, with progress updates in the console and chat.
> 3. Timeout alignment across client, proxy, and platform.
>
> **Evidence to bring to review:** the latency and resubmission test results, including system-of-record verification of single effects.
>
> **Escalate immediately if:** duplicate effects are found after deduplication is enabled; any channel cannot generate request keys; or acknowledgement latency breaches its objective during a disruption.

---

## References

Retrieved 2026-12-11.

1. Fielding, R., Nottingham, M., and Reschke, J., eds. *HTTP Semantics.* RFC 9110, June 2022. Section 15.3.3, "202 Accepted." <https://www.rfc-editor.org/rfc/rfc9110>
2. Jena, J., Dalal, S., and Tishkin, D. "The Idempotency-Key HTTP Header Field." Internet-Draft draft-ietf-httpapi-idempotency-key-header-09, 21 November 2026, work in progress. <https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/>
