# Chapter 79. The Vector Index Is Corrupt and Rebuilding Takes Two Days

> **Context in brief.** The **X7 Context and Retrieval Service** of the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) serves policy passages, carrier notices and case history to agents. Its vector index is a derived store: it can always be rebuilt from sources, which is why it is often given no backup at all. This chapter shows why "rebuildable" is not a recovery strategy when rebuilding takes two days, sets a recovery objective for derived stores, separates the expensive part of a rebuild from the cheap part, and defines the degraded mode that keeps cases moving while retrieval is restored.

---

## 79.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

After a storage-layer fault, part of the retrieval index returned passages unrelated to the query. Agents received carrier notices when they asked for remedy policy. Output validation ([Chapter 13](013-sounds-right-not-in-evidence.md)) caught many decisions with mismatched evidence and routed them to review, but the review queue filled within an hour. The team disabled retrieval. Then they learned that the only recovery path was a full rebuild: re-parse every source document, re-compute every embedding, and rebuild the index. The embedding endpoint's quota made that about two days. There was no snapshot, because the index was "derived data".

| Item | Detail |
| :--- | :--- |
| Symptom | Retrieval returns wrong or no passages; recovery takes about two days. |
| Expected behavior | Corruption is detected within minutes; the index is restored from a verified snapshot within its objective; a degraded mode keeps an agreed share of cases resolving meanwhile. |
| Observed behavior | Detected indirectly through review load; no snapshot; full re-embedding required; no degraded mode. |
| Business exposure | Two days of reduced automation; review overload; risk of decisions on wrong evidence before detection. |
| Urgency | High wherever retrieval is on the decision path. |
| Accountable decision-maker | Head of AI platform. |
| Recommended first action | Store embeddings durably, separate from the index; take verified snapshots. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X7 Context and Retrieval Service; S7 Policy repository; F4 Evaluation Service; X10. |

---

## 79.2 Diagnosis

### 79.2.1 Where the Two Days Go

*Calculated expectation, illustrative, using extra assumptions: 4,000,000 chunks in the index, 1,024-dimension embeddings stored as 4-byte floats, and an embedding endpoint quota of 25 chunks per second.*

| Rebuild stage | Work | Duration |
| :--- | :--- | :--- |
| Re-parse and re-chunk sources | Read every document from S7 and other sources | Hours (depends on sources) |
| Re-compute embeddings | 4,000,000 ÷ 25 per second = 160,000 seconds | About 44 hours |
| Build index from vectors | Insert about 16.4 GB of vectors and build the search structure | Hours (measure in your environment) |

Embedding computation is about 90% of the elapsed time, and it is also the only stage whose output is identical before and after the corruption. The vectors were never wrong; the index built from them was. A durable copy of the vectors turns a two-day rebuild into a rebuild of hours, without any snapshot of the index at all.

### 79.2.2 Detecting Corruption Directly

The incident was detected through its effect on review load, about an hour after it began. Three direct checks detect it within minutes:

| Check | How it works | Catches |
| :--- | :--- | :--- |
| Canary queries | A fixed set of queries with known expected passages, run every few minutes | Wrong results, partial corruption |
| Count reconciliation | Index document count compared with source count per collection | Missing or duplicated segments |
| Segment checksums | Checksums recorded at build, verified on load | Storage-level corruption |

Canary queries are the most important, because an index can be structurally intact and still return wrong answers, for example after a mismatched embedding model ([Chapter 18](018-embedding-model-changed.md)).

### 79.2.3 Competing Causes of Wrong Retrieval

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Index corruption** | Structure damaged; results unrelated to query | Canary failures across topics; checksum mismatch | X7 health checks |
| **Embedding model mismatch** | Queries embedded with a different model from documents | Canary failures begin at a model release | F3 release log ([Chapter 18](018-embedding-model-changed.md)) |
| **Stale or missing ingestion** | Correct structure, outdated content | Count reconciliation gap; freshness lag | Ingestion metrics ([Chapter 10](010-policy-retired-last-quarter.md)) |
| **Permission filter fault** | Results filtered too aggressively or not at all | Failures only for certain principals | [Chapter 14](014-retrieval-ignored-permissions.md) test matrix |
| **Capacity pressure** | Partial index loaded; timeouts return partial results | Latency and memory metrics | X7 telemetry |

### 79.2.4 Evidence Query

```sql
-- Canary health over the incident window
SELECT date_trunc('minute', run_ts) AS minute,
       count(*) AS canaries,
       avg(CASE WHEN expected_passage_in_top_k THEN 1.0 ELSE 0.0 END) AS hit_rate,
       count(DISTINCT topic) FILTER (WHERE NOT expected_passage_in_top_k) AS failing_topics
FROM x7_canary_runs
WHERE run_ts BETWEEN :start AND :end
GROUP BY 1
ORDER BY 1;
```

A drop in hit rate across many topics at once points to corruption; a drop starting at a release points to a model mismatch.

### 79.2.5 What "Rebuildable" Costs When Combined With a Surge

The priority deadlines in assumption A4 are 2 hours for P1, 24 hours for P2 and 72 hours for P3. A two-day rebuild exceeds the P2 deadline. If the index fails during the carrier outage, every retrieval-dependent P2 case either runs in degraded mode or misses its deadline. A restore within the 4-hour objective of Table 1.9 fits inside the P2 deadline, so P2 work can be deferred safely until retrieval returns. The recovery objective for a derived store should be set from the deadlines of the work that depends on it, not from the convenience of rebuilding it.

---

## 79.3 Prescriptive Solution

### 79.3.1 Immediate Containment

1. Disable retrieval for consequential decisions as soon as canaries fail; switch to degraded mode (79.3.3).
2. Defer retrieval-dependent P2 and P3 cases with their deadlines tracked.
3. Start the fastest available recovery path while keeping the corrupt index for analysis.

### 79.3.2 Durable Fix: Separate Expensive From Cheap

**1. Embeddings are stored durably.** An embedding store, keyed by content hash and embedding model version, keeps every computed vector. It is backed up like a system of record. Rebuilding the index reads vectors from the store; only changed content is re-embedded.

**2. The index is snapshotted and snapshots are verified.** Daily snapshots, each verified with the canary suite before being marked good. Several generations are kept, because corruption may predate detection.

**3. A change log closes the gap.** Changes since the snapshot are replayed from the ingestion log, using stored embeddings.

**4. A warm standby index exists where the objective requires it.** Table 1.9 sets 4 hours via standby. A standby index, built from the same embedding store and kept current from the same change log, can be switched to in minutes.

**5. Detection is direct.** Canary queries, count reconciliation and checksums, with alerts.

```mermaid
flowchart LR
    SRC["Sources<br/>S7 policies, notices, case notes"] --> ING["Ingestion<br/>parse, chunk"]
    ING --> EMB["Embedding<br/>(quota-limited)"]
    EMB --> ES[("Embedding store<br/>durable, backed up")]
    ES --> IDX1[("Primary index")]
    ES --> IDX2[("Standby index")]
    ING --> LOG[("Change log")]
    LOG --> IDX1
    LOG --> IDX2
    IDX1 --> SNAP[("Verified snapshots")]
    CAN["Canary queries"] -.-> IDX1
    CAN -.-> IDX2
```

**Figure 79.1 Derived-store architecture that makes recovery fast.** The expensive step writes to a durable store, so rebuilds never repeat it.

### 79.3.3 Degraded Mode

While retrieval is unavailable, agents can still resolve cases whose evidence is structured. Remedy policy, in particular, is a small, effective-dated set ([Chapter 10](010-policy-retired-last-quarter.md)) that can be looked up directly from S7 by case type, region and date, without semantic search. Free-text sources such as carrier notices and past case notes are unavailable.

| Case need | Degraded behavior |
| :--- | :--- |
| Remedy policy for a known case type | Structured lookup from S7; decision proceeds |
| Carrier notice interpretation | Use structured carrier feed (S9) status only; ambiguous cases to humans |
| Past case history | Read from case system (S4) records, no semantic search |
| Anything requiring free-text search | P1 to humans; P2 and P3 deferred within deadline |

The **agreed resolution rate** is the share of cases leadership requires degraded mode to resolve automatically. It is measured, not assumed: the F4 evaluation set is run with retrieval disabled, and the result shows what degraded mode can actually achieve.

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Degraded: canaries fail or index unavailable
    Degraded --> Restoring: recovery started
    Restoring --> Verifying: index restored
    Verifying --> Normal: canaries pass
    Verifying --> Restoring: canaries fail, try older snapshot
```

**Figure 79.2 Retrieval service states during recovery.**

### 79.3.4 Recovery Timeline

*Calculated expectation, illustrative, using the extra assumptions in 79.2.1, a daily change rate of 2% of chunks, and assumed durations for steps that must be measured in your environment.*

| Step | Without embedding store | With embedding store and snapshot | With standby |
| :--- | :--- | :--- | :--- |
| Detect | About 60 minutes (indirect) | About 15 minutes (canaries) | About 15 minutes |
| Decide and start | 15 minutes | 15 minutes | 5 minutes |
| Recover index | About 44 hours re-embedding plus build | Snapshot load (assumed 1 hour) | Switch (minutes) |
| Close the gap | Not applicable | Replay up to 80,000 changed chunks from stored vectors (assumed 30 minutes) | Already current |
| Verify | Canaries | Canaries (15 minutes) | Canaries (15 minutes) |
| **Total** | **About two days** | **About 2 hours 15 minutes** | **Under 1 hour** |

If the changed chunks had to be re-embedded, 80,000 ÷ 25 per second is 3,200 seconds, about 53 minutes, which still fits the objective.

### 79.3.5 Human Load in Degraded Mode

*Calculated expectation, illustrative, using assumption A1 and extra assumptions: 85% of cases normally resolve automatically, degraded mode is agreed to resolve 70%, and a human handles a full case in 10 minutes.*

| Mode | Cases to humans per minute | Handler-minutes per minute |
| :--- | :--- | :--- |
| Normal, at 12 per minute | 1.8 | 18 |
| Degraded, at 12 per minute | 3.6 | 36 |
| Degraded, at 120 per minute (surge) | 36 | 360 |

At baseline, degraded mode doubles human load for the duration. At surge, it is impossible to staff, which is why P2 and P3 deferral is part of degraded mode and why the restore objective must fit inside the P2 deadline.

### 79.3.6 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Embedding store storage | About 16.4 GB per model version in the illustrative corpus, plus history | Small next to the cost of re-embedding |
| Standby index | Duplicate infrastructure | Only for collections on the P1 path |
| Snapshot verification | Delay before snapshot is usable | Run canaries automatically |
| Degraded mode accuracy | Fewer automated resolutions | Measured and agreed in advance |

### 79.3.7 Residual Risk

- Corruption that predates all retained snapshots requires a rebuild from the embedding store, which is slower than restore but far faster than re-embedding.
- If the embedding store itself is lost, recovery returns to two days; it must be backed up like primary data.
- Canary coverage is finite; a corruption affecting only untested topics can persist until users or reviewers notice.

### 79.3.8 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Small corpus that re-embeds in minutes | Rebuild is the recovery; no snapshot needed. |
| Embedding model changes frequently | Keep embeddings per model version; recovery uses the version in production. |
| Retrieval not on the decision path | Longer objective acceptable; degraded mode may be "off". |

### 79.3.9 The Decision Leadership Must Make

1. **Set the recovery objective for each retrieval collection** from the deadlines of the work that depends on it.
2. **Agree the degraded-mode resolution rate**, informed by an evaluation run with retrieval disabled.
3. **Fund the embedding store and standby index** for collections on the P1 path.

---

## 79.4 Engineering Execution

### 79.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Embedding store keyed by content hash and model version | Retrieval team |
| 2 | Canary suite, count reconciliation and checksums | Retrieval team; evaluation team |
| 3 | Verified daily snapshots and change-log replay | Retrieval team |
| 4 | Standby index for P1-path collections | Retrieval team; platform team |
| 5 | Degraded mode in X4 and X7 | Harness team |
| 6 | Degraded-mode evaluation run | Evaluation team |
| 7 | Restore drill | Retrieval team |

### 79.4.2 Recovery Configuration

```yaml
x7_recovery:
  collections:
    remedy_policies:
      on_p1_path: true
      objective_minutes: 240
      standby_index: true
      degraded_mode: structured_lookup_s7
    carrier_notices:
      on_p1_path: true
      objective_minutes: 240
      standby_index: true
      degraded_mode: s9_status_only
    case_notes:
      on_p1_path: false
      objective_minutes: 1440
      standby_index: false
      degraded_mode: s4_records_only
  embedding_store:
    key: [content_hash, embedding_model_version]
    backup: daily
  snapshots:
    frequency: daily
    generations_kept: 7
    verify_with_canaries: true
  canaries:
    interval_minutes: 5
    min_hit_rate: 0.95
    action_on_breach: enter_degraded_mode
```

### 79.4.3 Rebuild From the Embedding Store

```python
"""Rebuild an index using stored embeddings, re-embedding only what is missing."""


def rebuild_index(chunks, embedding_store, embed, index, model_version):
    reused, computed = 0, 0
    for chunk in chunks:                      # chunks from the current sources
        key = (chunk["content_hash"], model_version)
        vector = embedding_store.get(key)
        if vector is None:
            vector = embed(chunk["text"])     # quota-limited call
            embedding_store.put(key, vector)
            computed += 1
        else:
            reused += 1
        index.upsert(chunk["chunk_id"], vector, chunk["metadata"])
    return {"reused": reused, "computed": computed}
```

The counts it returns are the evidence that the rebuild avoided the expensive step.

### 79.4.4 Canary Check

```python
"""Run canary queries and decide whether the index is healthy."""


def canary_health(canaries, search, k=5, min_hit_rate=0.95):
    hits = 0
    failing = []
    for c in canaries:
        top = [r["passage_id"] for r in search(c["query"], k=k)]
        if c["expected_passage_id"] in top:
            hits += 1
        else:
            failing.append(c["topic"])
    rate = hits / len(canaries)
    return {"hit_rate": rate, "healthy": rate >= min_hit_rate, "failing_topics": sorted(set(failing))}
```

Canaries are drawn from the labeled retrieval set of [Chapter 12](012-right-document-wrong-paragraph.md) and cover every collection and topic.

### 79.4.5 Restore Sequence

```mermaid
sequenceDiagram
    autonumber
    participant MON as Canary monitor
    participant X7 as X7 Retrieval
    participant X4 as X4 Harness
    participant OPS as Retrieval on-call
    participant SN as Snapshot store
    MON->>X7: hit rate below threshold
    MON->>X4: enter degraded mode
    MON->>OPS: page
    OPS->>X7: switch to standby, or load last verified snapshot
    SN-->>X7: snapshot
    X7->>X7: replay change log from stored vectors
    MON->>X7: run canaries
    MON->>X4: exit degraded mode when healthy
```

**Figure 79.3 Restore sequence.**

### 79.4.6 Runbook: Retrieval Index Failure

1. Confirm canary failure pattern; rule out model mismatch (release log) and permission faults.
2. Enter degraded mode; confirm P2 and P3 deferral with deadlines tracked.
3. Switch to standby if available; otherwise load the latest verified snapshot.
4. If snapshot canaries fail, try the previous generation; record which generations were affected.
5. Replay the change log; run canaries; exit degraded mode.
6. Review decisions made between corruption onset and detection; route any with mismatched evidence to remediation ([Chapter 77](077-undo-yesterdays-decisions.md)).

---

## 79.5 Verification

### 79.5.1 Reproducible Test

1. In staging, corrupt the primary index (for example, overwrite a segment).
2. Measure time to canary detection, time to degraded mode, and time to verified recovery.
3. Run the F4 evaluation set during degraded mode and measure the automated resolution rate.
4. Repeat with standby removed, to measure the snapshot path.

### 79.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Detection time | Within 15 minutes of corruption |
| Recovery time | Within the collection objective (4 hours for P1-path collections) |
| Re-embedded chunks during recovery | Only changed content |
| Degraded-mode automated resolution | At or above the agreed rate |
| Decisions on corrupt retrieval before detection | Identified and reviewed |

### 79.5.3 Sign-Off Evidence

- Drill report with timings per stage.
- Degraded-mode evaluation result.
- Embedding store and snapshot backup verification.

### 79.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Canary hit rate | Below threshold |
| Count reconciliation gap | Above tolerance |
| Last verified snapshot age | Beyond 26 hours |
| Embedding store backup age | Beyond 26 hours |

### 79.5.5 What the Test Does Not Prove

A staged corruption is obvious. Real corruption can be subtle: a small fraction of segments, affecting a few topics, returning plausible but wrong passages. Canary coverage limits what can be detected, so the canary set should grow whenever a retrieval error is found in production. The test also does not prove that degraded-mode decisions are correct in proportion; the evaluation run measures resolution rate and accuracy together, and both should be reported.

---

## 79.6 Leadership Directive

> **Directive: every derived store has a recovery objective set by the work that depends on it, and retrieval fails into a measured degraded mode rather than into two days of outage.**
>
> **Owner:** Head of AI platform.
>
> **Deliver:** embedding store and canaries now; verified snapshots, standby for P1-path collections, degraded mode and a restore drill within one quarter.
>
> **Evidence to bring to review:** drill timings, degraded-mode evaluation, backup verification.
>
> **Escalate immediately if:** canaries fail without automatic degraded mode; no verified snapshot exists for a P1-path collection; or the embedding store backup is missing.
