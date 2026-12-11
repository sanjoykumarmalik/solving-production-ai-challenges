# Chapter 101. Finance Wants to Charge Tenants for AI Usage

> **Context in brief.** The Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) serves several tenants, business units or client organizations, through the **F8 Tenant and Identity Service**. Once [Chapter 98](098-cost-of-one-resolution.md) produced cost per case, finance asked the natural next question: who should pay? Showback (reporting cost to each tenant) and chargeback (billing it) both need a unit, a model for shared and reserved costs, and statements that tenants can check. This chapter chooses the chargeback model and its unit using **F7 Cost Metering and Attribution**, and requires that tenant statements reconcile to metered usage and to invoices.

---

## 101.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

Finance proposed charging each tenant a flat price per case, computed as total platform cost divided by total cases. The largest tenant objected that its cases were simple and that it was subsidizing others. The smallest tenant had a dedicated isolation tier ([Chapter 52](052-cached-answer-wrong-tenant.md)) and P1 capacity reservations ([Chapter 70](070-one-tenant-starved-everyone.md)), and under the flat price paid much less than those cost. A third tenant asked to be charged per token, which would have made it pay for prompt growth the platform team controlled ([Chapter 100](100-token-spend-faster-than-volume.md)). The discussion stalled for a quarter, and in the meantime the platform's budget was cut because nobody could show which tenant's growth drove its cost.

| Item | Detail |
| :--- | :--- |
| Symptom | No defensible basis for showback or chargeback; tenants dispute any proposal. |
| Expected behavior | A chargeback model with a stated unit, a treatment for shared and reserved costs, and statements that reconcile to metered usage and invoices. |
| Observed behavior | Flat per-case average proposed; per-token alternative proposed; neither reflected cost drivers or incentives. |
| Business exposure | Cross-subsidy; disputes; budget decisions without cost ownership. |
| Urgency | Medium; rises as tenants grow unevenly. |
| Accountable decision-maker | Chief financial officer, with the head of AI platform and account owners. |
| Recommended first action | Publish showback statements by tenant using full attribution, before any billing. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F7 Cost Metering and Attribution; F8 Tenant and Identity Service; F6; X6. |

---

## 101.2 Diagnosis

### 101.2.1 What Different Units Do to Each Tenant

*Simulated result, from the code in 101.4.3. One month at assumption A1 (518,400 cases), tenant shares from [Chapter 60](060-forecast-outage-exceptions.md) (50%, 30%, 15%, 5%), and extra assumptions: direct cost per case of 2.0 units scaled by tenant (A 0.9, B 1.0, C 1.2, D 1.5, reflecting case mix, language and review rates); correct-resolution rates 0.96, 0.95, 0.93, 0.90; shared platform cost 60,000 units; a dedicated isolation tier for D costing 20,000 units. Total cost 1,121,984 units.*

| Tenant | Full attribution | Flat per case | Difference | Flat per successful resolution | Difference |
| :--- | :--- | :--- | :--- | :--- | :--- |
| A | 496,560 | 560,992 | +13% | 567,196 | +14% |
| B | 329,040 | 336,595 | +2% | 336,772 | +2% |
| C | 195,624 | 168,298 | −14% | 164,841 | −16% |
| D | 100,760 | 56,099 | −44% | 53,175 | −47% |

All three methods recover the same total. They distribute it very differently. A flat price makes the largest, simplest tenant subsidize the smallest, most expensive one, which is exactly the incident's dispute. A flat price per successful resolution makes the subsidy slightly larger, because the expensive tenant also has lower correctness.

### 101.2.2 What the Unit Rewards

| Unit | What the tenant controls | What it encourages | Problem |
| :--- | :--- | :--- | :--- |
| Per token | Little: prompts and design are the platform's | Pressure on the platform team, not the tenant | Charges tenants for things they cannot change |
| Flat per case | Volume | Simple to understand | Cross-subsidy by case mix |
| Rate card per case type | Volume and case mix | Prices reflect what cases cost | Needs case types tenants recognize |
| Per successful resolution | Volume | Platform carries quality risk | Platform bears cost of its own errors, which can be a feature |
| Reserved capacity fee | Reservations, isolation tier | Tenants pay for guarantees they asked for | Must be priced from real cost |

The unit should be something the tenant controls and recognizes: their cases, by type, and the guarantees they bought. Tokens are an internal efficiency measure ([Chapter 100](100-token-spend-faster-than-volume.md)), not a customer-facing unit.

### 101.2.3 Reserved and Dedicated Costs

Some costs exist because a tenant asked for a guarantee: a dedicated isolation tier, a P1 capacity reservation, a region ([Chapter 53](053-data-outside-region.md)). Those are fixed costs incurred for that tenant whether or not it uses them, and averaging them into a per-case price hides them. They are billed as fixed fees to the tenant that requested them.

### 101.2.4 Competing Explanations for Tenant Disputes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Cross-subsidy** | Unit ignores cost differences | Full attribution vs proposed price per tenant | F7 |
| **Opaque allocation** | Tenants cannot check the numbers | Statement detail | Statement template |
| **Unit outside tenant control** | Per-token charging | Tenant complaints about platform changes | Account owners |
| **Quality not reflected** | Tenant pays for platform errors | Remediation cost by tenant | F7, F6 |

### 101.2.5 Evidence Query

```sql
-- Full attribution by tenant for a month, with case counts and success
SELECT c.tenant_id,
       count(*) AS cases,
       sum(CASE WHEN c.resolved_correctly THEN 1 ELSE 0 END) AS successful,
       sum(c.cost_direct) AS direct,
       sum(c.cost_shared_allocated) AS shared,
       coalesce(max(f.fixed_fees), 0) AS fixed_fees,
       sum(c.cost_direct) + sum(c.cost_shared_allocated) + coalesce(max(f.fixed_fees), 0) AS full_cost
FROM f7_case_costs c
LEFT JOIN f7_tenant_fixed_fees f ON f.tenant_id = c.tenant_id AND f.month = :month
WHERE c.month = :month
GROUP BY c.tenant_id;
```

---

## 101.3 Prescriptive Solution

### 101.3.1 Immediate Containment

1. Publish showback statements per tenant using full attribution, with methods explained.
2. Defer billing until two months of statements have been reviewed with tenants.
3. Identify fixed costs incurred for specific tenants.

### 101.3.2 Durable Fix: A Rate Card Plus Fixed Fees

**1. Showback first, then chargeback.** Statements are published for at least two cycles before any money moves, so tenants and finance agree on the numbers.

**2. Variable unit: a rate card per case type.** Each case type (for example, single-parcel delay, multi-parcel delay, policy exception) has a price per resolved case, set from its measured full cost per successful resolution ([Chapter 98](098-cost-of-one-resolution.md)), reviewed quarterly.

**3. Fixed fees for guarantees.** Dedicated isolation tiers, P1 reservations and regional deployments are billed as monthly fees to the tenant that requested them, priced from their cost.

**4. Shared platform cost in the rate card.** Shared costs are allocated by declared drivers ([Chapter 98](098-cost-of-one-resolution.md)) and included in case-type prices, so tenants see one variable price.

**5. Quality risk stays with the platform.** Remediation for platform errors is a platform cost, included in prices through the rate card's success-based basis, not billed to the tenant case by case. This gives the platform an incentive to reduce errors.

**6. Statements reconcile.** Each tenant statement lists cases by type, prices, fixed fees, and totals. The sum of tenant charges plus platform-retained costs reconciles to F7 metered cost and to invoices ([Chapter 98](098-cost-of-one-resolution.md)).

```mermaid
flowchart LR
    F7[("F7 full attribution<br/>by case, type, tenant")] --> RC["Rate card per case type<br/>from cost per successful resolution"]
    F7 --> FF["Fixed fees<br/>isolation tier, reservations, region"]
    RC --> ST["Tenant statement<br/>cases x price + fixed fees"]
    FF --> ST
    ST --> TEN["Tenant"]
    ST --> REC["Reconciliation<br/>statements + retained = F7 = invoices"]
    INV["Invoices"] --> REC
```

**Figure 101.1 Chargeback model.**

### 101.3.3 The Illustrative Month Under the Rate Card

*Calculated expectation, illustrative, extra assumptions: direct cost per case by type of 1.6 (single-parcel delay), 2.4 (multi-parcel delay) and 3.4 (policy exception) units; case-type mixes of 80/15/5% for tenant A, 65/25/10% for B, 50/30/20% for C and 30/35/35% for D.*

| Tenant | Direct cost per case, full attribution (101.2.1) | Average rate-card price per case | Gap |
| :--- | :--- | :--- | :--- |
| A | 1.80 | 1.81 | +1% |
| B | 2.00 | 1.98 | −1% |
| C | 2.40 | 2.20 | −8% |
| D | 3.00 | 2.51 | −16% |

Pricing by case type closes most of the cross-subsidy for A and B, and much of it for C and D. The remaining gap for C and D comes from differences within a case type, such as language effects on tokens and higher review rates. Whether to price those separately (a language surcharge, or a tenant-specific factor reviewed yearly) is a commercial decision; the statement method records it with its evidence. Tenant D's dedicated tier (20,000 units) is a fixed fee either way, which removes the largest single part of its subsidy under the flat price.

### 101.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Rate card complexity | More prices than a flat rate | Few case types; published method |
| Platform bears quality risk | Platform absorbs remediation | Incentive aligned with quality |
| Quarterly price review | Prices change | Notice period; caps on change |
| Showback period | Delay before recovery | Prevents disputes that delay longer |

### 101.3.5 Residual Risk

- Case types may not capture all cost differences; persistent within-type differences need review.
- Tenants may shift volume to cheaper case types through classification; classification is a platform decision, audited.
- Prices set from past costs lag efficiency improvements ([Chapter 100](100-token-spend-faster-than-volume.md)); review cadence limits the lag.

### 101.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Internal business units, no billing | Showback only; same statements. |
| External clients under contract | Contract terms set the unit; rate card informs pricing. |
| One dominant tenant | Fixed allocation may be simpler; still report full attribution. |

### 101.3.7 The Decision Leadership Must Make

1. **Choose the chargeback model**: rate card per case type plus fixed fees for guarantees.
2. **Decide who carries quality risk** (recommended: the platform).
3. **Approve the showback period** and the reconciliation requirement.

---

## 101.4 Engineering Execution

### 101.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Full attribution by tenant and case type | Platform team (F7) |
| 2 | Fixed-cost register by tenant | Finance; platform team |
| 3 | Rate card computation | Finance |
| 4 | Statement generation | Platform team |
| 5 | Reconciliation | Finance; platform team |
| 6 | Tenant review cycle | Account owners |

### 101.4.2 Chargeback Configuration

```yaml
chargeback:
  mode: showback        # switch to chargeback after two reviewed cycles
  variable:
    unit: resolved_case
    priced_by: case_type
    basis: cost_per_successful_resolution_trailing_quarter
    case_types: [single_parcel_delay, multi_parcel_delay, policy_exception]
    includes: [direct, shared_allocated, remediation_platform_errors]
  fixed_fees:
    - {kind: dedicated_isolation_tier, tenant: tenant_d, basis: actual_cost}
    - {kind: p1_reservation, basis: reserved_capacity_cost}
    - {kind: regional_deployment, basis: actual_cost}
  review:
    price_change_notice_days: 30
    max_quarterly_change: 0.15
  reconciliation:
    statements_plus_retained_equals: f7_total
    f7_total_vs_invoices_tolerance: 0.02
```

### 101.4.3 Statement Comparison Code

```python
"""Tenant statements under three chargeback units (normalized units, illustrative)."""

CASES = 518_400                                   # one month at A1
SHARE = {"A": 0.50, "B": 0.30, "C": 0.15, "D": 0.05}   # tenant shares (Chapter 60)
# relative direct cost per case by tenant (assumption): mix, language, review rates differ
REL = {"A": 0.90, "B": 1.00, "C": 1.20, "D": 1.50}
CORRECT = {"A": 0.96, "B": 0.95, "C": 0.93, "D": 0.90}
BASE_DIRECT = 2.0                                  # units per case at relative cost 1.0
SHARED = 60_000                                    # platform shared costs (assumption)
DEDICATED = {"D": 20_000}                          # dedicated isolation tier for D (assumption)

cases = {t: CASES * s for t, s in SHARE.items()}
direct = {t: cases[t] * BASE_DIRECT * REL[t] for t in SHARE}
total = sum(direct.values()) + SHARED + sum(DEDICATED.values())

# 1) full attribution: direct + shared by case share + dedicated to owner
full = {t: direct[t] + SHARED * SHARE[t] + DEDICATED.get(t, 0) for t in SHARE}
# 2) flat price per case
per_case = {t: total / CASES * cases[t] for t in SHARE}
# 3) flat price per successful resolution
succ = {t: cases[t] * CORRECT[t] for t in SHARE}
per_succ = {t: total / sum(succ.values()) * succ[t] for t in SHARE}

print(f"total cost {total:,.0f}")
for t in SHARE:
    print(f"tenant {t}: full {full[t]:>9,.0f}  per-case {per_case[t]:>9,.0f} ({per_case[t]/full[t]-1:+.0%})  "
          f"per-success {per_succ[t]:>9,.0f} ({per_succ[t]/full[t]-1:+.0%})")
print(f"sums: full {sum(full.values()):,.0f}, per-case {sum(per_case.values()):,.0f}, per-success {sum(per_succ.values()):,.0f}")
```

### 101.4.4 Statement Layout

| Line | Quantity | Price | Amount |
| :--- | :--- | :--- | :--- |
| Single-parcel delay, resolved | Count from F7 | Rate card | Quantity × price |
| Multi-parcel delay, resolved | Count | Rate card | Quantity × price |
| Policy exception, resolved | Count | Rate card | Quantity × price |
| Dedicated isolation tier | 1 month | Fixed fee | Fee |
| P1 reservation | Reserved capacity | Fixed fee | Fee |
| **Total** | | | Sum |
| Reference: cases handled, success rate, cost method version | | | |

### 101.4.5 Monthly Statement Cycle

```mermaid
sequenceDiagram
    autonumber
    participant F7 as F7 Cost
    participant FIN as Finance
    participant AO as Account owners
    participant TEN as Tenants
    F7->>FIN: full attribution by tenant and case type
    FIN->>FIN: apply rate card and fixed fees
    FIN->>F7: reconciliation check
    FIN->>AO: statements
    AO->>TEN: statements with method
    TEN->>AO: questions or disputes with case references
    AO->>FIN: resolution recorded
```

**Figure 101.2 Statement cycle.**

### 101.4.6 Runbook: Tenant Dispute

1. Obtain the disputed lines and case references.
2. Recompute the tenant's cases from F7 meter records.
3. Check case-type classification for the disputed cases.
4. Correct and reissue if an error is found; otherwise explain the method with evidence.
5. Record the dispute and outcome; review method if disputes cluster.

---

## 101.5 Verification

### 101.5.1 Reproducible Test

1. Generate statements for a month; reconcile to F7 and invoices.
2. Recompute a sample of tenant lines from meter records.
3. Run two showback cycles; record tenant questions and corrections.

### 101.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Tenant statements plus retained costs equal F7 total | Exactly |
| F7 total vs invoices | Within tolerance ([Chapter 98](098-cost-of-one-resolution.md)) |
| Sample recomputation | Matches |
| Fixed fees traceable to costs | 100% |
| Showback cycles before billing | At least two |

### 101.5.3 Sign-Off Evidence

- Statements and reconciliation report.
- Sample recomputation.
- Showback review records with tenants.

### 101.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Reconciliation difference | Any |
| Disputes per tenant | Above one per quarter |
| Within-type cost differences by tenant | Persistently above 20% |
| Case-type classification changes | Audited monthly |

### 101.5.5 What the Test Does Not Prove

Reconciliation proves that statements add up to real cost. It does not prove that the rate card is fair or that it creates the right incentives; those are commercial judgments. Disputes, volume shifts between case types, and tenant behavior after billing starts are the evidence for revisiting them.

---

## 101.6 Leadership Directive

> **Directive: tenants pay for their resolved cases by type and for the guarantees they requested, on statements that reconcile to metered cost and invoices.**
>
> **Owner:** Chief financial officer, with the head of AI platform and account owners.
>
> **Deliver:** showback statements now; rate card, fixed-fee register and reconciled chargeback after two reviewed cycles.
>
> **Evidence to bring to review:** statements, reconciliation, disputes and their resolution.
>
> **Escalate immediately if:** statements do not reconcile; a tenant is charged for costs it cannot influence; or fixed costs for a tenant's guarantees are hidden in shared prices.
