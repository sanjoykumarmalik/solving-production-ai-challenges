# Chapter 36. Agents Handing Off Lose the Customer's Context

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), a case can pass between agents, each with its own harness, running in the **X3 Agent Runtime**. The **K1 Case Contract** defines the case record they share. This chapter addresses handoffs in which the receiving agent works from an incomplete or paraphrased picture of what the previous agent decided, and contradicts it. It replaces free-text handoffs with a typed handoff contract that references recorded decisions, adds completeness checks at the boundary, and evaluates multi-agent flows end to end for contradictions.

---

## 36.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The order exception workflow used two agents in sequence for P1 cases ([Chapter 4](004-one-agent-or-many.md) discusses when multiple agents are justified): a carrier agent that investigated the delay and chose the remedy, and a communication agent that wrote to the customer. The carrier agent passed a short natural-language summary to the communication agent: "Parcel delayed by carrier. Rebooked with alternate carrier. Customer eligible for compensation."

The communication agent, reading "eligible for compensation," told customers they would receive a refund of their shipping charge. In many cases the carrier agent had decided on a goodwill credit for a future order, not a refund. In others, the rebooking had been for a different delivery window than the communication agent assumed, so the customer was told the wrong date. Customer service received calls asking where the promised refund was.

| Item | Detail |
| :--- | :--- |
| Symptom | The second agent's message contradicted the first agent's decision. |
| Expected behavior | The receiving agent works from the recorded decision and facts, through a typed handoff that is checked for completeness; contradictions are detected before anything reaches the customer. |
| Observed behavior | Free-text summary as the only handoff; no check of the message against the decision. |
| Business exposure | Wrong promises to customers; complaints; remedy costs when promises are honored. |
| Urgency | High. |
| Accountable decision-maker | Order exception workflow owner. |
| Recommended first action | Make the communication agent read the remedy decision record (K3) directly, and add a consistency check of the message against it before sending. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X3 Agent Runtime; K1 Case Contract; K3 Decision Record; X4 Agent Harness; S5 Notification Service. |

---

## 36.2 Diagnosis

### 36.2.1 Summaries Lose Exactly What Matters

A natural-language summary compresses. What it drops, or blurs, depends on what its writer thought mattered. In the incident, "eligible for compensation" blurred the distinction between a refund and a credit, and "rebooked" dropped the new delivery window. The receiving agent filled the gaps with plausible defaults.

This failure mode is common enough to appear in research. A study of multi-agent LLM system failures groups observed failures into three categories: "system design issues," "inter-agent misalignment," and "task verification" [1]. Lost or distorted information between agents falls into the second category, and its prevention is a design matter: what crosses the boundary, in what form, and how it is checked.

### 36.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Free-text handoff** | Only a summary crossed the boundary. | Communication agent context contains no decision record. | X4 context recipe; K6 traces. |
| **Ambiguous vocabulary** | "Compensation" covered several remedy types. | Summary wording vs. decision remedy type. | F6; traces. |
| **Receiving agent lacks access** | The communication harness cannot read K3. | Harness tool and context configuration. | X4 bundle. |
| **No consistency check** | Nothing compared the message with the decision. | No validation step before S5. | Workflow definition. |
| **Evaluation per agent only** | Each agent passed its own evaluation; the pair was never evaluated together. | Evaluation sets are per harness. | F4. |

### 36.2.3 Evidence Query

```sql
-- Messages whose stated remedy differs from the recorded decision
SELECT n.case_id,
       d.remedy_type AS decided,
       n.extracted_remedy_type AS stated,
       d.delivery_window_start AS decided_window,
       n.extracted_delivery_date AS stated_date
FROM s5_notifications n
JOIN f6_decisions d ON d.case_id = n.case_id AND d.step = 'decide-remedy'
WHERE n.sent_at >= now() - interval '30 days'
  AND (n.extracted_remedy_type <> d.remedy_type
       OR n.extracted_delivery_date <> d.delivery_window_start::date);
```

`extracted_remedy_type` and `extracted_delivery_date` come from a structured extraction run on sent messages (Section 36.4.3), which is also the basis for the consistency check.

```mermaid
sequenceDiagram
    autonumber
    participant CA as Carrier agent
    participant F6 as F6 Ledger
    participant CM as Communication agent
    participant S5 as Notification

    CA->>F6: decision: goodwill credit 10.00, rebooked window Thu 9-12
    CA->>CM: summary "rebooked, eligible for compensation"
    CM->>CM: infers refund, infers tomorrow
    CM->>S5: "refund of your shipping charge, delivery tomorrow"
    Note over F6,S5: message contradicts recorded decision
```

**Figure 36.1 Reconstruction.** The decision was recorded correctly; the handoff did not carry it.

### 36.2.4 Kinds of Handoff Failure

Handoff failures take a few recurring forms. Naming them helps reviewers classify incidents and helps designers check a new boundary.

| Failure | Description | Example in this workflow | Prevented by |
| :--- | :--- | :--- | :--- |
| **Omission** | A needed fact does not cross the boundary | New delivery window not passed | Required fields in schema |
| **Blurring** | A precise fact becomes vague | "Compensation" for "goodwill credit of 10.00" | Enumerated types, amounts as numbers |
| **Staleness** | The handoff carries a fact that has since changed | Rebooking cancelled after handoff | References to records, loaded at use time |
| **Invention** | The receiver fills a gap with a plausible guess | "Refund" inferred from "compensation" | Completeness check; instructions forbid inference on governed fields |
| **Status confusion** | Pending actions described as done | "Your refund has been issued" while capture is retrying | Completed and pending lists; consistency check |
| **Authority confusion** | Receiver treats sender's prose as a decision | Summary overrides the decision record | Notes labeled non-authoritative |

Staleness deserves attention in long-running cases. A handoff made at 10:00 may be consumed at 10:40 after a wait. Because the typed handoff carries references rather than copies, the receiver loads the current decision and action state at the moment it runs, and a change in between ([Chapter 34](034-acted-on-changed-order.md)) is visible.


---

## 36.3 Prescriptive Solution

### 36.3.1 Immediate Containment

1. Give the communication agent the remedy decision record (K3) and the confirmed action results ([Chapter 33](033-rebooking-succeeded-refund-failed.md)) as structured context.
2. Add a consistency check before sending: the message's remedy, amount and dates must match the decision and the completed actions.
3. Send corrections to customers who received contradictory messages, honoring promises where policy requires.

### 36.3.2 Durable Fix: Typed Handoffs Over Recorded State

**1. Handoffs reference records, not retell them.** The handoff from one agent to another is a typed object that references the case (K1), the decision records (K3) and the action results that the next agent needs. The receiving harness loads those records from the authoritative stores.

**2. A handoff schema per boundary.** Each agent-to-agent boundary has a schema listing required fields. For carrier to communication: remedy type, amount and currency, delivery carrier and window, completed actions, pending actions, customer language and channel, and any instructions for the message (apology level, escalation contact).

**3. Completeness checks at the boundary.** The runtime validates the handoff against its schema before starting the receiving agent. Missing fields stop the handoff and return to the sender or route to a human.

**4. Free text is allowed only as a supplement.** A notes field may carry context that has no structured home, clearly labeled as non-authoritative. The receiving agent's instructions state that structured fields govern.

**5. Consistency check on outputs.** Before the receiving agent's output takes effect, a deterministic check compares the output's claims with the handoff's structured fields. For customer messages, a structured extraction of the message's claims (remedy type, amount, dates) is compared with the decision.

**6. Evaluate the pipeline, not only the agents.** Multi-agent flows are evaluated end to end, with contradiction rate as a metric. Per-agent evaluations remain, but they cannot catch boundary failures.

```mermaid
flowchart LR
    subgraph Sender["Carrier agent"]
        DEC["Decision (K3)"]
        ACT["Action results<br/>(ledger)"]
    end
    HO["Typed handoff:<br/>refs to K1, K3, action results<br/>+ required fields<br/>+ optional notes"]
    CHK{"Schema completeness<br/>check (X3)"}
    subgraph Receiver["Communication agent"]
        LOAD["Load K3 and results<br/>from authoritative stores"]
        DRAFT["Draft message"]
    end
    CONS{"Consistency check:<br/>message claims vs K3"}
    S5["S5 send"]
    DEC --> HO
    ACT --> HO
    HO --> CHK
    CHK -- "complete" --> LOAD
    CHK -- "incomplete" --> BACK["Return to sender or human"]
    LOAD --> DRAFT
    DRAFT --> CONS
    CONS -- "consistent" --> S5
    CONS -- "contradiction" --> FIX["Regenerate once, then human"]
```

**Figure 36.2 Typed handoff with checks at both ends.**

### 36.3.3 Should There Be Two Agents at All?

[Chapter 4](004-one-agent-or-many.md) argues for the fewest agents that do the job. Many handoff problems disappear if a single agent, or a single agent plus a deterministic template, handles the case. Before investing in handoff contracts, the workflow owner should ask whether the boundary is justified: different tools and permissions, different models, separate ownership, or independent evaluation. In the incident, a template driven by the decision record would have produced most customer messages without a second agent, with the communication agent reserved for complex or sensitive messages.

| Boundary justification | Keep the boundary? |
| :--- | :--- |
| Different permissions needed (communication agent must not have payment tools) | Yes |
| Different ownership (customer communications team owns tone and content) | Yes |
| Only a stylistic difference | Probably not; use one agent or a template |
| Convenience of prompt organization | No; use harness structure instead |

### 36.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Schema design per boundary | Engineering effort | Few boundaries, shared types from K1 and K3 |
| Less flexible handoffs | Senders cannot convey everything in prose | Notes field for supplements |
| Extraction for consistency checks | Another model call or parser | Structured output from the drafting step reduces the need |
| End-to-end evaluation cost | Larger, slower evaluation runs | Run on changes to either agent or the boundary |

### 36.3.5 Residual Risk

- Required fields capture known needs; new message types may need fields the schema lacks.
- Consistency checks verify explicit claims; tone and implication can still mislead.
- If the decision record itself is wrong, the handoff faithfully carries the error.

### 36.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Single agent handles the case | No handoff contract; consistency check on outputs still applies. |
| Receiving agent's output goes to human review before sending | Consistency check can be advisory; reviewers see the decision alongside. |
| Boundary is between an agent and a human | Same typed handoff; the human's view shows the structured fields ([Chapter 44](044-reviewers-approve-without-reading.md)). |

### 36.3.7 The Decision Leadership Must Make

1. **Require typed handoffs** that reference recorded decisions for every agent-to-agent boundary.
2. **Require end-to-end evaluation** with contradiction rate for every multi-agent flow.
3. **Challenge each boundary**: keep only those with a clear justification.

---

## 36.4 Engineering Execution

### 36.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Communication harness reads K3 and action results | Workflow team |
| 2 | Consistency check before S5 | Workflow team |
| 3 | Customer corrections | Customer service |
| 4 | Handoff schema and runtime completeness check | Platform team (X3) |
| 5 | Structured claims output from communication step | Workflow team |
| 6 | End-to-end evaluation with contradiction metric | Workflow team with F4 |
| 7 | Boundary review against [Chapter 4](004-one-agent-or-many.md) criteria | Workflow owner |

### 36.4.2 Handoff Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "CarrierToCommunicationHandoff",
  "type": "object",
  "additionalProperties": false,
  "required": ["case_ref", "decision_ref", "remedy", "delivery", "actions", "customer"],
  "properties": {
    "case_ref": {"type": "string"},
    "decision_ref": {"type": "string"},
    "remedy": {
      "type": "object",
      "required": ["type", "amount_minor", "currency"],
      "properties": {
        "type": {"enum": ["none", "goodwill_credit", "shipping_refund", "reship", "rebook_only"]},
        "amount_minor": {"type": "integer", "minimum": 0},
        "currency": {"enum": ["EUR", "GBP", "USD"]}
      }
    },
    "delivery": {
      "type": "object",
      "required": ["carrier_role", "window_start", "window_end"],
      "properties": {
        "carrier_role": {"enum": ["primary", "alternate"]},
        "window_start": {"type": "string", "format": "date-time"},
        "window_end": {"type": "string", "format": "date-time"}
      }
    },
    "actions": {
      "type": "object",
      "required": ["completed", "pending"],
      "properties": {
        "completed": {"type": "array", "items": {"type": "string"}},
        "pending": {"type": "array", "items": {"type": "string"}}
      }
    },
    "customer": {
      "type": "object",
      "required": ["language", "channel"],
      "properties": {
        "language": {"type": "string"},
        "channel": {"enum": ["email", "sms", "app"]}
      }
    },
    "notes_non_authoritative": {"type": "string", "maxLength": 500}
  }
}
```

### 36.4.3 Consistency Check

```python
"""Consistency check: message claims vs. handoff and decision record."""


def check_consistency(claims, handoff):
    """claims: structured output from the drafting step, e.g.
    {'remedy_type': 'goodwill_credit', 'amount_minor': 1000, 'currency': 'EUR',
     'delivery_date': '2026-12-17', 'mentions_pending_as_done': []}"""
    problems = []
    r = handoff["remedy"]
    if claims["remedy_type"] != r["type"]:
        problems.append(f"remedy type {claims['remedy_type']} != decided {r['type']}")
    if claims.get("amount_minor") not in (None, r["amount_minor"]):
        problems.append("amount differs from decision")
    if claims.get("currency") not in (None, r["currency"]):
        problems.append("currency differs from decision")
    window_date = handoff["delivery"]["window_start"][:10]
    if claims.get("delivery_date") and claims["delivery_date"] != window_date:
        problems.append(f"delivery date {claims['delivery_date']} != window {window_date}")
    pending = set(handoff["actions"]["pending"])
    stated_done = set(claims.get("actions_stated_as_done", []))
    if stated_done & pending:
        problems.append(f"message states pending actions as done: {sorted(stated_done & pending)}")
    return problems
```

The drafting step returns both the message text and its structured claims. A second, independent extraction from the final text is run on a sample to verify that the claims match the text.

### 36.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Handoffs without schema validation | Refused by X3 |
| Messages failing consistency | Regenerated once, then routed to human drafting |
| End-to-end evaluation | Required when either agent's bundle or the schema changes |
| Contradiction audit | Daily sample of sent messages vs. K3 |

### 36.4.5 Handoffs to Humans Follow the Same Contract

The same boundary exists when a case passes from an agent to a human reviewer or a customer service representative. A representative who receives only the agent's summary is exposed to the same blurring and invention. The X10 review screen and the S4 case view therefore render the same typed handoff: remedy, delivery, completed and pending actions, with links to the decision record and its evidence. The agent's prose summary appears below, labeled as a summary. When the human acts, their decision is recorded in K3 and linked to the agent's, so the next handoff, back to an agent or onward to another team, carries both.

### 36.4.6 Runbook: Contradiction Found in a Sent Message

| Step | Action |
| :--- | :--- |
| 1 | Confirm the contradiction against the decision record and action ledger |
| 2 | Check whether the consistency check ran; if it passed, identify the claim type it missed |
| 3 | Search for other messages with the same pattern since the last bundle change of either agent |
| 4 | Send corrections through the normal notification step, honoring promises where policy requires |
| 5 | Add the case to the end-to-end evaluation set and extend the consistency check |


---

## 36.5 Verification

### 36.5.1 Reproducible Test

1. **Completeness:** handoffs missing each required field are rejected.
2. **Consistency:** messages with altered remedy types, amounts, dates or pending-as-done claims are caught.
3. **End-to-end evaluation:** run the multi-agent flow on the evaluation set; measure contradiction rate between message claims and decisions.

```mermaid
flowchart LR
    SET["E2E evaluation cases"] --> FLOW["Carrier agent → handoff →<br/>communication agent"]
    FLOW --> EXT["Extract message claims"]
    EXT --> CMP["Compare with K3 and actions"]
    CMP --> RATE["Contradiction rate"]
```

**Figure 36.3 End-to-end contradiction measurement.**

### 36.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Agent-to-agent handoffs with schema validation | 100% |
| Contradictions on end-to-end evaluation set | Zero |
| Messages sent that fail the consistency check | Zero |
| Sampled sent messages contradicting K3 (production) | Zero, with any finding treated as an incident |

### 36.5.3 Sign-Off Evidence

- Handoff schema and rejection tests.
- End-to-end evaluation report.
- Customer correction report for the incident.

### 36.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Handoff rejections by missing field | Rising (sender changes) |
| Consistency check failures | Rising (receiver changes or model change) |
| Messages routed to human drafting | Above capacity plan |
| Customer contacts about promised remedies | Rising |

---

## 36.6 Leadership Directive

> **Directive: agents hand off through typed contracts that reference recorded decisions, and nothing reaches a customer that contradicts what was decided.**
>
> **Owner:** Order exception workflow owner.
>
> **Deliver:** decision records in the communication agent's context and a pre-send consistency check now; typed handoff schemas, completeness checks, end-to-end evaluation and a boundary review within one release cycle.
>
> **Evidence to bring to review:** end-to-end contradiction rate, handoff rejection data, and the boundary review.
>
> **Escalate immediately if:** any sent message contradicts a recorded decision; a new agent boundary is added without a typed handoff; or end-to-end evaluation is skipped for a change to either side of a boundary.

---

## References

Retrieved 2026-12-11.

1. Cemri, M., M. Z. Pan, S. Yang, L. A. Agrawal, et al. "Why Do Multi-Agent LLM Systems Fail?" arXiv:2503.13657. <https://arxiv.org/abs/2503.13657>
