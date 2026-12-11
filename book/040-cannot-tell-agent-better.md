# Chapter 40. We Cannot Tell Whether the Agent Is Getting Better

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **F4 Evaluation Service** runs evaluation sets against behavior bundles, and every release gate in this book (Chapters [20](020-prompt-edit-broke-forty.md) to [27](027-model-refuses-legitimate-requests.md)) depends on those sets. This chapter addresses the foundation underneath the gates: an evaluation set that represents production, carries trustworthy labels, and has an owner. Without it, quality discussions rely on anecdotes, and every gate measures something other than what matters.

---

## 40.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

At a quarterly review, the head of customer operations reported that the agent's remedies "felt worse" since the last model upgrade, citing a handful of escalated cases. The workflow team reported that the evaluation score had risen from 86% to 91%. Neither side could convince the other. On inspection, the evaluation set had 300 cases, written by engineers during the pilot a year earlier. More than half were carrier delays with a single parcel. It contained no customs cases, no multi-shipment partial deliveries and no returns. Labels had been written by the engineer who wrote each case, and nobody had checked whether two people would label the same case the same way.

| Item | Detail |
| :--- | :--- |
| Symptom | Leadership cannot tell whether quality is improving; evaluation scores and operational experience disagree. |
| Expected behavior | A production-derived evaluation set, stratified by exception type and risk, labeled by domain experts with measured agreement, owned and refreshed on a schedule. |
| Observed behavior | Small synthetic set from the pilot; unrepresentative; labels unchecked; no owner. |
| Business exposure | Releases approved on misleading evidence; real regressions undetected; time lost to arguments. |
| Urgency | High. Every release gate depends on this. |
| Accountable decision-maker | Order exception workflow owner, with the head of customer operations for expert labeling time. |
| Recommended first action | Appoint an owner for the evaluation set and commission a production-derived sample with expert labels. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F4 Evaluation Service; F6 Decision Record Ledger (source of cases); X10 (labeling interface). |

---

## 40.2 Diagnosis

### 40.2.1 What a Trustworthy Evaluation Set Needs

| Property | Question it answers | Failure if missing |
| :--- | :--- | :--- |
| **Representative** | Does it look like production? | Scores reflect the cases engineers imagined |
| **Stratified** | Does each important slice have enough cases? | Rare but costly slices invisible ([Chapter 20](020-prompt-edit-broke-forty.md)) |
| **Expert-labeled** | Are the "right answers" right? | The set tests agreement with an engineer's opinion |
| **Agreement measured** | Would two experts agree? | Noise mistaken for model error, or vice versa |
| **Owned** | Who maintains it? | It ages and drifts from production |
| **Versioned** | Which version produced this score? | Scores compared across different sets |
| **Protected from training and tuning** | Has the bundle been tuned on these cases? | Overfitting: scores rise while production does not ([Chapter 42](042-offline-improved-resolution-fell.md)) |

### 40.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Unrepresentative set** | Case mix differs from production. | Slice distribution of set vs. F6 production. | F4 metadata; F6. |
| **Label quality** | Labels are wrong or inconsistent. | Expert re-labeling disagreement with existing labels. | Expert review sample. |
| **Tuning on the set** | Instructions were adjusted to pass known cases. | Score gains concentrated on cases referenced in change history. | F3 change history; pull requests. |
| **Wrong metric** | The score measures format or step success, not correct resolution ([Chapter 43](043-steps-pass-case-fails.md)). | Metric definition. | F4 configuration. |
| **Anecdote bias on the other side** | Escalated cases are not representative of all cases. | Escalation sample vs. random sample error rates. | X10; sampled review. |

The last row matters: anecdotes from escalations are biased toward failures. The answer to "it feels worse" is not to dismiss it, but to measure on a sample that represents production.

### 40.2.3 Evidence Query: Set vs. Production Mix

```sql
-- Compare slice distribution of the evaluation set with production over the last 90 days
WITH prod AS (
  SELECT s.slice, count(*) AS n FROM f6_decisions d
  JOIN case_slices s ON s.case_id = d.case_id
  WHERE d.decided_at >= now() - interval '90 days' AND d.step = 'decide-remedy'
  GROUP BY s.slice
), evalset AS (
  SELECT slice, count(*) AS n FROM f4_eval_cases
  WHERE set_name = 'order-exception-e2e' AND set_version = :v
  GROUP BY slice
)
SELECT COALESCE(p.slice, e.slice) AS slice,
       round(100.0 * COALESCE(p.n, 0) / sum(COALESCE(p.n, 0)) OVER (), 2) AS prod_pct,
       round(100.0 * COALESCE(e.n, 0) / sum(COALESCE(e.n, 0)) OVER (), 2) AS eval_pct,
       COALESCE(e.n, 0) AS eval_cases
FROM prod p FULL OUTER JOIN evalset e ON e.slice = p.slice
ORDER BY prod_pct DESC NULLS LAST;
```

Slices with production share above a threshold and few or zero evaluation cases are the coverage gaps.

### 40.2.4 Why the Two Numbers Could Not Be Compared

The score rose from 86% to 91%. Three things prevent that from answering "is the agent better?"

> **Calculated expectation, illustrative.** On a set of 300 cases, an accuracy of 91% has a standard error of √(0.91 × 0.09 ÷ 300) ≈ 0.0165, so an approximate 95% interval is 91% ± 3.2 points, or about 87.8% to 94.2%. The earlier 86% has a similar interval of about ±3.9 points. The intervals overlap. With a paired comparison on the same cases the uncertainty would shrink, but only if the two scores came from the same set version, which they did not: cases had been added between the two runs.

| Obstacle | Effect | Remedy |
| :--- | :--- | :--- |
| Sampling uncertainty | Small sets give wide intervals | Report intervals; use paired comparisons ([Chapter 20](020-prompt-edit-broke-forty.md)) |
| Different set versions | Scores measure different things | Always compare on the same version |
| Unrepresentative mix | Overall score dominated by easy slices | Report by slice; weight to production mix when an overall number is needed |
| Label noise | Some "errors" are label errors | Measure agreement; adjudicate |

The quarterly review should have seen a table by slice, on one set version, with intervals, and the share of cases where experts disagree. That table answers the question; a single number does not.


---

## 40.3 Prescriptive Solution

### 40.3.1 Immediate Containment

1. Stop presenting the old score as a quality measure; label it "pilot regression set" and keep it as a smoke test.
2. Draw a stratified random sample of recent production cases and have experts label them, to settle the current quality question with evidence.

### 40.3.2 Durable Fix: A Production-Derived, Expert-Labeled, Owned Evaluation Set

**1. Source cases from production.** Cases are sampled from F6 decision records with their recorded context (frozen, [Chapter 21](021-provider-updated-model.md)), so the set reflects real inputs. Personal data is handled under the same rules as production ([Chapter 17](017-remembers-what-customer-asked-to-forget.md)), with redaction where labels do not need it.

**2. Stratify by slice and risk.** The sampling plan sets a minimum number of cases for each slice above a frequency threshold and oversamples high-consequence slices, so that each protected slice has enough cases to detect the regressions leadership cares about ([Chapter 20](020-prompt-edit-broke-forty.md), Table in Section 20.3.3).

**3. Label with domain experts using a written guide.** Labels say what the correct outcome is (remedy type, amount, actions, customer message content) and why, citing the policy clause. A labeling guide defines each label and resolves common ambiguities; it is maintained with the policy owner.

**4. Measure agreement.** A share of cases is labeled independently by two experts. Agreement is measured with a chance-corrected statistic such as Cohen's kappa. Disagreements go to adjudication by a senior expert, and recurring disagreements update the labeling guide or go to the policy owner as ambiguities.

**5. Assign an owner and a refresh cycle.** The workflow owner is accountable for the set; a named evaluation lead maintains it. The set is refreshed on a schedule (for example, quarterly) and after incidents, new exception types ([Chapter 47](047-new-exception-type-improvised.md)) or policy changes.

**6. Version and protect.** Each set version is immutable once published; scores always cite the version. A held-out portion is never shown to the people tuning harnesses, and is used for release decisions ([Chapter 42](042-offline-improved-resolution-fell.md)).

```mermaid
flowchart LR
    F6["F6 production decisions<br/>(with frozen context)"] --> SAMP["Stratified sampler<br/>(slice minimums,<br/>risk oversampling)"]
    SAMP --> RED["Redaction where<br/>labels do not need data"]
    RED --> LAB["Expert labeling<br/>with guide"]
    LAB --> DUAL["Dual-label subset"]
    DUAL --> AGR["Agreement (kappa)<br/>and adjudication"]
    AGR --> GUIDE["Guide updates;<br/>policy ambiguities to owner"]
    AGR --> SET["Published set version<br/>(dev split + held-out split)"]
    SET --> F4["F4 gates and reports"]
    INC["Incidents, new types,<br/>policy changes"] --> SAMP
```

**Figure 40.1 Evaluation set lifecycle.** Production feeds the set; experts and agreement measurement make its labels trustworthy.

### 40.3.3 Sizing the Set

> **Calculated expectation, illustrative.** Suppose production has 12 slices above the frequency threshold, of which 4 are designated high-consequence. If each ordinary slice needs 150 cases and each high-consequence slice needs 400 (from the detectable-difference guidance in [Chapter 20](020-prompt-edit-broke-forty.md)), the set needs 8 × 150 + 4 × 400 = 1,200 + 1,600 = 2,800 cases. If 20% are dual-labeled, that is 560 extra labels, for 3,360 labels in total. At an assumed 6 minutes per label, that is 336 expert hours, roughly two expert-months, for the initial set. Refreshes replace perhaps a quarter of the set each quarter. All figures are assumptions for planning.

That cost is the reason this chapter's directive is framed as a funding decision. Expert time is scarce, and the evaluation set competes with operations for it.

### 40.3.4 What Labels Contain

| Field | Content | Why |
| :--- | :--- | :--- |
| Correct remedy | Type, amount, currency | Primary outcome |
| Acceptable alternatives | Other remedies policy permits | Avoids penalizing legitimate variation |
| Required actions | Rebook, refund, notify, hold | Checks completeness ([Chapter 43](043-steps-pass-case-fails.md)) |
| Policy basis | Clause identifiers | Supports grounding checks ([Chapter 13](013-sounds-right-not-in-evidence.md)) |
| Severity of wrong answers | Which errors are severe ([Chapter 2](002-demo-agent-replace-workflow.md)) | Feeds the severe-error set |
| Ambiguity flag | Expert uncertain or policy unclear | Excluded from gating, sent to policy owner |

### 40.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Expert time | Labeling competes with operations | Fund explicitly; schedule outside peaks |
| Set size vs. freshness | Large sets are slow to refresh | Rolling refresh by slice |
| Data handling | Production cases contain personal data | Redaction; access controls; retention limits |
| Held-out discipline | Teams want to see failures to fix them | Dev split for diagnosis; held-out only for decisions |

### 40.3.6 Residual Risk

- Experts can share systematic misunderstandings; adjudication and policy-owner review reduce this.
- Production-derived sets reflect past production; new patterns appear first in production ([Chapter 47](047-new-exception-type-improvised.md)).
- Agreement statistics depend on label granularity; very fine labels lower agreement without lowering usefulness.

### 40.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| New workflow with no production history | Start with expert-written cases and a shadow period ([Chapter 2](002-demo-agent-replace-workflow.md)), then replace with production-derived cases. |
| Outcomes are observable and objective (for example, delivered on time or not) | Outcome-linked labels ([Chapter 48](048-complaints-metrics-fine.md)) can replace some expert labels. |
| Expert agreement is very low | Stop and clarify policy before building the set; the problem is the policy, not the labels. |

### 40.3.8 The Decision Leadership Must Make

1. **Fund expert labeling time** as a standing budget line.
2. **Name the owner** of each workflow's evaluation set.
3. **Agree that release decisions use only versioned, expert-labeled sets** with measured agreement.

---

## 40.4 Engineering Execution

### 40.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Relabel old set as smoke test; stratified sample for current question | Evaluation lead |
| 2 | Sampling plan with slice minimums | Evaluation lead with workflow owner |
| 3 | Labeling guide | Evaluation lead with policy owner |
| 4 | Labeling interface in X10 with dual-label routing | Platform team |
| 5 | Agreement measurement and adjudication workflow | Evaluation lead |
| 6 | Set versioning, held-out split, access control in F4 | Platform team |
| 7 | Refresh schedule and incident intake | Evaluation lead |

### 40.4.2 Sampling Plan

```yaml
# Evaluation set sampling plan (illustrative)
set: order-exception-e2e
version_target: v15
source: f6_decisions
window_days: 90
slice_key: [exception_type, shipment_count_band, priority]
frequency_threshold_pct: 1.0
minimums:
  default: 150
  high_consequence: 400
high_consequence_slices:
  - customs_seizure
  - multi_shipment_partial_delay
  - amount_above_approval_limit
  - regulated_goods
dual_label_share: 0.20
held_out_share: 0.30
redaction: [customer_name, street_address, phone, email]
refresh:
  cadence: quarterly
  replace_share: 0.25
  triggers: [incident, new_exception_type, policy_change]
```

### 40.4.3 Agreement and Coverage

```python
"""Cohen's kappa for dual-labeled cases and slice coverage check."""
from collections import Counter


def cohens_kappa(labels_a, labels_b):
    assert len(labels_a) == len(labels_b) and labels_a
    n = len(labels_a)
    observed = sum(a == b for a, b in zip(labels_a, labels_b)) / n
    ca, cb = Counter(labels_a), Counter(labels_b)
    expected = sum(ca[k] * cb.get(k, 0) for k in ca) / (n * n)
    if expected == 1.0:
        return 1.0
    return (observed - expected) / (1 - expected)


def coverage_gaps(prod_share, eval_counts, threshold_pct, minimum, high_consequence, hc_minimum):
    gaps = []
    for slice_name, share in prod_share.items():
        if share * 100 < threshold_pct and slice_name not in high_consequence:
            continue
        need = hc_minimum if slice_name in high_consequence else minimum
        have = eval_counts.get(slice_name, 0)
        if have < need:
            gaps.append({"slice": slice_name, "have": have, "need": need})
    return gaps
```

Agreement is reported per field (remedy type, amount correctness, actions) and per slice, since a set can have high overall agreement while one slice is chronically ambiguous.

### 40.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Scores without set version | Not reported |
| Held-out split access | Evaluation lead and release reviewers only |
| Cases flagged ambiguous | Excluded from gates; sent to policy owner |
| Agreement below target on a slice | Slice excluded from gating until guide or policy clarified |

```mermaid
sequenceDiagram
    autonumber
    participant EL as Evaluation lead
    participant X10 as Labeling interface
    participant E1 as Expert 1
    participant E2 as Expert 2
    participant SR as Senior adjudicator
    participant PO as Policy owner

    EL->>X10: publish labeling batch (20% dual)
    X10->>E1: case
    X10->>E2: same case (dual subset)
    E1-->>X10: label
    E2-->>X10: label
    X10->>EL: agreement report
    EL->>SR: disagreements
    SR-->>EL: adjudicated labels
    SR->>PO: recurring ambiguity
    PO-->>EL: clarification, guide update
```

**Figure 40.2 Labeling with agreement measurement.**

### 40.4.5 Reporting Quality to Leadership

| Report element | Content |
| :--- | :--- |
| Headline | Production-weighted correct-resolution rate with interval, on the current held-out set version |
| By slice | Rate and interval for each protected slice; highlight changes beyond interval |
| Severe errors | Count on the severe-error set (must be zero for release) |
| Label quality | Agreement by field; share of ambiguous cases |
| Production signals | Override rate, reopen rate, complaints ([Chapter 48](048-complaints-metrics-fine.md)), to cross-check the offline view |

The report is produced by F4 on each release and monthly, so the quarterly review starts from the same evidence for everyone.


---

## 40.5 Verification

### 40.5.1 Reproducible Test

1. **Coverage check:** run `coverage_gaps` on the new set version against the last 90 days of production; no gaps for slices above threshold or designated high-consequence.
2. **Agreement check:** compute kappa per field and per slice on the dual-labeled subset; report against target.
3. **Separation check:** confirm that held-out cases do not appear in any harness change history or prompt.

### 40.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Slices above frequency threshold covered at minimum | 100% |
| High-consequence slices covered at their minimum | 100% |
| Inter-rater agreement (kappa) on remedy type | At or above agreed target |
| Scores reported with set version | 100% |
| Owner and refresh schedule | Named and recorded in F1 |

### 40.5.3 Sign-Off Evidence

- Sampling plan and coverage report.
- Agreement report by field and slice.
- Labeling guide version and policy clarifications.
- Results of the current-quality question on the new set.

### 40.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Production slice mix vs. set mix | Divergence beyond threshold |
| Set age since last refresh | Beyond cadence |
| Agreement on refresh batches | Below target |
| Ambiguity flags by slice | Rising (policy needs attention) |

---

## 40.6 Leadership Directive

> **Directive: fund and own a production-derived, expert-labeled evaluation set for every consequential workflow, and decide releases only on it.**
>
> **Owner:** Order exception workflow owner, with the head of customer operations for expert time.
>
> **Deliver:** an expert-labeled production sample to answer the current quality question now; a stratified, dual-labeled, versioned set with held-out split, labeling guide and refresh schedule within one quarter.
>
> **Evidence to bring to review:** coverage and agreement reports, set version history, and the answer to the current quality question.
>
> **Escalate immediately if:** expert agreement falls below target on a high-consequence slice; the set goes unrefreshed beyond its cadence; or release decisions cite unversioned or non-expert sets.
