# Chapter 73. Failing Over to a Region With No Capacity Waiting

> **Context in brief.** The Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) runs in a primary region with a secondary region for continuity. The **X5 Runtime Environment** provides worker capacity in each region, and the **X6 Model Gateway and Router** reaches model endpoints in each. Failover moves traffic; it does not create capacity. This chapter covers the failover that succeeded technically and failed operationally because the secondary region had neither model nor worker capacity waiting. It sets a capacity reservation strategy per region and tier, and a regional failover load test that proves the agreed fraction of peak.

---

## 73.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

An hour into the carrier-outage surge, the primary cloud region suffered a networking incident. The platform's failover procedure ran as designed: workflow state, already replicated, became active in the secondary region within 15 minutes (the X2 recovery time objective in [Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.9), and X1 began admitting cases there. Throughput then fell to a trickle. The secondary region ran a minimal worker pool sized for testing, and autoscaling took about 20 minutes to add nodes. The model provider's capacity for the organization in that region was a shared-tier limit of a fraction of the primary region's, and the token reservations purchased for the surge ([Chapter 65](065-token-rate-limit-twenty-percent.md)) applied only to the primary region. P1 cases, which had been within deadline before the failover, began to miss.

| Item | Detail |
| :--- | :--- |
| Symptom | Failover succeeded, but the secondary region lacked model and worker capacity. |
| Expected behavior | The secondary region sustains an agreed fraction of peak within the recovery time objective, with capacity reserved in advance for the tiers that need it. |
| Observed behavior | State recovered; capacity did not exist; reservations were region-specific. |
| Business exposure | P1 deadlines missed during the most demanding hour of the year; recovery objectives met on paper only. |
| Urgency | High for organizations relying on regional failover. |
| Accountable decision-maker | Chief technology officer, with the finance lead for reserved capacity cost. |
| Recommended first action | Decide the fraction of peak the secondary region must sustain, and reserve model and worker capacity for it. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X5 Runtime Environment; X6 Model Gateway and Router; X2 (replicated state); K7 residency. |

---

## 73.2 Diagnosis

### 73.2.1 What the Secondary Region Needs

*Calculated expectation, illustrative, using assumptions A3–A6 and A11–A12.* The capacity needed in the secondary region depends on which work it must carry.

| Scope carried in secondary region | Cases per minute | Input tokens per minute (× 46,200) | Output tokens per minute (× 3,080) | Worker slots at 130 s per case | Worker slots at 40 s per case (waits out of slots, [Chapter 62](062-workers-idle-cases-not-moving.md)) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| P1 only (20%) | 24 | 1.11 million | 74,000 | 52 | 16 |
| P1 and P2 (80%) | 96 | 4.44 million | 296,000 | 208 | 64 |
| Full surge | 120 | 5.54 million | 370,000 | 260 | 80 |

The table also shows the value of [Chapter 62](062-workers-idle-cases-not-moving.md)'s work: with waits out of slots, the worker requirement in the secondary region falls by more than two-thirds.

### 73.2.2 Where Failover Capacity Comes From

| Resource | Typical state in secondary region | Time to obtain on demand |
| :--- | :--- | :--- |
| Workflow state (X2) | Replicated, ready | Recovery time objective (15 minutes in Table 1.9) |
| Worker nodes (X5) | Minimal pool | Minutes to tens of minutes, if cloud capacity is available |
| Model capacity (X6) | Shared tier, regional limits | Contract change: days |
| Reserved model capacity | Primary region only | Not available on demand |
| Retrieval index (X7) | Standby index | Per Table 1.9 |
| Partner connectivity (S2, S9) | Allowlisted from primary region only? | Partner change: hours to days |

The slowest items are not technical: model capacity contracts and partner allowlists. They must exist before the incident.

### 73.2.3 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Worker pool undersized** | Autoscaling lag. | Node count and pending pods after failover. | X5 metrics. |
| **Model capacity region-specific** | Secondary limits low. | Provider limits per region; 429s by region. | X6; provider console. |
| **Reservations not portable** | Purchased capacity tied to primary. | Contract terms. | Procurement. |
| **Partner allowlists** | Calls from secondary blocked. | Connection errors to S2, S9. | X9 logs. |
| **Residency** | Some tenants cannot fail over to that region. | K7 permitted regions. | K7 ([Chapter 53](053-data-outside-region.md)). |

### 73.2.4 Evidence Query

```sql
-- Throughput and limiting signals by region during the failover window
SELECT r.region, date_trunc('minute', r.ts) AS minute,
       sum(r.cases_completed) AS completed,
       sum(r.provider_429) AS throttled,
       max(r.pending_steps) AS pending_steps,
       max(r.worker_nodes) AS nodes,
       sum(r.partner_conn_errors) AS partner_errors
FROM platform_region_minutely r
WHERE r.ts BETWEEN :failover_start AND :failover_start + interval '2 hours'
GROUP BY 1, 2
ORDER BY 2, 1;
```

### 73.2.5 Why the Recovery Objective Looked Met

The platform's recovery time objective in [Chapter 1](001-enterprise-agent-fleet-platform.md) is written for workflow state: in-flight cases must be recoverable in the secondary region within 15 minutes. That objective was met. The failure was that no objective existed for throughput after recovery. A recovery objective that names only data says that the cases still exist; it does not say that anything will happen to them. For an agent platform, a meaningful continuity objective has three parts: state recovered within a time, throughput restored to a fraction of peak within a time, and the scope of work that fraction covers. Disaster recovery exercises that test only the first part, usually in quiet periods, produce a report that is accurate and reassuring and that answers a different question from the one the business will ask during a real incident.

---

## 73.3 Prescriptive Solution

### 73.3.1 Immediate Containment

1. Apply admission control in the secondary region for P1 first ([Chapter 68](068-accept-everything-or-shed-load.md)); defer P3.
2. Route P2 and P3 model calls to smaller models where evaluated as adequate ([Chapter 23](023-routing-hard-case-cheap-model.md)).
3. Request emergency capacity from the model provider for the secondary region; record the request.

### 73.3.2 Durable Fix: Capacity Reservation Strategy per Region and Tier

**1. Decide the fraction of peak each region must sustain.** For example: the secondary region sustains P1 at forecast peak plus a margin, about 25% of peak cases, within the recovery time objective; P2 and P3 are deferred or slowed during regional failover.

**2. Reserve accordingly.**

| Strategy | Secondary capacity | Cost | Fits |
| :--- | :--- | :--- | :--- |
| Active-active | Each region carries part of normal load and can absorb the other's share | Highest; capacity used daily | Large fleets, strict continuity |
| Warm standby for urgent tier | Reserved model and worker capacity for P1 at peak; rest on demand | Moderate | This book's scenario |
| Cold standby | State replicated; capacity on demand | Lowest | Low-criticality agents |
| Degraded mode | Rules and humans only ([Chapter 1](001-enterprise-agent-fleet-platform.md) degraded modes) | Minimal | Last resort |

**3. Make reservations portable or duplicate them.** Model capacity contracts specify regions; where possible, reservations can move between regions on failover, or a smaller reservation exists in each.

**4. Keep a warm worker pool.** The secondary region keeps the worker nodes needed for its reserved fraction running, not only configured.

**5. Pre-establish partner connectivity.** Carrier APIs and feeds allowlist both regions; credentials work in both.

**6. Respect residency.** Tenants whose data may not be processed in the secondary region ([Chapter 53](053-data-outside-region.md)) need a permitted secondary region of their own, or a documented degraded mode.

**7. Test regularly.** A regional failover load test runs at least twice a year and after any capacity contract change.

```mermaid
flowchart TD
    F["Primary region fails"] --> S["X2 state active in secondary<br/>(RTO 15 min)"]
    S --> AD["X1 admission in secondary:<br/>P1 first, P3 deferred"]
    AD --> W["Warm worker pool<br/>sized for reserved fraction"]
    AD --> M["X6 reserved model capacity<br/>in secondary region"]
    AD --> P["Partner APIs allowlisted<br/>for secondary"]
    W --> T["Throughput: agreed fraction<br/>of peak (e.g., 25%)"]
    M --> T
    P --> T
    T --> SC["Scale on demand toward<br/>full peak as capacity arrives"]
```

**Figure 73.1 Failover with capacity waiting.** State, workers, model capacity and partner access all exist in the secondary region before the incident.

### 73.3.3 The Fraction Is a Business Decision

*Calculated expectation, illustrative, using assumptions A2–A4.* If the secondary region sustains P1 only (24 cases per minute) during a two-hour regional incident within the surge, about 96 cases per minute of P2 and P3 are deferred, or about 11,500 cases. Their deadlines of 24 and 72 hours can absorb a two-hour delay, but they will add to the backlog that drains after recovery ([Chapter 66](066-queue-growing-backlog-or-spiral.md)). A higher fraction costs more reserved capacity in a region that is idle most of the year. Leadership chooses the fraction knowing both sides.

### 73.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Reserved capacity in secondary | Paid while idle | Size to urgent tier only; use for evaluation workloads at low priority |
| Warm workers | Running cost | Small pool for reserved fraction; scale beyond on demand |
| Lower fraction | More deferral during regional incident | Deferral policy and customer messages |
| Active-active | Complexity, data consistency work | Only where continuity requirements justify it |

### 73.3.5 Residual Risk

- A region-wide incident at the cloud provider may also slow on-demand scaling in the secondary region as many customers fail over at once.
- Model providers may have their own regional incidents correlated with cloud incidents.
- Tests in quiet periods may not reveal contention for capacity during real regional events.

### 73.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Single-region tolerance accepted by the business | Degraded mode only; document the decision. |
| Resident tenants with one permitted region | Separate continuity plan, possibly a second provider in-region. |
| Model provider offers cross-region reservations | Use them; test the failover of the reservation itself. |

### 73.3.7 What the Deferral Adds After Recovery

*Calculated expectation, illustrative, using assumptions A1, A4 and A10, and the [Chapter 61](061-will-platform-survive-surge.md) agent-stage capacity.* If the secondary region carries P1 only for two hours, about 11,500 P2 and P3 cases are deferred. When the primary region returns, they re-enter alongside baseline arrivals of 12 per minute. At the agent stage's 108.2 cases per minute, the net drain rate is about 96 per minute, so the deferred cases take about two more hours to pass through analysis. About 1,150 of them need approval (10%), which at a net drain of about 5.5 per minute adds roughly three and a half hours to the approval queue, unless the temporary authority policy and call-ins from [Chapter 72](072-approval-queue-eight-hundred.md) are still active. The regional incident therefore extends the surge's recovery by hours even though no case was lost, which is why the post-failover plan includes keeping incident staffing and policies in place until the deferred backlog has drained.

### 73.3.8 The Decision Leadership Must Make

1. **Set the fraction of peak** each secondary region must sustain, by tier.
2. **Fund reserved capacity** in the secondary region for that fraction.
3. **Require twice-yearly regional failover load tests**, with results reported.

---

## 73.4 Engineering Execution

### 73.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Fraction of peak per tier and region | Chief technology officer; operations |
| 2 | Model capacity contracts for secondary region | Procurement; platform team |
| 3 | Warm worker pool sized to fraction | Runtime team |
| 4 | Partner allowlists and credentials for both regions | Logistics partnerships; gateway team |
| 5 | Failover admission policy (P1 first) | Ingress team |
| 6 | Regional failover load test | Platform team |

### 73.4.2 Region Capacity Plan

```yaml
regions:
  primary:
    model_reserved_input_tpm: 5000000
    worker_slots: 400
  secondary:
    sustain_fraction_of_peak: 0.25
    sustain_scope: [P1]
    model_reserved_input_tpm: 1300000     # P1 at peak (1.11M) plus margin
    model_reserved_output_tpm: 90000
    warm_worker_slots: 32                  # P1 at 40 s per case (16) with margin
    scale_on_demand_to: full
    partners_allowlisted: [carrier_primary, carrier_alternate, carrier_feed]
    residency_exclusions: [tenant-resident-1]   # see its own continuity plan
failover_admission:
  order: [P1, P2]
  defer: [P3]
  review_every_min: 15
```

### 73.4.3 Failover Readiness Check

```python
"""Daily check: can the secondary region sustain its agreed fraction right now?"""


def readiness(plan, observed):
    issues = []
    sec = plan["secondary"]
    if observed["secondary_reserved_input_tpm"] < sec["model_reserved_input_tpm"]:
        issues.append("model reservation below plan")
    if observed["secondary_warm_slots"] < sec["warm_worker_slots"]:
        issues.append("warm worker pool below plan")
    for partner in sec["partners_allowlisted"]:
        if not observed["partner_reachable_from_secondary"].get(partner, False):
            issues.append(f"partner unreachable from secondary: {partner}")
    if observed["replication_lag_s"] > observed["replication_lag_objective_s"]:
        issues.append("state replication lag above objective")
    return {"ready": not issues, "issues": issues}
```

### 73.4.4 Failover Load Test

```mermaid
sequenceDiagram
    autonumber
    participant GEN as Surge generator
    participant P as Primary region
    participant S as Secondary region
    participant MON as Metrics
    GEN->>P: surge at 120 per min
    Note over P: Inject regional failure at minute 60
    P--xS: state replication continues to last commit
    S->>S: state active, admission P1 first
    GEN->>S: traffic redirected
    S->>MON: throughput, P1 in-deadline, 429s, node scaling
    MON-->>GEN: fraction of peak sustained within RTO?
```

**Figure 73.2 Regional failover load test during a surge.**

### 73.4.5 Runbook: Regional Failover During a Surge

1. Confirm state is active in the secondary region and the X2 recovery time objective is met.
2. Confirm admission policy: P1 first, P3 deferred.
3. Check model 429s and worker pending steps in the secondary region; compare with plan.
4. Request on-demand scaling and emergency model capacity; record times.
5. Publish expected throughput and deferral to operations and customer communication.
6. After return to primary, run the deferral re-admission and post-event review.


### 73.4.6 Putting the Idle Reservation to Work

Reserved capacity in a secondary region is idle most of the year, which makes it an easy target in cost reviews. It can carry useful, preemptible work without weakening the plan: offline evaluation runs ([Chapter 40](040-cannot-tell-agent-better.md)), shadow testing of new bundles ([Chapter 49](049-approve-agent-for-release.md)), re-indexing of retrieval stores, and batch analysis of closed cases. The condition is that this work runs at the lowest priority in X6 and X5 and is preempted automatically when failover admission starts, and that the readiness check counts only capacity that can be reclaimed within minutes. Used this way, the reservation pays for part of itself and is exercised continuously, which also reveals configuration drift in the secondary region before a failover does.

---

## 73.5 Verification

### 73.5.1 Reproducible Test

1. During a surge load test, fail the primary region at minute 60.
2. Measure time to state recovery, time to sustained throughput, and P1 in-deadline attainment in the secondary region.
3. Repeat with on-demand scaling disabled to confirm that reserved capacity alone meets the agreed fraction.

### 73.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Throughput in secondary within recovery time objective | Agreed fraction of peak (for example, 25%) |
| P1 attainment after failover | Meets objective |
| Partner connectivity from secondary | All required partners reachable |
| Daily readiness check | Passes |

### 73.5.3 Sign-Off Evidence

- Failover load test report.
- Capacity contracts for the secondary region.
- Readiness check history.

### 73.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Readiness check failure | Any |
| Secondary reservations changed | Any, requires plan review |
| Replication lag | Above objective |
| Time since last failover test | Beyond six months |

### 73.5.5 What the Test Does Not Prove

A planned failover test runs when the cloud provider and the model provider are healthy elsewhere. A real regional incident may coincide with many other customers failing over to the same secondary region, competing for on-demand capacity, and possibly with a model provider incident. Reserved capacity is the part of the plan that does not depend on that competition, which is why the test is repeated with on-demand scaling disabled.

---

## 73.6 Leadership Directive

> **Directive: a failover region carries an agreed fraction of peak within the recovery time objective, using capacity reserved and tested in advance.**
>
> **Owner:** Chief technology officer, with the finance lead.
>
> **Deliver:** fraction of peak decided and admission policy now; secondary model reservations, warm pool, partner allowlists and a failover load test within two quarters.
>
> **Evidence to bring to review:** failover test results, readiness check history and reservation costs.
>
> **Escalate immediately if:** the readiness check fails; a secondary reservation lapses; or a failover test misses the agreed fraction.
