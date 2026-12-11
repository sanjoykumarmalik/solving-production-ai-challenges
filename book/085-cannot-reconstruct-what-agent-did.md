# Chapter 85. We Cannot Reconstruct What the Agent Did

> **Context in brief.** Part X turns to observability, incident diagnosis and response. It starts with the foundation: the ability to reconstruct, for any case, what the agent did and why. In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), a single case crosses the orchestrator, the harness, several model calls, tools, a policy decision, perhaps a human approval, and waits that can last days. The **F5 Telemetry and Trace Store** collects the evidence, and the **K6 Trace Contract** defines what it must contain. This chapter sets that contract, aligned with the OpenTelemetry generative AI semantic conventions, and the completeness measure that proves it holds.

---

## 85.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A customer disputed a remedy. The decision record in F6 showed the action and the policy that allowed it, but engineers wanted to know which model call proposed it, what context that call had, which tool results it saw, and whether a reviewer had approved it. They found model-call logs in one system, keyed by a request identifier; tool-gateway logs in another, keyed by a different identifier; the approval in the review tool, keyed by case; and a two-day wait in between, after which the trace identifier changed because the workflow resumed in a new process. Sampling had dropped some spans. It took two engineers most of a day to piece together one case, and they could not be sure the picture was complete.

| Item | Detail |
| :--- | :--- |
| Symptom | A case cannot be reconstructed end to end across model calls, tools, approvals and waits. |
| Expected behavior | Every committed action links, by case identifier, to a complete trace of the steps that produced it. |
| Observed behavior | Separate identifiers per system; trace context lost across waits; consequential spans sampled away. |
| Business exposure | Slow and uncertain incident diagnosis; weak dispute and audit responses. |
| Urgency | High; every later chapter in Part X depends on this. |
| Accountable decision-maker | Head of AI platform engineering. |
| Recommended first action | Make `case_id` a required attribute on every span, and keep 100% of spans for committed actions. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F5 Telemetry and Trace Store; K6 Trace Contract; X2; X4; X6; X9; X10; F6. |

---

## 85.2 Diagnosis

### 85.2.1 Where Reconstruction Breaks

| Break | Cause | Effect |
| :--- | :--- | :--- |
| Different identifiers per system | Each component logs its own request identifier | Joins by guesswork on time and content |
| Trace context lost across waits | A workflow resumed hours later starts a new trace | The case splits into unconnected traces |
| Human steps outside tracing | Review tool not instrumented | Approval timing and identity missing |
| Head sampling | A fixed share of traces kept at start | Consequential cases may be dropped |
| Inconsistent attribute names | Each team names tokens, models and tools differently | Queries differ per component |

### 85.2.2 One Trace or Many

A case that waits two days cannot sensibly be one trace: tracing systems are built around operations that last seconds or minutes, and a trace that stays open for days is awkward to store and display. The practical design is one trace per workflow step (a bounded unit of work), with every span carrying `case_id`, and with span links from each step's root span to the previous step's. The case is then reconstructed by `case_id`, and the links give the order.

```mermaid
flowchart LR
    subgraph T1["Trace: step classify"]
        A1["invoke_workflow"] --> A2["chat (model)"]
        A2 --> A3["execute_tool get_order"]
    end
    subgraph T2["Trace: step decide (2 days later)"]
        B1["invoke_workflow"] --> B2["chat (model)"]
        B2 --> B3["policy decision F2"]
        B3 --> B4["approval X10"]
        B4 --> B5["execute_tool issue_credit<br/>commit via X9"]
    end
    T1 -. "span link + case_id" .-> T2
    B5 --> R[("F6 decision record<br/>trace_id, span_id")]
```

**Figure 85.1 Step traces linked by case identifier.** The F6 record points to the span of the commit, so the reconstruction can start from the decision.

### 85.2.3 What the Conventions Provide

The OpenTelemetry generative AI semantic conventions define the span types and attribute names this platform needs. They specify that instrumentations should use `invoke_agent` "when an LLM drives the control flow through tool calls" and `invoke_workflow` "when the application defines the control flow" [1]. Tool spans are named `{gen_ai.operation.name} {gen_ai.tool.name}` and carry `gen_ai.tool.call.id`, "The tool call identifier supplied by the model or provider" [2]. Inference spans are named `{gen_ai.operation.name} {gen_ai.request.model}` and carry `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens` [3]. All of these documents are marked Development status [1][2][3], so the trace contract pins the version it implements and treats an upgrade as a migration ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.8.6).

In this platform, X2 controls the workflow, so the step root span is `invoke_workflow`; the agent loop inside the harness is `invoke_agent`; each model call is an inference span; each tool call is `execute_tool`. The tool call identifier links the model's request for a tool to the X9 span that executed it.

### 85.2.4 Volume and Cost

*Calculated expectation, illustrative, using assumptions A1, A3 and A5, and extra assumptions: about 25 spans per case (7.7 inference spans, about 8 tool spans, plus workflow, agent, policy, approval and commit spans), and about 2 KB per span without message content.*

| Load | Cases per minute | Spans per minute | Storage per day |
| :--- | :--- | :--- | :--- |
| Baseline (A1) | 12 | 300 | About 0.86 GB |
| Surge (A3), for the 3-hour outage | 120 | 3,000 | About 1.0 GB more for the 3 hours (an extra 2,700 spans a minute) |

These volumes are small. Keeping every span for every case is affordable at this scale, which removes the main argument for head sampling. Message content is a different matter: it multiplies volume and carries sensitive data, and it stays opt-in under [Chapter 54](054-secrets-in-traces.md)'s rules.

### 85.2.5 Competing Causes of Incomplete Traces

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Context not propagated across a boundary** | Queue, timer or human step starts fresh | Spans with `case_id` but no parent or link | F5 completeness report |
| **Component not instrumented** | No spans from that component at all | Missing span type for every case | Span-type coverage |
| **Sampling** | Spans dropped by policy | Gaps random across cases | Sampler configuration |
| **Export failure** | Spans lost in transit | Gaps clustered in time | Collector error metrics |

### 85.2.6 Evidence Query

```sql
-- Committed actions without a complete trace
SELECT d.decision_id, d.case_id, d.action,
       d.trace_id IS NULL AS no_trace_ref,
       NOT EXISTS (SELECT 1 FROM f5_spans s WHERE s.trace_id = d.trace_id
                   AND s.span_kind_name = 'execute_tool') AS no_tool_span,
       NOT EXISTS (SELECT 1 FROM f5_spans s WHERE s.trace_id = d.trace_id
                   AND s.name LIKE 'chat %') AS no_model_span,
       NOT EXISTS (SELECT 1 FROM f5_spans s WHERE s.trace_id = d.trace_id
                   AND s.name = 'policy_decision') AS no_policy_span
FROM f6_decisions d
WHERE d.committed_ts BETWEEN :start AND :end
  AND (d.trace_id IS NULL
       OR NOT EXISTS (SELECT 1 FROM f5_spans s WHERE s.trace_id = d.trace_id
                      AND s.span_kind_name = 'execute_tool'));
```

---

## 85.3 Prescriptive Solution

### 85.3.1 Immediate Containment

1. Add `case_id` to every log line and span in every component, starting with X9 and X10.
2. Disable head sampling for any trace that contains a consequential tool call.
3. Write `trace_id` and `span_id` of the commit span into every new F6 record.

### 85.3.2 Durable Fix: The K6 Trace Contract

**1. Required correlation attributes on every span:** `case_id`, `tenant_id`, `workflow`, `workflow_step`, `bundle_version` ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.8.6).

**2. Span model aligned with the conventions:** `invoke_workflow` for each X2 step; `invoke_agent` for the harness loop; inference spans for model calls; `execute_tool` for tool calls, with `gen_ai.tool.call.id`; platform extensions for policy decision, approval and commit, in a namespaced attribute set.

**3. Propagation across every boundary.** Queue messages, timers, and approval tasks carry the trace context and `case_id`. When a step resumes, its root span links to the previous step's root span.

**4. Retention by consequence.** All spans for cases with a committed action are kept (tail-based decision at step end). Cases without commits may be sampled. Retention is set for diagnosis (for example, 30 days); F6 records hold the long-term evidence and point to trace identifiers.

**5. Completeness is measured.** A daily job checks every F6 committed action for a complete trace: workflow step span, agent span, at least one inference span, the policy decision, the approval if required, and the commit span.

**6. Contract tests in CI.** Each component's test suite verifies it emits the required spans and attributes, so a release cannot silently break tracing.

```mermaid
sequenceDiagram
    autonumber
    participant X2 as X2 Orchestrator
    participant X4 as X4 Harness
    participant X6 as X6 Model Gateway
    participant X9 as X9 Tool Gateway
    participant F2 as F2 Policy
    participant F5 as F5 Trace Store
    participant F6 as F6 Ledger
    X2->>X4: step start (trace context, case_id, link to previous step)
    X4->>X6: inference span chat {model}
    X6-->>X4: tool call request (tool call id)
    X4->>F2: policy decision span
    X4->>X9: execute_tool span (same tool call id)
    X9->>F6: decision record with trace_id and span_id
    X2-)F5: spans exported, kept because step committed
```

**Figure 85.2 Span flow for one step that commits an action.**

### 85.3.3 Reconstruction From the Decision

With the contract in place, reconstruction starts from the F6 record: its trace reference gives the commit span; the trace gives the step; `case_id` gives all steps; span links give their order; the tool call identifier connects each tool execution to the model call that requested it. The incident's day of work becomes one query and a timeline view.

### 85.3.4 Traces and Decision Records Are Different Things

Teams often ask whether the trace store can serve as the audit record, or the decision ledger as the trace. Neither can, and the contract keeps them separate but linked.

| Property | F5 trace | F6 decision record |
| :--- | :--- | :--- |
| Purpose | Diagnosis: what happened, how long, where it failed | Accountability: what was decided, on what basis, by whose authority |
| Completeness requirement | Complete for committed actions; sampled otherwise | Every consequential decision, without exception |
| Retention | Weeks (diagnostic) | Years (per [Chapter 56](056-auditors-ask-why-refund.md)) |
| Mutability | Append-only, but loss tolerated for non-consequential spans | Append-only; zero loss ([Chapter 78](078-region-down-in-flight-cases.md)) |
| Content | Timings, identifiers, attributes; content opt-in | Inputs referenced, policy version, evidence, outcome |
| Link | Commit span carries the decision identifier | Record carries `trace_id` and `span_id` |

When a trace has expired, the decision record still answers the audit question. When a decision record lacks detail, the trace (while retained) answers the engineering question.

### 85.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Keeping all consequential spans | Storage | About 1 GB a day at baseline in the illustrative model |
| Contract tests in every component | Build effort | Shared test library |
| Conventions in Development status | Possible renames | Pinned version; migration as a planned change |
| Tail-based retention | Collector must buffer spans until step end | Bounded by step duration |

### 85.3.6 Residual Risk

- Components outside the platform (provider internals, partner systems) remain opaque; the trace records the call, not what happened inside.
- Content capture stays off by default ([Chapter 54](054-secrets-in-traces.md)), so some diagnoses need replay rather than reading the trace.
- Third-party tools that do not propagate context break links at their boundary; X9 spans cover the platform side.

### 85.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Very high volume | Keep 100% of consequential spans; sample non-consequential more aggressively. |
| Regulatory retention for traces | Extend retention or copy required spans to F6 evidence. |
| Conventions reach Stable status | Upgrade the pinned version and drop local aliases. |

### 85.3.8 The Decision Leadership Must Make

1. **Adopt the K6 trace contract** as a release requirement for every component.
2. **Set the completeness objective**: 100% of committed actions linked to a complete trace.
3. **Approve retention by consequence** rather than uniform sampling.

---

## 85.4 Engineering Execution

### 85.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | `case_id` on all spans and logs | Every component team |
| 2 | Context propagation through queues, timers, approvals | Orchestrator and review tooling teams |
| 3 | Convention-aligned span model and pinned version | Observability team |
| 4 | Tail-based retention for consequential steps | Observability team |
| 5 | F6 trace references | Ledger team |
| 6 | Completeness job and contract tests | Observability team |

### 85.4.2 Trace Contract

```yaml
k6_trace_contract:
  conventions:
    source: opentelemetry-semantic-conventions-genai
    pinned_version: "<version implemented>"
    status_at_adoption: development
  required_attributes_all_spans: [case_id, tenant_id, workflow, workflow_step, bundle_version]
  spans:
    step_root: {operation: invoke_workflow}
    agent_loop: {operation: invoke_agent}
    model_call: {name: "{gen_ai.operation.name} {gen_ai.request.model}",
                 attributes: [gen_ai.request.model, gen_ai.response.model,
                              gen_ai.usage.input_tokens, gen_ai.usage.output_tokens]}
    tool_call: {name: "execute_tool {gen_ai.tool.name}",
                attributes: [gen_ai.tool.name, gen_ai.tool.call.id, platform.idempotency_key]}
    policy_decision: {attributes: [platform.policy_version, platform.decision]}
    approval: {attributes: [platform.approver_role, platform.approval_outcome]}
  propagation: [queue_messages, timers, approval_tasks]
  step_links: previous_step_root
  retention:
    consequential_steps: keep_all
    other_steps: sample_0_1
    days: 30
  content_capture: opt_in_per_chapter_54
```

### 85.4.3 Completeness Check

```python
"""F5: is the trace for a committed action complete?"""

REQUIRED = {"invoke_workflow", "invoke_agent", "model_call", "policy_decision", "commit"}


def trace_complete(decision, spans_for_trace):
    kinds = {s["kind"] for s in spans_for_trace}
    missing = REQUIRED - kinds
    if decision.get("approval_required") and "approval" not in kinds:
        missing.add("approval")
    bad = [s for s in spans_for_trace if not s.get("case_id") == decision["case_id"]]
    return {"complete": not missing and not bad,
            "missing": sorted(missing), "mismatched_case_id": len(bad)}
```

### 85.4.4 Propagation Across a Wait

```python
"""X2: carry trace context and case_id across a timer or queued resumption."""


def schedule_resume(case_id, step, current_span, timers, when):
    timers.put({
        "case_id": case_id,
        "next_step": step,
        "fire_at": when,
        "link": {"trace_id": current_span.trace_id, "span_id": current_span.span_id},
    })


def on_resume(timer, tracer):
    # New trace for the new step, linked to the step that scheduled it
    return tracer.start_span(
        "invoke_workflow",
        links=[timer["link"]],
        attributes={"case_id": timer["case_id"], "workflow_step": timer["next_step"]},
    )
```

The same pattern applies to approval tasks in X10 and to events delivered by X1: whatever stores the pending work stores the link.

### 85.4.5 Runbook: Reconstruct a Case

1. Start from the F6 decision record; open its trace reference.
2. Query all spans by `case_id`; order steps by span links.
3. For each tool execution, follow `gen_ai.tool.call.id` to the model call that requested it.
4. Check policy decision and approval spans against the decision record.
5. If any part is missing, record the gap; it counts against completeness.

---

## 85.5 Verification

### 85.5.1 Reproducible Test

1. Run a set of cases through every workflow, including waits across process restarts, approvals and failover.
2. Run the completeness check for every committed action.
3. Pick cases at random and reconstruct them through the runbook; time it.

### 85.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Committed actions with complete trace by case identifier | 100% |
| Spans missing `case_id` | Zero |
| Steps linked to previous step | 100% |
| Reconstruction time for a case | Minutes, not hours |
| Component contract tests | Passing in CI for every component |

### 85.5.3 Sign-Off Evidence

- Completeness report over a full week of production.
- Contract test results.
- Timed reconstruction samples.

### 85.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Daily completeness | Below 100% |
| Spans without `case_id` | Any |
| Collector export errors | Above baseline |
| Convention version drift between components | Any |

### 85.5.5 What the Test Does Not Prove

A complete trace shows what the platform did, not why the model proposed it. Inputs and outputs are needed for that, and they are captured only under [Chapter 54](054-secrets-in-traces.md)'s rules or reproduced by replay ([Chapter 88](088-model-prompt-data-or-tool.md)). Completeness also says nothing about whether the right attributes are populated with correct values; contract tests should check values as well as presence.

---

## 85.6 Leadership Directive

> **Directive: every committed action can be reconstructed end to end from its decision record, in minutes, by case identifier.**
>
> **Owner:** Head of AI platform engineering.
>
> **Deliver:** `case_id` everywhere, no sampling of consequential steps, and F6 trace references now; full contract, propagation and completeness job within one quarter.
>
> **Evidence to bring to review:** daily completeness, contract test status, reconstruction time samples.
>
> **Escalate immediately if:** completeness falls below 100%; a component ships without contract tests; or a dispute cannot be reconstructed.

---

## References

Retrieved 2026-12-11. All three documents are marked Development status.

1. OpenTelemetry. *Semantic Conventions for GenAI agent and framework spans* (`docs/gen-ai/gen-ai-agent-spans.md`). <https://github.com/open-telemetry/semantic-conventions-genai>
2. OpenTelemetry. *Execute Tool* semantic conventions (`docs/gen-ai/execute-tool.md`). <https://github.com/open-telemetry/semantic-conventions-genai>
3. OpenTelemetry. *Client Inference* semantic conventions (`docs/gen-ai/client-inference.md`). <https://github.com/open-telemetry/semantic-conventions-genai>
