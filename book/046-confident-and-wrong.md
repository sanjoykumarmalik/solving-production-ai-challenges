# Chapter 46. The Agent Is Confident and Wrong

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X4 Agent Harness** decides whether a decision proceeds automatically or escalates to the **X10 Human Review and Approval Service**. Many harnesses use a confidence signal for that choice. This chapter addresses a confidence signal that does not mean what it says: decisions marked highly confident are wrong at a material rate. It shows how to measure calibration, how to build a better uncertainty signal from several sources, and how to set escalation thresholds from calibrated confidence, error cost and reviewer capacity.

---

## 46.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The remedy step's output schema included a `confidence` field from 0 to 1, and the harness escalated decisions below 0.7 to human review. About 8% of decisions escalated. Sampled review ([Chapter 44](044-reviewers-approve-without-reading.md)) found that the error rate among decisions with confidence above 0.9 was about 6%, close to the error rate among decisions between 0.7 and 0.9. Confidence barely separated right from wrong. Most errors were never seen by a human, because they were reported as confident.

| Item | Detail |
| :--- | :--- |
| Symptom | Decisions marked high-confidence are wrong at a material rate; the escalation threshold does not capture errors. |
| Expected behavior | The uncertainty signal used for escalation is calibrated (stated confidence matches observed accuracy) and discriminates errors; thresholds are set from measured error capture at an agreed review volume. |
| Observed behavior | Model's self-reported confidence used directly, never calibrated; threshold chosen by intuition. |
| Business exposure | Errors bypass review; review capacity spent on cases that were right. |
| Urgency | High for consequential steps. |
| Accountable decision-maker | Order exception workflow owner, with the evaluation lead. |
| Recommended first action | Measure calibration and error capture of the current signal on labeled cases; do not rely on it until it is calibrated. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X4 Agent Harness; X10 Human Review and Approval Service; F4 Evaluation Service. |

---

## 46.2 Diagnosis

### 46.2.1 Calibration and Discrimination

Two properties matter for an escalation signal.

| Property | Question | Measured by |
| :--- | :--- | :--- |
| **Calibration** | When the signal says 0.9, is the decision right 90% of the time? | Reliability diagram; expected calibration error |
| **Discrimination** | Does the signal rank wrong decisions below right ones? | Error capture at a given review volume; area under the curve |

A signal can be calibrated but weakly discriminating (everything near 0.9, which is the true average accuracy), or discriminating but miscalibrated (it ranks well, but its numbers are off). Escalation needs discrimination above all; calibration makes thresholds interpretable.

Miscalibration of neural networks is well documented. A widely cited study reported that "modern neural networks, unlike those from a decade ago, are poorly calibrated," and that "temperature scaling – a single-parameter variant of Platt Scaling – is surprisingly effective at calibrating predictions" [1]. Confidence that a language model states in its output is a further step removed: it is generated text, not a probability, and it should be treated as a weak signal until measured.

### 46.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Self-reported confidence is uninformative** | The number does not track accuracy. | Reliability diagram is flat; error capture near random. | F4 calibration analysis. |
| **Errors concentrated in confident slices** | Some slices are confidently wrong. | Error rate by slice among high-confidence decisions. | Sampled review by slice. |
| **Threshold arbitrary** | 0.7 chosen without data. | No record of threshold rationale. | Bundle history. |
| **Missing stronger signals** | Better uncertainty signals exist but are unused. | Agreement across samples, validation outcomes, novelty scores not recorded. | X4 design. |
| **Labels noisy** | Some "errors" are label errors. | Expert agreement on sampled cases ([Chapter 40](040-cannot-tell-agent-better.md)). | Labeling data. |

### 46.2.3 Measuring the Current Signal

```python
"""Reliability and error capture for an escalation signal."""


def reliability(points, bins=10):
    """points: [(confidence in [0,1], correct: bool)]"""
    buckets = [[] for _ in range(bins)]
    for c, ok in points:
        idx = min(bins - 1, int(c * bins))
        buckets[idx].append((c, ok))
    rows, ece, n = [], 0.0, len(points)
    for i, b in enumerate(buckets):
        if not b:
            continue
        mean_conf = sum(c for c, _ in b) / len(b)
        acc = sum(1 for _, ok in b if ok) / len(b)
        rows.append({"bin": i, "n": len(b), "mean_conf": round(mean_conf, 3), "accuracy": round(acc, 3)})
        ece += abs(mean_conf - acc) * len(b) / n
    return rows, round(ece, 4)


def error_capture(points, review_share):
    """Share of all errors captured if the lowest-signal review_share of cases is escalated."""
    ranked = sorted(points, key=lambda p: p[0])
    k = int(len(ranked) * review_share)
    errors_total = sum(1 for _, ok in ranked if not ok)
    errors_captured = sum(1 for _, ok in ranked[:k] if not ok)
    return round(errors_captured / errors_total, 3) if errors_total else None
```

If escalating the lowest 8% of cases by the signal captures, say, only 12% of errors, the signal is barely better than random selection, which would capture 8%.

```mermaid
flowchart LR
    LAB["Labeled sample<br/>(sampled review)"] --> SIG["Signal value per case"]
    SIG --> REL["Reliability diagram,<br/>calibration error"]
    SIG --> CAP["Error capture vs<br/>review share curve"]
    REL --> VERD{"Calibrated and<br/>discriminating?"}
    CAP --> VERD
    VERD -- "no" --> BUILD["Build composite signal<br/>(Section 46.3.2)"]
    VERD -- "yes" --> THR["Set threshold<br/>(Section 46.3.3)"]
```

**Figure 46.1 Evaluating an escalation signal.**

### 46.2.4 Why a Number in the Output Is Not a Probability

When the schema asks the model for a `confidence` field, the model produces a number the way it produces any other text: as a plausible continuation given the context. Several things shape that number that have nothing to do with the decision's accuracy.

| Influence | Effect on the stated number |
| :--- | :--- |
| Instructions that describe the threshold | The model learns that numbers below 0.7 cause escalation and may avoid them |
| Fluency of the reasoning it just wrote | Coherent reasoning reads as certain, whether or not the facts support it |
| Examples in the prompt | Numbers in examples anchor the distribution |
| Model updates ([Chapter 21](021-provider-updated-model.md)) | The distribution of stated numbers can shift with no change in accuracy |

The first row is the most damaging and the easiest to fix: the harness should never tell the model what threshold triggers escalation. Better still, stated confidence should be one input among many, weighted by how much it actually predicts errors on labeled data.


---

## 46.3 Prescriptive Solution

### 46.3.1 Immediate Containment

1. Stop treating the self-reported confidence as reliable. Add escalation rules based on known risk: slices with high sampled error rates, amounts above a limit, and novelty ([Chapter 47](047-new-exception-type-improvised.md)).
2. Measure calibration and error capture of the current signal on the latest sampled-review labels.

### 46.3.2 Durable Fix: A Composite, Calibrated Uncertainty Signal

**1. Combine several signals.** No single source is reliable, but several weak sources combined can discriminate well. Candidate inputs:

| Signal | What it captures | Cost |
| :--- | :--- | :--- |
| Agreement across multiple samples ([Chapter 25](025-same-input-different-decision.md)) | Instability on the case | Extra model calls |
| Validation and repair outcomes ([Chapter 22](022-invalid-json-one-in-two-hundred.md)) | Output needed repair | None (already recorded) |
| Distance to policy thresholds ([Chapter 25](025-same-input-different-decision.md)) | Boundary cases | None (computed facts) |
| Novelty score ([Chapter 47](047-new-exception-type-improvised.md)) | Unfamiliar case | Small |
| Retrieval quality ([Chapter 12](012-right-document-wrong-paragraph.md)) | Weak or conflicting policy evidence | None (recorded) |
| Slice error history | Known hard slices | None (from sampling) |
| Self-reported confidence | Model's own view | None |
| Disagreement with a deterministic policy-table expectation | Divergence from the standard remedy | None |

**2. Fit a calibration model on labeled data.** A simple model (for example, logistic regression) maps these inputs to a probability of error, trained on sampled-review labels and validated on held-out labels. Its output is calibrated by construction on the training distribution and re-checked on new data.

**3. Recalibrate on a schedule and after changes.** Model changes, bundle changes and new exception types shift the relationship between signals and errors. Recalibration uses the latest labels.

**4. Report calibration in the release evidence.** Each release reports the reliability diagram and error capture at the planned review volume.

### 46.3.3 Setting the Threshold From Error Cost and Review Capacity

The escalation threshold is a business decision: it trades reviewer time against errors that reach customers. With a discriminating signal, the trade-off curve can be drawn and leadership chooses a point on it.

| Review share | Errors captured (illustrative) | Reviews per minute at baseline | Errors reaching customers (share of decisions) |
| :--- | :--- | :--- | :--- |
| 5% | 40% | 0.6 | 3.0% |
| 10% | 60% | 1.2 | 2.0% |
| 15% | 72% | 1.8 | 1.4% |
| 20% | 80% | 2.4 | 1.0% |

> **Calculated expectation, illustrative.** The table assumes a 5% overall error rate and a composite signal with the capture curve shown. Reviews per minute use the baseline of 12 decisions per minute (assumption A1). For example, at a 10% review share, 1.2 decisions per minute are reviewed, 60% of errors are captured, and 5% × 40% = 2.0% of decisions reach customers in error. During the surge (assumption A3, 120 per minute), a 10% review share would mean 12 reviews per minute, nearly double the approval capacity of about 6.67 per minute (assumption A10). The threshold that is affordable at baseline is not affordable in a surge, so surge thresholds must be planned in advance ([Chapter 72](072-approval-queue-eight-hundred.md)).

The threshold can also vary by consequence: a lower bar for escalation on high-value remedies and a higher bar on low-value ones, so that review capacity goes where error cost is highest.

### 46.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Multi-sample signals cost tokens | Higher cost per decision | Use on consequential steps only |
| Calibration needs labels | Ongoing sampled review | Sampling plan already exists ([Chapter 44](044-reviewers-approve-without-reading.md)) |
| Composite model adds complexity | Another component to maintain | Simple, interpretable model; versioned with the bundle |
| Capacity limits thresholds | Fewer errors captured in surges | Pre-planned surge thresholds and degradation modes |

### 46.3.5 Residual Risk

- Errors the signal cannot see (confident, stable, typical-looking wrong decisions) remain; sampled review estimates their rate.
- Calibration drifts; scheduled recalibration bounds the drift.
- Reviewers may trust escalated cases less or more depending on how signals are shown; screen design matters ([Chapter 44](044-reviewers-approve-without-reading.md)).

### 46.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| All consequential decisions are reviewed anyway | Signal used for prioritizing review order, not for escalation. |
| Very low error cost | Threshold can favor fewer reviews. |
| Too few labels to calibrate | Use rule-based escalation (slices, amounts, novelty) until labels accumulate. |

### 46.3.7 The Decision Leadership Must Make

1. **Choose the operating point** on the error-capture curve: how much review capacity buys how many captured errors, at baseline and in surges.
2. **Require calibration evidence** for any confidence signal used for escalation.

---

## 46.4 Engineering Execution

### 46.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Rule-based escalation for risky slices, amounts, novelty | Workflow team |
| 2 | Record candidate signals per decision in K3 | Platform team (X4 library) |
| 3 | Calibration model training and validation | Evaluation lead |
| 4 | Threshold selection with workflow owner | Workflow owner; evaluation lead |
| 5 | Recalibration schedule and triggers | Evaluation lead |
| 6 | Surge thresholds planned with customer operations | Workflow owner; head of customer operations |

### 46.4.2 Composite Signal

```python
"""Composite error-probability model from recorded signals (logistic regression, no external deps)."""
from math import exp


def sigmoid(z):
    return 1.0 / (1.0 + exp(-z))


FEATURES = ["sample_disagreement", "needed_repair", "near_boundary", "novelty", "weak_retrieval",
            "slice_error_rate", "low_self_confidence", "differs_from_policy_table"]


def fit(rows, labels, lr=0.1, epochs=500, l2=0.01):
    w = [0.0] * (len(FEATURES) + 1)
    for _ in range(epochs):
        grad = [0.0] * len(w)
        for r, y in zip(rows, labels):
            x = [1.0] + [float(r[f]) for f in FEATURES]
            p = sigmoid(sum(wi * xi for wi, xi in zip(w, x)))
            for i, xi in enumerate(x):
                grad[i] += (p - y) * xi
        n = len(rows)
        w = [wi - lr * (g / n + l2 * wi * (i > 0)) for i, (wi, g) in enumerate(zip(w, grad))]
    return w


def error_probability(w, r):
    x = [1.0] + [float(r[f]) for f in FEATURES]
    return sigmoid(sum(wi * xi for wi, xi in zip(w, x)))
```

The label `y` is 1 when sampled review found the decision wrong. The model is validated on held-out labels with the reliability and error-capture functions from Section 46.2.3 before use.

### 46.4.3 Escalation Policy

```yaml
# Escalation policy for the remedy step (illustrative)
step: decide-remedy
signal: composite-error-prob@3
calibration:
  trained_on: sampled-review-2026-09..2026-11
  validated_ece: 0.021
  error_capture_at_10pct: 0.61
thresholds:
  baseline:
    amount_above_limit: 0.05      # escalate if error prob > 5%
    default: 0.15
  surge:                          # pre-approved, activated by incident commander
    amount_above_limit: 0.08
    default: 0.30
always_escalate: [novel_exception_type, policy_table_disagreement_on_amount]
recalibrate:
  cadence: monthly
  triggers: [model_change, bundle_change, new_exception_type]
```

### 46.4.4 Rollout Controls and Recovery

```mermaid
flowchart LR
    TRAIN["Train on labeled sample"] --> VAL["Validate on held-out labels"]
    VAL --> SHADOW["Shadow: compute signal,<br/>do not act, compare with sampled review"]
    SHADOW --> ACT["Use for escalation"]
    ACT --> MON["Monthly calibration check"]
    MON -- "drift" --> TRAIN
```

**Figure 46.2 Introducing a composite signal.**

| Control | Setting |
| :--- | :--- |
| Signal version | Recorded in K3 for every decision |
| Threshold changes | Bundle releases with capacity check |
| Surge thresholds | Pre-approved; activation logged |

### 46.4.5 Showing the Signal to Reviewers

Escalated cases reach reviewers with the reasons that drove the signal: "samples disagreed on remedy type," "amount within 5% of authority limit," "exception type seen fewer than 20 times," rather than a bare probability. Reasons focus attention on what to check, which supports the review design in [Chapter 44](044-reviewers-approve-without-reading.md). Reviewers' decisions on escalated cases also become labels for the next calibration.

### 46.4.6 Runbook: Errors Found Among Confident Decisions

| Step | Action |
| :--- | :--- |
| 1 | Group the errors by slice and by signal components; look for a slice the signal does not flag |
| 2 | Check for recent model, bundle or policy changes that could shift the signal-error relationship |
| 3 | Add a rule-based escalation for the slice while recalibrating |
| 4 | Recalibrate on fresh labels including the new errors; validate on held-out labels |
| 5 | Re-check escalation volume against capacity before releasing the new signal version |


---

## 46.5 Verification

### 46.5.1 Reproducible Test

1. **Calibration:** on held-out labels, the reliability diagram is within tolerance and expected calibration error is below target.
2. **Discrimination:** error capture at the planned review share meets target.
3. **Capacity:** the planned review share at baseline and surge thresholds fits reviewer capacity (assumption A10) or has an approved response.

### 46.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Expected calibration error on held-out labels | Below agreed target |
| Error capture at planned review share | At or above agreed target |
| Escalation volume vs. reviewer capacity | Within capacity at baseline; surge plan approved |
| Decisions with signal version recorded | 100% |

### 46.5.3 Sign-Off Evidence

- Reliability diagram and error-capture curve.
- Threshold rationale with capacity calculation.
- Surge threshold approval.

### 46.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Error rate among non-escalated decisions (sampled) | Above expected from curve |
| Escalation share | Outside planned band |
| Calibration on fresh labels | Drift beyond tolerance |

---

## 46.6 Leadership Directive

> **Directive: escalate on evidence, not on the model's word. Use a calibrated signal, and choose the escalation threshold from error cost and reviewer capacity.**
>
> **Owner:** Order exception workflow owner, with the evaluation lead.
>
> **Deliver:** rule-based escalation for known risks and a calibration check of the current signal now; a composite calibrated signal, threshold selection with capacity analysis, surge thresholds and recalibration within one quarter.
>
> **Evidence to bring to review:** reliability diagram, error-capture curve, and escalation volume against capacity.
>
> **Escalate immediately if:** sampled error rates among non-escalated decisions exceed expectations; calibration drifts beyond tolerance; or escalation volume exceeds reviewer capacity without an approved plan.

---

## References

Retrieved 2026-12-11.

1. Guo, C., G. Pleiss, Y. Sun, and K. Q. Weinberger. "On Calibration of Modern Neural Networks." *Proceedings of the 34th International Conference on Machine Learning*, PMLR 70 (2017): 1321–1330. <https://proceedings.mlr.press/v70/guo17a.html>
