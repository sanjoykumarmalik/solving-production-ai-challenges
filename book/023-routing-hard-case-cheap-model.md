# Chapter 23. Routing Sent a Hard Case to the Cheap Model

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X6 Model Gateway and Router** can send a harness step to one of several approved models, **F7 Cost Metering** attributes the cost, and **F4 Evaluation** measures quality. This chapter addresses a router that saved money on average by sending cases to a smaller model, and in doing so sent consequential, difficult cases to a model that could not handle them. It treats routing as a decision with asymmetric costs, evaluates the router itself, and defines escalation paths so that a wrong route is caught before it becomes a wrong action.

---

## 23.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

To reduce model spend, the platform team introduced a router for the remedy step. A lightweight classifier scored each case on predicted difficulty, and cases below a threshold went to a smaller, cheaper model. Offline, the smaller model matched the larger one on 94% of a sample, and the router sent about 70% of traffic to it. Spend on the remedy step fell sharply in the first month.

Sampled review in the second month found a concentration of errors on a particular kind of case: multi-shipment orders where one parcel was delayed and another had already been delivered, and the policy grants a partial remedy proportional to the delayed items. The router's difficulty features (text length, number of tool calls in the classification step, exception type) did not distinguish these cases from simple single-parcel delays, so most went to the small model, which tended to grant the full-order remedy. The errors were overpayments that were individually small and collectively larger than the month's model savings.

| Item | Detail |
| :--- | :--- |
| Symptom | Router cut spend, but errors concentrated on a slice the router could not recognize as hard. |
| Expected behavior | Routing decisions are evaluated by slice for the cost of wrong routes, not only for average agreement; uncertain or consequential cases go to the capable model; wrong routes are caught by validation and escalation. |
| Observed behavior | Router evaluated on overall agreement; no slice analysis; no escalation from the small model. |
| Business exposure | Systematic overpayment on a slice; savings measured in model spend while losses appeared in remedy spend. |
| Urgency | Medium-high. |
| Accountable decision-maker | Order exception workflow owner, with the head of platform engineering for router policy. |
| Recommended first action | Exclude the failing slice from small-model routing and remediate affected cases. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X6 Model Gateway and Router; F4 Evaluation Service; F7 Cost Metering; X4 Agent Harness. |

---

## 23.2 Diagnosis

### 23.2.1 Why Average Agreement Misled

An overall agreement of 94% says nothing about where the 6% falls. If disagreement is concentrated on a small slice where errors are costly, the router can be both "accurate" and harmful.

> **Illustrative arithmetic, labeled assumptions.** Suppose 10,000 remedy cases per month. The router sends 7,000 to the small model. Of those, 400 are multi-shipment partial-delay cases. If the small model is wrong on 60% of them, that is 240 wrong remedies. If each overpays by an average of 15 currency units, the loss is 3,600 units. If the small model saves 0.4 units per case in model cost compared with the large model, the routing saves 2,800 units. The router saved less than it lost, and neither number appeared on the same dashboard. All values here are assumptions chosen for illustration.

The lesson is structural: routing must be judged on **cost per successful resolution** ([Chapter 98](098-cost-of-one-resolution.md)), which includes the cost of wrong outcomes, not on model spend alone.

### 23.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Router features miss difficulty** | The features do not capture what makes a case hard. | Error-dense slice has router scores similar to easy cases. | Router logs joined with F4 labels. |
| **Router evaluated on average only** | No slice-level analysis of routed errors. | Router evaluation report lacks slice breakdown. | F4 reports. |
| **No escalation from the small model** | The small model never signals low confidence or hands off. | Small-model outputs on hard cases show no escalation path. | X4 harness; K3 records. |
| **No semantic checks** | Validation did not compare remedy scope with delayed items. | Overpayments passed validation. | X4 validation rules ([Chapter 22](022-invalid-json-one-in-two-hundred.md)). |
| **Savings and losses measured separately** | Model cost in F7, remedy cost in S6, never joined. | No dashboard combining them. | F7; S6. |
| **Slice appeared after router training** | Multi-shipment orders grew after the router was built. | Slice share over time. | S1 order data. |

### 23.2.3 Evidence Query

```sql
-- Errors and costs by route and slice for the remedy step
SELECT r.route_model,
       s.slice,
       count(*) AS cases,
       avg(CASE WHEN l.correct THEN 1.0 ELSE 0.0 END) AS accuracy,
       sum(c.cost_minor) AS model_cost_minor,
       sum(COALESCE(l.overpayment_minor, 0)) AS overpayment_minor
FROM x6_routes r
JOIN f4_labels l ON l.case_id = r.case_id AND l.step = 'decide-remedy'
JOIN case_slices s ON s.case_id = r.case_id
JOIN f7_costs c ON c.case_id = r.case_id AND c.step = 'decide-remedy'
WHERE r.step = 'decide-remedy'
  AND r.routed_at >= now() - interval '30 days'
GROUP BY 1, 2
ORDER BY overpayment_minor DESC;
```

The labels come from sampled review and evaluation; the query is only as good as the labeled sample. When the labeled sample is too small for a slice, that slice cannot be routed to the small model with confidence.

---

## 23.3 Prescriptive Solution

### 23.3.1 Immediate Containment

1. Route the failing slice to the large model by rule.
2. Identify and remediate affected decisions on the slice since the router went live ([Chapter 77](077-undo-yesterdays-decisions.md)).
3. Add a semantic check: the remedy amount must not exceed the value of the delayed items ([Chapter 22](022-invalid-json-one-in-two-hundred.md)).

### 23.3.2 Durable Fix: Routing With Asymmetric Costs and Escalation

**1. Route consequential steps conservatively.** A step's routing policy starts from consequence. Steps that only draft text for review can route aggressively; steps that decide money, eligibility or irreversible actions route to the small model only for slices where evaluation shows parity.

**2. Use allow-listed slices, not a global threshold.** Instead of "send everything below difficulty 0.4 to the small model," the router sends only cases in slices that have passed a parity test with enough labeled cases. New or unrecognized slices go to the capable model by default.

**3. Escalate from the small model.** The small-model path includes cheap checks that trigger escalation to the large model: validation or semantic failure ([Chapter 22](022-invalid-json-one-in-two-hundred.md)), disagreement with a deterministic expectation (for example, policy table lookup), or the model's own explicit "needs escalation" field when the schema provides one. Model self-reported confidence is treated as a weak signal and is never the only trigger ([Chapter 46](046-confident-and-wrong.md)).

**4. Evaluate the router as a component.** The router has its own evaluation: by slice, the share of cases routed small, the small model's accuracy on them, and the expected cost of errors. The router's threshold is set by expected total cost, including error cost, not by agreement rate.

**5. Join the cost views.** F7 reports model cost and S6-derived remedy cost per successful resolution by route, so savings and losses appear together.

```mermaid
flowchart TD
    IN["Remedy step"] --> CONS{"Step consequence<br/>class"}
    CONS -- "draft only" --> SMALLD["Small model"]
    CONS -- "decides money or action" --> SLICE{"Case slice on<br/>small-model allow list?"}
    SLICE -- "no or unknown" --> LARGE["Large model"]
    SLICE -- "yes" --> SMALL["Small model"]
    SMALL --> CHECK{"Validation, semantic checks,<br/>policy-table agreement,<br/>escalation field"}
    CHECK -- "all pass" --> OUT["Proceed to X9 policy check"]
    CHECK -- "any fail" --> LARGE
    LARGE --> OUT
```

**Figure 23.1 Routing policy for a consequential step.** The allow list, not a global score, decides which cases may use the small model, and the small-model path escalates on any failed check.

### 23.3.3 Setting the Allow List

A slice joins the allow list when a paired evaluation ([Chapter 20](020-prompt-edit-broke-forty.md)) on enough labeled cases shows that the small model, with its escalation checks, is not significantly worse than the large model, and when the expected error cost of routing small is lower than the model savings.

> **Decision rule, illustrative.** For slice *s*, let *n* be monthly volume, Δ*p* the observed difference in error rate between small and large models (after escalation), *E* the average cost of an error on the slice, and Δ*m* the model saving per case. Route the slice small only if *n* × Δ*m* > *n* × Δ*p* × *E*, that is, if Δ*m* > Δ*p* × *E*, and only when the paired test cannot detect a significant quality drop. With the incident's illustrative numbers, the small model was wrong on 60% of the slice, so Δ*p* was above 0.5 for any plausible large-model error rate. With *E* about 15 units, Δ*p* × *E* exceeded 7 units per case against a Δ*m* of 0.4 units, so the slice failed the rule by a wide margin.

| Slice | Labeled cases | Small vs large (paired) | Δp × E vs Δm | Decision |
| :--- | :--- | :--- | :--- | :--- |
| Single-parcel carrier delay, P3 | Example: 600 | No significant difference | Below | Allow |
| Single-parcel carrier delay, P1 | Example: 150 | Insufficient power | Not assessed | Large model |
| Multi-shipment partial delay | Example: 120 | Significantly worse | Far above | Large model |
| New exception type ([Chapter 47](047-new-exception-type-improvised.md)) | Example: 0 | Not tested | Not assessed | Large model |

The values in the table are examples of structure, not measurements.

### 23.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Smaller savings | Allow-list routing routes fewer cases small than a global threshold | Savings that survive error costs are real savings |
| Escalation cost | Escalated cases pay for both models | Escalation rate monitored; slices with high escalation leave the allow list |
| Labeling effort | Each slice needs labeled cases | Sampled review feeds labels ([Chapter 40](040-cannot-tell-agent-better.md)) |
| Router complexity | Slice detection must be reliable | Slices defined by deterministic case facts where possible |

### 23.3.5 Residual Risk

- Slices are defined by observable features; difficulty that no feature reveals remains a risk, mitigated by escalation checks and sampling.
- Allow-list decisions age as case mix changes; they need re-evaluation on a schedule.
- During surges, pressure to route more cases small for token capacity ([Chapter 65](065-token-rate-limit-twenty-percent.md)) can conflict with quality; that trade-off must be an explicit, pre-approved degradation mode.

### 23.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Errors are cheap and fully reversible | A global threshold with sampling may be acceptable. |
| Every consequential output is human-reviewed anyway | Routing affects reviewer workload more than error cost; measure override rates instead. |
| Small model is at parity across all slices on large evaluation sets | Broader allow list; continue sentinel monitoring ([Chapter 21](021-provider-updated-model.md)). |

### 23.3.7 The Decision Leadership Must Make

1. **Judge routing by cost per successful resolution**, including error costs, not by model spend.
2. **Approve consequence classes** for steps and the rule that consequential steps route small only on allow-listed slices.
3. **Pre-approve any surge-time routing degradation** and the slices it may touch.

---

## 23.4 Engineering Execution

### 23.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Rule-route failing slice; remediate | Platform team; workflow team |
| 2 | Semantic check on remedy scope | Workflow team |
| 3 | Slice definitions from case facts | Workflow team |
| 4 | Allow-list routing in X6 with default to large | Platform team |
| 5 | Escalation checks on small-model path | Workflow team with platform library |
| 6 | Router evaluation by slice with error cost | Platform team (F4) |
| 7 | Joined cost view (F7 with S6 outcomes) | Platform team (F7) |

### 23.4.2 Routing Policy Configuration

```yaml
# X6 routing policy for the remedy step (illustrative)
step: decide-remedy
consequence_class: decides_money
default_model: large-model-fixed-id
small_model: small-model-fixed-id
allow_list:
  - slice: single_parcel_carrier_delay
    priorities: [P3, P2]
    evidence: f4-report-2026-11-30-remedy-routing
    review_by: 2027-02-28
escalate_to_default_on:
  - validation_failure
  - semantic_failure
  - policy_table_disagreement
  - output_field: needs_escalation
max_escalation_rate_before_review: 0.15
surge_degradation:
  enabled: false        # requires workflow owner approval to enable
```

### 23.4.3 Router Decision and Escalation

```python
"""Allow-list router with escalation for a consequential step."""


def choose_route(case, policy, slice_of):
    if policy["consequence_class"] != "decides_money":
        return policy["small_model"]
    s = slice_of(case)
    for entry in policy["allow_list"]:
        if entry["slice"] == s and case["priority"] in entry["priorities"]:
            return policy["small_model"]
    return policy["default_model"]


def run_with_escalation(case, policy, slice_of, call, validate, policy_table):
    route = choose_route(case, policy, slice_of)
    result = call(route, case)
    if route == policy["default_model"]:
        return {"route": route, "result": result, "escalated": False}
    reasons = []
    ok, kind = validate(result, case)
    if not ok:
        reasons.append(kind)
    expected = policy_table(case)
    if expected is not None and result.get("remedy_type") != expected["remedy_type"]:
        reasons.append("policy_table_disagreement")
    if result.get("needs_escalation"):
        reasons.append("model_requested")
    if reasons:
        result = call(policy["default_model"], case)
        return {"route": policy["default_model"], "result": result,
                "escalated": True, "reasons": reasons}
    return {"route": route, "result": result, "escalated": False}
```

The route, escalation flag and reasons are written to the K5 and K3 records, so router quality can be evaluated from production data.

### 23.4.4 Rollout Controls and Recovery

```mermaid
sequenceDiagram
    autonumber
    participant WT as Workflow team
    participant F4 as F4 Evaluation
    participant X6 as X6 Router
    participant F7 as F7 Cost
    participant REV as Sampled review

    WT->>F4: propose slice for allow list
    F4-->>WT: paired result, error-cost estimate
    WT->>X6: add slice with review date (canary tenant)
    X6-->>F7: route, escalation and cost per case
    REV-->>F4: labels on routed cases
    F4-->>WT: slice accuracy and cost per successful resolution
    WT->>X6: widen to all tenants, or remove slice
```

**Figure 23.2 Adding a slice to the allow list.** Each slice is canaried and reviewed like a release.

Recovery: removing a slice from the allow list is a configuration release that takes effect for new cases immediately. Affected past decisions are found through K5 route records and remediated.

### 23.4.5 Defining Slices From Case Facts

The incident's router used features that described the text of a case, not its structure. Slices that drive routing should be defined from deterministic case facts that the harness already loads, because those facts are stable, explainable and testable.

| Slice attribute | Source | Example values |
| :--- | :--- | :--- |
| Exception type | Classification step output, verified against S9 event code | carrier_delay, lost_parcel, address_issue |
| Shipment count | S1 order lines and S3 fulfillment records | 1, 2–3, 4 or more |
| Delivery state mix | S2 and S9 tracking events | all delayed, partially delivered |
| Priority | K1 case | P1, P2, P3 |
| Order value band | S1 | Below, within, above approval limit |
| Customer contract type | S1 or F8 tenant configuration | Standard, contractual service level |

A slice key is the combination that matters for the step. For the remedy step, `exception_type × shipment_count × delivery_state_mix` would have separated the incident's slice from simple delays. Slice keys are versioned with the routing policy; a change to slice definitions invalidates allow-list evidence for the affected slices.

### 23.4.6 Runbook: Routed Error Spike

| Step | Action |
| :--- | :--- |
| 1 | Confirm the spike is on small-routed cases by comparing override and sampled error rates by route |
| 2 | Identify the slice; if it is allow-listed, remove it from the allow list (configuration release) |
| 3 | Check whether the small model's identifier or serving changed ([Chapter 21](021-provider-updated-model.md)) |
| 4 | Query K5 routes to bound affected decisions; start remediation ([Chapter 77](077-undo-yesterdays-decisions.md)) |
| 5 | Re-run the slice's paired evaluation before any re-admission |


---

## 23.5 Verification

### 23.5.1 Reproducible Test

1. **Slice routing test:** run labeled cases from each slice through the router and confirm routes match the policy; unknown slices go to the default.
2. **Escalation test:** feed the small-model path outputs that fail each escalation check; confirm escalation and recorded reasons.
3. **Cost-inclusive evaluation:** for each allow-listed slice, compute expected cost per successful resolution for small and large routes from the labeled sample, including error costs; confirm the small route is lower.

### 23.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Consequential cases routed small outside allow list | Zero |
| Escalation on failed checks | 100% in test |
| Allow-listed slices with current evidence and review date | 100% |
| Cost per successful resolution on allow-listed slices | Small route lower than large route, including error cost |
| Error rate on allow-listed slices (sampled) | Not significantly worse than large-model baseline |

### 23.5.3 Sign-Off Evidence

- Router evaluation by slice with error-cost estimates.
- Escalation test results.
- Joined cost dashboard showing model and remedy cost per successful resolution by route.

### 23.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Escalation rate by slice | Above `max_escalation_rate_before_review` |
| Override rate on small-routed cases vs large-routed | Divergence beyond agreed band |
| Share of unknown-slice cases | Rise (possible new case type) |
| Remedy cost per case by route | Shift on any allow-listed slice |

---

## 23.6 Leadership Directive

> **Directive: route to cheaper models only where evidence shows parity on that slice, and measure routing by cost per successful resolution.**
>
> **Owner:** Order exception workflow owner, with the head of platform engineering.
>
> **Deliver:** rule-route the failing slice and remediate now; allow-list routing with escalation, router evaluation by slice, and a joined cost view within one release cycle.
>
> **Evidence to bring to review:** slice-level router evaluation with error costs, escalation rates and the joined cost dashboard.
>
> **Escalate immediately if:** error costs on any routed slice exceed its model savings; a slice's escalation rate exceeds its limit; or anyone proposes surge-time routing changes not pre-approved.
