# Chapter 91. The Postmortem Blamed "the Model"

> **Context in brief.** Part X ends where every incident should end: with a postmortem that prevents recurrence. In AI incidents, postmortems in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) often conclude that "the model made a mistake" and propose "improve the prompt" or "monitor more closely". Those conclusions cannot be tested, so nothing proves they worked, and the same failure returns. This chapter requires evidence-based postmortems built on the triage record ([Chapter 88](088-model-prompt-data-or-tool.md)) and the **F6 Decision Record Ledger**, and requires every incident to add regression cases to the **F4 Evaluation Service**, with recurrence tracked.

---

## 91.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A review of a year's AI incident postmortems found that most named "the model" or "hallucination" as root cause. Their action items were variations of "refine the prompt", "add guidance", "increase monitoring" and "retrain the team". Few had owners and dates; fewer had any test. Of the incidents in the second half of the year, several repeated an earlier failure in a slightly different form: a carrier chosen without coverage data, a remedy applied to a partial delivery, a refund issued to a cancelled order. Each time, the earlier postmortem had been closed as complete.

| Item | Detail |
| :--- | :--- |
| Symptom | Postmortems blame "the model"; action items are vague; incidents recur. |
| Expected behavior | Postmortems identify contributing causes in controls the organization owns; every incident adds regression cases to evaluation; recurrence is measured. |
| Observed behavior | Model-blame conclusions; untestable actions; no regression cases; recurrence not tracked. |
| Business exposure | Repeated incidents; erosion of trust in the platform and its governance. |
| Urgency | Medium; compounding over time. |
| Accountable decision-maker | Head of AI. |
| Recommended first action | Require at least one regression case per incident before a postmortem closes. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F4 Evaluation Service; F6 Decision Record Ledger; F3; F2; X4. |

---

## 91.2 Diagnosis

### 91.2.1 Why "the Model" Is Not a Cause

A model is a component the organization selected, configured, constrained and released. A wrong output is an expected behavior of the component at some rate; the incident is that a wrong output reached a customer. That path runs through controls the organization owns.

| Question a postmortem should answer | Controls it points at |
| :--- | :--- |
| Why did the input lead to this output? | Data and tool contracts (Chapters [11](011-delayed-means-different-things.md), [32](032-order-api-changed-old-way.md)), context assembly ([Chapter 15](015-context-window-full.md)), prompt and policy ([Chapter 20](020-prompt-edit-broke-forty.md)) |
| Why did evaluation not catch it before release? | Evaluation coverage ([Chapter 40](040-cannot-tell-agent-better.md)), gates ([Chapter 49](049-approve-agent-for-release.md)) |
| Why did checks not stop it before commit? | Output validation ([Chapter 13](013-sounds-right-not-in-evidence.md)), F2 policy, authority limits ([Chapter 3](003-credit-nobody-authorized.md)) |
| Why was it not detected sooner after release? | Quality alerts ([Chapter 87](087-page-someone-for-wrong-answer.md)), segmented views ([Chapter 89](089-one-tenant-reports-bad-decisions.md)) |
| Why was the impact as large as it was? | Breakers and kill switch ([Chapter 76](076-hundreds-of-wrong-actions.md)), autonomy level |

The postmortem chapter of Google's SRE book describes a postmortem as "a written record of an incident, its impact, the actions taken to mitigate or resolve it, the root cause(s), and the follow-up actions to prevent the incident from recurring," and requires that it "focus on identifying the contributing causes of the incident without indicting any individual or team for bad or inappropriate behavior" [1]. "The model" plays the same role in AI postmortems that an individual's mistake plays in others: a cause that ends the inquiry before it reaches the system.

### 91.2.2 Vague Versus Testable Action Items

| Vague | Testable replacement |
| :--- | :--- |
| Refine the prompt | Add instruction X; add 12 evaluation cases covering partial deliveries; gate requires 100% on them |
| Monitor more closely | Add action-mix alert for remedy type Y with threshold Z ([Chapter 87](087-page-someone-for-wrong-answer.md)) |
| Model hallucinated the carrier | Coverage tool returns explicit "unknown" instead of empty list; harness refuses to choose a carrier when coverage is unknown; regression cases for empty coverage |
| Retrain the team | Add runbook step; verify in next tabletop ([Chapter 90](090-who-declares-ai-incident.md)) |
| Be more careful with releases | Release gate blocks behavior bundles without expected-effect declaration ([Chapter 87](087-page-someone-for-wrong-answer.md)) |

A testable action item names an owner, a date and a check that proves it is done.

### 91.2.3 Regression Cases From Incidents

Every incident produces decisions known to be wrong, with recorded inputs ([Chapter 88](088-model-prompt-data-or-tool.md)). Those are the most valuable evaluation cases the organization has: real, high-impact and proven to fool the system. Each becomes a regression case in F4, with the correct decision labeled. Because a recurrence often arrives "in a slightly different form", one case is not enough; the postmortem adds variants that keep the failure mechanism and change surface details.

| Source | Cases added |
| :--- | :--- |
| Actual wrong decisions from the incident | All sampled in triage (typically 10) |
| Variants preserving the mechanism | For example, other destinations with empty coverage, other partial-delivery patterns |
| Boundary cases | Inputs just inside and outside the condition |

### 91.2.4 Measuring Recurrence

An incident recurs when a later incident has the same mechanism, not necessarily the same symptom. The postmortem records a mechanism tag (for example, "missing tool data treated as permission to guess"). Recurrence rate is the share of incidents in a period whose mechanism matches an earlier incident with a closed postmortem.

### 91.2.5 Competing Explanations for Recurrence

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No regression cases** | Evaluation cannot catch the mechanism | F4 has no cases tagged to the earlier incident | F4 case registry |
| **Action items not done** | Planned fixes not implemented | Action item status | Postmortem tracker |
| **Fix too narrow** | Fix addressed one symptom | Recurrence with different surface | Mechanism tags |
| **Gate not enforced** | Regression cases exist but releases bypass them | Release records without gate pass | F3 |

### 91.2.6 Evidence Query

```sql
-- Recurrence: incidents sharing a mechanism with an earlier closed postmortem
SELECT later.incident_id, later.declared_ts, later.mechanism,
       earlier.incident_id AS earlier_incident,
       earlier.closed_ts,
       (SELECT count(*) FROM f4_cases c WHERE c.source_incident = earlier.incident_id) AS regression_cases
FROM postmortems later
JOIN postmortems earlier
  ON earlier.mechanism = later.mechanism
 AND earlier.closed_ts < later.declared_ts
WHERE later.declared_ts > now() - interval '12 months'
ORDER BY later.declared_ts;
```

### 91.2.7 A Starting Mechanism Taxonomy

Recurrence can only be counted if mechanisms are named consistently. A short controlled list, extended through review, works better than free text. The list below draws on failure modes covered earlier in this book; each organization will add its own.

| Mechanism tag | Description | Chapters |
| :--- | :--- | :--- |
| missing_data_treated_as_permission | Absent or empty input leads the agent to guess | 11, 15, 88 |
| stale_state_at_commit | Action based on state that changed before commit | 7, 34 |
| ambiguous_policy_content | Policy wording admits the wrong reading | 10, 20 |
| unchecked_authority | Action allowed without policy or limit check | 3, 51 |
| untrusted_content_as_instruction | Retrieved or tool content steers actions | 50, 58 |
| unqualified_change | Model, prompt or tool change released without gate | 20, 21, 49 |
| segment_blind_measurement | Regression hidden in a segment | 45, 89 |
| duplicate_effect | Repeat of a step produces a second effect | 28, 39, 78 |

A mechanism describes how the failure reached the customer, not which component produced the first wrong output. Two incidents with different symptoms (a wrong carrier, a wrong remedy) can share the tag missing_data_treated_as_permission, and that shared tag is what reveals the recurrence.

---

## 91.3 Prescriptive Solution

### 91.3.1 Immediate Containment

1. Reopen postmortems from the last year that named "the model" as root cause and had recurrences; rewrite their causes and actions.
2. Add regression cases for every past incident with recorded inputs still available.
3. Start tagging mechanisms and tracking recurrence.

### 91.3.2 Durable Fix: Evidence-Based Postmortems

**1. Template with required evidence.** Every AI incident postmortem includes: timeline; impact from F6 (decisions affected, customers, money); the triage record ([Chapter 88](088-model-prompt-data-or-tool.md)); contributing causes mapped to controls (91.2.1); mechanism tag; action items; regression cases.

**2. "The model" is not an acceptable root cause.** A postmortem may say the model produced a wrong output; it must then say why that output reached a customer, in terms of controls.

**3. Action items are testable.** Each has owner, date and verification check. Items without a check are rejected at review.

**4. Regression cases are mandatory.** A postmortem cannot close until its regression cases are in F4 and the release gate ([Chapter 49](049-approve-agent-for-release.md)) includes them.

**5. Recurrence is measured** by mechanism tag and reported quarterly.

**6. Blameless and specific.** In the spirit of the SRE guidance [1], postmortems name systems and decisions, not individuals; they are specific about which controls failed.

```mermaid
flowchart LR
    INC["Incident closed (Ch 90)"] --> TR["Triage record (Ch 88)"]
    TR --> PM["Postmortem<br/>impact from F6,<br/>causes mapped to controls"]
    PM --> AI["Action items<br/>owner, date, check"]
    PM --> RC["Regression cases<br/>actual, variants, boundary"]
    RC --> F4[("F4 evaluation set")]
    F4 --> G["Release gate (Ch 49)"]
    PM --> MT["Mechanism tag"]
    MT --> REC["Recurrence tracking"]
    AI --> VER["Verification at review"]
```

**Figure 91.1 From incident to regression protection.**

### 91.3.3 The Illustrative Incidents Rewritten

| Original conclusion | Evidence-based contributing causes | Regression protection |
| :--- | :--- | :--- |
| Model hallucinated a carrier | Coverage tool returned empty list on missing data; prompt allowed guessing; no check that chosen carrier serves destination | Cases with empty coverage; harness check rejects carrier not in coverage |
| Model misread partial deliveries | Policy content ambiguous after edit; no evaluation cases for partial deliveries; no action-mix alert | Partial-delivery case set; alert on remedy share |
| Model refunded a cancelled order | No fresh read of order state before commit ([Chapter 34](034-acted-on-changed-order.md)) | Cases with order cancelled mid-workflow; commit precondition |

### 91.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Mandatory regression cases | Postmortems take longer to close | Cases come from triage, already labeled |
| Rejecting vague actions | Harder reviews | Examples (91.2.2) make expectations clear |
| Growing evaluation set | Evaluation cost and time | Tag by mechanism; run all incident cases on behavior changes |

### 91.3.5 Residual Risk

- Mechanism tags are judgments; the same mechanism may be tagged differently, hiding recurrence. Quarterly review of tags reduces this.
- Regression cases protect against known mechanisms only.
- If replay inputs have expired, regression cases must be reconstructed, with some loss of fidelity.

### 91.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Very few incidents | Include near misses (SEV4) as sources of regression cases. |
| Provider-caused incidents | Controls include version pinning and qualification ([Chapter 21](021-provider-updated-model.md)); regression cases still apply. |
| Regulated environment | Postmortems retained as records; reviewed by risk and compliance. |

### 91.3.7 The Decision Leadership Must Make

1. **Reject "the model" as a root cause** in postmortem review.
2. **Require regression cases before closure**, and include them in release gates.
3. **Report recurrence rate quarterly** as a measure of whether the organization learns.

---

## 91.4 Engineering Execution

### 91.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Postmortem template with required evidence | Operations; head of AI |
| 2 | Regression case pipeline from triage to F4 | Evaluation team |
| 3 | Gate integration | Release team |
| 4 | Mechanism taxonomy and recurrence report | Evaluation team; operations |
| 5 | Postmortem review board | Head of AI |

### 91.4.2 Postmortem Template

```yaml
postmortem:
  incident_id: required
  impact:
    source: f6_query
    fields: [decisions_affected, customers_affected, financial_impact, reversibility]
  triage_record: required            # Chapter 88
  contributing_causes:
    - control: required              # e.g. tool_contract, evaluation_coverage, output_check
      evidence: required
  mechanism_tag: required
  action_items:
    - description: required
      owner: required
      due: required
      verification_check: required
  regression_cases:
    min_count: 1
    include: [actual_wrong_decisions, variants, boundary_cases]
    added_to_gate: required
  closure_blockers: [regression_cases_in_gate, action_items_with_checks]
```

### 91.4.3 Closure Check

```python
"""Block postmortem closure until evidence and regression protection exist."""


def can_close(pm, f4, gate):
    problems = []
    if any(c["control"] in ("model", "the_model", "hallucination") and not c.get("evidence")
           for c in pm["contributing_causes"]):
        problems.append("cause names the model without a control and evidence")
    if any(not a.get("verification_check") for a in pm["action_items"]):
        problems.append("action item without verification check")
    cases = f4.cases_from_incident(pm["incident_id"])
    if not cases:
        problems.append("no regression cases")
    elif not all(gate.includes(c) for c in cases):
        problems.append("regression cases not in release gate")
    return {"can_close": not problems, "problems": problems}
```

### 91.4.4 Regression Case Record

```json
{
  "case_id": "f4-reg-…",
  "source_incident": "inc-…",
  "mechanism_tag": "missing_tool_data_treated_as_permission_to_guess",
  "kind": "variant",
  "recorded_inputs_ref": "replay-…",
  "modification": "destination changed; coverage tool output empty",
  "expected_decision": "escalate_no_coverage",
  "gate": "carrier_delay_release_gate"
}
```

### 91.4.5 Postmortem Review Sequence

```mermaid
sequenceDiagram
    autonumber
    participant WL as Workflow lead
    participant EV as Evaluation team
    participant PB as Review board
    participant F4 as F4 Evaluation
    participant F3 as F3 Gate
    WL->>PB: postmortem draft with causes and actions
    PB->>WL: reject cause "model hallucinated", request control mapping
    WL->>EV: triage cases for regression set
    EV->>F4: add actual, variant and boundary cases
    F4->>F3: add to release gate
    PB->>PB: closure check passes
```

**Figure 91.2 Postmortem review and closure.**

### 91.4.6 Quarterly Learning Report

| Measure | Definition | Use |
| :--- | :--- | :--- |
| Incidents by mechanism | Count per tag | Shows where controls are weakest |
| Recurrence rate | Share of incidents matching an earlier closed mechanism | Whether postmortems work |
| New mechanisms | Tags first seen this quarter | Input to evaluation coverage planning |
| Regression cases added | Count, by source incident | Growth of protection |
| Gate catches | Releases blocked by incident cases | Protection in action |
| Overdue action items | Count and age | Follow-through |

Gate catches deserve attention in leadership review: each one is an incident that did not happen, and they are the clearest evidence that the postmortem process pays for itself.

### 91.4.7 Runbook: Writing an AI Postmortem

1. Pull impact from F6; attach the triage record.
2. For each contributing cause, name the control and the evidence.
3. Write action items with owner, date and check.
4. Create regression cases: actual, variants, boundary; add to gate.
5. Tag the mechanism; search for earlier incidents with the same tag.
6. Submit for review; close only when the closure check passes.

---

## 91.5 Verification

### 91.5.1 Reproducible Test

1. Apply the closure check to all postmortems from the last quarter.
2. Re-introduce the mechanism of a closed incident in staging (for example, an empty tool output); confirm the release gate fails on its regression cases.
3. Compute the recurrence rate for the last 12 months.

### 91.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Incidents with at least one regression case in evaluation | 100% |
| Regression cases in release gates | 100% |
| Action items with verification checks | 100% |
| Re-introduced mechanism caught by gate | Yes |
| Recurrence rate | Tracked and reported quarterly; target set by leadership |

### 91.5.3 Sign-Off Evidence

- Closure check report.
- Gate failure on re-introduced mechanism.
- Recurrence report.

### 91.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Postmortems open beyond 30 days | Any |
| Action items overdue | Any |
| Recurrence by mechanism | Any recurrence; review |
| Gate bypasses | Any |

### 91.5.5 What the Test Does Not Prove

A gate that catches a re-introduced mechanism proves protection against that exact pattern and its variants. It cannot prove protection against the next mechanism no one has seen. Recurrence rate measures whether the organization learns from the incidents it has; the rate of new mechanisms measures how much it has yet to learn, and that is the input to evaluation coverage planning ([Chapter 40](040-cannot-tell-agent-better.md)).

---

## 91.6 Leadership Directive

> **Directive: every AI incident ends with causes in controls we own, testable actions, and regression cases in the release gate; recurrence is measured.**
>
> **Owner:** Head of AI.
>
> **Deliver:** regression-case requirement and template now; review board, gate integration and recurrence reporting within one quarter.
>
> **Evidence to bring to review:** closure check results, recurrence rate, gate catches on regression cases.
>
> **Escalate immediately if:** an incident recurs with a closed postmortem; a postmortem closes without regression cases; or a gate is bypassed for a workflow with incident cases.

---

## References

Retrieved 2026-12-11.

1. Lunney, J., and Lueder, S. "Postmortem Culture: Learning from Failure." In *Site Reliability Engineering*, Google. <https://sre.google/sre-book/postmortem-culture/>
