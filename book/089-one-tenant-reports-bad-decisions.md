# Chapter 89. One Tenant Reports Bad Decisions No One Else Sees

> **Context in brief.** The Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) serves several tenants: business units or client organizations with their own configuration, data sources and policies, managed through the **F8 Tenant and Identity Service**. Quality measured in aggregate, as in Chapters [82](082-agent-up-but-quietly-wrong.md) and [87](087-page-someone-for-wrong-answer.md), is dominated by the largest tenants. This chapter shows how a regression confined to one small tenant disappears in the aggregate, and requires tenant- and cohort-segmented views in the **F5 Telemetry and Trace Store** and F4 sampling, so that a seeded single-tenant regression is detected.

---

## 89.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The smallest tenant on the platform, about 5% of volume, reported that remedies for its customers had become inconsistent. The platform team checked the correctness dashboard: the error rate was within objective, essentially unchanged. The action-mix alerts were quiet. The tenant's account owner escalated twice before an engineer filtered the sampled reviews by tenant and found only a handful of reviews from that tenant in the past week, several of them wrong. The cause was a change in the tenant's own order system: a field the adapter relied on had changed meaning for that tenant only ([Chapter 32](032-order-api-changed-old-way.md)). Aggregate quality had moved by a fraction of a percentage point.

| Item | Detail |
| :--- | :--- |
| Symptom | One tenant's decision quality degrades while aggregate views look normal. |
| Expected behavior | Per-tenant and per-cohort views, with enough samples per tenant, detect a single-tenant regression. |
| Observed behavior | Aggregate dashboards; proportional sampling gave the small tenant about 10 reviews a day. |
| Business exposure | Client trust and contract risk; the tenant detects the problem before the platform does. |
| Urgency | High for platforms that serve external or business-unit tenants. |
| Accountable decision-maker | Head of AI platform, with account owners. |
| Recommended first action | Set a minimum review sample per tenant; add per-tenant views. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F5 Telemetry and Trace Store; F8 Tenant and Identity Service; F4 Evaluation Service; X9 adapters. |

---

## 89.2 Diagnosis

### 89.2.1 Dilution in the Aggregate

*Calculated expectation, illustrative, using the tenant shares from [Chapter 60](060-forecast-outage-exceptions.md) (50%, 30%, 15% and 5%), a normal error rate of 2%, and an extra assumption that the smallest tenant's error rate rises to 12%. Code in 89.2.3.*

| View | Error rate before | Error rate after |
| :--- | :--- | :--- |
| Smallest tenant | 2% | 12% |
| Aggregate | 2.0% | 2.5% |

A six-fold regression for one tenant moves the aggregate by half a percentage point. [Chapter 82](082-agent-up-but-quietly-wrong.md)'s sampled review at 200 a day expects 8 errors in two days at 2% and 10 at 2.5%; that difference is well inside normal variation. The aggregate is the wrong place to look.

### 89.2.2 Why Proportional Sampling Is Not Enough

Proportional sampling gives the smallest tenant 5% of 200 reviews, 10 a day. Detecting its regression from those reviews takes about a week (89.2.3). A minimum sample per tenant changes that.

### 89.2.3 Detection With Per-Tenant Sampling

*Calculated expectation, illustrative. Poisson approximation; the false-alarm budget of 2.5% is divided across the 4 tenants, so each tenant's alert is set at a false-alarm probability of at most about 0.6%.*

| Reviews per day for the tenant | Window | Expected errors, normal vs regressed | Alert threshold | False alarm | Detection probability |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 10 (proportional) | 1 day | 0.2 vs 1.2 | 3 | 0.0011 | 0.12 |
| 10 | 3 days | 0.6 vs 3.6 | 4 | 0.0034 | 0.48 |
| 10 | 7 days | 1.4 vs 8.4 | 6 | 0.0032 | 0.84 |
| 30 (minimum) | 1 day | 0.6 vs 3.6 | 4 | 0.0034 | 0.48 |
| 30 | 3 days | 1.8 vs 10.8 | 7 | 0.0026 | 0.91 |
| 30 | 7 days | 4.2 vs 25.2 | 11 | 0.0041 | 1.00 |

```python
"""Single-tenant regression: aggregate dilution and per-tenant detection (Poisson approximation)."""
import math


def sf(k, mu):
    return 1.0 - sum(math.exp(-mu) * mu**i / math.factorial(i) for i in range(k))


SHARES = {"A": 0.50, "B": 0.30, "C": 0.15, "D": 0.05}   # tenant shares (Chapter 60)
BASE, BAD = 0.02, 0.12                                  # tenant D error rate before and after
agg_after = sum(sh * (BAD if t == "D" else BASE) for t, sh in SHARES.items())
print(f"aggregate error rate: {BASE:.3f} -> {agg_after:.3f}")
print(f"tenant D reviews per day if sampled proportionally from 200: {200 * SHARES['D']:.0f}")

TENANTS, ALPHA = 4, 0.025
for per_day in (10, 30):
    for days in (1, 3, 7):
        n = per_day * days
        mu0, mu1 = n * BASE, n * BAD
        t = next(k for k in range(1, 500) if sf(k, mu0) <= ALPHA / TENANTS)
        print(f"{per_day}/day x {days} d: expected {mu0:.1f} vs {mu1:.1f}, alert >= {t}, "
              f"false alarm {sf(t, mu0):.4f}, detect {sf(t, mu1):.2f}")
```

With a minimum of 30 reviews a day, a regression of this size is detected within about three days with probability 0.91. The extra cost is 20 reviews a day for this tenant; overall review volume rises by about 10%, or the larger tenants' samples are reduced, since they have more than they need for their own detection.

### 89.2.4 Tenant-Specific Causes

Single-tenant regressions have characteristic causes, which is why tenant is the first segment to check.

| Cause | Why it affects one tenant |
| :--- | :--- |
| Tenant's own source system changed | Adapters (X9) differ per tenant; field meaning changed for one ([Chapter 32](032-order-api-changed-old-way.md)) |
| Tenant configuration or policy override | Behavior bundle includes tenant-specific settings (F3) |
| Tenant content (policy documents, notices) | Retrieval corpus per tenant (X7) |
| Tenant language or locale | Model behavior differs by language |
| Tenant isolation tier | Dedicated resources with different versions or limits ([Chapter 52](052-cached-answer-wrong-tenant.md)) |
| Tenant case mix | Different exception types from other tenants |

### 89.2.5 Beyond Tenants: Cohorts

The same dilution hides regressions in any small cohort: one region, one language, one channel, one product line, one customer segment ([Chapter 45](045-segments-get-worse-remedies.md)). The platform cannot sample every combination. It samples by tenant (contractual accountability) with minimums, and computes automated signals (action mix, check failures, reversals) by a fixed list of cohorts, because those signals cover 100% of decisions.

| Segment | Sampled review minimum | Automated signals |
| :--- | :--- | :--- |
| Tenant | Yes (30 a day) | Yes |
| Region | Through tenant and stratification | Yes |
| Language | When a tenant serves several | Yes |
| Channel | No | Yes |
| Customer segment | Periodic fairness review ([Chapter 45](045-segments-get-worse-remedies.md)) | Yes |

### 89.2.6 Multiple Comparisons

Alerting on many segments multiplies false alarms. With 4 tenants and, say, 20 cohort signals each, a per-signal false-alarm rate that is fine for one signal produces frequent noise in total. The platform divides its false-alarm budget across signals (as in 89.2.3), requires an alert to persist across two windows before paging, and routes cohort alerts to tickets unless they affect P1 cases or a tenant's contractual objective.

### 89.2.7 Evidence Query

```sql
-- Sampled-review correctness by tenant, with sample sizes
SELECT r.tenant_id,
       count(*) AS reviewed,
       sum(CASE WHEN NOT r.judged_correct THEN 1 ELSE 0 END) AS errors,
       avg(CASE WHEN r.judged_correct THEN 1.0 ELSE 0.0 END) AS correct_rate
FROM f4_sampled_reviews r
WHERE r.decided_ts > now() - interval '7 days'
GROUP BY r.tenant_id
ORDER BY correct_rate;
```

---

## 89.3 Prescriptive Solution

### 89.3.1 Immediate Containment

1. Review all of the affected tenant's decisions in the suspect period through triage ([Chapter 88](088-model-prompt-data-or-tool.md)).
2. Fix the adapter; remediate affected decisions ([Chapter 77](077-undo-yesterdays-decisions.md)).
3. Raise the tenant's review sample to the minimum immediately.

### 89.3.2 Durable Fix: Segmented Quality by Design

**1. Tenant is a required dimension** of every quality metric, from the K6 `tenant_id` attribute ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)).

**2. Minimum review sample per tenant**, set so that the regression size the platform commits to detecting is found within the agreed time.

**3. Per-tenant objectives.** Each tenant has a correctness objective (which may be contractual) and its own error budget ([Chapter 82](082-agent-up-but-quietly-wrong.md)).

**4. Cohort signals** for automated metrics on a defined cohort list, with persistence rules and a divided false-alarm budget.

**5. Tenant-facing quality report.** Each tenant sees its own correctness, sample size and open issues. A tenant that can see its own numbers reports problems with evidence, and earlier.

**6. Tenant change awareness.** Tenant source-system changes are registered ([Chapter 32](032-order-api-changed-old-way.md) contract tests per tenant adapter), so a tenant-side change is a known event in triage.

```mermaid
flowchart LR
    D["Decisions with tenant_id<br/>and cohort attributes"] --> S["Stratified sampler<br/>min 30 per tenant per day"]
    D --> AU["Automated signals<br/>by tenant and cohort"]
    S --> R["Reviewers"]
    R --> T["Per-tenant correctness<br/>and error budget"]
    AU --> C["Cohort alerts<br/>persistence, divided budget"]
    T --> TR["Tenant quality report"]
    T --> AL["Tenant burn alert<br/>to quality on-call"]
    C --> AL
```

**Figure 89.1 Segmented quality measurement.**

### 89.3.3 Treating a Tenant Report as Evidence

In the incident, the tenant's report was escalated twice before anyone looked at tenant-level data, partly because the aggregate dashboard seemed to contradict it. A tenant report is evidence from a segment the platform may be under-measuring, and the response should be designed accordingly.

| Step | Within | Action |
| :--- | :--- | :--- |
| Acknowledge | 1 business hour | Account owner confirms receipt and the case identifiers |
| Segment | Same day | Quality on-call opens the tenant view; reviews the reported cases and a fresh sample of 30 |
| Classify | 1 business day | Regression, known limitation, or no issue found, with evidence |
| Respond | 2 business days | Account owner reports the classification and next steps to the tenant |

The aggregate view is never an acceptable answer to a tenant report. If the tenant's own sample does not show a problem, the response says so with the sample size and confidence interval, and the reported cases are reviewed individually.

### 89.3.4 Very Small Tenants

*Calculated expectation, illustrative.* A tenant with 50 consequential decisions a day cannot supply 30 random reviews a day without reviewing most of its decisions. At that scale, sampling gives way to reviewing all consequential decisions for the first weeks after onboarding and after each tenant-side change, then a fixed share. The onboarding contract should state which regime applies, because it determines what the platform can promise to detect.

### 89.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Minimum per-tenant samples | More reviews, or fewer for large tenants | Large tenants are over-sampled for their own needs |
| Per-tenant objectives | More budgets to track | Same machinery as [Chapter 82](082-agent-up-but-quietly-wrong.md) |
| Tenant-facing reports | Exposure of quality data | Tenant sees only its own data (F8 isolation) |
| Cohort alert discipline | Some cohort regressions only ticketed | P1 and contractual cohorts page |

### 89.3.6 Residual Risk

- Very small tenants (below a few cases a day) cannot be measured reliably by sampling; they need review of all consequential decisions or contract terms that reflect it.
- Cohorts not on the list are not watched; adding a cohort needs a reason.
- Tenant-facing reports create pressure to explain normal variation; reports should show confidence intervals.

### 89.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Single tenant | Segment by cohort only. |
| Tenants with contractual quality terms | Sample sizes set by the contract's detection needs. |
| Highly similar tenants | Pool for detection; still report per tenant. |

### 89.3.8 The Decision Leadership Must Make

1. **Require per-tenant measurement**, with minimum samples, as a condition of onboarding a tenant.
2. **Approve tenant-facing quality reports.**
3. **Set the regression size and time** the platform commits to detecting per tenant.

---

## 89.4 Engineering Execution

### 89.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Tenant dimension in all quality metrics | Evaluation team; observability team |
| 2 | Stratified sampler with per-tenant minimums | Evaluation team |
| 3 | Per-tenant budgets and alerts | Evaluation team |
| 4 | Cohort signal list and alert rules | Observability team |
| 5 | Tenant quality report | Platform team; account owners |
| 6 | Per-tenant adapter contract tests | Tool gateway team |

### 89.4.2 Sampling and Alert Configuration

```yaml
segmented_quality:
  sampling:
    total_per_day: 220
    min_per_tenant_per_day: 30
    allocation: max(min_per_tenant, proportional)
  tenant_objectives:
    default: {correct_rate: 0.98, window_days: 28}
    overrides_from_contract: true
  tenant_alert:
    window_days: 3
    false_alarm_budget_total: 0.025
    divide_across: tenants
  cohorts:
    list: [region, language, channel, product_line]
    signals: [action_mix, check_failure_rate, reversal_rate_7d]
    persistence_windows: 2
    route: ticket
    page_if: [affects_p1, contractual_cohort]
  tenant_report:
    frequency: weekly
    contents: [correct_rate, sample_size, confidence_interval, open_issues]
```

### 89.4.3 Stratified Allocation

```python
"""Allocate daily reviews: proportional, with a per-tenant minimum."""


def allocate(total, shares, minimum):
    alloc = {t: max(minimum, round(total * s)) for t, s in shares.items()}
    excess = sum(alloc.values()) - total
    # take excess from tenants above their minimum, largest first
    for t in sorted(alloc, key=lambda k: -alloc[k]):
        if excess <= 0:
            break
        cut = min(excess, alloc[t] - minimum)
        alloc[t] -= cut
        excess -= cut
    return alloc


print(allocate(220, {"A": 0.50, "B": 0.30, "C": 0.15, "D": 0.05}, 30))
```

With 220 reviews and a minimum of 30, the allocation is A 91, B 66, C 33 and D 30, compared with 110, 66, 33 and 11 under proportional sampling.

### 89.4.4 Tenant Report Flow

```mermaid
sequenceDiagram
    autonumber
    participant F4 as F4 Evaluation
    participant F8 as F8 Tenant service
    participant AO as Account owner
    participant TEN as Tenant
    participant ONC as Quality on-call
    F4->>F8: per-tenant metrics, isolated by tenant
    F8->>AO: weekly report per tenant
    AO->>TEN: report with confidence interval
    TEN->>AO: issue with case identifiers
    AO->>ONC: quality report (Chapter 87 channel)
```

**Figure 89.2 Tenant report and feedback.**

### 89.4.5 Runbook: Single-Tenant Quality Report

1. Open the tenant's sampled reviews and automated signals for the period.
2. Check tenant-specific changes: adapter contract tests, tenant configuration, content, source-system notices.
3. Triage per [Chapter 88](088-model-prompt-data-or-tool.md) using tenant cases.
4. Fix, remediate, and report back to the tenant through the account owner.
5. Review whether the platform's detection should have found it first; adjust minimums or signals.

---

## 89.5 Verification

### 89.5.1 Reproducible Test

1. Seed a regression for one small tenant only (for example, alter its adapter mapping in a shadow environment so its error rate rises to about 12%).
2. Run sampling and alerting as configured.
3. Measure time to tenant alert; confirm the aggregate view does not alert and the tenant view does.

### 89.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Seeded single-tenant regression | Detected by per-tenant view within 3 days |
| Per-tenant minimum reviews | Met daily for every tenant |
| Quality metrics with tenant dimension | 100% |
| Tenant report delivered | Weekly, per tenant |

### 89.5.3 Sign-Off Evidence

- Seeded regression test report.
- Sampling allocation records.
- Sample tenant reports.

### 89.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Tenant below minimum reviews | Any day |
| Tenant burn alert | Per [Chapter 82](082-agent-up-but-quietly-wrong.md) policy |
| Issues reported by tenants before detection | Any; review |
| Cohort alerts persisting | Ticket |

### 89.5.5 What the Test Does Not Prove

The seeded regression is large and confined to one tenant. A smaller regression, or one that affects a cohort spread across tenants, may not be detected in three days. The test proves that the segmented machinery works; the choice of minimum samples and cohorts decides which regressions it can see, and that choice should be revisited whenever a tenant finds a problem first.

---

## 89.6 Leadership Directive

> **Directive: every tenant's decision quality is measured on its own, with enough samples to detect a regression before the tenant does.**
>
> **Owner:** Head of AI platform, with account owners.
>
> **Deliver:** per-tenant minimum samples and views now; per-tenant budgets, cohort signals and tenant reports within one quarter.
>
> **Evidence to bring to review:** per-tenant correctness and sample sizes, seeded test result, tenant-first reports.
>
> **Escalate immediately if:** a tenant reports a regression the platform has not detected; a tenant falls below its minimum sample; or a tenant's budget is exhausted.
