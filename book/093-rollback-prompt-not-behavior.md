# Chapter 93. Rolling Back the Prompt Did Not Roll Back the Behavior

> **Context in brief.** An agent's behavior in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) is produced by many parts together: prompt, policy rules, tool definitions, retrieval configuration, model route, harness version and thresholds. [Chapter 1](001-enterprise-agent-fleet-platform.md) called the versioned set a behavior bundle, managed by the **F3 Release and Configuration Service**. Teams under pressure roll back the part they suspect, usually the prompt, and are surprised when behavior does not return. This chapter requires complete bundles that are versioned and rolled back as a unit, identifies what lives outside the bundle and therefore survives a rollback, and defines replay as the proof that behavior has returned.

---

## 93.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A release changed the remedy prompt, and remedies became too generous (the incident of [Chapter 87](087-page-someone-for-wrong-answer.md)). The on-call engineer rolled back the prompt to the previous version. Behavior did not return. The same release had also changed a tool definition to add a "goodwill" parameter, lowered a confidence threshold for auto-approval, and switched the model route from a pinned version to the provider's floating alias, which had since been updated. The prompt rollback restored one of four changes. A second rollback attempt restored the tool definition and threshold, but the model alias still pointed to the new model, and agent memory (X8) now held hints written during the bad period, such as "this customer accepted full refund". Behavior returned only partly, and nobody could say how far.

| Item | Detail |
| :--- | :--- |
| Symptom | Rolling back one component does not restore previous behavior. |
| Expected behavior | A complete behavior bundle is rolled back as a unit; components outside the bundle are known and handled; replay confirms behavior matches the pre-release version. |
| Observed behavior | Components versioned separately; floating model alias; memory written by the bad version persisted. |
| Business exposure | Extended incidents; uncertainty about whether a fix worked. |
| Urgency | High; rollback is the primary containment tool in every quality incident. |
| Accountable decision-maker | Head of AI platform engineering. |
| Recommended first action | Define the bundle manifest; pin every component by version or content hash. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F3 Release and Configuration Service; X4 Harness; X6 Model Gateway; X8 Memory; X9; F2. |

---

## 93.2 Diagnosis

### 93.2.1 What Produces Behavior

| Component | In the bundle? | Survives a bundle rollback if outside |
| :--- | :--- | :--- |
| System prompt and instructions | Yes | — |
| Few-shot examples | Yes | — |
| Tool definitions (K2 descriptions, parameters) | Yes | — |
| Policy rules and thresholds (F2) | Yes | — |
| Retrieval configuration (chunking, ranking, filters) | Yes | — |
| Model route and pinned version | Yes, if pinned | Floating alias keeps new model |
| Harness version | Yes | — |
| Retrieval corpus content | No (data) | Content changes persist |
| Agent memory (X8) | No (state) | Hints written by new version persist |
| Tenant configuration | No (tenant-owned) | Persists |
| Tool implementations behind X9 | No (separate services) | Persist; versioned by their owners |
| In-flight workflows | Pinned to their bundle version | Continue on the version they started with, unless migrated |

The bundle covers what the release team controls and can version as a unit. Everything else is either data, state or another team's service, and a rollback plan must name how each is handled.

### 93.2.2 Why Partial Rollback Fails

Components interact. A prompt written for a tool with a "goodwill" parameter behaves differently when the tool lacks it; a threshold tuned for one model is wrong for another. Rolling back one component produces a combination that never existed before and was never evaluated. The safe states are the bundles that were evaluated and released, so rollback means returning to one of those, whole.

```mermaid
flowchart LR
    subgraph B14["Bundle v14 (evaluated)"]
        P14["Prompt p7"]
        T14["Tools t3"]
        TH14["Threshold 0.85"]
        M14["Model pinned m-a"]
    end
    subgraph B15["Bundle v15 (evaluated)"]
        P15["Prompt p8"]
        T15["Tools t4"]
        TH15["Threshold 0.80"]
        M15["Model alias"]
    end
    subgraph MIX["After prompt-only rollback (never evaluated)"]
        PX["Prompt p7"]
        TX["Tools t4"]
        THX["Threshold 0.80"]
        MX["Model alias"]
    end
    B15 -->|"partial rollback"| MIX
    B15 -->|"bundle rollback"| B14
```

**Figure 93.1 Partial rollback creates an unevaluated combination.**

### 93.2.3 Floating References

A floating reference (a model alias such as "latest", a policy document "current version", a tool endpoint without version) makes the bundle's meaning change without a release. [Chapter 21](021-provider-updated-model.md) required pinned model versions; the bundle manifest enforces that for every component by content hash or explicit version.

### 93.2.4 State Written by the Bad Version

Agent memory, case notes and derived data written during the bad period encode its behavior. After rollback, the restored bundle reads them and can repeat the bad decisions. The rollback plan identifies state written during the incident window by bundle version (each memory write carries the writing bundle's version) and quarantines or reverts it.

### 93.2.5 Competing Causes of Persisting Behavior

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Partial rollback** | Some bundle components still new | Running manifest differs from target bundle | F3 running state |
| **Floating reference** | Component changed outside release | Resolved version differs from manifest | X6 response model version |
| **Persisted state** | Memory or data written by bad version | Decisions cite memory written in window | X8 writes by bundle version |
| **In-flight workflows** | Cases still on new bundle | Workflow bundle version | X2 |
| **Different cause** | Release was not the cause | Pre-release replay also bad | Replay ([Chapter 88](088-model-prompt-data-or-tool.md)) |

### 93.2.6 Evidence Query

```sql
-- Decisions after rollback, by the bundle actually running and memory provenance
SELECT d.bundle_version,
       d.model_version_resolved,
       count(*) AS decisions,
       count(*) FILTER (WHERE m.written_by_bundle = :bad_bundle) AS used_memory_from_bad_bundle
FROM f6_decisions d
LEFT JOIN x8_memory_reads mr ON mr.decision_id = d.decision_id
LEFT JOIN x8_memory m ON m.memory_id = mr.memory_id
WHERE d.decided_ts > :rollback_ts
GROUP BY 1, 2;
```

---

## 93.3 Prescriptive Solution

### 93.3.1 Immediate Containment

1. Roll back to the last evaluated bundle as a whole, not component by component.
2. Pin the model to the version the previous bundle was evaluated with.
3. Quarantine memory written by the bad bundle for the affected workflow.

### 93.3.2 Durable Fix: Complete Bundles, Known Externals, Proven Rollback

**1. Bundle manifest.** Every behavior-relevant component is listed with a version or content hash. The manifest is immutable once released; a change is a new bundle.

**2. No floating references.** Registration rejects a manifest with an alias or unversioned reference.

**3. Rollback is a pointer switch.** F3 moves the workflow's active bundle pointer to a previous manifest. All components switch together. Previous bundles stay deployable ([Chapter 92](092-canary-healthy-outcomes-days-later.md) keeps them for holdbacks anyway).

**4. Externals have a plan.** For each component outside the bundle, the rollback runbook states what happens: corpus content has its own versioning ([Chapter 10](010-policy-retired-last-quarter.md)); memory writes carry bundle version and can be quarantined; tenant configuration changes are coordinated; tool services have their own rollback.

**5. In-flight workflows follow a rule.** By default, in-flight cases continue on their starting bundle ([Chapter 9](009-framework-upgrade-broke-production.md)). During a quality rollback, cases on the bad bundle that have not yet committed consequential actions are migrated to the restored bundle at their next step.

**6. Replay proves the rollback.** After rollback, a sample of pre-release recorded cases is replayed on the restored configuration ([Chapter 88](088-model-prompt-data-or-tool.md)). Decisions must agree with the decisions recorded before the release at the rate expected from normal variation.

```mermaid
sequenceDiagram
    autonumber
    participant ONC as On-call
    participant F3 as F3 Release
    participant X8 as X8 Memory
    participant X2 as X2 Orchestrator
    participant RH as Replay harness
    ONC->>F3: rollback workflow to bundle v14
    F3->>F3: switch pointer, all components
    ONC->>X8: quarantine writes by bundle v15
    ONC->>X2: migrate uncommitted cases on v15 at next step
    ONC->>RH: replay 500 pre-release cases on v14 now
    RH-->>ONC: agreement 96.8% vs baseline 97%
    ONC->>ONC: rollback confirmed
```

**Figure 93.2 Rollback with externals and replay confirmation.**

### 93.3.3 How Much Agreement to Expect

*Calculated expectation, illustrative, with extra assumptions: replaying a recorded case on the same bundle gives the same decision 97% of the time (the run-to-run variation of [Chapter 25](025-same-input-different-decision.md)), a sample of 500 cases, and a threshold 3 standard errors below 97%.*

| Quantity | Value |
| :--- | :--- |
| Standard error of agreement at 97% and 500 cases | About 0.76 percentage points |
| Threshold | About 94.7% |
| Probability of flagging if true agreement is 95% | About 0.38 |
| If 93% | About 0.93 |
| If 90% | Above 0.99 |

The baseline agreement must be measured for each workflow by replaying pre-release cases on the pre-release bundle before any incident. A rollback that leaves a floating model or persisted memory in place typically shows agreement well below baseline, and the replay identifies which cases disagree, which points at the remaining cause.

### 93.3.4 How Much to Put in One Release

Whole-bundle rollback reverts every change in the release, good and bad. The incident's release changed four things at once; rolling it back as a unit would have been correct, but it would also have discarded any of the four that were improvements. Two practices limit that cost.

| Practice | Effect on rollback |
| :--- | :--- |
| One behavioral intent per bundle release (for example, "goodwill parameter"), even if it touches several components | Rollback removes one intent; the reason for each component change is clear |
| Weekly release train for unrelated intents, each evaluated separately before combination | A bad intent can be removed and the rest re-released as a new bundle, after evaluation |

Removing one intent from a combined release produces a new bundle, which must pass the evaluation gate before release. It is not a rollback; rollback always goes to a bundle that already passed.

### 93.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Whole-bundle rollback | Also reverts good changes released with the bad | Smaller bundles; release trains ([Chapter 92](092-canary-healthy-outcomes-days-later.md)) |
| No floating aliases | Provider improvements require a release | Qualification is required anyway ([Chapter 21](021-provider-updated-model.md)) |
| Memory quarantine | Agents lose some legitimate hints | Hints are not facts; quarantined, not deleted, until reviewed |
| Migrating in-flight cases | Mid-case change of behavior | Only uncommitted cases; at a step boundary |

### 93.3.6 Residual Risk

- External effects already committed by the bad bundle are not undone by rollback; that is remediation ([Chapter 77](077-undo-yesterdays-decisions.md)).
- Tool services owned by other teams may not roll back in step; contract tests ([Chapter 32](032-order-api-changed-old-way.md)) show mismatches.
- Replay agreement cannot detect behavior changes in cases unlike those sampled.

### 93.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Very large bundles with many owners | Split into separately evaluated layers with compatibility rules; roll back the layer evaluated with its neighbors. |
| No agent memory | Skip quarantine step. |
| Provider retired the previous model | Roll back to the nearest qualified bundle; replay confirms the gap. |

### 93.3.8 The Decision Leadership Must Make

1. **Require complete, immutable bundles** with no floating references.
2. **Make whole-bundle rollback the only rollback** for behavior incidents.
3. **Fund replay confirmation** as part of every rollback.

---

## 93.4 Engineering Execution

### 93.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Bundle manifest schema and registration checks | Release team |
| 2 | Pin model routes; remove aliases | Gateway team |
| 3 | Bundle version on memory writes; quarantine tool | Memory team |
| 4 | Pointer-switch rollback | Release team |
| 5 | In-flight migration rule | Orchestrator team |
| 6 | Baseline agreement measurement and replay confirmation | Evaluation team |

### 93.4.2 Bundle Manifest

```yaml
behavior_bundle:
  workflow: carrier_delay_exceptions
  version: 14
  components:
    system_prompt: {ref: prompts/remedy, hash: "sha256:…"}
    few_shot_examples: {ref: examples/remedy, hash: "sha256:…"}
    tool_definitions: {ref: tools/carrier_delay, version: t3, hash: "sha256:…"}
    policy_rules: {ref: f2/carrier_delay, version: 41}
    thresholds: {auto_approve_confidence: 0.85}
    retrieval_config: {ref: x7/carrier_delay, version: 6}
    model_route: {primary: {model: "<pinned model version>"}, fallback: {model: "<pinned fallback version>"}}
    harness: {version: "2.18.3"}
  externals:
    corpus: {policy: versioned_by_effective_date}     # Chapter 10
    memory: {writes_tagged_with_bundle: true, rollback_action: quarantine}
    tenant_config: {rollback_action: coordinate_with_account_owner}
    tool_services: {rollback_action: owner_runbook}
  evaluation:
    gate_result_ref: "f4-run-…"
    replay_baseline_agreement: 0.97
  floating_references_allowed: false
```

### 93.4.3 Registration Check

```python
"""F3: reject bundles with floating or unversioned references."""

FLOATING = ("latest", "current", "default", "stable")


def check_manifest(manifest):
    problems = []
    for name, comp in manifest["components"].items():
        if isinstance(comp, dict):
            refs = [comp] + [v for v in comp.values() if isinstance(v, dict)]
            for r in refs:
                model = r.get("model", "")
                if any(word in str(model).lower() for word in FLOATING):
                    problems.append(f"{name}: floating model reference '{model}'")
                if "ref" in r and not (r.get("hash") or r.get("version")):
                    problems.append(f"{name}: reference without version or hash")
    return {"ok": not problems, "problems": problems}
```

### 93.4.4 Memory Quarantine

```python
"""X8: quarantine memory written by a rolled-back bundle, without deleting it."""


def quarantine_memory(memory_store, workflow, bad_bundle, window_start, window_end):
    affected = memory_store.find(workflow=workflow, written_by_bundle=bad_bundle,
                                 written_between=(window_start, window_end))
    for item in affected:
        memory_store.update(item["memory_id"], status="quarantined",
                            reason=f"rollback of bundle {bad_bundle}")
    return {"quarantined": len(affected)}
```

Quarantined items are invisible to agents but retained for review. A reviewer releases items that are factual and unaffected by the bad behavior (for example, a customer's stated delivery preference) and deletes the rest, subject to the retention rules of [Chapter 17](017-remembers-what-customer-asked-to-forget.md).

### 93.4.5 Runbook: Behavior Rollback

1. Identify the last evaluated bundle before the suspect release.
2. Switch the pointer; confirm the running manifest matches the target.
3. Quarantine memory written by the suspect bundle for the workflow.
4. Migrate uncommitted in-flight cases at their next step.
5. Coordinate externals listed in the manifest.
6. Replay 500 pre-release cases on the restored configuration; compare with baseline agreement.
7. If agreement is below threshold, examine disagreeing cases for remaining causes.

---

## 93.5 Verification

### 93.5.1 Reproducible Test

1. In staging, release a bundle changing several components, including a model route and memory writes.
2. Run cases; then roll back.
3. Replay pre-release cases; measure agreement against baseline.
4. Repeat with a deliberate partial rollback; confirm agreement falls below threshold.

### 93.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Rollback restores all bundle components | Running manifest equals target |
| Floating references in registered bundles | Zero |
| Replay agreement after rollback | At or above threshold from baseline |
| Partial rollback detected by replay | Yes |
| Memory from the rolled-back bundle quarantined | 100% of writes in window |

### 93.5.3 Sign-Off Evidence

- Rollback test report with replay agreement.
- Registration check results across all bundles.
- Baseline agreement per workflow.

### 93.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Resolved model version differs from manifest | Any |
| Component changes outside a bundle release | Any |
| Rollbacks without replay confirmation | Any |
| Quarantined memory pending review | Beyond 14 days |

### 93.5.5 What the Test Does Not Prove

Replay agreement on 500 cases shows that common behavior returned. Rare case types may still behave differently if an external (a corpus change, a tenant configuration) affects them specifically. The manifest's list of externals is the checklist for those, and incidents that persist after a confirmed rollback should prompt a review of what the manifest leaves out.

---

## 93.6 Leadership Directive

> **Directive: behavior is rolled back as a complete, evaluated bundle, and the rollback is not done until replay shows behavior has returned.**
>
> **Owner:** Head of AI platform engineering.
>
> **Deliver:** whole-bundle rollback and pinned models now; manifests, registration checks, memory tagging and replay confirmation within one quarter.
>
> **Evidence to bring to review:** rollback test results, registration check status, replay agreement after real rollbacks.
>
> **Escalate immediately if:** a rollback does not restore behavior; a floating reference is found in production; or a component changes outside a release.
