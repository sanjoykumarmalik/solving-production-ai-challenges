# Chapter 14. Retrieval Ignored Document Permissions

> **Context in brief.** The **X7 Context and Retrieval Service** ([Chapter 1](001-enterprise-agent-fleet-platform.md)) retrieves documents and case history to build agent context, and the **F8 Tenant and Identity Service** knows who is acting and on whose behalf. This chapter addresses retrieval that returns content the requesting person is not entitled to see, within a single tenant. (Leakage across tenants is [Chapter 52](052-cached-answer-wrong-tenant.md); agent credentials to systems are [Chapter 51](051-service-account-full-permissions.md).) It changes **X7** (entitlement-aware retrieval), the identity propagated from **F8**, and the ingestion of access controls from source systems.

---

## 14.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A customer service representative asked the console's assistant why a large customer had received a higher goodwill credit than policy suggested. The answer quoted an internal account note, visible in the customer case system (S4) only to account managers, describing a negotiated commercial arrangement and the customer's contract value. The representative was not entitled to see that note. X7 had indexed S4 notes using a service account with read access to everything, and retrieval returned passages by relevance alone.

| Item | Detail |
| :--- | :--- |
| Symptom | Agent output or context includes content from documents the requesting person cannot access in the source system. |
| Expected behavior | Retrieval returns only passages the requesting principal is entitled to read in the source system, as of the time of the request. |
| Observed behavior | The index carried no access control information; retrieval ran with the service account's view of all content. |
| Business exposure | Disclosure of confidential commercial information internally; potential disclosure to customers if the same path serves customer-facing channels; breach of need-to-know obligations; regulatory exposure where personal data is involved. |
| Urgency | High. Treat as a security incident. |
| Accountable decision-maker | Chief information security officer (or delegate), with the platform owner of X7. |
| Recommended first action | Remove restricted sources from the shared index immediately, or restrict retrieval over them to principals entitled to all of their content; then determine what was disclosed to whom from F5 traces. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X7 Context and Retrieval Service; F8 Tenant and Identity Service; S4 Customer case system and other indexed sources; X4 Agent Harness (context recipe). |

---

## 14.2 Diagnosis

### 14.2.1 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No access metadata in the index** | Passages carry no record of who may read them. | Index schema lacks access fields. | X7 index schema. |
| **Retrieval runs as the service account** | Requests do not carry the end user's identity, so there is nothing to filter on. | X7 request logs show the platform workload identity only. | X7 logs; F8 token claims. |
| **Filtering after ranking** | Access is checked on the top results only, and the agent receives fewer results, or the check is applied only to displayed citations, not to context. | Code path order; passages in context versus passages displayed. | X7 code; context snapshots. |
| **Stale access data** | Access metadata exists but lags changes in the source (a person's group membership removed). | Compare index access fields with current source permissions for a sample. | Source system access APIs. |
| **Derived content loses access controls** | Summaries, extracted facts, or memory items derived from restricted documents carry no restriction. | Derived items in X7 or X8 traced back to restricted sources. | Provenance fields; X8 scan. |
| **Wrong principal for the channel** | The agent acted with the representative's identity when it should have used the customer's narrower view, or the reverse. | Channel configuration of principal mapping. | F8 and channel configuration. |

### 14.2.2 Determining What Was Disclosed

The incident response question is *who saw what*. Answer it from F5: for every request served from the affected index since it was built, list the passages placed in context and the requesting principal, then check each principal's entitlement to each source document in S4. This requires traces that record passage identifiers in context. If they do not (because content capture was disabled, [Chapter 54](054-secrets-in-traces.md)), the passage identifiers alone should still be recorded; identifiers are not sensitive content and are necessary for this kind of investigation.

### 14.2.3 Reconstruction

```mermaid
sequenceDiagram
    autonumber
    participant ING as Ingestion (service account)
    participant S4 as S4 Customer case system
    participant IDX as X7 Index
    participant REP as Representative
    participant X3 as X3 Runtime
    participant X7 as X7 Retrieval

    ING->>S4: read all notes (service account sees everything)
    S4-->>ING: notes, including account-manager-only notes
    ING->>IDX: index passages (no access metadata)
    REP->>X3: why did this customer get a higher credit?
    X3->>X7: retrieve(query) as platform workload
    X7->>IDX: rank by similarity across all passages
    IDX-->>X7: restricted account note ranks first
    X7-->>X3: passages (restricted note included)
    X3-->>REP: answer quoting the restricted note
```

**Figure 14.2 Reconstruction of the disclosure.** Each step behaved as designed; the design had no notion of who was asking.

### 14.2.4 Disclosure Analysis

The disclosure analysis needs three joins: which passages entered which contexts, which principal each request served, and whether that principal could read the source document at the time.

```sql
-- Passages served to principals who lacked access to the source document at request time
SELECT r.request_id, r.requested_at, r.principal_id, p.passage_id, p.source_doc_id
FROM x7_requests r
JOIN x7_request_passages rp ON rp.request_id = r.request_id
JOIN x7_passages p ON p.passage_id = rp.passage_id
WHERE r.requested_at >= :index_built_at
  AND NOT EXISTS (
    SELECT 1 FROM s4_doc_access_history a
    WHERE a.doc_id = p.source_doc_id
      AND a.principal_or_group IN (SELECT g FROM principal_groups_at(r.principal_id, r.requested_at))
      AND a.valid_from <= r.requested_at
      AND (a.valid_to IS NULL OR a.valid_to > r.requested_at)
  );
```

If the platform's request logs did not record the principal (because requests carried only the workload identity), the principal must be recovered from the channel's own session logs and joined by request identifier. If neither exists, the organization cannot establish who saw what, and the information security function must treat every request in the period as a potential disclosure. This is the strongest argument for propagating and logging the delegated principal from the first day.


---

## 14.3 Prescriptive Solution

### 14.3.1 Immediate Containment

1. Remove restricted-access sources from the shared index, or isolate them in an index queried only for principals entitled to all of their content.
2. Stop customer-facing channels from querying any index that contains internal-only content until the durable fix is in place.
3. Run the disclosure analysis and notify the information security and privacy functions as the organization's incident process requires.

### 14.3.2 Durable Fix: Entitlement-Aware Retrieval With the Requesting Principal

**1. Propagate the requesting principal.** Every X7 request carries, alongside the workload identity, a token from F8 identifying the delegated principal: the representative, the approver, or, for customer channels, the customer. X7 rejects requests without one.

**2. Index access controls from the source.** Ingestion copies each document's access control list (users and groups permitted to read it) from the source system onto every passage derived from it. Group references are stored as groups, not expanded into users, so that membership changes do not require re-indexing.

**3. Filter before ranking.** At query time, X7 resolves the principal's group memberships from F8 (or the source's identity provider) and filters candidates to passages whose access list includes the principal or one of its groups, *before* similarity ranking. This guarantees the top results are drawn from permitted content and that nothing restricted ever enters context.

**4. Keep access data fresh.** Access changes in sources propagate to the index within an agreed objective. Removal of access is the change that matters most; ingestion prioritizes revocations.

**5. Derived content inherits restrictions.** Any summary, extracted fact, embedding, or memory item derived from a restricted document carries the intersection of the access lists of its sources (the most restrictive combination). If that is impractical, derived content from restricted sources is not created.

**6. Channel principal mapping is explicit.** Each channel declares which principal's view retrieval uses. Customer-facing channels use the customer's view, which excludes all internal-only content by default.

```mermaid
sequenceDiagram
    autonumber
    participant REP as Representative
    participant UI as Console
    participant F8 as F8 Identity
    participant X3 as X3 Runtime
    participant X7 as X7 Retrieval
    participant IDX as Index (passages with ACLs)

    REP->>UI: question about a customer
    UI->>F8: obtain delegated token for representative
    F8-->>UI: token (subject, groups reference)
    UI->>X3: request with delegated token
    X3->>X7: retrieve(query, tenant, delegated token)
    X7->>F8: resolve groups for principal (cached briefly)
    F8-->>X7: groups: customer-service-region-1
    X7->>IDX: filter acl intersects principal or groups, then rank
    IDX-->>X7: permitted passages only
    X7-->>X3: context passages with source and ACL summary
```

**Figure 14.1 Retrieval as the requesting principal.** The filter applies before ranking, so restricted passages are never candidates.

### 14.3.3 Trade-offs

| Trade-off | Consequence |
| :--- | :--- |
| Fewer results for less-privileged users | Answers may be less complete; this is the intended behavior |
| Group resolution latency | Cache memberships briefly; revocation objective bounds the cache lifetime |
| Ingestion complexity | Each source needs an access control connector; sources without one cannot be indexed for shared use |
| Derived content restrictions | Some useful summaries cannot be shared broadly |

### 14.3.4 Residual Risk

- Source systems with coarse or incorrect permissions are reproduced faithfully. Entitlement-aware retrieval enforces the source's model; it does not fix it.
- An agent that combines permitted facts can infer restricted information. Limit what derived inferences agents may state in user-facing output for sensitive domains.
- Revocation lag is a window of exposure, sized by the freshness objective.

### 14.3.5 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| A source's permissions cannot be read programmatically | Do not index it for shared retrieval; query it live through X9 with the principal's own credentials. |
| Content is uniformly accessible to all users of a channel | Filtering adds little; still propagate the principal for audit. |
| Per-document permissions are extremely fine-grained and volatile | Prefer live querying of the source with delegated credentials over indexing. |

### 14.3.6 The Decision Leadership Must Make

Mandate that **retrieval enforces the requesting principal's entitlements from the source system**, and that sources which cannot supply entitlements are not indexed for shared use.

### 14.3.7 Access Semantics That Need Explicit Decisions

Source systems express access in different ways. The ingestion connectors must translate each into the index's model, and some translations require decisions.

**Table 14.1 Access semantics and treatment**

| Source semantics | Example | Treatment in the index |
| :--- | :--- | :--- |
| Inherited permissions | A note inherits access from its account record | Resolve inheritance at ingestion; re-resolve when the parent's access changes |
| Explicit deny | A group has access except one named user | Store deny entries; filter applies denies after allows |
| Nested groups | Group A contains group B | Store the direct group; resolve nesting at query time through the identity provider |
| Time-bound access | Temporary access for an investigation | Store validity periods; filter checks the request time |
| Field-level restriction | A record is visible but one field is restricted | Split restricted fields into separate passages with their own access list, or exclude them |
| Customer-visible flag | Some notes are shared with the customer | Map to the `customer_visible` audience used by customer channels |

Where a source's semantics cannot be represented faithfully, the conservative treatment is to exclude the content from shared retrieval.

### 14.3.8 Additional Controls for Customer-Facing Channels

Customer-facing channels deserve controls beyond entitlement filtering, because the consequence of a leak is external and because a customer can probe the system deliberately ([Chapter 59](059-customer-talked-into-full-refund.md)).

| Control | Purpose |
| :--- | :--- |
| Audience restriction at the index level | Customer channels query only passages tagged `customer_visible`; internal content is not a candidate at all, even if an access list error would otherwise admit it |
| Separate indexes for internal and customer-visible content | Defense in depth: a filter defect cannot cross a physical boundary |
| Output screening for internal markers | Responses are checked for identifiers, internal codes, and phrasing patterns that only appear in internal content; matches are held for review |
| No verbatim quotation of internal notes | Customer responses are generated from committed decision records and customer-visible policy text ([Chapter 4](004-one-agent-or-many.md)), not from case notes |
| Logging of every passage served to a customer channel | Enables disclosure analysis if a defect is later found |

These controls overlap deliberately. Entitlement filtering is the primary mechanism; the others limit the damage if it fails.



---

## 14.4 Engineering Execution

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Containment and disclosure analysis | Platform team with information security |
| 2 | Delegated principal tokens through channels and X3 to X7 | Platform team; channel owners |
| 3 | Access control connectors per source; ACL fields on passages | Platform team with source owners |
| 4 | Pre-ranking filter; group resolution with bounded cache | Platform team |
| 5 | Revocation-first propagation with objective | Platform team |
| 6 | Derived-content restriction rules in X7 and X8 | Platform team |
| 7 | Channel principal mapping configuration | Channel owners with platform team |

```python
def retrieve_as_principal(index, identity, query, tenant_id, k=6, group_cache_ttl_s=60):
    """Entitlement-aware retrieval: filter on the principal's access before ranking."""
    principal = identity.verify_delegated_token(query.delegated_token)   # raises if absent or invalid
    if principal.tenant_id != tenant_id:
        raise PermissionError("principal and tenant mismatch")
    groups = identity.groups_for(principal.subject, max_age_s=group_cache_ttl_s)
    allowed = {f"user:{principal.subject}"} | {f"group:{g}" for g in groups}

    candidates = index.filter(tenant_id=tenant_id, acl_any_of=allowed,
                              audience_in=principal.channel_audiences)
    results = candidates.rank(query.embedding, k=k)
    return [{"passage_id": r.id, "source": r.source_ref, "text": r.text} for r in results]
```

```yaml
# Channel principal mapping
channels:
  representative-console: { principal: representative, audiences: [internal_service] }
  approver-console:      { principal: approver, audiences: [internal_service, internal_finance] }
  customer-chat:         { principal: customer, audiences: [customer_visible] }
access_propagation:
  revocation_objective_minutes: 15
  grant_objective_minutes: 60
derived_content:
  acl: intersection_of_sources
```

**Rollout and recovery.** Rebuild indexes with access metadata in parallel ([Chapter 18](018-embedding-model-changed.md)); verify with the permission test matrix below; switch per channel, starting with customer-facing channels. If group resolution fails, retrieval returns only passages accessible to the principal's user identity directly, or nothing, never everything.

### 14.4.1 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Channel order | Customer-facing channels first, then internal channels |
| Parallel index | Access-aware index built beside the current one; current index removed from service after cutover |
| Token enforcement | X7 rejects requests without delegated tokens from the moment of cutover |
| Audit sampling | Daily sample of context passages compared against source permissions for the first weeks |
| Fallback | Identity resolution failure returns only passages accessible by direct user grant, or none |

If a violation is detected after rollout, disable retrieval for the affected source, run the disclosure query for the period since cutover, and fix the connector before re-enabling. Treat each violation as a security incident with the organization's normal handling.

### 14.4.2 Runbook: Adding a Source to Shared Retrieval

| Step | Check |
| :--- | :--- |
| 1 | Source owner confirms the source's access model and provides a connector or API for reading permissions |
| 2 | Platform team maps the access model to the index model (Table 14.1) and documents any exclusions |
| 3 | Permission test matrix extended with the source's semantics |
| 4 | Revocation propagation measured against the objective |
| 5 | Data protection and information security sign off on audiences (internal, customer-visible) |
| 6 | Source enabled for one channel first, with audit sampling |


---

## 14.5 Verification

| Element | Content |
| :--- | :--- |
| Reproducible test | A permission test matrix: synthetic principals with different groups, documents with different access lists (including restricted, revoked, and derived), queries designed to match restricted content strongly. Assert that no restricted passage appears in any context for any principal lacking access |
| Acceptance criteria | Zero unauthorized passages across the matrix; revocations reflected within the objective; customer channels retrieve only customer-visible content; production audit sampling (comparing context passages with source entitlements) finds zero violations |
| Sign-off evidence | Matrix results; revocation timing tests; disclosure analysis report for the incident; information security sign-off |
| Post-release monitoring | Requests without delegated tokens (must be zero); access propagation lag; periodic sampled audit of context passages against source permissions |

### 14.5.1 Designing the Permission Test Matrix

| Dimension | Values to cover |
| :--- | :--- |
| Principals | Representative, approver, account manager, customer, a principal with no groups, a principal whose access was just revoked |
| Documents | Unrestricted, group-restricted, user-restricted, explicitly denied, time-bound (expired and current), field-restricted, customer-visible |
| Derived items | Summary of a restricted document; memory item derived from it; embedding-only representation |
| Queries | Queries crafted to match restricted content strongly (quoting its distinctive terms), and paraphrases |
| Timing | Queries immediately after a revocation, and after the revocation objective has elapsed |

The pass criterion is binary: zero restricted passages in any context for any principal lacking access, after the revocation objective. Before the objective, a revoked principal may still see content; the test records how long, which is the measured revocation lag reported to information security.


---

## 14.6 Leadership Directive

> **Directive: retrieval sees only what the person it serves may see.**
>
> **Owner:** Chief information security officer's delegate, with the platform owner of X7.
>
> **Deliver:** containment and disclosure analysis now; delegated principals, source access controls on every passage, filter-before-rank, revocation objectives, and derived-content restrictions within one release cycle.
>
> **Evidence to bring to review:** the permission test matrix results and sampled production audit.
>
> **Escalate immediately if:** any unauthorized passage appears in production context after rollout; a source cannot supply permissions but is still indexed; or revocation lag exceeds its objective.
