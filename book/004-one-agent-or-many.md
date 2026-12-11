# Chapter 4. One Agent or Many? The Planner Keeps Contradicting the Specialist

> **Context in brief.** After [Chapter 2](002-demo-agent-replace-workflow.md), one agent proposes remedies for long-tail order exceptions inside the **X2 Workflow Orchestrator**, with authority enforced by **F2** ([Chapter 3](003-credit-nobody-authorized.md)). A team has split that agent into a planner and several specialists. Remedies now contradict each other and cases take longer. This chapter decides how agents should be composed and who arbitrates between them. It changes **X2** (how agent steps are coordinated), **X3 Agent Runtime** (how agents are invoked), and the shape of harnesses in **X4**. It governs the transition from Stage 1 to Stage 2 ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.13).

---

## 4.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

To improve the long-tail remedy step, a workflow team replaced the single remedy agent with four agents: a **planner** that decides what to do, a **carrier options specialist** that finds and prices alternate shipping, a **policy specialist** that interprets the service-recovery policy, and a **communication specialist** that writes to the customer. The planner delegates to the others and assembles the result.

In the first week of shadow running, reviewers found cases where the planner chose an express rebooking the carrier specialist had already marked as unavailable, cases where the policy specialist ruled a credit ineligible but the planner included it anyway, and a case where the drafted customer message promised a delivery date different from the one in the proposed booking. Median time to proposal rose noticeably compared with the single agent.

| Item | Detail |
| :--- | :--- |
| Symptom | Multi-agent proposals contain internal contradictions (remedy versus carrier availability, remedy versus policy ruling, message versus remedy) and take longer than the single-agent design. |
| Expected behavior | A case yields one coherent decision consistent with the evidence, the policy, and what the customer is told, at latency and cost no worse than the design it replaces unless the gain justifies it. |
| Observed behavior | Several agents each make partial decisions; no component reconciles them; the planner can override specialists silently. |
| Business exposure | Customers told one thing while systems record another (a truthful-records failure, [Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.2.1); approval reviewers burdened with incoherent proposals; P1 deadline risk from added latency. |
| Urgency | Medium while in shadow; high if enabled for live commits. |
| Accountable decision-maker | Accountable owner of the order exception workflow, with the principal architect for the platform. |
| Recommended first action | Keep the multi-agent design in shadow. Run a paired comparison of single-agent and orchestrator-led specialist designs on the same labeled set, measuring contradiction rate as well as correctness, latency, and cost. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X2 Workflow Orchestrator; X3 Agent Runtime; X4 Agent Harness; K1 Case Contract and K3 Decision Record (single decision owner). |

---

## 4.2 Diagnosis

### 4.2.1 What "Multi-Agent" Can Mean

The phrase covers several topologies with very different failure properties. The diagnosis starts by naming which one is running.

```mermaid
flowchart TB
    subgraph A["A. Single agent"]
        A1["One harness,<br/>all tools"] --> AO["One proposal"]
    end
    subgraph B["B. Orchestrator-led specialists"]
        B0["X2 workflow step order<br/>(deterministic)"] --> B1["Carrier specialist<br/>→ typed finding"]
        B0 --> B2["Policy specialist<br/>→ typed finding"]
        B1 --> BD["Decision agent<br/>or rule: one proposal"]
        B2 --> BD
        BD --> BC["Communication drafted<br/>after commit, from K3"]
    end
    subgraph C["C. Planner-led delegation"]
        C0["Planner agent decides<br/>which specialists to call"] --> C1["Specialist"]
        C0 --> C2["Specialist"]
        C1 --> C0
        C2 --> C0
        C0 --> CO["Planner assembles<br/>proposal and message"]
    end
    subgraph D["D. Peer agents"]
        D1["Agent"] <--> D2["Agent"]
        D2 <--> D3["Agent"]
        D3 <--> D1
        D1 --> DO["Consensus or<br/>last speaker wins"]
    end
```

**Figure 4.1 Four agent topologies.** In A and B the platform's deterministic orchestrator owns control flow. In C and D a model owns control flow.

A widely cited practitioner guide draws the same line between *workflows*, where models and tools are orchestrated through predefined code paths, and *agents*, where models dynamically direct their own process, and describes an *orchestrator-workers* pattern in which a central model breaks down tasks, delegates them to worker models, and synthesizes their results [1]. It also recommends finding the simplest solution possible and increasing complexity only when needed [1]. The incident in this chapter is topology C.

### 4.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No single decision owner** | Each agent emits decisions rather than findings; the planner merges free text and can drop or override a specialist's conclusion. | In contradicting cases, specialist outputs contain a finding (for example, "credit ineligible under clause 4.2") absent from or contradicted by the final proposal. | F5 traces: `invoke_agent` spans per specialist and the planner's assembly step; K3 drafts. |
| **Inconsistent evidence snapshots** | Specialists read systems of record at different times and see different states. | Evidence references in specialist outputs point to different versions of the same order or shipment. | Evidence references (`S1:order@vN`) in traces. |
| **Ambiguous role boundaries** | Two agents both believe they own a decision (for example, both the planner and the policy specialist decide credit eligibility). | Overlapping instructions in harnesses; both outputs contain the same decision field. | X4 harness content in F3. |
| **Message drafted before decision is final** | The communication specialist writes from the planner's draft, not from the committed decision. | Notification draft timestamp precedes commit; drafted date differs from committed booking. | F6 commit timestamps versus draft spans. |
| **Compounded per-agent error** | Each agent is individually reasonable, but errors multiply across a chain. | Contradiction rate rises with the number of agents invoked per case. | Contradiction rate by invocation count from F4. |
| **Planner variability** | The planner calls different specialists, in different orders, for similar cases. | High variance in invocation sequences for cases of the same exception type. | Trace sequence analysis. |

An empirical study of multi-agent systems built on large language models proposed a taxonomy of fourteen failure modes in three categories: system design issues, inter-agent misalignment, and task verification [2]. The causes above map onto those categories: no decision owner and ambiguous roles are design issues; inconsistent snapshots and drafting before decision are misalignment; the absence of any check that the assembled proposal is coherent is a verification gap.

### 4.2.3 Measuring Contradiction

A contradiction is a pair of statements within one case's outputs that cannot both be true or cannot both be acted on. Define it operationally so it can be counted.

| Contradiction class | Definition | Automated check |
| :--- | :--- | :--- |
| Remedy versus availability | Proposed booking uses an option the carrier specialist marked unavailable or expired | Compare proposal option identifier with finding's availability list |
| Remedy versus policy | Proposal includes an action the policy finding ruled ineligible | Compare proposal actions with policy finding's eligibility map |
| Message versus remedy | Customer message states a date, amount, or carrier different from the decision | Structured extraction from draft compared with K3 fields |
| Remedy versus system of record | Proposal assumes an order state different from S1 at decision time | Evidence version check |

Contradiction rate is the share of cases with at least one contradiction. It is an *internal coherence* measure and complements, not replaces, correctness against labels.

### 4.2.4 A Calculated Illustration of Compounding

> **Calculated expectation, illustrative.** Suppose each of *k* agents in a chain produces a correct contribution with probability *p*, and the final outcome is correct only if every contribution is correct. Under the simplifying assumption that errors are independent, end-to-end correctness is *p*<sup>*k*</sup>.

| Per-agent correctness *p* | *k* = 1 | *k* = 3 | *k* = 5 |
| :--- | :--- | :--- | :--- |
| 0.99 | 0.990 | 0.970 | 0.951 |
| 0.95 | 0.950 | 0.857 | 0.774 |
| 0.90 | 0.900 | 0.729 | 0.590 |

Real errors are not independent, and a good verifier can catch some of them, so this table is not a prediction. It shows why adding agents must buy a per-agent improvement large enough to offset compounding, and why the design needs explicit verification between agents rather than trust.

---

## 4.3 Prescriptive Solution

### 4.3.1 Immediate Containment

Keep topology C in shadow only. If any slice was enabled with it, revert that slice to the single-agent harness through the executor map in F3 ([Chapter 2](002-demo-agent-replace-workflow.md), section 2.4.3). No in-flight commits are affected because proposals still pass F2 and approval.

### 4.3.2 Durable Fix: Specialists Produce Findings, One Owner Decides, Messages Follow Commits

The recommended design is **topology B, orchestrator-led specialists**, with four rules.

1. **Specialists produce typed findings, not decisions.** A carrier specialist returns available options with validity windows and evidence references. A policy specialist returns an eligibility map: which remedy types are permitted, with clause references. Neither returns "what we should do."
2. **One decision owner per case.** Exactly one step produces the proposed decision (K3): either a decision agent that receives all findings, or a rule that selects among options when findings make the choice mechanical. The decision owner may not include an option a finding marked unavailable or an action a finding marked ineligible; a deterministic **coherence check** enforces this before F2 is consulted.
3. **The orchestrator owns control flow.** X2, not a model, decides which specialists run, in what order, and in parallel where they are independent. Specialists read a single evidence snapshot fixed by the orchestrator at the start of the step, identified by system-of-record versions.
4. **Customer communication is drafted from the committed decision record.** The communication step runs after commit and reads K3 and the commit references, never a draft proposal. A message cannot contradict a decision that it is generated from, and the structured check in section 4.2.3 verifies it.

**Arbitration precedence.** When findings conflict with each other or with a proposal, the following precedence applies, in order:

| Precedence | Source | Example |
| :--- | :--- | :--- |
| 1 | Policy decision from F2 | F2 denies the credit: the credit is removed regardless of any agent's view |
| 2 | Facts from systems of record at the snapshot version | S2 shows the option expired: the option is unavailable |
| 3 | Typed specialist findings | Policy specialist rules a remedy ineligible: the decision owner may not propose it |
| 4 | Decision owner's judgment | Chooses among remaining permitted, available options |

```mermaid
sequenceDiagram
    autonumber
    participant X2 as X2 Orchestrator
    participant X9 as X9 Tool Gateway
    participant CS as Carrier specialist (X3)
    participant PS as Policy specialist (X3)
    participant DA as Decision owner (X3)
    participant CC as Coherence check (deterministic)
    participant F2 as F2 Policy Decision
    participant CM as Communication step (X3)

    X2->>X9: fix evidence snapshot (S1 order v17, S2 status t0)
    X9-->>X2: snapshot id
    par independent specialists
        X2->>CS: find options (snapshot id)
        CS-->>X2: CarrierFinding (options, validity, refs)
    and
        X2->>PS: interpret policy (snapshot id)
        PS-->>X2: PolicyFinding (eligibility map, clause refs)
    end
    X2->>DA: decide (findings, snapshot id)
    DA-->>X2: proposal (K3 draft)
    X2->>CC: check proposal against findings
    alt incoherent
        CC-->>X2: reject with reasons
        X2->>DA: retry once with reasons, else escalate to X10
    else coherent
        CC-->>X2: pass
        X2->>F2: evaluate (advisory, Chapter 3)
    end
    Note over X2,F2: approval and commit as in Chapter 1, Figure 1.4
    X2->>CM: draft message from committed K3 and commit refs
    CM-->>X2: draft
    X2->>CC: check message fields against K3
```

**Figure 4.2 Orchestrator-led specialists with a single decision owner.** Specialists run in parallel on one snapshot; a deterministic check enforces coherence before policy and again before any message is sent.

**Why topology B rather than C.** In topology C the planner is both the control flow and the arbiter, and both are model behaviors that vary from case to case. Topology B moves control flow into versioned workflow code, which can be tested, replayed, and reasoned about (Chapters [29](029-worker-crash-case-started-over.md), [30](030-deployed-code-broke-running-cases.md)), and moves arbitration into a precedence rule and a deterministic check. The specialists still bring their benefit, focused context and instructions per subtask, without inheriting a model's control over the process.

**When topology C is justified.** Planner-led delegation earns its place when the *set of subtasks* cannot be known in advance from the case type: for example, an investigation whose next step depends on what the previous step found, with many possible branches. Order exceptions rarely meet that test, because the subtasks (find options, interpret policy, decide, communicate) are the same for nearly every case. Where topology C is used, the same rules still apply: typed findings, a single decision owner, a coherence check, and communication after commit.

### 4.3.3 Prerequisites

- A labeled evaluation set with exception-type stratification ([Chapter 2](002-demo-agent-replace-workflow.md)).
- Typed schemas for each finding, versioned in the harness bundle.
- The coherence check implemented as deterministic code owned by the workflow team.
- Per-agent and per-case tracing with `invoke_agent` spans correlated by case ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)).

### 4.3.4 Trade-offs

| Dimension | Single agent (A) | Orchestrator-led specialists (B) | Planner-led (C) |
| :--- | :--- | :--- | :--- |
| Coherence | High: one context, one output | High with coherence check | Lowest without added controls |
| Context per call | Largest; risk of crowding out critical facts ([Chapter 15](015-context-window-full.md)) | Focused per subtask | Focused per subtask, plus planner context |
| Latency | One chain of tool and model calls | Parallel specialists, then decision | Sequential delegation rounds typical |
| Cost | Fewest model calls | More calls, smaller contexts | Most calls |
| Testability | Moderate | High: each specialist tested against its schema | Low: control flow varies |
| Change isolation | Any change affects everything | Change one specialist and re-qualify it and the case | Planner changes affect all paths |

### 4.3.5 Residual Risk

- The decision owner can still be wrong among permitted, available options. That is ordinary correctness, measured as in [Chapter 2](002-demo-agent-replace-workflow.md).
- Specialist findings can be wrong in ways the coherence check cannot see (a wrong policy interpretation that is internally consistent). The policy specialist's findings need their own evaluation against expert labels, and F2 remains the binding control for authority.
- Parallel specialists increase instantaneous demand on X6 and X9. During a surge, fan-out per case multiplies token demand (Chapters [64](064-one-exception-two-hundred-subtasks.md), [65](065-token-rate-limit-twenty-percent.md)).

### 4.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| The paired comparison shows the single agent is as correct and coherent at lower latency and cost | Stay at Stage 1 with a single agent. Specialization is not a goal. |
| Subtasks genuinely vary by case and cannot be enumerated | Use topology C with the four rules and a hard cap on delegation rounds ([Chapter 26](026-agent-loops-forty-tool-calls.md)). |
| Context limits force the single agent to drop critical facts | Specialists are justified on context grounds even at equal correctness ([Chapter 15](015-context-window-full.md)). |
| Different specialists need different data-handling classes or regions | Specialists are justified for isolation reasons ([Chapter 53](053-data-outside-region.md)). |

### 4.3.7 The Decision Leadership Must Make

Approve the **default topology** for the fleet (orchestrator-led, single decision owner, communication after commit) and the **evidence standard** for any workflow that wants to deviate: a paired comparison showing that the alternative is no worse on correctness and contradiction rate, with a stated latency and cost budget.

---

## 4.4 Engineering Execution

### 4.4.1 Owners

| Work item | Owner |
| :--- | :--- |
| Finding schemas and coherence check | Workflow team |
| Parallel specialist steps and snapshot fixing in X2 | Platform team (mechanism); workflow team (definition) |
| Communication step moved after commit | Workflow team |
| Paired comparison A versus B (and C for reference) | Workflow team with F4 platform engineers |
| Contradiction metrics in F4 and dashboards in F5 | Platform team |

### 4.4.2 Typed Findings and the Coherence Check

```json
{
  "$id": "schemas/order-exception/policy_finding.v2.json",
  "type": "object",
  "required": ["snapshot_id", "policy_version", "eligibility", "evidence"],
  "properties": {
    "snapshot_id": { "type": "string" },
    "policy_version": { "type": "string" },
    "eligibility": {
      "type": "object",
      "description": "Remedy type to eligibility ruling",
      "additionalProperties": {
        "type": "object",
        "required": ["eligible", "clause_ref"],
        "properties": {
          "eligible": { "type": "boolean" },
          "clause_ref": { "type": "string" },
          "max_amount_band": { "type": "string" }
        }
      }
    },
    "evidence": { "type": "array", "items": { "type": "string" } }
  }
}
```

```python
from dataclasses import dataclass, field


@dataclass
class CoherenceResult:
    ok: bool
    reasons: list = field(default_factory=list)


BAND_ORDER = ["A", "B", "C", "above_C"]


def check_proposal(proposal: dict, carrier_finding: dict, policy_finding: dict, snapshot_id: str) -> CoherenceResult:
    """Deterministic coherence check run by X2 before F2 is consulted."""
    reasons = []

    # All inputs must refer to the same evidence snapshot.
    for name, obj in (("proposal", proposal), ("carrier", carrier_finding), ("policy", policy_finding)):
        if obj.get("snapshot_id") != snapshot_id:
            reasons.append(f"{name} built on a different snapshot")

    available = {o["option_id"]: o for o in carrier_finding.get("options", []) if o.get("available")}
    eligibility = policy_finding.get("eligibility", {})

    for action in proposal.get("actions", []):
        if action["type"] == "rebook":
            if action.get("option_id") not in available:
                reasons.append(f"rebook option {action.get('option_id')} not available in carrier finding")
        rule = eligibility.get(action["type"])
        if rule is None:
            reasons.append(f"no policy ruling for remedy type {action['type']}")
        elif not rule["eligible"]:
            reasons.append(f"{action['type']} ruled ineligible ({rule['clause_ref']})")
        elif "amount_band" in action and "max_amount_band" in rule:
            if BAND_ORDER.index(action["amount_band"]) > BAND_ORDER.index(rule["max_amount_band"]):
                reasons.append(f"{action['type']} amount band exceeds policy finding maximum")

    return CoherenceResult(ok=not reasons, reasons=reasons)


def check_message(message_fields: dict, decision_record: dict) -> CoherenceResult:
    """Run after commit: the customer message must match the committed decision."""
    reasons = []
    committed = {c["field"]: c["value"] for c in decision_record.get("customer_facing_facts", [])}
    for key in ("promised_date", "carrier", "credit_amount"):
        if key in message_fields and message_fields[key] != committed.get(key):
            reasons.append(f"message {key}={message_fields[key]!r} differs from committed {committed.get(key)!r}")
    return CoherenceResult(ok=not reasons, reasons=reasons)
```

### 4.4.3 Workflow Definition Fragment

```yaml
workflow: order-exception-resolution
version: 2026.05.0
steps:
  - id: gather_evidence
    executor: deterministic
    outputs: [snapshot_id]
  - id: specialists
    parallel:
      - { id: carrier_options, harness: carrier-specialist@3, output_schema: carrier_finding.v3 }
      - { id: policy_interpretation, harness: policy-specialist@2, output_schema: policy_finding.v2 }
    inputs: [snapshot_id]
    budget: { wall_clock_s: 20 }
  - id: decide
    harness: remedy-decision@4
    inputs: [snapshot_id, carrier_options, policy_interpretation]
    output_schema: remedy_proposal.v5
  - id: coherence_check
    executor: deterministic
    on_fail: { retry_decide_once_with_reasons: true, then: escalate_to_human }
  - id: policy_and_approval
    executor: deterministic      # F2 advisory, X10 if required (Chapter 3)
  - id: commit
    executor: deterministic      # X9, idempotent (Chapter 28)
  - id: communicate
    harness: customer-message@6
    inputs: [decision_record, commit_refs]
    post_check: message_coherence
```

### 4.4.4 The Comparison

Run topologies A and B (and C as a reference) on the same labeled cases with the same tools replaced by recorded responses, as in [Chapter 2](002-demo-agent-replace-workflow.md), section 2.5.1. Report, per exception type:

| Measure | Definition |
| :--- | :--- |
| Correct-resolution rate | Proposal matches the verified correct remedy |
| Contradiction rate | Share of cases with at least one contradiction (section 4.2.3) |
| Escalation rate | Share of cases sent to humans by coherence failure or budget exhaustion |
| Time to proposal | Median and 95th percentile from step start to K3 draft |
| Model calls and tokens per case | From X6 usage records |
| Cost per successful resolution | F7, fully loaded ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.11.3) |

### 4.4.5 Rollout and Recovery

Enable topology B per exception type through the executor map, with approval required for all proposals during the canary, exactly as in [Chapter 2](002-demo-agent-replace-workflow.md), section 2.4.5. The kill switch reverts to the single-agent harness. Because the communication step now runs after commit, a rollback of the topology does not affect messages already sent; those are correct by construction relative to the committed decision.

---

## 4.5 Verification

### 4.5.1 Reproducible Test

The comparison in section 4.4.4 is reproducible from the evaluation set version, the bundle versions for each topology, and the recorded tool responses. Add a **contradiction test set**: cases constructed so that a careless design will contradict itself, such as an expired carrier option, a policy clause that excludes credits for a customer tier, or an order modified between evidence gathering and decision.

### 4.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Correct-resolution rate of B versus A | Not worse at the agreed confidence, per exception type with sufficient volume |
| Contradiction rate of B | Zero contradictions reaching F2 (the coherence check blocks them); zero message contradictions after commit |
| Coherence-check rejection rate | Below the agreed level (a high rate means the decision owner is weak, not that the check is working) |
| Time to proposal, 95th percentile | Within the P1 deadline budget |
| Cost per successful resolution | Within the approved budget relative to A |

### 4.5.3 Sign-Off Evidence

- The comparison report by exception type, including contradiction counts by class.
- Coherence check unit tests and the contradiction test set results.
- Evidence from F6 and S5 for canary cases showing that every sent message matches the committed decision.
- Signatures from the workflow owner and the platform principal architect.

### 4.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Coherence-check rejections by reason | Rising trend for a specialist: review that specialist's finding quality |
| Message coherence failures after commit | Any occurrence: the message is held, not sent, and the case escalates |
| Specialist latency and token use per case | Exceeds budget; review before surge season ([Chapter 64](064-one-exception-two-hundred-subtasks.md)) |
| Correct-resolution rate by exception type | As in [Chapter 2](002-demo-agent-replace-workflow.md), section 2.5.5 |

---

## 4.6 Leadership Directive

> **Directive: one decision owner per case; specialists inform, they do not decide.**
>
> **Owner:** Accountable owner of the order exception workflow, with the platform principal architect.
>
> **Deliver:**
> 1. Typed finding schemas for each specialist and a deterministic coherence check that blocks incoherent proposals before policy evaluation.
> 2. Orchestrator-owned control flow with a single evidence snapshot per decision step.
> 3. Customer communication generated only from committed decision records.
> 4. A paired comparison of single-agent and specialist designs, by exception type, including contradiction rate.
>
> **Evidence to bring to review:** the comparison report, the contradiction test results, and a sample of canary cases with decision records and sent messages side by side.
>
> **Escalate immediately if:** any customer message has contradicted a committed decision; a planner can override a policy finding; or the specialist design cannot show a measurable benefit over the single agent and is being adopted anyway.

---

## References

Retrieved 2026-12-11.

1. Anthropic. "Building effective agents." Published 19 December 2024. <https://www.anthropic.com/engineering/building-effective-agents>
2. Cemri, M., Pan, M. Z., Yang, S., et al. "Why Do Multi-Agent LLM Systems Fail?" arXiv:2503.13657, revised 26 October 2025. <https://arxiv.org/abs/2503.13657>
