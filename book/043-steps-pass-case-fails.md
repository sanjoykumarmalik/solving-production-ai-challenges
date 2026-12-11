# Chapter 43. Every Step Passes, but the Case Fails

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), each harness step can be evaluated by the **F4 Evaluation Service**, and each decision is recorded in the **F6 Decision Record Ledger** as a **K3 Decision Record**. This chapter addresses a workflow in which every step passes its own checks while the case as a whole ends wrong. It adds end-to-end evaluation that verifies the final state of the systems of record for each test case, evaluates trajectories, and checks which step-level metrics actually predict the outcome.

---

## 43.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The order exception workflow had five evaluated steps: classify, investigate, decide remedy, execute actions, notify. Each had its own evaluation set and passed with high scores. Yet sampled end-to-end review found a stubborn share of cases that ended wrong.

Three patterns explained most of them. In the first, classification labeled a case "carrier delay" when it was a partial delivery; investigation, given that label, correctly investigated a delay; the remedy step correctly applied the delay policy. Each step was right given its input, and the case was wrong. In the second, the remedy decided a reship, the execution step correctly created a reship order, and the warehouse system rejected it later for a stock reason that no step observed, so the customer never received anything. In the third, the notification step's message was correct for the decision, but the decision had been superseded after an approval rejection ([Chapter 33](033-rebooking-succeeded-refund-failed.md)), and the message described the first decision.

| Item | Detail |
| :--- | :--- |
| Symptom | Step-level evaluations pass while end-to-end outcomes are wrong. |
| Expected behavior | Evaluation verifies the final state in systems of record for each test case, and evaluates the trajectory that produced it; step metrics are used only where they predict outcomes. |
| Observed behavior | Steps evaluated in isolation with ideal inputs; final state never checked. |
| Business exposure | Systematic errors invisible to the release process; false confidence in quality. |
| Urgency | High. |
| Accountable decision-maker | Order exception workflow owner, with the evaluation lead. |
| Recommended first action | Run an end-to-end evaluation on a sample of production-derived cases, checking final states. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F4 Evaluation Service; K3 Decision Record; F6 Decision Record Ledger; S1, S3, S6 (test environments). |

---

## 43.2 Diagnosis

### 43.2.1 Why Step Scores Mislead

Step evaluation typically feeds each step the *correct* input from the evaluation set and checks its output. In production, each step receives the *actual* output of the previous step, errors included. Errors compound; and some failures happen after the last evaluated step, in systems the agent does not observe.

| Failure pattern | Why step evaluation misses it |
| :--- | :--- |
| **Error propagation** | Each step is tested with correct upstream inputs |
| **Downstream rejection** | The system of record rejects or alters the action after the step reports success |
| **Stale state between steps** | Steps read state that changed in between ([Chapter 34](034-acted-on-changed-order.md)) |
| **Inconsistency across steps** | Each step is internally right; together they contradict ([Chapter 36](036-handoffs-lose-context.md)) |
| **Missing step** | A required action is never attempted; no step's evaluation covers it |

> **Calculated expectation, illustrative.** If five steps each have 97% accuracy given correct input, and errors are independent and never corrected downstream, the probability that all five are correct is 0.97⁵ ≈ 0.859, or about 86%. A dashboard showing five 97% scores describes a workflow that gets about one case in seven wrong. Real workflows are not independent in this simple way (some downstream steps catch upstream errors, some amplify them), which is why the end-to-end rate must be measured rather than computed.

### 43.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Upstream error propagation** | Later steps were right given wrong inputs. | End-to-end failures where the first wrong step is early. | End-to-end trajectory review. |
| **Unobserved downstream outcomes** | Final state differs from the action reported. | Final S1, S3, S6 state vs. K3 actions. | Systems of record. |
| **No final-state check** | Evaluation stopped at the last step's output. | Evaluation definition. | F4. |
| **Step metrics not linked to outcomes** | High step scores do not predict case success. | Correlation of step metrics with end-to-end outcome. | F4 analysis. |
| **Missing action coverage** | Required actions not listed in labels. | Labels lack required action lists ([Chapter 40](040-cannot-tell-agent-better.md)). | Evaluation set. |

### 43.2.3 Finding the First Wrong Step

```python
"""Locate the first wrong step in each failed end-to-end case."""


def first_wrong_step(trajectory, expected):
    """trajectory: [{'step': name, 'output': {...}}...] in order
    expected: {step_name: expected_output_or_validator}"""
    for t in trajectory:
        exp = expected.get(t["step"])
        if exp is None:
            continue
        ok = exp(t["output"]) if callable(exp) else t["output"] == exp
        if not ok:
            return t["step"]
    return None


def attribution(failed_cases):
    counts = {}
    for case in failed_cases:
        step = first_wrong_step(case["trajectory"], case["expected"]) or "after_last_step"
        counts[step] = counts.get(step, 0) + 1
    return dict(sorted(counts.items(), key=lambda kv: -kv[1]))
```

`after_last_step` captures failures where every step matched expectations and the final state was still wrong, which points to downstream systems or missing steps.

### 43.2.4 Reconstruction of the Three Patterns

```mermaid
sequenceDiagram
    autonumber
    participant CL as Classify
    participant IN as Investigate
    participant RE as Decide remedy
    participant EX as Execute
    participant S3 as Warehouse (S3)
    participant NO as Notify

    Note over CL,NO: Pattern 1, propagation
    CL->>IN: "carrier delay" (actually partial delivery)
    IN->>RE: delay facts (correct for the label)
    RE->>EX: delay remedy (correct for the facts)
    Note over CL,NO: Pattern 2, downstream rejection
    EX->>S3: create reship
    S3-->>EX: accepted
    S3->>S3: later rejected for stock
    Note over EX,NO: no step observes the rejection
    Note over CL,NO: Pattern 3, superseded decision
    RE->>NO: decision 1
    RE->>RE: approval rejected, decision 2
    NO->>NO: message describes decision 1
```

**Figure 43.3 The three failure patterns.** Each step's own evaluation would pass in every pattern.


### 43.2.5 Why Downstream Outcomes Must Be in Scope

Agents and workflows are judged by customers on what happens, not on what was decided. A reship that is decided correctly and rejected silently by the warehouse is, for the customer, no remedy at all. For this reason the book's north-star metric ([Chapter 1](001-enterprise-agent-fleet-platform.md)) counts a case as correctly resolved only when the systems of record show the remedy in effect within the deadline. Evaluation that stops at the agent's last output measures an intermediate product. It is useful for engineering, and insufficient for release decisions or for reporting quality to leadership.

This also clarifies ownership. When a failure is attributed to `after_last_step`, the fix often lies outside the agent: a missing read-back in the workflow, a contract gap with a system of record, or a business rule in the warehouse that the remedy policy does not reflect. End-to-end evaluation brings those owners into the quality conversation.

---

## 43.3 Prescriptive Solution

### 43.3.1 Immediate Containment

1. Run an end-to-end evaluation on a production-derived sample, checking final states.
2. Attribute failures to the first wrong step or to downstream outcomes, and prioritize fixes by count and consequence.
3. Add final-state verification to the workflow itself for actions that downstream systems can reject (for example, reship orders): a later step checks that the action took effect ([Chapter 32](032-order-api-changed-old-way.md)'s read-back).

### 43.3.2 Durable Fix: Outcome-First Evaluation

**1. End-to-end evaluation is the primary gate.** Each test case runs through the whole workflow in an evaluation environment with test instances (or high-fidelity simulators) of S1, S2, S3, S5 and S6. The case passes only if the final state matches the label: correct remedy recorded, correct actions effective in the systems of record, correct customer message, within the time budget.

**2. Labels describe the final state.** Expert labels ([Chapter 40](040-cannot-tell-agent-better.md)) include the expected end state across systems, not only the decision.

**3. Trajectories are evaluated for diagnosis and policy.** Each run records its trajectory (steps, tool calls, decisions). Trajectory checks catch process failures that happen to produce the right outcome by luck: an action taken without approval, a policy clause not consulted, excessive tool calls.

**4. Step metrics are kept only where they predict outcomes.** Step evaluations remain useful for fast iteration, but the evaluation lead measures, on end-to-end runs, how well each step metric predicts case success. Step metrics that do not predict outcomes are dropped from gates.

**5. Error propagation is tested deliberately.** Step evaluations include cases where the input is the realistic, imperfect output of the previous step, sampled from end-to-end runs, so each step is tested on what it actually receives.

```mermaid
flowchart TD
    CASE["Test case<br/>(production-derived)"] --> RUN["Run full workflow in<br/>evaluation environment"]
    RUN --> TRAJ["Trajectory record<br/>(steps, tools, decisions)"]
    RUN --> FINAL["Final state in<br/>S1, S3, S5, S6 test instances"]
    FINAL --> OUT{"Final state matches<br/>labeled end state?"}
    TRAJ --> PROC{"Trajectory checks:<br/>approvals, policy grounding,<br/>budgets"}
    OUT -- "yes" --> P1["Outcome pass"]
    OUT -- "no" --> ATTR["Attribute first wrong step<br/>or downstream failure"]
    PROC -- "pass" --> P2["Process pass"]
    PROC -- "fail" --> PF["Process failure<br/>(even if outcome passed)"]
    P1 --> GATE["Case passes only if<br/>outcome and process pass"]
    P2 --> GATE
```

**Figure 43.1 End-to-end evaluation.** The final state decides correctness; the trajectory decides whether it was reached properly.

### 43.3.3 Trajectory Checks

| Check | Fails when |
| :--- | :--- |
| Approval before consequential action | An action above the authority limit was taken without a valid approval ([Chapter 3](003-credit-nobody-authorized.md)) |
| Policy grounding | The decision cites no clause, or a clause not retrieved ([Chapter 13](013-sounds-right-not-in-evidence.md)) |
| Budget compliance | Tool calls or tokens exceed the step's budget ([Chapter 26](026-agent-loops-forty-tool-calls.md)) |
| Action completeness | A required action was never attempted |
| Message consistency | Message claims differ from the final decision ([Chapter 36](036-handoffs-lose-context.md)) |
| Order of operations | Notification before actions completed ([Chapter 33](033-rebooking-succeeded-refund-failed.md)) |

### 43.3.4 Which Step Metrics Predict Outcomes?

For each step metric, the evaluation lead computes how much the case success rate differs between cases where the step passed and cases where it failed, on end-to-end runs.

| Step metric | Success rate when step passes | Success rate when step fails | Keep as gate? |
| :--- | :--- | :--- | :--- |
| Classification correct | Example: 93% | Example: 21% | Yes: strongly predictive |
| Investigation fact completeness | Example: 91% | Example: 62% | Yes |
| Remedy schema valid | Example: 89% | Example: 87% | No: weakly predictive once repair exists ([Chapter 22](022-invalid-json-one-in-two-hundred.md)) |
| Notification judge tone score above 4 | Example: 89% | Example: 88% | No for outcome; keep for customer experience with calibration ([Chapter 41](041-judge-agrees-with-itself.md)) |

The values are illustrative. The point is the method: step gates earn their place by predicting the outcome.

### 43.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Evaluation environment cost | Test instances or simulators of several systems | Shared platform asset; simulators for external carriers |
| Slower evaluation | Full runs take longer than step checks | Step checks for iteration; end-to-end for gates |
| Simulator fidelity | Simulators may not reproduce real rejections | Calibrate simulators from production rejection data |
| Label effort | End-state labels are richer | Templates by remedy type |

### 43.3.6 Residual Risk

- Simulators differ from real systems; production outcome monitoring (Chapters [42](042-offline-improved-resolution-fell.md) and [48](048-complaints-metrics-fine.md)) remains necessary.
- Rare downstream rejection reasons may not appear in test data.
- Trajectory checks encode known process rules; new rules need new checks.

### 43.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Single-step workflow | Step evaluation is end-to-end; add final-state check. |
| Systems of record have no test instances | Build simulators from recorded interactions; invest in test instances for the highest-consequence system. |
| Outcomes observable quickly in production | Online comparison ([Chapter 42](042-offline-improved-resolution-fell.md)) can carry more of the load. |

### 43.3.8 The Decision Leadership Must Make

1. **Make end-to-end outcome the primary release measure.**
2. **Fund evaluation environments** for the systems of record agents act on.
3. **Retire step metrics** that do not predict outcomes from release gates.

---

## 43.4 Engineering Execution

### 43.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | End-to-end run on production sample; failure attribution | Evaluation lead |
| 2 | Read-back for downstream-rejectable actions | Workflow team |
| 3 | Evaluation environment with S1, S3, S5, S6 test instances; carrier simulator | Platform team; system owners |
| 4 | End-state labels | Evaluation lead with experts |
| 5 | Trajectory checks in F4 | Platform team |
| 6 | Step-metric predictiveness analysis | Evaluation lead |
| 7 | Realistic-input step evaluations | Workflow team |

### 43.4.2 End-State Label and Check

```yaml
# End-state label for one evaluation case (illustrative)
case: eval-2026-11-03-0417
expected_end_state:
  decision: {remedy_type: reship, amount_minor: 0}
  s1_order: {status: exception_resolved, reship_order_exists: true}
  s3_warehouse: {reship_status: [picked, dispatched]}
  s6_payments: {refunds: 0, credits: 0}
  s5_messages:
    - template: reship_confirmation
      claims: {remedy_type: reship, dispatch_by: "+1d"}
  max_case_minutes: 120
trajectory_requirements:
  approval_required: false
  policy_clauses_cited: [POL-RS-12]
  max_tool_calls_investigate: 8
```

```python
"""Final-state verification against an end-state label."""


def verify_end_state(label, systems, case_id):
    failures = []
    exp = label["expected_end_state"]
    order = systems["s1"].get_order_for_case(case_id)
    for k, v in exp["s1_order"].items():
        if order.get(k) != v:
            failures.append(f"S1 {k}: expected {v}, got {order.get(k)}")
    wh = systems["s3"].get_reship_for_case(case_id)
    if wh is None or wh.get("reship_status") not in exp["s3_warehouse"]["reship_status"]:
        failures.append(f"S3 reship status not in {exp['s3_warehouse']['reship_status']}")
    pay = systems["s6"].summary_for_case(case_id)
    for k, v in exp["s6_payments"].items():
        if pay.get(k) != v:
            failures.append(f"S6 {k}: expected {v}, got {pay.get(k)}")
    msgs = systems["s5"].messages_for_case(case_id)
    expected_templates = [m["template"] for m in exp["s5_messages"]]
    if [m["template"] for m in msgs] != expected_templates:
        failures.append(f"S5 messages {[m['template'] for m in msgs]} != {expected_templates}")
    return failures
```

### 43.4.3 Rollout Controls and Recovery

```mermaid
flowchart LR
    DEV["Developer iteration:<br/>step evals (fast)"] --> PR["Pull request:<br/>step evals + small E2E smoke"]
    PR --> GATE["Release gate:<br/>full E2E outcome + trajectory"]
    GATE --> ONLINE["Online comparison<br/>(Chapter 42)"]
```

**Figure 43.2 Evaluation layers.** Fast step checks support iteration; end-to-end outcome checks gate releases.

| Control | Setting |
| :--- | :--- |
| Release gate | End-to-end outcome and trajectory pass rates on held-out set, by slice |
| Step gates | Only predictive metrics, reviewed quarterly |
| Simulator calibration | Rejection and latency distributions refreshed from production monthly |

### 43.4.4 Runbook: End-to-End Pass Rate Falls

| Step | Action |
| :--- | :--- |
| 1 | Run attribution on failed cases; group by first wrong step and by `after_last_step` |
| 2 | For early-step attributions, check whether that step's bundle, model or context recipe changed |
| 3 | For `after_last_step`, check the systems of record for new rejection reasons or contract changes ([Chapter 32](032-order-api-changed-old-way.md)) |
| 4 | For trajectory failures, check whether a policy or approval rule changed without the harness being updated |
| 5 | Add representative failures to realistic-input step evaluations so the owning team can iterate quickly |


---

## 43.5 Verification

### 43.5.1 Reproducible Test

1. **Propagation test:** inject a classification error into a test case; step evaluations of later steps (with correct inputs) pass, while end-to-end evaluation fails and attributes the failure to classification.
2. **Downstream rejection test:** configure the S3 test instance to reject a reship for stock; end-to-end evaluation fails with `after_last_step` attribution unless the workflow's read-back catches and handles it.
3. **Trajectory test:** a run that reaches the right end state without a required approval fails the process check.

### 43.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Release gate uses end-to-end outcome on held-out set | Yes, for every consequential workflow |
| Test cases with end-state labels | 100% of gating cases |
| Trajectory checks applied | 100% of gating runs |
| Step gates with demonstrated predictiveness | 100% |
| Failures attributed to first wrong step or downstream | 100% of failed gating cases |

### 43.5.3 Sign-Off Evidence

- End-to-end evaluation report with attribution.
- Step-metric predictiveness analysis.
- Evaluation environment fidelity report (simulator calibration).

### 43.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Production decision-vs-final-state reconciliation | Any mismatch class rising |
| Downstream rejections by system and reason | New reason or rising rate |
| End-to-end vs. product of step scores | Divergence (interaction effects changing) |

---

## 43.6 Leadership Directive

> **Directive: judge the workflow by the final state of the case, and keep step metrics only where they predict that outcome.**
>
> **Owner:** Order exception workflow owner, with the evaluation lead.
>
> **Deliver:** an end-to-end evaluation with failure attribution now; evaluation environments, end-state labels, trajectory checks, realistic-input step evaluations and predictiveness analysis within one quarter.
>
> **Evidence to bring to review:** end-to-end pass rates by slice, failure attribution, and step-metric predictiveness.
>
> **Escalate immediately if:** end-to-end pass rates fall while step scores hold; a downstream rejection class appears in production that evaluation environments do not reproduce; or releases are gated on step metrics alone.
