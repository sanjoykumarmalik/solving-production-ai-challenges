# Chapter 31. The Tool Description Misled the Model

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), tools are registered in the **X9 Tool Gateway** registry under the **K2 Tool Contract**, and the **X4 Agent Harness** decides which tools each step can see. The model chooses tools by reading their names, descriptions and schemas. This chapter addresses a model that chose the wrong tool because the tool definitions were ambiguous. It treats tool definitions as a reviewed interface, evaluates tool selection like any other model behavior, and gives destructive tools explicit confirmation semantics so that a selection error cannot complete a destructive action on its own.

---

## 31.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The order exception agent had access to two delivery tools added by different teams at different times. One was named `update_delivery` and described as "Updates the delivery for an order." It cancelled the current delivery booking and released the parcel back to the warehouse queue, a behavior its authors considered obvious from their own system's terminology. The other was named `reschedule_slot` and described as "Changes slot." It moved a delivery to a new time window with the same carrier.

When customers asked to receive a delayed parcel on a different day, the agent chose `update_delivery` in a noticeable share of cases. Parcels went back to the warehouse, deliveries were cancelled, and customers waited days longer than they would have. The tool's response said "Delivery updated," which the notification step passed on to the customer as confirmation of the new date.

| Item | Detail |
| :--- | :--- |
| Symptom | The model chose a cancelling tool when a rescheduling tool was intended. |
| Expected behavior | Tool definitions state precisely what each tool does and does not do; tool selection is evaluated before release; destructive tools require an explicit confirmation step tied to the intended effect. |
| Observed behavior | Vague names and descriptions; no selection evaluation; destructive tool executed in one call; ambiguous response text. |
| Business exposure | Cancelled deliveries, longer delays, misleading confirmations to customers. |
| Urgency | High. |
| Accountable decision-maker | Order exception workflow owner, with tool owners and the head of platform engineering for the tool registry. |
| Recommended first action | Remove the cancelling tool from the agent's tool set for this step, and identify and restore affected deliveries. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X9 Tool Gateway (registry); K2 Tool Contract; X4 Agent Harness; F4 Evaluation Service. |

---

## 31.2 Diagnosis

### 31.2.1 Tool Definitions Are Prompts

For a model, a tool's name, description and parameter descriptions are the only evidence of what the tool does. They are read in the same context as instructions and facts, and they shape decisions in the same way. A description written for engineers who know the underlying system ("updates the delivery") can be accurate in their vocabulary and misleading in plain language.

The Model Context Protocol specification describes tools as "model-controlled," meaning the model "can discover and invoke tools automatically based on its contextual understanding," and recommends that applications "present confirmation prompts to the user for operations, to ensure a human is in the loop" [1]. It also warns that clients "MUST consider tool annotations to be untrusted unless they come from trusted servers" [1]. In an enterprise agent platform, the "application" is the platform itself, so these responsibilities fall to X9 and X4: precise definitions, a confirmation mechanism for consequential operations, and a decision about which servers' metadata to trust.

### 31.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Ambiguous name and description** | The definition did not state the destructive effect. | Description text; selection errors concentrated between the two tools. | X9 registry; K6 traces. |
| **Overlapping tools in the same step** | Two tools could plausibly serve the request. | Both tools visible to the step. | X4 tool set for the step. |
| **No selection evaluation** | Tool choice was never tested on representative requests. | No evaluation set for tool selection. | F4. |
| **Destructive action in one call** | Selection error became an effect immediately. | Tool executes cancellation without confirmation. | K2 contract. |
| **Misleading response** | "Delivery updated" hid the cancellation. | Response text. | X9 logs. |
| **Instructions did not name the tool** | Harness instructions did not say which tool serves reschedule requests. | Instruction text. | X4 bundle. |

### 31.2.3 Evidence Query

```sql
-- Tool selection for reschedule requests: which tool was chosen, by bundle version
SELECT d.bundle_version,
       t.tool_name,
       count(*) AS calls
FROM k6_tool_spans t
JOIN f6_decisions d ON d.case_id = t.case_id AND d.step_id = t.step_id
JOIN case_intents i ON i.case_id = t.case_id
WHERE i.intent = 'reschedule_delivery'
  AND t.tool_name IN ('update_delivery', 'reschedule_slot')
  AND t.started_at >= now() - interval '30 days'
GROUP BY 1, 2
ORDER BY 1, calls DESC;
```

`case_intents` comes from the classification step or from sampled human labels. The share of `update_delivery` calls for reschedule intents is the selection error rate for this confusion pair.

```mermaid
sequenceDiagram
    autonumber
    participant C as Customer request
    participant X4 as X4 Harness
    participant M as Model
    participant X9 as X9 Tool Gateway
    participant S2 as Carrier API
    participant S5 as Notification

    C->>X4: deliver on a different day
    X4->>M: context + tools (update_delivery, reschedule_slot)
    M->>X9: update_delivery(order, new_date)
    X9->>S2: cancel booking, release parcel
    S2-->>X9: ok
    X9-->>M: "Delivery updated"
    M->>S5: confirm new date to customer
    Note over S2: parcel returned to warehouse queue
```

**Figure 31.1 Reconstruction.** A selection error became a cancellation and a false confirmation in one pass.

---

## 31.3 Prescriptive Solution

### 31.3.1 Immediate Containment

1. Remove `update_delivery` from the tool set of the investigation and remedy steps.
2. Identify cancellations caused by reschedule requests; rebook deliveries and send corrected messages to customers.
3. Change the response of any cancelling tool to say "cancelled" explicitly.

### 31.3.2 Durable Fix: Tool Definitions as a Reviewed, Evaluated Interface

**1. Definitions follow a writing standard.** Names state the effect with a verb that a non-specialist would read correctly (`cancel_delivery_booking`, `reschedule_delivery_window`). Descriptions say what the tool does, what it does not do, when to use it, when not to, and what side effects occur. Parameters describe units, formats and allowed values.

**2. Each step sees the smallest tool set that serves it.** A step that reschedules deliveries sees the reschedule tool, not the cancel tool. Tool sets are part of the behavior bundle and reviewed with it.

**3. Confusable pairs are identified and tested.** The registry records pairs of tools that could plausibly be confused, and the tool-selection evaluation includes requests designed to separate them.

**4. Tool selection is evaluated before release.** A selection evaluation set (requests with the correct tool, and for some, the correct arguments) runs whenever tool definitions, tool sets, instructions or models change. Selection accuracy is reported per confusable pair, and destructive tools have a stricter target.

**5. Destructive tools use two-phase confirmation.** A destructive or irreversible tool first returns a **preview** describing the exact effect ("This will cancel booking ... and return parcel ... to the warehouse. The customer's delivery will not occur.") with a confirmation token bound to the parameters. The commit call requires the token. X9 enforces this, and policy (F2) can require that the commit for certain effects comes from a human approval (X10) rather than the agent.

**6. Responses state the effect in plain terms.** "Booking cancelled. Parcel returned to warehouse queue." rather than "Delivery updated."

```mermaid
flowchart TD
    REQ["Agent requests destructive tool"] --> PREV["X9 returns preview:<br/>exact effect + confirmation token<br/>bound to parameters"]
    PREV --> CHECK{"Policy for this effect<br/>(F2)"}
    CHECK -- "agent may confirm" --> AC["Agent re-reads preview<br/>against case intent"]
    AC --> COMMIT["Commit with token"]
    CHECK -- "human must confirm" --> HUM["X10 approval with preview"]
    HUM --> COMMIT
    COMMIT --> VERIFY{"Token valid, params unchanged,<br/>not expired?"}
    VERIFY -- "yes" --> EXEC["Execute and return<br/>plain-language effect"]
    VERIFY -- "no" --> REJ["Reject"]
```

**Figure 31.2 Two-phase confirmation for destructive tools.** A selection error produces a preview, not an effect.

### 31.3.3 Tool Definition Standard

| Element | Requirement | Weak example | Strong example |
| :--- | :--- | :--- | :--- |
| Name | Verb and object that state the effect | `update_delivery` | `cancel_delivery_booking` |
| Description, first sentence | What it does, in plain language | "Updates the delivery for an order." | "Cancels the carrier booking for a shipment and returns the parcel to the warehouse dispatch queue." |
| Use when | Positive guidance | (absent) | "Use only when the customer or policy requires that the shipment not be delivered." |
| Do not use when | Negative guidance naming alternatives | (absent) | "Do not use to change the delivery date. Use reschedule_delivery_window." |
| Side effects | Every external effect | (absent) | "Irreversible after carrier collection cutoff. Customer is not notified by this tool." |
| Parameters | Units, formats, allowed values | `date: string` | `new_window_start: ISO 8601 datetime with zone, within 14 days` |
| Response | Plain statement of effect | "Delivery updated" | "Booking cancelled. Parcel returned to dispatch queue." |
| Destructive flag | Platform-owned, not server-declared | (absent) | `destructive: true` in the K2 registry entry |

The last row reflects the specification's warning that annotations from untrusted servers must not be relied on [1]. The platform's registry, maintained by tool owners and reviewed by the platform team, is the authority on which tools are destructive.

### 31.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Two-phase calls add latency | Destructive actions take an extra round trip | Destructive actions are rare relative to reads |
| Smaller tool sets per step | Some flexibility lost | Steps are designed around tasks; add tools deliberately |
| Writing standard effort | Every tool definition reviewed | Template and linter in the registry |
| Selection evaluation upkeep | Sets need examples for each confusable pair | Grow from incidents and sampled traces |

### 31.3.5 Residual Risk

- New confusable pairs appear as tools are added; the registry's similarity check catches some, not all.
- An agent that confirms its own preview may still confirm a wrong action; human confirmation is reserved for the highest-consequence effects.
- Model changes can change selection behavior; selection evaluation runs on model changes ([Chapter 21](021-provider-updated-model.md)).

### 31.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Tool is read-only | Writing standard applies; no confirmation phase. |
| Destructive effect is reversible cheaply and quickly | Single-phase with automatic undo window may be acceptable. |
| Tool comes from an external server not owned by the organization | Treat its definition as untrusted; wrap it in a platform-owned definition ([Chapter 37](037-every-team-own-connector.md)). |

### 31.3.7 The Decision Leadership Must Make

1. **Adopt the tool definition standard** and make registry review mandatory.
2. **Require two-phase confirmation** for destructive tools, and decide which effects require a human to confirm.
3. **Fund selection evaluation** as part of release gating.

---

## 31.4 Engineering Execution

### 31.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Remove cancel tool from step tool sets; restore deliveries | Workflow team; operations |
| 2 | Rename and rewrite definitions to the standard | Tool owners |
| 3 | Registry linter for the standard; destructive flag | Platform team (X9) |
| 4 | Confusable-pair detection and registration | Platform team; tool owners |
| 5 | Selection evaluation set and gate | Workflow team with F4 |
| 6 | Two-phase confirmation in X9 for destructive tools | Platform team |
| 7 | Policy rules for human-confirmed effects | Policy owner with F2 |

### 31.4.2 Registry Entry

```yaml
# K2 registry entry (illustrative)
name: cancel_delivery_booking
owner: delivery-integration-team
destructive: true                     # platform-owned field
confirmation: two_phase
human_confirmation_required_if: "shipment.collected == false and order.priority == 'P1'"
description: >
  Cancels the carrier booking for a shipment and returns the parcel to the
  warehouse dispatch queue. Use only when the shipment must not be delivered.
  Do not use to change the delivery date or window; use reschedule_delivery_window.
  Irreversible after the carrier's collection cutoff. Does not notify the customer.
parameters:
  shipment_id: {type: string, pattern: "^SHP-[0-9]{10}$"}
  reason_code: {type: string, enum: [customer_request, address_invalid, policy_hold]}
response_effect_text: "Booking cancelled. Parcel returned to dispatch queue."
confusable_with: [reschedule_delivery_window]
```

### 31.4.3 Two-Phase Confirmation in the Gateway

```python
"""Two-phase confirmation for destructive tools at X9 (simplified)."""
import hashlib
import hmac
import json
import time


def _digest(tool, params):
    return hashlib.sha256(json.dumps({"t": tool, "p": params}, sort_keys=True).encode()).hexdigest()


def preview(tool_cfg, params, describe_effect, secret, ttl_s=300):
    digest = _digest(tool_cfg["name"], params)
    expires = int(time.time()) + ttl_s
    sig = hmac.new(secret, f"{digest}:{expires}".encode(), hashlib.sha256).hexdigest()
    return {
        "status": "confirmation_required",
        "effect": describe_effect(params),
        "confirmation_token": f"{digest}:{expires}:{sig}",
        "expires_at": expires,
    }


def commit(tool_cfg, params, token, secret, execute, human_approval=None, needs_human=lambda p: False):
    try:
        digest, expires, sig = token.split(":")
    except ValueError:
        return {"status": "rejected", "reason": "malformed token"}
    expected = hmac.new(secret, f"{digest}:{expires}".encode(), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(sig, expected):
        return {"status": "rejected", "reason": "invalid token"}
    if int(expires) < time.time():
        return {"status": "rejected", "reason": "token expired"}
    if digest != _digest(tool_cfg["name"], params):
        return {"status": "rejected", "reason": "parameters changed since preview"}
    if needs_human(params) and not (human_approval and human_approval.get("params_digest") == digest):
        return {"status": "rejected", "reason": "human confirmation required"}
    result = execute(params)
    return {"status": "done", "effect": tool_cfg["response_effect_text"], "result": result}
```

The token binds the commit to the exact parameters that were previewed, in the same way that approvals are bound to a parameter digest ([Chapter 3](003-credit-nobody-authorized.md)).

### 31.4.4 Selection Evaluation

```python
"""Tool selection evaluation by confusable pair."""
from collections import defaultdict


def selection_report(cases, choose_tool, pairs, destructive):
    """cases: [{'request': ..., 'context': ..., 'expected_tool': ...}]"""
    stats = defaultdict(lambda: {"n": 0, "correct": 0, "chose_destructive_wrongly": 0})
    for c in cases:
        chosen = choose_tool(c)
        for a, b in pairs:
            if c["expected_tool"] in (a, b):
                key = f"{a}|{b}"
                s = stats[key]
                s["n"] += 1
                s["correct"] += int(chosen == c["expected_tool"])
                if chosen in destructive and chosen != c["expected_tool"]:
                    s["chose_destructive_wrongly"] += 1
    for s in stats.values():
        s["accuracy"] = round(s["correct"] / s["n"], 4) if s["n"] else None
    return dict(stats)
```

The gate requires a minimum accuracy per pair and zero wrong selections of a destructive tool on the evaluation set; even a wrong selection in production would then produce only a preview.

### 31.4.5 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Registry linter | Blocks registration of definitions missing required elements |
| Tool set changes | Released as bundle changes with selection evaluation |
| Two-phase enforcement | X9 rejects single-phase calls to destructive tools |
| Response text | Linted for plain effect statements |

Recovery: cancellations caused by selection errors are found by joining K6 tool spans with case intents; affected deliveries are rebooked and customers receive corrected messages.

---

## 31.5 Verification

### 31.5.1 Reproducible Test

1. **Selection evaluation:** run the selection set on the new definitions; report per-pair accuracy and wrong destructive selections.
2. **Two-phase test:** call a destructive tool directly without a token (rejected); with a token for different parameters (rejected); with an expired token (rejected); with a valid token (executed).
3. **Human confirmation test:** for an effect requiring human confirmation, an agent-only commit is rejected.
4. **Linter test:** registering a definition missing "do not use when" or side effects fails.

```mermaid
flowchart LR
    DEF["New or changed<br/>tool definition"] --> LINT["Registry linter"]
    LINT --> SEL["Selection evaluation<br/>by confusable pair"]
    SEL --> TP["Two-phase tests<br/>(destructive only)"]
    TP --> REL["Release in bundle"]
```

**Figure 31.3 Gate for tool definition changes.**

### 31.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Tools meeting the definition standard | 100% of tools visible to agents |
| Selection accuracy per confusable pair | At or above agreed target |
| Wrong selections of destructive tools on evaluation set | Zero |
| Destructive commits without valid preview token | Zero |
| Destructive tools in step tool sets that do not need them | Zero |

### 31.5.3 Sign-Off Evidence

- Registry linter report.
- Selection evaluation report.
- Two-phase and human-confirmation test results.
- Restoration report for affected deliveries.

### 31.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Previews not followed by commit | Rising rate (agent reconsidering, possible selection errors caught) |
| Commits rejected for parameter changes | Any pattern |
| Selection mismatch with case intent (sampled) | Above target |
| New tools registered without confusable-pair review | Any |

---

## 31.6 Leadership Directive

> **Directive: tool definitions are part of the product interface. Write them precisely, test the model's choices, and make destructive tools require confirmation.**
>
> **Owner:** Order exception workflow owner, with tool owners and the head of platform engineering.
>
> **Deliver:** remove the cancelling tool from affected steps and restore deliveries now; definition standard and linter, minimal tool sets per step, selection evaluation and two-phase confirmation within one release cycle.
>
> **Evidence to bring to review:** linter report, selection accuracy per confusable pair, and two-phase test results.
>
> **Escalate immediately if:** any destructive tool executes without a preview token; selection accuracy on a destructive pair falls below target; or a tool from an external server is exposed to agents with its own unreviewed definition.

---

## References

Retrieved 2026-12-11.

1. Model Context Protocol. "Tools." Specification, revision 2026-07-28. <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>
