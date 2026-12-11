# Chapter 70. One Tenant's Surge Starved Everyone Else

> **Context in brief.** The Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) serves several tenants on shared capacity. The **F8 Tenant and Identity Service** holds each tenant's contract (K7), **X1 Event Ingress** admits their work, and the **X6 Model Gateway** spends their token budgets. [Chapter 68](068-accept-everything-or-shed-load.md) ordered work by deadline. This chapter shows that deadline ordering alone does not protect tenants from each other when one tenant's surge, or one tenant's configuration, floods the urgent class. It defines a tenant fairness policy of reservations, weighted shares and burst limits, and a noisy-neighbor test that proves each tenant's objective holds.

---

## 70.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The carrier outage hit Tenant A hardest: most of its parcels moved with the failed carrier. At the same time, Tenant A's integration had a configuration error that marked every delay exception as P1. Tenant A's arrivals rose to about 200 per minute, all claiming a two-hour deadline. The platform, correctly ordering by deadline, treated them all as urgent. Tenants B, C and D, whose own volumes were normal, saw their genuinely urgent cases wait in the same queues as Tenant A's flood. Only about half of their P1 cases were resolved within deadline. Their contracts promised far better, and their volumes were a small fraction of capacity.

| Item | Detail |
| :--- | :--- |
| Symptom | A single tenant's volume degraded service for all tenants. |
| Expected behavior | Each tenant receives at least its contracted share of each constrained resource when it needs it; no tenant can raise its own priority beyond contract; bursts are limited per tenant. |
| Observed behavior | One shared deadline-ordered queue; tenant-supplied priority trusted; no per-tenant burst limit. |
| Business exposure | Contract breaches with unaffected tenants; credits and penalties; loss of trust in the shared platform. |
| Urgency | High for multi-tenant platforms. |
| Accountable decision-maker | Head of platform engineering, with account owners for tenants. |
| Recommended first action | Add per-tenant reservations at each constrained stage, and cap the share of P1 a tenant may declare. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F8 Tenant and Identity Service; K7 Tenant Contract; X1; X6; X10; X9. |

---

## 70.2 Diagnosis

### 70.2.1 Simulated Comparison

*Simulated result, from the code in 70.4.2, a multi-tenant fluid model of the case path (agent 108.2 cases per minute, approval 6.67 per minute for 10% of cases, booking 57.1 cases per minute for 70% of cases). Tenant A's arrivals rise to the stated rate for 180 minutes with every case marked P1; Tenants B, C and D stay at their baseline shares of A1 (3.6, 1.8 and 0.6 per minute) with the A4 mix. Reservations are the contracted shares 50%, 30%, 15% and 5% of each stage's capacity, work-conserving. Values are the share of each tenant's P1 arrivals completed within two hours.*

| Tenant A rate (all P1) | Policy | Tenant A | Tenant B | Tenant C | Tenant D |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 114 per min | Global deadline order | 99.1% | 99.1% | 99.1% | 99.1% |
| 114 per min | Tenant reservations | 97.6% | 100.0% | 100.0% | 100.0% |
| 150 per min | Global deadline order | 83.6% | 82.9% | 82.9% | 82.9% |
| 150 per min | Tenant reservations | 76.0% | 100.0% | 100.0% | 100.0% |
| 200 per min | Global deadline order | 53.7% | 53.3% | 53.3% | 53.3% |
| 200 per min | Tenant reservations | 48.0% | 100.0% | 100.0% | 100.0% |
| 300 per min | Global deadline order | 27.9% | 27.5% | 27.5% | 27.5% |
| 300 per min | Tenant reservations | 25.5% | 100.0% | 100.0% | 100.0% |

Under global deadline order, every tenant's P1 attainment falls together: the flood shares its fate with everyone. With reservations, the other tenants are unaffected at every tested intensity, and Tenant A bears the consequences of its own surge. Tenant A's attainment is slightly lower with reservations because the other tenants' reserved capacity serves their P2 and P3 work ahead of Tenant A's P1 overflow; 70.3.4 discusses this trade-off.

### 70.2.2 Three Ways One Tenant Hurts Others

| Mechanism | Example | Control |
| :--- | :--- | :--- |
| Volume | Genuine surge concentrated in one tenant | Reservations and weighted shares |
| Priority inflation | Misconfiguration or gaming marks everything urgent | Per-tenant priority share caps; platform-side triage |
| Bursts | Batched delivery floods admission in seconds | Per-tenant burst limits at X1 |

### 70.2.3 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No per-tenant reservation** | Shared queue for all tenants. | Queue configuration. | X1, X10, X9, X6. |
| **Tenant-supplied priority trusted** | Priority inflation unchecked. | P1 share by tenant vs. history. | K1 priority by tenant. |
| **No burst limits** | Short floods dominate admission. | Per-second arrivals by tenant. | X1. |
| **Token budgets global** | One tenant consumes gateway capacity. | Tokens by tenant per minute. | X6, F7. |

### 70.2.4 Evidence Query

```sql
-- Per-tenant P1 share, arrivals and in-deadline attainment during the event
SELECT c.tenant_id,
       count(*) AS arrivals,
       avg((c.priority = 'P1')::int) AS p1_share,
       avg((c.resolved_at <= c.deadline_at AND c.outcome_correct)::int)
         FILTER (WHERE c.priority = 'P1') AS p1_in_deadline
FROM k1_cases c
WHERE c.created_at BETWEEN :start AND :end
GROUP BY c.tenant_id
ORDER BY arrivals DESC;
```

### 70.2.5 Why Deadline Order Was Not Enough

[Chapter 68](068-accept-everything-or-shed-load.md) showed that deadline order protects P1 cases in every scenario it tested. That result rested on an assumption that held there and fails here: P1 demand was 20% of arrivals, well within every stage's capacity. Deadline order is a policy for sharing capacity among cases whose urgency is honestly declared and whose urgent volume fits. When one tenant declares all of its cases urgent, or genuinely has more urgent work than the platform can serve, deadline order has nothing left to discriminate on: every case in the flood carries the same two-hour deadline as the other tenants' truly urgent cases, and they all wait together.

Fairness and priority answer different questions. Priority says which work matters most to the organization. Fairness says what each tenant is entitled to regardless of what other tenants do. A multi-tenant platform needs both, applied in that order of protection: each tenant's reserved share first, then deadline order within and across tenants for the rest.

---

## 70.3 Prescriptive Solution

### 70.3.1 Immediate Containment

1. Cap Tenant A's declared P1 share at its contracted level; re-triage the excess as P2 using platform rules.
2. Apply per-tenant reservations at approval and booking queues.
3. Tell Tenant A's account owner about the configuration error and its effect.

### 70.3.2 Durable Fix: Tenant Fairness Policy

**1. Reservations.** Each tenant has a reserved share of each constrained resource (agent stage tokens, approval capacity, booking quota), from its contract. When the tenant has work, it receives at least that share.

**2. Weighted sharing of the remainder.** Capacity not used by a tenant's reservation is shared among tenants with work, by weight and then by deadline. The system is work-conserving: no capacity idles while any tenant has work.

**3. Priority share caps.** Each tenant's contract states the maximum share of its arrivals that may be P1 (and P2). Above that, platform triage ([Chapter 68](068-accept-everything-or-shed-load.md)) decides priority, not the tenant's integration.

**4. Burst limits.** X1 limits each tenant's admission rate over short windows; excess is queued at X1 in deadline order within the tenant, not rejected.

**5. Budgets in X6 by tenant within priority.** Token buckets ([Chapter 65](065-token-rate-limit-twenty-percent.md)) are keyed by priority and tenant.

**6. Transparency.** Each tenant can see its own queue depth, attainment and deferred work; account owners see all tenants.

```mermaid
flowchart TD
    A["Arrivals by tenant"] --> B["X1 burst limit per tenant"]
    B --> C["Priority cap per tenant<br/>excess re-triaged"]
    C --> D{"Stage capacity allocation"}
    D --> R1["Reserved share per tenant<br/>A 50%, B 30%, C 15%, D 5%"]
    D --> R2["Unused share: weighted,<br/>then deadline order"]
    R1 --> S["Served"]
    R2 --> S
```

**Figure 70.1 Tenant fairness at each constrained stage.**

### 70.3.3 Reservation Sizing

*Calculated expectation, illustrative, using assumptions A1, A4 and A10, with the contracted shares above.* At the approval stage (6.67 per minute), Tenant B's 30% reservation is 2.0 approvals per minute. Its approval demand at baseline is 3.6 × 0.10 = 0.36 per minute, so even a tenfold surge in Tenant B (36 per minute) would leave its approvals within its reservation. Tenant D's 5% reservation is 0.33 approvals per minute against baseline demand of 0.06. Reservations sized to contracted shares are generous for small tenants at baseline, which is what makes them robust to others' surges. Because the policy is work-conserving, the unused reservation is not wasted: Tenant A uses it while the others do not need it.

### 70.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Reservations serve small tenants' lower priorities before a large tenant's urgent overflow | Tenant A's P1 attainment slightly lower (simulated: 48.0% vs. 53.7% at 200 per min) | Reserve by tenant and priority: reservations apply to P1 first |
| Priority caps | A tenant with a real urgent surge is capped | Caps reviewed per event; operations override with record |
| Burst limits | Slight admission delay | Queued, not rejected |
| Complexity | More configuration per tenant | Derived from K7 contracts |

### 70.3.5 Residual Risk

- Contracted shares that do not reflect real demand make reservations either wasteful or insufficient; shares are reviewed with account owners.
- A tenant at the limit of its reservation still suffers its own backlog; that tenant needs its own communication plan.
- Fairness at the platform does not help if a downstream partner limits per organization, not per tenant; quotas are allocated by tenant inside the scheduler ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)).

### 70.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Single tenant | Priority caps and burst limits still apply to integrations. |
| Tenants with regulatory deadlines | Their urgent work gets a protected class above reservations. |
| Very many small tenants | Group into tiers with tier-level reservations. |

### 70.3.7 The Decision Leadership Must Make

1. **Approve reservations and weights per tenant** from contracts.
2. **Approve priority share caps**: tenants cannot declare more urgency than their contract.
3. **Decide whether reservations protect P1 first** across tenants, or whole tenants regardless of priority.

---

## 70.4 Engineering Execution

### 70.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | K7 fields: share, weight, P1 cap, burst limit | Platform team; account owners |
| 2 | Per-tenant reservations in X10, X9 scheduler, X6 | Component teams |
| 3 | Priority cap and re-triage at X1 | Ingress team |
| 4 | Per-tenant burst limits at X1 | Ingress team |
| 5 | Tenant-visible dashboards | Telemetry team |
| 6 | Noisy-neighbor test | Platform team |

### 70.4.2 Simulation Code

```python
"""Noisy-neighbor simulation: global deadline order vs. tenant reservations (illustrative).

Stages as Chapter 61: agent 108.2/min, approval 6.67/min (10% of cases), booking 57.1/min (70% of cases).
Event: tenant-a arrivals jump to RATE per min for 180 min and its configuration marks every case P1.
Other tenants stay at baseline shares of A1 (tenant-b 3.6, tenant-c 1.8, tenant-d 0.6 per min) with the A4 mix.
Reservations: contracted shares 50/30/15/5 of each stage's capacity, work-conserving.
Output: share of each tenant's P1 outage-window arrivals completed within 120 minutes.
"""
from collections import defaultdict

CAP = {"agent": 108.23, "approval": 20 / 3, "booking": 60 / 1.05}
SHARE = {"tenant-a": 0.50, "tenant-b": 0.30, "tenant-c": 0.15, "tenant-d": 0.05}
DEADLINE = {"P1": 120, "P2": 1440, "P3": 4320}
MIX = {"P1": 0.2, "P2": 0.6, "P3": 0.2}


def arrivals(t, rate, outage=180):
    out = []
    if t < outage:
        out.append(("tenant-a", "P1", float(rate)))
    else:
        for p, s in MIX.items():
            out.append(("tenant-a", p, 6.0 * s))
    for ten, rate in (("tenant-b", 3.6), ("tenant-c", 1.8), ("tenant-d", 0.6)):
        for p, s in MIX.items():
            out.append((ten, p, rate * s))
    return out


def take(queue, amount, served):
    while queue and amount > 1e-9:
        item = queue[0]
        x = min(item[3], amount)
        served.append((item[0], item[1], item[2], x))
        amount -= x
        if x >= item[3] - 1e-12:
            queue.pop(0)
        else:
            item[3] -= x
    return amount


def serve(queue, cap, policy):
    queue.sort(key=lambda c: c[0] + DEADLINE[c[2]])   # earliest deadline first
    served = []
    if policy == "reserved":
        left = 0.0
        for ten, sh in SHARE.items():
            sub = [c for c in queue if c[1] == ten]
            rest = take(sub, cap * sh, served)
            left += rest
            queue[:] = [c for c in queue if c[1] != ten] + sub
            queue.sort(key=lambda c: c[0] + DEADLINE[c[2]])
        take(queue, left, served)
    else:
        take(queue, cap, served)
    return served


def run(policy, rate, horizon=1500, outage=180):
    q = {"agent": [], "approval": [], "booking": []}
    ok, arr = defaultdict(float), defaultdict(float)
    for t in range(horizon):
        for ten, p, amt in arrivals(t, rate, outage):
            q["agent"].append([t, ten, p, amt])
            if t < outage and p == "P1":
                arr[ten] += amt
        done = []
        for a, ten, p, amt in serve(q["agent"], CAP["agent"], policy):
            q["approval"].append([a, ten, p, amt * 0.10])
            q["booking"].append([a, ten, p, amt * 0.90 * 0.70])
            done.append((a, ten, p, amt * 0.90 * 0.30))
        for a, ten, p, amt in serve(q["approval"], CAP["approval"], policy):
            q["booking"].append([a, ten, p, amt * 0.70])
            done.append((a, ten, p, amt * 0.30))
        for a, ten, p, amt in serve(q["booking"], CAP["booking"], policy):
            done.append((a, ten, p, amt))
        for a, ten, p, amt in done:
            if a < outage and p == "P1" and t + 1 - a <= 120:
                ok[ten] += amt
    return {ten: ok[ten] / arr[ten] for ten in SHARE}


if __name__ == "__main__":
    for rate in (114, 150, 200, 300):
        for policy in ("global_deadline", "reserved"):
            print(rate, policy, {k: f"{100 * v:.1f}%" for k, v in run(policy, rate).items()})
```

### 70.4.3 Tenant Contract Fields

```yaml
tenant: tenant-b
fairness:
  reserved_share: 0.30
  weight: 3
  priority_caps: {P1: 0.30, P2: 0.70}
  burst_limit_per_10s: 50
  deferral_allowed: [P3]
objectives:
  P1_in_deadline_correct: 0.98
  P2_in_deadline_correct: 0.98
reporting:
  tenant_dashboard: true
```

### 70.4.4 Noisy-Neighbor Test

```mermaid
sequenceDiagram
    autonumber
    participant GEN as Generator
    participant X1 as X1 Admission
    participant PL as Case path with reservations
    participant MON as Per-tenant metrics
    GEN->>X1: tenant-a 200 per min all marked P1
    GEN->>X1: tenants b, c, d at baseline, A4 mix
    X1->>X1: burst limit, P1 cap for tenant-a, re-triage excess
    X1->>PL: admitted work
    PL->>PL: reservations per tenant at each stage
    PL->>MON: in-deadline correct by tenant and priority
    MON-->>GEN: every tenant within contract?
```

**Figure 70.2 Noisy-neighbor test.**

### 70.4.5 Runbook: One Tenant Dominating

1. Identify the tenant from per-tenant arrival and resource dashboards.
2. Check its declared priority share against its cap; confirm re-triage is active.
3. Confirm reservations at each stage; check other tenants' attainment.
4. Inform the tenant's account owner with numbers; agree on any temporary capacity they will pay for.
5. After the event, review shares and caps.

---

## 70.5 Verification

### 70.5.1 Reproducible Test

1. Run the noisy-neighbor test at tenant A rates of 150, 200 and 300 per minute, all marked P1.
2. Run with priority caps off and on.
3. Measure every tenant's in-deadline correct share by priority.

### 70.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Each other tenant's in-deadline objective during noisy-neighbor test | Within its contract |
| Declared P1 share above cap | Re-triaged, recorded |
| Work-conserving behavior | No idle capacity while any tenant has work |

### 70.5.3 Sign-Off Evidence

- Noisy-neighbor test results per tenant.
- Tenant fairness configuration derived from contracts.
- Re-triage records.

### 70.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Any tenant below objective while another exceeds its share | Any |
| Declared P1 share by tenant | Above cap |
| Burst limit activations by tenant | Sustained |

### 70.5.5 What the Test Does Not Prove

The test proves isolation for the stages modeled. Shared components outside the case path, such as the orchestrator's state store ([Chapter 71](071-case-database-bottleneck.md)) or telemetry pipelines, can still couple tenants under extreme load. Those components need their own per-tenant limits, or the capacity to absorb the largest tenant's surge without affecting others.

---

## 70.6 Leadership Directive

> **Directive: no tenant's surge or configuration can push another tenant below its contract; each tenant has a reserved share, a cap on declared urgency and a burst limit.**
>
> **Owner:** Head of platform engineering, with tenant account owners.
>
> **Deliver:** priority caps and stage reservations now; burst limits, tenant dashboards and noisy-neighbor test within one quarter.
>
> **Evidence to bring to review:** noisy-neighbor results per tenant, re-triage volumes and per-tenant attainment in real events.
>
> **Escalate immediately if:** any tenant falls below contract because of another tenant; a tenant's declared P1 share exceeds its cap; or reservations are disabled during a surge.
