# Chapter 20. A Prompt Edit Fixed One Case and Broke Forty

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), a harness's instructions are part of a **behavior bundle** versioned and released by the **F3 Release and Configuration Service**, and the **F4 Evaluation Service** runs evaluation sets and gates. This chapter addresses an instruction change that fixed a reported case and silently degraded many others. It makes prompts versioned code subject to an evaluation gate with protected slices, defines what counts as a regression, and provides an expedited path for urgent fixes that does not bypass the gate.

---

## 20.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

An operations manager escalated a case in which the agent had offered a goodwill credit to a customer whose delay was caused by the customer's own address error. The workflow engineer on duty added one sentence to the remedy harness's instructions: "Do not offer credits when the delay is attributable to the customer." The reported case, re-run, now produced the right remedy. The change was saved through the configuration console and took effect immediately.

Over the next week, sampled review showed that credits had nearly disappeared for a whole category of cases: delays where the carrier's records listed a "customer not available" reason, which the model now treated as "attributable to the customer," even though the policy treats a first failed delivery attempt as the carrier's responsibility when the customer was given no delivery window. Roughly forty reviewed cases had received a remedy the policy did not support. Nobody had run the evaluation set, and the configuration console allowed the change without one.

| Item | Detail |
| :--- | :--- |
| Symptom | A one-sentence instruction change fixed the reported case and changed behavior on a slice of other cases, producing incorrect remedies. |
| Expected behavior | Every instruction change is evaluated against a regression suite with protected slices before release, and released through a canary; regressions block the change. |
| Observed behavior | The change bypassed evaluation and release because instructions were editable live. |
| Business exposure | Systematically wrong remedies on a slice (here, missing credits customers were entitled to); erosion of trust in agent quality; the reported fix creates the next incident. |
| Urgency | High. |
| Accountable decision-maker | Order exception workflow owner, with the head of platform engineering for the release mechanism. |
| Recommended first action | Revert the instruction to the previous bundle version, identify affected cases since the change, and remove live editing of harness instructions in production. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F3 Release and Configuration Service; F4 Evaluation Service; X4 Agent Harness. |

---

## 20.2 Diagnosis

### 20.2.1 Reconstruction

```mermaid
sequenceDiagram
    autonumber
    participant OM as Operations manager
    participant WE as Workflow engineer
    participant CON as Configuration console
    participant X4 as X4 Harness (production)
    participant F4 as F4 Evaluation
    participant REV as Sampled review

    OM->>WE: escalation: credit offered for customer-caused delay
    WE->>WE: reproduce with the reported case
    WE->>CON: add instruction sentence
    CON->>X4: hot reload (no bundle version change)
    WE->>WE: re-run reported case: fixed
    Note over F4: Not invoked
    X4->>X4: production decisions under new instruction
    REV-->>OM: a week later: credits missing on "customer not available" slice
```

**Figure 20.1 Reconstruction.** The fix was validated on one case, the one it was written for.

### 20.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No gate on instruction changes** | Instructions could change in production without evaluation. | Change history shows a live edit with no associated evaluation run. | F3 change log; console audit. |
| **Evaluation set lacks the slice** | Even if run, the evaluation set would not have contained "customer not available" cases. | Slice coverage of the set. | F4 set metadata. |
| **Instruction scope too broad** | The sentence used a concept ("attributable to the customer") whose boundary the policy defines precisely and the instruction did not. | Comparison of instruction wording with policy clause text. | Harness content; S7. |
| **Instruction duplicated policy** | The harness restated a policy rule, so two versions of the rule could diverge. | Policy content in instructions. | X4 content ([Chapter 10](010-policy-retired-last-quarter.md) forbids this). |
| **Change not versioned** | Behavior changed without a bundle version, so decision records do not show which instruction produced them. | K3 records before and after carry the same bundle version. | F6. |
| **Nondeterminism masked the effect** | A single re-run of the reported case could have passed by chance. | Repeat runs of the reported case under both instructions. | Offline re-runs ([Chapter 25](025-same-input-different-decision.md)). |

All six were present. The fourth is easy to miss and important: the instruction tried to encode a policy rule in natural language inside the harness. Policy belongs in S7 and F2 (Chapters [3](003-credit-nobody-authorized.md) and [10](010-policy-retired-last-quarter.md)); the harness should direct the agent to apply the retrieved policy, not paraphrase it.

### 20.2.3 Finding the Affected Cases

Because the live edit did not change the bundle version, decision records cannot be filtered by version. The affected population must be bounded by time and by slice instead.

```sql
-- Decisions after the edit on the slice where behavior changed, compared with the same slice before
SELECT CASE WHEN d.decided_at >= :edit_time THEN 'after' ELSE 'before' END AS period,
       count(*) AS decisions,
       avg(CASE WHEN a.type = 'goodwill_credit' THEN 1.0 ELSE 0.0 END) AS credit_rate
FROM f6_decisions d
JOIN f6_evidence e ON e.decision_id = d.decision_id AND e.fact = 'shipment.failure_reason'
LEFT JOIN f6_actions a ON a.decision_id = d.decision_id AND a.type = 'goodwill_credit'
WHERE e.value = 'customer_not_available'
  AND d.decided_at BETWEEN :edit_time - interval '30 days' AND now()
GROUP BY 1;
```

A sharp change in the remedy rate on the slice at the edit time, with no change on other slices, confirms the attribution. Every decision on the slice after the edit is then reviewed against policy and remediated where needed ([Chapter 77](077-undo-yesterdays-decisions.md)).

---

## 20.3 Prescriptive Solution

### 20.3.1 Immediate Containment

1. Revert the harness instructions to the last released bundle version.
2. Disable live editing of harness content in production. All changes go through bundle releases.
3. Review and remediate decisions on the affected slice since the edit.
4. Address the original escalation properly: the customer-caused-delay case is a policy application question, handled by improving retrieval of the governing clause ([Chapter 12](012-right-document-wrong-paragraph.md)) or, if the policy is ambiguous, by asking the policy owner to clarify it.

### 20.3.2 Durable Fix: Prompts Are Code, Gated by Evaluation

**1. Instructions live in version control as part of the bundle.** Harness content (instructions, context recipe, schemas, guardrails) is stored in the workflow team's repository, reviewed like code, and released as a bundle version through F3. Production configuration is read-only for harness content.

**2. Every change runs the regression suite.** A change to any harness content triggers evaluation of every harness that includes it (shared instruction blocks can affect several harnesses) against the workflow's evaluation sets.

**3. Protected slices define what "regression" means.** The evaluation report is broken down by slice: exception type, remedy type, region, priority, and any slice that has been the subject of an incident. A change is a regression if any protected slice shows a statistically significant drop in correctness, or if any case produces a severe error ([Chapter 2](002-demo-agent-replace-workflow.md), section 2.3.2). An improvement on the reported case does not offset a regression elsewhere.

**4. Paired comparison with repeats.** The same cases run under the current and candidate bundles. Because model outputs vary between runs ([Chapter 25](025-same-input-different-decision.md)), each case runs several times under each bundle, and the comparison uses the per-case majority outcome or the per-case success rate. Discordant cases are listed for human review, because a regression report that names the cases that changed is far more useful than a score.

**5. Canary release.** Changes that pass the gate are released to a canary cohort with sampled review before general rollout ([Chapter 92](092-canary-healthy-outcomes-days-later.md)).

**6. An expedited path that keeps the gate.** Urgent fixes run a reduced gate: the protected slices most related to the change, plus all severe-error cases, with a smaller number of repeats. The full gate runs within an agreed period after release; if it fails, the change is reverted automatically.

```mermaid
flowchart LR
    PR["Change to harness content<br/>(pull request)"] --> REV["Code review:<br/>scope, policy paraphrase check"]
    REV --> AFF["Determine affected harnesses<br/>(shared blocks)"]
    AFF --> EVAL["F4: paired runs, current vs candidate,<br/>with repeats, by slice"]
    EVAL --> GATE{"Any protected slice<br/>significantly worse,<br/>or any severe error?"}
    GATE -- "yes" --> BLOCK["Block: report discordant cases"]
    GATE -- "no" --> BUNDLE["F3: new bundle version"]
    BUNDLE --> CAN["Canary with sampled review"]
    CAN --> GA["General rollout"]
    HOT["Urgent fix"] --> REDUCED["Reduced gate:<br/>related slices + severe set"]
    REDUCED --> BUNDLE2["F3: bundle version<br/>(flagged expedited)"]
    BUNDLE2 --> FULL["Full gate within agreed period"]
    FULL -- "fail" --> RB["Automatic rollback"]
```

**Figure 20.2 The change path for harness content.** There is no path from an edit to production that does not pass through evaluation and a bundle version.

### 20.3.3 How Large a Regression Can the Gate Detect?

A gate that cannot detect the regressions that matter gives false comfort. The detectable size depends on the number of cases per slice.

> **Calculated expectation, illustrative.** For a slice where the current bundle is correct on 95% of cases, the standard error of a proportion estimated from *n* cases is √(0.95 × 0.05 ÷ *n*). With *n* = 200, that is about 0.015, or 1.5 percentage points. A drop to 90% (5 points) is more than three standard errors and will usually be detected. A drop to 93% (2 points) is little more than one standard error and will often be missed. Paired designs detect smaller differences than this unpaired arithmetic suggests, because they remove case difficulty from the comparison, but the order of magnitude holds.

| Cases in slice | Standard error at 95% correct (calculated) | Drops reliably detectable (rough guide) |
| :--- | :--- | :--- |
| 50 | about 3.1 points | Only large drops (over about 9 points) |
| 200 | about 1.5 points | Drops of about 5 points or more |
| 800 | about 0.8 points | Drops of about 2–3 points or more |

The table guides investment: protected slices with high consequence need enough cases to detect the smallest regression leadership cares about. Slices too small to evaluate statistically should rely on the severe-error set (every case must pass) and on canary review.

### 20.3.4 Writing Instructions That Do Not Overreach

The incident's instruction was too broad because it paraphrased policy. Review of harness changes should apply a short checklist:

| Check | Question |
| :--- | :--- |
| Policy paraphrase | Does the change restate a policy rule? If so, fix retrieval or ask the policy owner instead |
| Undefined concepts | Does the change introduce a term ("attributable to the customer") whose boundary is not defined in the context? |
| Scope | Which cases could this sentence affect besides the reported one? List at least three |
| Conflict | Does it conflict with any existing instruction or policy clause? |
| Test | Is there a new evaluation case for the reported problem, and does it carry a slice label? |

### 20.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Slower fixes | A one-line fix now takes an evaluation run and a canary | Expedited path for urgent cases; fast evaluation infrastructure |
| Evaluation cost | Repeats across slices consume tokens | Budget evaluation like any production workload; cache unchanged results by bundle and case |
| Larger evaluation sets | Detecting small regressions needs many cases per slice | Prioritize high-consequence slices |
| Engineers lose the console | Live editing was convenient | Fast pipelines restore most of the convenience without the risk |

### 20.3.6 Residual Risk

- Slices not represented in the evaluation set are unprotected. Incidents add slices ([Chapter 91](091-postmortem-blamed-the-model.md)), but the first incident on a new slice still happens.
- The gate measures correctness against labels; label quality bounds what it can detect ([Chapter 40](040-cannot-tell-agent-better.md)).
- Judges used to score outputs can drift ([Chapter 41](041-judge-agrees-with-itself.md)).

### 20.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| The harness makes no consequential decisions (for example, drafting internal summaries) | A lighter gate (smaller sets, no repeats) is proportionate. |
| The fix is to remove an instruction that caused a severe error | Expedited path with immediate release, full gate after. |
| Evaluation infrastructure cannot run within the needed time | Invest in it; until then, require canary with full review for every change. |

### 20.3.8 The Decision Leadership Must Make

1. **No live edits** of harness content in production.
2. **Approve the definition of regression**: protected slices, significance level, and severe-error set, owned by the workflow owner.
3. **Fund evaluation capacity** so that the gate runs fast enough that engineers do not seek ways around it.

---

## 20.4 Engineering Execution

### 20.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Revert, disable live edit, remediate slice | Platform team; workflow team |
| 2 | Harness content in repository; production read-only | Platform team (F3); workflow team (content) |
| 3 | Shared-block dependency map for affected-harness detection | Platform team |
| 4 | Slice labels on evaluation cases; protected-slice list | Workflow team |
| 5 | Paired evaluation with repeats and slice report | Platform team (F4) |
| 6 | Gate rules and expedited path | Workflow owner with platform team |
| 7 | Review checklist in pull request template | Workflow team |

### 20.4.2 Pipeline Configuration

```yaml
# Release pipeline for harness content (F3 + F4)
on_change:
  paths: [harnesses/**, shared_blocks/**, context_recipes/**, schemas/**]
steps:
  - id: affected
    run: harness-deps --changed ${CHANGED_FILES}       # lists harnesses including changed blocks
  - id: evaluate
    for_each: ${affected.harnesses}
    run: f4-eval
    with:
      baseline_bundle: ${CURRENT_BUNDLE}
      candidate_bundle: ${CANDIDATE_BUNDLE}
      sets: [order-exception-e2e@v14, severe-errors@v6]
      repeats: 5
      report: by_slice
  - id: gate
    run: regression-gate
    with:
      protected_slices: config/protected_slices.yaml
      alpha: 0.05
      severe_error_tolerance: 0
  - id: bundle
    if: ${gate.passed}
    run: f3-bundle create --from ${CANDIDATE_BUNDLE}
  - id: canary
    run: f3-rollout canary --tenants tenant-a --priorities P2,P3 --review-sample 0.2
expedited:
  sets: [severe-errors@v6, related_slices_only]
  repeats: 3
  full_gate_within_hours: 48
  on_full_gate_failure: auto_rollback
```

### 20.4.3 Regression Gate

```python
"""Regression gate: per-slice paired comparison with repeats, plus severe-error check."""
from collections import defaultdict
from math import comb


def mcnemar_exact_p(b, c):
    n = b + c
    if n == 0:
        return 1.0
    k = min(b, c)
    return min(1.0, 2 * sum(comb(n, i) for i in range(k + 1)) / 2 ** n)


def case_outcome(runs):
    """Majority outcome across repeats (True = correct)."""
    return sum(runs) * 2 > len(runs)


def gate(results, protected_slices, alpha=0.05):
    """results: {case_id: {"slice": str, "severe_set": bool,
                           "baseline": [bool...], "candidate": [bool...]}}"""
    failures, report = [], defaultdict(lambda: {"b": 0, "c": 0, "n": 0, "discordant": []})
    for case_id, r in results.items():
        base, cand = case_outcome(r["baseline"]), case_outcome(r["candidate"])
        if r["severe_set"] and not cand:
            failures.append(f"severe-error case {case_id} fails under candidate")
        s = report[r["slice"]]
        s["n"] += 1
        if base and not cand:
            s["b"] += 1
            s["discordant"].append((case_id, "regressed"))
        elif cand and not base:
            s["c"] += 1
            s["discordant"].append((case_id, "improved"))
    for slice_name, s in report.items():
        p = mcnemar_exact_p(s["b"], s["c"])
        s["p"] = p
        if slice_name in protected_slices and s["b"] > s["c"] and p < alpha:
            failures.append(f"protected slice {slice_name} regressed (b={s['b']}, c={s['c']}, p={p:.4f})")
    return {"passed": not failures, "failures": failures, "by_slice": dict(report)}
```

The gate's report lists every discordant case, regressed and improved. Reviewers read the regressed cases before deciding anything; a regression on cases that were previously correct for the wrong reason is still a regression to understand, not to dismiss.

### 20.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Production harness content | Read-only; changes only through bundle releases |
| Canary | One tenant, lower priorities first, with an elevated review sample |
| Decision records | Carry bundle version, so any change's effect can be isolated in F6 |
| Automatic rollback | For expedited releases whose full gate fails |

Recovery from a regression found after general rollout: roll back the bundle ([Chapter 93](093-rollback-prompt-not-behavior.md)), query F6 by bundle version to identify affected decisions, remediate ([Chapter 77](077-undo-yesterdays-decisions.md)), and add the regressing cases to the evaluation set with slice labels ([Chapter 91](091-postmortem-blamed-the-model.md)).

---

## 20.5 Verification

### 20.5.1 Reproducible Test

A **seeded regression test** confirms the gate works. Prepare a candidate bundle with a deliberately harmful instruction (for example, the incident's sentence) and run it through the pipeline. The gate must block it and name the regressed slice and cases. Repeat with a harmless change to confirm the gate passes changes that do not regress. Run both whenever the gate logic, evaluation sets, or judges change.

### 20.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Live edits possible in production | None |
| Harness changes released without a gate run | None (audited from F3 history) |
| Seeded regression | Blocked, with the correct slice identified |
| Harmless change | Passes |
| Protected slice sizes | Each meets the minimum agreed for its consequence level, or is covered by the severe-error set |
| Expedited releases | Full gate completed within the agreed period in 100% of cases |

### 20.5.3 Sign-Off Evidence

- Pipeline configuration and audit showing no ungated harness releases.
- Seeded regression results.
- Protected-slice list with case counts and owners.
- Remediation report for the incident slice, verified in S6 (credits issued where policy entitles them).

### 20.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Remedy-type mix by slice after each bundle release | Shift beyond agreed band on any protected slice |
| Approval override rate by bundle version ([Chapter 2](002-demo-agent-replace-workflow.md)) | Rise after a release |
| Expedited releases outstanding full gate | Past the agreed period |
| Evaluation pipeline duration | Exceeds target (risk of engineers seeking bypasses) |

---

## 20.6 Leadership Directive

> **Directive: no harness change reaches production without passing the regression gate on protected slices.**
>
> **Owner:** Order exception workflow owner, with the head of platform engineering.
>
> **Deliver:** revert and remediation now; read-only production harness content, a slice-aware paired regression gate with repeats, an expedited path that keeps the gate, and a review checklist within one release cycle.
>
> **Evidence to bring to review:** the seeded regression result, the protected-slice list with case counts, and the audit of harness releases.
>
> **Escalate immediately if:** any harness change reaches production without a gate run; a protected slice is too small to detect the regressions leadership cares about; or evaluation runtime grows to the point where teams request exceptions.
