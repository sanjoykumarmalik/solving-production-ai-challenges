# Chapter 25. Same Input, Different Decision

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X4 Agent Harness** assembles context and calls the model through the **X6 Model Gateway and Router**, and the **F6 Decision Record Ledger** stores each decision with its evidence. This chapter addresses decisions that change when the same case is run twice. Some variation is inherent in how models are served; much of it comes from avoidable differences in the context the harness assembles. The chapter shows how to measure decision stability, how to remove avoidable variation, how to handle the variation that remains, and why the recorded decision, not a re-run, is the authoritative answer.

---

## 25.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A customer complained that a goodwill credit had been denied. A customer service lead re-ran the case through the agent's diagnostic tool and the agent granted the credit. The lead escalated: if the agent gives different answers to the same question, how can its decisions be trusted, and which answer was right?

The platform team found three things. First, the "same case" was not the same input: the re-run fetched fresh tracking data, retrieved policy chunks in a different order, and included the current date. Second, even with frozen inputs, running the remedy step ten times on the original context gave the credit in six runs and denied it in four. Third, the case sat on a policy boundary: the delay was within an hour of the threshold that triggers a credit, and the carrier's timestamps used a different time zone than the policy assumed.

| Item | Detail |
| :--- | :--- |
| Symptom | Re-running a case produced a different decision; leadership questioned the reliability of all decisions. |
| Expected behavior | Decisions are stable on cases away from policy boundaries; boundary cases are detected and handled deliberately; the recorded decision is authoritative and re-runs are diagnostic only. |
| Observed behavior | Unmeasured instability; context assembled non-canonically; a boundary determined by the model rather than by code. |
| Business exposure | Inconsistent treatment of similar customers ([Chapter 45](045-segments-get-worse-remedies.md)); loss of trust; disputes where staff re-run cases and get different answers. |
| Urgency | Medium-high. |
| Accountable decision-maker | Order exception workflow owner. |
| Recommended first action | Stop using re-runs to adjudicate disputes; measure decision stability per slice on frozen inputs. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X4 Agent Harness; X6 Model Gateway and Router; X7 Context and Retrieval; F6 Decision Record Ledger; F4 Evaluation Service. |

---

## 25.2 Diagnosis

### 25.2.1 Sources of Variation

| Source | Example | Avoidable? |
| :--- | :--- | :--- |
| **Changed facts** | Fresh tracking data in the re-run | Not a fault: the facts changed. The comparison is invalid |
| **Non-canonical context** | Retrieval order, timestamps, unordered sets serialized differently | Yes |
| **Sampling settings** | Non-zero temperature on a decision step | Largely |
| **Serving nondeterminism** | Same inputs and settings still give different outputs | Not by the user of a hosted endpoint |
| **Boundary computed by the model** | Threshold comparisons left to the model's reading of timestamps | Yes: move to code |
| **Genuine ambiguity** | Policy text supports both readings | Not by engineering; needs policy clarification |

On serving nondeterminism, a widely discussed analysis of inference endpoints argues that the main cause of run-to-run differences at zero temperature is that the batch size used by the server depends on concurrent load, and that common inference kernels are not batch-invariant, so a request's numerical result can depend on what else the server is processing [1]. From the point of view of a single caller, this makes outputs vary even with identical inputs and settings. Teams using hosted models should plan for some residual variation regardless of their own settings.

### 25.2.2 Competing Causes for This Incident

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Re-run used different facts** | The diagnostic tool assembled fresh context. | Context digest of re-run differs from the recorded digest. | F6 context digest; diagnostic tool logs. |
| **Context not canonical** | Same facts, different serialization or order. | Frozen-fact re-runs with different digests. | X4 context assembly logs. |
| **Decision near boundary** | Small differences tip the outcome. | Delay within a small margin of the credit threshold. | Case facts; policy clause. |
| **Model does arithmetic on timestamps** | Model compares times across time zones. | Instructions ask the model to determine whether the threshold is met. | X4 instructions. |
| **Sampling temperature** | Decision step uses non-zero temperature. | Bundle parameters. | F3 bundle. |
| **Residual serving variation** | Variation persists after the above are fixed. | Flip rate on canonical inputs, zero temperature, code-computed boundary. | F4 stability runs. |

### 25.2.3 Measuring Stability

Stability is measured by running each case several times on **frozen, canonical** inputs and recording how often the decision changes.

```mermaid
flowchart LR
    SAMPLE["Stratified case sample<br/>(by slice)"] --> FREEZE["Freeze facts and context<br/>(stored bundle per case)"]
    FREEZE --> RUNS["Run step k times<br/>per case"]
    RUNS --> AGG["Per-case agreement:<br/>share of runs matching the mode"]
    AGG --> REPORT["Stability report:<br/>flip rate by slice,<br/>boundary vs non-boundary"]
```

**Figure 25.1 Stability measurement.** Freezing inputs separates model variation from changes in facts.

> **Calculated expectation, illustrative.** With *k* = 10 runs per case, a case is "unstable" if fewer than 9 of 10 runs agree. If a case's true probability of the majority decision is 0.6, as in the incident, the probability that 9 or more of 10 runs agree on either decision is about 0.048, so the test will flag it about 95% of the time. If the true probability is 0.99, the probability of 9 or more agreeing runs is about 0.996, so it will almost never be flagged. Ten runs is enough to separate clearly unstable cases from stable ones; it is not enough to estimate small instability rates precisely.

---

## 25.3 Prescriptive Solution

### 25.3.1 Immediate Containment

1. The recorded decision is authoritative. Disputes are resolved by examining the recorded evidence ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)), not by re-running the agent.
2. Change the diagnostic tool to replay recorded context by default, and to label any re-run with fresh facts as a new decision, not a check of the old one.
3. Review the disputed case under the policy, with a human decision.

### 25.3.2 Durable Fix: Remove Avoidable Variation, Handle the Rest

**1. Canonical context assembly.** The harness serializes context deterministically: stable ordering of retrieved chunks (by score, then by chunk identifier), canonical time zone and formatting for timestamps, sorted keys, and no wall-clock values unless the step needs them. The context digest in K3 then identifies the true input.

**2. Code computes boundaries.** Thresholds, time differences, amount limits and eligibility rules are computed by deterministic code from facts, and the results are provided to the model as facts ("delay_hours: 23.4, credit_threshold_hours: 24, threshold_met: false"). The model applies judgment where judgment is needed; it does not do arithmetic that code can do. This aligns with keeping policy logic out of instructions (Chapters [10](010-policy-retired-last-quarter.md) and [20](020-prompt-edit-broke-forty.md)).

**3. Decision steps use the lowest sampling variability the provider offers.** Settings are part of the bundle and recorded in K5.

**4. Measure stability per slice and release on it.** The regression gate ([Chapter 20](020-prompt-edit-broke-forty.md)) includes a stability check for consequential steps: the flip rate on frozen inputs must not exceed an agreed limit per slice.

**5. Detect and route boundary cases.** Cases whose computed facts fall within a margin of a policy threshold, or whose stability is low on a quick multi-sample check, are routed deliberately: either to a deterministic rule (if policy defines the tie-break) or to human review.

**6. For high-consequence steps, consider multi-sample agreement.** Running the step several times and requiring agreement (or taking the majority) reduces variation at a proportional cost in tokens and latency. It is justified only where the consequence of an inconsistent decision exceeds that cost, and only after the avoidable sources are removed.

```mermaid
flowchart TD
    FACTS["Case facts"] --> CODE["Deterministic code computes<br/>thresholds, durations, eligibility"]
    CODE --> MARGIN{"Within boundary margin?"}
    MARGIN -- "yes" --> RULE{"Policy defines<br/>tie-break?"}
    RULE -- "yes" --> DET["Apply tie-break rule"]
    RULE -- "no" --> HUM["X10 human decision"]
    MARGIN -- "no" --> CTX["Canonical context<br/>with computed facts"]
    CTX --> MODEL["Model step<br/>(lowest variability settings)"]
    MODEL --> HC{"High-consequence step?"}
    HC -- "no" --> REC["Record decision in F6"]
    HC -- "yes" --> MS["Multi-sample agreement"]
    MS -- "agree" --> REC
    MS -- "disagree" --> HUM
    DET --> REC
    HUM --> REC
```

**Figure 25.2 Handling variation by design.** Boundary cases never reach the model as open questions, and disagreements on high-consequence steps go to a human.

### 25.3.3 Choosing the Number of Samples

> **Calculated expectation, illustrative.** Suppose a step's per-run probability of the correct decision on a case is 0.8, and runs are independent. With three samples and a majority rule, the probability that the majority is correct is 0.8³ + 3 × 0.8² × 0.2 = 0.512 + 0.384 = 0.896. With a unanimous rule (all three must agree, otherwise human review), the probability of an automated wrong decision is 0.2³ = 0.008, and the probability of sending the case to review is 1 − 0.8³ − 0.2³ = 0.48. Real runs are not fully independent, so actual gains are smaller; these figures show the shape of the trade-off, not its size.

The unanimous rule converts instability into review workload. That is the right outcome for unstable cases, but review capacity is finite ([Chapter 72](072-approval-queue-eight-hundred.md)), so it works only after avoidable variation has been removed.

### 25.3.4 Explaining Variation to Leadership and Staff

The incident escalated because a reasonable person saw two answers and concluded that neither could be trusted. The explanation that restores trust is specific, not general.

| Question | Answer the platform should be able to give with evidence |
| :--- | :--- |
| Was the re-run the same input? | Compare context digests. If they differ, list the facts that changed |
| How stable is this step in general? | Unstable rate by slice from the latest stability report |
| Was this case near a boundary? | Computed facts and the margin, from the decision record |
| What decides boundary cases? | The policy tie-break rule, or human review |
| Which answer stands? | The recorded decision, unless a human review record overrides it |

Staff who handle disputes should be trained on this table, and the diagnostic tool should present these answers directly rather than a bare re-run result.

### 25.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| More code, less model | Boundary logic moves into deterministic services | Code is cheaper to test and explain |
| Multi-sample cost | Two to three times the tokens on selected steps | Apply only to high-consequence steps and slices |
| Boundary routing load | More cases to review | Margins set narrowly; policy owners define tie-breaks |
| Canonicalization effort | Harness library changes | One-time platform investment |

### 25.3.6 Residual Risk

- Residual serving variation remains on hosted models; stability is measured, not guaranteed.
- Genuine policy ambiguity cannot be engineered away; it must be resolved by the policy owner.
- Multi-sample agreement can produce consistent wrong answers when runs share a systematic error.

### 25.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Step output is creative text for review | Variation is acceptable; stability checks are not needed. |
| Self-hosted inference with batch-invariant kernels | Residual variation can be very small; verify by measurement. |
| Very high volume, low consequence | Single sample, no boundary routing beyond code-computed facts. |

### 25.3.8 The Decision Leadership Must Make

1. **The recorded decision is the answer.** Re-runs are diagnostic and cannot overturn a decision without human review.
2. **Policy owners define tie-breaks** for boundary cases, or accept the review workload of not doing so.
3. **Set stability limits** for consequential steps as part of release criteria.

---

## 25.4 Engineering Execution

### 25.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Diagnostic tool replays recorded context by default | Platform team |
| 2 | Canonical context serialization in harness library | Platform team (X4, X7) |
| 3 | Computed-fact services for thresholds and eligibility | Workflow team |
| 4 | Boundary margin detection and routing | Workflow team |
| 5 | Stability measurement in F4 and in the regression gate | Platform team (F4) |
| 6 | Multi-sample agreement for designated steps | Platform team (library); workflow team (designation) |
| 7 | Tie-break rules from policy owners | Policy owner |

### 25.4.2 Canonical Context and Computed Facts

```python
"""Canonical context assembly and code-computed boundary facts."""
import hashlib
import json
from datetime import datetime, timezone


def to_utc_iso(ts):
    dt = datetime.fromisoformat(ts)
    if dt.tzinfo is None:
        raise ValueError(f"timestamp without zone: {ts}")
    return dt.astimezone(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")


def computed_delay_facts(promised_ts, actual_or_now_ts, threshold_hours, margin_hours):
    promised = datetime.fromisoformat(to_utc_iso(promised_ts).replace("Z", "+00:00"))
    actual = datetime.fromisoformat(to_utc_iso(actual_or_now_ts).replace("Z", "+00:00"))
    delay_h = round((actual - promised).total_seconds() / 3600, 2)
    return {
        "delay_hours": delay_h,
        "credit_threshold_hours": threshold_hours,
        "threshold_met": delay_h >= threshold_hours,
        "within_boundary_margin": abs(delay_h - threshold_hours) <= margin_hours,
    }


def canonical_context(facts, chunks):
    ordered_chunks = sorted(chunks, key=lambda c: (-round(c["score"], 6), c["chunk_id"]))
    payload = {
        "facts": facts,
        "policy_chunks": [{"chunk_id": c["chunk_id"], "text": c["text"]} for c in ordered_chunks],
    }
    text = json.dumps(payload, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
    digest = hashlib.sha256(text.encode("utf-8")).hexdigest()
    return text, digest
```

### 25.4.3 Stability Measurement

```python
"""Per-case and per-slice stability on frozen inputs."""
from collections import Counter, defaultdict


def stability(runs_by_case, slice_of, agree_threshold=0.9):
    """runs_by_case: {case_id: [decision, ...]} from k frozen-input runs."""
    by_slice = defaultdict(lambda: {"cases": 0, "unstable": 0})
    unstable_cases = []
    for case_id, decisions in runs_by_case.items():
        mode, count = Counter(decisions).most_common(1)[0]
        agreement = count / len(decisions)
        s = by_slice[slice_of(case_id)]
        s["cases"] += 1
        if agreement < agree_threshold:
            s["unstable"] += 1
            unstable_cases.append((case_id, mode, round(agreement, 2)))
    for s in by_slice.values():
        s["unstable_rate"] = round(s["unstable"] / s["cases"], 4) if s["cases"] else None
    return dict(by_slice), unstable_cases
```

### 25.4.4 Dispute Handling

```mermaid
sequenceDiagram
    autonumber
    participant CS as Customer service
    participant DT as Diagnostic tool
    participant F6 as F6 Ledger
    participant X10 as X10 Review

    CS->>DT: dispute on case
    DT->>F6: fetch recorded decision, evidence, context digest
    F6-->>DT: record
    DT->>DT: replay with recorded context (diagnostic only)
    DT-->>CS: recorded decision, evidence, replay agreement
    CS->>X10: request human review if evidence questionable
    X10->>F6: new decision record linked to original
```

**Figure 25.3 Dispute handling.** A re-run informs a human reviewer; it never replaces the recorded decision on its own.

### 25.4.5 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Diagnostic re-runs | Replay mode by default; fresh-fact mode labeled as a new decision |
| Stability gate | Flip rate per slice within agreed limit for consequential steps |
| Boundary margin | Configured per threshold, reviewed with the policy owner |
| Multi-sample | Enabled per step in the bundle, with token budget recorded |

Recovery: when a stability regression appears after a model or bundle change, roll back ([Chapter 93](093-rollback-prompt-not-behavior.md)) and investigate; when instability is found in past decisions on a slice, review the boundary cases on that slice for consistency of treatment ([Chapter 45](045-segments-get-worse-remedies.md)).

---

## 25.5 Verification

### 25.5.1 Reproducible Test

1. **Canonicalization test:** assemble context for the same facts with shuffled retrieval results and mixed time zones; the digest must be identical.
2. **Stability test:** run a stratified sample of 300 cases ten times each on frozen inputs; report unstable rates by slice, boundary and non-boundary.
3. **Boundary routing test:** cases within the margin are routed to the tie-break rule or human review in 100% of trials.
4. **Dispute flow test:** a diagnostic re-run cannot change the recorded decision without a linked human review record.

### 25.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Context digest stable under shuffled inputs | 100% |
| Boundary computations done by model | None for defined thresholds |
| Unstable rate on non-boundary cases, consequential steps | Below agreed limit per slice |
| Boundary cases reaching the model without routing | Zero |
| Decisions changed by re-run without human review | Zero |

### 25.5.3 Sign-Off Evidence

- Canonicalization test results.
- Stability report by slice, before and after the changes.
- Tie-break rules signed by the policy owner.

### 25.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Stability on sentinel set ([Chapter 21](021-provider-updated-model.md)) | Unstable rate above limit |
| Boundary-routed volume | Sudden rise (possible change in facts or policy) |
| Multi-sample disagreement rate | Rise on any designated step |
| Disputes where replay disagrees with record | Rise above baseline |

---

## 25.6 Leadership Directive

> **Directive: make decisions stable by design, route boundary cases deliberately, and treat the recorded decision as the answer.**
>
> **Owner:** Order exception workflow owner.
>
> **Deliver:** replay-by-default diagnostics now; canonical context, code-computed boundaries, stability gating, boundary routing and policy tie-breaks within one quarter.
>
> **Evidence to bring to review:** stability by slice before and after, the canonicalization test, and tie-break rules.
>
> **Escalate immediately if:** unstable rates exceed limits on a consequential slice; staff overturn decisions by re-running; or policy owners cannot define tie-breaks for high-volume boundaries.

---

## References

Retrieved 2026-12-11.

1. He, H., with Thinking Machines Lab. "Defeating Nondeterminism in LLM Inference." Thinking Machines Lab: Connectionism, 10 September 2025. <https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/>
