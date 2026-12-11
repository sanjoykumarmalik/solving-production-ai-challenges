# Chapter 12. Retrieval Found the Right Document but the Wrong Paragraph

> **Context in brief.** After [Chapter 10](010-policy-retired-last-quarter.md), the **X7 Context and Retrieval Service** returns only the policy version effective on the case's governing date. Within that version, it still has to find the clause that applies. This chapter addresses retrieval that selects the right document and the wrong passage, so that the agent applies a clause that does not govern the case. It changes **X7** (chunking, ranking, and evaluation) and introduces a labeled retrieval evaluation set in **F4**.

---

## 12.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

Reviewers found that, for delays on orders containing perishable goods, agents were applying the general delay clause rather than the perishable-goods clause, which offers a different remedy (replacement rather than credit). Both clauses were in the correct, current policy version. Retrieval returned the general clause first and the perishable clause not at all, because the perishable clause was split across two passages at a page boundary and its first half read like a list of definitions.

| Item | Detail |
| :--- | :--- |
| Symptom | Decisions cite the current policy but an inapplicable clause; the applicable clause is absent from the retrieved passages. |
| Expected behavior | For each case, retrieval returns the clause or clauses that govern it, and the decision cites them. |
| Observed behavior | Retrieval ranks a general clause above a specific one; chunking splits the specific clause. |
| Business exposure | Wrong remedy type for a segment of cases (here, credits instead of replacements); customer harm where the remedy matters (perishables); inconsistent outcomes. |
| Urgency | Medium; high for clauses with safety or regulatory implications. |
| Accountable decision-maker | Order exception workflow owner (quality), with the platform owner of X7 (mechanism). |
| Recommended first action | Fund a labeled retrieval evaluation set of cases annotated with governing clauses, and measure clause-level recall before changing anything. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X7 Context and Retrieval Service; F4 Evaluation Service; X4 Agent Harness (context recipe). |

---

## 12.2 Diagnosis

### 12.2.1 Where Retrieval Can Go Wrong

```mermaid
flowchart LR
    DOC["Policy version<br/>(S7)"] --> CH["Chunking:<br/>how text is split"]
    CH --> EMB["Representation:<br/>embeddings, terms,<br/>metadata"]
    EMB --> IDX[("Index")]
    Q["Case → query<br/>construction"] --> RET["Candidate retrieval:<br/>vector, lexical, or both"]
    IDX --> RET
    RET --> RR["Re-ranking"]
    RR --> SEL["Selection:<br/>top k into context"]
    SEL --> CTX["Context budget<br/>(Chapter 15)"]
    CH -. "split clause" .-> F1["Failure 1"]
    Q -. "query omits product category" .-> F2["Failure 2"]
    RET -. "semantic match favors general text" .-> F3["Failure 3"]
    SEL -. "k too small" .-> F4["Failure 4"]
```

**Figure 12.1 The retrieval pipeline and where the incident's failures can occur.**

### 12.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Chunking splits clauses** | Passages do not align with the policy's structure, so a clause's meaning is spread across passages. | Inspect passages for the governing clause: is any single passage a complete clause with its heading? | X7 index contents. |
| **Query lacks discriminating facts** | The query built from the case omits the attribute (product category) that makes the specific clause relevant. | Query text logged for failing cases; does it mention perishables? | X7 request logs. |
| **Ranking favors general text** | Vector similarity rewards broad semantic overlap; specific terms ("perishable") carry little weight. | Run lexical retrieval on the same query; does it rank the specific clause higher? | Offline retrieval experiment. |
| **Too few passages selected** | The specific clause ranks just below the cut-off. | Rank position of the governing clause in the full candidate list. | Offline retrieval experiment. |
| **Clause is present but model ignores it** | Retrieval is correct; the model chose the general clause. | Governing clause present in context for failing cases. | Context snapshots in F5. |

The last row is not a retrieval failure; it belongs to grounding and decision quality (Chapters [13](013-sounds-right-not-in-evidence.md), [15](015-context-window-full.md)). The diagnosis must separate *retrieval recall* (was the right clause in the context?) from *use* (did the model apply it?).

### 12.2.3 The Evidence Retrieval Needs: A Labeled Set

None of these causes can be distinguished without ground truth. The retrieval evaluation set consists of cases, each labeled by policy experts with the clause identifiers that govern it. With that set, every retrieval change can be measured.

| Metric | Definition | Why it matters here |
| :--- | :--- | :--- |
| Clause recall at *k* | Share of cases for which all governing clauses appear in the top *k* passages | The agent cannot apply a clause it never sees |
| Mean reciprocal rank of first governing clause | Average of 1 / rank of the first governing clause | Measures how high the right clause ranks |
| Passage completeness | Share of governing clauses contained in a single passage with their heading | Detects chunking that splits clauses |
| Grounded-decision accuracy | Share of decisions that cite and correctly apply a governing clause | Connects retrieval to outcomes |

Report all metrics by slice (exception type, product category, region), because a retrieval change can improve the average and damage a slice.

### 12.2.4 Reconstructing the Failing Case

For a single failing case, the reconstruction asks three questions in order, each answerable offline by re-running retrieval on the recorded query with the index version that served it.

| Question | Method | Illustrative finding for the perishables case |
| :--- | :--- | :--- |
| Did the governing clause exist as a retrievable unit? | Look up passages whose source span covers the clause | The clause was split: its first half (definitions) and second half (remedy) were separate passages |
| Where did each part rank? | Retrieve the full candidate list (for example, top 50) and record positions | First half ranked 31st; second half 9th; the general delay clause ranked 1st |
| Would a different query have found it? | Re-run with the product category added to the query | Second half rose to 3rd; first half still below the cut-off |

The findings are illustrative, but the method is general: it turns a vague complaint ("retrieval is bad") into specific, fixable defects (a split clause, a query missing a discriminating attribute) and a measurable target (the rank of the governing clause).

```mermaid
flowchart LR
    subgraph BEFORE["Before: page-based chunks"]
        B1["Passage 41:<br/>end of 4.1 + start of 4.2<br/>(definitions)"]
        B2["Passage 42:<br/>rest of 4.2 (remedy)<br/>+ start of 4.3"]
    end
    subgraph AFTER["After: clause-based chunks"]
        A1["Passage 4.2:<br/>heading path + whole clause<br/>tags: perishable"]
    end
    B1 -.->|"re-chunk"| A1
    B2 -.->|"re-chunk"| A1
```

**Figure 12.3 The split clause, before and after structure-aware chunking.**


---

## 12.3 Prescriptive Solution

### 12.3.1 Immediate Containment

For the identified slice (perishable goods), add a deterministic rule in the context recipe: when the case's product category is perishable, include the perishable-goods clause by identifier. This is a targeted patch with a named owner and a removal condition (when the durable fix reaches the recall target on that slice).

### 12.3.2 Durable Fix: Structure-Aware Chunking, Hybrid Retrieval, Case-Aware Queries, and Measurement

**1. Chunk along the document's structure.** Policy documents have headings, numbered clauses, and definitions. Chunk at clause boundaries; carry the clause's heading path (section, subsection) and identifier into every passage; keep a clause whole unless it exceeds a size limit, in which case split at sub-clause boundaries and repeat the heading path. Never split at page boundaries.

**2. Represent passages for both meaning and terms.** Combine vector retrieval with lexical retrieval. Lexical ranking functions from the probabilistic relevance framework, such as BM25, weight rare, specific terms highly [1], which complements vector similarity on specific vocabulary like "perishable." Fuse the two candidate lists; reciprocal rank fusion, which sums 1 / (*c* + rank) across lists for a constant *c*, is a simple method shown to perform well in its original evaluation [2].

**3. Build queries from case attributes.** The context recipe constructs the retrieval query from structured case facts (exception type, product category, priority, customer tier) as well as free text, and applies metadata filters where the policy's structure allows (for example, a clause tagged as applying to perishable goods).

**4. Re-rank and select with headroom.** Re-rank fused candidates (with a cross-encoder or a model-based re-ranker if evaluation shows benefit) and select enough passages to reach the recall target, within the context budget ([Chapter 15](015-context-window-full.md)).

**5. Measure every change.** Every change to chunking, representation, query construction, ranking, or *k* runs the retrieval evaluation set and reports metrics by slice, as part of the bundle's release gate ([Chapter 20](020-prompt-edit-broke-forty.md)).

```mermaid
sequenceDiagram
    autonumber
    participant X3 as X3 Runtime
    participant X7 as X7 Retrieval
    participant LEX as Lexical index
    participant VEC as Vector index
    participant RR as Re-ranker

    X3->>X7: retrieve(case facts, governing date, tenant)
    X7->>X7: build query from facts (exception type, product category, priority)
    X7->>X7: filter: effective version (Ch 10), tenant, entitlements (Ch 14)
    par candidate retrieval
        X7->>LEX: lexical query (filtered)
        LEX-->>X7: ranked clauses
    and
        X7->>VEC: vector query (filtered)
        VEC-->>X7: ranked clauses
    end
    X7->>X7: reciprocal rank fusion
    X7->>RR: top candidates with heading paths
    RR-->>X7: re-ranked
    X7-->>X3: top k whole clauses, with version and clause identifiers
```

**Figure 12.2 Retrieval after the fix.** Filters apply before ranking; two retrieval methods are fused; passages are whole clauses carrying identifiers.

### 12.3.3 Trade-offs

| Trade-off | Consequence |
| :--- | :--- |
| Two indexes | More storage and indexing work; both must honor the same filters and tenant isolation ([Chapter 52](052-cached-answer-wrong-tenant.md)) |
| Re-ranking adds latency and cost | Justify by measured recall gain on the evaluation set |
| Larger *k* consumes context | Raises token cost and can crowd out other facts ([Chapter 15](015-context-window-full.md)) |
| Labeled set is expensive | Requires policy experts; but every later retrieval decision depends on it |

### 12.3.4 Residual Risk

- Labeled sets cover known situations. New combinations of facts may retrieve poorly until added.
- Correct retrieval does not guarantee correct use ([Chapter 13](013-sounds-right-not-in-evidence.md)).
- Structure-aware chunking depends on documents having structure. Poorly structured policy documents should be restructured at the source, which is a request to policy owners.

### 12.3.5 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| The policy is short enough to include entirely within the context budget | Include the whole effective version and skip retrieval for policy; still measure grounded-decision accuracy. |
| Clause applicability can be expressed as structured rules | Select clauses deterministically from case attributes (as in the containment rule) and use retrieval only for explanation. |
| Evaluation shows vector retrieval alone meets recall targets on all slices | Do not add lexical retrieval; complexity must earn its place. |

### 12.3.6 The Decision Leadership Must Make

Fund the **labeled retrieval evaluation set** with policy expert time, and make clause recall by slice a **release gate** for any retrieval change.

### 12.3.7 Choosing *k*, Fusion, and Re-Ranking by Measurement

Each retrieval component has a cost, and each must earn its place on the evaluation set. A simple ablation answers which ones do.

**Table 12.1 Ablation plan (each row is a configuration run on the labeled set)**

| Configuration | What it isolates | Measures to record |
| :--- | :--- | :--- |
| Vector only, page chunks (baseline) | Current behavior | Recall at *k*, MRR, completeness, grounded-decision accuracy, latency, tokens |
| Vector only, clause chunks | Effect of chunking | Same |
| Lexical only, clause chunks | Value of term matching | Same |
| Fused, clause chunks | Value of combining | Same |
| Fused, clause chunks, case-aware query | Value of query construction | Same |
| Fused, clause chunks, case-aware query, re-ranker | Value of re-ranking | Same, plus re-ranker latency and cost |

Read the results by slice. Choose the simplest configuration that meets the recall target on every protected slice. Then choose *k* as the smallest value at which recall reaches its target, because every additional passage consumes context budget ([Chapter 15](015-context-window-full.md)) and tokens ([Chapter 100](100-token-spend-faster-than-volume.md)).

Two failure patterns to watch for in the ablation:

- **Average improves, a slice regresses.** A change that helps general clauses can hurt specific ones. The release gate is per slice for this reason.
- **Recall improves, decisions do not.** If clause recall rises but grounded-decision accuracy does not, the bottleneck has moved from retrieval to use: placement ([Chapter 15](015-context-window-full.md)) or grounding ([Chapter 13](013-sounds-right-not-in-evidence.md)).


---

## 12.4 Engineering Execution

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Containment rule for perishables with removal condition | Workflow team |
| 2 | Labeled retrieval set (cases with governing clause identifiers), double-labeled subset | Workflow team with policy experts |
| 3 | Structure-aware chunking with heading paths and clause identifiers | Platform team (X7) |
| 4 | Lexical index and fusion; optional re-ranker | Platform team |
| 5 | Case-aware query construction and metadata tags | Workflow team (recipe); platform team (mechanism) |
| 6 | Retrieval metrics in F4 and release gate | Platform team |

```python
"""Clause-level retrieval evaluation over a labeled set."""
from collections import defaultdict


def evaluate(retriever, labeled_cases, k_values=(3, 5, 8)):
    """labeled_cases: [{case_id, slice, facts, governing_date, governing_clauses: set}]"""
    by_slice = defaultdict(lambda: defaultdict(list))
    for case in labeled_cases:
        ranked = [p.clause_id for p in retriever.retrieve(case["facts"], case["governing_date"], k=max(k_values))]
        gold = case["governing_clauses"]
        for k in k_values:
            hit_all = gold.issubset(set(ranked[:k]))
            by_slice[case["slice"]][f"recall@{k}"].append(1.0 if hit_all else 0.0)
        first = next((i for i, cid in enumerate(ranked, start=1) if cid in gold), None)
        by_slice[case["slice"]]["mrr"].append(1.0 / first if first else 0.0)

    return {s: {m: sum(v) / len(v) for m, v in metrics.items()} for s, metrics in by_slice.items()}


def reciprocal_rank_fusion(rankings, c=60):
    """rankings: list of ranked lists of passage ids. Returns fused ranking."""
    scores = defaultdict(float)
    for ranking in rankings:
        for rank, pid in enumerate(ranking, start=1):
            scores[pid] += 1.0 / (c + rank)
    return sorted(scores, key=scores.get, reverse=True)
```

```yaml
# X7 chunking configuration for policy documents
chunking:
  strategy: structure_aware
  boundaries: [clause, sub_clause]
  never_split_on: [page_break]
  max_tokens_per_passage: 600
  carry_heading_path: true
  carry_identifiers: [policy, version_id, clause]
  tags_from_document: [applies_to_product_category, applies_to_priority]
retrieval:
  methods: [lexical, vector]
  fusion: { method: reciprocal_rank, constant: 60 }
  rerank: { enabled: true, gate: "recall gain on evaluation set" }
  k: 6
```

**Rollout and recovery.** Build the new chunking and indexes alongside the current ones ([Chapter 18](018-embedding-model-changed.md)), compare on the evaluation set, then switch the context recipe through a bundle release. Rollback is a bundle rollback to the previous index version.

### 12.4.1 Building the Labeled Retrieval Set

| Element | Guidance |
| :--- | :--- |
| Case selection | Stratified by exception type, product category, region, and priority; oversample slices where wrong clauses have high consequence |
| What labelers record | For each case: the governing clause identifiers in the effective version, and any clause that is commonly confused with them (useful negative examples) |
| Labelers | Policy experts or senior approvers, with a written labeling guide |
| Agreement | A double-labeled subset with an agreement statistic; disagreements adjudicated and the guide updated |
| Versioning | The set is versioned; when policy versions change, affected labels are re-done ([Chapter 10](010-policy-retired-last-quarter.md)) |
| Growth | Every retrieval-related incident adds its cases ([Chapter 91](091-postmortem-blamed-the-model.md)) |

### 12.4.2 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Parallel index | Clause-chunked index built beside the current one ([Chapter 18](018-embedding-model-changed.md)) |
| Gate | Recall target met on every protected slice; grounded-decision accuracy not worse |
| Canary | One tenant, with sampled clause-citation review for the canary period |
| Containment rule | Remains active until its slice meets target on the new configuration, then removed by bundle release |
| Rollback | Bundle rollback to the previous index version and recipe |

Recovery after a regression: roll back the bundle, add the regressing cases to the labeled set, and re-run the ablation for the affected slice before trying again. Because clause identifiers appear in decision records, the affected decisions are found by querying F6 for citations of the wrongly retrieved clause during the canary.


---

## 12.5 Verification

| Element | Content |
| :--- | :--- |
| Reproducible test | The labeled retrieval set run against the bundle under test, with metrics by slice |
| Acceptance criteria | Clause recall at the selected *k* meets target on every slice with sufficient volume; passage completeness at or near 100% for governing clauses; grounded-decision accuracy improves over baseline on the end-to-end evaluation ([Chapter 43](043-steps-pass-case-fails.md)); no slice regresses |
| Sign-off evidence | Metrics before and after by slice; labeler agreement on the double-labeled subset; removal of the containment rule once its slice reaches target |
| Post-release monitoring | Sampled decisions with clause citation review ([Chapter 44](044-reviewers-approve-without-reading.md)); share of decisions citing no clause; retrieval latency and *k* usage |

The business outcome is verified where it is recorded: for the perishables slice, S1 should show replacement orders where policy calls for them, and S6 should show no credits in their place.

### 12.5.1 Interpreting the Numbers

Clause recall at *k* is a strict metric: a case counts as a hit only if *all* its governing clauses appear. For cases governed by one clause this is simple; for cases governed by two (for example, a general clause and an exception to it), missing either is a miss, because applying a general rule without its exception is exactly the failure this chapter addresses.

Labeler agreement bounds what the metrics can show. If experts agree on governing clauses in, say, nine cases of ten, then a retrieval configuration cannot be meaningfully distinguished from another at differences smaller than the label noise. Report agreement alongside recall, and treat small differences between configurations as ties.

Finally, verification ends in the system of record. For the perishables slice, the acceptance evidence is a query joining F6 decisions to S1 replacement orders and S6 credits for cases after cutover: replacements where the perishables clause applies, and no credits in their place.


---

## 12.6 Leadership Directive

> **Directive: measure retrieval at the level of the clause that governs the decision, by slice, before and after every change.**
>
> **Owner:** Order exception workflow owner, with the platform owner of X7.
>
> **Deliver:** a labeled retrieval set with governing clauses; structure-aware chunking; case-aware queries; hybrid retrieval only if it earns its place; and clause recall as a release gate.
>
> **Evidence to bring to review:** recall and grounded-decision accuracy by slice, before and after.
>
> **Escalate immediately if:** any slice involving safety, regulation, or money has clause recall below target; or retrieval changes ship without evaluation.

---

## References

Retrieved 2026-12-11.

1. Robertson, S., and Zaragoza, H. "The Probabilistic Relevance Framework: BM25 and Beyond." *Foundations and Trends in Information Retrieval* 3, no. 4 (2009): 333–389. Author's copy: <https://staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf>
2. Cormack, G. V., Clarke, C. L. A., and Büttcher, S. "Reciprocal rank fusion outperforms Condorcet and individual rank learning methods." *Proceedings of the 32nd International ACM SIGIR Conference on Research and Development in Information Retrieval*, 2009, 758–759. Author's copy: <https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf>
