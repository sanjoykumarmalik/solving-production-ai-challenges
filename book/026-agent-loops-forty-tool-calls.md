# Chapter 26. The Agent Loops: Forty Tool Calls for a Simple Case

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X3 Agent Runtime** executes the agent loop for a harness, the **X4 Agent Harness** defines the step's tools, instructions and limits, the **X9 Tool Gateway** mediates every tool call, and **F7 Cost Metering** attributes the spend. This chapter addresses runaway loops: an agent that keeps calling tools without converging on a decision. It sets budgets that the runtime enforces, detects loops by their patterns, fixes the tool and context defects that usually cause them, and defines what the step returns when it stops.

---

## 26.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A cost review found that a small share of order exception cases consumed a large share of the token spend for the investigation step. One case, a straightforward carrier delay, had made forty tool calls in the investigation step before a timeout ended it: it had called the shipment tracking tool repeatedly with the same identifier, alternated between two order lookup tools, and called the carrier status tool for every parcel in the order, including those already delivered. The final answer, when the workflow retried the step, was the same one a three-call investigation would have produced.

The tracking tool's responses explained part of the behavior. When a carrier had not yet published an update, the tool returned an empty result with a success status, which the model read as "try again." The two order lookup tools overlapped in purpose and returned different field names for the same facts ([Chapter 31](031-tool-description-misled-model.md)).

| Item | Detail |
| :--- | :--- |
| Symptom | Some cases make dozens of tool calls in a step that normally needs a few; cost and latency spike; cases time out. |
| Expected behavior | Each step has enforced budgets; loops are detected and stopped early; stopping produces a defined outcome; tool responses make the next action clear. |
| Observed behavior | Only a wall-clock timeout bounded the loop; no detection of repeated calls; ambiguous tool responses. |
| Business exposure | Token spend concentrated in a few cases; latency for affected customers; capacity consumed during surges ([Chapter 65](065-token-rate-limit-twenty-percent.md)); load on external systems. |
| Urgency | Medium; high during surges. |
| Accountable decision-maker | Head of platform engineering (runtime budgets), with the workflow owner (tools and harness). |
| Recommended first action | Enforce a per-step tool-call budget and a repeated-call detector in the runtime. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X3 Agent Runtime; X4 Agent Harness; X9 Tool Gateway; F7 Cost Metering; F5 Telemetry and Trace Store. |

---

## 26.2 Diagnosis

### 26.2.1 The Shape of the Problem

Tool-call counts per step are typically skewed: most cases use a few calls and a small tail uses many. The tail matters because cost and latency scale with calls, and because, during a surge, the tail competes with every other case for token and worker capacity.

> **Calculated expectation, illustrative.** Suppose 98% of investigation steps make 3 calls and 2% make 40. The average is 0.98 × 3 + 0.02 × 40 = 2.94 + 0.80 = 3.74 calls, so the 2% tail adds about 27% to the step's average calls (0.80 of 2.94). If each tool call also implies a model turn with its accumulated context, the tail's token share is higher still, because later turns carry longer context. A small share of looping cases can therefore consume a large share of tokens.

The general risk is recognized in security guidance: the OWASP Top 10 for LLM Applications 2025 includes "Unbounded Consumption" (LLM10:2025) as a risk category [1]. Practitioner guidance on agent design also notes that "it's also common to include stopping conditions (such as a maximum number of iterations) to maintain control" [2].

### 26.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Ambiguous tool responses** | Empty or partial results returned as success, without guidance. | Repeated calls follow empty responses. | X9 logs; K6 traces. |
| **Overlapping tools** | Two tools serve the same purpose with different shapes. | Alternation between tools for the same fact. | K6 traces; tool catalog (F1). |
| **Missing facts in context** | The model searches for facts that the harness could have provided. | Calls fetch facts that the context recipe omits. | X4 context recipe; traces. |
| **No completion criterion** | Instructions do not say when investigation is sufficient. | Calls continue after all needed facts are present. | X4 instructions; traces. |
| **No enforced budget** | Only a wall-clock timeout ends the loop. | Runtime configuration. | X3 configuration. |
| **Tool errors not explained** | Errors returned without a reason the model can act on. | Retries of failed calls with unchanged arguments. | X9 error payloads. |
| **Model change** | A new model calls tools more often. | Call counts changed at a model change ([Chapter 21](021-provider-updated-model.md)). | K5 records by model. |

### 26.2.3 Evidence Query

```sql
-- Tool calls per step: distribution, repeats and tail share of tokens
WITH per_step AS (
  SELECT t.case_id, t.step_id,
         count(*) AS calls,
         count(*) - count(DISTINCT t.tool_name || ':' || t.args_digest) AS repeated_calls,
         sum(m.input_tokens + m.output_tokens) AS tokens
  FROM k6_tool_spans t
  JOIN k5_model_calls m ON m.case_id = t.case_id AND m.step_id = t.step_id
  WHERE t.step_name = 'investigate' AND t.started_at >= now() - interval '7 days'
  GROUP BY 1, 2
)
SELECT width_bucket(calls, 0, 50, 10) AS calls_bucket,
       count(*) AS steps,
       avg(repeated_calls) AS avg_repeats,
       sum(tokens) AS tokens,
       round(100.0 * sum(tokens) / sum(sum(tokens)) OVER (), 1) AS pct_tokens
FROM per_step
GROUP BY 1
ORDER BY 1;
```

Repeated calls (same tool and same arguments digest) are the clearest loop signal. A high share of tokens in the high-call buckets confirms that the tail drives cost.

---

## 26.3 Prescriptive Solution

### 26.3.1 Immediate Containment

1. Enforce a per-step tool-call budget in the runtime, set from the observed distribution (for example, the 99th percentile of normal cases plus a margin).
2. Add a repeated-call detector: the same tool with the same arguments more than a set number of times ends the loop.
3. Fix the tracking tool's empty response to state what it means and when to check again (Section 26.3.3).

### 26.3.2 Durable Fix: Budgets, Detection, Better Tools, Defined Stops

**1. Budgets are part of the bundle and enforced by the runtime.** Each step declares budgets for tool calls, model turns, tokens and wall-clock time. The runtime enforces them regardless of what the model asks for. Budgets are separate from the workflow's step timeout, which protects the workflow, not the spend.

**2. Loop detectors stop unproductive patterns early.** The runtime detects repeated identical calls, alternation between tools with no new information, and calls that return no new facts for several turns.

**3. Tool responses tell the model what to do next.** Empty results state why and whether retrying is useful; errors carry a reason and whether the arguments were at fault; responses use the same field names as the context schema ([Chapter 31](031-tool-description-misled-model.md)).

**4. The context recipe provides the facts every case needs.** If every investigation needs the order, the shipments and the latest tracking state, the harness loads them before the loop starts, so the model does not spend calls finding them.

**5. Instructions define "enough."** The step's instructions state the completion criterion: which facts must be established, and that investigation ends when they are.

**6. Stopping produces a defined outcome.** When a budget or detector stops the loop, the step returns a structured "incomplete" result with the facts established so far and the reason for stopping. The workflow routes it: to a deterministic path, to a human, or to a retry after a delay if the cause was an external system without data.

```mermaid
stateDiagram-v2
    [*] --> Planning
    Planning --> CallingTool: model requests tool
    CallingTool --> Checking: response received
    Checking --> Planning: new facts, budgets remain
    Checking --> StoppedLoop: repeated or no-progress pattern
    Checking --> StoppedBudget: budget exhausted
    Planning --> Completed: completion criterion met
    StoppedLoop --> Incomplete
    StoppedBudget --> Incomplete
    Completed --> [*]
    Incomplete --> [*]: structured result with facts and stop reason
```

**Figure 26.1 Runtime-enforced loop states.** Every path ends in either a completed or a structured incomplete result.

### 26.3.3 Tool Responses That Prevent Loops

| Situation | Response that causes loops | Response that prevents them |
| :--- | :--- | :--- |
| Carrier has no update yet | `{"events": []}` with success | `{"events": [], "status": "no_update_published", "last_checked": "...", "next_update_expected_after": "...", "retry_useful_before": "..."}` |
| Order not found | Generic error | `{"error": "order_not_found", "arguments_at_fault": true, "hint": "order_id format is ORD-########"}` |
| Rate limited | Generic error | `{"error": "rate_limited", "retry_after_seconds": 30, "arguments_at_fault": false}` |
| Parcel already delivered | Full tracking history | `{"delivered": true, "delivered_at": "..."}` with the history available on request |

The principle: a tool's response should make the next correct action obvious to a reader who knows nothing but the response and the step's instructions.

### 26.3.4 Setting Budgets

Budgets are set from data, per step and per slice, with a margin that allows legitimate hard cases.

| Budget | Basis | Example setting |
| :--- | :--- | :--- |
| Tool calls per step | 99th percentile of calls on normal, successful cases | Observed p99 plus 50% |
| Model turns per step | Tool-call budget plus a small number of reasoning turns | Calls + 2 |
| Tokens per step | 99th percentile of successful cases | Observed p99 plus 50% |
| Wall-clock per step | Deadline-aware: less than the priority's remaining budget | P1 shorter than P3 |
| Repeated identical calls | Small constant | 2 |
| No-new-facts turns | Small constant | 3 |

Budgets that stop too many legitimate cases are visible as a high share of incomplete results on cases that a human then resolves easily with more calls. Budgets that are too generous are visible as a fat token tail. Both are reviewed monthly.

### 26.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Hard cases stopped | Some legitimate long investigations end incomplete | Structured incomplete result routes to a human or a higher-budget retry |
| Tool redesign effort | Responses and overlaps must be fixed | Prioritize tools that appear in loops |
| Context loading cost | Pre-loading facts costs tokens on every case | Load only facts every case needs |
| Budget tuning | Budgets must track case mix | Monthly review; alerts on incomplete share |

### 26.3.6 Residual Risk

- New tools or model changes can create new loop patterns; detectors catch common ones, not all.
- A loop that makes varied calls with small argument changes can evade identical-call detection; the no-new-facts detector covers some of these.
- External systems that are slow to publish data (a carrier during an outage) produce legitimate "wait" situations; these should become durable waits ([Chapter 63](063-fifty-thousand-workflows-waiting.md)), not loops.

### 26.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Open-ended research steps with no fixed fact set | Larger budgets with progress checkpoints and human checkpoints, not tight caps. |
| Deterministic workflow step (no agent loop) | Not applicable; tool calls are fixed by code. |
| External system frequently has no data yet | Convert to a durable wait with a scheduled re-check. |

### 26.3.8 The Decision Leadership Must Make

1. **Mandate runtime-enforced budgets** for every agent step, declared in the bundle.
2. **Assign tool owners** responsible for response quality, since tool design is the most common root cause of loops.

---

## 26.4 Engineering Execution

### 26.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Runtime budgets and repeated-call detector | Platform team (X3) |
| 2 | Structured incomplete result and workflow routing | Platform team (X2, X3); workflow team |
| 3 | Fix tracking tool empty responses and error payloads | Tool owners (X9) |
| 4 | Merge overlapping order lookup tools | Tool owners; workflow team |
| 5 | Context recipe pre-loads standard facts | Workflow team (X4, X7) |
| 6 | Completion criterion in instructions | Workflow team |
| 7 | Tool-call distribution dashboard by step and tool | Platform team (F5, F7) |

### 26.4.2 Budget Declaration

```yaml
# Bundle excerpt: budgets for the investigation step
step: investigate
budgets:
  max_tool_calls: 8
  max_model_turns: 10
  max_tokens: 60000
  max_wall_clock_seconds: {P1: 60, P2: 120, P3: 180}
loop_detection:
  max_identical_calls: 2
  max_no_new_fact_turns: 3
  alternation_window: 4
on_stop:
  result: incomplete
  route:
    external_no_data: durable_wait      # Chapter 63
    budget_exhausted: human_review
    loop_detected: human_review
completion_criterion: >
  Investigation is complete when exception_type, responsible_party,
  affected_shipments and current_delivery_estimate are established.
```

### 26.4.3 Runtime Loop Guard

```python
"""Runtime loop guard for an agent step (X3)."""
import hashlib
import json
import time
from collections import Counter, deque


class StepStopped(Exception):
    def __init__(self, reason, facts):
        super().__init__(reason)
        self.reason = reason
        self.facts = facts


class LoopGuard:
    def __init__(self, cfg, priority):
        b, d = cfg["budgets"], cfg["loop_detection"]
        self.max_calls = b["max_tool_calls"]
        self.max_turns = b["max_model_turns"]
        self.max_tokens = b["max_tokens"]
        self.deadline = time.monotonic() + b["max_wall_clock_seconds"][priority]
        self.max_identical = d["max_identical_calls"]
        self.max_no_new = d["max_no_new_fact_turns"]
        self.window = deque(maxlen=d["alternation_window"])
        self.calls, self.turns, self.tokens, self.no_new = 0, 0, 0, 0
        self.signatures = Counter()
        self.facts = {}

    @staticmethod
    def signature(tool, args):
        blob = json.dumps({"t": tool, "a": args}, sort_keys=True).encode()
        return hashlib.sha256(blob).hexdigest()[:16]

    def before_turn(self, tokens_so_far):
        self.turns += 1
        self.tokens = tokens_so_far
        if self.turns > self.max_turns:
            raise StepStopped("budget_exhausted:turns", self.facts)
        if self.tokens > self.max_tokens:
            raise StepStopped("budget_exhausted:tokens", self.facts)
        if time.monotonic() > self.deadline:
            raise StepStopped("budget_exhausted:wall_clock", self.facts)

    def before_tool(self, tool, args):
        self.calls += 1
        if self.calls > self.max_calls:
            raise StepStopped("budget_exhausted:tool_calls", self.facts)
        sig = self.signature(tool, args)
        self.signatures[sig] += 1
        if self.signatures[sig] > self.max_identical:
            raise StepStopped("loop_detected:identical_calls", self.facts)
        self.window.append(tool)
        if len(self.window) == self.window.maxlen and len(set(self.window)) == 2 and self.no_new >= 2:
            raise StepStopped("loop_detected:alternation", self.facts)

    def after_tool(self, response):
        if response.get("status") == "no_update_published":
            raise StepStopped("external_no_data", self.facts)
        new = {k: v for k, v in response.get("facts", {}).items() if self.facts.get(k) != v}
        if new:
            self.facts.update(new)
            self.no_new = 0
        else:
            self.no_new += 1
            if self.no_new >= self.max_no_new:
                raise StepStopped("loop_detected:no_new_facts", self.facts)
```

The `StepStopped` reason and the established facts become the step's structured incomplete result, recorded in K3 and routed per the bundle's `on_stop` table.

### 26.4.4 Rollout Controls and Recovery

```mermaid
flowchart LR
    SHADOW["Shadow mode:<br/>guard logs would-stop events"] --> TUNE["Tune budgets from<br/>shadow results"]
    TUNE --> CANARY["Enforce on canary tenant"]
    CANARY --> CHECK{"Incomplete share and<br/>human resolution effort<br/>within bounds?"}
    CHECK -- "yes" --> ALL["Enforce for all tenants"]
    CHECK -- "no" --> TUNE
```

**Figure 26.2 Introducing enforcement safely.** Shadow mode measures how many cases budgets would stop before any are stopped.

| Control | Setting |
| :--- | :--- |
| Shadow period | At least one week of representative traffic, including a high-volume day if possible |
| Budget changes | Bundle releases, gated like other changes ([Chapter 20](020-prompt-edit-broke-forty.md)) |
| Surge override | Tighter budgets may be pre-approved for surges to protect token capacity ([Chapter 65](065-token-rate-limit-twenty-percent.md)) |

---

## 26.5 Verification

### 26.5.1 Reproducible Test

1. **Loop fixtures:** stub tools to reproduce each loop pattern (identical repeats, alternation, empty results, unhelpful errors). The guard must stop each within its configured limits and return the correct reason.
2. **Normal-case regression:** run the investigation evaluation set; the share of cases stopped must not exceed the agreed limit, and decision quality must not drop ([Chapter 20](020-prompt-edit-broke-forty.md)).
3. **Tool response contract test:** each tool's empty, error and rate-limited responses carry the required fields.

### 26.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Agent steps with declared, enforced budgets | 100% |
| Loop fixtures stopped with correct reason | 100% |
| Normal cases stopped by guard on evaluation set | Below agreed limit (for example, 1%) |
| Tool responses meeting the contract | 100% of tools used by agent steps |
| Token share of steps above the call budget (post-change) | Zero, since none can exceed it |

### 26.5.3 Sign-Off Evidence

- Loop fixture results and shadow-mode report.
- Before-and-after tool-call distribution and token tail share.
- Tool response contract test results.

### 26.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Stopped-step share by reason and step | Above agreed band |
| Tool-call distribution p99 | Shift after model or tool change |
| Repeated-call events by tool | Concentration on one tool (fix the tool) |
| Human effort on incomplete results | Rising time per case |

---

## 26.6 Leadership Directive

> **Directive: every agent step runs within enforced budgets and stops with a defined outcome.**
>
> **Owner:** Head of platform engineering, with the workflow owner and tool owners.
>
> **Deliver:** call budget and repeated-call detection now; full budgets, loop detectors, structured incomplete results, tool response contracts and pre-loaded facts within one release cycle.
>
> **Evidence to bring to review:** tool-call distribution and token tail before and after, loop fixture results, and stopped-step rates.
>
> **Escalate immediately if:** stopped-step rates rise sharply after a model or tool change; a tool repeatedly appears in loop events without a fix; or surge planning assumes budgets that are not enforced.

---

## References

Retrieved 2026-12-11.

1. OWASP Foundation, OWASP Top 10 for LLM Applications project. "LLM10:2025 Unbounded Consumption." <https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/>
2. Anthropic. "Building effective agents." 19 December 2024. <https://www.anthropic.com/engineering/building-effective-agents>
