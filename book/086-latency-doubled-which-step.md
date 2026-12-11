# Chapter 86. Latency Doubled and Nobody Knows Which Step

> **Context in brief.** [Chapter 85](085-cannot-reconstruct-what-agent-did.md) made every case reconstructable. This chapter uses that evidence for a common question: end-to-end time rose, and every component team reports that its own latency is normal. In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), a case's time is spent waiting in queues, in model calls, in tools, with humans and in orchestration. The **F5 Telemetry and Trace Store** holds the spans; this chapter requires critical-path attribution, so that every second of end-to-end time is assigned to a named component or reported as unattributed.

---

## 86.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

Median time to resolve a non-approval case rose from about 4 minutes to about 8 over a week. The model gateway team showed that median model-call latency was unchanged. The tool gateway team showed the same for tools. The orchestrator team showed healthy scheduling metrics. Each was right about its own component. The cause was two changes that no per-component view could show: a prompt release added a verification model call to every case, and a configuration change lowered the harness concurrency limit, so cases waited longer for a slot before their first step. Neither change was large on its own, and neither appeared as "slow" anywhere.

| Item | Detail |
| :--- | :--- |
| Symptom | End-to-end latency doubled with no component reporting a regression. |
| Expected behavior | A critical-path breakdown attributes end-to-end time to queue, model, tool, human and orchestration, and shows which category changed. |
| Observed behavior | Per-component latency dashboards; no end-to-end decomposition. |
| Business exposure | P1 deadline risk; slow diagnosis; teams arguing from correct but irrelevant data. |
| Urgency | Medium; high during surges, when deadlines are tight. |
| Accountable decision-maker | Head of AI platform engineering. |
| Recommended first action | Compute critical-path breakdown per case from traces. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F5 Telemetry and Trace Store; X2; X4; X6; X9; X10. |

---

## 86.2 Diagnosis

### 86.2.1 Why Per-Component Views Miss It

| What changed | What per-component dashboards show | What the case experienced |
| :--- | :--- | :--- |
| One more model call per case | Model-call latency unchanged | One more call's worth of time |
| Lower concurrency limit | Harness processing time unchanged | Longer wait before processing |
| Parallel tool calls now sequential | Each tool's latency unchanged | Sum instead of maximum |
| Tail latency in one tool | Median unchanged | Some cases much slower |

Component latency is measured per call. End-to-end latency depends on how many calls a case makes, which ones are on the critical path, and how long the case waits between them. None of those is a property of a single component.

### 86.2.2 The Critical Path

The critical path of a step is the chain of spans that determined when it finished. Parallel work off that chain does not add time; gaps between spans on it do. The algorithm walks backwards from the step's end: at each point, it takes the child span that ended last, assigns the gap after it to "unattributed", recurses into it, and continues from its start.

*Simulated result, from the code in 86.4.3, on an illustrative 100-second step trace.*

| Category | Seconds | Share |
| :--- | :--- | :--- |
| Human wait | 33.0 | 33.0% |
| Queue | 30.0 | 30.0% |
| Tool | 16.0 | 16.0% |
| Model | 16.0 | 16.0% |
| Unattributed | 4.0 | 4.0% |
| Policy | 1.0 | 1.0% |

In the illustrative trace, two tools run in parallel (6 and 13 seconds); only the 13-second tool is on the critical path. A sum of all tool spans would have reported 22 seconds of tool time, overstating it by more than a third.

```mermaid
gantt
    title Illustrative step trace, seconds from step start
    dateFormat s
    axisFormat %S
    section Queue
    Admission wait       :q, 0, 30s
    section Model
    Model call 1         :m1, 31, 8s
    Model call 2         :m2, 53, 8s
    section Tools
    Tool A (off path)    :t1, 39, 6s
    Tool B (critical)    :crit, t2, 39, 13s
    Commit               :crit, c, 95, 3s
    section Policy and human
    Policy decision      :p, 61, 1s
    Approval wait        :crit, h, 62, 33s
```

**Figure 86.1 An illustrative step trace.** Tool A runs in parallel with Tool B and is not on the critical path.

### 86.2.3 The Incident as a Breakdown

*Illustrative values, assumed for teaching, for the median non-approval case before and after the two changes.*

| Category | Before | After | Change |
| :--- | :--- | :--- | :--- |
| Queue (admission and slot wait) | 0.5 min | 3.5 min | +3.0 |
| Model (critical path) | 2.2 min | 3.0 min | +0.8 |
| Tool (critical path) | 0.9 min | 0.9 min | 0 |
| Orchestration and policy | 0.2 min | 0.2 min | 0 |
| Unattributed | 0.2 min | 0.4 min | +0.2 |
| **Total** | **4.0 min** | **8.0 min** | **+4.0** |

With this breakdown, the conversation changes from "whose component is slow" to "queue time rose by 3 minutes and model time by 0.8". The queue increase points at capacity or concurrency settings; the model increase, with unchanged per-call latency, points at more calls per case. Both point at recent releases (F3).

### 86.2.4 Percentiles Do Not Add

A common mistake is to build an end-to-end p95 from component p95s. The p95 of a sum is not the sum of p95s, and cases at the end-to-end p95 are usually slow in one category, not all. The breakdown should therefore be computed per case and then aggregated: the median breakdown of all cases, and separately the breakdown of the slowest 5% of cases. The second view often tells a different story; tail cases are commonly dominated by one tool's timeout or one human queue.

### 86.2.5 Competing Causes of a Latency Increase

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **More calls per case** | Release changed the agent's steps | Calls per case rose; per-call latency flat | Critical path model count |
| **Queue or concurrency** | Cases wait for capacity | Queue category grew | Critical path queue time |
| **Dependency tail** | One tool slow for some cases | Tail breakdown dominated by one tool | Slowest-5% breakdown |
| **Human wait** | Approval queue grew ([Chapter 72](072-approval-queue-eight-hundred.md)) | Human category grew | Approval spans |
| **Lost parallelism** | Formerly parallel calls now sequential | Tool critical time rose; per-call flat | Span overlap |
| **Uninstrumented time** | Work outside spans | Unattributed share grew | Unattributed category |

### 86.2.6 Evidence Query

```sql
-- Median and tail critical-path breakdown per day (computed per case by the job in 86.4)
SELECT day,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY queue_s)   AS p50_queue,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY model_s)   AS p50_model,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY tool_s)    AS p50_tool,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY human_s)   AS p50_human,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY unattr_s)  AS p50_unattributed,
       avg(model_calls)                                        AS avg_model_calls
FROM f5_case_critical_path
WHERE day BETWEEN :start AND :end
GROUP BY day
ORDER BY day;
```

---

## 86.3 Prescriptive Solution

### 86.3.1 Immediate Containment

1. Compute critical-path breakdown for a sample of cases before and after the increase.
2. Identify the category that changed; check releases (F3) in that window.
3. Roll back or adjust the responsible change.

### 86.3.2 Durable Fix: Critical-Path Attribution as a Standard View

**1. Per-case breakdown.** A job computes the critical path of every step of every case from F5 spans, assigning time to fixed categories: queue, model, tool, human, policy, orchestration and unattributed.

**2. Fixed categories.** Every span type in the K6 contract maps to one category, so the breakdown is consistent across workflows and releases.

**3. Two aggregates.** Median breakdown and slowest-5% breakdown, per workflow and priority, per day.

**4. Unattributed time is a quality metric.** If more than the agreed share (for example, 5%) of end-to-end time is unattributed, instrumentation is missing; that is a defect against the K6 contract.

**5. Release comparison.** Each release to a workflow is compared on breakdown before and after, alongside correctness ([Chapter 82](082-agent-up-but-quietly-wrong.md)) and cost ([Chapter 74](074-surge-cost-four-times-forecast.md)).

**6. Calls per case is a first-class metric.** Model and tool calls per case are shown next to per-call latency, so a change in count is not hidden by a flat per-call figure.

```mermaid
flowchart LR
    F5[("F5 spans")] --> CP["Critical-path job<br/>per case, per step"]
    CP --> T[("Breakdown table<br/>queue, model, tool,<br/>human, policy, orch, unattributed")]
    T --> D1["Median breakdown<br/>per workflow and priority"]
    T --> D2["Slowest 5% breakdown"]
    T --> U["Unattributed share<br/>vs 5% objective"]
    F3["F3 releases"] --> RC["Release comparison"]
    T --> RC
```

**Figure 86.2 Critical-path attribution pipeline.**

### 86.3.3 Category Budgets Against the Deadline

A breakdown becomes actionable when each category has a budget derived from the deadline. For a P1 case with a 2-hour deadline (assumption A4), most of the budget is not processing time at all; it is reserve for queues and human review during a surge (Chapters [61](061-will-platform-survive-surge.md) and [72](072-approval-queue-eight-hundred.md)). An illustrative allocation, to be set per workflow:

| Category | Illustrative P1 budget | Rationale |
| :--- | :--- | :--- |
| Queue | 30 minutes | Admission under surge, with P1 priority ([Chapter 68](068-accept-everything-or-shed-load.md)) |
| Model and tool (critical path) | 15 minutes | Several steps at normal latency, with retries |
| Human (approval wait and handling) | 60 minutes | Approval queue under surge, P1 first |
| Orchestration, policy, unattributed | 5 minutes | Should be small |
| Reserve | 10 minutes | Unplanned delay |

When a category's running median for P1 crosses half its budget, the owning team is alerted, long before the deadline is missed. The budget also tells teams which improvements matter: shaving seconds from a model call is irrelevant to P1 if queue time is consuming its budget.

### 86.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Per-case computation | Processing cost | Small at this platform's span volumes ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)) |
| Fixed categories | Some spans fit poorly | Review mapping when K6 changes |
| Unattributed objective | Forces instrumentation work | Points directly at the gap |

### 86.3.5 Residual Risk

- Time inside an external system appears as one tool span; its internal breakdown is unknown.
- Human time includes both queue wait and handling; [Chapter 72](072-approval-queue-eight-hundred.md)'s approval spans separate them only if X10 records both.
- Clock skew between hosts can distort small gaps; spans should be timed on the host that creates them.

### 86.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Workflows with long external waits | Report waits for external events as their own category, outside latency objectives. |
| Highly parallel agent designs | Critical path matters more; sums become misleading. |
| No tracing yet | Do [Chapter 85](085-cannot-reconstruct-what-agent-did.md) first; this chapter depends on it. |

### 86.3.7 The Decision Leadership Must Make

1. **Require critical-path breakdown** as the standard latency view for every workflow.
2. **Set the attribution objective** (for example, at least 95% of end-to-end time attributed to named components).
3. **Make breakdown comparison part of every release review.**

---

## 86.4 Engineering Execution

### 86.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Category mapping for every K6 span type | Observability team |
| 2 | Critical-path job | Observability team |
| 3 | Median and tail dashboards per workflow | Observability team |
| 4 | Unattributed share alert | Observability team |
| 5 | Release comparison in F3 review | Release team |

### 86.4.2 Category Mapping

```yaml
critical_path_categories:
  queue: [x1_admission_wait, x2_schedule_wait, slot_wait]
  model: [chat, generate_content]
  tool: [execute_tool]
  human: [x10_approval_wait, x10_approval_handling]
  policy: [policy_decision]
  orchestration: [invoke_workflow_self, invoke_agent_self]
  external_wait: [await_external_event]     # reported, excluded from latency objective
objectives:
  max_unattributed_share: 0.05
aggregates: [median, slowest_5_percent]
group_by: [workflow, priority, day]
```

### 86.4.3 Critical-Path Code

```python
"""Critical-path attribution for one step trace (times in seconds)."""


def critical_path(span, children_of):
    """Return {category: seconds} along the critical path of span, plus 'unattributed'."""
    kids = sorted(children_of.get(span["id"], []), key=lambda s: s["end"])
    out, t = {}, span["end"]
    # walk backwards: at each point pick the child that ends last before t
    while True:
        cands = [k for k in kids if k["end"] <= t and k["start"] >= span["start"]]
        if not cands:
            break
        k = max(cands, key=lambda s: s["end"])
        gap = t - k["end"]
        out["unattributed"] = out.get("unattributed", 0) + gap
        for cat, sec in critical_path(k, children_of).items():
            out[cat] = out.get(cat, 0) + sec
        t = k["start"]
        kids = [c for c in kids if c["end"] <= t]
    own = t - span["start"]
    if own > 0:
        cat = span["category"] if not children_of.get(span["id"]) else "unattributed"
        out[cat] = out.get(cat, 0) + own
    return out


def S(i, cat, start, end, parent=None):
    return {"id": i, "category": cat, "start": start, "end": end, "parent": parent}


spans = [
    S("root", "orchestration", 0, 100),
    S("q", "queue", 0, 30, "root"),
    S("m1", "model", 31, 39, "root"),
    S("t1", "tool", 39, 45, "root"),           # two tools in parallel:
    S("t2", "tool", 39, 52, "root"),           # only the longer one is critical
    S("m2", "model", 53, 61, "root"),
    S("p", "policy", 61, 62, "root"),
    S("h", "human_wait", 62, 95, "root"),
    S("c", "tool", 95, 98, "root"),
]
children = {}
for s in spans:
    if s["parent"]:
        children.setdefault(s["parent"], []).append(s)
cp = critical_path(spans[0], children)
total = sum(cp.values())
for cat, sec in sorted(cp.items(), key=lambda x: -x[1]):
    print(f"{cat:13s} {sec:5.1f} s  {sec / total:5.1%}")
print(f"{'total':13s} {total:5.1f} s")
```

The algorithm assumes children do not extend beyond their parent and that spans of one parent are timed on comparable clocks. A production job also handles span links between steps, summing step breakdowns per case.

### 86.4.4 Release Comparison Sequence

```mermaid
sequenceDiagram
    autonumber
    participant F3 as F3 Release
    participant CP as Critical-path job
    participant REV as Release review
    participant OWN as Workflow owner
    F3->>CP: release R deployed at time T
    CP->>CP: breakdown 3 days before vs 3 days after
    CP->>REV: change per category, median and tail
    REV->>OWN: queue +3.0 min, model +0.8 min, calls per case +1
    OWN->>F3: adjust concurrency, review added model call
```

**Figure 86.3 Release comparison using breakdowns.**

### 86.4.5 Runbook: Latency Increase

1. Open the median and tail breakdowns for the affected workflow and priority.
2. Find the category that changed; check calls per case and per-call latency.
3. Align the change with releases and configuration changes.
4. If unattributed time grew, find the missing instrumentation.
5. Fix or roll back; confirm breakdown returns.

---

## 86.5 Verification

### 86.5.1 Reproducible Test

1. In staging, introduce known latency changes one at a time: an added model call, a reduced concurrency limit, a slow tool for 10% of calls, sequential instead of parallel tools.
2. Run the critical-path job; confirm each change appears in the right category, in median or tail as expected.
3. Remove instrumentation from one component; confirm the unattributed alert fires.

### 86.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Share of end-to-end time attributed to named components | At least the agreed share (for example, 95%) |
| Seeded changes attributed to correct category | 100% |
| Unattributed alert on missing instrumentation | Fires within one day |
| Breakdown in release review | Every release |

### 86.5.3 Sign-Off Evidence

- Seeded-change test report.
- Dashboards per workflow.
- Release review records with breakdowns.

### 86.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Unattributed share | Above 5% |
| Any category median change | More than 25% day over day |
| Calls per case | Change after release |
| Tail breakdown dominated by one tool | Above 50% of tail time |

### 86.5.5 What the Test Does Not Prove

Seeded changes are clean and one at a time. In production, several small changes overlap, and the breakdown shows their sum per category. Separating two changes in the same category (two prompt releases each adding a call) needs release-level comparison, not just the breakdown. The breakdown also attributes time to where it was spent, not to why; a queue increase may be caused by a model slowdown elsewhere that holds slots longer.

---

## 86.6 Leadership Directive

> **Directive: every second of a case's time is attributed to a named component on its critical path, and every release is reviewed against that breakdown.**
>
> **Owner:** Head of AI platform engineering.
>
> **Deliver:** sample breakdowns now; critical-path job, median and tail dashboards, unattributed objective and release comparison within one quarter.
>
> **Evidence to bring to review:** attributed share, breakdown changes per release, seeded-change test results.
>
> **Escalate immediately if:** unattributed time exceeds the objective; a latency increase cannot be attributed within one day; or P1 latency rises during a surge without an attributed cause.
