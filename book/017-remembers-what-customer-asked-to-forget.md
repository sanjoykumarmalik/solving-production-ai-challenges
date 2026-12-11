# Chapter 17. The Agent Remembers What the Customer Asked Us to Forget

> **Context in brief.** Personal data enters the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) through case evidence and then spreads: into case and customer memory (**X8**), retrieval indexes (**X7**), traces (**F5**), checkpoints in the orchestrator (**X2**), caches in the model gateway (**X6**), evaluation sets (**F4**), and decision records (**F6**). This chapter addresses an erasure request that was honored in the systems of record but not in the platform's derived stores. It introduces a **deletion propagation contract** across every store and changes how each store records the subjects whose data it holds.

---

## 17.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A customer exercised their right to have personal data erased. The privacy team processed the request in the order management system (S1) and the customer case system (S4), and confirmed completion to the customer. Two months later the same person placed a new order as a new customer. When that order was delayed, the agent's context included a customer-scoped memory item from the earlier relationship ("prefers deliveries after 18:00; gate code …"), and a similar-case passage from the retrieval index quoted the earlier case notes. The platform had never been told about the erasure, and had no way to find everything it held about that person if it had been.

| Item | Detail |
| :--- | :--- |
| Symptom | Personal data of a data subject who requested erasure persists in platform stores after the request was confirmed complete. |
| Expected behavior | An erasure request reaches every platform store holding the subject's data; each store erases or irreversibly de-identifies it within a defined period, unless a documented exception applies; completion is verified and recorded. |
| Observed behavior | Erasure stopped at systems of record. Platform stores were neither notified nor able to locate the subject's data. |
| Business exposure | Regulatory breach where erasure rights apply (for example, Article 17 of the General Data Protection Regulation in the European Union [1]); an inaccurate completion statement to the customer; repetition for every past erasure request. |
| Urgency | High. |
| Accountable decision-maker | Data protection officer, with the head of platform engineering. |
| Recommended first action | Inventory every platform store that can hold personal data, then process all erasure requests completed since the platform went live against those stores. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X8 Memory Service; X7 Context and Retrieval Service; F5 Telemetry and Trace Store; X2 checkpoints; X6 caches; F4 evaluation sets; F6 Decision Record Ledger. |

---

## 17.2 Diagnosis

### 17.2.1 Where Personal Data Goes

```mermaid
flowchart LR
    SOR["S1, S4<br/>(systems of record)"] --> EV["Case evidence<br/>(X2 workflow state, X3 checkpoints)"]
    EV --> MEM["X8 case and<br/>customer memory"]
    EV --> TR["F5 traces and logs<br/>(prompts, tool payloads)"]
    EV --> DR["F6 decision records<br/>(evidence references, rationale)"]
    SOR --> IDX["X7 indexes<br/>(case notes, history)"]
    EV --> CACHE["X6 response and<br/>prompt caches"]
    DR --> EVAL["F4 evaluation sets<br/>(production-derived cases)"]
    TR --> EVAL
    EV --> PROV["Model provider<br/>request retention"]
    IDX --> EMB["Embeddings and<br/>derived summaries"]
```

**Figure 17.1 Paths of personal data through the platform.** Every arrow creates a store that an erasure request must reach.

### 17.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No notification** | The privacy process does not inform the platform. | Erasure workflow's list of systems; absence of platform. | Privacy team's procedures. |
| **No subject index** | Stores cannot locate data by data subject because items are keyed by case or by content. | Whether each store can answer "what do you hold about subject X?" | Store schemas. |
| **Derived copies untracked** | Embeddings, summaries, and evaluation cases derived from personal data carry no link back to the subject. | Provenance fields on derived items. | X7, X8, F4 metadata. |
| **Retention conflicts unresolved** | Some stores (decision records) must be retained for audit; nobody decided how erasure applies to them. | Absence of a documented exception or de-identification approach. | Records retention policy. |
| **Provider-side retention** | Data sent to model providers is retained under provider terms. | Provider data-retention settings and contracts. | Provider agreements; X6 configuration. |

### 17.2.3 Locating Data Without Subject Keys

Back-processing past requests has to work with stores that were never designed for it. The search strategy differs by store, and the confidence of each strategy should be recorded in the back-processing report.

**Table 17.1 Search strategies for back-processing**

| Store | Strategy | Confidence |
| :--- | :--- | :--- |
| X8 memory | Items whose provenance references the subject's cases or customer identifier; text search for distinctive identifiers (email, phone, address) | High for provenance-linked items; medium for text search |
| X7 indexes | Passages derived from the subject's S4 notes and S1 records by source identifier; text search on identifiers | High where source identifiers were indexed |
| X2 checkpoints and workflow history | Cases whose K1 subject references the subject's orders | High |
| F5 traces | Spans with case identifiers for the subject's cases; text search of captured payloads | Medium: captured payloads vary ([Chapter 54](054-secrets-in-traces.md)) |
| F4 evaluation sets | Cases derived from the subject's cases by case identifier | High if derivation was recorded; otherwise text search |
| F6 decision ledger | Records for the subject's cases | High |
| Caches | Usually expired; confirm retention period | High by expiry |

Where confidence is medium, the report states so, and the data protection officer decides whether further manual review is warranted.


---

## 17.3 Prescriptive Solution

### 17.3.1 Immediate Containment

1. **Inventory stores** that can hold personal data (Figure 17.1 is a starting list), with an owner for each.
2. **Back-process past requests.** For every erasure completed in systems of record since the platform went live, locate and erase the subject's data in each store, using whatever search is possible now (customer identifiers, order identifiers, names in free text). Record what was found and done.
3. **Correct statements** to customers if completion was confirmed while data remained, as the data protection officer directs.

### 17.3.2 Durable Fix: A Deletion Propagation Contract

**1. A registry of personal-data stores.** Every platform store that can hold personal data registers with a deletion service: what categories it holds, how it locates data by subject, how it erases, its service level, and its exceptions. A store that cannot locate data by subject cannot be registered and cannot hold personal data.

**2. Subject keys everywhere.** Items that contain or derive from personal data carry the data subject's stable identifier (or identifiers, for multi-party data) as metadata, including derived items: embeddings, summaries, memory items, evaluation cases, checkpoints, and cache entries.

**3. A deletion service that fans out and collects proof.** The privacy process sends erasure requests to the platform's deletion service, which issues an erasure command to every registered store, tracks completion against service levels, retries failures, and produces a signed completion report per request listing each store's outcome.

**4. Documented exceptions with de-identification.** Some records must be retained, for example decision records needed for legal claims or regulatory obligations; Article 17(3) of the General Data Protection Regulation lists exceptions to erasure, including compliance with a legal obligation and the establishment, exercise, or defense of legal claims [1]. Whether an exception applies is a legal decision. Where one does, the platform minimizes what is retained: decision records keep evidence *references* and policy versions but replace direct identifiers with a pseudonymous key whose mapping is held separately and erased, or retained only under the exception with access restricted.

**5. Caches and short-lived stores expire.** Stores with short time-to-live (X6 caches, telemetry with short retention) may satisfy erasure by expiry if their retention period is within the service level; the registry records this as their erasure method.

**6. Providers.** Model calls for personal-data classes use provider configurations with the shortest retention the provider offers and contractual commitments consistent with erasure obligations ([Chapter 53](053-data-outside-region.md) covers routing by data class).

```mermaid
sequenceDiagram
    autonumber
    participant PRIV as Privacy process
    participant DEL as Deletion service
    participant REG as Store registry
    participant X8 as X8 Memory
    participant X7 as X7 Indexes
    participant F5 as F5 Telemetry
    participant F4 as F4 Evaluation sets
    participant F6 as F6 Decision ledger

    PRIV->>DEL: erasure request (subject id, request id)
    DEL->>REG: list stores holding personal data
    REG-->>DEL: stores with methods and service levels
    par fan-out
        DEL->>X8: erase subject (customer and case scopes)
        X8-->>DEL: erased n items
    and
        DEL->>X7: erase subject passages, embeddings, derived summaries
        X7-->>DEL: erased n items, index rebuilt for affected shards
    and
        DEL->>F5: erase or confirm expiry within service level
        F5-->>DEL: confirmed
    and
        DEL->>F4: remove subject cases from evaluation sets
        F4-->>DEL: removed n cases, set versions bumped
    and
        DEL->>F6: apply exception: pseudonymize identifiers
        F6-->>DEL: pseudonymized n records (exception reference)
    end
    DEL->>DEL: verify by re-query of every store
    DEL-->>PRIV: signed completion report
```

**Figure 17.2 Erasure fan-out with verification.**

### 17.3.3 Trade-offs and Residual Risk

| Topic | Detail |
| :--- | :--- |
| Engineering cost | Every store needs subject keys and an erasure method; derived stores are the hardest |
| Evaluation impact | Removing cases changes evaluation sets; versions must bump so results remain comparable ([Chapter 40](040-cannot-tell-agent-better.md)) |
| Index rebuilds | Some vector indexes do not support true deletion efficiently; the method may be tombstone-then-rebuild within the service level |
| Residual risk: free text | Personal data in free text without subject keys (a customer mentioning another person) can escape keyed erasure; minimize free-text capture ([Chapter 54](054-secrets-in-traces.md)) |
| Residual risk: backups | Backups are typically handled by expiry within their retention period combined with re-application of erasures on restore; record this explicitly |

### 17.3.4 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| The platform processes no personal data in a workflow | Register the workflow's stores as not holding personal data, with a periodic scan to confirm. |
| A store cannot support subject-keyed erasure | Do not put personal data in it; use references to systems of record instead. |
| Jurisdictions with different erasure rules | The deletion service applies the rule of the subject's jurisdiction; the registry records per-jurisdiction methods if needed. |

### 17.3.5 The Decision Leadership Must Make

1. **No store holds personal data unless it can erase it by subject** within the service level.
2. **Approve the exception policy** for decision records and other retained evidence, with legal counsel.
3. **Commission back-processing** of past requests.

### 17.3.6 Derived and Aggregate Data

Derived data is where erasure programs most often fall short, because the link to the subject is indirect.

**Table 17.2 Treatment of derived data**

| Derived form | Contains personal data? | Treatment |
| :--- | :--- | :--- |
| Embeddings of passages containing personal data | Treat as yes: embeddings are linked to their source passages, and research has shown that text can be substantially reconstructed from some embeddings; one study recovered 92% of 32-token inputs exactly [2] | Delete with the source passage |
| Summaries of case history | Yes, if they mention the subject | Delete or regenerate without the subject's content |
| Evaluation cases | Yes | Remove; bump set version; record in the set's change log |
| Aggregate metrics (counts, rates) | Usually not, if aggregation is sufficient that individuals cannot be singled out | Retain; document the aggregation threshold |
| Learned operational memory | Should not, by the scope rules of [Chapter 16](016-memory-carried-preference.md) | Verify by scan; delete any item traced to the subject |
| Model weights | Not applicable in this platform, which does not train or fine-tune on case data | If that changes, erasure obligations for trained models must be resolved before training begins |

The last row is a design constraint worth stating explicitly to leadership: if the organization later decides to fine-tune models on case data, it inherits an erasure problem that is much harder than deleting records. That decision should be made with the data protection officer before any data is used for training.

### 17.3.7 Timeline of an Erasure Request

Leadership often asks how long an erasure takes end to end. The answer is the longest path through the registered stores, and it should be designed, not discovered.

```mermaid
gantt
    title Illustrative erasure timeline (service levels are placeholders)
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d
    section Systems of record
    S1 and S4 erasure (privacy process)    :sor, 2026-05-04, 3d
    section Platform stores
    Deletion service fan-out               :fan, after sor, 1d
    X8 memory hard delete                  :x8, after fan, 1d
    X7 tombstone and shard rebuild         :x7, after fan, 4d
    F4 evaluation set removal              :f4, after fan, 2d
    F6 pseudonymization (exception)        :f6, after fan, 1d
    F5 telemetry by expiry                 :f5, after fan, 6d
    section Verification
    Re-query all stores and sign report    :ver, after f5, 1d
```

**Figure 17.3 An erasure request's critical path.** In this illustration the telemetry expiry period sets the overall duration. Shortening it, or adding active deletion to F5, is the lever if the end-to-end service level is too long.

Two design consequences follow. First, every store's erasure method contributes to the end-to-end service level, so a store with a long retention period and no active deletion can single-handedly breach it. Second, the completion report cannot be issued until the slowest store confirms; the privacy process must not tell the customer that erasure is complete when only the systems of record are done.



---

## 17.4 Engineering Execution

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Store inventory and back-processing | Platform team with data protection |
| 2 | Subject keys on all items, including derived items | Platform team; workflow teams for harness writes |
| 3 | Store registry and deletion service with verification | Platform team |
| 4 | Exception policy and pseudonymization for F6 | Data protection with legal and platform team |
| 5 | Provider retention configuration | Platform team with procurement |
| 6 | Privacy process integration | Data protection |

```yaml
# Store registry entry (one per store)
store: x8-memory
holds: [customer_preferences, case_observations]
locate_by_subject: { method: metadata_query, field: subject_ids }
erasure: { method: hard_delete, service_level_days: 7 }
derived_from_tracking: true
exceptions: []
owner: platform-team
---
store: f6-decision-ledger
holds: [decision_evidence_references, rationale]
locate_by_subject: { method: metadata_query, field: subject_ids }
erasure: { method: pseudonymize_identifiers, service_level_days: 7 }
exceptions: [ { basis: legal_claims_and_obligations, approved_by: data_protection_officer, review: annual } ]
owner: platform-team
---
store: x6-response-cache
holds: [model_responses]
erasure: { method: expiry, max_ttl_hours: 24 }
owner: platform-team
```

**Rollout and recovery.** Add subject keys to new writes first; backfill existing items from provenance; items whose subject cannot be determined and that may contain personal data are deleted. If a store fails an erasure command, the deletion service retries and escalates past the service level; the completion report is never issued while any store is outstanding.

### 17.4.1 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Registry gate | New stores cannot be deployed with personal-data classes until registered with a tested erasure method |
| Subject-key enforcement | Writes without subject keys to registered stores are rejected for personal-data classes |
| Deletion service | Starts in shadow, computing what it would delete and comparing with back-processing results, then enforcing |
| Service-level alerting | Requests outstanding past service level page the platform on-call and notify the data protection function |

If a store fails to erase within its service level, the deletion service retries, escalates, and withholds the completion report. If an erasure is discovered to have been incomplete after a report was issued, the data protection officer decides on correction and notification; the platform supplies the store, items, and timeline.

### 17.4.2 Runbook: Registering a New Store

| Step | Requirement |
| :--- | :--- |
| 1 | Declare categories of personal data the store will hold |
| 2 | Implement locate-by-subject and erase-by-subject, or justify expiry as the method |
| 3 | Add the store to the seeded erasure test |
| 4 | Document exceptions, if any, with data protection approval |
| 5 | Register in the store registry; deployment gate checks registration |


---

## 17.5 Verification

| Element | Content |
| :--- | :--- |
| Reproducible test | Seed a synthetic data subject through a full case lifecycle, so their data reaches every registered store, including derived stores, evaluation sets, and caches. Issue an erasure request. Query every store by subject key *and* by content search for seeded unique strings |
| Acceptance criteria | Every store reports completion within its service level; content search finds no seeded strings outside documented exceptions; exception stores show pseudonymized records only; signed completion report produced |
| Sign-off evidence | Test report; back-processing report for past requests; exception policy signed by the data protection officer |
| Post-release monitoring | Erasure requests by age and outstanding stores; periodic seeded tests; scans for unregistered stores holding personal data |

### 17.5.1 The Completion Report

The completion report is the evidence the organization relies on when it tells a customer their data has been erased. Its contents should be fixed.

| Field | Content |
| :--- | :--- |
| Request | Request identifier, subject identifier (pseudonymous), jurisdiction, received and completed times |
| Per store | Store name, method (delete, pseudonymize, expiry), items affected, completion time, verification query result |
| Exceptions | Store, basis, approving authority, review date |
| Verification | Re-query results by subject key and, for seeded tests, by content search |
| Signature | Deletion service signature; data protection review for requests with exceptions |

Reports are retained as evidence of compliance, containing only the pseudonymous subject identifier, not the erased data.


---

## 17.6 Leadership Directive

> **Directive: an erasure is complete only when every platform store has erased or de-identified the data, and we can prove it.**
>
> **Owner:** Data protection officer, with the head of platform engineering.
>
> **Deliver:** store inventory and back-processing now; subject keys, a store registry, a deletion service with verification, and an approved exception policy within one quarter.
>
> **Evidence to bring to review:** the seeded erasure test report, the back-processing report, and the registry.
>
> **Escalate immediately if:** any store holding personal data cannot erase by subject; a completion report is issued with stores outstanding; or past requests cannot be back-processed.

---

## References

Retrieved 2026-12-11.

1. Regulation (EU) 2016/679 of the European Parliament and of the Council (General Data Protection Regulation), Article 17, "Right to erasure ('right to be forgotten')," including paragraph 3 on exceptions. <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
2. Morris, J., Kuleshov, V., Shmatikov, V., and Rush, A. "Text Embeddings Reveal (Almost) As Much As Text." *Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing*, 2023, 12448–12460. <https://aclanthology.org/2023.emnlp-main.765>
