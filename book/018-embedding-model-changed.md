# Chapter 18. The Embedding Model Changed and Retrieval Quality Collapsed

> **Context in brief.** The **X7 Context and Retrieval Service** ([Chapter 1](001-enterprise-agent-fleet-platform.md)) represents passages and queries as embeddings from an embedding model, and the **F3 Release and Configuration Service** versions behavior bundles that include the retrieval index version. This chapter addresses a re-index with a new embedding model after which relevant passages stopped appearing. It establishes **dual-index migration with evaluation-gated cutover** as the standard procedure for any change to how passages or queries are represented, and it changes how **F3** pins query encoders to indexes.

---

## 18.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The platform team moved X7 to a newer embedding model that promised better quality at lower cost. They re-embedded the policy and case-history corpora overnight in place and switched queries to the new model in the morning. By midday, reviewers reported that decisions were citing irrelevant clauses or none at all. The investigation found that the re-embedding job had failed partway through one corpus, so that index contained a mix of old and new vectors, and that one region's query path was still using the old model against the new vectors. There was no previous index to roll back to.

| Item | Detail |
| :--- | :--- |
| Symptom | After an embedding model change, retrieval recall falls sharply; decisions lose grounding. |
| Expected behavior | A representation change ships only after the new index is complete and shown, on the retrieval evaluation set, to be at least as good as the old one; queries and index always use the same model; rollback to the old index is immediate. |
| Observed behavior | In-place re-indexing, a partial job, mismatched query encoders, and no rollback path. |
| Business exposure | Platform-wide grounding failure: every workflow using X7 degrades at once; wrong remedies (Chapters [10](010-policy-retired-last-quarter.md), [12](012-right-document-wrong-paragraph.md)); unsupported claims ([Chapter 13](013-sounds-right-not-in-evidence.md)). |
| Urgency | Critical while degraded. |
| Accountable decision-maker | Head of platform engineering. |
| Recommended first action | Route policy lookups for consequential decisions to deterministic clause selection or humans; rebuild the old index from source if no copy exists; then adopt dual-index migration. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X7 Context and Retrieval Service; F3 Release and Configuration Service; F4 Evaluation Service. |

---

## 18.2 Diagnosis

### 18.2.1 Reconstruction

```mermaid
sequenceDiagram
    autonumber
    participant OPS as Platform engineer
    participant JOB as Re-embedding job
    participant IDX as X7 policy index (in place)
    participant R1 as Region 1 query path
    participant R2 as Region 2 query path

    OPS->>JOB: re-embed policy and history corpora with new model, in place
    JOB->>IDX: overwrite vectors batch by batch
    JOB--xJOB: fails at about 60% of history corpus
    Note over IDX: Mixed index: some vectors old model, some new
    OPS->>R1: switch query encoder to new model
    OPS->>R2: switch query encoder to new model
    Note over R2: Configuration push to region 2 fails silently
    R1->>IDX: new-model query against mixed vectors
    R2->>IDX: old-model query against mostly new vectors
    IDX-->>R1: partly meaningful results
    IDX-->>R2: largely meaningless results
```

**Figure 18.2 Reconstruction.** Three independent defects (in-place overwrite, an unverified job, an unverified configuration push) combined, and no step in the procedure would have caught any of them.


### 18.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Encoder mismatch** | Queries are embedded with a different model from the passages. Vectors from different embedding models are generally not comparable, so similarity scores become meaningless. | Query encoder version on requests versus the index's encoder version. | X7 request logs; index metadata. |
| **Mixed index** | The index contains vectors from two models. | Per-vector encoder version metadata, or count of re-embedded items versus total. | Index inventory; job logs. |
| **Other changes bundled in** | Chunking, normalization, or distance metric changed at the same time. | Change record for the migration. | Release notes; configuration diff. |
| **Encoder input conventions** | The new model expects task prefixes or different preprocessing for queries versus passages. | Model documentation; encoder configuration. | Configuration review. |
| **New model genuinely worse for this corpus** | Even a complete, consistent index retrieves worse for policy text. | Evaluation on a complete new index with correct query encoding. | Retrieval evaluation set ([Chapter 12](012-right-document-wrong-paragraph.md)). |

The last cause is the only one that is a property of the model. The others are properties of the migration procedure, and the procedure below prevents them.

### 18.2.3 Detecting Encoder Mismatch Quickly

During the incident, the fastest diagnostic is not a quality review but a metadata check, followed by a look at score distributions.

1. **Metadata.** Every vector record should carry the encoder identifier; every query log entry should carry the query encoder identifier. A single query joining the two reveals mismatches immediately. If vectors carry no encoder identifier, that absence is the first finding.
2. **Score distribution.** Similarity scores for the top result have a characteristic distribution for a healthy index and encoder pair. A mismatch typically collapses or shifts that distribution: top scores cluster near a value they never used to, and the gap between the first and tenth result narrows. A dashboard of top-score percentiles per index and region turns this into an alert.
3. **Canary queries.** A small, fixed set of queries with known correct passages runs every few minutes against each index and region. A canary miss is an unambiguous signal.

```sql
-- Queries served with an encoder different from the vectors they matched
SELECT q.region, q.query_encoder, v.encoder AS vector_encoder, count(*) AS n
FROM x7_query_log q
JOIN x7_query_hits h ON h.query_id = q.query_id
JOIN x7_vectors v ON v.vector_id = h.vector_id
WHERE q.logged_at >= now() - interval '1 hour'
  AND q.query_encoder <> v.encoder
GROUP BY 1, 2, 3;
```


---

## 18.3 Prescriptive Solution

### 18.3.1 Immediate Containment

1. For consequential decisions, bypass vector retrieval for policy: select governing clauses deterministically where rules allow ([Chapter 12](012-right-document-wrong-paragraph.md) containment pattern) or escalate.
2. Restore a consistent index: rebuild the old model's index from source documents if no snapshot exists. Until it is ready, lexical retrieval alone (if available) is a better fallback than a mixed vector index.
3. Pin every query path to the encoder of the index it queries.

### 18.3.2 Durable Fix: Dual-Index Migration With Evaluation-Gated Cutover

**1. An index version is a unit.** An index version identifies the corpus snapshot, the chunking configuration, the encoder model and its version, preprocessing and prefixes, normalization, and the distance metric. The query encoder is part of the same version. F3 bundles reference index versions, never "the index."

**2. Build beside, never in place.** A new index version is built as a separate index from source documents. The old index continues serving.

**3. Completeness before evaluation.** The build is complete when every source item is represented exactly once with the new encoder, verified by counts and checksums against the corpus snapshot.

**4. Evaluate on the labeled set.** Run the retrieval evaluation set ([Chapter 12](012-right-document-wrong-paragraph.md)) and the end-to-end decision evaluation ([Chapter 43](043-steps-pass-case-fails.md)) on the new index version, by slice. The new version must meet or exceed the old on every protected slice.

**5. Shadow, then cut over through a bundle release.** Run the new index in shadow on live queries (both indexes queried; only the old result used) and compare overlap and grounded-decision accuracy on sampled cases. Cut over by releasing a bundle that references the new index version, using a canary by tenant ([Chapter 92](092-canary-healthy-outcomes-days-later.md)).

**6. Keep the old index until the new one has proven itself.** Retain the old index version for an agreed period after cutover. Rollback is a bundle rollback.

**7. Keep indexes current during migration.** New and changed documents are written to both indexes during the migration window (dual write), so that cutover does not lose recent changes.

```mermaid
stateDiagram-v2
    [*] --> Building: new index version from corpus snapshot
    Building --> Incomplete: counts or checksums mismatch
    Incomplete --> Building: resume or rebuild
    Building --> Complete: every item embedded once with new encoder
    Complete --> Evaluated: retrieval and decision evaluation by slice
    Evaluated --> Rejected: any protected slice regresses
    Evaluated --> Shadow: meets or exceeds old index
    Shadow --> Canary: shadow comparison within tolerance
    Canary --> Active: canary gates pass (bundle release)
    Canary --> Shadow: canary regression (bundle rollback)
    Active --> Retired_Old: retention period passes, old index retired
    Rejected --> [*]
    Retired_Old --> [*]
    note right of Shadow
        Dual write keeps both indexes
        current during migration.
    end note
```

**Figure 18.1 Lifecycle of an index version migration.**

### 18.3.3 Trade-offs, Residual Risk, and Conditions

| Topic | Detail |
| :--- | :--- |
| Cost | Two indexes during migration double storage and embedding cost temporarily; the price of a rollback path |
| Duration | Migration takes days, not one night |
| Residual risk | The evaluation set may not cover a slice where the new encoder is worse; shadow comparison on live traffic and canary reduce this. Lexical fallback should remain available |
| Changed recommendation | For very small corpora that can be rebuilt in minutes, the old index can be rebuilt on demand instead of retained, provided rebuild time is within the recovery objective ([Chapter 79](079-vector-index-corrupt-rebuild-two-days.md)) |

### 18.3.4 The Decision Leadership Must Make

Make **dual-index migration with evaluation-gated cutover** mandatory for any change to embeddings, chunking, preprocessing, or metric, and fund the temporary double cost.

### 18.3.5 Should We Migrate at All?

A new embedding model is a candidate, not an obligation. The migration costs engineering time, double infrastructure for a period, and risk. The decision belongs to the platform owner, with the evidence below.

**Table 18.1 Migration decision inputs**

| Input | Question | Evidence |
| :--- | :--- | :--- |
| Quality | Does the new model improve clause recall or grounded-decision accuracy on protected slices? | Evaluation on a sample index built from a corpus subset |
| Cost | Does it reduce embedding and storage cost at the platform's volumes? | Calculated from corpus size, update rate, and published prices with retrieval date |
| Latency | Does query encoding latency change materially? | Measured in a pre-production test |
| Lifecycle | Is the current model scheduled for deprecation by its provider? | Provider notices |
| Residency and data handling | Is the new model available in every region and data class the platform needs ([Chapter 53](053-data-outside-region.md))? | Provider documentation |
| Migration cost | How long will re-embedding take, and what will it cost? | Calculated (section 18.4.3) |

A migration justified by deprecation alone should aim for parity, not improvement; a migration justified by quality must show the improvement on the evaluation set before any production work begins.

### 18.3.6 Changes That Require the Same Procedure

Embedding model upgrades are the visible case. Several less visible changes alter the representation just as much and need the same discipline.

**Table 18.2 Representation changes and the procedure they require**

| Change | Why it matters | Procedure |
| :--- | :--- | :--- |
| New embedding model or model version | Vector spaces are not comparable across models | Full dual-index migration |
| Chunking configuration ([Chapter 12](012-right-document-wrong-paragraph.md)) | Passage boundaries and content change | Full dual-index migration |
| Text preprocessing or encoder prefixes | Same model, different inputs, different vectors | Full dual-index migration |
| Normalization or distance metric | Scores and rankings change | Full dual-index migration |
| Metadata schema (new filter fields) | Filters may exclude or include different candidates | New index version; evaluation; shadow optional if vectors unchanged |
| Re-ranker model | Ranking changes, vectors unchanged | Evaluation and canary; no rebuild |
| Retrieval depth *k* or fusion constant | Selection changes | Evaluation and canary; no rebuild |
| Corpus content (routine updates) | Normal operation | Dual write or incremental indexing; continuous freshness monitoring |

The rule of thumb: if the change would alter the stored vectors or which items exist, it is a migration; if it alters only how stored items are selected, it is a configuration release gated by evaluation.



---

## 18.4 Engineering Execution

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Containment, consistent index restore, encoder pinning | Platform team |
| 2 | Index version metadata and bundle references in F3 | Platform team |
| 3 | Build pipeline with completeness verification | Platform team |
| 4 | Evaluation hooks: retrieval and decision suites per slice | Platform team with workflow teams |
| 5 | Shadow querying and comparison | Platform team |
| 6 | Dual write and retention of old index | Platform team |

```yaml
# Index version manifest, referenced by behavior bundles in F3
index_version: policy-corpus/2026-06-02.b
corpus_snapshot: s7-snapshot/2026-06-01T00:00Z
chunking: chunking/policy-structure-aware@3       # Chapter 12
encoder:
  model: embedding-model-y@pinned-version
  passage_prefix: "passage: "
  query_prefix: "query: "
  normalize: l2
metric: cosine
completeness:
  expected_items: 18342
  embedded_items: 18342
  checksum: sha256:…
evaluation:
  retrieval_set: retrieval-eval/policy@v9
  decision_set: order-exception-e2e@v14
  result: evidence/index-eval/policy-corpus-2026-06-02.b
status: shadow
replaces: policy-corpus/2026-03-10.a
retain_previous_until: 2026-07-15
```

```python
def verify_completeness(corpus_items, index):
    """Every corpus item represented exactly once with the manifest's encoder."""
    expected = {i.item_id: i.content_hash for i in corpus_items}
    seen = {}
    for rec in index.scan(fields=["item_id", "content_hash", "encoder"]):
        if rec.encoder != index.manifest["encoder"]["model"]:
            raise ValueError(f"{rec.item_id}: wrong encoder {rec.encoder}")
        if rec.item_id in seen:
            raise ValueError(f"{rec.item_id}: duplicate")
        seen[rec.item_id] = rec.content_hash
    missing = expected.keys() - seen.keys()
    stale = [k for k in expected.keys() & seen.keys() if expected[k] != seen[k]]
    if missing or stale:
        raise ValueError(f"incomplete: {len(missing)} missing, {len(stale)} stale")
    return True
```

**Recovery.** If the canary regresses, roll back the bundle; the old index is still serving and current through dual write. If the old index has already been retired and a late regression appears, rebuild it from the recorded manifest and corpus snapshot.

### 18.4.1 Migration Runbook

| Step | Action | Exit criterion |
| :--- | :--- | :--- |
| 1 | Freeze a corpus snapshot; create a new index version manifest | Manifest recorded with status `building` |
| 2 | Start dual write: new and changed documents are written to both index versions | Dual-write lag within objective |
| 3 | Build the new index from the snapshot | Completeness verified (section 18.4) |
| 4 | Run retrieval and decision evaluation by slice | Meets or exceeds old index on every protected slice |
| 5 | Shadow: query both, use old, compare | Overlap and sampled decision accuracy within tolerance |
| 6 | Canary: bundle release referencing new index for one tenant | Canary gates pass ([Chapter 92](092-canary-healthy-outcomes-days-later.md)) |
| 7 | Expand by tenant and region | All regions confirm encoder pinning |
| 8 | Retain old index for the agreed period; then retire | Retirement recorded; manifest kept for rebuild |

### 18.4.2 Rollout Controls

| Control | Setting |
| :--- | :--- |
| Encoder pinning check | X7 refuses a query whose encoder differs from the index manifest |
| Canary queries | Fixed queries per index and region every few minutes |
| Score distribution alert | Top-score percentiles outside historical band |
| Region confirmation | Each region reports the index version and encoder in use; drift alarms ([Chapter 94](094-two-hundred-agents-which-versions.md)) |
| Rollback | Bundle rollback; old index current through dual write |

### 18.4.3 How Long Will Re-Embedding Take?

> **Calculated expectation, illustrative.** Suppose the corpora contain 2,000,000 passages averaging 300 tokens, for 600,000,000 tokens in total. If the embedding endpoint allows a sustained throughput of 2,000,000 tokens per minute for this job, re-embedding takes 600,000,000 ÷ 2,000,000 = 300 minutes, about five hours, before retries. If the job shares the endpoint with production queries and is limited to half that rate, it takes about ten hours.

The reader should substitute their own corpus size and the throughput their provider or infrastructure actually grants, then add margin for retries and verification. Two practical consequences follow. First, a multi-hour job needs checkpointing, so a failure resumes rather than restarts; the completeness check catches any gap. Second, re-embedding competes with production for embedding capacity, so it should run with a rate limit that protects query latency ([Chapter 65](065-token-rate-limit-twenty-percent.md)).


---

## 18.5 Verification

| Element | Content |
| :--- | :--- |
| Reproducible test | Migration rehearsal in pre-production: build a new index version, interrupt the build to confirm completeness checks catch it, mis-pin a query encoder to confirm X7 refuses mismatched queries, run evaluation, cut over, and roll back |
| Acceptance criteria | Completeness verified; retrieval and decision evaluation meet or exceed the old index on every protected slice; rollback restores old behavior within the recovery objective; zero queries served with mismatched encoders |
| Sign-off evidence | Manifest, completeness report, evaluation results, shadow comparison, rehearsal results |
| Post-release monitoring | Encoder version on every query matches the index; retrieval evaluation re-run periodically; share of decisions citing policy |

### 18.5.1 Reading the Shadow Comparison

During shadow, both indexes answer every query. Three measures summarize the comparison:

| Measure | Definition | Interpretation |
| :--- | :--- | :--- |
| Top-*k* overlap | Share of passages common to both indexes' top *k* | High overlap means low risk; low overlap is not bad in itself, but means the evaluation set must be trusted |
| Governing-clause agreement | For sampled cases with expert labels, whether each index retrieved the governing clauses | The decisive measure |
| Score health | Top-score distributions for each index | Detects encoder or normalization defects |

Low overlap with good governing-clause agreement for the new index is the signature of a genuinely better model. Low overlap with worse agreement on any slice is a reason to stop.


---

## 18.6 Leadership Directive

> **Directive: change how we represent knowledge only beside the old representation, with evidence it is better and a tested way back.**
>
> **Owner:** Head of platform engineering.
>
> **Deliver:** containment and a consistent index now; index versions as bundle units, build-beside migration with completeness checks, evaluation-gated cutover, shadow, dual write, and retention of the old index.
>
> **Evidence to bring to review:** the migration rehearsal and the evaluation by slice.
>
> **Escalate immediately if:** any index is modified in place; queries and index encoders diverge; or a cutover is proposed without slice-level evaluation.
