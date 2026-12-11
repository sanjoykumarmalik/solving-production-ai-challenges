# Chapter 41. The Model Judge Agrees With Itself, Not With Experts

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **F4 Evaluation Service** scores agent outputs against evaluation sets ([Chapter 40](040-cannot-tell-agent-better.md)). Some outputs, such as customer messages and justifications, cannot be scored by exact comparison, so F4 uses a model as a judge. This chapter addresses a judge whose scores diverge from expert review: it rewards what models like, not what experts require. It requires judges to be calibrated against expert labels before they gate any release, monitored for drift, and designed to reduce known biases.

---

## 41.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The notification harness was evaluated by a model judge that scored each customer message from 1 to 5 against a rubric: accurate, clear, empathetic, policy-compliant. Over six months, judge scores rose steadily as the team iterated on instructions. Customer service leads, meanwhile, complained that messages had become long, apologetic and vague about dates.

A calibration exercise had three senior representatives score 200 messages using the same rubric. Their scores agreed with each other well. They agreed with the judge poorly. The judge rated long, warm messages highly even when they omitted the new delivery date; it rated short, precise messages lower. The judge used the same model family as the notification harness, and the team had tuned the harness's instructions by watching the judge's scores.

| Item | Detail |
| :--- | :--- |
| Symptom | Automated judge scores rose while expert assessment of the same outputs fell. |
| Expected behavior | Judges are calibrated against expert labels on a held-out set before gating releases; agreement is monitored; biases are mitigated by design. |
| Observed behavior | Judge never calibrated; harness tuned to the judge; judge shared biases with the harness's model. |
| Business exposure | Releases approved on a misleading metric; customer messages worsened; time spent optimizing the wrong target. |
| Urgency | High wherever judges gate releases. |
| Accountable decision-maker | Order exception workflow owner, with the evaluation lead. |
| Recommended first action | Remove the judge from release gates until calibrated; use expert sampling for the next release decision. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F4 Evaluation Service; F3 Release and Configuration (gates). |

---

## 41.2 Diagnosis

### 41.2.1 Known Judge Biases

Research on using language models as judges has documented systematic biases. One widely cited study examines "position, verbosity, and self-enhancement biases," along with limited reasoning ability, and proposes mitigations for some of them [1]. In an enterprise setting, these appear as:

| Bias | What it looks like here | Effect on the harness if tuned to the judge |
| :--- | :--- | :--- |
| **Verbosity** | Longer messages score higher | Messages grow longer |
| **Self-enhancement** | Outputs in the judge model's own style score higher | Harness converges on the judge's style |
| **Position** | In pairwise comparisons, the first (or second) option is favored | Spurious preference in A/B comparisons |
| **Rubric drift** | The judge weights "empathy" over "accuracy" despite the rubric | Accuracy erodes while scores rise |
| **Missing facts** | Judge cannot check facts it was not given | Wrong dates pass if the judge lacks the decision record |

The last row is a design failure, not a model bias: a judge asked whether a message is "accurate" without access to the decision record can only judge plausibility.

### 41.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Judge never calibrated** | No measurement of agreement with experts. | No calibration record. | F4 judge registry. |
| **Goodhart effect** | Harness tuned to the judge's preferences. | Judge score gains without expert score gains on the same outputs. | Calibration set results over time. |
| **Judge lacks ground truth** | Judge did not see the decision record. | Judge prompt contents. | F4 judge configuration. |
| **Shared model family** | Judge and harness share biases. | Same model family. | Bundle and judge configuration. |
| **Holistic rubric** | One score blends accuracy and tone. | Rubric structure. | F4 configuration. |

### 41.2.3 Evidence

```python
"""Judge-expert agreement on a calibration set."""
from statistics import mean


def agreement_report(cases):
    """cases: [{'judge': int, 'experts': [int, int, ...], 'length': int}] scores 1..5"""
    rows = []
    for c in cases:
        expert = mean(c["experts"])
        rows.append((c["judge"], expert, c["length"]))
    within_one = mean(1.0 if abs(j - e) <= 1 else 0.0 for j, e, _ in rows)
    bias = mean(j - e for j, e, _ in rows)
    long_cases = [r for r in rows if r[2] > sorted(x[2] for x in rows)[len(rows) // 2]]
    short_cases = [r for r in rows if r not in long_cases]
    length_bias = (mean(j - e for j, e, _ in long_cases) - mean(j - e for j, e, _ in short_cases)
                   if long_cases and short_cases else 0.0)
    return {"within_one_point": round(within_one, 3),
            "mean_judge_minus_expert": round(bias, 3),
            "length_bias": round(length_bias, 3)}
```

A positive `length_bias` (the judge over-scores long messages relative to short ones, compared with experts) is direct evidence of verbosity bias.

```mermaid
sequenceDiagram
    autonumber
    participant WT as Workflow team
    participant H as Notification harness
    participant J as Judge (same model family)
    participant EX as Expert reviewers

    loop instruction iterations
        WT->>H: adjust instructions
        H->>J: messages on eval set
        J-->>WT: score rises
    end
    WT->>EX: calibration exercise (200 messages)
    EX-->>WT: expert scores fall, poor agreement with judge
```

**Figure 41.1 Reconstruction.** Each iteration optimized the judge's preferences, not the experts' requirements.

### 41.2.4 Optimizing Against a Measure Changes the Measure

When a team repeatedly changes a harness and keeps the changes that raise a judge's score, the harness learns the judge. This is a version of the familiar warning that a measure used as a target stops being a good measure. The judge's score keeps rising because the harness is moving toward what the judge rewards, whether or not experts agree. The longer the loop runs, the larger the gap.

Three practices keep the loop honest.

| Practice | Effect |
| :--- | :--- |
| Tune on a development set; decide on a held-out set the team has not seen | Gains that come from fitting specific cases do not appear on held-out cases |
| Check judge gains against fresh expert scores at each release | A gap between the two trends is visible within one cycle |
| Use a judge from a different model family than the harness | Reduces the chance that both share the same preferences |

The incident had none of the three: the team tuned and decided on the same set, experts were consulted after six months, and the judge and harness shared a model family.


---

## 41.3 Prescriptive Solution

### 41.3.1 Immediate Containment

1. Remove the judge from release gates for the notification harness.
2. Use expert sampling ([Chapter 44](044-reviewers-approve-without-reading.md)'s sampling plan) for the next release decision.
3. Re-evaluate recent releases on the expert-scored calibration set and roll back any that reduced expert scores.

### 41.3.2 Durable Fix: Calibrated, Decomposed, Monitored Judges

**1. Decompose the rubric; check facts with code.** Split "accuracy" from "tone." Factual claims (remedy, amount, dates, actions) are checked deterministically against the decision record ([Chapter 36](036-handoffs-lose-context.md)'s consistency check). The judge scores only what code cannot: clarity, tone, completeness of explanation. Each criterion is scored separately on an anchored scale with examples.

**2. Give the judge the ground truth it needs.** Where the judge assesses anything factual or policy-related, it receives the decision record and policy clause. A judge without ground truth can only judge plausibility.

**3. Calibrate before gating.** A judge may gate releases only after its agreement with expert labels on a held-out calibration set meets a target, per criterion and per slice. The calibration set is labeled by experts ([Chapter 40](040-cannot-tell-agent-better.md)) and never used to tune harnesses or judge prompts.

**4. Reduce known biases by design.** Use a different model family for the judge than for the harness where possible; randomize order in pairwise comparisons and score both orders; normalize or cap length effects (for example, by including length guidance in the rubric and checking length-score correlation in calibration).

**5. Monitor drift.** Each release cycle, experts score a fresh sample; judge-expert agreement is recomputed. A drop below target suspends the judge from gating and triggers recalibration.

**6. Version judges like bundles.** A judge's model, prompt and rubric form a versioned artifact. Changing the judge changes scores; comparisons across judge versions are not valid.

```mermaid
flowchart TD
    OUT["Harness output"] --> FACT["Deterministic fact checks<br/>vs decision record"]
    OUT --> JUDGE["Judge (versioned):<br/>clarity, tone, explanation<br/>(separate anchored scores)"]
    FACT --> AGG["Evaluation result"]
    JUDGE --> AGG
    subgraph Calibration["Calibration loop"]
        EXP["Expert labels on<br/>held-out calibration set"] --> CAL["Agreement per criterion,<br/>per slice, bias checks"]
        CAL --> OK{"Meets target?"}
        OK -- "yes" --> GATE["Judge may gate releases"]
        OK -- "no" --> SUSP["Judge advisory only;<br/>recalibrate"]
    end
    JUDGE -. "scores on calibration set" .-> CAL
```

**Figure 41.2 Judges in the evaluation pipeline.** Facts are checked by code; judges score the rest and gate only when calibrated.

### 41.3.3 Calibration Targets

| Criterion | Agreement measure | Example target |
| :--- | :--- | :--- |
| Clarity (1–5 anchored) | Share within one point of expert median; weighted kappa | 85% within one point |
| Tone (1–5 anchored) | Same | 85% within one point |
| Explanation completeness | Binary agreement; kappa | Kappa at or above expert-expert kappa minus a margin |
| Pairwise preference | Agreement with expert preference, both orders | 80% with position-swapped consistency |
| Bias checks | Length-score correlation difference vs experts | Not significantly different from experts |

Targets are examples; the evaluation lead sets them relative to expert-expert agreement, since a judge cannot be expected to agree with experts more than experts agree with each other.

### 41.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Expert calibration effort | Ongoing expert time | Small fresh samples per cycle; shared across harnesses |
| Different judge model | Extra provider or model to manage | Pin and monitor like any dependency ([Chapter 21](021-provider-updated-model.md)) |
| Decomposed rubric | More scores to interpret | Gate on a small number of criteria |
| Judges suspended | Slower releases when judge fails calibration | Expert sampling as fallback |

### 41.3.5 Residual Risk

- Calibration holds for the output distribution it was measured on; a very different harness version may produce outputs outside it.
- Experts themselves may have blind spots; agreement measures consistency, not truth.
- Judges add cost to every evaluation run ([Chapter 100](100-token-spend-faster-than-volume.md)).

### 41.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Output can be checked exactly (structured remedy) | No judge; deterministic comparison. |
| Low-stakes internal text | Uncalibrated judge acceptable as a development aid, never as a gate. |
| Expert agreement itself is low | Clarify criteria before building a judge. |

### 41.3.7 The Decision Leadership Must Make

1. **No uncalibrated judge gates a release.**
2. **Fund recurring expert calibration samples.**
3. **Require factual criteria to be checked by code** against recorded decisions, not by judges.

---

## 41.4 Engineering Execution

### 41.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Remove judge from gates; expert sampling for next release | Evaluation lead |
| 2 | Re-evaluate recent releases on calibration set | Evaluation lead; workflow team |
| 3 | Decompose rubric; move fact checks to code | Workflow team |
| 4 | Judge registry with versions and calibration status | Platform team (F4) |
| 5 | Calibration set and process | Evaluation lead with customer operations experts |
| 6 | Bias checks (order swap, length) in calibration | Platform team |
| 7 | Drift monitoring per release cycle | Evaluation lead |

### 41.4.2 Judge Registry Entry

```yaml
# F4 judge registry (illustrative)
judge: notification-tone-clarity
version: 4.1.0
model: judge-model-fixed-id          # different family from notification harness
rubric:
  criteria:
    clarity: {scale: 1-5, anchors: rubric/clarity_anchors_v3.md}
    tone: {scale: 1-5, anchors: rubric/tone_anchors_v3.md}
    explanation_complete: {scale: binary, definition: rubric/explanation_v2.md}
  inputs: [message_text, decision_record, customer_language]
  excluded: [factual_accuracy]       # checked by code
calibration:
  set: notification-calibration@v3   # held out, expert-labeled
  last_run: 2026-12-02
  results:
    clarity_within_one: 0.88
    tone_within_one: 0.86
    explanation_kappa: 0.71
    expert_expert_explanation_kappa: 0.78
    length_bias_vs_experts: 0.04
  status: gating_allowed
drift_check:
  cadence: each_release_cycle
  fresh_expert_sample: 60
  suspend_if_below_target: true
```

### 41.4.3 Pairwise Comparison With Order Swap

```python
"""Pairwise judge comparison with position-bias control."""


def pairwise(judge, a, b, context):
    first = judge(context, a, b)          # returns 'A', 'B' or 'tie'
    second = judge(context, b, a)         # swapped
    second_mapped = {"A": "B", "B": "A", "tie": "tie"}[second]
    if first == second_mapped:
        return first, True                # consistent across orders
    return "tie", False                   # inconsistent: treat as no preference


def preference_rate(judge, pairs, context_of):
    wins = {"A": 0, "B": 0, "tie": 0}
    inconsistent = 0
    for a, b in pairs:
        result, consistent = pairwise(judge, a, b, context_of(a))
        wins[result] += 1
        inconsistent += 0 if consistent else 1
    return wins, inconsistent / len(pairs) if pairs else 0.0
```

A high inconsistency rate is itself a finding: the judge cannot tell the outputs apart reliably, and its preferences should not drive decisions.

### 41.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Judge gating status | Set only by calibration results in the registry |
| Judge changes | New version; recalibrate before gating |
| Harness tuning | May use the dev set with the judge; never the calibration set |
| Release reports | Show judge version and calibration date next to every judge score |

### 41.4.5 Where Judges Fit

| Use | Judge appropriate? | Condition |
| :--- | :--- | :--- |
| Developer feedback during iteration | Yes | Development set only; not a gate |
| Release gate on tone and clarity | Yes | Calibrated, monitored, decomposed rubric |
| Release gate on factual accuracy | No | Use deterministic checks against records |
| Release gate on policy compliance | Limited | Only with the policy clause provided and calibration on policy-labeled cases; deterministic checks preferred |
| Production monitoring of sampled outputs | Yes | As a triage signal for expert review, not as a final label |
| Fairness checks ([Chapter 45](045-segments-get-worse-remedies.md)) | Limited | Judges can carry the same biases being measured; prefer outcome-based measures |

### 41.4.6 Runbook: Judge Agreement Drops

| Step | Action |
| :--- | :--- |
| 1 | Suspend the judge from gating (registry status to advisory) |
| 2 | Inspect disagreements by criterion and slice; look for length, style or language patterns |
| 3 | Check whether the judge model's identifier or serving changed ([Chapter 21](021-provider-updated-model.md)) |
| 4 | Check whether recent harness changes moved outputs outside the calibration distribution |
| 5 | Revise anchors or rubric, release a new judge version, recalibrate on held-out cases |


---

## 41.5 Verification

### 41.5.1 Reproducible Test

1. **Calibration:** run the judge on the held-out calibration set; compute agreement per criterion and bias checks; compare with targets.
2. **Seeded bias:** create pairs of messages identical in content but differing in length or apology phrases; experts rate them equal on clarity; the judge must not systematically prefer the longer one beyond tolerance.
3. **Fact separation:** feed messages with wrong dates; the deterministic check must fail them regardless of judge score.

```mermaid
flowchart LR
    CAL["Calibration set<br/>(expert-labeled, held out)"] --> RUN["Judge scores"]
    RUN --> AG["Agreement per criterion"]
    RUN --> BIAS["Length and order bias checks"]
    AG --> DEC{"All targets met?"}
    BIAS --> DEC
    DEC -- "yes" --> GATE["Gating allowed"]
    DEC -- "no" --> ADV["Advisory only"]
```

**Figure 41.3 Judge calibration gate.**

### 41.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Judges gating releases with current calibration | 100% |
| Agreement per criterion | At or above target |
| Length and order bias | Within tolerance |
| Factual criteria scored by judges | None |
| Drift check performed each release cycle | Yes |

### 41.5.3 Sign-Off Evidence

- Calibration report with agreement and bias checks.
- Judge registry entries.
- Re-evaluation of recent releases on expert scores.

### 41.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Judge-expert agreement on fresh samples | Below target |
| Judge score trend vs. expert score trend | Divergence |
| Average output length after releases | Rising with judge scores (possible verbosity optimization) |
| Pairwise inconsistency rate | Rising |

---

## 41.6 Leadership Directive

> **Directive: a model judge may gate a release only after it agrees with experts on held-out cases, and facts are always checked by code.**
>
> **Owner:** Order exception workflow owner, with the evaluation lead.
>
> **Deliver:** remove the uncalibrated judge from gates now; decomposed rubrics, code-based fact checks, a judge registry with calibration status, bias controls and drift monitoring within one release cycle.
>
> **Evidence to bring to review:** calibration reports, judge-expert trend, and bias check results.
>
> **Escalate immediately if:** a judge's agreement falls below target while it gates releases; judge and expert trends diverge; or a harness is tuned on the calibration set.

---

## References

Retrieved 2026-12-11.

1. Zheng, L., et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." NeurIPS 2023 Datasets and Benchmarks Track. arXiv:2306.05685. <https://arxiv.org/abs/2306.05685>
