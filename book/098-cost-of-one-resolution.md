# Chapter 98. We Cannot Say What One Resolution Costs

> **Context in brief.** Part XII closes the book with economics. Its foundation is a number that most organizations running agents cannot produce: the cost of one resolved case. In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), cost arises from model tokens, embeddings, compute, tool and partner API fees, human review time and remediation, spread across workflows and tenants. Spend usually arrives as monthly provider invoices, with no link to cases. This chapter mandates per-case cost attribution in the **F7 Cost Metering and Attribution** service, built on the trace contract of [Chapter 85](085-cannot-reconstruct-what-agent-did.md), and requires that attributed cost reconcile to invoices within an agreed tolerance.

---

## 98.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The board asked what one automated resolution cost compared with a human-handled one. Finance had the monthly model-provider invoice, the cloud bill and the review team's payroll. Engineering had token counts per model call, but not per case, and some calls had no case identifier at all. Dividing the invoice by the number of resolved cases gave one answer; summing token counts from traces gave another, about 7% lower; neither included reviewer time or the refunds issued to fix wrong decisions. The answer given to the board was a range so wide that it supported any conclusion.

| Item | Detail |
| :--- | :--- |
| Symptom | Spend visible only as invoices; no cost per case, workflow or tenant. |
| Expected behavior | Every cost component is attributed to cases where possible and allocated by declared drivers otherwise; attributed totals reconcile to invoices within tolerance. |
| Observed behavior | Invoice division; token sums missing unattributed calls; human and remediation costs ignored. |
| Business exposure | Investment decisions without unit economics; no basis for model choice ([Chapter 99](099-cheaper-model-increased-total-cost.md)), efficiency targets ([Chapter 100](100-token-spend-faster-than-volume.md)) or chargeback ([Chapter 101](101-charge-tenants-for-ai-usage.md)). |
| Urgency | High before scaling; every Part XII chapter depends on it. |
| Accountable decision-maker | Chief financial officer with the head of AI platform. |
| Recommended first action | Attribute model tokens to cases through the trace contract, and reconcile one month. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F7 Cost Metering and Attribution; F5; X6; X9; X10; F6. |

---

## 98.2 Diagnosis

### 98.2.1 The Components of Cost per Case

*Illustrative split, in the normalized units used in [Chapter 74](074-surge-cost-four-times-forecast.md), where baseline cost per correct resolution is 2.0. Prices are symbolic, as defined in [Chapter 1](001-enterprise-agent-fleet-platform.md).*

| Component | Units per case (baseline) | Metered from | Attribution |
| :--- | :--- | :--- | :--- |
| Model | 1.00 | Inference spans: `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens` by `case_id` ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)) | Direct |
| Tools and partner APIs | 0.20 | X9 spans and partner fee schedules | Direct |
| Compute | 0.10 | Slot-seconds per case from spans | Direct, with idle capacity allocated |
| Human review | 0.60 | X10 handling time per case × loaded rate | Direct |
| Remediation | 0.10 | F6 remediation records ([Chapter 77](077-undo-yesterdays-decisions.md)) | Direct to the original case |
| **Total** | **2.00** | | |

Model tokens, the component engineering usually measures, are half of the illustrative total. Human review and remediation together are over a third. An attribution that covers only tokens understates the cost of a case and misstates the comparison between automated and human handling.

### 98.2.2 Why Token Sums Do Not Match the Invoice

*Illustrative month, assumed values, in normalized units. 518,400 cases at assumption A1 (12 per minute for 30 days) and 1.00 model unit per case.*

| Item | Units | Share of invoice |
| :--- | :--- | :--- |
| Model invoice | 556,000 | 100% |
| Attributed to cases through spans | 518,400 | 93.2% |
| Evaluation runs (Chapters [49](049-approve-agent-for-release.md), [96](096-platform-upgrade-every-team-retests.md)) | 15,000 | 2.7% |
| Gateway retries and failed calls without `case_id` | 12,000 | 2.2% |
| Calls before a case existed (intake classification) | 4,000 | 0.7% |
| Pricing differences (cache, tiers) between meter and invoice | 5,000 | 0.9% |
| Unexplained residual | 1,600 | 0.3% |

The 7% gap in the incident is the sum of identifiable categories. Each belongs somewhere: evaluation to the workflow that owns the suite, retries to the case if the gateway carries `case_id`, intake calls to the case they created, pricing differences corrected by using the invoice's price rules in the meter. Only the residual is unexplained, and it is the number reconciliation tracks.

### 98.2.3 Cost per Successful Resolution

Cost per case divides by every case handled. Decisions need cost per **successful** resolution: total cost divided by cases resolved correctly. [Chapter 74](074-surge-cost-four-times-forecast.md) showed that under surge, correct resolutions per case fell to 0.78, so cost per correct resolution rose faster than cost per case. The denominator comes from the correctness measurement of [Chapter 82](082-agent-up-but-quietly-wrong.md).

| Measure | Formula | Use |
| :--- | :--- | :--- |
| Cost per case | Total attributed cost ÷ cases handled | Budgeting volume |
| Cost per successful resolution | Total attributed cost ÷ cases resolved correctly | Comparing models, designs, human handling |
| Marginal cost per case | Change in cost ÷ change in volume | Capacity and pricing decisions |

### 98.2.4 Competing Explanations for Unattributable Spend

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Missing `case_id` on spans** | Calls cannot be linked | Span completeness ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)) | F5 |
| **Non-case workloads** | Evaluation, experiments, development | Calls tagged by workload | X6 |
| **Price mismatch** | Meter prices differ from invoice | Recalculation with invoice price rules | Invoice detail |
| **Timing** | Month boundaries differ | Calls near boundaries | X6 timestamps |
| **Untracked consumers** | Teams calling providers directly | Provider usage by key outside X6 | Provider console |

### 98.2.5 Evidence Query

```sql
-- Monthly model usage by attribution status, priced with the invoice's rules
SELECT CASE
         WHEN s.case_id IS NOT NULL THEN 'case'
         WHEN s.workload = 'evaluation' THEN 'evaluation'
         WHEN s.is_retry OR s.status <> 'ok' THEN 'retry_or_failed_no_case'
         ELSE 'other'
       END AS attribution,
       sum(s.input_tokens * p.input_price + s.output_tokens * p.output_price
           + s.cached_tokens * p.cached_price) AS cost_units
FROM f5_inference_spans s
JOIN price_rules p ON p.model = s.response_model AND s.ts BETWEEN p.valid_from AND p.valid_to
WHERE s.ts >= :month_start AND s.ts < :month_end
GROUP BY 1;
```

---

## 98.3 Prescriptive Solution

### 98.3.1 Immediate Containment

1. Add `case_id` and `workload` to every model call through X6, including retries and failed calls.
2. Load the provider's price rules (input, output, cached, tiers) into F7 with validity dates.
3. Reconcile last month; publish the categories and the residual.

### 98.3.2 Durable Fix: Attribution, Allocation and Reconciliation

**1. Meter every component.** Model and embedding tokens from spans; tool fees from X9; compute from slot-seconds; human time from X10; remediation from F6. Each meter record carries `case_id`, `workflow`, `tenant_id` and `workload`.

**2. Attribute directly where possible.** Case-linked usage is priced and assigned to the case.

**3. Allocate the rest by declared drivers.**

| Shared cost | Driver | Assigned to |
| :--- | :--- | :--- |
| Evaluation runs | Suite owner | Workflow |
| Idle compute and headroom | Share of slot-seconds | Workflow, then case |
| Platform services (F1–F8 infrastructure) | Share of cases | Workflow, then case |
| Retrieval index hosting | Share of retrieval calls | Workflow, then case |

**4. Price with invoice rules.** F7 uses the same price rules as the invoice, with symbolic prices in this book and actual contracted prices in practice.

**5. Reconcile monthly.** Attributed plus allocated cost equals the invoice total; the unexplained residual must be within tolerance (for example, 2%).

**6. Publish unit costs.** Cost per case and per successful resolution, by workflow, tenant and priority, monthly; cost per surge window when relevant ([Chapter 74](074-surge-cost-four-times-forecast.md)).

```mermaid
flowchart LR
    X6["X6 model usage"] --> M[("F7 meter records<br/>case, workflow, tenant, workload")]
    X9["X9 tool fees"] --> M
    CMP["Compute slot-seconds"] --> M
    X10["X10 handling time"] --> M
    F6["F6 remediation"] --> M
    M --> PR["Price with invoice rules"]
    PR --> AT["Direct attribution to cases"]
    PR --> AL["Allocation by drivers"]
    AT --> UC["Unit costs<br/>per case, per successful resolution"]
    AL --> UC
    INV["Invoices and bills"] --> REC["Monthly reconciliation"]
    AT --> REC
    AL --> REC
    REC --> RES["Residual vs tolerance"]
```

**Figure 98.1 Cost attribution and reconciliation.**

### 98.3.3 Human Cost Is Part of the Unit

Comparing automated and human handling requires both on the same basis. A case handled by the agent with a 3-minute approval (assumption A10) carries that review time; a case handled fully by a human carries the full handling time. Leaving review time out of agent cost flatters automation, and leaving tooling cost out of human handling flatters people. F7 applies the same loaded rate to human time wherever it occurs.

### 98.3.4 What the Monthly Unit Cost Report Shows

| Section | Content | Reader |
| :--- | :--- | :--- |
| Summary | Cost per successful resolution per workflow, trend over 6 months | Executives, board |
| Components | Model, tools, compute, human, remediation per case | Workflow owners |
| Segments | Per tenant, priority and channel | Account owners ([Chapter 101](101-charge-tenants-for-ai-usage.md)) |
| Efficiency | Tokens per successful resolution, steps per case, cache hit rate | Engineering ([Chapter 100](100-token-spend-faster-than-volume.md)) |
| Exceptions | Surge windows, incidents with remediation cost | Operations |
| Reconciliation | Residual and categories | Finance |

The report's headline is deliberately cost per successful resolution, not cost per token or invoice total. A change that lowers token cost but raises review or remediation ([Chapter 99](099-cheaper-model-increased-total-cost.md)) shows up in the headline, where it belongs.

### 98.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Metering human time | Review tooling must record handling time | X10 already records approvals ([Chapter 72](072-approval-queue-eight-hundred.md)) |
| Allocation drivers | Some arbitrariness | Declared, stable, reviewed yearly |
| Monthly reconciliation effort | Finance and engineering time | Automated after first quarter |
| Symbolic vs actual prices | Book cannot state prices | Contracted prices in F7, with dates |

### 98.3.6 Residual Risk

- Provider invoices may aggregate in ways the meter cannot reproduce (minimums, commitments, credits); these are allocated, not attributed.
- Human loaded rates are estimates; changes in them shift unit costs without operational change.
- Remediation cost can arrive months after the case; unit costs for a month are revised as remediation is recorded.

### 98.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Committed-capacity contracts (provisioned throughput) | Marginal token cost near zero within commitment; allocate commitment by usage share. |
| Self-hosted models | Model cost is compute; meter GPU-seconds per case. |
| Very small fleet | Monthly allocation by case count may suffice; still reconcile. |

### 98.3.8 The Decision Leadership Must Make

1. **Mandate per-case cost attribution** covering all five components.
2. **Set the reconciliation tolerance** and make the residual a tracked metric.
3. **Adopt cost per successful resolution** as the unit for decisions.

---

## 98.4 Engineering Execution

### 98.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | `case_id` and `workload` on all X6 calls | Gateway team |
| 2 | Price rules in F7 | Finance; platform team |
| 3 | Meters for tools, compute, human time, remediation | Platform, review tooling, ledger teams |
| 4 | Allocation drivers | Finance; platform team |
| 5 | Monthly reconciliation job | Platform team; finance |
| 6 | Unit cost reports | Platform team |

### 98.4.2 Meter Record

```json
{
  "meter_id": "m-…",
  "ts": "…",
  "component": "model",
  "case_id": "case-…",
  "workflow": "carrier_delay_exceptions",
  "tenant_id": "tenant-…",
  "workload": "production",
  "quantity": {"input_tokens": 6012, "output_tokens": 388, "cached_tokens": 4100},
  "price_rule": "model-x/2026-10",
  "cost_units": 0.143
}
```

### 98.4.3 Reconciliation

```python
"""F7: reconcile attributed and allocated cost with an invoice total."""


def reconcile(invoice_total, attributed, allocated_by_category, tolerance=0.02):
    explained = attributed + sum(allocated_by_category.values())
    residual = invoice_total - explained
    share = residual / invoice_total
    return {
        "attributed_share": round(attributed / invoice_total, 4),
        "allocated": allocated_by_category,
        "residual": round(residual, 1),
        "residual_share": round(share, 4),
        "within_tolerance": abs(share) <= tolerance,
    }


print(reconcile(556_000, 518_400,
                {"evaluation": 15_000, "retries_no_case": 12_000,
                 "pre_case_intake": 4_000, "pricing_correction": 5_000}))
```

With the illustrative month in 98.2.2, the residual is 1,600 units, 0.29% of the invoice, within a 2% tolerance.

### 98.4.4 Allocation by Driver

```python
"""F7: allocate a shared cost pool to workflows by a declared driver."""


def allocate(pool_units, driver_by_workflow):
    total = sum(driver_by_workflow.values())
    return {wf: round(pool_units * d / total, 1) for wf, d in driver_by_workflow.items()}


# idle compute allocated by share of slot-seconds (illustrative)
print(allocate(9_000, {"carrier_delay": 6_200_000, "returns": 2_100_000, "billing_disputes": 700_000}))
```

Within a workflow, allocated cost is then spread over its cases in proportion to each case's direct cost, so that a case's total remains comparable across months. The drivers are declared in a document finance owns; changing a driver is a recorded decision, not a code change.

### 98.4.5 Monthly Close Sequence

```mermaid
sequenceDiagram
    autonumber
    participant F7 as F7 Cost service
    participant FIN as Finance
    participant INV as Provider invoices
    participant PT as Platform team
    participant WF as Workflow owners
    INV->>FIN: monthly invoices
    FIN->>F7: invoice totals and price rules
    F7->>F7: attribute, allocate, reconcile
    F7->>PT: residual 0.29%, categories
    F7->>WF: unit costs per workflow and tenant
    PT->>FIN: reconciliation report signed
```

**Figure 98.2 Monthly cost close.**

### 98.4.6 Runbook: Reconciliation Residual Above Tolerance

1. Break the residual down by provider, model, day and workload.
2. Check for calls outside X6 (direct provider keys).
3. Check price rules against invoice line items.
4. Check span completeness ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)) for the period.
5. Fix the source; re-run reconciliation; record the correction.

---

## 98.5 Verification

### 98.5.1 Reproducible Test

1. Reconcile three consecutive months.
2. For a sample of cases, recompute cost by hand from spans, review records and remediation; compare with F7.
3. Inject calls without `case_id`; confirm they appear in the right category and do not vanish.

### 98.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Attributed plus allocated cost vs invoices | Within the agreed tolerance (for example, 2%) for three months |
| Sample case recomputation | Matches F7 within rounding |
| Components covered | Model, tools, compute, human review, remediation |
| Model calls with `case_id` or workload tag | 100% |

### 98.5.3 Sign-Off Evidence

- Reconciliation reports for three months.
- Sample recomputation.
- Allocation driver document.

### 98.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Reconciliation residual | Above tolerance |
| Calls without case or workload | Above 0.5% |
| Provider usage outside X6 | Any |
| Cost per successful resolution | Change above 20% month over month |

### 98.5.5 What the Test Does Not Prove

Reconciliation proves that the totals add up. It does not prove that allocation drivers are fair or that human loaded rates are right; those are finance judgments that should be stated and reviewed. It also does not say whether a cost is worth paying; that question belongs to [Chapter 102](102-is-the-agent-fleet-worth-it.md).

---

## 98.6 Leadership Directive

> **Directive: every case has a cost, covering tokens, tools, compute, human time and remediation, and the sum of case costs reconciles to the invoices.**
>
> **Owner:** Chief financial officer with the head of AI platform.
>
> **Deliver:** case-tagged model usage and a first reconciliation now; all meters, allocation drivers and monthly unit cost reports within one quarter.
>
> **Evidence to bring to review:** reconciliation residuals, unit costs per workflow and tenant, sample recomputations.
>
> **Escalate immediately if:** the residual exceeds tolerance; provider usage appears outside the gateway; or unit costs cannot be produced for a board question.
