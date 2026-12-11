# Chapter 24. The Primary Model Is Down. Is the Fallback Safe?

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X6 Model Gateway and Router** connects harnesses to model providers, and behavior bundles released by **F3 Release and Configuration** define which model each harness uses. This chapter addresses what happens when the primary model is unavailable or degraded. A gateway that silently switches to another model changes behavior in the middle of an incident, often for the worst possible cases. The chapter defines fallback as a set of pre-evaluated degradation modes, chosen by step consequence and case deadline, and exercised regularly so they work when needed.

---

## 24.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

During a provider incident, the primary model's error rate rose to about 40% for ninety minutes. The gateway had a fallback rule written a year earlier: on repeated errors, send calls to a second provider's model. The rule worked mechanically. Every harness kept running.

Afterward, sampled review of the ninety minutes found that the remedy harness had approved remedies at a noticeably higher rate than usual, and the notification harness had sent several customer messages in a different tone, some of them promising delivery dates that no tool had confirmed. The fallback model had never been evaluated against the current bundles. Its instruction-following differed, the remedy step's schema had used a constrained-output mode that the second provider did not support in the same way ([Chapter 22](022-invalid-json-one-in-two-hundred.md)), and the notification harness's guardrails had been tuned to the primary model's habits.

| Item | Detail |
| :--- | :--- |
| Symptom | During a primary-model outage, automatic fallback kept the workflow running but changed decisions and customer messages. |
| Expected behavior | Each step has a pre-evaluated degradation mode: an evaluated fallback bundle, a deterministic path, or deferral within deadline. Fallback is exercised regularly. |
| Observed behavior | A single gateway-wide fallback to an unevaluated model, for all steps, regardless of consequence. |
| Business exposure | Wrong remedies and unconfirmed customer promises during an incident, when review capacity is already stressed. |
| Urgency | High. Provider incidents recur. |
| Accountable decision-maker | Head of platform engineering, with each workflow owner for their steps' degradation modes. |
| Recommended first action | Disable automatic cross-model fallback for consequential steps until each has an evaluated fallback bundle. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X6 Model Gateway and Router; F3 Release and Configuration Service; F4 Evaluation Service; X2 Workflow Orchestrator. |

---

## 24.2 Diagnosis

### 24.2.1 Fallback Is a Different Bundle

A bundle combines instructions, context recipe, schemas, tool set, guardrails and a model. Its evaluation results hold for that combination. Changing the model changes the bundle, whether or not anyone writes a new version number. A gateway-level fallback is therefore an unreleased bundle change applied during an incident.

Experience from distributed systems is consistent with this. A widely cited engineering article on fallback observes that "fallback logic is hard to test," that rarely used fallback paths can carry latent bugs for long periods, and recommends, where fallback cannot be avoided, exercising it regularly so that it behaves like failover rather than an untested special case [1]. The same reasoning applies with more force to model fallback, because the fallback model's behavior differs in ways no unit test reveals.

### 24.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Fallback model never evaluated** | No evaluation of current bundles on the fallback model. | F4 has no run for the bundle and fallback model pair. | F4 run history. |
| **Model-specific harness features** | Constrained output, tool-call format or guardrail tuning assumed the primary model. | Validation and guardrail failure rates during fallback. | X4 validation logs; K5 records. |
| **Global fallback rule** | All steps fell back, including those where deferral was safer. | Gateway configuration has one rule for all routes. | X6 configuration. |
| **No deadline awareness** | Steps fell back even when the case could wait for the primary to recover. | P3 cases (72-hour deadline) handled by fallback in the first minutes. | X2 history; K1 priority. |
| **Partial outage handled as full** | Primary was degraded, not down; fallback triggered on error rate while many calls succeeded. | Primary success rate during fallback window. | X6 call log. |

### 24.2.3 Reconstruction

```mermaid
sequenceDiagram
    autonumber
    participant X4 as X4 Harnesses
    participant X6 as X6 Gateway
    participant P1 as Primary provider
    participant P2 as Fallback provider
    participant X9 as X9 Tool Gateway

    X4->>X6: model calls (all steps)
    X6->>P1: forward
    P1-->>X6: errors rise to about 40%
    X6->>X6: global rule: switch to fallback
    X6->>P2: all steps, same prompts and schemas
    P2-->>X6: outputs (different style, schema mode unsupported)
    X6-->>X4: outputs
    X4->>X9: remedies and notifications
    Note over X4,X9: No evaluation of current bundles on P2
```

**Figure 24.1 Reconstruction.** The gateway changed the model for every step at once.

---

## 24.3 Prescriptive Solution

### 24.3.1 Immediate Containment

1. Disable automatic cross-model fallback for consequential steps (remedy decisions, customer notifications, any tool action).
2. Keep fallback for low-consequence steps only where it has been evaluated.
3. For consequential steps, configure deferral and the deterministic path (Section 24.3.2) as the interim degradation mode.
4. Review decisions and messages from the incident window, and correct customer communications that made unconfirmed promises.

### 24.3.2 Durable Fix: Degradation Modes by Step and Deadline

Each step declares, in its bundle, an ordered list of degradation modes. The gateway and orchestrator choose among them based on the failure, the step's consequence class and the case's remaining deadline.

| Mode | What happens | When it fits |
| :--- | :--- | :--- |
| **Retry primary** | Bounded retries with backoff ([Chapter 67](067-retries-doubled-carrier-load.md)) | Brief, partial degradation |
| **Same model, different region or endpoint** | Route to another serving location of the same fixed model | Regional provider outage; data residency permitting ([Chapter 53](053-data-outside-region.md)) |
| **Evaluated fallback bundle** | A separate bundle version for the fallback model, with its own instructions and schemas, that passed the regression gate | Steps where deferral would miss deadlines and the fallback bundle has parity |
| **Deterministic path** | Policy-table remedy, template notification, rule-based classification | Steps with a reasonable deterministic version |
| **Defer within deadline** | The case waits durably ([Chapter 63](063-fifty-thousand-workflows-waiting.md)) and resumes when the primary recovers | Cases whose deadline allows waiting |
| **Human handling** | X10 review queue | High-consequence cases near deadline with no safe automated mode |

```mermaid
flowchart TD
    FAIL["Primary model unavailable<br/>or degraded for a step"] --> ALT{"Same fixed model<br/>available elsewhere<br/>(residency allowed)?"}
    ALT -- "yes" --> SAME["Route to alternate endpoint"]
    ALT -- "no" --> DL{"Case deadline allows<br/>waiting for expected recovery?"}
    DL -- "yes" --> DEFER["Defer durably,<br/>resume on recovery"]
    DL -- "no" --> FB{"Evaluated fallback<br/>bundle for this step?"}
    FB -- "yes" --> FBB["Run fallback bundle<br/>(recorded in K3)"]
    FB -- "no" --> DET{"Deterministic path<br/>for this step?"}
    DET -- "yes" --> DETP["Run deterministic path"]
    DET -- "no" --> HUM["X10 human handling,<br/>ordered by deadline"]
```

**Figure 24.2 Choosing a degradation mode.** The order puts behavior-preserving options first and behavior-changing options only where they have been evaluated.

**Fallback bundles are released bundles.** A fallback bundle is a full bundle version (instructions adjusted for the fallback model, schemas within that provider's supported features, guardrails re-tuned), evaluated with the regression gate ([Chapter 20](020-prompt-edit-broke-forty.md)) against the same protected slices. It may have a narrower scope: for example, it may be approved only for P1 single-parcel cases, with other cases deferred.

**Deadlines drive deferral.** Using the priority deadlines in assumption A4 (P1 2 hours, P2 24 hours, P3 72 hours), most P2 and P3 cases can wait through a provider incident lasting an hour or two without missing their deadlines. Deferral changes no behavior at all, which makes it the safest mode for those cases.

> **Calculated expectation, illustrative, using assumptions A1, A3 and A4 ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.10).** The 90-minute outage length is an additional illustrative assumption. At the baseline of 12 cases per minute with a P1 share of 20%, a 90-minute primary outage produces about 12 × 90 = 1,080 cases, of which about 216 are P1. If P2 and P3 cases defer, only the P1 cases need an automated or human alternative during the outage. If the outage coincides with the carrier surge (120 cases per minute), the same 90 minutes produce about 10,800 cases and 2,160 P1 cases, and deferred P2 and P3 cases form a backlog that must be drained when the primary recovers ([Chapter 84](084-carrier-recovered-backlog-overwhelmed.md)). The deferral decision must account for the recovery drain, not only the outage.

**Fallback is exercised.** Each fallback bundle serves a small share of production traffic continuously (for example, a percentage of eligible P3 cases), so its behavior is monitored by sampled review and its integration is known to work. This follows the recommendation to exercise fallback regularly [1].

### 24.3.3 Detecting Degradation, Not Only Failure

Fallback triggers should be based on the step's ability to meet its objectives, not only on error codes. A primary that returns successful responses slowly can push P1 cases past their deadline; a primary returning outputs that fail validation more often than usual is degraded in quality.

| Trigger | Measure | Window |
| :--- | :--- | :--- |
| Availability | Error rate per route | Short sliding window, for example 1–2 minutes |
| Latency | p95 latency against step budget | Same |
| Validity | First-pass valid output rate ([Chapter 22](022-invalid-json-one-in-two-hundred.md)) | Longer window, for example 10 minutes |
| Recovery | Probe success rate with backoff | Before returning traffic |

Triggers act per step and per route, not globally, so a degraded endpoint for one model does not move every step.

### 24.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Maintaining fallback bundles | Each consequential step may need two evaluated bundles | Limit fallback bundles to steps where deferral and deterministic paths cannot meet P1 deadlines |
| Continuous exercise costs | Some production traffic always uses the fallback | Small share on low-risk slices |
| Deferral creates backlog | Recovery drain can overload systems | Drain with admission control ([Chapter 68](068-accept-everything-or-shed-load.md)) and rate limits ([Chapter 84](084-carrier-recovered-backlog-overwhelmed.md)) |
| Deterministic paths are less tailored | Remedies follow the standard table | Reviewed in sampling; acceptable for incident windows |

### 24.3.5 Residual Risk

- Fallback bundles evaluated on historical cases may still behave differently on incident-specific cases (for example, unusual carrier codes during an outage).
- A correlated outage across providers removes model fallback entirely ([Chapter 80](080-every-model-provider-degraded.md)).
- Deferral relies on durable waits and on an accurate expectation of recovery time; recovery estimates during incidents are often wrong, so deadlines must be re-checked as the outage continues.

### 24.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Step has no deadline pressure (batch analytics) | Defer only; no fallback bundle. |
| Primary and fallback are the same model from two serving locations | Treat as alternate endpoint, with sentinel comparison ([Chapter 21](021-provider-updated-model.md)). |
| Regulatory requirement to respond within a fixed time | Fallback bundle or human handling must meet that time; deferral cannot exceed it. |

### 24.3.7 The Decision Leadership Must Make

1. **No unevaluated model fallback** for consequential steps.
2. **Approve degradation modes per step**, including which cases defer and which use fallback or human handling.
3. **Fund continuous exercise** of fallback bundles as part of reliability spend.

---

## 24.4 Engineering Execution

### 24.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Disable global fallback for consequential steps | Platform team (X6) |
| 2 | Degradation mode declaration in bundle schema | Platform team (F3) |
| 3 | Per-step, per-route triggers (availability, latency, validity) | Platform team (X6) |
| 4 | Deadline-aware deferral in orchestrator | Platform team (X2) |
| 5 | Deterministic paths for remedy and notification | Workflow team |
| 6 | Fallback bundles for P1-critical steps, evaluated | Workflow team with F4 |
| 7 | Continuous exercise and sampled review | Platform team; workflow team |
| 8 | Quarterly game day with injected primary outage | Platform team |

### 24.4.2 Degradation Declaration in the Bundle

```yaml
# Bundle excerpt: degradation modes for the remedy step
step: decide-remedy
consequence_class: decides_money
primary:
  model: large-model-fixed-id
  endpoints: [provider-a-region-1, provider-a-region-2]
degradation:
  - mode: alternate_endpoint
    allowed_if: residency_permits
  - mode: defer
    allowed_if: remaining_deadline_minutes > expected_recovery_minutes + drain_minutes
  - mode: fallback_bundle
    bundle: remedy-fallback@3.2.0
    evaluated_in: f4-report-2026-11-20-remedy-fallback
    scope: {priorities: [P1], slices: [single_parcel_carrier_delay]}
  - mode: deterministic
    implementation: policy-table-remedy@1.4
  - mode: human
    queue: remedy-review
continuous_exercise:
  bundle: remedy-fallback@3.2.0
  share: 0.02
  scope: {priorities: [P3], slices: [single_parcel_carrier_delay]}
```

### 24.4.3 Mode Selection

```python
"""Choose a degradation mode for a step when the primary is unhealthy."""


def select_mode(case, step_cfg, health, now_min, expected_recovery_min, drain_min, residency_ok, slice_of):
    remaining = case["deadline_min"] - now_min
    for mode in step_cfg["degradation"]:
        kind = mode["mode"]
        if kind == "alternate_endpoint":
            healthy = [e for e in step_cfg["primary"]["endpoints"] if health.get(e) == "healthy"]
            if healthy and residency_ok(case, healthy[0]):
                return {"mode": kind, "endpoint": healthy[0]}
        elif kind == "defer":
            if remaining > expected_recovery_min + drain_min:
                return {"mode": kind, "recheck_in_min": min(15, max(1, remaining // 4))}
        elif kind == "fallback_bundle":
            scope = mode["scope"]
            if case["priority"] in scope["priorities"] and slice_of(case) in scope["slices"]:
                return {"mode": kind, "bundle": mode["bundle"]}
        elif kind == "deterministic":
            return {"mode": kind, "implementation": mode["implementation"]}
        elif kind == "human":
            return {"mode": kind, "queue": mode["queue"]}
    return {"mode": "human", "queue": "default-review"}
```

Deferred cases re-run selection at each recheck, so a case whose deadline approaches while the outage continues moves to the next mode automatically. Every decision records the mode in K3.

### 24.4.4 Game Day

```mermaid
flowchart LR
    PLAN["Plan: inject primary outage<br/>for one step, one tenant"] --> INJ["X6 marks primary unhealthy"]
    INJ --> OBS["Observe: modes chosen by priority,<br/>deadline checks, K3 records"]
    OBS --> REV["Sampled review of fallback<br/>and deterministic outputs"]
    REV --> REC["Restore primary,<br/>observe drain"]
    REC --> RPT["Report: gaps, fixes,<br/>runbook updates"]
```

**Figure 24.3 Quarterly game day.** The exercise tests mode selection, deferral and drain together.

### 24.4.5 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Global fallback rule in X6 | Removed; fallback is per step and per bundle declaration |
| Fallback bundle releases | Through the regression gate and canary, like any bundle ([Chapter 20](020-prompt-edit-broke-forty.md)) |
| Return to primary | Only after probes succeed over a sustained window; traffic returns gradually |
| Deferred-case drain | Rate-limited by downstream quotas and review capacity (Chapters [69](069-alternate-carrier-sixty-per-minute.md) and [72](072-approval-queue-eight-hundred.md)) |
| Decision records | Carry the degradation mode, so incident-window decisions can be found and reviewed |

**Recovery after an incident window.** Query F6 for decisions whose recorded mode was anything other than primary during the window. Review a sample of each mode, with full review for fallback-bundle remedies above the approval limit. For customer messages, compare every promise (dates, amounts) against the system of record ([Chapter 13](013-sounds-right-not-in-evidence.md)) and send corrections where a promise was unconfirmed. Add any incident-specific cases that the fallback handled poorly to the fallback bundle's evaluation set before its next release.

### 24.4.6 Runbook: Primary Model Incident

| Step | Action |
| :--- | :--- |
| 1 | Confirm the scope: which fixed model identifiers, which endpoints, which steps (X6 health by route) |
| 2 | Verify that mode selection is acting per step; check the mode distribution dashboard |
| 3 | Obtain the provider's recovery estimate and set `expected_recovery_minutes`; revise it at least every 30 minutes |
| 4 | Watch deferred cases by remaining deadline; widen fallback scope only within approved scope |
| 5 | Notify reviewers if human-mode volume will exceed capacity |
| 6 | On recovery, return traffic gradually and monitor the drain |


---

## 24.5 Verification

### 24.5.1 Reproducible Test

1. **Mode selection test:** for a matrix of priorities, deadlines, slices and endpoint health states, confirm the selected mode matches the declared order.
2. **Fallback bundle gate:** each fallback bundle has a passing regression gate result for its declared scope.
3. **Injected outage in staging:** mark the primary unhealthy; confirm P3 cases defer, P1 in-scope cases use the fallback bundle, out-of-scope P1 cases use the deterministic path or human queue, and no step uses an unevaluated model.
4. **Recovery:** restore the primary; deferred cases resume and drain within rate limits.

### 24.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Consequential steps with declared degradation modes | 100% |
| Calls to a model not in the step's primary or evaluated fallback bundle | Zero |
| Fallback bundles with current passing gate result | 100% |
| Continuous exercise active for each fallback bundle | Yes |
| P1 deadline adherence in injected-outage test | Meets agreed target |
| Deferred cases missing deadline due to deferral | Zero in test |

### 24.5.3 Sign-Off Evidence

- Mode selection test results and injected-outage report.
- Fallback bundle evaluation reports with scope.
- Continuous exercise sampled-review results.
- Latest game day report.

### 24.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Mode distribution by step | Any use of fallback or deterministic mode outside an incident |
| Deferred cases by remaining deadline | Cases approaching deadline while deferred |
| Fallback bundle sampled error rate | Above primary baseline band |
| Probe success before traffic return | Recovery declared on insufficient probes |

---

## 24.6 Leadership Directive

> **Directive: when the primary model fails, change behavior only in ways we have evaluated, and prefer waiting where deadlines allow.**
>
> **Owner:** Head of platform engineering, with workflow owners for each step's modes.
>
> **Deliver:** disable unevaluated fallback for consequential steps now; declared degradation modes, deadline-aware deferral, evaluated fallback bundles for P1-critical steps, continuous exercise and a quarterly game day within one quarter.
>
> **Evidence to bring to review:** mode coverage, fallback evaluation reports, game day results and P1 deadline adherence under injected outage.
>
> **Escalate immediately if:** any consequential step calls an unevaluated model; deferred cases approach deadlines without moving to the next mode; or a game day reveals a step with no working degradation mode.

---

## References

Retrieved 2026-12-11.

1. Gabrielson, J. "Avoiding fallback in distributed systems." Amazon Builders' Library, 2019. <https://builder.aws.com/content/3EuS9Sakq7L3VLQIF3qzfMfke1Y/avoiding-fallback-in-distributed-systems> (redirected from the original aws.amazon.com/builders-library address)
