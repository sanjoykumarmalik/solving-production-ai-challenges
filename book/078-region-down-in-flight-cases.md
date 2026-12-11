# Chapter 78. The Region Is Down. What Happens to In-Flight Cases?

> **Context in brief.** [Chapter 73](073-failover-region-no-capacity.md) asked whether the secondary region has capacity. This chapter asks whether it has the truth. When a region fails, thousands of cases in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) are mid-workflow: some waiting, some analyzing, some in the middle of committing an action to an external system. The **X2 Workflow Orchestrator** holds their state, the **X8 Memory Service** holds context, and the **F6 Decision Record Ledger** holds the record of what was decided. This chapter sets recovery point and recovery time objectives for each, decides the failover model, and defines the drill that proves in-flight cases recover without duplicated commits.

---

## 78.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

During a regional cloud incident, the platform failed over to its secondary region. Workflow state was replicated asynchronously across regions, and the last few seconds of progress had not arrived. In the secondary region, about a hundred workflows resumed from a step earlier than the one they had reached. Some of those steps had already sent bookings to the alternate carrier or refunds to payments. Most of these tools used idempotency keys ([Chapter 28](028-timeout-after-booking-retry.md)) and the repeats were harmless. Two did not: a legacy notification tool sent duplicate messages to customers, and a goodwill credit tool, added by a team after the idempotency standard, issued about a dozen duplicate credits. Separately, the decision ledger's last records in the primary region had not replicated, so for a short window the secondary region could not show the basis of decisions it could see had been executed.

| Item | Detail |
| :--- | :--- |
| Symptom | A regional outage strands cases mid-workflow and repeats some steps on recovery. |
| Expected behavior | Each store has a recovery point and time objective matched to its role; resumed steps are safe to repeat; the ledger loses nothing; a drill proves it. |
| Observed behavior | Asynchronous replication with unmeasured lag; two non-idempotent tools; ledger gap. |
| Business exposure | Duplicate credits and messages; inability to account for decisions; customer confusion. |
| Urgency | High for organizations relying on regional failover. |
| Accountable decision-maker | Chief technology officer. |
| Recommended first action | Inventory tools without idempotency; set and measure replication objectives per store. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X2 Workflow Orchestrator; X8 Memory Service; F6 Decision Record Ledger; X9. |

---

## 78.2 Diagnosis

### 78.2.1 Objectives per Store

[Chapter 1](001-enterprise-agent-fleet-platform.md) (Table 1.9) set illustrative recovery objectives. This chapter treats them as decisions with consequences.

| Store | Recovery point objective (Table 1.9) | What a nonzero recovery point means | Recovery time objective (Table 1.9) |
| :--- | :--- | :--- | :--- |
| X2 workflow state | Near zero within region | Steps re-executed after failover | 15 minutes |
| F6 decision ledger | Zero | Decisions executed without a record | 4 hours for reads; writes buffered |
| X8 memory | 24 hours | Agents lose recent hints; they operate without them | 24 hours |
| X7 retrieval index | Rebuildable | Retrieval degraded until restored ([Chapter 79](079-vector-index-corrupt-rebuild-two-days.md)) | 4 hours via standby |
| X10 approval queue | Derived from X2 | Pending approvals re-presented | With X2 |

The incident's two failures map to two rows: X2's cross-region recovery point was not near zero, and F6's was not zero.

### 78.2.2 How Many Cases Are Affected

*Calculated expectation, illustrative, using assumption A3, with additional assumptions of about 10 persisted step transitions per case, a cross-region replication lag of 5 seconds, and external commits taking about 2 seconds each.*

| Quantity | Value |
| :--- | :--- |
| Step transitions per second at 120 cases per minute | About 20 |
| Transitions lost with 5 seconds of lag | About 100 |
| External commits per second (bookings, refunds, messages) | About 2 to 3 |
| Commits in flight or within the lag window at failure | About 10 to 15 |

About 100 steps re-run after failover. Of those, roughly 10 to 15 include an external commit whose outcome the secondary region does not know. Every one of those is safe only if the commit is idempotent or can be looked up before it is repeated.

```mermaid
sequenceDiagram
    autonumber
    participant P as Primary X2
    participant S as Secondary X2
    participant X9 as X9 Gateway
    participant S6 as Payments
    P->>X9: issue credit (key case-…:credit:1)
    X9->>S6: credit request with key
    S6-->>X9: credited
    Note over P: Region fails before step completion replicates
    S->>S: resume from last replicated step
    S->>X9: issue credit (same key case-…:credit:1)
    X9->>S6: credit request with same key
    S6-->>X9: already processed, returns original result
    S->>S: continue, no duplicate
```

**Figure 78.1 Why idempotency makes asynchronous replication safe for commits.** Without the key, step 6 would issue a second credit.

### 78.2.3 Competing Causes of Duplicates After Failover

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Tool without idempotency** | Repeat creates a second effect. | K2 contract lacks key support. | Tool registry. |
| **Key not stable across regions** | Key derived from region-local data. | Key composition. | Harness code. |
| **Replication lag larger than assumed** | More steps re-run. | Measured lag at failure. | X2 replication metrics. |
| **Downstream dedup window too short** | System forgets keys. | Partner key retention. | System contracts. |

### 78.2.4 Evidence Query

```sql
-- Commits repeated after failover: same case and action within the failover window
SELECT c.case_id, c.tool, count(*) AS attempts,
       count(DISTINCT c.idempotency_key) AS distinct_keys,
       count(DISTINCT c.external_ref) AS distinct_effects
FROM x9_tool_calls c
WHERE c.ts BETWEEN :failover_ts - interval '2 minutes' AND :failover_ts + interval '60 minutes'
  AND c.consequential
GROUP BY 1, 2
HAVING count(DISTINCT c.external_ref) > 1;
```

Rows with more than one distinct external effect are duplicated commits.

### 78.2.5 Why Not Replicate Everything Synchronously

*Calculated expectation, illustrative, using assumption A3 and the extra assumptions in 78.2.2, plus an assumed cross-region round trip of 40 milliseconds.*

Synchronous replication of every X2 transition would add one cross-region round trip to each of about 20 transitions per second, and to every step of every case. At 10 transitions per case that is about 0.4 seconds per case, which is small next to model latency. The cost that matters is availability, not latency: with synchronous replication, a slow or partitioned secondary region stalls the primary. A single regional network fault would then stop all cases, not just the cases in the failed region.

The ledger is different in two ways. Its writes are fewer (one per consequential decision, roughly 2 to 3 per second at surge), and losing one is not recoverable by re-running a step, because the evidence of why the decision was made exists only in that record. So this chapter pays the synchronous cost where loss is unrecoverable and relies on idempotency where loss is recoverable.

| Store | Loss recoverable by re-running? | Replication | Reason |
| :--- | :--- | :--- | :--- |
| X2 workflow state | Yes, if tools are idempotent | Asynchronous with lag objective | Availability matters more |
| F6 decision ledger | No | Synchronous | Records are evidence |
| X8 memory | Yes, by operating without it | Asynchronous, daily | Hints, not facts |

---

## 78.3 Prescriptive Solution

### 78.3.1 Immediate Containment

1. Identify duplicates with the evidence query; remediate under [Chapter 77](077-undo-yesterdays-decisions.md)'s program.
2. Disable the two non-idempotent tools until fixed, or route their actions through a lookup-before-commit step.
3. Measure current cross-region replication lag for X2 and F6.

### 78.3.2 Durable Fix: Objectives, Failover Model and Safe Resumption

**1. Every consequential tool is idempotent or lookup-guarded.** Tools accept a stable idempotency key derived from case, step and action, never from region-local identifiers. Where the downstream system cannot honor keys, the step first looks up whether the effect exists.

**2. The decision ledger has a zero recovery point.** F6 writes are synchronously replicated to the secondary region before the action proceeds, or the action waits ([Chapter 56](056-auditors-ask-why-refund.md)). The latency cost is accepted for consequential decisions only.

**3. Workflow state replication lag is an objective, measured.** X2 cross-region lag is monitored against its objective; if it rises above, consequential steps can be paused until it recovers, trading throughput for bounded loss.

**4. The failover model is chosen explicitly.**

| Model | Behavior | Recovery point | Fits |
| :--- | :--- | :--- | :--- |
| Active-passive, asynchronous | Secondary takes over from replicated state | Seconds; steps re-run | Most workloads, with idempotent tools |
| Active-passive, synchronous for ledger only | As above, plus zero loss of decision records | Zero for F6 | This book's recommendation |
| Active-active, partitioned by case | Each region owns some cases; failover moves ownership | Per-region; more complex | Large fleets |

**5. Resumption is conservative.** After failover, resumed workflows re-run their last step only through tools that are idempotent or lookup-guarded. Steps involving non-guarded tools are routed to human review instead.

**6. Memory and retrieval degrade gracefully.** X8 memory loss is tolerated (agents run without recent hints); X7 runs from standby ([Chapter 79](079-vector-index-corrupt-rebuild-two-days.md)).

```mermaid
flowchart TD
    F["Region fails"] --> S["Secondary X2 active<br/>from replicated state"]
    S --> L["Ledger F6: complete<br/>(synchronous replication)"]
    S --> R["Resume each workflow<br/>from last replicated step"]
    R --> T{"Last step uses<br/>idempotent or lookup-guarded tool?"}
    T -->|Yes| RE["Re-run safely"]
    T -->|No| HR["Route to human review<br/>with ledger evidence"]
    RE --> C["Continue"]
    HR --> C
```

**Figure 78.2 Safe resumption after failover.**

### 78.3.3 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Synchronous ledger replication | Added latency per consequential decision | Ledger records are small; latency within step budget |
| Pausing on replication lag | Throughput loss when lag rises | Rare; lag alerting |
| Human review for non-guarded tools | Load after failover | Eliminate non-guarded tools over time |
| Active-active | Complexity | Only when continuity needs justify it |

### 78.3.4 Residual Risk

- Downstream systems that forget idempotency keys after a short window can still duplicate if resumption is delayed beyond it.
- A failure during synchronous ledger replication pauses consequential actions; that is intended, but it reduces throughput during regional instability.
- Human review after failover adds load at the same time as [Chapter 73](073-failover-region-no-capacity.md)'s capacity constraints.

### 78.3.5 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Single region by business decision | Same idempotency rules for zone or node failures; document regional risk. |
| Regulated records require zero loss everywhere | Synchronous replication for X2 as well, with latency cost. |
| Downstream systems lack keys and lookups | Route their actions through human confirmation after any failover. |

### 78.3.6 The Decision Leadership Must Make

1. **Approve recovery objectives per store**, including zero recovery point for the decision ledger.
2. **Require every consequential tool to be idempotent or lookup-guarded** before production.
3. **Choose the failover model** and fund the disaster recovery drill.

---

## 78.4 Engineering Execution

### 78.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Inventory and fix non-idempotent tools | Tool owners; gateway team |
| 2 | Stable idempotency keys in harness | Harness team |
| 3 | Synchronous cross-region ledger replication | Platform team |
| 4 | Replication lag objectives and pause rule | Orchestrator team |
| 5 | Resumption policy for non-guarded steps | Orchestrator team; operations |
| 6 | Disaster recovery drill with in-flight cases | Platform team |

### 78.4.2 Store Objectives

```yaml
recovery_objectives:
  x2_workflow_state:
    rpo_cross_region_s: 5
    rto_min: 15
    on_lag_above_rpo: pause_consequential_steps
  f6_decision_ledger:
    rpo_s: 0
    replication: synchronous_cross_region
    on_replication_failure: hold_action
  x8_memory:
    rpo_hours: 24
    degraded_mode: operate_without_memory
  x7_retrieval:
    recovery: standby_index   # Chapter 79
tools:
  requirement: idempotent_or_lookup_guarded
  key_format: "{case_id}:{step_id}:{action}:{attempt_group}"
```

### 78.4.3 Lookup-Guarded Commit

```python
"""X9: for tools without idempotency, look up the effect before committing."""


def guarded_commit(tool, case_id, step_id, params, lookup, commit):
    marker = f"{case_id}:{step_id}:{tool}"
    existing = lookup(tool, marker)          # search downstream system by marker or attributes
    if existing is not None:
        return {"status": "already_done", "external_ref": existing}
    result = commit(tool, params, marker=marker)
    return {"status": "done", "external_ref": result["ref"]}
```

The marker is written into the downstream record (for example, a reference field), so the lookup can find it after failover.

### 78.4.4 Drill Design

```mermaid
sequenceDiagram
    autonumber
    participant GEN as Surge load
    participant P as Primary region
    participant S as Secondary region
    participant ST as System stubs S1, S2, S6, S5
    participant AUD as Drill auditor
    GEN->>P: 120 cases per min, commits in flight
    Note over P: Hard-stop primary at random moment
    S->>S: failover, resume workflows
    S->>ST: resumed commits with keys
    ST-->>AUD: all effects with keys and timestamps
    AUD->>AUD: count duplicates, ledger gaps, RTO
```

**Figure 78.3 Disaster recovery drill with in-flight cases.**

### 78.4.5 Runbook: Regional Failover, State Correctness

1. Confirm F6 replication was synchronous up to the failure; record any gap.
2. Confirm X2 replication lag at failure; estimate re-run steps.
3. Resume workflows under the conservative policy; watch human review queue for non-guarded steps.
4. Run the duplicate evidence query after one hour; remediate any duplicates.
5. Report recovery point and time achieved per store.

### 78.4.6 Ownership and Fencing

Only one region may advance a workflow at a time. Each workflow carries an ownership epoch. When the secondary region takes over, it increments the epoch in a store both regions consult, and X9 rejects any commit that carries an older epoch. If the primary region is slow rather than dead and tries to continue a workflow it no longer owns, its commits are refused rather than duplicated.

```python
"""X9: reject commits from a region that no longer owns the workflow."""


def check_epoch(workflow_id, commit_epoch, current_epoch_of):
    current = current_epoch_of(workflow_id)
    if commit_epoch < current:
        return {"allowed": False, "reason": "stale_owner", "current_epoch": current}
    return {"allowed": True}
```

The epoch store must itself survive the failure, so it lives with the synchronously replicated ledger rather than with asynchronously replicated workflow state.

---

## 78.5 Verification

### 78.5.1 Reproducible Test

1. Run the drill at surge load with a hard stop of the primary region.
2. Count external effects per case and action in the stubs; compare with intended effects.
3. Compare F6 records with executed effects; measure recovery times.

### 78.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Duplicated commits after failover | Zero |
| Executed effects without F6 record | Zero |
| X2 recovery time | Within objective (15 minutes in Table 1.9) |
| X2 re-run steps | Consistent with measured lag |
| Consequential tools idempotent or guarded | 100% |

### 78.5.3 Sign-Off Evidence

- Drill report with duplicate count, ledger comparison and timings.
- Tool inventory with idempotency status.
- Replication lag history.

### 78.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Cross-region lag for X2 | Above objective |
| F6 synchronous replication failures | Any |
| New tool without idempotency or guard | Blocked at registration |
| Time since last drill | Beyond six months |

### 78.5.5 What the Drill Does Not Prove

A drill stops the primary cleanly at a moment chosen by the test. Real failures can be partial: a region that is slow rather than down, network partitions in which both regions believe they are primary, or storage that fails silently. Partition handling (only one region may own a workflow at a time) needs its own test, and the ownership mechanism should be the same one the drill exercises, so that the clean case and the messy case share code.

### 78.5.6 Drill Schedule

| Drill | Frequency | Load | Passes when |
| :--- | :--- | :--- | :--- |
| Clean regional stop | Twice a year | Surge rate (A3) | Acceptance criteria in 78.5.2 met |
| Slow primary (partial failure) | Yearly | Baseline rate (A1) | Stale-owner commits refused, zero duplicates |
| Ledger replication failure | Quarterly, in staging | Baseline rate | Consequential actions held, none executed without record |

---

## 78.6 Leadership Directive

> **Directive: a regional failure loses no decision records and repeats no commits; every store has an objective that is measured and drilled.**
>
> **Owner:** Chief technology officer.
>
> **Deliver:** non-idempotent tools fixed or guarded and lag measured now; synchronous ledger replication, resumption policy and a drill with in-flight cases within two quarters.
>
> **Evidence to bring to review:** drill results (duplicates, ledger gaps, recovery times) and tool inventory.
>
> **Escalate immediately if:** any duplicate commit follows a failover; the ledger loses a record; or a consequential tool is registered without idempotency.
