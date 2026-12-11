# Chapter 35. The Approval Arrived After the Offer Expired

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X10 Human Review and Approval Service** collects human decisions under the **K8 Approval Contract**, and the **X2 Workflow Orchestrator** waits durably for them. Many things that humans approve have a shelf life: a carrier rate quote, a delivery slot, a stock reservation. This chapter addresses an approval that was granted for something that no longer existed. It binds every approval to the validity window of what was approved, orders the approval queue by the earliest of case deadline and offer expiry, and defines re-quote and re-approval paths that complete within the case deadline.

---

## 35.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

During the carrier outage, the agent requested quotes from the alternate carrier (S2) for rebooking, chose the best option, and sent remedies above the cost limit to human approval. Each quote was valid for 15 minutes. As the approval queue grew, approvers worked through requests in arrival order, and by mid-afternoon most requests were older than 15 minutes when an approver opened them. Approvers approved them; the workflow tried to book with the expired quote identifiers; the carrier rejected the bookings. The workflow then requested a new quote, which was usually higher, and, because the new quote exceeded the approved amount, sent the case back to the end of the approval queue.

Some cases went through this loop three or four times. P1 cases missed their two-hour deadline while their approvals expired in the queue.

| Item | Detail |
| :--- | :--- |
| Symptom | Approvals were granted for quotes that had already expired; re-quotes went back to the end of the queue; P1 deadlines were missed. |
| Expected behavior | Approvals are bound to the validity window of what is approved; expired requests are refreshed before an approver sees them; the queue is ordered by urgency; re-approval is fast-tracked. |
| Observed behavior | Approval requests carried no expiry; FIFO queue; re-approval re-entered at the back. |
| Business exposure | Wasted reviewer time; missed deadlines; higher costs from re-quotes; customer harm on the highest-priority cases. |
| Urgency | High, especially during surges. |
| Accountable decision-maker | Order exception workflow owner, with the head of customer operations for reviewer staffing. |
| Recommended first action | Hide expired requests from approvers, refresh quotes automatically before presenting, and order the queue by deadline. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X10 Human Review and Approval Service; X2 Workflow Orchestrator; K8 Approval Contract; S2 Carrier APIs. |

### 35.1.1 Why the Surge Made Expiry Inevitable

> **Calculated expectation, illustrative, using assumptions A3 and A10 ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.10).** During the outage, 120 cases arrive per minute and 10% need approval: 12 approval requests per minute. Twenty reviewers each handle a request in 3 minutes, giving a capacity of 20 ÷ 3 ≈ 6.67 per minute. The queue grows by about 5.33 requests per minute. Under first-in, first-out ordering, a request arriving *t* minutes into the surge waits about (5.33 × *t*) ÷ 6.67 ≈ 0.8 × *t* minutes. A 15-minute quote validity is exceeded for requests arriving after about 19 minutes. After that point, nearly every approval in arrival order is for an expired quote. This is not a reviewer performance problem; it is arithmetic.

---

## 35.2 Diagnosis

### 35.2.1 What an Approval Actually Approves

An approval is a human decision about a specific proposal: these parameters, this cost, this carrier, for this case, now. If any of these change, the approval does not transfer. The incident's approval contract recorded the approver, the case and a free-text summary, but not the validity window of the quote or a digest of the parameters, so the workflow could not tell that the approval referred to something that no longer existed.

| Element of a proposal | May expire or change because | Effect if ignored |
| :--- | :--- | :--- |
| Carrier rate quote | Carrier sets a validity period | Booking rejected or re-priced |
| Delivery slot | Slots fill | Booking for a slot no longer available |
| Stock reservation for reship | Reservation timeout | Reship from stock that has gone |
| Policy clause | Policy updated ([Chapter 10](010-policy-retired-last-quarter.md)) | Approval of a remedy policy no longer allows |
| Order facts | Customer or internal change ([Chapter 34](034-acted-on-changed-order.md)) | Approval of a stale remedy |

### 35.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Approvals not bound to validity** | Contract lacked expiry, so expired approvals looked valid. | K8 schema lacks `valid_until`. | K8 contract. |
| **FIFO queue under overload** | Arrival order caused systematic expiry. | Queue wait exceeds validity for most requests. | X10 queue metrics. |
| **No refresh before presentation** | Expired proposals shown to approvers. | Approvers opening requests past expiry. | X10 audit log. |
| **Re-approval at back of queue** | Refreshed proposals lost their place. | Re-submitted requests' queue position. | X10 queue history. |
| **Approval threshold too low for surge** | Too many cases required approval. | Share of cases needing approval vs. capacity. | F2 policy; X10 metrics. |

### 35.2.3 Evidence Query

```sql
-- Approvals granted after the proposal's validity expired
SELECT date_trunc('hour', a.decided_at) AS hour,
       count(*) AS approvals,
       sum(CASE WHEN a.decided_at > q.valid_until THEN 1 ELSE 0 END) AS approved_after_expiry,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY extract(epoch FROM a.decided_at - a.requested_at) / 60) AS median_wait_min
FROM x10_approvals a
JOIN s2_quotes q ON q.quote_id = a.proposal ->> 'quote_id'
WHERE a.requested_at BETWEEN :surge_start AND :surge_end + interval '4 hours'
GROUP BY 1
ORDER BY 1;
```

```mermaid
sequenceDiagram
    autonumber
    participant AG as Agent
    participant S2 as Carrier
    participant X10 as Approval queue (FIFO)
    participant AP as Approver

    AG->>S2: request quote
    S2-->>AG: quote, valid 15 min
    AG->>X10: approval request (no expiry recorded)
    Note over X10: waits 40 minutes in queue
    AP->>X10: open and approve
    X10-->>AG: approved
    AG->>S2: book with quote
    S2-->>AG: rejected, quote expired
    AG->>S2: new quote (higher)
    AG->>X10: new approval request (back of queue)
```

**Figure 35.1 Reconstruction.** Each cycle consumed reviewer time and moved the case further from its deadline.

---

## 35.3 Prescriptive Solution

### 35.3.1 Immediate Containment

1. Do not present expired proposals to approvers. Refresh the quote automatically first.
2. Order the queue by the earliest of the case deadline and the proposal's expiry.
3. Re-approval of a refreshed proposal keeps the original request's queue position.
4. During the surge, apply the pre-approved degradation of the approval threshold if policy allows ([Chapter 72](072-approval-queue-eight-hundred.md)).

### 35.3.2 Durable Fix: Approvals Bound to Validity, Queues Ordered by Urgency

**1. The approval contract carries validity.** K8 includes the proposal's parameter digest ([Chapter 3](003-credit-nobody-authorized.md)), `valid_from`, `valid_until`, and the source of the validity (quote, slot, reservation). An approval is usable only within the window and only for those parameters.

**2. Expiry is checked at commit.** X9 checks, before committing an action, that the approval is for the exact parameters and that the current time is before `valid_until`. Expired approvals cannot commit.

**3. Proposals are refreshed before presentation.** When an approver opens a request, X10 checks expiry. If the proposal has expired or will expire within the approver's expected handling time, X10 asks the workflow to refresh it first (new quote), and presents the refreshed proposal.

**4. Tolerance bands avoid needless re-approval.** If a refreshed quote is within an approved tolerance of the original (for example, within 5% and still under the authority limit), the approval stands for the refreshed proposal. Policy (F2) defines tolerances per action type.

**5. The queue orders by urgency.** The approval queue is ordered by the earliest of case deadline and proposal expiry, with priority as a tie-breaker. Under overload, P1 cases are served first, and P3 cases may wait, within their 72-hour deadline (assumption A4).

**6. Request validity windows that fit the process.** Where the provider allows it, request longer validity or a hold for quotes that will go to approval. Where it does not, measure approval wait times and decide whether the approval step is feasible for that action at all during surges.

```mermaid
flowchart TD
    PROP["Agent proposal with<br/>quote and valid_until"] --> K8["K8 request:<br/>params digest, valid_until,<br/>case deadline, priority"]
    K8 --> Q["Queue ordered by<br/>min(case deadline, valid_until)"]
    Q --> OPEN["Approver opens request"]
    OPEN --> EXP{"Expired, or expires within<br/>expected handling time?"}
    EXP -- "yes" --> REF["Refresh quote"]
    REF --> TOL{"Within tolerance<br/>of original?"}
    TOL -- "yes" --> SHOW["Present refreshed proposal<br/>(same queue position)"]
    TOL -- "no" --> NEWREQ["New proposal, same position,<br/>flagged as re-quote"]
    NEWREQ --> SHOW
    EXP -- "no" --> SHOW
    SHOW --> DEC["Approver decides"]
    DEC --> COMMIT{"At commit: params match<br/>and before valid_until?"}
    COMMIT -- "yes" --> ACT["Book"]
    COMMIT -- "no" --> REF
```

**Figure 35.2 Validity-aware approval flow.** Expired proposals never reach an approver, and refreshed proposals keep their place.

### 35.3.3 What Changes in the Surge

> **Calculated expectation, illustrative, using assumptions A3, A4 and A10.** With deadline ordering, P1 requests (20% of 12 per minute, so 2.4 per minute) are served first. Capacity is about 6.67 per minute, so P1 demand uses about 36% of reviewer capacity, and P1 requests wait only for the P1 requests ahead of them. Their waits stay short, so 15-minute quotes rarely expire for P1 cases. P2 and P3 requests absorb the backlog. Their quotes will expire, but refresh-before-presentation means approvers see current quotes. The quote refreshes add load on the carrier's quote API, which must be included in the carrier quota plan ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)).

| Ordering | P1 wait during surge | Expired proposals seen by approvers | Reviewer time wasted |
| :--- | :--- | :--- | :--- |
| FIFO, no refresh | Grows with backlog (0.8 × minutes into surge) | Most after about 19 minutes | High |
| Deadline ordering, no refresh | Short | Many for P2 and P3 | Moderate |
| Deadline ordering, refresh before presentation | Short | None | Low |

### 35.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Refresh calls | More quote requests to the carrier | Refresh only when expired or about to expire; include in quota plan |
| Tolerance bands | Approvers approve a range, not an exact price | Bands are small and set by policy; recorded in K8 |
| Deadline ordering starves low priority | P3 cases may wait hours | Within their deadline; monitor deadline adherence by priority |
| More complex approval service | Expiry tracking and refresh integration | Platform-level capability reused by all workflows |

### 35.3.5 Residual Risk

- Quotes that expire faster than any reasonable approval time make approval infeasible; those actions need pre-approved policies instead.
- Refreshed quotes can be unavailable (carrier out of capacity), sending the case to an alternative remedy.
- Tolerance bands, if set too wide, weaken the approval's meaning.

### 35.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Approved items do not expire | Validity binding still applies to parameters; expiry handling not needed. |
| Approval wait routinely exceeds validity even with ordering | Move the decision to pre-approved policy within limits, with sampled review ([Chapter 44](044-reviewers-approve-without-reading.md)). |
| Provider offers holds | Place a hold before approval; release on rejection. |

### 35.3.7 The Decision Leadership Must Make

1. **Approve tolerance bands** for refreshed proposals per action type.
2. **Approve deadline-based queue ordering**, accepting longer waits for low-priority cases.
3. **Decide which approvals become pre-approved policies during surges**, with limits and sampling.

---

## 35.4 Engineering Execution

### 35.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Hide expired requests; refresh before presentation | Platform team (X10) |
| 2 | Deadline-and-expiry ordering | Platform team (X10) |
| 3 | K8 validity fields and parameter digest | Platform team |
| 4 | Commit-time validity check in X9 | Platform team |
| 5 | Tolerance bands in F2 policy | Policy owner |
| 6 | Quote hold or longer validity with carrier | Carrier integration team |
| 7 | Approval wait vs validity dashboard | Platform team (F5) |

### 35.4.2 Approval Contract Excerpt

```json
{
  "approval_request_id": "apr-…",
  "case_id": "case-…",
  "priority": "P1",
  "case_deadline": "2026-12-11T15:40:00Z",
  "proposal": {
    "action": "carrier.book_shipment",
    "params_digest": "sha256:…",
    "quote_id": "q-…",
    "amount_minor": 1840,
    "currency": "EUR"
  },
  "valid_from": "2026-12-11T14:02:00Z",
  "valid_until": "2026-12-11T14:17:00Z",
  "validity_source": "carrier_quote",
  "tolerance": {"amount_pct": 5, "must_remain_under_authority_limit": true},
  "queue_key": "2026-12-11T14:17:00Z"
}
```

`queue_key` is the earlier of `case_deadline` and `valid_until` when the request is created; after a refresh, it is recomputed but the request keeps its original arrival time as a tie-breaker, so a refreshed request does not lose its place.

### 35.4.3 Presentation and Commit Checks

```python
"""Validity checks at presentation and commit (X10 and X9)."""
from datetime import timedelta


def prepare_for_approver(req, now, expected_handling, refresh, within_tolerance):
    if now + expected_handling < req["valid_until"]:
        return req
    fresh = refresh(req["case_id"], req["proposal"])
    if fresh is None:
        return {"status": "no_longer_available", "case_id": req["case_id"]}
    if within_tolerance(req["proposal"], fresh["proposal"], req["tolerance"]):
        fresh["approval_scope"] = "original_with_tolerance"
    else:
        fresh["approval_scope"] = "new_proposal"
    fresh["arrival_time"] = req["arrival_time"]          # keep queue position
    fresh["queue_key"] = min(req["case_deadline"], fresh["valid_until"])
    return fresh


def can_commit(approval, action_params_digest, now):
    if approval["params_digest"] != action_params_digest:
        return False, "parameters differ from approved proposal"
    if now >= approval["valid_until"]:
        return False, "approval expired with its proposal"
    return True, None
```

### 35.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Expected handling time | From X10 metrics per request type (median plus margin) |
| Commit without valid approval | Refused by X9 |
| Queue ordering | `queue_key`, then priority, then arrival time |
| Surge degradation | Pre-approved threshold changes from [Chapter 72](072-approval-queue-eight-hundred.md), activated by incident commander |

Recovery after the incident: cases that missed deadlines are reviewed for remedy adjustments (for example, additional goodwill for P1 customers), and the approval wait dashboard becomes part of surge monitoring.

### 35.4.5 Runbook: Approval Waits Approaching Validity

| Step | Action |
| :--- | :--- |
| 1 | Check the approval wait versus validity dashboard by priority; confirm P1 waits are short |
| 2 | Compare arrival rate with reviewer capacity; if utilization is above 1, the backlog will grow until arrivals fall ([Chapter 72](072-approval-queue-eight-hundred.md)) |
| 3 | Notify customer operations to add reviewers from the surge roster if one exists |
| 4 | With incident commander approval, activate pre-approved threshold changes for P3, then P2 |
| 5 | Watch the refresh rate against the carrier quota; if refreshes crowd out bookings, lengthen the expected handling margin or request quote holds |
| 6 | After the surge, review cases that missed deadlines and adjust remedies where policy allows |


---

## 35.5 Verification

### 35.5.1 Reproducible Test

1. **Expiry at presentation:** create a request whose quote expires before an approver opens it; the approver sees a refreshed quote, never the expired one.
2. **Tolerance:** refresh within tolerance keeps the approval scope; outside tolerance flags a new proposal at the same queue position.
3. **Commit check:** an approval used after `valid_until`, or with different parameters, is refused at X9.
4. **Surge simulation:** replay the surge arrival pattern (assumptions A3, A4, A10) through the queue with deadline ordering and refresh; measure P1 deadline adherence and expired proposals presented.

```mermaid
flowchart LR
    SIM["Surge arrivals:<br/>12 approvals/min,<br/>capacity 6.67/min"] --> ORD["Deadline + expiry ordering<br/>with refresh"]
    ORD --> M1["P1 deadline adherence"]
    ORD --> M2["Expired proposals<br/>shown to approvers"]
    ORD --> M3["Refresh calls<br/>vs carrier quota"]
```

**Figure 35.3 Surge simulation measures.**

### 35.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Expired proposals presented to approvers | Zero |
| Commits with expired or mismatched approvals | Zero |
| Refreshed requests losing queue position | Zero |
| P1 approvals completed within deadline in surge simulation | At or above target |
| Refresh calls within carrier quota plan | Yes |

### 35.5.3 Sign-Off Evidence

- Test results for presentation, tolerance and commit checks.
- Surge simulation report.
- Carrier agreement on quote validity or holds, if obtained.

### 35.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Approval wait vs proposal validity by priority | Median wait approaching validity |
| Refresh rate | Rising (queue backing up) |
| Proposals no longer available after refresh | Rising (carrier capacity) |
| P1 approvals near deadline | Any within warning margin |

---

## 35.6 Leadership Directive

> **Directive: an approval is valid only for what was approved and only while it remains available. Order approvals by urgency and never show an approver something that has expired.**
>
> **Owner:** Order exception workflow owner, with the head of customer operations.
>
> **Deliver:** refresh-before-presentation and deadline ordering now; validity-bound approval contracts, commit checks, tolerance bands and carrier quote holds within one release cycle.
>
> **Evidence to bring to review:** surge simulation results, expired-presentation count, and P1 approval deadline adherence.
>
> **Escalate immediately if:** approval waits exceed proposal validity for P1 cases; approvers see expired proposals; or refresh load threatens the carrier quota.
