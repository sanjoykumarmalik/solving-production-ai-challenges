# Chapter 71. The Case Database Became the Bottleneck

> **Context in brief.** The **X2 Workflow Orchestrator** in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) persists every case's state and history: each step, tool result, timer and decision. The **X8 Memory Service** stores case and customer memory. Chapters [62](062-workers-idle-cases-not-moving.md) and [63](063-fifty-thousand-workflows-waiting.md) moved waiting out of worker slots and into this durable state, which makes the state store more important, not less. This chapter covers the surge in which write latency on workflow and case state rises with volume until the store, not the models or the workers, limits throughput. It sets out state partitioning and history management, and the test that proves the store has twice the forecast headroom.

---

## 71.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

Ninety minutes into the surge load test, the orchestrator's state-write latency rose from tens of milliseconds to several seconds. Steps that should have taken 40 seconds took minutes, because each step waited to persist its result before the next could be scheduled. Token usage fell, worker slots emptied, and the whole case path slowed. Two causes were found. First, the state store was partitioned by tenant; during the event most writes came from Tenant A, so one partition took most of the load while others idled. Second, workflows stored full prompts and tool payloads inline in their history, so each history event was large, and waiting workflows that resumed several times ([Chapter 63](063-fifty-thousand-workflows-waiting.md)) had histories of hundreds of events, which were read in full on every resumption.

| Item | Detail |
| :--- | :--- |
| Symptom | Write latency on workflow and case state rises with volume. |
| Expected behavior | The state store sustains at least twice the forecast write rate with latency within objective; no partition is hot; history size per workflow is bounded. |
| Observed behavior | Tenant-keyed partitions with one hot partition; large inline payloads; unbounded histories. |
| Business exposure | Platform-wide slowdown during the surge; upstream investments wasted. |
| Urgency | High for surge readiness. |
| Accountable decision-maker | Head of platform engineering. |
| Recommended first action | Repartition by case identifier hash; store payloads by reference; bound history length. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X2 Workflow Orchestrator persistence; X8 Memory Service. |

---

## 71.2 Diagnosis

### 71.2.1 Write Rate and Volume

*Calculated expectation, illustrative, using assumptions A3 and A5, with additional assumptions of 60 history events per case and an average event size of 20 KB with payloads inline or 2 KB with payloads stored by reference.*

| Quantity | Payloads inline | Payloads by reference |
| :--- | :--- | :--- |
| History events per second at 120 cases per minute | 120 | 120 |
| Write volume per second | About 2.4 MB | About 0.24 MB |
| Write volume over the 180-minute outage | About 26 GB | About 2.6 GB |
| Twice-forecast design target, events per second | 240 | 240 |

The event rate is modest. The volume with inline payloads is ten times larger, and the read volume is larger still, because every resumption of a workflow reads its history.

### 71.2.2 Hot Partitions

*Calculated expectation, illustrative, using the [Chapter 70](070-one-tenant-starved-everyone.md) noisy-neighbor scenario in which Tenant A generates most arrivals, with 60 events per case.*

| Partition key | Partitions | Writes per second on the busiest partition (Tenant A at 114 of 120 per min) |
| :--- | :--- | :--- |
| Tenant | 4 | About 114 |
| Case identifier hash | 32 | About 3.8 |

A tenant key looks natural for isolation ([Chapter 52](052-cached-answer-wrong-tenant.md)), but it concentrates load exactly when one tenant surges. Isolation is achieved by access policy and keys within each record; distribution is achieved by hashing on a high-cardinality identifier.

### 71.2.3 History Growth and Read Amplification

*Calculated expectation, illustrative, with an additional assumption of 300 history events for a workflow that waited and resumed several times.* A workflow whose history is read in full on each resumption reads 300 × 20 KB = 6 MB per resumption with inline payloads, or 0.6 MB with references. During the recovery burst ([Chapter 63](063-fifty-thousand-workflows-waiting.md)), with about 108 resumptions per minute, that is about 650 MB per minute of history reads with inline payloads, against about 65 MB per minute with references. Bounding history length, by closing a workflow's history and continuing with a fresh one that carries only current state, caps this further.

```mermaid
flowchart LR
    subgraph BEFORE["Before"]
        W1["Workflow history<br/>300 events × 20 KB inline"] --> R1["Full read on each resume<br/>6 MB"]
    end
    subgraph AFTER["After"]
        W2["Current state + last N events<br/>2 KB each, payloads by ref"] --> R2["Read on resume<br/>well under 1 MB"]
        W2 --> OS[("Object store<br/>prompts, tool payloads")]
    end
```

**Figure 71.1 History management.** Payloads move to an object store; history is bounded by continuing into a fresh history with current state.

### 71.2.4 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Hot partition** | One partition saturated. | Write latency and throughput by partition. | State store metrics. |
| **Large events** | Bandwidth or storage engine pressure. | Bytes per event distribution. | X2 history statistics. |
| **Long histories** | Read amplification on resume. | Events per workflow; read bytes per resume. | X2. |
| **Lock contention** | Many writers to the same record. | Lock waits. | State store. |
| **Index or compaction pressure** | Background work competing. | Compaction metrics. | State store. |

### 71.2.5 Evidence Query

```sql
-- Write latency and volume by partition, and history size distribution, during the test
SELECT p.partition_id,
       count(*) AS writes,
       percentile_cont(0.99) WITHIN GROUP (ORDER BY p.write_ms) AS p99_write_ms,
       sum(p.bytes) / 1e6 AS mb_written
FROM x2_state_writes p
WHERE p.ts BETWEEN :start AND :end
GROUP BY p.partition_id
ORDER BY writes DESC;

SELECT width_bucket(h.event_count, 0, 600, 6) AS bucket, count(*) AS workflows,
       avg(h.total_bytes) / 1e6 AS avg_mb
FROM x2_workflow_history_stats h
GROUP BY 1 ORDER BY 1;
```

### 71.2.6 Why a Slow Store Slows Everything

State writes sit on the path of every step: a step's result must be durable before the next step is scheduled, or a crash would lose it ([Chapter 29](029-worker-crash-case-started-over.md)). Write latency therefore adds directly to the time each case takes, and, where a worker slot waits for the write to complete, to slot-holding time. *Calculated expectation, illustrative, using assumptions A11 and A12, with an additional assumption of 20 persisted transitions per case whose writes are awaited inside the slot.* If write latency rises from 20 milliseconds to 3 seconds, each case gains about 60 seconds of slot time. Without outage timeouts, slot capacity falls from 600 to 400 × 60 ÷ 100 = 240 cases per minute; with the A12 timeouts still held in slot, it falls from 184.6 to 400 × 60 ÷ 190 ≈ 126 cases per minute, close to the token cap. A database problem becomes a worker problem, then a throughput problem, and the dashboards for workers and models show symptoms of a cause they cannot see.

---

## 71.3 Prescriptive Solution

### 71.3.1 Immediate Containment

1. Raise the state store's capacity for the hot partition if the store allows; this buys time only.
2. Stop writing full prompts and tool payloads into history; write references.
3. For waiting workflows with long histories, continue into fresh histories with current state.

### 71.3.2 Durable Fix: Partitioning and History Management

**1. Partition by a high-cardinality key.** Workflow and case state are partitioned by a hash of the case identifier, giving even distribution regardless of which tenant or carrier is surging. Tenant isolation is enforced by access policy and tenant keys in every record ([Chapter 52](052-cached-answer-wrong-tenant.md)).

**2. Store payloads by reference.** Prompts, model outputs, tool requests and results are written to an object store, with content hashes, under the tenant's residency and retention rules (Chapters [53](053-data-outside-region.md) and [54](054-secrets-in-traces.md)). History events carry the reference and a small summary.

**3. Bound history length.** Each workflow type has a maximum history length. When reached, the workflow continues into a fresh history carrying current state and a reference to the previous history. Long-waiting workflows ([Chapter 63](063-fifty-thousand-workflows-waiting.md)) do this after each resumption cycle.

**4. Separate hot and cold state.** Open cases stay in the primary store; closed cases move to an archive with the F6 decision record as the durable account ([Chapter 56](056-auditors-ask-why-refund.md)).

**5. Size for twice the forecast.** The store is provisioned and tested for twice the forecast write rate, because surges exceed forecasts and recovery bursts follow them.

**6. Measure per partition.** Latency and throughput are monitored per partition, not only in aggregate, so that a hot partition is visible before it slows the platform.

```mermaid
flowchart TD
    C["Case event"] --> H["hash(case_id) mod 32"]
    H --> P1[("Partition 0")]
    H --> P2[("Partition 1")]
    H --> PN[("… Partition 31")]
    C --> OS[("Object store:<br/>payloads by reference")]
    P1 --> L{"History length<br/>above bound?"}
    L -->|Yes| CN["Continue with fresh history<br/>carry current state"]
    L -->|No| K["Keep appending"]
```

**Figure 71.2 Partitioning by case hash, payloads by reference, bounded history.**

Moving from tenant partitions to hash partitions changes how tenant isolation is achieved, and the security team should agree the change before it is made. Under tenant partitioning, a query that forgets its tenant filter can only see one tenant's partition if access is also scoped per partition. Under hash partitioning, every partition holds every tenant's records, so isolation rests on the tenant key in each record, row-level access policy in the store, and the canary isolation suite from [Chapter 52](052-cached-answer-wrong-tenant.md), which must cover the new layout before production traffic moves. For tenants whose contracts require physical separation, the condition in 71.3.5 applies: they get their own store, sized for their own surge.

### 71.3.3 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Hash partitioning | Per-tenant queries span partitions | Secondary index or analytical copy for reporting |
| Payloads by reference | Two stores to manage; extra read for debugging | Content hashes; retention aligned |
| Bounded history | Older events not in the live history | Linked previous histories; F6 records for audit |
| Twice-forecast sizing | Cost of headroom | Elastic capacity where the store supports it |

### 71.3.4 Residual Risk

- Repartitioning a live store is a migration with its own risk; it is planned and rehearsed outside surge periods.
- Object store availability becomes part of the critical path for resumption; it needs its own objectives.
- Engines differ in how they bound history; the principle holds, the mechanism varies.

### 71.3.5 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Regulated tenant requires physical separation | Separate store per tenant, each sized for that tenant's surge. |
| Write rate far below store capacity even at twice forecast | Keep current partitioning; still bound history. |
| Store offers automatic hot-partition splitting | Rely on it after testing that it reacts within the surge timescale. |

### 71.3.6 The Memory Service Has the Same Problem

X8 stores customer and case memory, and its natural key is the customer. A business customer with a 200-parcel consignment ([Chapter 64](064-one-exception-two-hundred-subtasks.md)) or a tenant whose customers are concentrated in one region produces the same hot-key pattern at a finer grain: one customer's memory record receives many concurrent updates. X8 applies the same principles: append-only memory entries keyed by case and customer rather than a single mutable record per customer, bounded memory per customer with summarization of older entries, and per-key write rate monitoring. Memory reads during the recovery burst follow the same bound as history reads.

### 71.3.7 The Decision Leadership Must Make

1. **Fund the state store for twice the forecast write rate**, tested.
2. **Approve the repartitioning migration** and its timing.
3. **Require payloads by reference and bounded histories** as platform standards.

---

## 71.4 Engineering Execution

### 71.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Payloads by reference in X2 history | Orchestrator team |
| 2 | Bounded history with continuation per workflow type | Orchestrator team; agent teams |
| 3 | Repartition by case hash | Orchestrator team; database team |
| 4 | Per-partition monitoring | Telemetry team |
| 5 | Archive of closed cases | Orchestrator team; records management |
| 6 | Twice-forecast write test | Platform team |

### 71.4.2 History Policy

```yaml
workflow_history:
  payload_storage: object_store_by_reference
  max_event_bytes: 4096
  max_events_per_history:
    delay_case: 200
    bulk_consignment_parent: 500
  on_max: continue_with_current_state
  partition:
    key: hash(case_id)
    partitions: 32
  archive:
    closed_after_days: 30
    keep: [f6_decision_records]
```

### 71.4.3 Write Path

```python
"""X2: append an event with payload by reference; continue history when bounded."""
import hashlib
import json


def append_event(store, objects, case, event, max_events):
    payload = event.pop("payload", None)
    if payload is not None:
        body = json.dumps(payload, sort_keys=True).encode()
        ref = "sha256:" + hashlib.sha256(body).hexdigest()
        objects.put(ref, body, tenant=case["tenant"], region=case["region"])
        event["payload_ref"] = ref
    partition = int(hashlib.sha256(case["case_id"].encode()).hexdigest(), 16) % 32
    n = store.append(partition, case["history_id"], event)
    if n >= max_events:
        new_id = store.continue_history(partition, case["history_id"], state=case["state"])
        case["history_id"] = new_id
    return case
```

### 71.4.4 Write Test

```mermaid
sequenceDiagram
    autonumber
    participant GEN as Generator at 2× forecast
    participant X2 as X2 Orchestrator
    participant ST as State store (32 partitions)
    participant OS as Object store
    participant MON as Per-partition metrics
    GEN->>X2: 240 cases per min, Tenant A dominant
    X2->>OS: payloads by reference
    X2->>ST: events to hashed partitions
    ST-->>MON: p99 write latency and writes per partition
    GEN->>X2: recovery burst, 50,000 resumptions (Ch 63)
    X2->>ST: bounded history reads
    ST-->>MON: read bytes per resume, latency
```

**Figure 71.3 Twice-forecast write test, including the recovery burst.**

### 71.4.5 Runbook: State Write Latency Rising

1. Check latency per partition; if one partition is hot, identify the key pattern.
2. Check bytes per event and events per history for recent workflows.
3. Apply continuation to long-history waiting workflows.
4. If a new workflow type writes payloads inline, block its deployment until fixed.
5. Record findings for the capacity model ([Chapter 61](061-will-platform-survive-surge.md)).


### 71.4.6 Repartitioning Without a Surge-Time Migration

Repartitioning the live state store is itself a risk and must not coincide with a forecast event.

1. **Dual-write period.** New workflows are created in the hash-partitioned store; existing workflows stay where they are.
2. **Natural drain.** Most cases close within days; the old store's open workflows shrink without migration.
3. **Targeted migration.** Long-lived workflows remaining after the drain period are migrated individually, each continuing into a fresh history in the new store with current state.
4. **Read path.** The orchestrator resolves which store holds a workflow from a lookup table until the old store is empty.
5. **Freeze window.** No migration steps run within a set period before a forecast surge; the capacity model ([Chapter 61](061-will-platform-survive-surge.md)) uses whichever store configuration will be live during the event.

---

## 71.5 Verification

### 71.5.1 Reproducible Test

1. Generate 240 cases per minute (twice the forecast) with Tenant A dominant.
2. Hold 50,000 waiting workflows and release them as a recovery burst.
3. Measure write and read latency per partition, bytes per event, history length and throughput.

### 71.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Sustained write rate | Twice the forecast with p99 latency within objective (for example, 50 ms) |
| Hot partitions | None: busiest partition below agreed share above mean (for example, 1.5×) |
| History length | Within bound for every workflow type |
| Inline payloads | None above maximum event size |

### 71.5.3 Sign-Off Evidence

- Write test report with per-partition latency.
- History statistics before and after.
- Repartitioning migration record.

### 71.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| p99 write latency per partition | Above objective |
| Busiest partition share | Above threshold |
| Events per history | Above bound |
| Bytes per event | Above maximum |

### 71.5.5 What the Test Does Not Prove

Passing the write test at twice the forecast shows the store has headroom for the workflows tested. A new workflow type with a different write pattern can change the picture, which is why the history policy is enforced at deployment and bytes per event are monitored. The test also does not cover the object store's own surge behavior; that store needs its own load test, because resumption now depends on it.

---

## 71.6 Leadership Directive

> **Directive: case state scales evenly with volume and has tested headroom of twice the forecast; payloads live outside histories, and histories stay bounded.**
>
> **Owner:** Head of platform engineering.
>
> **Deliver:** payloads by reference and bounded histories now; repartitioning and twice-forecast write test within one quarter.
>
> **Evidence to bring to review:** write test results per partition, history statistics and migration status.
>
> **Escalate immediately if:** any partition is hot during a surge; write latency exceeds objective; or a workflow type writes inline payloads.
