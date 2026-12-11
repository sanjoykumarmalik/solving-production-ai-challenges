# Chapter 62. Workers Are Idle but Cases Are Not Moving

> **Context in brief.** The **X3 Agent Runtime** in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) runs agent steps in a pool of worker slots, and the **X2 Workflow Orchestrator** schedules those steps. [Chapter 61](061-will-platform-survive-surge.md) showed that worker slots are not the first bottleneck under the surge assumptions, but that their margin depends on how long each case holds a slot. This chapter covers the failure in which slots are full of steps that are waiting, not working, so throughput plateaus while CPU is low. It sets concurrency limits per dependency and moves waits out of worker slots.

---

## 62.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

Ahead of the forecast carrier outage, the gateway team secured additional token capacity, raising the input-token limit from 5 million to 7.5 million per minute (an additional assumption for this chapter) so that tokens would no longer cap agent throughput at 108 cases per minute ([Chapter 61](061-will-platform-survive-surge.md)). In the load test, throughput did not move. It plateaued at about 109 cases per minute. CPU utilization on the worker hosts was around 15%. The runtime dashboard showed all 400 slots occupied. Some weeks earlier, after a carrier incident, the primary-carrier status call timeout had been raised from 30 to 60 seconds "to give the carrier more time to respond," still with three attempts. During the outage, every case that checked primary-carrier status held its worker slot for up to three minutes, waiting for calls that could not succeed.

| Item | Detail |
| :--- | :--- |
| Symptom | Throughput plateaus while CPU is low and all slots are occupied. |
| Expected behavior | Worker slots are occupied by work; waits on slow or failed dependencies do not hold slots; each dependency has bounded concurrency. |
| Observed behavior | Slots held by blocking calls with long timeouts; no limit on how many slots one dependency can occupy. |
| Business exposure | Investment in other capacity (tokens) wasted; surge backlog grows; P1 deadlines at risk. |
| Urgency | High before a surge. |
| Accountable decision-maker | Head of platform engineering. |
| Recommended first action | Restore the 30-second timeout and limit concurrent primary-carrier calls; then move waits out of slots. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X3 Agent Runtime; X2 Workflow Orchestrator; X9 Tool Gateway. |

---

## 62.2 Diagnosis

### 62.2.1 Little's Law Explains the Plateau

Little's law states that, for a stable system, the mean number of items in the system equals the arrival rate times the mean time each item spends there, L = λW. For worker slots, the number of busy slots equals throughput times slot-holding time per case. With a fixed number of slots, maximum throughput equals slots divided by holding time.

*Calculated expectation, illustrative, using assumptions A3, A5, A6, A11 and A12, with the additional assumption of a 7.5 million input-token limit.*

| Configuration | Slot time per case | Slot cap (cases per min) | Token cap (cases per min) | Throughput | Busy slots | Slots blocked on carrier |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A12 as stated: 30 s × 3, in slot | 40 + 90 = 130 s | 184.6 | 162.3 | 120 (all arrivals) | 260 | 180 |
| Raised timeout: 60 s × 3, in slot | 40 + 180 = 220 s | 109.1 | 162.3 | 109.1 | 400 (all) | about 327 |
| Waits out of slot | 40 s | 600 | 162.3 | 120 | 80 | 0 |

With the raised timeout, slots cap throughput at 109.1 cases per minute regardless of tokens, and about 82% of the busy slots are waiting on a carrier that is down. CPU is low because waiting uses no CPU. The token investment is real, but slots now bind first.

### 62.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Blocking calls in slots** | Slots held while waiting. | Slot time broken down by state: running vs. awaiting dependency. | X3 slot telemetry; F5 spans. |
| **Long timeouts × retries** | Wait per case multiplied. | Timeout and retry configuration; span durations. | X9 config. |
| **No per-dependency limit** | One dependency can occupy all slots. | Share of busy slots by awaited dependency. | X3. |
| **Token throttling** | Gateway delays calls. | X6 throttle events. | X6. |
| **Orchestrator scheduling lag** | Steps not dispatched. | Schedule-to-start latency. | X2. |

### 62.2.3 Evidence Query

```sql
-- Share of slot time by state and awaited dependency, per minute of the load test
SELECT date_trunc('minute', s.ts) AS minute,
       s.state,                      -- running, awaiting_model, awaiting_tool
       s.awaited_dependency,         -- e.g. carrier_primary_status, s1_orders
       count(*) AS slot_samples
FROM x3_slot_samples s               -- one sample per slot per second
WHERE s.test_run = :run_id
GROUP BY 1, 2, 3
ORDER BY 1, slot_samples DESC;
```

The answer the query gives in this incident: most slot-seconds in state `awaiting_tool`, dependency `carrier_primary_status`.

### 62.2.4 Why CPU Is the Wrong Signal

Most autoscaling and capacity dashboards were built for services whose work is computation: a busy service uses CPU, an idle one does not. Agent runtimes are different. A typical agent step spends most of its wall-clock time waiting: for a model response, for a tool, for a downstream system. CPU measures the small fraction spent computing between waits. A runtime can therefore be saturated, in the sense that no slot is free for new work, while its hosts look nearly idle.

Three consequences follow. Autoscalers keyed on CPU will not add capacity when slots are exhausted. Dashboards that show CPU alone will tell on-call engineers that the runtime is healthy during exactly the failure in this chapter. And cost reviews may conclude that the runtime is over-provisioned and cut slots before a surge. The right signals are busy slots as a share of the pool, slot time by state (running, awaiting model, awaiting tool) and schedule-to-start latency at the orchestrator. Autoscaling, where used, keys on those.

| Signal | Healthy surge (waits out of slots) | This incident |
| :--- | :--- | :--- |
| CPU on worker hosts | Moderate | About 15% |
| Busy slots as share of pool | About 20% (80 of 400) | 100% |
| Slot time awaiting tools | Near zero | About 82% |
| Schedule-to-start latency at X2 | Seconds | Growing with queue |
| Throughput | Equal to arrivals (120 per min) | Flat at about 109 per min |

The first row looks reassuring in both columns. Only the rows below it distinguish a healthy surge from a saturated runtime, which is why on-call dashboards for agent runtimes lead with slots, not CPU.

---

## 62.3 Prescriptive Solution

### 62.3.1 Immediate Containment

1. Restore the 30-second timeout (A12), or shorter for the status call, which is advisory.
2. Limit concurrent primary-carrier calls with a bulkhead (62.3.3).
3. Enable the circuit breaker for the primary carrier ([Chapter 67](067-retries-doubled-carrier-load.md)) so that, once the carrier is known to be down, calls are skipped.

### 62.3.2 Durable Fix: Keep Waits Out of Worker Slots

**1. A slot runs work, then releases.** Agent steps are written so that a step ends when it needs to wait on an external dependency for more than a short, bounded time. The orchestrator (X2) records the wait and schedules continuation when the result arrives or a timer fires. [Chapter 63](063-fifty-thousand-workflows-waiting.md) covers durable waits at scale.

**2. Calls with uncertain latency are asynchronous.** For tools that may be slow, X9 accepts the request, returns a handle and delivers the result as an event. The step releases its slot.

**3. Model calls are treated the same way when latency is high.** If model latency rises under load, calls can be issued and awaited by the orchestrator rather than held in a slot, at the cost of more orchestration events.

**4. Timeouts are capacity decisions.** A timeout change requires a capacity model rerun ([Chapter 61](061-will-platform-survive-surge.md)), because slot time per case is an input.

### 62.3.3 Concurrency Limits per Dependency

Even with waits moved out of slots, each dependency needs a concurrency limit, for two reasons: to protect the dependency ([Chapter 67](067-retries-doubled-carrier-load.md)) and to keep one slow dependency from consuming shared resources such as connection pools, orchestrator timers or slots for any remaining synchronous calls.

*Calculated expectation, illustrative.* By Little's law, a dependency with a concurrency limit *C* and per-call time *W* can serve at most *C* ÷ *W* calls per unit time. For the primary-carrier status call during the outage, with a limit of 50 concurrent calls and 90 seconds per failing call (30 s × 3), throughput is at most 50 ÷ 1.5 = 33.3 calls per minute, and those calls occupy 50 concurrency units, not 327 slots.

| Dependency | Concurrency limit (illustrative) | When the limit is reached |
| :--- | :--- | :--- |
| Primary-carrier status (S2) | 50 | Fail fast with `dependency_saturated`; case proceeds on S9 feed data or waits durably |
| Alternate-carrier booking (S2) | Derived from quota ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)) | Queue by priority |
| Order system (S1) | 100 | Queue briefly; alert |
| Payments (S6) | 40 | Queue by priority |
| Model gateway (X6) | Governed by token reservations ([Chapter 65](065-token-rate-limit-twenty-percent.md)) | Priority admission |

```mermaid
flowchart LR
    subgraph X3["X3 worker slots (400)"]
        S1["Step: analyze case"]
    end
    S1 -->|"needs carrier status"| X9["X9 Tool Gateway"]
    X9 --> BH{"Carrier bulkhead<br/>in-flight < 50?"}
    BH -->|Yes| C["Async call to carrier"]
    BH -->|No| FF["Fail fast:<br/>dependency_saturated"]
    S1 -->|"releases slot"| X2["X2 durable wait<br/>(timer or event)"]
    C -->|"result event"| X2
    FF --> X2
    X2 -->|"continuation"| X3
```

**Figure 62.1 Slots release while waiting; a bulkhead bounds each dependency.** The continuation runs in a fresh slot when the result, a failure or a timer arrives.

### 62.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Asynchronous steps | More orchestration events, more complex code | Harness support (X4) for wait-and-resume patterns |
| Per-dependency limits | Some calls fail fast | Explicit fallback per dependency |
| Shorter timeouts | Slow-but-successful calls cut off | Measure latency distribution; set timeout above healthy 99th percentile |
| Continuation scheduling delay | Slight latency per wait | Acceptable for multi-minute dependencies |

### 62.3.5 Residual Risk

- Some synchronous calls will remain (short, reliable dependencies); their latency under load must be monitored.
- Orchestrator capacity becomes more important; [Chapter 63](063-fifty-thousand-workflows-waiting.md) and [Chapter 71](071-case-database-bottleneck.md) cover its limits.
- A concurrency limit set too low becomes a bottleneck; it is set from the capacity model, not guessed.

### 62.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Dependency latency is consistently short (under a second) | Synchronous call in slot is acceptable, with a concurrency limit. |
| Slots are cheap and elastic | Scaling slots can buy time, but blocked slots still hold connections and memory; fix the waits. |
| Dependency is known down | Circuit breaker skips calls entirely ([Chapter 67](067-retries-doubled-carrier-load.md)). |

### 62.3.7 The Decision Leadership Must Make

1. **Require that waits on external dependencies do not hold worker slots** beyond a short bound.
2. **Treat timeout and retry changes as capacity changes**, approved with a capacity model rerun.
3. **Fund harness support** for asynchronous steps so that teams adopt the pattern by default.

### 62.3.8 Where the Waits Go

Moving waits out of slots does not make them disappear; it moves them into the orchestrator as durable state. *Calculated expectation, illustrative, using assumptions A3 and A12.* By Little's law, at 120 cases per minute with each case waiting up to 90 seconds for the primary-carrier status call, about 180 cases are waiting at any moment. That is trivial as stored state: a few hundred records and timers. The same principle applied to longer waits changes the picture. A case that waits for the carrier's feed to resume, or for a customer reply, may wait hours. At 120 arrivals per minute for 180 minutes, if most cases wait for the carrier to recover, the orchestrator holds tens of thousands of waiting workflows. [Chapter 63](063-fifty-thousand-workflows-waiting.md) designs for that.

---

## 62.4 Engineering Execution

### 62.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Restore timeout; carrier bulkhead; circuit breaker | Tool gateway team |
| 2 | Slot state telemetry (running vs. awaiting, by dependency) | Runtime team |
| 3 | Asynchronous tool call support in X9 | Tool gateway team |
| 4 | Wait-and-resume pattern in X4 harness | Harness team |
| 5 | Per-dependency limits configured from capacity model | Platform analyst; gateway team |
| 6 | Load test with injected dependency latency | Platform team |

### 62.4.2 Bulkhead Configuration

```yaml
dependencies:
  carrier_primary_status:
    max_in_flight: 50
    timeout_s: 30
    attempts: 3
    on_saturated: fail_fast
    fallback: use_s9_feed_status
    circuit_breaker: {ref: ch67-carrier-primary}
  carrier_alternate_booking:
    max_in_flight: derived_from_quota   # Chapter 69
    on_saturated: queue_by_priority
  orders_s1:
    max_in_flight: 100
    timeout_s: 5
    on_saturated: queue
  payments_s6:
    max_in_flight: 40
    timeout_s: 10
    on_saturated: queue_by_priority
```

### 62.4.3 Wait-and-Resume Step

```python
"""X4 harness: a step that releases its slot while waiting on a slow tool."""


class Wait:
    def __init__(self, handle, timeout_s, resume_step):
        self.handle = handle
        self.timeout_s = timeout_s
        self.resume_step = resume_step


def analyze_case(ctx, tools):
    if ctx.get("carrier_status") is None:
        handle = tools.call_async("carrier_primary_status", {"shipment": ctx["shipment_id"]})
        if handle.saturated:
            ctx["carrier_status"] = tools.call("s9_feed_status", {"shipment": ctx["shipment_id"]})
        else:
            return Wait(handle, timeout_s=90, resume_step="analyze_case")  # slot released here
    return {"next": "propose_remedy", "carrier_status": ctx["carrier_status"]}


def on_resume(ctx, result):
    ctx["carrier_status"] = result if result.ok else {"status": "unknown", "source": "timeout"}
    return ctx
```

The orchestrator stores the wait and schedules `analyze_case` again when the handle completes or the timeout fires.

### 62.4.4 Load Test With Injected Latency

```mermaid
flowchart TD
    A["Load at 120 per min<br/>(Ch 60 model)"] --> B["Inject: primary carrier<br/>times out every call"]
    B --> C["Measure: throughput,<br/>busy slots by state,<br/>CPU, P1 deadlines"]
    C --> D{"Throughput meets model?<br/>Blocked-slot share below threshold?"}
    D -->|No| E["Find holding pattern<br/>(slot state query)"]
    E --> F["Fix: async, bulkhead,<br/>timeout"] --> A
    D -->|Yes| G["Pass"]
```

**Figure 62.2 Load test loop for slot occupancy.**

| Control | Setting |
| :--- | :--- |
| Blocked-slot share | Alert above 20% of busy slots for 5 minutes |
| Timeout changes | Require capacity model rerun and approval |
| New synchronous tool calls | Require latency evidence in tool registration |

### 62.4.5 Runbook: Throughput Plateau With Low CPU

1. Check busy slots: if near the pool size, continue; if not, look at the orchestrator (schedule-to-start latency).
2. Run the slot-state query: which state and which dependency hold slots.
3. If one dependency dominates: reduce its timeout, apply or lower its bulkhead, open its circuit breaker if it is down.
4. If model calls dominate: check X6 throttling ([Chapter 65](065-token-rate-limit-twenty-percent.md)).
5. Record the change and rerun the capacity model.

---

## 62.5 Verification

### 62.5.1 Reproducible Test

1. Run the surge load with the primary carrier timing out on every call.
2. Run again with 2-second added latency on S1 and S6.
3. Measure throughput, busy slots by state and dependency, and P1 time-to-resolution.

### 62.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Throughput under injected dependency latency | Meets the capacity model ([Chapter 61](061-will-platform-survive-surge.md)) |
| Share of busy slots blocked on dependencies | Below the agreed threshold (for example, 20%) |
| In-flight calls per dependency | Never above configured limit |
| Steps waiting on slow tools | Release slots; resume within objective after result |

### 62.5.3 Sign-Off Evidence

- Load test report with slot-state breakdown.
- Dependency limit configuration with capacity rationale.
- Harness and gateway support for asynchronous calls.

### 62.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Blocked-slot share | Above threshold |
| Busy slots near pool size with low CPU | Any sustained period |
| Bulkhead saturation by dependency | Sustained saturation |
| Timeout configuration changes | Any, without linked capacity review |

### 62.5.5 What the Test Does Not Prove

A passing test shows that slot occupancy stays healthy for the dependencies and latencies injected. It does not cover a dependency not yet identified as slow, or a new synchronous call added after the test. The slot-state telemetry in production is the continuing check: any dependency whose share of slot time grows is a candidate for the same treatment before the next surge.

---

## 62.6 Leadership Directive

> **Directive: worker slots do work, not waiting; every external dependency has bounded concurrency; and timeout changes are treated as capacity changes.**
>
> **Owner:** Head of platform engineering.
>
> **Deliver:** timeout restored, bulkhead and circuit breaker now; slot-state telemetry, asynchronous tool calls and wait-and-resume harness support within one quarter.
>
> **Evidence to bring to review:** load test throughput under injected latency, blocked-slot share and dependency saturation.
>
> **Escalate immediately if:** throughput plateaus with low CPU in a surge; a timeout is changed without capacity review; or one dependency occupies most slots.
