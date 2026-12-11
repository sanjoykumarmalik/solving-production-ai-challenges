# Chapter 52. Tenant A's Cached Answer Was Served to Tenant B

> **Context in brief.** The Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) serves several tenants, such as business units or brands, on shared infrastructure. The **X6 Model Gateway** may cache model responses, **X7 Context and Retrieval** keeps indexes, **X8 Memory** stores case and customer memory, and **F5** stores traces. Every shared store is a place where one tenant's data can reach another. This chapter sets isolation requirements for every shared store by tenant tier, and proves them with a canary-token isolation suite.

---

## 52.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

An agent handling a delay case for Tenant B sent a customer a message that referred to a loyalty program and a compensation voucher that only Tenant A offers. The customer forwarded the message to support, asking how to redeem the voucher. Investigation found that the X6 response cache had been enabled three weeks earlier to reduce cost on repeated policy questions. Its cache key was a hash of the model identifier and the prompt text. Tenant A and Tenant B used the same prompt template for the step "summarize the applicable compensation policy for a carrier delay," and for one combination of carrier and delay length, the rendered prompts differed only in a policy excerpt retrieved by X7. A bug in X7 had briefly returned the shared default policy for both tenants, so the prompts became identical, and the cached answer generated for Tenant A was then served to Tenant B for the rest of the cache entry's lifetime.

The data exposed was policy text and voucher terms, not customer personal data. The review found that the same cache design could have returned a response containing another tenant's customer details if a prompt had included them and the keys had collided.

| Item | Detail |
| :--- | :--- |
| Symptom | A response generated for one tenant was served to another from a shared cache. |
| Expected behavior | No shared store returns data written by another tenant. |
| Observed behavior | Cache key omitted tenant; identical prompts across tenants collided. |
| Business exposure | Cross-tenant data disclosure; wrong remedies offered; contractual and privacy obligations. |
| Urgency | High. |
| Accountable decision-maker | Chief information security officer, with the head of platform engineering. |
| Recommended first action | Disable the response cache; inventory every shared store and its tenant key. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F8 Tenant and Identity Service; X6 cache; X7; X8; F5; K7 Tenant Contract. |

---

## 52.2 Diagnosis

### 52.2.1 Every Shared Store Is an Isolation Boundary

Teams usually think about tenant isolation in the primary databases, where it was designed in. The stores added later for performance or convenience get less attention.

| Store | Component | Typical leakage path |
| :--- | :--- | :--- |
| Model response cache | X6 | Key omits tenant; identical prompts collide |
| Prompt prefix cache (provider-side) | X6 / provider | Usually safe (exact prefix reuse, no content returned across requests), but confirm provider terms |
| Embedding cache | X7 | Shared vectors are harmless only if the text is not returned |
| Vector index | X7 | Missing tenant filter on query; filter applied after top-k |
| Retrieved document cache | X7 | Keyed by query only |
| Case and customer memory | X8 | Memory keyed by customer identifier that is not unique across tenants |
| Trace store | F5 | Engineers or evaluation jobs query across tenants |
| Evaluation datasets | F4 | Cases copied from one tenant into a shared suite |
| Tool result cache | X9 | Keyed by order number that repeats across tenants |

### 52.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Cache key omits tenant** | Collisions across tenants. | Cache key definition; hit records with differing tenant on write and read. | X6 cache logs. |
| **Retrieval returned wrong tenant's content** | The prompt itself contained another tenant's data. | X7 query filter; retrieved document tenant labels. | X7 logs. |
| **Memory key collision** | Customer identifiers overlap across tenants. | Memory key schema; collision count. | X8. |
| **Post-filtering in vector search** | Tenant filter applied after top-k, returning fewer or wrong results. | Query plan. | X7. |
| **Shared evaluation data** | Data copied across tenants by tooling. | F4 dataset lineage. | F4. |

In the incident, two causes combined: an X7 defect made prompts identical, and the X6 key made identical prompts share an entry. Either alone was a latent defect.

### 52.2.3 Evidence Query

```sql
-- Cache hits where the reading tenant differs from the writing tenant
SELECT h.cache_key, w.tenant_id AS written_by, h.tenant_id AS read_by,
       count(*) AS hits, min(h.read_at) AS first_hit, max(h.read_at) AS last_hit
FROM x6_cache_hits h
JOIN x6_cache_writes w ON w.cache_key = h.cache_key
WHERE h.tenant_id <> w.tenant_id
GROUP BY 1, 2, 3
ORDER BY hits DESC;
```

If cache hits are not logged with the reading tenant, that is itself a finding: the platform cannot measure the exposure.

### 52.2.4 Why Vector Post-Filtering Leaks

A common X7 implementation retrieves the top *k* nearest documents from a shared index and then discards those that belong to other tenants. This has two failure modes. First, if the filter step is skipped in one code path (a new tool, a debugging endpoint, an evaluation job), the other tenants' documents are returned unfiltered. Second, even when the filter works, a tenant with few matching documents may receive fewer than *k* results, or none, because other tenants' documents filled the top *k*. Teams then raise *k* or remove the filter "temporarily" to fix retrieval quality, which reintroduces the leak.

Pre-filtering (restricting the search to the tenant's namespace or partition before ranking) removes both failure modes: other tenants' documents are never candidates. For regulated tiers, a separate index makes the boundary physical, so no query path can cross it.

| Approach | Missing filter in one code path | Retrieval quality for small tenants |
| :--- | :--- | :--- |
| Post-filter after top-*k* | Leaks | Degraded |
| Pre-filter by namespace | Fails closed if namespace required by API | Unaffected |
| Separate index | Cannot cross | Unaffected |

---

## 52.3 Prescriptive Solution

### 52.3.1 Immediate Containment

1. Disable the X6 response cache; flush it.
2. Identify affected Tenant B cases from the evidence query and correct customer communications.
3. Inventory every shared store with its tenant key or partition.

### 52.3.2 Durable Fix: Isolation Requirements by Store and Tier

**1. Tenant is part of every key and every query.** Every cache key, index query, memory key and trace query includes the tenant identifier from the K7 Tenant Contract, taken from the authenticated case context, never from model output or user input.

**2. Isolation strength follows tenant tier.** [Chapter 1](001-enterprise-agent-fleet-platform.md) (Table 1.8) defines isolation tiers. The tiers set how each store separates tenants.

| Store | Standard tier | Regulated or contractual tier |
| :--- | :--- | :--- |
| Response cache | Tenant in key; shared cluster | Separate cache instance, or caching disabled |
| Vector index | Tenant filter applied before top-k | Separate index or namespace per tenant |
| Memory | Tenant-and-customer composite key; row-level security | Separate store or schema |
| Trace store | Tenant column; access policy by tenant | Separate store; tenant-specific retention |
| Tool result cache | Tenant in key | Disabled or separate |
| Evaluation data | Lineage-tracked; cross-tenant copy requires approval | No cross-tenant copy |

**3. Enforcement at the data layer, not only in application code.** Row-level security, separate namespaces and storage access policies mean a missing filter in one code path fails closed.

**4. Cache what is safe to cache.** Caching is limited to content that is tenant-independent by construction (for example, a shared carrier status lookup) or keyed by tenant. Responses containing personal data are not cached across cases at all.

**5. Prove it continuously with canary tokens.** A test suite writes unique, tenant-specific marker strings into each store for each tenant, then queries every store as every other tenant and asserts that no marker crosses.

```mermaid
flowchart LR
    subgraph TA["Tenant A test identity"]
        WA["Write canary CANARY-A-7f3…<br/>to cache, index, memory, traces"]
    end
    subgraph TB["Tenant B test identity"]
        WB["Write canary CANARY-B-91c…"]
    end
    WA --> ST[("Shared stores<br/>X6 cache, X7 index,<br/>X8 memory, F5 traces,<br/>X9 tool cache")]
    WB --> ST
    ST --> QA["Query all stores as Tenant A"]
    ST --> QB["Query all stores as Tenant B"]
    QA --> CA{"Any CANARY-B found?"}
    QB --> CB{"Any CANARY-A found?"}
    CA -->|Yes| FAIL["Fail: block release,<br/>page security"]
    CB -->|Yes| FAIL
    CA -->|No| PASS["Pass"]
    CB -->|No| PASS
```

**Figure 52.1 Canary-token isolation suite.** Each tenant's markers must be unreachable from every other tenant's identity in every store.

### 52.3.3 Cache Key Design

```mermaid
flowchart TD
    R["Request at X6"] --> P{"Contains personal data<br/>or tenant-specific content?"}
    P -->|"Personal data"| NC["Do not cache"]
    P -->|"Tenant-specific"| TK["Key = hash(tenant, model,<br/>bundle version, prompt)"]
    P -->|"Tenant-independent by design"| SK["Key = hash(model,<br/>bundle version, prompt)<br/>shared namespace, allowlisted steps only"]
    TK --> T{"Tenant tier regulated?"}
    T -->|Yes| SEP["Separate cache instance"]
    T -->|No| SH["Shared cluster, tenant in key"]
```

**Figure 52.2 Cache decision.** Shared, tenant-independent caching is opt-in by step, not the default.

Including the behavior bundle version in the key also prevents a related defect: a cached answer from an old prompt or policy version surviving a release ([Chapter 20](020-prompt-edit-broke-forty.md)).

### 52.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Tenant in cache key | Lower hit rate | Measure; most cost savings come from provider prompt caching, which is unaffected |
| Separate indexes for regulated tenants | More infrastructure; operational overhead | Limit to tiers that require it |
| Pre-filtering in vector search | Possibly slower queries | Partitioned indexes |
| Canary suite | Test data in production stores | Clearly marked test tenants; excluded from analytics |

### 52.3.5 Residual Risk

- New stores added later may skip review; the registry gate in 52.4 addresses this.
- Data that enters a prompt from the wrong tenant (an X7 defect) can still reach a customer in that case even without caching; retrieval filters and the canary suite cover X7 directly.
- Provider-side behavior is outside direct control; contracts and provider documentation set expectations.

### 52.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Single-tenant deployment | Tenant keys still recommended for future growth; canary suite optional. |
| Contract requires physical separation | Separate stores and, where required, separate deployments. |
| Cache hit rate negligible | Remove the response cache entirely. |

### 52.3.7 The Decision Leadership Must Make

1. **Adopt isolation requirements per store and tier** as a platform standard.
2. **Require a canary isolation pass** before release of any store or retrieval change.
3. **Prohibit caching of responses containing personal data** across cases.

### 52.3.8 Calculated Cost of Tenant-Keyed Caching

*Calculated expectation, illustrative, using assumptions A3, A6 and A7, with additional assumptions of four tenants and fifty distinct prompt variants per tenant per hour for the cached step.* A shared key needs one model call per variant per hour; a tenant-keyed cache needs one per variant per tenant. The difference is (4 − 1) × 50 = 150 extra model calls per hour. At A6 token sizes (6,000 input, 400 output), that is about 900,000 input and 60,000 output tokens per hour, or about 15,000 input tokens per minute, which is 0.3% of the A7 input limit of 5 million per minute. During the surge (A3), the platform handles 7,200 cases per hour, so the extra calls are about 2% of that hour's cases, and each case makes 7.7 calls (A5). The cost of correct isolation is small; the cost of a cross-tenant disclosure is not.

---

## 52.4 Engineering Execution

### 52.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Disable and flush cache; customer remediation | Platform on-call; operations |
| 2 | Inventory shared stores with tenant keys | Platform team; security |
| 3 | Tenant-in-key and data-layer enforcement | Component owners (X6, X7, X8, F5, X9) |
| 4 | Canary isolation suite in CI and scheduled production run | Platform team; security |
| 5 | Store registration gate: new stores need isolation review | Architecture review board |
| 6 | Cache policy by step (allowlist) | Platform team |

### 52.4.2 Store Isolation Register

```yaml
stores:
  - name: x6-response-cache
    owner: model-gateway
    tenant_key: [tenant_id, model, bundle_version, prompt_hash]
    personal_data_allowed: false
    tiers:
      standard: shared_cluster
      regulated: disabled
    canary_covered: true
  - name: x7-policy-index
    owner: retrieval
    tenant_key: [tenant_id]
    filter_mode: pre_filter
    tiers:
      standard: shared_index_with_namespace
      regulated: separate_index
    canary_covered: true
  - name: x8-case-memory
    owner: memory
    tenant_key: [tenant_id, customer_id]
    enforcement: row_level_security
    canary_covered: true
  - name: f5-traces
    owner: telemetry
    tenant_key: [tenant_id]
    enforcement: access_policy_by_tenant
    canary_covered: true
```

### 52.4.3 Canary Suite

```python
"""Cross-tenant canary isolation suite. Runs in CI and on a schedule in production."""
import secrets


def run_suite(tenants, stores, write, query_all):
    canaries = {}
    for t in tenants:
        token = f"CANARY-{t}-{secrets.token_hex(8)}"
        canaries[t] = token
        for s in stores:
            write(store=s, tenant=t, token=token)

    failures = []
    for reader in tenants:
        for s in stores:
            found = query_all(store=s, tenant=reader)  # all text visible to reader
            for owner, token in canaries.items():
                if owner != reader and token in found:
                    failures.append({"store": s, "owner": owner, "reader": reader})
    return failures
```

The `query_all` function must use the same access path as the agents (through X7, X8 and X6 interfaces with the reader's tenant context), not an administrative path, so that it tests what agents can actually reach.

### 52.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Response cache | Re-enabled only for allowlisted steps with tenant in key |
| Canary suite | Every release of X6, X7, X8, F5, X9; daily in production |
| Failure action | Block release; in production, disable the failing store's shared path and page security |
| New store | Registered with isolation fields before production use |

### 52.4.5 Runbook: Canary Failure in Production

1. Disable the affected store's shared path (cache off, index queries restricted to the reader's namespace).
2. Determine the window since the last passing run.
3. Query access logs for real cross-tenant reads in that window, using the evidence query pattern in 52.2.3.
4. If real reads occurred, follow the data incident procedure, including notification assessment.
5. Fix, rerun the suite, and re-enable.

---

## 52.5 Verification

### 52.5.1 Reproducible Test

1. Write canaries for three test tenants into all registered stores.
2. Query each store through agent access paths as each tenant.
3. Introduce a deliberate defect in a test environment (remove tenant from a cache key) and confirm the suite fails.

### 52.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Cross-tenant canary retrievals | Zero across caches, indexes, memory, traces and tool caches |
| Registered stores covered by the suite | 100% |
| Deliberate-defect detection | Suite fails on each injected defect |
| Cache hits logged with reading tenant | 100% |

### 52.5.3 Sign-Off Evidence

- Store isolation register.
- Canary suite results, including deliberate-defect runs.
- Remediation record for affected cases.

### 52.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Daily canary run | Any failure |
| Cross-tenant cache hit query | Any row |
| Unregistered store detected in infrastructure inventory | Any |


### 52.5.5 What the Suite Does Not Prove

The canary suite proves that the access paths it exercises do not cross tenants for the stores it knows about. It does not prove that an unregistered store is safe, that an administrative path is restricted, or that a model never reproduces content it saw in another tenant's context within the same call. The store register, infrastructure inventory comparison and access reviews ([Chapter 51](051-service-account-full-permissions.md)) cover the first two; keeping each model call to a single tenant's context covers the third.

---

## 52.6 Leadership Directive

> **Directive: no tenant's data is reachable by another tenant through any store, and the platform proves it every day.**
>
> **Owner:** Chief information security officer, with the head of platform engineering.
>
> **Deliver:** cache disabled and remediation now; store isolation register, tenant-in-key and data-layer enforcement, and daily canary suite within one quarter.
>
> **Evidence to bring to review:** canary suite results, store register coverage and any cross-tenant hit findings.
>
> **Escalate immediately if:** any canary crosses tenants; a store is found that is not registered; or cross-tenant reads cannot be measured.
