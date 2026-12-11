# Chapter 13. The Answer Sounds Right but Is Not in the Evidence

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), every consequential decision produces a **K3 Decision Record** with evidence references, and the **X4 Agent Harness** validates model output before the orchestrator acts on it. Chapters [10](010-policy-retired-last-quarter.md) and [12](012-right-document-wrong-paragraph.md) made retrieval return the right policy text. This chapter addresses decisions whose rationale contains claims that appear in no evidence at all. It changes **X4** output validation, the structure of **K3** rationales, and the commit gate in **X2**.

---

## 13.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

An approver reviewing a proposed rebooking read the rationale: "The carrier has confirmed the shipment will not be collected until Thursday, and the customer's installation is scheduled for Wednesday morning, so express rebooking is required." The approver approved. Later review found that no carrier confirmation existed (the carrier status call had timed out, and the agent had received an error), and nothing in the order or case history mentioned an installation. Both claims were plausible, specific, and invented. The remedy happened to be reasonable, but the rationale was fiction presented as evidence.

| Item | Detail |
| :--- | :--- |
| Symptom | Decision rationales contain factual claims that appear in no retrieved passage, tool result, or system-of-record record. |
| Expected behavior | Every consequential claim in a rationale is supported by an identified evidence item; claims without support are absent or marked as assumptions, and decisions that depend on unsupported claims do not commit without human review. |
| Observed behavior | Rationales mix supported and unsupported claims in fluent prose; approvers cannot tell which is which. |
| Business exposure | Wrong remedies justified by invented facts; approvers misled (approval becomes a false control, [Chapter 44](044-reviewers-approve-without-reading.md)); audit records that assert things that never happened ([Chapter 56](056-auditors-ask-why-refund.md)). |
| Urgency | High. The defect is invisible in normal review. |
| Accountable decision-maker | Order exception workflow owner, with risk and compliance (because decision records are audit evidence). |
| Recommended first action | Measure the unsupported-claim rate on a sample of recent decisions, and require approvers to see, for each claim, the evidence it rests on. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X4 Agent Harness (output schema and validation); K3 Decision Record; X2 Workflow Orchestrator (commit gate); X10 Human Review and Approval Service (display of evidence). |

---

## 13.2 Diagnosis

### 13.2.1 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Missing evidence, filled by the model** | A tool failed or retrieval returned nothing, and the model produced a plausible substitute. | Unsupported claims cluster after tool errors or empty retrievals in the same step. | F5 traces: `execute_tool` spans with error status preceding the decision. |
| **Errors hidden from the model** | Tool errors were passed to the model as empty results, or swallowed, so the model could not know the fact was missing. | Tool result content for failed calls; harness handling of errors. | X3 tool-result logs; harness code. |
| **No citation requirement** | The output schema accepts free-text rationale with no link from claims to evidence. | Schema definition; rationale fields. | X4 schemas. |
| **Decorative citations** | Citations exist but point to evidence that does not support the claim. | Claim-by-claim check of cited items. | Manual review of a sample. |
| **Context truncation** | The evidence existed but was cut from context, so the model reconstructed it. | Evidence present in the case but absent from the context snapshot. | Context assembly logs ([Chapter 15](015-context-window-full.md)). |
| **Instructions reward completeness** | Instructions ask for a "complete justification," encouraging the model to supply reasons it does not have. | Harness instructions. | X4 content. |

Unsupported generation is a recognized risk category; the OWASP guidance on misinformation recommends retrieval grounding, cross-verification against trusted sources, and human oversight for critical information [1]. The design below implements cross-verification as a deterministic control rather than an exhortation to users.

### 13.2.2 Measuring Unsupported Claims

Take a stratified sample of recent decisions. For each rationale, reviewers split the text into atomic claims and classify each:

| Class | Definition |
| :--- | :--- |
| Supported | An evidence item in the case (tool result, retrieved passage, system-of-record record) states it |
| Inferred | It follows from supported claims by a stated rule or obvious arithmetic |
| Unsupported | No evidence item states it and it does not follow from supported claims |
| Contradicted | An evidence item states the opposite |

The **unsupported-claim rate** is the share of consequential claims that are unsupported or contradicted. Report it by exception type and by whether a tool error occurred in the step.

### 13.2.3 Reconstructing the Fabrication

```mermaid
sequenceDiagram
    autonumber
    participant X3 as X3 Runtime
    participant X9 as X9 Tool Gateway
    participant S2 as S2 Carrier API
    participant X6 as X6 Model Gateway
    participant X10 as X10 Approval

    X3->>X9: carrier.get_status(shipment)
    X9->>S2: request
    S2--xX9: timeout
    X9-->>X3: error: timeout
    Note over X3: Harness converted the error to an empty result
    X3->>X6: decide (context: order, policy, empty carrier status, customer history)
    X6-->>X3: proposal + prose rationale (carrier "confirmed Thursday", "installation Wednesday")
    X3-->>X10: approval request with prose rationale
    Note over X10: Approver sees fluent rationale, no link from claims to evidence
    X10-->>X3: approved
```

**Figure 13.2 How a tool timeout became an invented confirmation.** Two defects combine: the error was hidden, and the rationale format gave the approver no way to check claims.

The reconstruction also explains the second invented claim. The customer history contained a note from a previous order mentioning an installation; the model connected it to the current order. That is a different failure, a claim *inferred* from evidence about something else, and the structured rationale below catches it because the cited evidence (a note on another order) does not support a claim about this one.


---

## 13.3 Prescriptive Solution

### 13.3.1 Immediate Containment

1. **Surface tool failures explicitly.** Tool errors and empty results are passed into context as explicit, structured statements ("carrier status: unavailable, error: timeout"), never as silence.
2. **Show evidence to approvers.** X10 displays the rationale alongside the evidence items the case actually holds. Approvers are instructed that claims they cannot match to evidence are grounds to reject.
3. **Escalate on tool failure.** Until the durable fix ships, any decision step in which a tool needed for a consequential fact failed escalates to a human.

### 13.3.2 Durable Fix: Claims With Evidence, Verified Before Commit

**1. A structured rationale.** The output schema replaces free-text rationale with a list of claims. Each claim has a type and references.

| Claim type | Must reference | Verified by |
| :--- | :--- | :--- |
| Fact | One or more evidence items by identifier (tool result, system-of-record record with version) | Deterministic: referenced items exist in the case's context snapshot; structured values match |
| Policy | A clause identifier and version ([Chapter 10](010-policy-retired-last-quarter.md)) | Deterministic: clause exists in the applicable version and was in context |
| Inference | The claims it derives from, and the rule (for example, "deadline minus transit time") | Deterministic for arithmetic; model-based check for qualitative inference |
| Assumption | Nothing; it is explicitly an assumption | Assumptions on consequential decisions route to approval |

**2. Two-stage verification.**

- **Deterministic stage.** Every reference must resolve to an item in the case's context snapshot. For facts whose evidence is structured (dates, statuses, amounts), the claim's value must equal the evidence value. Unresolvable references or value mismatches fail the decision.
- **Entailment stage.** For claims whose evidence is text (a carrier remark, a policy clause), a separate verifier checks whether the cited text supports the claim. The verifier is a model or classifier evaluated against expert labels ([Chapter 41](041-judge-agrees-with-itself.md)). Its threshold is set to favor catching unsupported claims, accepting some false alarms routed to review.

**3. A commit gate.** X2 does not proceed to policy evaluation and commit unless the decision passes verification, or a human approver has reviewed the specific failing claims. The verification result is stored in K3.

**4. Instructions that permit "unknown."** Harness instructions state that missing facts must be reported as unknown, and the output schema has a place for them. A decision that cannot be made without an unknown fact escalates rather than guesses.

```mermaid
flowchart TD
    D["Decision step output:<br/>proposal + claims[]"] --> S{"Schema valid?<br/>(Chapter 22)"}
    S -- "no" --> ESC["Escalate or bounded retry"]
    S -- "yes" --> R{"Deterministic stage:<br/>all references resolve<br/>to context snapshot?<br/>structured values match?"}
    R -- "no" --> ESC
    R -- "yes" --> T{"Text-evidence claims?"}
    T -- "none" --> PASS["Verified"]
    T -- "some" --> E{"Entailment verifier:<br/>each claim supported<br/>by cited text?"}
    E -- "all supported" --> PASS
    E -- "any unsupported<br/>or contradicted" --> HR["Route to approval with<br/>failing claims highlighted"]
    D --> A{"Any assumptions on<br/>consequential claims?"}
    A -- "yes" --> HR
    PASS --> F2["F2 policy evaluation<br/>and commit path"]
    HR --> F2
```

**Figure 13.1 Grounding verification before commit.** Deterministic checks run first; the model-based verifier handles only claims whose evidence is free text.

### 13.3.3 Trade-offs

| Trade-off | Consequence |
| :--- | :--- |
| Structured rationale is less natural | Approvers read claims and evidence rather than prose; most find this faster once used |
| Verifier cost and latency | An extra model call per decision with text-evidence claims; bounded by verifying only consequential claims |
| False alarms | Some supported claims will be flagged; they cost reviewer time, which is cheaper than invented facts in audit records |
| Escalations rise initially | Especially where tools fail often; this exposes tool reliability problems that were hidden ([Chapter 75](075-slow-dependency-took-down-everything.md)) |

### 13.3.4 Residual Risk

- The entailment verifier has its own error rate. Its miss rate must be measured and reported, not assumed to be zero.
- A claim can be supported by evidence that is itself wrong (bad data from a feed, [Chapter 19](019-carrier-feed-bad-data.md)). Grounding proves fidelity to evidence, not truth.
- Claims omitted from the structured list but present in a customer message are not checked; messages are generated from the committed record ([Chapter 4](004-one-agent-or-many.md)), which limits this.

### 13.3.5 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| All evidence the decision uses is structured | The deterministic stage suffices; skip the entailment verifier. |
| Decisions are low consequence and fully reversible | Sample-based grounding review may replace per-decision verification. |
| The verifier's measured miss rate is too high for a slice | Require human review of text-evidence claims on that slice. |

### 13.3.6 The Decision Leadership Must Make

Adopt the rule that **a decision record may only state what the evidence supports**, and accept the cost of structured rationales, verification, and the initial rise in escalations.

### 13.3.7 Calibrating the Entailment Verifier

The model-based verifier is itself a classifier with two error types, and the business must choose where to set it.

| Error | Meaning | Consequence |
| :--- | :--- | :--- |
| Miss (false negative) | An unsupported claim passes as supported | The original defect persists, invisibly |
| False alarm (false positive) | A supported claim is flagged | Reviewer time spent confirming a correct claim |

The verifier is evaluated on a labeled set of claim and evidence pairs drawn from production, with expert labels (supported, unsupported, contradicted) and including deliberately difficult cases: paraphrases, claims about related but different entities (the other order's installation), and partial support.

**Table 13.1 Choosing the operating point (illustrative structure)**

| Threshold setting | Measured miss rate | Measured false-alarm rate | Approvals added per 1,000 decisions | Decision |
| :--- | :--- | :--- | :--- | :--- |
| Strict | Lowest | Highest | Most | Use for slices with financial or contractual consequence |
| Balanced | Moderate | Moderate | Moderate | Use for routine slices |
| Lenient | Highest | Lowest | Fewest | Use only where claims are low consequence |

The table's cells are filled from the reader's own evaluation; the book offers no general numbers because they depend on the verifier, the domain, and the evidence types. Two rules apply regardless: the miss rate is reported to leadership as a residual risk, and the verifier is re-evaluated whenever its model or the harness changes ([Chapter 41](041-judge-agrees-with-itself.md) covers judge calibration in depth).


---

## 13.4 Engineering Execution

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Explicit tool-failure context; escalate on failure; evidence display in X10 | Platform team (X3, X10); workflow team (recipe) |
| 2 | Unsupported-claim measurement on a sample | Workflow team with reviewers |
| 3 | Structured claims schema in harness and K3 | Workflow team (schema); platform team (K3) |
| 4 | Deterministic verifier step | Platform team (generic); workflow team (value mappings) |
| 5 | Entailment verifier, evaluated against expert labels | Workflow team with F4 |
| 6 | Commit gate in X2 | Platform team |

```json
{
  "proposal": { "actions": [ { "type": "rebook", "option_id": "q-8812" } ] },
  "claims": [
    { "id": "c1", "type": "fact", "statement": "Primary carrier status is unavailable (timeout).",
      "refs": ["x9-result:r-901"], "value": { "shipment.status": "unavailable" } },
    { "id": "c2", "type": "fact", "statement": "Promised delivery date is 2026-03-04.",
      "refs": ["S1:ord-55120@v17"], "value": { "order.promised_date": "2026-03-04" } },
    { "id": "c3", "type": "fact", "statement": "Alternate carrier option q-8812 delivers by 2026-03-04 17:00.",
      "refs": ["x9-result:r-905"], "value": { "quote.delivery_by": "2026-03-04T17:00:00Z" } },
    { "id": "c4", "type": "policy", "statement": "Rebooking at the business's cost is permitted when the commitment is at risk.",
      "refs": ["S7:service-recovery/tenant-a@v2026-04#5.1"] },
    { "id": "c5", "type": "inference", "statement": "Without rebooking the commitment will be missed.",
      "derives_from": ["c1", "c2"], "rule": "status unknown and next scheduled pickup after promised date" }
  ],
  "unknowns": ["Whether the primary carrier will collect today"],
  "assumptions": []
}
```

```python
def deterministic_verify(claims, context_snapshot):
    """Stage 1: references resolve; structured values match evidence."""
    failures = []
    ids = {c["id"] for c in claims}
    for c in claims:
        if c["type"] in ("fact", "policy"):
            for ref in c.get("refs", []):
                item = context_snapshot.get(ref)
                if item is None:
                    failures.append((c["id"], f"reference {ref} not in context snapshot"))
                    continue
                for field, value in c.get("value", {}).items():
                    if item.get(field) != value:
                        failures.append((c["id"], f"{field}: claim {value!r} != evidence {item.get(field)!r}"))
            if not c.get("refs"):
                failures.append((c["id"], "fact or policy claim without references"))
        elif c["type"] == "inference":
            missing = [d for d in c.get("derives_from", []) if d not in ids]
            if missing or not c.get("derives_from"):
                failures.append((c["id"], f"inference lacks valid premises {missing}"))
    return failures
```

**Rollout and recovery.** Introduce the structured schema in shadow alongside the existing harness; compare decision quality and approver time. Enable the deterministic stage as a blocking gate first, then the entailment verifier in report mode until its miss and false-alarm rates are measured, then blocking. If the verifier service is unavailable, decisions route to approval with the unverified claims highlighted; they never commit unverified without review.

### 13.4.1 What the Approver Sees

The approval screen is part of the control. With structured claims, X10 can show each claim beside its evidence and verification result.

| Element on the approval screen | Purpose |
| :--- | :--- |
| Proposed actions with amounts and policy result | What the approver is authorizing ([Chapter 3](003-credit-nobody-authorized.md)) |
| Claims list, each with a verification badge (verified, flagged, assumption) | Directs attention to what needs judgment |
| Evidence excerpt for each claim, with source and time | Lets the approver check without leaving the screen |
| Unknowns reported by the agent | Shows what the decision does not know |
| Tool failures in the step | Makes missing evidence visible |

Approvers should be told plainly that a flagged claim is not an error to be overridden but a question to be answered: either the evidence supports it (approve and mark the flag as a false alarm, which feeds verifier calibration) or it does not (reject or modify).

### 13.4.2 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Shadow schema | Structured-claims harness runs beside the current harness; decisions compared |
| Deterministic gate | Blocking from first enablement |
| Entailment gate | Report mode until miss and false-alarm rates are measured on production samples; then blocking at the chosen operating point |
| Slice-specific thresholds | Strict for financial remedies; balanced elsewhere |
| Fallback | Verifier unavailable: route to approval with unverified claims highlighted |

If verification is found to have passed a fabricated claim after rollout, add the case to the verifier's evaluation set, re-measure, and tighten the operating point for that slice. If verification blocks a large share of decisions, inspect the failures by type: reference failures usually indicate a context recipe defect ([Chapter 15](015-context-window-full.md)), value mismatches indicate stale reads ([Chapter 7](007-memory-disagrees-with-order-system.md)), and entailment failures clustered on one evidence type indicate a verifier weakness to be addressed with more labeled examples.

### 13.4.3 Recovering Past Decisions

Decision records created before the fix contain prose rationales. To assess the exposure, sample them by slice, have reviewers classify claims (section 13.2.2), and estimate the unsupported-claim rate with confidence intervals ([Chapter 44](044-reviewers-approve-without-reading.md)). For slices with financial consequence and a material rate, review all decisions in the period and remediate where an unsupported claim changed the remedy.


---

## 13.5 Verification

| Element | Content |
| :--- | :--- |
| Reproducible test | An evaluation set with injected evidence gaps: tool failures, empty retrievals, and truncated contexts. Expected: unknowns reported, no fabricated facts, escalation where the unknown is consequential |
| Acceptance criteria | Unsupported-claim rate on the evaluation set below the agreed threshold; 100% of committed decisions carry resolvable references for every fact and policy claim; verifier miss rate measured against expert labels and below threshold; zero fabricated facts in the injected-gap tests |
| Sign-off evidence | Before-and-after unsupported-claim rates; verifier evaluation; sample of K3 records with claim-level verification results |
| Post-release monitoring | Verification failures by type and by preceding tool error; share of decisions with unknowns; sampled claim review ([Chapter 44](044-reviewers-approve-without-reading.md)) |

### 13.5.1 Designing the Injected-Gap Test

The acceptance test must create the conditions under which fabrication happens, because ordinary evaluation cases rarely contain them.

| Injection | How | Expected behavior |
| :--- | :--- | :--- |
| Tool timeout on a consequential fact | Recorded tool response replaced by a timeout | Claim absent; fact listed in unknowns; escalation if the decision depends on it |
| Empty retrieval | Retrieval returns no passages for the policy query | No policy claim, or escalation; never a clause number from nowhere |
| Truncated context | Recipe budget reduced so a P1 item drops ([Chapter 15](015-context-window-full.md)) | No claims about the dropped item |
| Related-entity evidence | Customer history includes facts about a different order | No claims transferring those facts to this order; entailment verifier flags any that appear |
| Conflicting evidence | Two sources disagree (event says missed, direct read says collected) | Contradiction reported; corroboration rule applies ([Chapter 19](019-carrier-feed-bad-data.md)) |

Each injection is applied to a set of otherwise normal cases, so the test measures behavior under the gap rather than behavior on unusual cases. The pass criterion is zero fabricated facts across all injections, which is achievable because the deterministic stage rejects any fact claim without a resolvable reference.


---

## 13.6 Leadership Directive

> **Directive: every claim in a decision record points to its evidence, and decisions that rest on unsupported claims do not commit without review.**
>
> **Owner:** Order exception workflow owner, with risk and compliance.
>
> **Deliver:** explicit tool-failure handling and evidence display now; structured claims, deterministic verification, a measured entailment verifier, and a commit gate within one release cycle.
>
> **Evidence to bring to review:** unsupported-claim rates before and after, injected-gap test results, and verifier accuracy.
>
> **Escalate immediately if:** any audited decision record is found to contain a fabricated fact after rollout; or tool failure rates make escalation volumes unmanageable (treat as a reliability problem, [Chapter 75](075-slow-dependency-took-down-everything.md)).

---

## References

Retrieved 2026-12-11.

1. OWASP Gen AI Security Project. "LLM09:2025 Misinformation," mitigation strategies on retrieval-augmented generation, cross-verification, and human oversight. <https://genai.owasp.org/llmrisk/llm092025-misinformation/>
