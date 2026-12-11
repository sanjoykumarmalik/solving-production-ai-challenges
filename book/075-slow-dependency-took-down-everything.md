# Chapter 75. A Slow Dependency Took Down Every Workflow

> **Context in brief.** Part IX turns from capacity to containment: how the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) keeps a fault in one place from becoming a failure everywhere. The **X9 Tool Gateway** connects every agent to every dependency, and the **X3 Agent Runtime** runs every workflow type. Both are shared, which makes them efficient and also makes them the paths along which a local fault spreads. [Chapter 62](062-workers-idle-cases-not-moving.md) bounded concurrency per dependency to keep worker slots productive. This chapter generalizes that into isolation by dependency and by workflow type, so that latency in one tool leaves unrelated workflows within their objectives.

---

## 75.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

On an ordinary weekday, the customer case system (S4) began a slow database migration. Its API latency for writing case notes rose from about 200 milliseconds to about 20 seconds. Every workflow type, delay exceptions, returns, and customer chat, wrote case notes to S4 synchronously after each significant step. Within minutes, X9's shared outbound connection pool was full of calls waiting on S4. Calls to the order system (S1), payments (S6) and carriers (S2), all healthy, queued behind them for a connection and began to time out. Worker slots filled with steps waiting on X9. The returns workflow, which had nothing to do with S4's migration and needed S4 only for a final note, stopped completing. The incident channel saw alerts for every dependency at once and spent the first half hour looking for a platform-wide outage.

| Item | Detail |
| :--- | :--- |
| Symptom | Latency in one tool caused platform-wide failures. |
| Expected behavior | A slow dependency affects only the steps that need it; other dependencies and workflow types stay within objective. |
| Observed behavior | Shared connection pool and worker pool; synchronous non-critical calls; failure spread to every workflow. |
| Business exposure | Full platform outage from a partial dependency problem; misdiagnosis; slow recovery. |
| Urgency | High. |
| Accountable decision-maker | Head of platform engineering. |
| Recommended first action | Give each dependency its own connection pool and concurrency limit; make non-critical writes asynchronous. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X9 Tool Gateway; X3 Agent Runtime; S4 Customer Case System. |

---

## 75.2 Diagnosis

### 75.2.1 What the Guidance Says

The OWASP Top 10 for Agentic Applications 2026 describes cascading failures as occurring "when a single fault (hallucination, malicious input, corrupted tool, or poisoned memory)" propagates across an agentic system (ASI08) [1]. Its prevention guidance includes isolation and trust boundaries "to contain failure propagation," and to "Implement blast-radius guardrails such as quotas, progress caps, circuit breakers between planner and executor" [1]. The incident here involves no malice; a slow tool is enough.

### 75.2.2 How the Latency Spread

*Calculated expectation, illustrative, by Little's law ([Chapter 62](062-workers-idle-cases-not-moving.md)), with additional assumptions of three S4 note writes per case, 120 cases per minute during a busy period, a shared X9 pool of 100 connections, and S4 latency rising from 0.2 to 20 seconds.*

| Quantity | S4 healthy | S4 slow |
| :--- | :--- | :--- |
| S4 calls per second | 6 | 6 |
| Connections held by S4 calls (rate × latency) | 1.2 | 120 |
| Shared pool | 100 | 100 |
| Connections left for S1, S6, S2 | About 99 | None |

S4 alone needs more connections than the pool holds. Every other dependency, each needing only a handful of connections at its normal latency, gets none. The same arithmetic applies to worker slots when the S4 call is made inside a slot: 6 calls per second × 20 seconds holds 120 slots on S4 notes alone.

```mermaid
flowchart TD
    S4["S4 latency 0.2 s → 20 s"] --> P["Shared X9 pool:<br/>S4 calls hold 120 of 100 connections"]
    P --> O["S1, S6, S2 calls wait for a connection"]
    O --> T["Timeouts on healthy dependencies"]
    P --> W["Worker slots blocked on X9"]
    W --> R["Returns and chat workflows stall"]
    T --> A["Alerts for every dependency"]
    R --> A
```

**Figure 75.1 Propagation through shared resources.** The fault is in S4; the failure is in everything that shares a pool with it.

### 75.2.3 Shared Resources That Couple Workflows

| Shared resource | Coupling | Isolation |
| :--- | :--- | :--- |
| Outbound connection pool (X9) | Slow dependency consumes connections | Pool per dependency |
| Worker slots (X3) | Blocked steps consume slots | Waits out of slots ([Chapter 62](062-workers-idle-cases-not-moving.md)); pools per workflow type |
| Thread or event-loop capacity in X9 | Slow responses hold handlers | Per-dependency executors |
| Orchestrator task queues (X2) | One workflow type's backlog delays others | Queues per workflow type |
| Model gateway budgets (X6) | Retries for one workflow consume tokens | Budgets per workflow type and priority ([Chapter 65](065-token-rate-limit-twenty-percent.md)) |

### 75.2.4 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Shared pool exhaustion** | Healthy dependencies starved. | Pool wait time by dependency; S4 share of held connections. | X9 metrics. |
| **Platform outage** | X9 or X3 itself failing. | Errors on dependencies with no pool wait. | X9, X3. |
| **Multiple dependencies degraded** | Coincident failures. | Dependency-side latency (their metrics). | Dependency owners. |
| **Synchronous non-critical calls** | Notes block progress. | Call criticality classification. | Tool registry (K2). |

### 75.2.5 Why Diagnosis Took Half an Hour

In a shared-pool cascade, every dependency reports the same symptom: calls are slow and timing out. Dashboards built on error rates per dependency light up together, and the natural conclusion is that the platform itself has failed. The one distinguishing signal, upstream latency measured from the moment a connection is obtained rather than from the moment the call is requested, is rarely on the first dashboard an on-call engineer opens. Splitting each call's time into "waiting for a connection" and "waiting for the dependency" is cheap to instrument and turns a half-hour investigation into a glance: the dependency with high upstream time is the cause, and the ones with high pool wait are its victims.

### 75.2.6 Evidence Query

```sql
-- Connections held and pool wait by dependency, per minute
SELECT date_trunc('minute', c.ts) AS minute, c.dependency,
       avg(c.connections_held) AS held,
       percentile_cont(0.95) WITHIN GROUP (ORDER BY c.pool_wait_ms) AS p95_pool_wait_ms,
       percentile_cont(0.95) WITHIN GROUP (ORDER BY c.upstream_latency_ms) AS p95_upstream_ms
FROM x9_connection_samples c
WHERE c.ts BETWEEN :start AND :end
GROUP BY 1, 2
ORDER BY 1, held DESC;
```

High pool wait with normal upstream latency for S1 and S6, and high upstream latency for S4 alone, is the signature of a shared-pool cascade.

---

## 75.3 Prescriptive Solution

### 75.3.1 Immediate Containment

1. Open the circuit breaker for S4 note writes ([Chapter 67](067-retries-doubled-carrier-load.md)); queue notes for later delivery.
2. Restart X9 pools to release held connections if they do not drain once the breaker opens.
3. Confirm S1, S6 and S2 calls recover; tell the incident channel the scope is S4 only.

### 75.3.2 Durable Fix: Bulkheads by Dependency and Workflow Type

**1. A connection pool and concurrency limit per dependency.** Each dependency has its own pool, sized from its normal rate and latency with headroom (Little's law). When it is exhausted, only calls to that dependency wait or fail.

**2. Criticality per tool call.** The tool registry (K2) marks each call as critical (the case cannot proceed without it) or deferrable (the case can proceed and the call can complete later). Case notes, analytics events and non-blocking notifications are deferrable.

**3. Deferrable calls go through an outbox.** Deferrable writes are recorded in the workflow's state and delivered asynchronously ([Chapter 39](039-webhook-twice-two-messages.md)). A slow S4 delays notes, not cases.

**4. Separate worker pools per workflow type.** Delay, returns and chat workflows run in separate slot pools with their own limits, so a backlog in one cannot occupy the others' slots. Pools can borrow idle capacity, but not below a reserved minimum.

**5. Timeouts and breakers per dependency.** Each dependency's timeout reflects its healthy latency distribution; its breaker opens on latency as well as errors ([Chapter 67](067-retries-doubled-carrier-load.md)).

**6. Dependency-scoped alerting.** Alerts name the dependency whose upstream latency rose, separately from dependencies that are only waiting. This shortens diagnosis from "everything is down" to "S4 is slow."

```mermaid
flowchart LR
    subgraph X3["X3 worker pools"]
        WD["Delay workflows"]
        WR["Returns workflows"]
        WC["Chat workflows"]
    end
    subgraph X9["X9 per-dependency bulkheads"]
        P1["S1 pool (30)"]
        P6["S6 pool (20)"]
        P2["S2 pool (40)"]
        P4["S4 pool (10)"]
        OB["Outbox for deferrable calls"]
    end
    WD --> P1
    WD --> P2
    WR --> P1
    WR --> P6
    WC --> P1
    WD --> OB
    WR --> OB
    WC --> OB
    OB --> P4
```

**Figure 75.2 Isolation by dependency and workflow type.** Pool sizes are illustrative. Deferrable S4 writes leave the case path through the outbox.

### 75.3.3 Sizing Each Bulkhead

*Calculated expectation, illustrative.* A pool needs about rate × latency connections at normal load, plus headroom for variability and bursts.

| Dependency | Calls per second (busy period) | Healthy p99 latency | Connections at normal load | Pool (with headroom, illustrative) |
| :--- | :--- | :--- | :--- | :--- |
| S1 orders | 10 | 0.3 s | 3 | 30 |
| S6 payments | 2 | 1.0 s | 2 | 20 |
| S2 carriers | 4 | 2.0 s | 8 | 40 |
| S4 case notes (via outbox) | 6 | 0.5 s | 3 | 10 |

When S4 slows to 20 seconds, its pool of 10 limits S4 throughput to 0.5 calls per second; the outbox grows, and nothing else is affected. When S4 recovers, the outbox drains at the pool's rate, within S4's limits ([Chapter 84](084-carrier-recovered-backlog-overwhelmed.md) covers controlled release).

### 75.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| More pools | Less statistical sharing; more configuration | Sizing from measured rates; review quarterly |
| Asynchronous notes | Case record in S4 briefly behind | Outbox delivery objective; case view reads platform state |
| Separate worker pools | Idle capacity in one pool cannot fully help another | Borrowing above reserved minimums |
| Latency-based breakers | Possible false trips | Thresholds from healthy percentiles; hysteresis |

### 75.3.5 Residual Risk

- A dependency that every workflow needs critically (for example S1) still affects all workflows when slow; isolation limits spread to other dependencies, not the effect of S1 itself.
- Pools sized for normal load may be too small for surges; the capacity model ([Chapter 61](061-will-platform-survive-surge.md)) includes them.
- Outbox backlogs can become large; they are monitored like any queue ([Chapter 66](066-queue-growing-backlog-or-spiral.md)).

### 75.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Dependency is critical for every workflow | Bulkhead still prevents spread to others; add degraded mode for that dependency. |
| Very few dependencies, low volume | Shared pool with per-dependency concurrency limits may suffice. |
| Dependency offers asynchronous interface | Use it for deferrable writes. |

### 75.3.7 When the Slow Dependency Is Critical for Everyone

Bulkheads contain a slow dependency to the steps that need it. When the dependency is the order system (S1), almost every step of every workflow needs it, and isolation alone cannot keep cases moving. The platform then needs a degraded mode for that dependency, decided in advance.

| Degraded mode for S1 | What continues | What stops |
| :--- | :--- | :--- |
| Read from a recent replica or cache | Analysis using order data up to a stated age | Actions that require current order state ([Chapter 34](034-acted-on-changed-order.md)) |
| Defer actions | Analysis and customer messages | Commits to S1 until it recovers |
| Human routing for P1 | Urgent cases handled by people with direct access | Agent commits for P1 |

The decision about which degraded mode applies, and for how long, belongs in the runbook, not in the incident channel.

### 75.3.8 The Decision Leadership Must Make

1. **Require bulkheads per dependency and per workflow type** as a platform standard.
2. **Classify every tool call as critical or deferrable**, with deferrable calls asynchronous.
3. **Accept that some records (case notes) may lag** during dependency incidents.

---

## 75.4 Engineering Execution

### 75.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Per-dependency pools and limits in X9 | Gateway team |
| 2 | Criticality field in K2 for every tool | Tool owners |
| 3 | Outbox for deferrable calls | Orchestrator team |
| 4 | Worker pools per workflow type with borrowing | Runtime team |
| 5 | Latency-aware breakers and dependency-scoped alerts | Gateway team; telemetry team |
| 6 | Latency-injection tests | Platform team |

### 75.4.2 Bulkhead Configuration

```yaml
x9_bulkheads:
  orders_s1:        {pool: 30, timeout_s: 2,  breaker: {p99_latency_s: 1.5, error_rate: 0.5}}
  payments_s6:      {pool: 20, timeout_s: 5,  breaker: {p99_latency_s: 4,   error_rate: 0.5}}
  carriers_s2:      {pool: 40, timeout_s: 30, breaker: {p99_latency_s: 20,  error_rate: 0.5}}
  case_notes_s4:    {pool: 10, timeout_s: 3,  breaker: {p99_latency_s: 2,   error_rate: 0.5}, mode: outbox}
x3_worker_pools:
  delay:   {reserved_slots: 240, max_slots: 360}
  returns: {reserved_slots: 80,  max_slots: 160}
  chat:    {reserved_slots: 80,  max_slots: 160}
  total_slots: 400
```

### 75.4.3 Criticality-Aware Tool Call

```python
"""X4/X9: route deferrable calls to the outbox; critical calls to their bulkhead."""


def call_tool(tool, args, ctx, bulkheads, outbox):
    if tool["criticality"] == "deferrable":
        outbox.record(case_id=ctx["case_id"], tool=tool["name"], args=args,
                      idempotency_key=f'{ctx["case_id"]}:{tool["name"]}:{ctx["step_id"]}')
        return {"status": "deferred"}
    pool = bulkheads[tool["dependency"]]
    if not pool.try_acquire(timeout_s=0.05):
        return {"status": "dependency_saturated", "dependency": tool["dependency"]}
    try:
        return pool.call(tool, args, timeout_s=pool.timeout_s)
    finally:
        pool.release()
```

### 75.4.4 Latency Injection Test

```mermaid
sequenceDiagram
    autonumber
    participant GEN as Mixed load (delay, returns, chat)
    participant PL as Platform
    participant S4 as S4 stub
    participant MON as Per-workflow metrics
    GEN->>PL: steady mixed traffic
    Note over S4: Inject 20 s latency on S4
    PL->>S4: notes via outbox, pool of 10
    PL->>MON: completion rate and latency per workflow type
    MON-->>GEN: unrelated workflows within objective?
    Note over S4: Remove latency
    PL->>S4: outbox drains within S4 limits
```

**Figure 75.3 Latency injection into one dependency.**

### 75.4.5 Runbook: Many Dependencies Alerting at Once

1. Look at upstream latency per dependency, not errors: find the one whose own latency rose.
2. Check pool wait times: dependencies with high pool wait but normal upstream latency are victims, not causes.
3. Open the breaker for the cause; confirm victims recover.
4. If victims do not recover, check for remaining shared resources (worker pools, executors).
5. Record which shared resource carried the cascade, for the post-incident review.

---

## 75.5 Verification

### 75.5.1 Reproducible Test

1. Inject 20-second latency into each dependency in turn under mixed load.
2. Measure completion rate and latency for each workflow type, and pool waits for each dependency.
3. Confirm outbox growth and drain for deferrable calls.

### 75.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Unrelated workflows under latency injection into one dependency | Within objective |
| Pool wait on healthy dependencies | Unchanged within tolerance |
| Deferrable calls | Never block case progress |
| Diagnosis | Dependency-scoped alert names the cause |

### 75.5.3 Sign-Off Evidence

- Latency injection results per dependency.
- Bulkhead and pool configuration with sizing rationale.
- Criticality classification for all tools.

### 75.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Upstream latency per dependency | Above healthy p99 |
| Pool wait per dependency | Above threshold |
| Outbox depth and age | Above threshold |
| Worker pool borrowing | Sustained at maximum |

### 75.5.5 What the Test Does Not Prove

Injection tests cover the shared resources the team knows about. Cascades often travel through resources nobody listed: a shared DNS resolver, a logging library that blocks when its sink is slow, a single thread that serializes some step. When a test shows an unrelated workflow slowing, the investigation is the valuable part: it finds the next shared resource to isolate.

---

## 75.6 Leadership Directive

> **Directive: a slow dependency slows only the steps that need it; every dependency and workflow type has its own bulkhead, and non-critical calls never block a case.**
>
> **Owner:** Head of platform engineering.
>
> **Deliver:** per-dependency pools and S4 outbox now; criticality classification, workflow-type worker pools, latency breakers and injection tests within one quarter.
>
> **Evidence to bring to review:** latency injection results, pool waits during real incidents, and time to diagnosis.
>
> **Escalate immediately if:** a single dependency's latency affects unrelated workflows; a tool lacks a criticality classification; or an outbox grows without draining.

---

## References

Retrieved 2026-12-11.

1. OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications 2026*, "ASI08: Cascading Failures." <https://genai.owasp.org/agentic-applications-2026/asi08-cascading-failures/>
