# Chapter 88. Is It the Model, the Prompt, the Data, or the Tool?

> **Context in brief.** When the agent in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) makes a wrong decision, the cause could be the model, the behavior bundle (prompt, policy and configuration), the data the agent saw, a tool that returned something wrong, or plain run-to-run variation. Incident triage often stalls on this question, because each team can argue that the evidence points elsewhere. This chapter sets a structured triage procedure built on differential replay: re-running the recorded case with one factor changed at a time. It uses the **F5 Telemetry and Trace Store** for evidence, the **F3 Release and Configuration Service** for versions, and the **F6 Decision Record Ledger** for what was decided.

---

## 88.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A group of cases received rebooking offers on a carrier that did not serve the destination. The workflow team blamed the model: it had "hallucinated" the carrier. The model relationship owner pointed out that the provider had made no change. The platform team noted a new prompt release two days earlier. The data team noted that the carrier coverage table had been refreshed the same week. After three days of discussion, an engineer looked at the recorded tool outputs and found that the coverage lookup tool had returned an empty list for some destinations after the refresh; the agent, told by the prompt to "choose a reasonable carrier" when no coverage data was present, did so. The cause was the data, and the prompt made it worse. Nobody had a procedure that would have found this in an hour.

| Item | Detail |
| :--- | :--- |
| Symptom | Triage stalls on whether the cause is model, prompt, data, tool or variation. |
| Expected behavior | A structured procedure classifies the cause from recorded evidence within an agreed time. |
| Observed behavior | Argument from opinion; no replay capability; tool outputs not consulted. |
| Business exposure | Slow containment; wrong fixes; recurrences. |
| Urgency | High; every quality incident needs this. |
| Accountable decision-maker | Head of AI platform engineering. |
| Recommended first action | Record tool outputs and versions for every step; build a replay harness. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F5; F3; F6; X4 Agent Harness; X6; X7; X9. |

---

## 88.2 Diagnosis

### 88.2.1 The Five Candidate Causes

| Cause | What it means | Typical evidence |
| :--- | :--- | :--- |
| Data | Inputs to the agent were wrong or missing | Recorded tool or retrieval output is incorrect against the system of record |
| Tool | Tool behaved wrongly (wrong output, wrong action, wrong error) | Tool output differs from what the system returned; action effect differs from request |
| Behavior bundle | Prompt, policy or configuration led to the decision | Replay with the previous bundle gives the right decision |
| Model | The model's behavior changed or is wrong for this input | Replay with the previous model version gives the right decision; or no version gives it |
| Variation | The same inputs sometimes produce this decision | Replays with identical inputs disagree ([Chapter 25](025-same-input-different-decision.md)) |

Causes combine, as in the incident. The procedure must allow a primary cause and contributing causes.

### 88.2.2 Differential Replay

Replay re-runs a recorded step with its recorded inputs: the case context, retrieval results, tool outputs and the bundle and model versions in force. Tools are not called; their recorded outputs are returned. Changing one factor at a time isolates its effect.

| Replay | Factors held | Factor changed | If the decision becomes correct |
| :--- | :--- | :--- | :--- |
| R0: as recorded | All | None, repeated N times | If decisions vary, variation is involved |
| R1: corrected data | Bundle, model | Tool and retrieval outputs replaced with correct values | Data or tool is a cause |
| R2: previous bundle | Data, model | Bundle version before the last release | Bundle is a cause |
| R3: previous model | Data, bundle | Model version before the last change | Model change is a cause |
| R4: alternative model | Data, bundle | A qualified different model ([Chapter 24](024-primary-model-down-fallback.md)) | Problem is model-specific, not prompt-wide |

```mermaid
flowchart TD
    S["Wrong decision, recorded step"] --> R0{"R0: replay N times<br/>same inputs"}
    R0 -->|"Mixed results"| V["Variation involved<br/>(Ch 25)"]
    R0 -->|"Always wrong"| D{"Recorded inputs correct<br/>vs system of record?"}
    V --> D
    D -->|No| R1{"R1: replay with<br/>corrected inputs"}
    R1 -->|Correct| DT["Data or tool primary"]
    R1 -->|Still wrong| R2
    D -->|Yes| R2{"R2: previous bundle"}
    R2 -->|Correct| B["Bundle primary"]
    R2 -->|Still wrong| R3{"R3: previous model"}
    R3 -->|Correct| M["Model change primary"]
    R3 -->|Still wrong| N["Long-standing defect:<br/>bundle and model both"]
```

**Figure 88.1 Triage by differential replay.**

### 88.2.3 How Many Replays to Rule Out Variation

*Calculated expectation. If a wrong decision occurs with probability p on each replay, the chance of seeing no wrong decision in N replays is (1 − p)ᴺ.*

| Probability of wrong decision per run | 5 replays | 10 replays | 20 replays |
| :--- | :--- | :--- | :--- |
| 0.1 | 0.59 | 0.35 | 0.12 |
| 0.2 | 0.33 | 0.11 | 0.01 |
| 0.3 | 0.17 | 0.03 | < 0.001 |
| 0.5 | 0.03 | 0.001 | < 0.001 |

The reverse question matters as well. If R0 is wrong in every one of 10 replays, the wrong decision is not a rare draw; it is what this input reliably produces. If it is wrong in only some, a fix must change the probability, and its verification must replay many times. The procedure uses 10 replays by default, which catches a 30% variation with about 97% probability.

### 88.2.4 What Must Be Recorded

Replay is only possible if the step's inputs were recorded. The trace contract ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)) records identifiers and timings; replay needs content: the assembled context, retrieval results and tool outputs. That content is sensitive, so it goes into a replay store with restricted access and shorter retention, under the rules of [Chapter 54](054-secrets-in-traces.md), not into general traces.

| Recorded item | Store | Retention (illustrative) |
| :--- | :--- | :--- |
| Bundle version, model version, tool versions | F5 spans and F6 record | As F5 and F6 |
| Assembled context and model outputs | Replay store, access-controlled | 30 days |
| Tool and retrieval outputs | Replay store | 30 days |
| System-of-record values at decision time (for comparison) | Read during triage from S1–S9 history where available | Per system |

### 88.2.5 Evidence Query

```sql
-- Group wrong decisions by versions and tool-output anomalies to form hypotheses
SELECT d.bundle_version, d.model_version,
       count(*) AS wrong_decisions,
       count(*) FILTER (WHERE t.output_empty) AS with_empty_tool_output,
       min(d.decided_ts) AS first_seen
FROM f6_decisions d
JOIN f4_flagged_wrong w ON w.decision_id = d.decision_id
LEFT JOIN replay_tool_outputs t ON t.decision_id = d.decision_id AND t.tool = :suspect_tool
WHERE d.decided_ts BETWEEN :start AND :end
GROUP BY 1, 2
ORDER BY first_seen;
```

In the incident, this query would have shown that nearly all wrong decisions had an empty coverage-tool output, under both the old and the new bundle.

### 88.2.6 Finding the Earliest Wrong Step

The wrong action is often committed several steps after the error that caused it. A case that commits a wrong rebooking at step four may have classified the exception wrongly at step one. Replaying step four alone would blame step four's inputs, which were themselves wrong outputs of an earlier step. Triage therefore walks backwards through the case's steps, using the trace links of [Chapter 85](085-cannot-reconstruct-what-agent-did.md):

| At each step, walking backwards from the commit | Conclusion | Next |
| :--- | :--- | :--- |
| Inputs correct, output wrong | This is the earliest wrong step | Replay here |
| Inputs already wrong | The error came from an earlier step or source | Move to the step or tool that produced the wrong input |
| Inputs and output correct | This step is not involved | Return to the later step and recheck |

In the illustrative incident, the classification and policy-lookup steps were correct; the coverage lookup returned an empty list; and the selection step acted on it. The earliest wrong step was the tool call, which is why replaying the selection step with corrected tool output (R1) was decisive.

---

## 88.3 Prescriptive Solution

### 88.3.1 Immediate Containment

1. Contain first, per [Chapter 87](087-page-someone-for-wrong-answer.md): roll back the most recent release if it aligns, or route the category to humans.
2. Start triage with the replay procedure on a sample of wrong decisions.
3. Record hypotheses and evidence in a triage record, not in chat.

### 88.3.2 Durable Fix: Procedure, Tooling and Record

**1. A fixed triage procedure** (88.2.2): replay as recorded, check inputs against systems of record, then change one factor at a time.

**2. A replay harness** that runs a recorded step with substituted bundle, model or inputs, without side effects: tools return recorded or corrected outputs and no action is committed.

**3. A replay store** with recorded inputs for every consequential step, access-controlled, retained long enough for triage.

**4. A triage record** for each incident: sample cases, replays run, results, primary and contributing causes, and the evidence for each. The record feeds the postmortem ([Chapter 91](091-postmortem-blamed-the-model.md)).

**5. Time objectives.** For example, primary cause classified within 4 hours of triage start for P1-affecting incidents.

**6. Cause-specific next steps.**

| Primary cause | Next step | Owner |
| :--- | :--- | :--- |
| Data | Fix source; add input validation or data contract test ([Chapter 11](011-delayed-means-different-things.md)) | Data owner |
| Tool | Fix tool; add contract test ([Chapter 32](032-order-api-changed-old-way.md)) | Tool owner |
| Bundle | Fix prompt or policy; add evaluation case ([Chapter 20](020-prompt-edit-broke-forty.md)) | Workflow team |
| Model | Pin previous version; qualify change ([Chapter 21](021-provider-updated-model.md)) | Model relationship owner |
| Variation | Reduce variance or add check ([Chapter 25](025-same-input-different-decision.md)) | Workflow team |

### 88.3.3 Why Replay Instead of Inspection

Reading the model's output and reasoning feels faster, but it invites argument: the output can be read as a model error, a prompt error or a data error depending on who reads it. Replay converts the question into experiments with yes-or-no answers. In the incident, R1 (corrected coverage data) would have produced the right carrier, establishing data as primary within the first hour. R2 with the old bundle, still given the empty coverage data, would have refused to choose a carrier, showing the new prompt as a contributing cause.

### 88.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Replay store | Sensitive content stored | Access control, short retention, [Chapter 54](054-secrets-in-traces.md) rules |
| Replay cost | Model calls for each replay | Sample of cases; 10 replays each; small next to incident cost |
| Procedure discipline | Slower than an expert's hunch in easy cases | Easy cases finish R0 and R1 quickly |
| Previous model availability | Provider may retire versions | Use alternative model (R4) as substitute |

### 88.3.5 Residual Risk

- If inputs were not recorded (for example, older cases beyond retention), replay is impossible; triage falls back to inspection.
- Provider-side nondeterminism or version retirement can make R3 unreliable.
- Multi-step errors (wrong step one, consequences at step four) need replay of the earliest wrong step, which the procedure must locate first.

### 88.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Content recording prohibited | Rely on synthetic reproduction from structured fields; slower triage. |
| Deterministic rules-heavy workflow | Inspection may suffice; replay for agentic steps only. |
| Self-hosted model | R3 always possible; pin weights by hash. |

### 88.3.7 The Decision Leadership Must Make

1. **Mandate the triage procedure** and the triage record for every quality incident.
2. **Fund the replay harness and replay store**, accepting the governed storage of sensitive content.
3. **Set the classification time objective.**

---

## 88.4 Engineering Execution

### 88.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Replay store with access control | Observability team; security |
| 2 | Replay harness with substitution | Harness team |
| 3 | Triage record template in incident tooling | Operations |
| 4 | Procedure document and training | Head of AI platform engineering |
| 5 | Triage drill | Evaluation team; operations |

### 88.4.2 Replay Harness

```python
"""Replay a recorded step with one factor substituted, without side effects."""


def replay(step, harness, runs=10, bundle=None, model=None, input_overrides=None):
    inputs = dict(step["recorded_inputs"])          # context, retrieval, tool outputs
    if input_overrides:
        inputs.update(input_overrides)
    results = []
    for _ in range(runs):
        decision = harness.run(
            case_context=inputs["context"],
            bundle_version=bundle or step["bundle_version"],
            model_version=model or step["model_version"],
            tool_responder=lambda call: inputs["tool_outputs"][call["tool_call_key"]],
            commit=False,                           # never commit during replay
        )
        results.append(decision["action"])
    return {"actions": results, "distinct": sorted(set(results))}
```

The tool responder returns recorded outputs keyed by the tool call, so the replay never touches a live system.

### 88.4.3 Triage Record

```json
{
  "incident_id": "inc-…",
  "sample_decisions": ["dec-…", "dec-…"],
  "replays": [
    {"id": "R0", "runs": 10, "wrong": 10},
    {"id": "R1", "change": "coverage tool output corrected", "runs": 10, "wrong": 0},
    {"id": "R2", "change": "bundle previous version, empty coverage kept", "runs": 10,
     "result": "refused to choose carrier"}
  ],
  "primary_cause": "data",
  "contributing_causes": ["bundle"],
  "evidence": ["replay R1 correct 10 of 10", "query 88.2.5: empty tool output in 96% of wrong decisions"],
  "classified_at": "…",
  "triage_started_at": "…"
}
```

### 88.4.4 Triage Sequence

```mermaid
sequenceDiagram
    autonumber
    participant ONC as On-call
    participant RS as Replay store
    participant RH as Replay harness
    participant SOR as Systems of record
    participant TR as Triage record
    ONC->>RS: fetch recorded inputs for 10 wrong decisions
    ONC->>RH: R0 replay 10 times each
    ONC->>SOR: compare recorded tool outputs with system values
    ONC->>RH: R1 corrected inputs
    ONC->>RH: R2 previous bundle
    ONC->>TR: primary and contributing causes with evidence
```

**Figure 88.2 Triage sequence.**

### 88.4.5 Triage Roles

| Role | Responsibility |
| :--- | :--- |
| Triage lead (quality on-call, [Chapter 87](087-page-someone-for-wrong-answer.md)) | Runs the procedure; owns the triage record |
| Replay operator | Runs replays; confirms zero side effects |
| System-of-record checker | Compares recorded inputs with source systems |
| Release historian | Lists bundle, model, data and tool changes in the window |
| Scribe | Keeps the record current, so that hypotheses and their tests are written down as they happen |

In a small team one person holds several roles. What matters is that each function happens and is recorded, so that the postmortem ([Chapter 91](091-postmortem-blamed-the-model.md)) can reconstruct the reasoning, not just the conclusion.

### 88.4.6 Runbook: Quality Triage

1. Select 10 wrong decisions across the affected period; fetch recorded inputs.
2. R0: replay each 10 times; record variation.
3. Compare recorded inputs against systems of record.
4. Run R1, R2, R3 as indicated by Figure 88.1.
5. Record primary and contributing causes with evidence; hand to owners per 88.3.2.
6. Feed the record to the postmortem ([Chapter 91](091-postmortem-blamed-the-model.md)).

---

## 88.5 Verification

### 88.5.1 Reproducible Test

1. Prepare four seeded incidents in staging, each with a known cause: a corrupted tool output, a prompt change, a model version change, and a high-variance step.
2. Give responders the incidents without the answers; they follow the procedure.
3. Measure time to classification and correctness of the classification.

### 88.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Correct primary cause in drill | 4 of 4 seeded incidents |
| Time to classification | Within the agreed objective (for example, 4 hours) |
| Classification backed by recorded evidence | 100% (replay results in triage record) |
| Replay with zero side effects | Verified: no live tool calls |

### 88.5.3 Sign-Off Evidence

- Drill report with times and classifications.
- Replay harness side-effect test.
- Replay store access review.

### 88.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Consequential steps without replay inputs | Any |
| Incidents without triage record | Any |
| Time to classification | Above objective |
| Replay store access outside role | Any |

### 88.5.5 What the Drill Does Not Prove

Seeded incidents have one clean cause. Real incidents often have a primary cause and contributors, as in the illustrative incident, and the procedure's yes-or-no answers can be muddied by variation. The drill shows responders can run the procedure and that tooling works; the quality of real classifications shows up in recurrence rates tracked by [Chapter 91](091-postmortem-blamed-the-model.md).

---

## 88.6 Leadership Directive

> **Directive: quality incidents are classified by experiment, not opinion, within an agreed time, using recorded evidence.**
>
> **Owner:** Head of AI platform engineering.
>
> **Deliver:** triage procedure and records now; replay store, replay harness and a triage drill within one quarter.
>
> **Evidence to bring to review:** drill results, time to classification in real incidents, causes by category.
>
> **Escalate immediately if:** an incident cannot be replayed for lack of recorded inputs; classification exceeds the objective; or replay touches a live system.
