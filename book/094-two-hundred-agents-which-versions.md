# Chapter 94. Two Hundred Agents, and Nobody Knows Which Versions Are Running

> **Context in brief.** As the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) grows from a few workflows to hundreds of agents, a basic question becomes hard to answer: what is actually running? The **F1 Agent Registry** records what should run, the **F3 Release and Configuration Service** records what was released, and the runtime (X3, X4, X6) is what actually runs. [Chapter 57](057-agent-live-without-approval.md) dealt with agents that were never registered. This chapter deals with the wider divergence between declared and running state, and requires a single source of truth for running versions with drift detection within an agreed time.

---

## 94.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A provider announced the retirement of a model version. The platform team asked which agents still used it. The registry said 11. A scan of gateway logs found 19 distinct agents calling it, including 5 the registry recorded as migrated months earlier and 3 in workflows whose owners had changed teams. Investigation found several causes: a rollout that had stalled at 60% of workers and never completed, a fallback route that still named the old model, a configuration override applied directly to one tenant's workers, and two agents released through an old pipeline that did not update the registry. A security advisory for a harness library arrived the same month and raised the same question, with the same answer: nobody knew.

| Item | Detail |
| :--- | :--- |
| Symptom | The registry, release records and running workloads disagree about versions. |
| Expected behavior | Running versions are reported by the workloads themselves, reconciled against declared state, and drift is detected within an agreed time. |
| Observed behavior | Registry updated by pipelines; no runtime attestation; stalled rollouts and overrides invisible. |
| Business exposure | Slow response to model retirements and security advisories; unknown behavior in production; audit findings. |
| Urgency | High at fleet scale. |
| Accountable decision-maker | Head of AI platform engineering. |
| Recommended first action | Make every worker report its running manifest; compare with F1 daily. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F1 Agent Registry; F3; X3 Runtime; X4 Harness; X6 Model Gateway. |

---

## 94.2 Diagnosis

### 94.2.1 Three Views of the Fleet

| View | Source | What it can get wrong |
| :--- | :--- | :--- |
| Declared | F1 registry: agents, owners, intended bundle | Not updated by every pipeline; manual edits |
| Released | F3: bundles released and active pointers | Pointer moved but workers did not pick it up |
| Running | Workers, gateways: what is actually executing | Only accurate if reported by the workload itself |

The running view is the truth that matters for behavior, security and retirements. The other two are intentions. A fleet inventory must be built from the running view and reconciled against the others, not the reverse.

### 94.2.2 Kinds of Drift

| Drift | Example from the incident | Detected by |
| :--- | :--- | :--- |
| Incomplete rollout | 40% of workers on old bundle | Worker attestation vs F3 pointer |
| Hidden reference | Fallback route naming retired model | Gateway resolved-model reports vs manifest |
| Out-of-band override | Tenant workers with direct config change | Attested config hash vs bundle |
| Unregistered release path | Old pipeline bypassing F1 | Attested agent not in F1 ([Chapter 57](057-agent-live-without-approval.md)) |
| Stale ownership | Owner team reorganized | F1 owner not in directory |
| Library version | Harness dependency with advisory | Attested software bill of materials |

### 94.2.3 Scale of the Reconciliation Problem

*Calculated expectation, illustrative, with extra assumptions: 200 agents, an average of 6 workers each, attestation every 60 seconds, and each attestation about 2 KB.*

| Quantity | Value |
| :--- | :--- |
| Workers | 1,200 |
| Attestations per minute | 1,200 |
| Attestation data per day | About 3.5 GB raw; kept as latest state plus changes |
| Time to detect a worker on the wrong bundle | Within 1 to 2 attestation intervals, about 2 minutes, plus reconciliation interval |

The scale is modest. The difficulty is not volume; it is that each workload must report from its own process what it actually loaded, rather than what its deployment said it should load.

### 94.2.4 Competing Causes of Divergence

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Rollout stalled** | Some workers never received the new pointer | Mixed attestations for one agent | Attestation store |
| **Workers cached the old bundle** | Pointer read once at start | Old bundle on long-lived workers | Worker start time vs pointer change |
| **Direct configuration change** | Someone edited runtime config | Config hash matches no bundle | Attestation store |
| **Registry not updated** | Pipeline bypass | Release in F3 or runtime, absent from F1 | F1 audit log |
| **Gateway routing outside bundle** | Route defined in gateway, not bundle | Resolved model not in manifest | X6 reports |

### 94.2.5 Evidence Query

```sql
-- Agents whose running state differs from the declared bundle
SELECT r.agent_id, r.declared_bundle,
       a.running_bundle, count(DISTINCT a.worker_id) AS workers,
       max(a.attested_ts) AS last_seen
FROM f1_registry r
JOIN worker_attestations_latest a ON a.agent_id = r.agent_id
WHERE a.running_bundle IS DISTINCT FROM r.declared_bundle
   OR a.config_hash NOT IN (SELECT config_hash FROM f3_bundles WHERE bundle_id = r.declared_bundle)
GROUP BY 1, 2, 3
UNION ALL
SELECT a.agent_id, NULL, a.running_bundle, count(DISTINCT a.worker_id), max(a.attested_ts)
FROM worker_attestations_latest a
LEFT JOIN f1_registry r ON r.agent_id = a.agent_id
WHERE r.agent_id IS NULL
GROUP BY 1, 3;
```

### 94.2.6 Why Records Alone Always Drift

*Calculated expectation, illustrative, with extra assumptions: 200 agents, each released about every two weeks (26 releases a year), and a 1% chance that any single release leaves the registry or the running state out of step (a stalled rollout, a bypass, a manual edit).*

| Quantity | Value |
| :--- | :--- |
| Releases per year across the fleet | 5,200 |
| Expected divergences per year at 1% | About 52 |
| Expected divergences per week | About 1 |

Even a careful process with a 1% slip rate produces about one new divergence a week at this scale. Without detection, they accumulate: after a year, dozens of agents differ from their records, which matches the incident's 19 against 11. The answer is not a more careful process alone; it is a loop that finds each slip within minutes, so that divergences never accumulate.

---

## 94.3 Prescriptive Solution

### 94.3.1 Immediate Containment

1. Use gateway logs (X6) to list every agent and model actually in use; act on the retirement from that list, not the registry.
2. Complete stalled rollouts; remove out-of-band overrides.
3. Close the old pipeline or make it update F1.

### 94.3.2 Durable Fix: Running State as the Source of Truth

**1. Runtime attestation.** Every worker reports, at start and every minute: agent identifier, bundle version and manifest hash it loaded, harness version, resolved model versions per route, configuration hash, and a software bill of materials summary. The report comes from the process itself, after loading.

**2. Gateway attestation.** X6 reports the resolved model for every call by agent and bundle; X9 reports tool versions called.

**3. One inventory.** The fleet inventory is the latest attestation state, joined to F1 (owner, risk tier, purpose) and F3 (intended bundle). It answers "what is running" from evidence and "what should be running" from records.

**4. Reconciliation loop.** Every five minutes, a reconciler compares running with declared and released state and raises drift findings by kind (94.2.2).

**5. Drift objectives and actions.**

| Drift | Detection objective | Action |
| :--- | :--- | :--- |
| Incomplete rollout | 15 minutes after rollout deadline | Complete or roll back |
| Hidden reference | Within one day | Fix manifest; route via bundle |
| Out-of-band override | 15 minutes | Revert; investigate access |
| Unregistered agent | 15 minutes | [Chapter 57](057-agent-live-without-approval.md) procedure |
| Stale ownership | Weekly | Reassign owner |

**6. Fleet queries as a product.** The inventory supports the questions that matter under time pressure: which agents use model M; which run harness version H; which tenant workers differ from their bundle.

```mermaid
flowchart LR
    W["Workers (1,200)<br/>attest every 60 s"] --> AS[("Attestation store<br/>latest state")]
    X6["X6 resolved models"] --> AS
    X9["X9 tool versions"] --> AS
    F1[("F1 registry<br/>owner, tier, intended")] --> REC["Reconciler<br/>every 5 min"]
    F3[("F3 active bundles")] --> REC
    AS --> REC
    REC --> INV[("Fleet inventory")]
    REC --> DR["Drift findings<br/>by kind"]
    DR --> OWN["Agent owner"]
    INV --> Q["Fleet queries:<br/>model M, harness H, tenant T"]
```

**Figure 94.1 Inventory from running state.**

### 94.3.3 Answering the Retirement Question

With attestations, the provider retirement becomes a query: agents whose resolved model on any route equals the retiring version, with owner and bundle. In the incident, that query would have returned 19 agents on day one, with the reason for each (primary route, fallback route, override), instead of 11 from the registry and a week of discovery.

### 94.3.4 The Fleet Health Report

The inventory also supports a weekly fleet report for platform leadership, which turns version hygiene into a managed quantity rather than a discovery during emergencies.

| Measure | Definition | Target (illustrative) |
| :--- | :--- | :--- |
| Attestation coverage | Share of production workers attesting | 100% |
| Reconciled agents | Share of agents with running equal to declared | 100% outside rollout windows |
| Open drift findings | Count by kind and age | Zero past objective |
| Model version spread | Distinct model versions in use across the fleet | Declining toward the qualified set |
| Harness version spread | Agents on each harness version | No agent more than two minor versions behind |
| Deprecated dependencies | Agents on versions with retirement dates or advisories | Each with a migration date |
| Ownerless agents | Agents whose owner is not a current team | Zero |

Spread measures matter because each distinct version is something the platform must support, qualify and secure. A fleet with fewer versions responds faster to retirements and advisories.

### 94.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Attestation code in every worker | Harness dependency | Part of the harness; not optional |
| Reconciliation noise during rollouts | Transient drift findings | Suppress during declared rollout windows, up to their deadline |
| Strict overrides policy | Slower emergency changes | Emergency changes go through F3 with an expedited path |

### 94.3.6 Residual Risk

- A compromised or faulty worker can attest falsely; gateway attestation is an independent cross-check.
- Agents running outside the platform (vendor-hosted, other teams' tools) do not attest; [Chapter 57](057-agent-live-without-approval.md)'s discovery methods cover them.
- Attestation shows what was loaded, not how it behaves; behavior is the job of evaluation and monitoring.

### 94.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Small fleet (a few agents) | Manual reconciliation may suffice; still pin and attest. |
| Workers short-lived (serverless) | Attest per invocation via gateway; worker attestation at start. |
| Regulated inventory requirements | Retain attestation history as evidence. |

### 94.3.8 The Decision Leadership Must Make

1. **Make running state the source of truth** for the fleet inventory.
2. **Require attestation** from every agent runtime as a condition of production.
3. **Set drift detection objectives** and assign owners for drift findings.

---

## 94.4 Engineering Execution

### 94.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Attestation in harness and runtime | Harness team |
| 2 | Gateway resolved-model and tool-version reports | Gateway teams |
| 3 | Attestation store and fleet inventory | Platform team |
| 4 | Reconciler and drift findings | Platform team |
| 5 | Fleet query interface | Platform team |
| 6 | Close bypass pipelines | Release team |

### 94.4.2 Attestation Message

```json
{
  "worker_id": "w-…",
  "agent_id": "agent-carrier-delay-remedy",
  "tenant_id": "tenant-…",
  "bundle_version": 14,
  "manifest_hash": "sha256:…",
  "harness_version": "2.18.3",
  "resolved_models": {"primary": "<model version>", "fallback": "<model version>"},
  "config_hash": "sha256:…",
  "sbom_digest": "sha256:…",
  "started_ts": "…",
  "attested_ts": "…"
}
```

### 94.4.3 Reconciler

```python
"""Compare running state with declared and released state; emit drift findings."""


def reconcile(registry, active_bundles, attestations, bundle_hashes, in_rollout):
    findings = []
    seen = set()
    for a in attestations:
        seen.add(a["agent_id"])
        reg = registry.get(a["agent_id"])
        if reg is None:
            findings.append({"kind": "unregistered_agent", "agent": a["agent_id"]})
            continue
        target = active_bundles.get(a["agent_id"])
        if a["bundle_version"] != target and not in_rollout(a["agent_id"]):
            findings.append({"kind": "incomplete_rollout", "agent": a["agent_id"],
                             "worker": a["worker_id"], "running": a["bundle_version"], "target": target})
        if a["config_hash"] != bundle_hashes.get((a["agent_id"], a["bundle_version"])):
            findings.append({"kind": "out_of_band_override", "agent": a["agent_id"],
                             "worker": a["worker_id"]})
    for agent_id in registry:
        if agent_id not in seen and registry[agent_id].get("status") == "active":
            findings.append({"kind": "declared_not_running", "agent": agent_id})
    return findings
```

### 94.4.4 Retirement Query Sequence

```mermaid
sequenceDiagram
    autonumber
    participant PRV as Provider notice
    participant PT as Platform team
    participant INV as Fleet inventory
    participant OWN as Agent owners
    participant F3 as F3 Release
    PRV->>PT: model version retiring on date D
    PT->>INV: agents with resolved model = retiring version
    INV-->>PT: 19 agents, route and owner for each
    PT->>OWN: migration tickets with date
    OWN->>F3: release bundles with qualified replacement (Ch 21)
    INV-->>PT: daily count until zero
```

**Figure 94.2 A model retirement driven by the inventory.**

### 94.4.5 Rollout Completion Rule

```yaml
rollout_completion:
  deadline_minutes_after_start: 60
  required: all_workers_attest_target_bundle
  on_deadline_missed:
    action: raise_drift_finding
    kind: incomplete_rollout
    options: [complete, roll_back]
  worker_bundle_refresh:
    mode: watch_pointer          # workers subscribe to F3 pointer changes
    max_staleness_minutes: 5
  overrides:
    runtime_config_writes: f3_only
    emergency_path: f3_expedited_with_record
```

Workers subscribe to the bundle pointer instead of reading it once at start, so a pointer change reaches long-lived workers within minutes, and a rollout has a deadline after which the mixed state becomes a finding instead of a permanent condition.

### 94.4.6 Runbook: Drift Finding

1. Open the finding; confirm with the latest attestations.
2. For incomplete rollout: complete or roll back the bundle.
3. For overrides: revert through F3; review who had access to change runtime config.
4. For unregistered agents: follow [Chapter 57](057-agent-live-without-approval.md).
5. Close the finding when attestations match.

---

## 94.5 Verification

### 94.5.1 Reproducible Test

1. In staging, create each kind of drift: stall a rollout, edit config directly, add a fallback route outside the bundle, deploy an agent through a bypass path.
2. Measure detection time for each.
3. Run the retirement query and compare with ground truth.

### 94.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Inventory matches running workloads | 100% of workers attested and reconciled |
| Drift detection | Within the objectives in 94.3.2 |
| Retirement query | Matches ground truth exactly |
| Workers without attestation | Zero in production |

### 94.5.3 Sign-Off Evidence

- Drift test report.
- Inventory reconciliation report.
- Retirement query test.

### 94.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Workers not attesting | Any for over 5 minutes |
| Open drift findings past objective | Any |
| Agents on deprecated harness or model | Count, with dates |
| Version spread per agent | More than one bundle outside rollout windows |

### 94.5.5 What the Test Does Not Prove

Seeded drift is drift the test designers thought of. New sources of divergence appear with new runtimes and pipelines. The independent gateway view is the defense: anything that calls a model or tool appears there, whether or not it attests. A periodic comparison of gateway-observed agents with attested agents catches what attestation misses.

---

## 94.6 Leadership Directive

> **Directive: the fleet inventory is built from what is actually running, and any divergence from what should be running is found within minutes.**
>
> **Owner:** Head of AI platform engineering.
>
> **Deliver:** gateway-based census and bypass closure now; worker attestation, reconciler, inventory and fleet queries within one quarter.
>
> **Evidence to bring to review:** reconciliation status, drift findings by kind, time to answer retirement and advisory questions.
>
> **Escalate immediately if:** a worker runs without attesting; a drift finding passes its objective; or a retirement or advisory question cannot be answered from the inventory within an hour.
