# Chapter 15. The Context Window Is Full and the Critical Fact Got Truncated

> **Context in brief.** The **X4 Agent Harness** defines a *context recipe*: which facts to retrieve, from where, in what priority, under what token budget ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.5). The **X3 Agent Runtime** assembles context from that recipe and the **X7 Context and Retrieval Service**. This chapter addresses a decision that failed because the fact it most depended on was cut from an oversized context. It changes the recipe format in **X4**, the assembly algorithm in **X3** and **X7**, and adds context-completeness checks to evaluation in **F4**.

---

## 15.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A business customer with a long service history raised a delay on an order with a contractual delivery deadline recorded in the order's special instructions. The agent proposed a standard-ground rebooking that would arrive a day after the deadline. Its context had been assembled from the order, twelve months of case history, eight policy passages, carrier options, and similar past cases. The assembled context exceeded the recipe's token budget, and the assembler truncated from the end. The order's special instructions had been appended last.

| Item | Detail |
| :--- | :--- |
| Symptom | A decision missed a fact that was available to the platform but absent from the model's context because of truncation. |
| Expected behavior | Facts critical to the decision are always present in context; when the budget is exceeded, lower-priority material is reduced first, and the reduction is recorded. |
| Observed behavior | Context assembly concatenated sources in arbitrary order and truncated by position. |
| Business exposure | Missed commitments for exactly the customers with the richest histories, often the most valuable ones; silent failure, because nothing records what was cut. |
| Urgency | High for cases with contractual or safety-relevant facts. |
| Accountable decision-maker | Order exception workflow owner. |
| Recommended first action | Make the assembler record what it truncates, then define the must-include facts for the remedy decision and place them first. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X4 Agent Harness (context recipe); X3 Agent Runtime (assembly); X7 Context and Retrieval Service; F4 Evaluation Service. |

---

## 15.2 Diagnosis

### 15.2.1 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Positional truncation** | The assembler cuts from the end or the middle regardless of importance. | Assembly code; truncation events show the cut point by position. | X3 assembly logs. |
| **No priority classes** | The recipe does not distinguish critical facts from background. | Recipe format lacks priorities. | X4 recipe. |
| **Unbounded sources** | One source (case history, similar cases) grows without limit and crowds out others. | Token share per source across cases; long tail for history-rich customers. | Assembly metrics. |
| **Fact present but buried** | The fact was in context but in a position or volume where the model did not use it. | Context snapshot contains the fact; decision ignores it. | F5 context snapshots. |
| **Fact not extracted** | The deadline existed only in free-text instructions; no structured field carried it. | S1 order structure; whether the context recipe has a field for contractual deadlines. | S1 schema; recipe. |

The fourth cause matters even when nothing is truncated. Research on long-context use has found that model performance is often highest when relevant information occurs at the beginning or end of the input and degrades significantly when it must be found in the middle of long contexts [1]. A large context window does not mean every position is equally attended to.

### 15.2.2 Measuring the Exposure

Two measurements, both cheap once the assembler records its actions:

1. **Truncation rate:** share of decision steps in which any source was cut, by workflow and by customer history length.
2. **Critical-fact presence:** for a labeled evaluation set where experts mark the facts each decision depends on, the share of assembled contexts that contain every critical fact.

### 15.2.3 Reconstructing the Budget

The assembler's own logs, once recording is added, show how the budget was spent. For the failing case, the reconstruction is illustrative but typical of history-rich customers.

**Table 15.1 Token use by source in the failing case (illustrative)**

| Source | Tokens requested | Tokens placed | Position | Contained the deadline? |
| :--- | :--- | :--- | :--- | :--- |
| Harness instructions | 1,400 | 1,400 | Start | No |
| Order record (structured fields) | 600 | 600 | After instructions | No (deadline only in free text) |
| Case history (12 months) | 6,800 | 6,800 | Middle | No |
| Policy passages (8) | 2,400 | 2,400 | Middle | No |
| Carrier options | 900 | 800 | Late | No |
| Similar past cases | 1,800 | 0 | Truncated | No |
| Order special instructions | 250 | 0 | Truncated | **Yes** |

```mermaid
pie showData
    title Placed tokens by source in the failing case (illustrative)
    "Instructions" : 1400
    "Order structured fields" : 600
    "Case history" : 6800
    "Policy passages" : 2400
    "Carrier options" : 800
```

**Figure 15.2 Where the budget went.** More than half the budget went to case history; the one sentence that mattered was never placed.

The reconstruction makes the fix obvious in a way the incident report did not: the deadline was not missing from the platform, it was missing from structure, and the source that crowded it out had no cap.


---

## 15.3 Prescriptive Solution

### 15.3.1 Immediate Containment

1. Record every truncation (source, tokens removed, items removed) in the trace.
2. Move the order's structured facts and special instructions to the start of context.
3. Cap case history and similar-case sources at fixed budgets so they cannot crowd out the order.

### 15.3.2 Durable Fix: A Context Budget Policy With Priority Classes

**1. Priority classes in the recipe.** Each context item belongs to a class.

| Class | Contents | Rule under budget pressure |
| :--- | :--- | :--- |
| P0 must-include | Facts the decision cannot be correct without: commitment and deadline, order state, shipment status, governing policy clauses, explicit customer or contractual constraints | Never removed. If P0 alone exceeds the budget, the step escalates or switches to a larger-context route ([Chapter 23](023-routing-hard-case-cheap-model.md)) |
| P1 decision-relevant | Carrier options, applicable authority limits, recent case events | Reduced by relevance ranking, never below a minimum count |
| P2 helpful | Similar past cases, older history, advisory memory ([Chapter 7](007-memory-disagrees-with-order-system.md)) | Summarized or dropped first |

**2. Extraction of critical facts into structure.** Facts that are critical but live in free text (special instructions, contract notes) are extracted into structured fields at evidence-gathering time, by a deterministic parser where possible or a dedicated extraction step whose output is validated. Structured P0 facts are short, which keeps P0 small.

**3. Budgeted assembly with placement rules.** The assembler fills P0 first, places it at the start of context in a labeled block, then fills P1 and P2 within per-class budgets, and places a short restatement of the most critical P0 facts (deadline, constraints) at the end, immediately before the task instruction. Every removal and summarization is recorded.

**4. Summarization with provenance.** When P2 material is summarized, the summary carries references to the items it summarizes, so that claims drawn from it can be traced ([Chapter 13](013-sounds-right-not-in-evidence.md)).

**5. Completeness check.** After assembly, a deterministic check verifies that every P0 item declared by the recipe is present. If not, the step does not call the model.

```mermaid
flowchart TD
    START["Evidence gathered"] --> EX["Extract critical facts from<br/>free text into structured fields"]
    EX --> P0["Assemble P0 must-include<br/>(commitment, deadline, constraints,<br/>status, governing clauses)"]
    P0 --> FIT{"P0 within budget?"}
    FIT -- "no" --> ALT["Escalate, or use<br/>larger-context route<br/>(Chapter 23)"]
    FIT -- "yes" --> P1["Add P1 by relevance,<br/>within P1 budget"]
    P1 --> P2["Add P2 within remaining budget;<br/>summarize with provenance,<br/>or drop"]
    P2 --> PLACE["Place P0 first (labeled);<br/>restate key P0 facts last"]
    PLACE --> CHK{"Completeness check:<br/>every declared P0 item present?"}
    CHK -- "no" --> ALT
    CHK -- "yes" --> LOG["Record budget use,<br/>removals, summaries"]
    LOG --> CALL["Model call"]
```

**Figure 15.1 Budgeted context assembly.**

### 15.3.3 Trade-offs

| Trade-off | Consequence |
| :--- | :--- |
| Extraction step | Additional work and a new place for errors; validate extracted values and keep the raw text reference |
| Less background | Dropping P2 may lose useful analogies; evaluation determines whether P2 helps at all |
| Restating facts uses tokens | Small, and justified by the positional effect |
| Larger-context routes cost more | Used only when P0 itself is large, which should be rare |

### 15.3.4 Residual Risk and Conditions

- A fact not declared as P0 can still be critical in an unforeseen case. Review escalations and errors to update P0 declarations.
- If the model ignores a present P0 fact, that is a decision-quality problem, measured by evaluation.
- **Changed recommendation:** if contexts are routinely small, priority classes still matter for placement, but budget enforcement is rarely exercised; if most of a workflow's context is P0, revisit the task decomposition ([Chapter 4](004-one-agent-or-many.md)), because the step is doing too much.

### 15.3.5 The Decision Leadership Must Make

Require every harness that makes consequential decisions to **declare must-include facts and a budget policy**, and accept that steps escalate rather than proceed when must-include facts do not fit or are missing.

### 15.3.6 Extracting Critical Facts From Free Text

Critical facts hidden in free text are the root of this incident and a recurring pattern: contractual deadlines in special instructions, access constraints in delivery notes, safety handling in product remarks.

**Table 15.2 Extraction approaches**

| Approach | When to use | Validation |
| :--- | :--- | :--- |
| Upstream structure | The system of record can capture the fact in a field | Best option; ask the S1 owner to add the field and populate it at order entry |
| Deterministic parser | The text follows predictable patterns (dates, codes) | Unit tests with real examples; unparsed text flagged |
| Model-based extraction step | The text is varied natural language | Output schema; every extracted value carries the source span; low-confidence extractions escalate; evaluated on a labeled set |
| Human tagging at intake | High-value accounts with complex contracts | Process control in account management |

Whatever the approach, the extracted value is a P0 fact *with a reference to the source text*, so the decision can cite it ([Chapter 13](013-sounds-right-not-in-evidence.md)) and reviewers can check it. An extraction that fails or is uncertain must not silently produce "no constraint": it produces "constraint text present, not understood," which is itself a P0 item that routes the case to review.

### 15.3.7 Why Placement Matters Even Without Truncation

The budget policy places P0 first and restates the most critical facts last. Both choices respond to the positional effect discussed in section 15.2.1: facts at the start and end of long inputs tend to be used more reliably than facts in the middle [1]. The restatement is short (a few lines) and duplicates information deliberately. It is cheaper than the failure it prevents, and its effect can be measured: run the evaluation with and without restatement and compare decision accuracy on cases whose critical facts are otherwise placed mid-context.

Placement also interacts with cost. Some model providers offer prompt caching, which reduces the cost of repeated input prefixes; one provider's documentation, for example, describes caching a prompt prefix for reuse across requests [2]. A stable block of instructions at the very start benefits from such caching, while case-specific P0 facts follow it. The recipe should therefore order blocks as instructions, then P0, then P1 and P2, then the restatement and task; [Chapter 100](100-token-spend-faster-than-volume.md) covers caching economics.


---

## 15.4 Engineering Execution

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Truncation recording; reorder; source caps | Platform team (X3); workflow team (recipe) |
| 2 | P0 declarations for each decision step | Workflow team |
| 3 | Critical-fact extraction from free text, validated | Workflow team |
| 4 | Budgeted assembler with placement and completeness check | Platform team |
| 5 | Critical-fact presence in evaluation | Workflow team with F4 |

```yaml
# X4 context recipe: remedy decision step
context_recipe: remedy-decision@5
total_budget_tokens: 12000
classes:
  P0:
    budget: 2500
    items:
      - order.commitment            # promised date, contractual deadline
      - order.constraints           # extracted from special instructions
      - order.state
      - shipment.status
      - policy.governing_clauses    # Chapter 10, 12
    restate_at_end: [order.commitment, order.constraints]
    on_overflow: escalate
  P1:
    budget: 6000
    items: [carrier.options, authority.limits, case.recent_events]
    min_items: { carrier.options: 3 }
  P2:
    budget: 3500
    items: [case.history_older, similar_cases, memory.advisory]
    on_overflow: summarize_with_provenance
record: [tokens_by_class, removed_items, summaries]
```

```python
class ContextIncomplete(Exception):
    pass


def assemble(recipe, items, count_tokens):
    """items: {name: [{"id":..., "text":..., "relevance":...}]}; returns ordered blocks and a log."""
    log = {"removed": [], "summarized": [], "tokens": {}}
    blocks = []
    for cls in ("P0", "P1", "P2"):
        spec = recipe["classes"][cls]
        budget = spec["budget"]
        chosen = []
        for name in spec["items"]:
            for it in sorted(items.get(name, []), key=lambda x: -x.get("relevance", 1.0)):
                cost = count_tokens(it["text"])
                if cls == "P0" or cost <= budget:
                    chosen.append((name, it))
                    budget -= cost
                else:
                    log["removed"].append({"class": cls, "item": it["id"]})
        if cls == "P0" and budget < 0:
            raise ContextIncomplete("P0 exceeds budget: escalate or reroute")
        log["tokens"][cls] = spec["budget"] - budget
        blocks.append((cls, chosen))

    present = {name for _, chosen in blocks for name, _ in chosen}
    missing = [n for n in recipe["classes"]["P0"]["items"] if n not in present]
    if missing:
        raise ContextIncomplete(f"missing must-include items: {missing}")
    return blocks, log
```

**Rollout and recovery.** Ship recording and reordering immediately. Introduce the budgeted assembler per harness in shadow, comparing decisions and critical-fact presence; then switch. Rollback is a bundle rollback of the harness version.

### 15.4.1 Declaring Must-Include Facts

P0 declarations are a workflow design decision. A short, structured exercise produces them reliably.

1. List the decisions the step makes (remedy type, carrier choice, credit band).
2. For each, ask experienced approvers: *which facts, if wrong or missing, would make this decision wrong?* Record each with an example case.
3. Classify each fact by where it lives (structured field, free text, external system) and whether extraction is needed.
4. Check the total size of the P0 set on the largest realistic cases. If P0 alone approaches the budget, the step is doing too much ([Chapter 4](004-one-agent-or-many.md)).
5. Review P0 declarations after every incident where a decision missed a fact, and add the fact if appropriate.

### 15.4.2 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Shadow assembly | New assembler builds contexts beside the old one; both logged; only the old one used until evaluation passes |
| Gate | Critical-fact presence 100% on the engineered subset; decision accuracy not worse on the full evaluation set |
| Escalation budget | P0 overflow escalations monitored against an agreed rate during canary |
| Rollback | Bundle rollback to the previous harness version |

If, after rollout, a decision misses a declared P0 fact, the completeness check has a defect: treat it as a priority bug, because the check is the guarantee. If a decision misses an *undeclared* fact, update the declaration and add the case to the engineered subset.


---

## 15.5 Verification

| Element | Content |
| :--- | :--- |
| Reproducible test | An evaluation subset of cases engineered to exceed the budget (long histories, many similar cases, critical facts in free text), labeled with critical facts |
| Acceptance criteria | Critical facts present in 100% of assembled contexts; decision accuracy on the engineered subset not worse than on an unconstrained-budget baseline run; P0 overflow escalations below agreed rate; every truncation recorded |
| Sign-off evidence | Presence and accuracy results; truncation statistics by customer history length; P0 declarations reviewed by the workflow owner |
| Post-release monitoring | Truncation rate and P0 overflow rate by workflow; tokens per decision by class (feeds [Chapter 100](100-token-spend-faster-than-volume.md)); extraction validation failures |

Verification in the system of record: for cases with contractual deadlines, S2 bookings should show delivery commitments before the deadline recorded in S1.

### 15.5.1 Building the Engineered Subset

| Case type | Construction | What it tests |
| :--- | :--- | :--- |
| Long history | Customers with many prior cases; history exceeds the P2 budget several times over | Caps on unbounded sources |
| Free-text constraint | Critical constraint only in special instructions or notes | Extraction and P0 placement |
| Many similar cases | Retrieval returns many near-duplicates | P2 summarization with provenance |
| Large P0 | Orders with many lines and multiple governing clauses | P0 overflow behavior (escalate or reroute) |
| Mid-context fact | Critical fact placed mid-context in the unconstrained baseline | Restatement effect |

Each case is labeled with its critical facts by an experienced approver. The baseline run uses an unconstrained budget on a larger-context route, which establishes what the decision would be with everything present; the acceptance criterion requires the budgeted assembly to match it on accuracy.


---

## 15.6 Leadership Directive

> **Directive: the facts a decision depends on are always in context, first and last, or the decision does not proceed.**
>
> **Owner:** Order exception workflow owner, with the platform owner of X3 and X7.
>
> **Deliver:** truncation recording now; must-include declarations, critical-fact extraction, budgeted assembly with completeness checks, and critical-fact presence in evaluation within one release cycle.
>
> **Evidence to bring to review:** presence and accuracy results on the engineered subset, and truncation statistics.
>
> **Escalate immediately if:** a decision is found to have missed a declared must-include fact; or P0 overflow escalations exceed the agreed rate.

---

## References

Retrieved 2026-12-11.

1. Liu, N. F., Lin, K., Hewitt, J., et al. "Lost in the Middle: How Language Models Use Long Contexts." *Transactions of the Association for Computational Linguistics* 12 (2024): 157–173. <https://aclanthology.org/2024.tacl-1.9/>
2. Anthropic. "Prompt caching." Claude Platform documentation. <https://platform.claude.com/docs/en/build-with-claude/prompt-caching>
