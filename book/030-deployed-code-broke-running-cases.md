# Chapter 30. We Deployed New Workflow Code and Running Cases Broke

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X2 Workflow Orchestrator** runs cases durably over hours or days, and **F3 Release and Configuration** releases workflow code and behavior bundles. Durable execution ([Chapter 29](029-worker-crash-case-started-over.md)) solves crashes, and introduces a new problem: a case that started under one version of the workflow code may resume under another. This chapter makes workflow versioning and replay compatibility testing mandatory, defines how in-flight cases are handled during a release, and separates workflow code changes from behavior bundle changes so each can be released safely.

---

## 30.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The workflow team added a fraud-screening step between "decide remedy" and "issue credit." The change passed unit tests and the evaluation gate and was deployed on a Thursday afternoon. Within an hour, several hundred in-flight cases failed. These were cases that had started before the deploy and were waiting for approval ([Chapter 35](035-approval-after-offer-expired.md)) or for a carrier update. When they resumed, the orchestrator replayed their recorded history against the new code, found that the code now expected a fraud-screening step where the history showed a credit being issued, and stopped each case with a determinism error. The team rolled back the deploy, which fixed the old cases but failed the new cases that had started under the new code.

| Item | Detail |
| :--- | :--- |
| Symptom | After a workflow code deploy, in-flight cases failed on resume; rollback then broke cases started under the new code. |
| Expected behavior | Running cases continue on the code version they started with, or on new code proven compatible with their history; deploys never strand cases. |
| Observed behavior | Incompatible change deployed with no version routing and no replay testing. |
| Business exposure | Hundreds of stuck cases, many already waiting on approvals or carriers; customer deadlines at risk; manual recovery effort. |
| Urgency | High. |
| Accountable decision-maker | Head of platform engineering (release mechanism), with the order exception workflow owner. |
| Recommended first action | Restore both code versions so each case runs on the version it started with; then repair failed cases. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X2 Workflow Orchestrator; F3 Release and Configuration Service. |

---

## 30.2 Diagnosis

### 30.2.1 Why Durable Workflows Are Sensitive to Code Changes

A durable execution engine reconstructs a case's state by replaying its recorded history through the workflow code. If the code would now make different decisions about which steps to run, the history no longer matches. Engines detect this rather than guessing. Temporal's documentation, for example, states that "a Workflow Definition must be deterministic to support replay," and that when changed code does not match recorded history, "the Workflow Execution would fail and return a nondeterminism error" [1]. Other engines handle versions differently, but every long-running workflow system faces the same question: what code runs a case that started yesterday?

| Change type | Effect on in-flight cases |
| :--- | :--- |
| Change inside a step's implementation (activity body) | Usually safe; the step's recorded result is reused or the step re-runs with new logic |
| Add, remove or reorder steps | Incompatible with histories that passed that point |
| Change a step's inputs that affect workflow branching | Incompatible if recorded branches differ |
| Change timers or wait conditions | Often incompatible |
| Change behavior bundle (instructions, model) used inside a step | Does not affect replay; affects future step executions ([Chapter 20](020-prompt-edit-broke-forty.md)) |

### 30.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Incompatible change without versioning** | New code changed step order for existing histories. | Determinism errors on cases started before the deploy. | X2 error logs; case start times. |
| **No replay testing** | Release process never ran new code against recorded histories. | Pipeline lacks replay step. | F3 pipeline definition. |
| **Single deployment target** | All workers ran one code version, so old cases had no compatible worker. | Deployment topology. | Platform configuration. |
| **Rollback incompatible too** | Cases started on new code could not run on old code. | Failures after rollback on post-deploy cases. | X2 error logs. |
| **Long waits widen exposure** | Cases waiting for days span many deploys. | Distribution of case durations. | X2 metrics. |

### 30.2.3 Exposure

```sql
-- In-flight cases by workflow code version and state at deploy time
SELECT w.code_version,
       w.state,
       count(*) AS cases,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY extract(epoch FROM (:deploy_time - w.started_at)) / 3600) AS median_age_hours
FROM x2_workflows w
WHERE w.workflow_type = 'order_exception'
  AND w.started_at < :deploy_time
  AND (w.closed_at IS NULL OR w.closed_at > :deploy_time)
GROUP BY 1, 2
ORDER BY cases DESC;
```

> **Calculated expectation, illustrative, using assumption A1 ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.10); the 10% waiting share and 6-hour median wait are additional illustrative assumptions.** At the baseline of 12 cases per minute, if 10% of cases wait for approval or a carrier update and such waits last a median of 6 hours, then by Little's law about 12 × 0.10 × 360 = 432 cases are waiting at any moment. Every deploy of workflow code meets several hundred in-flight cases, even at baseline volume. During a surge, the number is many times higher.

---

## 30.3 Prescriptive Solution

### 30.3.1 Immediate Containment

1. Run workers for both the pre-deploy and post-deploy code versions, with each case routed to the version it started with.
2. Reset failed cases to their last compatible point and resume them on their original version, using the engine's repair tools.
3. Freeze further workflow code deploys until replay testing is in the pipeline.

### 30.3.2 Durable Fix: Versioned Workflows and Replay Testing

**1. Every case is pinned to the workflow code version it started with, by default.** The orchestrator routes each case to workers running its version. New cases start on the newest version. Old versions are retired when their last case closes. Engines provide mechanisms for this; Temporal's documentation describes Worker Versioning as "the recommended way to handle versioning" [1].

**2. Where an in-flight change is needed, it is made compatible explicitly.** Sometimes a change must apply to running cases (for example, a fix to a step that would otherwise fail). The code uses the engine's patching or version-branch mechanism, so that histories that passed the changed point follow the old path and new histories follow the new path. The documentation's guidance is to "make sure your code changes are compatible across versions of your Workflow" [1].

**3. Replay testing gates every workflow code release.** The pipeline replays a sample of recent production histories, including long-waiting cases at each wait point, against the new code. Any determinism failure blocks the release unless the change is explicitly versioned and the failing histories are routed to the old version.

**4. Workflow code and behavior bundles are released separately.** Most changes to what an agent decides belong in the behavior bundle (instructions, model, context recipe), released by F3 with the evaluation gate ([Chapter 20](020-prompt-edit-broke-forty.md)). Bundles are resolved when a step executes, so they apply to in-flight cases at their next step without replay issues. Workflow code changes, which alter the structure of the process, are rarer and go through replay testing. Keeping the two separate reduces how often structural changes are needed.

**5. Rollback is tested like a deploy.** Rolling back is a deploy of the old version to cases that may have started on the new one. Because each case stays on its start version, rollback means "start new cases on the old version," not "move all cases to the old version."

```mermaid
flowchart TD
    CHANGE["Workflow change"] --> KIND{"Structural (steps, order,<br/>branching, waits)?"}
    KIND -- "no: behavior inside a step" --> BUNDLE["Release as behavior bundle<br/>(Chapter 20 gate)"]
    KIND -- "yes" --> NEED{"Must it apply to<br/>in-flight cases?"}
    NEED -- "no" --> NEWV["New workflow version:<br/>new cases only"]
    NEED -- "yes" --> PATCH["Versioned branch / patch<br/>inside workflow code"]
    NEWV --> REPLAY["Replay test: sampled histories<br/>at every wait point"]
    PATCH --> REPLAY
    REPLAY --> OK{"All histories replay<br/>on their routed version?"}
    OK -- "no" --> BLOCK["Block release"]
    OK -- "yes" --> DEPLOY["Deploy alongside existing versions"]
    DEPLOY --> RETIRE["Retire old version when<br/>its last case closes"]
```

**Figure 30.1 Release path for workflow changes.** Most changes should take the behavior bundle path on the left.

### 30.3.3 Version Coexistence Over Time

```mermaid
gantt
    title Workflow versions and in-flight cases (illustrative)
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section v14
    New cases start on v14        :a1, 2026-11-01, 14d
    v14 cases draining            :a2, after a1, 10d
    section v15
    New cases start on v15        :b1, 2026-11-15, 20d
    v15 cases draining            :b2, after b1, 10d
    section v16
    New cases start on v16        :c1, 2026-12-05, 15d
```

**Figure 30.2 Coexisting versions.** Each version serves new cases until replaced, then drains. The drain length is set by the longest case durations, including waits.

Long-lived cases mean several versions coexist. The platform tracks open cases per version and alerts when an old version has cases far beyond the expected drain time, since those are often stuck ([Chapter 83](083-case-stuck-four-days.md)).

### 30.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Multiple versions running | More worker deployments to operate | Automated version routing and retirement |
| Fixes do not reach old cases automatically | A bug in v14 persists for v14 cases | Patch mechanism for urgent fixes, with replay testing |
| Replay testing cost | Histories must be sampled and stored for tests | Sample across wait points; automate |
| Discipline on structural changes | Teams must classify changes | Pull request template asks the question |

### 30.3.5 Residual Risk

- Replay sampling may miss rare history shapes; failures on unsampled shapes are caught at runtime and routed to repair.
- Behavior bundle changes can still affect in-flight cases in unexpected ways (for example, a new schema that an older workflow version's next step does not accept); bundle schemas are versioned with compatibility rules ([Chapter 96](096-platform-upgrade-every-team-retests.md)).
- Very long cases (weeks) keep old versions alive; a policy for migrating them is needed.

### 30.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Workflows complete in minutes with no waits | Drain before deploy may be simpler than versioning. |
| Engine does not support version routing | Implement routing in the deployment layer by start version; replay testing still applies. |
| Change is required by law for all cases immediately | Patch with versioned branch; replay test; accept manual repair of any failures. |

### 30.3.7 The Decision Leadership Must Make

1. **Mandate version pinning and replay testing** for every workflow code release.
2. **Direct teams to put decision logic in behavior bundles**, so structural workflow changes are rare.
3. **Define the policy for very old cases** that span many versions.

---

## 30.4 Engineering Execution

### 30.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Run both versions; route by start version; repair failed cases | Platform team; workflow team |
| 2 | Version routing as standard deployment | Platform team (X2) |
| 3 | History sampling and replay test in pipeline | Platform team (F3) |
| 4 | Change classification in pull request template | Workflow team |
| 5 | Patch mechanism guidelines and examples | Platform team |
| 6 | Version inventory and retirement automation | Platform team |

### 30.4.2 Replay Test in the Pipeline

```python
"""Replay compatibility test for a workflow code release (engine-neutral sketch)."""
import random


def sample_histories(store, workflow_type, per_wait_point=50, seed=7):
    rng = random.Random(seed)
    by_point = store.histories_by_last_event(workflow_type, open_only=True)
    sample = []
    for point, histories in by_point.items():
        sample.extend(rng.sample(histories, min(per_wait_point, len(histories))))
    sample.extend(store.recent_closed(workflow_type, limit=200))
    return sample


def replay_gate(replayer, candidate_code, histories, routing):
    failures = []
    for h in histories:
        target = routing(h)            # version the history will run on after deploy
        if target != candidate_code.version:
            continue                   # stays on its original version
        try:
            replayer.replay(candidate_code, h)
        except replayer.NondeterminismError as e:
            failures.append({"workflow_id": h.workflow_id, "last_event": h.last_event, "error": str(e)})
    return {"replayed": sum(1 for h in histories if routing(h) == candidate_code.version),
            "failures": failures,
            "passed": not failures}
```

The `routing` function reflects the deployment plan: under version pinning, only histories that will actually run on the candidate code are replayed against it. A patch that must apply to old cases changes routing so those histories are included.

### 30.4.3 Pull Request Classification

```yaml
# Pull request template excerpt for workflow repositories
change_classification:
  - question: Does this change add, remove or reorder workflow steps, waits, timers or branches?
    if_yes: structural
  - question: Must the change apply to cases already in flight?
    if_yes: requires_patch_with_version_branch
  - question: Could this change be made in the behavior bundle instead?
    if_yes: move_to_bundle
required_evidence:
  structural: [replay_gate_report, version_routing_plan]
  requires_patch_with_version_branch: [replay_gate_report_including_old_histories]
```

### 30.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Version routing | By start version, default for all workflows |
| Replay gate | Required for structural changes; blocks on any failure |
| Deploy window | Avoid surge periods for structural changes |
| Version retirement | Automatic when open cases reach zero; alert if drain exceeds expected time |
| Repair tooling | Reset to last compatible event and resume, with audit record |

Recovery runbook for determinism failures in production: route failing cases to their original version if it is still deployed; if not, redeploy it; reset and resume affected cases; add their histories to the replay sample.

### 30.4.5 Policy for Very Old Cases

Some cases wait far longer than the median: disputes with carriers, returns awaiting inspection ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.2), cases parked for legal review. They keep old workflow versions alive and accumulate risk, because an old version may lack fixes. The platform needs an explicit policy rather than an accident.

| Case age relative to its version's expected drain | Handling |
| :--- | :--- |
| Within expected drain | Stay on start version |
| Beyond drain, still waiting on a known external event | Stay; review monthly that the wait is legitimate ([Chapter 83](083-case-stuck-four-days.md)) |
| Beyond drain, version has a known defect affecting the case | Migrate with a versioned patch, replay tested on that case's history |
| Version scheduled for retirement with open cases | Offer three paths: patch-migrate, complete manually with a human, or close and restart as a new case with a link to the old one |

"Close and restart" is often the cleanest option for very old cases. The new case starts on current code with the facts as they are now, and the decision record links to the original case so its history remains auditable ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)). External effects already performed are carried forward as facts, not repeated.

### 30.4.6 Runbook: Determinism Errors After a Deploy

| Step | Action |
| :--- | :--- |
| 1 | Stop new-case routing to the new version if failures include new-version cases |
| 2 | Identify failing cases by start version and last event |
| 3 | Confirm the start version's workers are deployed; redeploy them if retired |
| 4 | Reset failing cases to their last compatible event and resume on the start version |
| 5 | Add representative histories to the replay sample and fix the gate gap that allowed the release |


---

## 30.5 Verification

### 30.5.1 Reproducible Test

1. **Seeded incompatibility:** a change that reorders two steps must fail the replay gate when histories past those steps are routed to the new version, and must pass when routing keeps them on the old version.
2. **Coexistence test:** in staging, start cases on version N, deploy N+1, and confirm old cases complete on N while new cases start on N+1.
3. **Rollback test:** start cases on N+1, then roll back new-case routing to N; confirm N+1 cases complete on N+1.
4. **Patch test:** apply a versioned patch to a step; confirm old histories replay down the old path and new histories down the new path.

### 30.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Structural releases with replay gate report | 100% |
| In-flight cases failed by a deploy | Zero |
| Cases running on a version other than their start version, outside a declared patch | Zero |
| Old versions with open cases beyond expected drain time | Investigated within agreed time |
| Rollback test passed before first production use of a new version | Yes |

### 30.5.3 Sign-Off Evidence

- Replay gate reports for structural releases.
- Coexistence and rollback test results.
- Version inventory with open cases per version.

### 30.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Determinism errors | Any |
| Open cases per version | Old version not draining |
| Share of changes classified structural | Rising (logic should move to bundles) |
| Repair actions on cases | Any, with review |

---

## 30.6 Leadership Directive

> **Directive: no deploy may strand a running case. Every case runs on its start version unless we have proven a change compatible with its history.**
>
> **Owner:** Head of platform engineering, with the workflow owner.
>
> **Deliver:** dual-version recovery now; version pinning, replay testing on every structural release, change classification, and version retirement within one release cycle.
>
> **Evidence to bring to review:** replay gate reports, coexistence and rollback tests, and the version inventory.
>
> **Escalate immediately if:** any deploy causes determinism failures; an old version cannot drain; or structural changes become frequent because decision logic is living in workflow code.

---

## References

Retrieved 2026-12-11.

1. Temporal Technologies. "Temporal Workflow Definition." Temporal Documentation. <https://docs.temporal.io/workflow-definition>
