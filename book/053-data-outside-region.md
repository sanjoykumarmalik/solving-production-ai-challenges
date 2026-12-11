# Chapter 53. Customer Data Is Flowing to a Model Endpoint Outside Its Region

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X6 Model Gateway and Router** chooses which model endpoint serves each call, and the **X5 Runtime Environment** controls where agent code can send traffic. The **K7 Tenant Contract** records each tenant's obligations, including where its data may be processed. This chapter treats residency as a routing and egress constraint that is enforced by blocking, not as a configuration preference that is checked by audit after the fact.

---

## 53.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A tenant serving customers in one jurisdiction has a contractual commitment that customer personal data is processed only in an approved region. The platform was configured accordingly: X6 routed that tenant's calls to a model endpoint in the approved region. During a regional capacity shortage on a busy afternoon, the provider returned rate-limit errors from that endpoint. The fallback policy introduced after a provider outage ([Chapter 24](024-primary-model-down-fallback.md)) routed failed calls to "the next available endpoint," which was in another region. For forty minutes, prompts containing customer names, addresses and order details for the resident tenant were processed outside the approved region. The fallback logged each rerouting with a warning, and a weekly compliance report flagged the volume six days later.

In parallel, a review of agent code found that one tool called a third-party address validation service directly from X5, bypassing the gateway. That service's processing location was not documented.

| Item | Detail |
| :--- | :--- |
| Symptom | Personal data for a resident tenant was processed in a non-permitted region. |
| Expected behavior | Calls for resident tenants go only to endpoints in permitted regions; if none is available, the call fails or degrades safely. |
| Observed behavior | Fallback ignored residency; a tool bypassed the gateway; violations were logged, not blocked. |
| Business exposure | Contractual breach; regulatory exposure; notification obligations; loss of tenant trust. |
| Urgency | High. |
| Accountable decision-maker | Data protection officer or chief privacy officer, with the head of platform engineering. |
| Recommended first action | Make residency a hard routing constraint in X6, including fallback; block direct egress from X5 for resident tenants. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X6 Model Gateway and Router; X5 Runtime Environment; X9 Tool Gateway; K7 Tenant Contract. |

---

## 53.2 Diagnosis

### 53.2.1 How Residency Gets Lost

Residency usually fails at the edges of the normal path, not on it.

| Path | Failure mode |
| :--- | :--- |
| Fallback routing | Fallback chooses by availability or cost, ignoring region |
| Model upgrade | New model available only in some regions; route switched globally |
| Provider-side routing | Endpoint is regional in name, but processing location depends on product options |
| Direct egress from tools | Tool code calls external services without passing X6 or X9 |
| Telemetry and evaluation | Traces with personal data copied to a global store or an evaluation job in another region |
| Batch jobs | Offline reprocessing run in a central region |
| Support access | Engineers outside the region view raw traces |

### 53.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Fallback ignores residency** | Region switched under pressure. | Routing decisions with reason "fallback" and region outside allowed set. | X6 routing log. |
| **Route configuration error** | Tenant mapped to wrong endpoint. | Static configuration vs. K7. | F3; X6 config. |
| **Direct egress** | Tool code called external hosts. | X5 egress logs; destinations not via X6 or X9. | X5 network logs. |
| **Provider processing location** | Endpoint region differs from processing region. | Provider documentation and contract terms for the product option used. | Vendor management. |
| **Downstream copies** | Telemetry or evaluation stores outside region. | Store locations in register. | F5; F4. |

### 53.2.3 Evidence Query

```sql
-- Model calls for resident tenants processed outside permitted regions
SELECT c.tenant_id, c.endpoint_region, r.reason, count(*) AS calls,
       min(c.started_at) AS first_seen, max(c.started_at) AS last_seen
FROM x6_model_calls c
JOIN k7_tenant_residency t ON t.tenant_id = c.tenant_id
JOIN x6_routing_decisions r ON r.call_id = c.call_id
WHERE NOT (c.endpoint_region = ANY (t.permitted_regions))
  AND c.started_at >= now() - interval '30 days'
GROUP BY 1, 2, 3
ORDER BY calls DESC;
```

A second query on X5 egress logs lists destinations contacted by agent runtimes for resident tenants that are not X6 or X9.

### 53.2.4 Data Classes Decide What Residency Covers

Residency commitments rarely cover "all data" in the same way. A prompt for a delay case can contain several classes at once: customer name and address (personal data), order and shipment details (order data), the tenant's compensation policy (business data) and carrier status (public or partner data). Treating the whole prompt as one class leads either to over-restriction, where nothing can use a central capability, or under-restriction, where personal data travels with the rest.

| Data class | Example in a delay case | Typical residency treatment |
| :--- | :--- | :--- |
| Personal data | Name, address, phone, message text | Permitted regions only |
| Order data linked to a person | Order number with delivery address | Permitted regions only |
| Business data | Compensation policy text | Usually unrestricted; check contract |
| Partner data | Carrier status feed (S9) | Per partner agreement |
| De-identified aggregates | Count of delayed orders by carrier | Usually unrestricted after verification |

The X6 call carries the most restrictive class present in its prompt. X7 labels retrieved content by class, and X4 labels harness-assembled content, so the gateway does not have to guess. De-identification for cross-region use must be verified by test (seeded personal data must not survive the transformation, as in [Chapter 54](054-secrets-in-traces.md)), not assumed from a field list.

---

## 53.3 Prescriptive Solution

### 53.3.1 Immediate Containment

1. Remove cross-region fallback for resident tenants; fail or queue instead.
2. Block direct egress from X5 for resident tenant workloads except to X6 and X9.
3. Assess the incident window with the privacy office, including notification obligations.

### 53.3.2 Durable Fix: Residency Enforced at Routing and Egress

**1. Residency is part of the tenant contract.** K7 records, per tenant, the permitted processing regions and which data classes they apply to (for example, personal data, order data, telemetry).

**2. X6 filters candidates by residency before any other routing logic.** Quality, cost, latency and availability choose among endpoints that are already permitted. Fallback is the same: it chooses the next permitted endpoint, and if none is available, the call fails with a residency-specific error.

**3. Endpoint regions are verified, not assumed.** Each endpoint in the X6 catalog carries its processing region and the evidence for it (provider documentation, contract clause, product option). Vendor management reviews this when contracts or product options change.

**4. Egress is denied by default.** X5 runtimes for resident tenants can reach only X6, X9 and named internal services ([Chapter 55](055-sandbox-reached-internal-network.md)). Tools call external services through X9, which applies the same residency check to tool endpoints.

**5. Downstream stores follow the same rule.** F5 traces, F4 evaluation data and batch jobs for resident tenants are stored and processed in permitted regions.

**6. Violations are blocked, and the block is logged.** A residency check failing produces a denied call, a counter and an alert, never a warning followed by the call.

```mermaid
flowchart TD
    C["Model call request<br/>tenant, data class"] --> K["Read K7 residency:<br/>permitted regions"]
    K --> F["Filter endpoint catalog<br/>to permitted regions"]
    F --> E{"Any healthy<br/>permitted endpoint?"}
    E -->|Yes| R["Route by quality, cost,<br/>latency among permitted"]
    E -->|No| D["Deny call: residency_unavailable<br/>case queued or degraded path"]
    R --> V{"Final endpoint region<br/>in permitted set?"}
    V -->|Yes| S["Send"]
    V -->|No| B["Block and alert<br/>(defense in depth)"]
```

**Figure 53.1 Residency-first routing.** Residency narrows the set before any routing choice, and a final check guards against bugs in the routing logic.

### 53.3.3 What Happens When No Permitted Endpoint Is Available

The decision the incident's fallback made implicitly needs to be made explicitly, per tenant and step.

| Option | Behavior | Suitable when |
| :--- | :--- | :--- |
| Queue | Case waits for capacity | Deadlines allow (A4 P2 and P3 cases) |
| Smaller permitted model | Use a different model in the same region | Evaluation shows it is adequate for the step ([Chapter 23](023-routing-hard-case-cheap-model.md)) |
| Human path | Route to human handling in region | P1 cases near deadline |
| Strip personal data | Send a de-identified prompt to another region | Only if the step can work without personal data and the contract allows it |

*Calculated expectation, illustrative, using assumptions A3 and A4, with an additional assumption that the resident tenant is 15% of volume.* During the surge (A3, 120 cases per minute), the resident tenant has about 18 cases per minute, of which about 3.6 are P1 (A4, 20%). If the permitted region is unavailable for 40 minutes, about 144 P1 cases need a path. That is a human-routing load that operations must plan for, and it is the number that should be in the residency runbook.

### 53.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| No cross-region fallback | Lower availability for resident tenants | Multiple endpoints within the region; reserved capacity |
| Model choice limited by region | Newest models may be unavailable | Evaluate regional options; document the gap |
| Egress denied by default | Tool development is slower | X9 onboarding path for new external services |
| Regional stores | More infrastructure | Share tooling; separate data |

### 53.3.5 Residual Risk

- Provider processing locations can change with product updates; contract terms and review cycles mitigate this.
- Administrative access from outside the region remains a path; access policy and logging cover it.
- Residency enforcement is only as good as the K7 data; incorrect tenant contracts route correctly to the wrong place.

### 53.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| No resident tenants | Keep the mechanism with all regions permitted, so new resident tenants do not require redesign. |
| Data class not covered by residency | Allow cross-region processing for that class only, after de-identification is verified. |
| Contract permits disaster-recovery transfer | Implement explicitly, with approval and notification steps, not as automatic fallback. |

### 53.3.7 The Decision Leadership Must Make

1. **Residency violations are blocked, never merely logged.**
2. **Agree, per resident tenant, what happens when the permitted region has no capacity**, and fund in-region redundancy accordingly.
3. **No direct egress** from agent runtimes for resident tenants.

### 53.3.8 Sizing In-Region Redundancy

*Calculated expectation, illustrative, using assumptions A3, A5 and A6, with the additional assumption that the resident tenant is 15% of volume.* At 18 cases per minute during the surge and 7.7 model calls per case, the resident tenant generates about 139 model calls per minute, or about 832,000 input tokens and 55,000 output tokens per minute. If the permitted regions offer two endpoints and the platform wants to survive the loss of either one without queuing, each endpoint must be able to carry the full load on its own, so reserved or contracted capacity of about 832,000 input tokens per minute per endpoint is needed. If only one endpoint is affordable, the unavailability policy in 53.3.3 is not an edge case but the plan for every regional incident, and operations must staff for it.

---

## 53.4 Engineering Execution

### 53.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Remove cross-region fallback for resident tenants | Gateway team |
| 2 | Residency fields in K7; verified endpoint catalog | Platform team; vendor management |
| 3 | Residency-first routing and final check in X6 | Gateway team |
| 4 | Default-deny egress in X5; tool calls via X9 | Runtime team |
| 5 | Regional F5 and F4 stores | Telemetry and evaluation owners |
| 6 | Unavailability policy per tenant and step | Operations; product; privacy office |
| 7 | Egress audit and alerting | Security |

### 53.4.2 Tenant Residency Contract

```yaml
tenant: tenant-resident-1
residency:
  personal_data:
    permitted_regions: [region-eu-1, region-eu-2]
  order_data:
    permitted_regions: [region-eu-1, region-eu-2]
  telemetry_with_personal_data:
    permitted_regions: [region-eu-1]
  deidentified_aggregates:
    permitted_regions: [any]
unavailable_policy:
  p1: route_to_human_in_region
  p2: queue_max_minutes_120
  p3: queue
evidence_review: quarterly
```

Region names are illustrative labels.

### 53.4.3 Routing Check

```python
"""X6: residency-first endpoint selection with final check."""


class ResidencyUnavailable(Exception):
    pass


class ResidencyViolation(Exception):
    pass


def select_endpoint(call, tenant_contract, catalog, health, rank):
    permitted = set(tenant_contract["residency"][call["data_class"]]["permitted_regions"])
    candidates = [e for e in catalog
                  if ("any" in permitted or e["region"] in permitted) and health(e)]
    if not candidates:
        raise ResidencyUnavailable(call["data_class"])
    chosen = rank(candidates, call)
    if "any" not in permitted and chosen["region"] not in permitted:
        raise ResidencyViolation(chosen["region"])  # should be unreachable
    return chosen
```

### 53.4.4 Egress Control

```mermaid
flowchart LR
    subgraph X5["X5 runtime, resident tenant"]
        A["Agent step"]
    end
    A -->|allowed| X6["X6 Gateway<br/>residency routing"]
    A -->|allowed| X9["X9 Tool Gateway<br/>residency check on tool endpoints"]
    A -.->|denied| EXT["Any other host"]
    X6 --> M1["Model endpoint, region-eu-1"]
    X9 --> T1["Address service, region-eu-1"]
```

**Figure 53.2 Egress for resident tenant workloads.** The runtime can reach only the two gateways; each applies residency.

### 53.4.5 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Residency check | Enforced (block) from day one for resident tenants |
| Endpoint catalog changes | Require evidence of processing region |
| Egress policy | Default deny; allowlist reviewed monthly |
| Alert | Any blocked residency call; any denied egress attempt |

### 53.4.6 Runbook: Permitted Region Capacity Loss

1. Confirm the alert: `residency_unavailable` denials rising for a tenant.
2. Apply the tenant's unavailability policy: P1 to in-region human handling, P2 and P3 queued.
3. Check other permitted endpoints and reserved capacity; add them if healthy.
4. Do not enable cross-region routing. Any exception requires the privacy office's written approval and a contract basis.
5. Report the impact (cases queued, P1 cases to humans) after recovery.

---

## 53.5 Verification

### 53.5.1 Reproducible Test

1. **Fallback test:** make all permitted endpoints unhealthy in a test environment; confirm calls are denied with `residency_unavailable` and no call leaves the permitted set.
2. **Egress test:** from a resident tenant runtime, attempt to reach a non-allowlisted host; confirm denial and alert.
3. **Catalog test:** add an endpoint without region evidence; confirm it is rejected.
4. **Store test:** confirm traces for resident tenants land only in regional stores.

### 53.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Calls for resident tenants in permitted regions | 100% per egress audit |
| Violations | Blocked, not logged-and-allowed; zero completed out-of-region calls |
| Direct egress from resident runtimes | Zero completed connections outside allowlist |
| Endpoints with documented region evidence | 100% |

### 53.5.3 Sign-Off Evidence

- Egress audit for 30 days.
- Fallback and egress test results.
- Endpoint catalog with evidence.
- Privacy office sign-off on unavailability policies.

### 53.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Completed out-of-region calls | Any (should be impossible) |
| `residency_unavailable` denials | Above baseline |
| Denied egress attempts | Any new destination |
| Endpoint region evidence age | Beyond review period |


### 53.5.5 Measuring the Acceptance Criterion

The egress audit uses two independent sources so that a defect in X6 logging cannot hide a violation: X6 routing decisions, and network flow logs at the regional egress points. A call that appears in flow logs to a model provider address outside the permitted regions, for a workload labeled with a resident tenant, is a violation even if X6 recorded a permitted endpoint. The audit reconciles the two daily; any mismatch is investigated as a possible violation.

---

## 53.6 Leadership Directive

> **Directive: data for resident tenants is processed only in permitted regions, enforced by blocking at routing and egress, including during failures.**
>
> **Owner:** Data protection officer, with the head of platform engineering.
>
> **Deliver:** cross-region fallback removed and egress denied now; residency contracts, verified endpoint catalog, regional stores and unavailability policies within one quarter.
>
> **Evidence to bring to review:** egress audit, blocked-call counts, capacity-loss events and their handling.
>
> **Escalate immediately if:** any out-of-region call completes; a provider changes processing location; or a team requests cross-region fallback.
