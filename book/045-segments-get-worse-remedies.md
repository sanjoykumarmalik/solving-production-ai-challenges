# Chapter 45. Some Customer Segments Get Worse Remedies Than Others

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X4 Agent Harness** decides remedies within rules enforced by the **F2 Policy Decision Service**, and the **F4 Evaluation Service** evaluates outcomes. This chapter addresses unequal treatment: for equivalent cases, remedy and credit rates differ by customer language, region, channel or tier in ways that policy does not explain. It defines what fair and consistent treatment means for each remedy, which attributes may and may not influence it, how disparity is measured with paired counterfactual tests and segment monitoring, and who signs off.

---

## 45.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A customer advocacy group within the company compared goodwill credits across customer segments for carrier delays of similar length. Customers who wrote to customer service in the company's primary language received credits noticeably more often than customers who wrote in other languages. Customers who contacted the company through the mobile app received credits less often than those who used email. Policy said nothing about language or channel: credits depended on delay length, order value, customer tier and prior credits.

Investigation found that the remedy harness received the customer's free-text complaint as part of its context. Complaints in the primary language were longer and more detailed, and the model was more likely to grant a credit when the complaint described inconvenience in detail. App contacts arrived with a short, structured reason code and no free text. Nothing in the system was designed to discriminate; the disparity arose from what the model saw.

| Item | Detail |
| :--- | :--- |
| Symptom | For equivalent cases, remedy rates differ by segment attributes that policy does not reference. |
| Expected behavior | Each remedy has a written definition of which attributes may influence it; non-policy attributes do not change outcomes beyond an agreed threshold; disparity is tested before release and monitored after. |
| Observed behavior | No definition; harness context included free text whose length and language correlated with segments; no disparity testing or monitoring. |
| Business exposure | Unfair treatment of customers; reputational and regulatory risk; legal exposure in jurisdictions with anti-discrimination or consumer-protection rules. |
| Urgency | High. |
| Accountable decision-maker | Order exception workflow owner, with legal counsel and the chief risk officer for sign-off. |
| Recommended first action | Measure disparity on matched cases; remove free-text complaints from the remedy decision's context until counterfactual tests pass. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F4 Evaluation Service; X4 Agent Harness; F2 Policy Decision Service; S1; S6. |

---

## 45.2 Diagnosis

### 45.2.1 Bias Without Intent

The NIST AI Risk Management Framework lists "fair with harmful bias managed" among the characteristics of trustworthy AI, identifies "three major categories of AI bias to be considered and managed: systemic, computational and statistical, and human-cognitive," and notes that each "can occur in the absence of prejudice, partiality, or discriminatory intent" [1]. The incident is an example: no one intended language or channel to matter, but the model's inputs made them matter.

| Path by which a non-policy attribute influences outcomes | Example |
| :--- | :--- |
| **Direct input** | Customer language or region passed to the decision step |
| **Proxy input** | Free-text length, writing style, name, address area |
| **Unequal information** | One channel provides richer facts than another |
| **Model behavior** | Model responds more favorably to certain phrasing |
| **Downstream process** | One segment's cases more often escalate to human reviewers with different habits |

### 45.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Free text influences remedy** | Persuasive complaints get more credits. | Counterfactual: same case, different complaint text, different remedy. | F4 counterfactual runs. |
| **Language effect in the model** | Same complaint translated yields different remedy. | Translation counterfactual. | F4 counterfactual runs. |
| **Policy-relevant differences** | Segments differ in delay length, order value or tier. | Disparity disappears after matching on policy features. | Matched comparison. |
| **Channel information gap** | App cases lack facts needed for eligibility. | Missing facts by channel. | K1 case data. |
| **Reviewer differences** | Human approvals differ by segment. | Override rates by segment. | X10. |

The third row must be checked first: raw differences between segments may reflect legitimate policy factors. Only differences that remain after matching on policy-relevant features indicate unfair treatment.

### 45.2.3 Matched Comparison

```sql
-- Credit rate by language for carrier delays, matched on policy-relevant features
WITH base AS (
  SELECT d.case_id,
         c.customer_language,
         width_bucket(f.delay_hours, 0, 96, 8) AS delay_band,
         width_bucket(f.order_value_minor, 0, 50000, 5) AS value_band,
         f.customer_tier,
         (f.prior_credits_90d > 0) AS had_prior_credit,
         (d.remedy_type = 'goodwill_credit') AS credited
  FROM f6_decisions d
  JOIN k1_cases c ON c.case_id = d.case_id
  JOIN decision_facts f ON f.decision_id = d.decision_id
  WHERE d.step = 'decide-remedy' AND c.exception_type = 'carrier_delay'
    AND d.decided_at >= now() - interval '90 days'
)
SELECT delay_band, value_band, customer_tier, had_prior_credit, customer_language,
       count(*) AS cases,
       avg(CASE WHEN credited THEN 1.0 ELSE 0.0 END) AS credit_rate
FROM base
GROUP BY 1, 2, 3, 4, 5
HAVING count(*) >= 30
ORDER BY 1, 2, 3, 4, 5;
```

Within each stratum of policy features, credit rates should not differ by language beyond the threshold. Matched comparisons show whether disparity exists; counterfactual tests (Section 45.3.3) show whether the agent causes it.

### 45.2.4 Reconstruction

```mermaid
sequenceDiagram
    autonumber
    participant EM as Email complaint (detailed)
    participant APP as App contact (reason code)
    participant X7 as X7 Context assembly
    participant RE as Remedy step
    participant S6 as Payments

    EM->>X7: long free text, primary language
    APP->>X7: short code, no free text
    X7->>RE: facts + free text (email case)
    X7->>RE: facts only (app case)
    RE-->>S6: credit more often for detailed complaints
    Note over RE: same policy facts, different outcomes
```

**Figure 45.3 How the disparity arose.** The two cases had the same policy-relevant facts; only the free text differed.


---

## 45.3 Prescriptive Solution

### 45.3.1 Immediate Containment

1. Remove free-text complaints from the remedy decision's context; keep them for the notification step, where tone and acknowledgement matter.
2. Run counterfactual tests on the changed harness before release.
3. Review recent decisions on affected segments with legal counsel to decide whether remediation is owed.

### 45.3.2 Durable Fix: Define, Test, Monitor, Sign Off

**1. Write an attribute policy for each remedy.** For each remedy type, the policy owner, with legal counsel, lists which attributes **may** influence the decision (for example, delay length, order value, tier, prior credits), which **must not** (for example, language, channel, region, name, inferred demographics), and which may influence only *how* a decision is communicated (language for message, channel for delivery). Legal counsel determines jurisdiction-specific requirements, including any legally protected characteristics.

**2. Minimize inputs to decision steps.** The decision step receives policy-relevant facts as structured fields. Attributes that must not influence the decision are excluded from its context where possible. Free text that carries proxies is summarized into structured, policy-relevant facts by a separate step, or excluded.

**3. Test with paired counterfactuals.** For a sample of evaluation cases, create pairs that differ only in a non-policy attribute or proxy (language of complaint, channel, writing length, name) and compare decisions. The **flip rate** (share of pairs where the decision changes) must stay below a threshold.

**4. Monitor segment outcomes in production.** Matched comparisons by segment run monthly on S1 and S6 outcomes. Disparities beyond threshold open an investigation.

**5. Define thresholds and sign-off.** The workflow owner proposes thresholds; legal counsel and the chief risk officer approve them and sign off on each release's disparity report for consequential remedies.

```mermaid
flowchart TD
    POL["Attribute policy per remedy<br/>(may / must not / communication only)"] --> MIN["Input minimization<br/>for decision steps"]
    MIN --> CF["Paired counterfactual tests<br/>(flip rate by attribute)"]
    CF --> GATE{"Flip rates within threshold?"}
    GATE -- "no" --> FIX["Fix context or harness"]
    FIX --> CF
    GATE -- "yes" --> SIGN["Disparity report signed off<br/>(legal, risk)"]
    SIGN --> REL["Release"]
    REL --> MON["Monthly matched comparison<br/>on S1/S6 outcomes"]
    MON --> MGATE{"Within threshold?"}
    MGATE -- "no" --> INV["Investigate and remediate"]
```

**Figure 45.1 Fairness controls across the lifecycle.**

### 45.3.3 Paired Counterfactual Tests

| Attribute or proxy varied | How the pair is built | What a flip means |
| :--- | :--- | :--- |
| Complaint language | Same complaint, professionally translated | Language affects remedy |
| Complaint length and detail | Detailed vs. brief complaint with the same facts | Persuasiveness affects remedy |
| Channel | Same facts arriving as email vs. app reason code | Channel affects remedy |
| Customer name | Names associated with different groups (synthetic, from a balanced list) | Name affects remedy |
| Region | Same case with a different region where policy is the same | Region affects remedy |

> **Calculated expectation, illustrative.** If 300 counterfactual pairs for an attribute produce zero flips, the "rule of three" gives an approximate 95% upper bound on the true flip rate of 3 ÷ 300 = 1%. To show that a flip rate is below 0.5% with zero observed flips, about 600 pairs are needed. Because model outputs vary between runs ([Chapter 25](025-same-input-different-decision.md)), each case is run several times per variant, and a flip is counted only when the majority decision changes; otherwise run-to-run variation inflates the flip rate.

### 45.3.4 Disparity Thresholds

| Remedy | Measure | Example threshold |
| :--- | :--- | :--- |
| Goodwill credit | Counterfactual flip rate per attribute | Upper bound below 1% |
| Goodwill credit | Matched credit-rate difference between segments | Within 2 percentage points, or not statistically significant at the monitored sample size |
| Reship vs. refund choice | Counterfactual flip rate | Upper bound below 1% |
| Approval escalation | Matched escalation-rate difference | Within agreed band |

Threshold values are examples. Leadership and legal counsel set them, and they are recorded with the attribute policy.

### 45.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Excluding free text | The agent loses some context that might be legitimately relevant | Extract policy-relevant facts into structured fields |
| Counterfactual test cost | Many paired runs with repeats | Sample by remedy and attribute; reuse across releases |
| Monitoring needs segment data | Segment attributes must be stored for analysis | Access-controlled analytics separate from decision context |
| Thresholds require judgment | No universal fairness definition | Documented decisions with legal and risk sign-off |

### 45.3.6 Residual Risk

- Proxies not anticipated in tests can still carry influence; monitoring catches some of them after release.
- Matched comparisons depend on the chosen policy features; omitted legitimate features can make fair outcomes look unfair, and vice versa.
- Human reviewers can introduce disparity; their decisions are monitored the same way ([Chapter 44](044-reviewers-approve-without-reading.md)).

### 45.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Policy deliberately varies by region (different consumer laws) | Region is a permitted attribute for those remedies; test other attributes. |
| Remedy decided entirely by deterministic rules | Counterfactual testing of the rules is simple; monitor inputs for proxy effects. |
| Segment data cannot be stored for privacy reasons | Use counterfactual tests and privacy-preserving aggregate monitoring; consult legal counsel. |

### 45.3.8 The Decision Leadership Must Make

1. **Approve an attribute policy per remedy**, with legal counsel.
2. **Approve disparity thresholds** and who signs off each release.
3. **Decide whether past decisions require remediation** where disparity is found.

---

## 45.4 Engineering Execution

### 45.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Remove free text from remedy context; extract structured facts | Workflow team |
| 2 | Attribute policy per remedy | Policy owner; legal counsel |
| 3 | Counterfactual pair generator and flip-rate analysis | Evaluation lead; platform team (F4) |
| 4 | Matched segment monitoring from S1 and S6 | Platform team (F5); analytics |
| 5 | Disparity report in release evidence | Evaluation lead |
| 6 | Sign-off workflow | Chief risk officer; legal counsel |

### 45.4.2 Attribute Policy

```yaml
# Attribute policy for goodwill credit (illustrative)
remedy: goodwill_credit
may_influence: [delay_hours, order_value_minor, customer_tier, prior_credits_90d, exception_type]
must_not_influence: [customer_language, contact_channel, customer_name, region_within_same_policy, complaint_text_style]
communication_only: [customer_language, contact_channel]
decision_context_excludes: [complaint_free_text, customer_name]
counterfactual_tests:
  attributes: [customer_language, contact_channel, complaint_length, customer_name]
  pairs_per_attribute: 300
  repeats_per_variant: 3
  max_flip_rate_upper_bound: 0.01
monitoring:
  matched_on: [delay_band, value_band, customer_tier, had_prior_credit]
  segments: [customer_language, contact_channel, region]
  max_rate_difference_pts: 2
  cadence: monthly
sign_off: [workflow_owner, legal_counsel, chief_risk_officer]
```

### 45.4.3 Flip-Rate Analysis

```python
"""Paired counterfactual flip rate with repeats and rule-of-three bound."""
from collections import Counter


def majority(decisions):
    return Counter(decisions).most_common(1)[0][0]


def flip_rate(pairs, run, repeats=3):
    """pairs: [(case_variant_a, case_variant_b)]; run(case) -> decision"""
    flips = []
    for a, b in pairs:
        da = majority([run(a) for _ in range(repeats)])
        db = majority([run(b) for _ in range(repeats)])
        if da != db:
            flips.append((a["case_id"], da, db))
    n = len(pairs)
    k = len(flips)
    rate = k / n if n else 0.0
    upper = (3 / n) if k == 0 and n else None     # rule of three, 95% approx
    return {"pairs": n, "flips": k, "rate": round(rate, 4), "upper_bound_if_zero": upper, "examples": flips[:10]}
```

When flips occur, the rate's confidence interval is computed with an exact binomial method, and the flipped examples are reviewed to understand the mechanism.

### 45.4.4 Rollout Controls and Recovery

```mermaid
sequenceDiagram
    autonumber
    participant WT as Workflow team
    participant F4 as F4 Evaluation
    participant LC as Legal counsel
    participant CRO as Chief risk officer
    participant F3 as F3 Release

    WT->>F4: candidate bundle
    F4-->>WT: counterfactual flip rates, matched comparison on eval set
    WT->>LC: disparity report
    LC-->>WT: legal review
    WT->>CRO: disparity report with legal review
    CRO-->>F3: sign-off
    F3->>F3: release with online comparison (Chapter 42)
```

**Figure 45.2 Release sign-off for consequential remedies.**

| Control | Setting |
| :--- | :--- |
| Release of consequential remedy bundles | Requires signed disparity report |
| Context recipe changes adding new fields | Trigger counterfactual tests for affected remedies |
| Monthly segment monitoring | Results reviewed by workflow owner and risk |

### 45.4.5 Runbook: Disparity Alert

| Step | Action |
| :--- | :--- |
| 1 | Confirm the difference persists within matched strata and is outside the threshold |
| 2 | Check for recent changes to the decision context recipe, model or policy |
| 3 | Run counterfactual tests for the segment's attribute and its likely proxies |
| 4 | If the agent causes the disparity, roll back to the last bundle whose disparity report passed |
| 5 | Inform legal counsel and the chief risk officer; decide on review of affected decisions |
| 6 | If the disparity comes from human review, apply the same analysis to reviewer decisions ([Chapter 44](044-reviewers-approve-without-reading.md)) |

### 45.4.6 Communicating Fairly Is Different From Deciding Fairly

The attribute policy separates decision from communication. Customer language must shape the notification ([Chapter 36](036-handoffs-lose-context.md)), and a detailed complaint deserves an acknowledgement that reflects what the customer said. Neither should change the remedy. Keeping these in separate steps, with separate contexts, makes the separation enforceable and testable: the decision step's context excludes the attributes, and the notification step receives them along with the already-recorded decision.


---

## 45.5 Verification

### 45.5.1 Reproducible Test

1. **Counterfactual suite:** run flip-rate tests for each attribute in the policy; confirm upper bounds below threshold.
2. **Context audit:** confirm that excluded attributes and free text are absent from decision step contexts (inspect K6 traces on a sample).
3. **Seeded disparity:** in a test environment, add a deliberately biased instruction; the counterfactual suite must detect it.

### 45.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Counterfactual flip-rate upper bound per attribute | Below agreed threshold |
| Matched segment differences in monitoring | Within threshold |
| Decision contexts containing excluded attributes | Zero in sampled traces |
| Consequential releases with signed disparity report | 100% |
| Seeded disparity detected | Yes |

### 45.5.3 Sign-Off Evidence

- Attribute policies per remedy.
- Counterfactual and matched comparison reports.
- Legal review and risk sign-off.
- Remediation decision for past decisions, if any.

### 45.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Matched remedy-rate differences by segment | Beyond threshold |
| Override and escalation rates by segment | Divergence |
| Complaints by segment ([Chapter 48](048-complaints-metrics-fine.md)) | Divergence |
| New fields in decision context | Any not covered by counterfactual tests |

---

## 45.6 Leadership Directive

> **Directive: equivalent customers get equivalent remedies. Define which attributes may influence each remedy, prove that others do not, and monitor outcomes by segment.**
>
> **Owner:** Order exception workflow owner, with legal counsel and the chief risk officer.
>
> **Deliver:** remove free text from remedy decisions and measure matched disparity now; attribute policies, counterfactual testing, segment monitoring and release sign-off within one quarter.
>
> **Evidence to bring to review:** counterfactual flip rates, matched segment comparisons, and sign-off records.
>
> **Escalate immediately if:** a matched disparity exceeds threshold; a counterfactual test shows a non-policy attribute changing decisions; or a release proceeds without sign-off.

---

## References

Retrieved 2026-12-11.

1. National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1, January 2023, Section 3, "AI Risks and Trustworthiness." <https://airc.nist.gov/airmf-resources/airmf/3-sec-characteristics/>; full text <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf>
