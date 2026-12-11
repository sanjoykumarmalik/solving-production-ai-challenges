# Chapter 21. The Provider Updated the Model and Behavior Changed Overnight

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), every model call passes through the **X6 Model Gateway and Router**, and the model identifier each harness uses is part of its **behavior bundle**, released by **F3 Release and Configuration** after evaluation by **F4 Evaluation**. This chapter covers behavior that changed without anyone in the organization changing anything: the provider moved an alias to a new model, changed serving infrastructure, or retired a model. It treats the model as a dependency to pin, monitor, and upgrade deliberately, and it adds a continuous sentinel evaluation that detects drift the organization did not cause.

---

## 21.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

On a Tuesday morning the platform's daily dashboards showed three changes that had not been there on Monday. The classification harness was assigning "address issue" to cases that the order system clearly recorded as carrier delays. The average output length of the remedy harness had grown by about a third. The approval override rate ([Chapter 2](002-demo-agent-replace-workflow.md)) had doubled overnight. No bundle had been released in eight days. The on-call engineer checked deployments, configuration and the tool gateway, and found nothing.

What had changed was the model. Two harnesses referenced the model by a provider alias rather than a dated or fixed identifier, and the alias now resolved to a newer model. Nothing in the organization's release process had seen the change, because the identifier string in the bundle had not changed.

| Item | Detail |
| :--- | :--- |
| Symptom | Agent behavior changed with no internal release; classification and remedy quality degraded. |
| Expected behavior | Model identity is pinned in the bundle; model changes are evaluated and released like any other change; drift from any external source is detected within hours. |
| Observed behavior | Bundles referenced a moving alias; no monitor compared live behavior with a fixed reference. |
| Business exposure | Silent quality regression across every case using the affected harnesses; investigation time lost to searching internal changes. |
| Urgency | High. |
| Accountable decision-maker | Head of platform engineering (model gateway policy), with workflow owners for their harnesses. |
| Recommended first action | Pin affected harnesses to the identifier that produced the last evaluated behavior, if it is still served; otherwise route to the last evaluated alternative and gate the new model through evaluation. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X6 Model Gateway and Router; F3 Release and Configuration Service; F4 Evaluation Service; F5 Telemetry and Trace Store. |

---

## 21.2 Diagnosis

### 21.2.1 Ways a Model Can Change Under You

A model dependency can change behavior through several mechanisms, and they need different controls.

| Mechanism | What changes | Visible in your configuration? |
| :--- | :--- | :--- |
| **Alias re-pointing** | An alias resolves to a newer model version | No, the string is unchanged |
| **Serving or infrastructure change** | Same model identifier, different serving stack, hardware or defaults | No |
| **Provider-side default change** | Default parameters, safety filters or system behavior change | No |
| **Deprecation and retirement** | The identifier stops being served, or is redirected | Only when calls fail or a notice is read |
| **Your own gateway change** | X6 routing table, retry policy or parameter defaults | Yes, if X6 configuration is versioned |
| **Your own bundle change** | You changed the model or parameters | Yes |

One provider's documentation illustrates the difference between identifiers and aliases. It states that each model identifier names a pinned version whose underlying model "remains constant for the lifetime of that ID," that some earlier models also have aliases that point "to the most recent dated snapshot for its minor version," and that updated versions ship "under a new model ID" [1]. The same documentation attributes behavior changes on an unchanged identifier most likely to "an infrastructure update" [1]. Pinning therefore removes alias re-pointing as a cause, but not every cause. Other providers use different conventions; read each provider's versioning policy and record it in the gateway's provider register.

### 21.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Alias resolved to new model** | Bundle names an alias; provider re-pointed it. | Model identifier reported in responses differs from yesterday's. | X6 call log (response model field); provider changelog. |
| **Provider infrastructure change** | Same identifier, different outputs on fixed inputs. | Sentinel set results shift while the identifier is unchanged. | F4 sentinel runs. |
| **Internal change missed** | A gateway or context change was released. | F3 and X6 change history. | F3; X6 configuration history. |
| **Input distribution changed** | Cases themselves changed (new carrier codes, new exception type). | Sentinel set (fixed inputs) unchanged while live metrics move. | F4 sentinel; F5 input statistics. |
| **Retrieval or data changed** | Context content changed (index rebuild, policy update). | Context digests differ for the same case. | X7 logs; F6 context digest. |

The fastest discriminator is the **sentinel set**: a fixed set of inputs, with fixed context, re-run on a schedule. If sentinel outputs change, the cause is in the model or its serving. If sentinel outputs are stable and live metrics moved, the cause is in inputs, context or internal configuration.

```mermaid
flowchart TD
    START["Live behavior changed,<br/>no internal release"] --> SENT{"Sentinel set results<br/>changed?"}
    SENT -- "yes" --> ID{"Response model identifier<br/>changed?"}
    ID -- "yes" --> ALIAS["Alias re-pointed or<br/>routing changed in X6"]
    ID -- "no" --> INFRA["Provider serving change<br/>on the same identifier"]
    SENT -- "no" --> CTX{"Context digests for<br/>replayed cases changed?"}
    CTX -- "yes" --> DATA["Retrieval or data change<br/>(Part III)"]
    CTX -- "no" --> INPUT["Input distribution shift<br/>(Chapter 47)"]
```

**Figure 21.1 Triage for unexplained behavior change.** The sentinel set separates model-side causes from input-side causes in one step.

### 21.2.3 Evidence Query

```sql
-- Which model identifiers actually served each harness, by day
SELECT date_trunc('day', c.started_at) AS day,
       c.harness_id,
       c.requested_model,
       c.response_model,
       count(*) AS calls
FROM x6_model_calls c
WHERE c.started_at >= now() - interval '14 days'
GROUP BY 1, 2, 3, 4
ORDER BY 2, 1;
```

If `requested_model` is an alias and `response_model` changes on a particular day, the change date is identified. If the gateway did not record `response_model`, that gap is the first engineering fix.

---

## 21.3 Prescriptive Solution

### 21.3.1 Immediate Containment

1. Identify every bundle that references an alias rather than a fixed identifier.
2. For affected harnesses, pin the bundle to the identifier that produced the last evaluated behavior, if the provider still serves it. Release through the normal gate ([Chapter 20](020-prompt-edit-broke-forty.md)) using the expedited path.
3. If the previous identifier is no longer available, route affected harnesses to the last evaluated alternative model in the gateway's approved list, and raise sampled review for the affected workflow until the new model passes evaluation.
4. Review decisions made since the change for the slices where behavior shifted ([Chapter 77](077-undo-yesterdays-decisions.md)).

### 21.3.2 Durable Fix: The Model Is a Pinned, Evaluated Dependency

**1. Bundles name fixed identifiers.** The bundle schema rejects known aliases. X6 maintains a provider register listing, for each provider, which identifier patterns are fixed and which are aliases, and the bundle validator uses it.

**2. The gateway records what actually served the call.** The K5 Model Call record carries requested model, the response's reported model, provider region, and gateway route. Without this, attribution after an incident is guesswork.

**3. Sentinel evaluation runs continuously.** A fixed sentinel set per harness (a few hundred cases with frozen context) runs on a schedule against the production route. Results are compared with the reference established when the bundle was released. Drift beyond a threshold opens an incident even if no live metric has moved yet.

**4. Model upgrades are releases.** A new model is introduced by a bundle change, evaluated with the regression gate ([Chapter 20](020-prompt-edit-broke-forty.md)), canaried ([Chapter 92](092-canary-healthy-outcomes-days-later.md)), and rolled out. The gateway does not change models for a harness on its own except under an approved fallback policy ([Chapter 24](024-primary-model-down-fallback.md)).

**5. Deprecation is tracked as work.** The provider register records published deprecation and retirement dates for each identifier in use. Upgrades are scheduled well before retirement, with time for evaluation and for any harness changes the new model needs.

```mermaid
flowchart LR
    subgraph Fleet["Fleet plane"]
        F3["F3: bundle names<br/>fixed model ID"]
        F4S["F4: sentinel runs<br/>(scheduled)"]
        REG["Provider register:<br/>ID patterns, deprecation dates"]
    end
    subgraph Exec["Execution plane"]
        X4["X4 Harness"] --> X6["X6 Gateway"]
        X6 --> P["Provider endpoint"]
        X6 --> K5["K5 record:<br/>requested vs response model"]
    end
    F3 --> X4
    REG --> F3
    F4S --> X6
    F4S --> CMP{"Drift vs<br/>release reference?"}
    CMP -- "yes" --> INC["Open incident<br/>(Chapter 87)"]
    REG --> PLAN["Upgrade plan before<br/>retirement date"]
```

**Figure 21.2 Model dependency controls.** Pinning, recording, sentinel evaluation and deprecation tracking each address a different way the model can change.

### 21.3.3 Designing the Sentinel Set

The sentinel set is not the regression suite. It is smaller, cheaper and run far more often, and its purpose is to detect change, not to certify quality.

| Property | Choice | Reason |
| :--- | :--- | :--- |
| Size | A few hundred cases per harness | Enough to detect meaningful shifts daily without large cost |
| Context | Frozen (stored context bundles, not live retrieval) | Removes retrieval and data as causes |
| Tools | Stubbed with recorded responses | Removes external systems as causes and prevents side effects |
| Coverage | Every protected slice, plus cases near decision boundaries | Boundary cases are most sensitive to model change |
| Metrics | Decision agreement with reference, schema validity, output length, refusal rate, tool-call count | Each detects a different kind of change |
| Repeats | Two or three per case | Distinguishes drift from normal run-to-run variation ([Chapter 25](025-same-input-different-decision.md)) |
| Schedule | At least daily; hourly for high-volume harnesses | Detection time bounds exposure |

> **Calculated expectation, illustrative.** If 300 sentinel cases normally agree with the reference decision 97% of the time, the expected number of disagreements is 9. Under a binomial model with *n* = 300 and *p* = 0.03, the standard deviation is √(300 × 0.03 × 0.97) ≈ 2.95. A day with 20 disagreements is about 3.7 standard deviations above expectation and should alert. A day with 12 is within normal variation. Thresholds should be set from the observed distribution of the harness's own sentinel runs, not from this example.

### 21.3.4 Upgrading to a New Model

When the provider releases a new model or announces retirement of the current one, the upgrade follows the release path with additional steps specific to models.

```mermaid
sequenceDiagram
    autonumber
    participant REG as Provider register
    participant WT as Workflow team
    participant F4 as F4 Evaluation
    participant F3 as F3 Release
    participant X6 as X6 Gateway

    REG->>WT: new model available or retirement scheduled
    WT->>F4: run regression gate, current vs candidate model
    F4-->>WT: slice report, discordant cases, cost and latency deltas
    WT->>WT: adjust harness if needed (instructions, schemas, limits)
    WT->>F4: re-run gate on adjusted bundle
    F4-->>WT: pass
    WT->>F3: release bundle with new fixed model ID
    F3->>X6: canary route for cohort
    X6-->>F4: canary metrics and sampled review
    F3->>X6: general rollout, previous bundle retained for rollback
    WT->>F4: update sentinel reference to new bundle
```

**Figure 21.3 Model upgrade as a release.** The sentinel reference is reset only after the new bundle is in production.

Model upgrades also change cost and latency. The evaluation report for a model change includes tokens per case, cost per successful resolution ([Chapter 98](098-cost-of-one-resolution.md)) and latency percentiles, since a newer model that writes longer outputs can raise cost even at the same price per token ([Chapter 99](099-cheaper-model-increased-total-cost.md)).

### 21.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Pinning delays improvements | Better models are not adopted automatically | Scheduled upgrade reviews when new models release |
| Sentinel cost | Continuous runs consume tokens | Small sets, stubbed tools, frozen context |
| Retirement pressure | Pinned identifiers eventually retire | Deprecation tracking with lead time |
| Infrastructure drift not preventable | Pinning does not stop serving changes | Sentinel detection plus provider escalation path |

### 21.3.6 Residual Risk

- Serving changes on a fixed identifier can still shift behavior; detection depends on sentinel coverage.
- Sentinel sets age as the case mix changes; they need periodic refresh from production samples.
- A change that affects only rare inputs may not appear in a few hundred sentinel cases.

### 21.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Self-hosted model with organization-controlled weights and serving | Pinning is complete; sentinel runs still detect serving-stack changes made internally. |
| Low-consequence harness (internal summaries) | Aliases may be acceptable, with a lighter sentinel. |
| Provider offers no fixed identifiers | Sentinel frequency and canary-style comparison become the primary controls; record this as an accepted risk. |

### 21.3.8 The Decision Leadership Must Make

1. **Mandate fixed model identifiers** in every production bundle.
2. **Fund the sentinel program** as a standing cost of operating agents.
3. **Own the provider register**: who tracks provider policies, changelogs and retirement dates, and how much lead time upgrades get.

---

## 21.4 Engineering Execution

### 21.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Inventory alias references; pin and release | Platform team; workflow teams |
| 2 | Record response model, region and route in K5 | Platform team (X6) |
| 3 | Provider register with ID patterns and deprecation dates | Platform team |
| 4 | Bundle validator rejects aliases | Platform team (F3) |
| 5 | Sentinel sets per harness, frozen context, stubbed tools | Workflow teams with F4 |
| 6 | Sentinel scheduler, drift alerts | Platform team (F4, F5) |
| 7 | Upgrade runbook and calendar | Platform team |

### 21.4.2 Provider Register Entry and Bundle Check

```yaml
# Provider register (X6), illustrative structure
providers:
  provider-a:
    versioning_policy_url: <link to provider documentation>
    fixed_id_pattern: '^model-family-[a-z]+-\d+-\d+(-\d{8})?$'
    alias_ids: [model-family-large-latest, model-family-small-latest]
    identifiers_in_use:
      - id: model-family-large-4-2
        harnesses: [classify-exception, decide-remedy]
        deprecation_announced: null
        retirement_date: null
      - id: model-family-small-3-9
        harnesses: [draft-notification]
        deprecation_announced: 2026-10-01
        retirement_date: 2027-03-31
        upgrade_ticket: PLAT-UPGRADE-17
```

```python
"""Bundle validator: reject aliases and identifiers near retirement."""
import re
from datetime import date, timedelta


def validate_model_reference(bundle, register, today=None, min_lead_days=60):
    today = today or date.today()
    provider = register["providers"][bundle["model"]["provider"]]
    model_id = bundle["model"]["id"]
    errors = []
    if model_id in provider["alias_ids"]:
        errors.append(f"{model_id} is an alias; use a fixed identifier")
    elif not re.match(provider["fixed_id_pattern"], model_id):
        errors.append(f"{model_id} does not match the provider's fixed identifier pattern")
    for entry in provider["identifiers_in_use"]:
        if entry["id"] == model_id and entry.get("retirement_date"):
            retire = entry["retirement_date"]
            if isinstance(retire, str):
                retire = date.fromisoformat(retire)
            if retire - today < timedelta(days=min_lead_days):
                errors.append(f"{model_id} retires on {retire}; inside the {min_lead_days}-day lead time")
    return errors
```

### 21.4.3 Sentinel Comparison

```python
"""Compare a sentinel run with the release reference."""
from math import sqrt


def sentinel_drift(reference, run, baseline_disagree_rate, z_alert=3.0):
    """reference, run: {case_id: decision}; returns metrics and alert flag."""
    shared = [c for c in reference if c in run]
    disagree = [c for c in shared if reference[c] != run[c]]
    n = len(shared)
    expected = n * baseline_disagree_rate
    sd = sqrt(n * baseline_disagree_rate * (1 - baseline_disagree_rate)) or 1.0
    z = (len(disagree) - expected) / sd
    return {
        "cases": n,
        "disagreements": len(disagree),
        "expected": round(expected, 1),
        "z": round(z, 2),
        "alert": z >= z_alert,
        "sample_disagreements": disagree[:20],
    }
```

The same comparison runs for schema validity, average output tokens, refusal rate and tool-call count, each against its own baseline. A shift in output length with no shift in decisions is still worth knowing, because it changes cost and latency.

### 21.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Alias references in production bundles | Rejected by validator |
| Sentinel schedule | Daily minimum per harness; hourly for high-volume harnesses |
| Drift alert | Opens an incident with the sentinel report attached |
| Upgrade lead time | Agreed minimum before retirement (example: 60 days) |
| Previous bundle | Retained for rollback until the new model has run a full canary period |

Recovery when drift appears on a pinned identifier: compare the sentinel discordant cases, escalate to the provider with examples, and if the drift is harmful, route the harness to an evaluated alternative while the provider investigates.

---

## 21.5 Verification

### 21.5.1 Reproducible Test

1. **Alias rejection:** submit a bundle referencing a known alias; the validator rejects it.
2. **Response model recording:** make calls through X6 and confirm K5 records carry requested and response model.
3. **Injected drift:** in a test environment, change the gateway route for a harness to a different model without changing the bundle. The next sentinel run must alert and identify the changed response model.
4. **Retirement lead time:** set a retirement date inside the lead time for an identifier in use; the validator flags it and the upgrade calendar shows it.

### 21.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Production bundles using aliases | None |
| K5 records with response model populated | 100% |
| Harnesses with a sentinel set | 100% of harnesses that make consequential decisions |
| Injected drift detection | Detected within one sentinel interval |
| Identifiers inside retirement lead time without an upgrade ticket | None |

### 21.5.3 Sign-Off Evidence

- Validator results over all production bundles.
- Sentinel coverage report and the injected-drift test output.
- Provider register with current deprecation dates and upgrade tickets.

### 21.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Sentinel decision disagreement | Above alert threshold |
| Response model differs from bundle model | Any occurrence outside approved fallback |
| Output tokens per call on sentinel | Shift beyond agreed band |
| Refusal rate on sentinel | Any increase ([Chapter 27](027-model-refuses-legitimate-requests.md)) |
| Identifiers approaching retirement | Inside lead time |

---

## 21.6 Leadership Directive

> **Directive: treat each model as a pinned dependency that changes only through our release process, and detect any change we did not make.**
>
> **Owner:** Head of platform engineering, with workflow owners.
>
> **Deliver:** pinning of affected harnesses now; fixed identifiers in all bundles, response model recording, sentinel evaluation for every consequential harness, and a provider register with deprecation tracking within one quarter.
>
> **Evidence to bring to review:** validator results, sentinel coverage and injected-drift test, and the upgrade calendar.
>
> **Escalate immediately if:** a sentinel alert fires on a pinned identifier; an identifier in use is inside its retirement lead time without a tested replacement; or any harness's response model differs from its bundle outside the approved fallback policy.

---

## References

Retrieved 2026-12-11.

1. Anthropic. "Model IDs and versioning." Claude Platform Docs. <https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions>
