# Chapter 64. One Exception Fanned Out Into Two Hundred Subtasks

> **Context in brief.** The **X2 Workflow Orchestrator** in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) can split a case into child tasks, and the **X3 Agent Runtime** runs them in parallel. Parallelism shortens one case's time to resolution, but its cost lands on shared resources: token capacity, worker slots and downstream quotas. This chapter bounds fan-out per case and defines how child results are aggregated, so that one large case cannot consume the capacity that hundreds of other cases need.

---

## 64.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

Forty minutes into the carrier outage, a business customer's bulk order exception arrived: one consignment of 200 parcels, all on the affected carrier, all delayed. The delay agent's planner, following its instructions to "handle each affected parcel," created 200 child tasks, one per parcel. Each child ran the full analysis (7.7 model calls on average), and each concluded that its parcel needed rebooking with the alternate carrier. Within about two minutes, the 200 children had consumed close to twice the platform's per-minute input-token limit and submitted 210 booking attempts against a quota of 60 per minute. P1 cases from other customers were throttled at the gateway and rejected by the booking quota during those minutes. Three of the children failed after partial work; the parent case reported "completed with errors," and nobody could say which parcels had been rebooked.

| Item | Detail |
| :--- | :--- |
| Symptom | A single exception spawned unbounded parallel work. |
| Expected behavior | Fan-out is bounded per case; shared analysis is done once; child results aggregate under defined semantics; partial failure is explicit. |
| Observed behavior | 200 parallel children, each repeating the same analysis; no per-case cap; aggregation undefined. |
| Business exposure | Other customers' urgent cases starved; quota wasted; uncertain state for a key business customer. |
| Urgency | High during surges. |
| Accountable decision-maker | Head of platform engineering, with the delay-agent product owner. |
| Recommended first action | Cap in-flight children per case; analyze shared facts once at the parent. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X2 Workflow Orchestrator; X3 Agent Runtime; X6; X9; S2. |

---

## 64.2 Diagnosis

### 64.2.1 What 200 Children Cost

*Calculated expectation, illustrative, using assumptions A5, A6, A7, A8 and A9, with the additional assumption of a 200-parcel consignment.*

| Resource | Demand from 200 independent children | Platform capacity | Share consumed |
| :--- | :--- | :--- | :--- |
| Model calls | 200 × 7.7 = 1,540 | Not limited directly | Not applicable |
| Input tokens | 1,540 × 6,000 = 9.24 million | 5 million per minute (A7) | About 1.85 minutes of all capacity |
| Output tokens | 1,540 × 400 = 616,000 | 400,000 per minute (A7) | About 1.54 minutes of all capacity |
| Booking attempts | 200 × 1.05 = 210 | 60 per minute (A9) | 3.5 minutes of all quota |
| Worker slots | 200 concurrent | 400 (A11) | Half the pool |

During the surge, the platform receives 24 P1 cases per minute ([Chapter 60](060-forecast-outage-exceptions.md)). For the minutes in which one consignment holds the token budget and the booking quota, those P1 cases wait or fail.

### 64.2.2 Most of the Work Was the Same Work

The 200 parcels shared one consignment, one carrier, one delay cause and one customer. The analysis that decided "rebook with the alternate carrier" was the same for each. Only the booking action and its result were per parcel. The planner multiplied the analysis because it was told to "handle each parcel," and nothing in the platform asked whether children were doing distinct work.

| Work | Shared across parcels? | Where it belongs |
| :--- | :--- | :--- |
| Identify cause and carrier status | Yes | Parent |
| Check customer contract and remedy policy | Yes | Parent |
| Decide remedy (rebook, refund, wait) | Usually yes | Parent, with per-parcel exceptions |
| Book with alternate carrier | No | Child per parcel, or batch API |
| Notify customer | Usually one consolidated message | Parent |

### 64.2.3 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No fan-out cap** | Planner may create any number of children in flight. | X2 child counts per parent. | X2. |
| **Per-item instructions** | Planner splits by item by default. | Bundle prompt; plan traces. | F3; F5. |
| **No shared-analysis step** | Each child re-derives the same decision. | Duplicate model calls with near-identical inputs. | F5. |
| **Aggregation undefined** | Partial failures leave unclear parent state. | Parent status semantics. | X2 workflow definition. |
| **No per-case share of quota** | One case can take all booking quota. | X9 quota allocation. | X9. |

### 64.2.4 Evidence Query

```sql
-- Parents with large fan-out and their share of tokens and bookings in the incident window
SELECT p.case_id,
       count(c.case_id) AS children,
       max(c_inflight.max_concurrent) AS max_concurrent,
       sum(m.input_tokens) AS input_tokens,
       count(b.call_id) AS booking_attempts
FROM x2_cases p
JOIN x2_cases c ON c.parent_id = p.case_id
LEFT JOIN x2_child_concurrency c_inflight ON c_inflight.parent_id = p.case_id
LEFT JOIN x6_model_calls m ON m.case_id = c.case_id
LEFT JOIN x9_tool_calls b ON b.case_id = c.case_id AND b.tool = 'book_alternate_carrier'
WHERE p.created_at BETWEEN :start AND :end
GROUP BY p.case_id
HAVING count(c.case_id) > 10
ORDER BY input_tokens DESC;
```

### 64.2.5 Why Parallelism Looked Right

From the point of view of one case, maximum parallelism is optimal: 200 children in parallel finish in the time of one, and the business customer gets an answer in minutes. The planner was optimizing exactly what it was asked to optimize. The cost is invisible to the case because it falls on shared resources that other cases need at the same moment. At baseline, with spare capacity, the trade is often harmless. During a surge, every resource the children consume is one that a P1 case from another customer is waiting for.

This is a general pattern in shared platforms: local optimization of latency by one tenant or one case degrades global throughput and fairness. The remedy is not to forbid parallelism but to price it, by giving each case a share proportionate to its priority and letting it use that share as it wishes.

---

## 64.3 Prescriptive Solution

### 64.3.1 Immediate Containment

1. Set a per-case cap on in-flight children (for example, 10) in X2.
2. Cap any single case's share of booking quota per minute in X9.
3. Reconcile the consignment's 200 parcels against S2 bookings to establish true state.

### 64.3.2 Durable Fix: Bounded Fan-Out With Defined Aggregation

**1. Analyze once, act many.** The parent case performs shared analysis once and produces a plan: the remedy for the group, the list of items, and per-item exceptions. Children perform only per-item actions.

**2. Bound fan-out.** Two limits per case: maximum children in total (above which the case is routed to a bulk path or to a human) and maximum children in flight. Limits are set in the F3 bundle and enforced by X2.

**3. Prefer batch operations.** Where the downstream system offers a batch API (book many parcels in one request), use it, within quota.

**4. Give each case a share, not the whole pool.** A single case may use at most a set share of shared rate-limited resources per minute: booking quota, token budget. The share depends on priority.

**5. Define aggregation semantics before fan-out.** The parent declares how child outcomes combine.

| Semantics | Parent outcome | When to use |
| :--- | :--- | :--- |
| All-or-nothing | Succeeds only if every child succeeds; compensates successes otherwise ([Chapter 33](033-rebooking-succeeded-refund-failed.md)) | Items that must move together |
| Best effort with explicit residue | Succeeds for completed items; lists failed items for retry or human | Independent items, like parcels |
| Quorum | Succeeds when a defined fraction succeeds | Rare in this domain |

**6. Children are idempotent and individually recorded.** Each child has an idempotency key ([Chapter 28](028-timeout-after-booking-retry.md)) and a decision record ([Chapter 56](056-auditors-ask-why-refund.md)), so retries do not double-book and the parent can say exactly which items are done.

```mermaid
flowchart TD
    E["Bulk exception<br/>200 parcels"] --> P["Parent: shared analysis once<br/>(7.7 model calls)"]
    P --> PL["Plan: rebook all,<br/>3 per-item exceptions"]
    PL --> F{"Children in flight<br/>below cap of 10?"}
    F -->|Yes| C["Child: book parcel<br/>(idempotent)"]
    F -->|No| W["Wait for a child to finish"]
    C --> Q{"Case's booking share<br/>available this minute?"}
    Q -->|Yes| B["S2 booking via X9"]
    Q -->|No| H["Hold until next minute"]
    B --> AG["Aggregate: best effort<br/>with explicit residue"]
    AG --> N["One consolidated<br/>customer notification"]
```

**Figure 64.1 Bounded fan-out with shared analysis.** The analysis runs once; actions run within per-case caps.

### 64.3.3 The Same Consignment Under the New Design

*Calculated expectation, illustrative, using assumptions A5, A6, A8 and A9, with additional assumptions of a per-case booking share of 10 per minute for a P2 business consignment, and one per-item booking call per parcel.*

| Quantity | Before | After |
| :--- | :--- | :--- |
| Model calls | 1,540 | 7.7 (parent) plus small per-item checks |
| Input tokens | 9.24 million | About 46,000 plus per-item checks |
| Booking attempts per minute from this case | 210 in about two minutes | At most 10 |
| Time to complete bookings | About 3.5 minutes, displacing others | About 21 minutes (210 attempts ÷ 10 per minute) |
| P1 cases displaced | Several minutes' worth | None |
| Parent state after partial failure | "Completed with errors" | List of booked and failed parcels |

The consignment takes longer, about 21 minutes instead of a few, which is well within a P2 deadline of 24 hours. Everyone else is unaffected.

### 64.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Shared analysis | Per-item differences may be missed | Plan lists per-item exceptions; children check item facts cheaply |
| Fan-out caps | Large cases slower | Caps by priority; bulk path for very large groups |
| Per-case quota share | Large P1 groups slower | Higher share for P1; operations override |
| Best-effort semantics | Residue to manage | Residue handled as follow-up cases |

### 64.3.5 Residual Risk

- Very large groups (thousands of items) need a dedicated bulk path and probably a human coordinator.
- Per-item exceptions found late (a parcel already delivered) need child-level checks before action ([Chapter 34](034-acted-on-changed-order.md)).
- A planner may still produce unnecessary children; the cap limits the damage, evaluation catches the pattern ([Chapter 43](043-steps-pass-case-fails.md)).

### 64.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Items truly independent with different facts | More per-item analysis, still capped in flight. |
| Downstream batch API available | One batch call per quota window, not per-item calls. |
| Contract requires all-or-nothing delivery | All-or-nothing semantics with compensation. |

### 64.3.7 The Decision Leadership Must Make

1. **No case may fan out without a cap**, and no case may take all of a shared quota.
2. **Approve aggregation semantics per case type**, especially for business customers with consignments.
3. **Fund a bulk path** for consignments above the cap.

### 64.3.8 Choosing the Caps

*Calculated expectation, illustrative, with an additional assumption that a booking child takes about 20 seconds from start to result.* The in-flight cap and the quota share interact through Little's law ([Chapter 62](062-workers-idle-cases-not-moving.md)): children in flight equal child start rate times child duration. With a share of 10 bookings per minute and 20 seconds per child, the case needs about 10 × 20 ÷ 60 ≈ 3.3 children in flight to use its full share. An in-flight cap of 10 leaves headroom for slower responses without letting the case exceed its share, which the quota counter enforces separately. Setting the in-flight cap far above what the share can use adds nothing but slot occupancy; setting it below 3.3 would make the cap, rather than the share, the binding limit. Caps are therefore derived from shares and measured child durations, and revisited when either changes.

---

## 64.4 Engineering Execution

### 64.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | X2 per-case child caps (total and in flight) | Orchestrator team |
| 2 | X9 per-case quota share | Tool gateway team |
| 3 | Parent shared-analysis pattern in the delay bundle | Delay-agent team |
| 4 | Aggregation semantics in workflow definitions | Orchestrator team; product owner |
| 5 | Bulk path for large consignments | Platform team; operations |
| 6 | Fan-out load test | Platform team |

### 64.4.2 Fan-Out Policy

```yaml
fan_out:
  delay_bulk_consignment:
    analysis: parent_once
    max_children_total: 500
    above_total: route_to_bulk_path
    max_children_in_flight:
      P1: 25
      P2: 10
      P3: 5
    quota_share_per_min:
      book_alternate_carrier: {P1: 20, P2: 10, P3: 5}
      model_input_tokens: {P1: 400000, P2: 150000, P3: 75000}
    aggregation: best_effort_with_residue
    residue_action: create_followup_case
    notification: consolidated
```

### 64.4.3 Aggregation Code

```python
"""X2: aggregate child outcomes with best-effort-with-residue semantics."""


def aggregate(parent_id, children):
    booked = [c["item_id"] for c in children if c["status"] == "succeeded"]
    failed = [c for c in children if c["status"] == "failed"]
    pending = [c["item_id"] for c in children if c["status"] in ("queued", "running")]
    if pending:
        return {"parent": parent_id, "state": "in_progress", "booked": len(booked), "pending": len(pending)}
    return {
        "parent": parent_id,
        "state": "completed" if not failed else "completed_with_residue",
        "booked_items": booked,
        "residue": [{"item_id": c["item_id"], "reason": c.get("error_code")} for c in failed],
    }
```

Every child carries an idempotency key `parent_id:item_id:action`, so re-running a failed child cannot double-book.

### 64.4.4 Quota Share Enforcement

```mermaid
sequenceDiagram
    autonumber
    participant CH as Child task
    participant X9 as X9 Gateway
    participant QS as Per-case share counter
    participant GQ as Global quota (Ch 69)
    participant S2 as Alternate carrier
    CH->>X9: book parcel (case, priority)
    X9->>QS: case share available this minute?
    QS-->>X9: yes (7 of 10 used)
    X9->>GQ: global token for priority
    GQ-->>X9: granted
    X9->>S2: booking request
    S2-->>X9: booked
    X9-->>CH: result
```

**Figure 64.2 Two levels of limit.** The per-case share stops one case dominating; the global quota allocator ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)) divides the carrier's limit across priorities.

### 64.4.5 Runbook: Large Fan-Out Detected

1. Alert: a case exceeds the in-flight cap attempts or the total cap.
2. Confirm the case is routed to the bulk path if above the total cap.
3. Check whether the plan duplicated analysis; if so, report to the bundle owner.
4. Watch the case's quota share use and the global P1 booking success rate.
5. When complete, confirm the residue list and the consolidated notification.

---

## 64.5 Verification

### 64.5.1 Reproducible Test

1. During a surge load test ([Chapter 61](061-will-platform-survive-surge.md)), inject five bulk consignments of 200 parcels each.
2. Measure in-flight children per case, tokens and booking attempts per case per minute, and P1 booking success and deadline attainment for other cases.
3. Fail 3% of children; confirm aggregation reports exact residue and no double booking on retry.

### 64.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| In-flight children per case | Never above cap |
| Per-case share of booking quota and tokens | Never above configured share |
| P1 outcomes for other cases during bulk injection | Within objective, unchanged from test without bulk |
| Aggregated parent state | Exact list of completed and failed items |
| Double bookings on retry | Zero |

### 64.5.3 Sign-Off Evidence

- Fan-out load test results.
- Aggregation and retry test results.
- Fan-out policy per case type.

### 64.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Cases reaching fan-out caps | Daily report; spikes reviewed |
| Duplicate analysis detection (near-identical model inputs within a parent) | Above threshold |
| Parent cases with residue | Residue follow-up within objective |

### 64.5.5 What the Test Does Not Prove

The test shows that caps hold and other customers are protected for the consignment sizes injected. It does not show that a planner will always identify shared facts correctly. A plan that treats genuinely different parcels as the same (for example, some already delivered) would make the wrong decision for those items efficiently. Child-level fact checks before action, and evaluation of plans on bulk cases ([Chapter 43](043-steps-pass-case-fails.md)), cover that risk.

---

## 64.6 Leadership Directive

> **Directive: no single case can consume shared capacity; fan-out is bounded, shared work is done once, and partial outcomes are explicit.**
>
> **Owner:** Head of platform engineering, with the delay-agent product owner.
>
> **Deliver:** child caps and per-case quota shares now; shared-analysis pattern, aggregation semantics and bulk path within one quarter.
>
> **Evidence to bring to review:** fan-out load test results, P1 outcomes with bulk injection, and residue handling times.
>
> **Escalate immediately if:** a case exceeds caps; P1 outcomes degrade during bulk processing; or parent state cannot be reconciled with downstream systems.
