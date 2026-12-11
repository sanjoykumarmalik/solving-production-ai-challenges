# Chapter 84. The Carrier Recovered, and Our Backlog Overwhelmed It

> **Context in brief.** This chapter closes the carrier-outage story of Part VIII. [Chapter 63](063-fifty-thousand-workflows-waiting.md) designed waits so that about 50,000 cases could wait cheaply through a seven-hour outage, and calculated that processing them afterward takes hours. [Chapter 67](067-retries-doubled-carrier-load.md) bounded retries against the carrier while it was recovering at about 100 successful calls per minute. This chapter decides how the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) releases its backlog into a dependency that has just come back: through the **X1 Event Ingress**, which admits resumed cases, and the **X9 Tool Gateway**, which paces calls to the carrier. The goal is that the recovered dependency stays within its limits and the backlog clears within a predicted time.

---

## 84.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

After about seven hours, the primary carrier announced that its APIs were back. The platform held about 50,000 waiting cases. The carrier feed delivered its backlog of status events, every waiting case became ready, and the platform admitted them as fast as the agent stage could process them. Each case called the carrier to confirm status and re-dispatch. The carrier's capacity was still reduced; its API began failing; the X9 circuit breaker opened and closed repeatedly; and the carrier's operations team blocked the platform's traffic to protect its recovery, which the customer-facing teams experienced as a second outage. Nothing in the platform was broken. It simply had no policy for how fast to release work into a recovering partner.

| Item | Detail |
| :--- | :--- |
| Symptom | Releasing the backlog after recovery overloads the recovering dependency and causes a second outage. |
| Expected behavior | The backlog is released on a ramp that respects the dependency's recovering capacity, in deadline order, and clears within a predicted time. |
| Observed behavior | Release at full agent capacity; breaker flapping; partner blocked traffic. |
| Business exposure | Extended disruption; damaged partner relationship; recovery slower than it needed to be. |
| Urgency | High; every outage ends with a backlog. |
| Accountable decision-maker | Head of operations with the head of AI platform engineering. |
| Recommended first action | Agree recovery capacity steps with the carrier and pace release to them. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X1 Event Ingress; X9 Tool Gateway; X2 Workflow Orchestrator; S2 Carrier APIs; S9 Carrier feed. |

---

## 84.2 Diagnosis

### 84.2.1 The Numbers at Recovery

*Calculated expectation, illustrative, using assumption A1, the 50,000-case backlog of [Chapter 63](063-fifty-thousand-workflows-waiting.md), the agent-stage capacity of 108.2 cases per minute ([Chapter 61](061-will-platform-survive-surge.md)), the 100 successful calls per minute of [Chapter 67](067-retries-doubled-carrier-load.md), and extra assumptions: each resumed case makes 2 carrier calls, and new arrivals return to the baseline 12 per minute when the outage ends.*

| Quantity | Value |
| :--- | :--- |
| Agent-stage capacity available for backlog (108.2 − 12) | 96.2 cases per minute |
| Carrier calls at that release rate, including new arrivals ((96.2 + 12) × 2) | About 216 per minute |
| Carrier capacity in the first hour of recovery | 100 per minute |
| Overload ratio | About 2.2 times |

The platform can process the backlog more than twice as fast as the carrier can serve it in its first hour. Releasing at the agent stage's speed overloads the carrier. [Chapter 63](063-fifty-thousand-workflows-waiting.md)'s estimate of about 462 minutes to drain assumed the agent stage was the only constraint and did not subtract new arrivals; both corrections lengthen recovery.

### 84.2.2 Release Policies Compared

*Simulated result, from the code in 84.4.3.* The model steps minute by minute. The carrier serves calls up to its capacity, fails the rest, and, as an illustrative assumption about partner behavior, blocks the platform for 30 minutes if offered load exceeds 1.5 times its capacity for 5 consecutive minutes. Two capacity scenarios are assumed: a steady recovery (100, then 200 after one hour, then 400 after two hours) and a slow recovery (100 for three hours, 200 for two more, then 400).

| Scenario | Policy | Backlog cleared at minute | Minutes carrier overloaded | Minutes platform blocked | Failed carrier calls |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Steady recovery | Naive (agent-stage speed) | 589 | 62 | 58 | 14,568 |
| Steady recovery | Scheduled ramp | 562 | 0 | 0 | 0 |
| Steady recovery | Feedback ramp | 592 | 7 | 0 | 26 |
| Slow recovery | Naive | 721 | 126 | 174 | 42,720 |
| Slow recovery | Scheduled ramp | 639 | 0 | 0 | 0 |
| Slow recovery | Feedback ramp | 690 | 20 | 0 | 68 |

Three results matter. First, pacing does not slow recovery: the scheduled ramp clears the backlog sooner than naive release in both scenarios, because naive release loses time to blocks. Second, the naive policy produces tens of thousands of failed calls against a partner trying to recover. Third, the feedback ramp, which needs no knowledge of the carrier's capacity, avoids blocks at a small cost in time; it is the fallback when the carrier does not or cannot share its capacity steps.

### 84.2.3 Who Waits Longest

The release order comes from [Chapter 63](063-fifty-thousand-workflows-waiting.md): earliest deadline first. P1 cases from the outage were handled during it, through the alternate carrier ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)), or have already missed their 2-hour deadline and are with humans. P2 cases that entered the wait at the start of a seven-hour outage have waited 7 hours when recovery starts; with the scheduled ramp in the steady scenario, the last of the backlog is processed about 9.4 hours later. Released in deadline order, the oldest P2 cases go first, so P2 deadlines of 24 hours hold. P3 cases, with 72 hours, absorb the tail.

### 84.2.4 Competing Causes of a Post-Recovery Failure

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Release faster than recovering capacity** | Our backlog caused the overload | Offered load vs announced capacity | X9 metrics; partner communication |
| **Retry amplification** | Retries multiplied the backlog load | Retry share of calls ([Chapter 67](067-retries-doubled-carrier-load.md)) | X9 metrics |
| **Partner not fully recovered** | Capacity lower than announced | Errors at low offered load | X9 latency and errors |
| **Burst from the feed** | Status events delivered at once triggered resumptions | Feed delivery timestamps | S9 ingestion |

### 84.2.5 Evidence Query

```sql
-- Offered load against the carrier, per minute, after recovery announcement
SELECT date_trunc('minute', c.ts) AS minute,
       count(*) AS calls_offered,
       count(*) FILTER (WHERE c.status = 'ok') AS calls_ok,
       count(*) FILTER (WHERE c.is_retry) AS retries,
       count(*) FILTER (WHERE c.origin = 'backlog_release') AS from_backlog,
       max(cap.capacity_per_min) AS announced_capacity
FROM x9_tool_calls c
LEFT JOIN carrier_capacity_steps cap
  ON c.ts >= cap.from_ts AND c.ts < cap.to_ts AND cap.carrier = c.dependency
WHERE c.dependency = 's2_primary_carrier'
  AND c.ts > :recovery_announced_ts
GROUP BY 1
ORDER BY 1;
```

---

## 84.3 Prescriptive Solution

### 84.3.1 Immediate Containment

1. Stop backlog release; keep new-arrival traffic only.
2. Contact the carrier through the relationship owner; agree current capacity and steps.
3. Resume release at the agreed rate, in deadline order.

### 84.3.2 Durable Fix: A Recovery Ramp Policy

**1. Backlog release is a separate, paced flow.** Resumed cases enter a release queue at X1, distinct from new arrivals. New arrivals keep priority; the backlog uses the remaining allowance.

**2. The ceiling comes from the partner.** The release rate is capped at the partner's announced recovering capacity minus new-arrival load, divided by calls per case. Recovery capacity steps are part of the partner agreement, agreed before any outage ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)).

**3. Feedback within the ceiling.** Within the ceiling, X9 adjusts release by observed health: it adds a small increment each minute while calls succeed and halves the rate on errors or rising latency. If the partner shares no capacity, feedback alone governs.

**4. Deadline order.** The release queue is ordered by deadline ([Chapter 63](063-fifty-thousand-workflows-waiting.md)), with P1 first.

**5. Retries stay within budget.** Retry budgets from [Chapter 67](067-retries-doubled-carrier-load.md) apply; backlog calls are not retried immediately but returned to the release queue.

**6. The drain estimate is published.** The platform computes the expected clear time from the ramp and agent capacity, shows it to operations, and uses it for customer communication through S5 ([Chapter 63](063-fifty-thousand-workflows-waiting.md)).

```mermaid
flowchart LR
    FEED["S9 feed backlog<br/>status events"] --> X1["X1 release queue<br/>deadline order"]
    NEW["New arrivals<br/>12 per min"] --> ADM["Admission"]
    X1 --> PACE["Pacer<br/>min(partner ceiling, feedback rate)"]
    PACE --> ADM
    ADM --> AG["Agent stage<br/>108.2 per min"]
    AG --> X9["X9 gateway<br/>retry budget, breaker"]
    X9 --> CAR["S2 primary carrier<br/>recovering capacity"]
    X9 -.->|"errors, latency"| PACE
    PART["Partner capacity steps"] -.-> PACE
```

**Figure 84.1 Paced backlog release.** The pacer uses the lower of the partner's ceiling and the feedback rate.

### 84.3.3 Why Not Just Rely on the Circuit Breaker

A circuit breaker ([Chapter 67](067-retries-doubled-carrier-load.md)) protects the partner after it starts failing. It opens, waits, probes, and closes; with a large backlog behind it, the platform sends a burst each time it closes, and the breaker opens again. The result is the flapping seen in the incident. A breaker is the last line of defense; a ramp prevents the overload from occurring.

### 84.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Pacing the backlog | Cases wait in the release queue | Recovery is no slower overall (84.2.2) |
| Partner capacity agreement | Negotiation effort before outages | Part of the carrier contract review |
| Feedback ramp without partner data | Slightly slower than scheduled ramp | Use only when no capacity data |
| Separate release queue | More orchestration logic | Reuses deadline ordering from [Chapter 63](063-fifty-thousand-workflows-waiting.md) |

### 84.3.5 Residual Risk

- Partner capacity announcements may be optimistic; feedback within the ceiling covers this.
- Other customers of the same carrier also release backlogs; the carrier's real capacity for this platform may be lower than its total.
- If recovery takes longer than about 17 hours from the start of a seven-hour outage, the oldest P2 deadlines are at risk; the drain estimate makes this visible early.

### 84.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Partner provides a rate-limit header or quota signal | Use it as the ceiling, updated live. |
| Backlog small relative to capacity | Release immediately; ramp only beyond a backlog threshold. |
| Alternate carrier still active | Split backlog between carriers by quota ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)). |

### 84.3.7 The Decision Leadership Must Make

1. **Approve the recovery ramp policy**, including deadline order and published drain estimates.
2. **Require recovery capacity steps in carrier agreements.**
3. **Accept that recovery takes hours**, and fund the customer communication that goes with it.

---

## 84.4 Engineering Execution

### 84.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Separate release queue in X1 with deadline order | Ingress team |
| 2 | Pacer with partner ceiling and feedback | Gateway team |
| 3 | Capacity steps in carrier agreements | Carrier relationship owner |
| 4 | Drain estimate and S5 communication | Orchestrator team; customer operations |
| 5 | Recovery test with simulated partner | Platform test team |

### 84.4.2 Ramp Configuration

```yaml
recovery_ramp:
  dependency: s2_primary_carrier
  calls_per_case: 2
  ceiling:
    source: partner_capacity_steps
    minus: new_arrival_load
  feedback:
    increase_cases_per_min_each_minute: 2
    decrease_factor_on_error: 0.5
    error_rate_trigger: 0.01
    latency_p95_trigger_ms: 2000
    floor_cases_per_min: 5
  order: earliest_deadline_first
  new_arrivals_priority: true
  retries:
    budget_ratio: 0.10        # Chapter 67
    backlog_calls_failed: return_to_release_queue
  drain_estimate:
    publish_to: operations_dashboard
    customer_message_update_if_shift_minutes: 60
```

### 84.4.3 Simulation Code

```python
"""Backlog release after carrier recovery: naive, scheduled ramp, and feedback ramp.

Minute-step model, illustrative. Calls per case and carrier behavior are stated assumptions.
"""
BACKLOG = 50_000          # waiting cases when the carrier recovers (Chapter 63)
AGENT_CAP = 108.2         # cases per minute the agent stage can process (Chapter 61)
BASELINE = 12             # new arrivals per minute after recovery (A1)
CALLS_PER_CASE = 2        # carrier calls per case (assumption)
PROTECT_RATIO, PROTECT_AFTER, BLOCK_MIN = 1.5, 5, 30   # carrier self-protection (assumption)


SCENARIOS = {  # successful carrier calls per minute (assumption; 100 from Chapter 67)
    "steady recovery": lambda t: 100 if t < 60 else 200 if t < 120 else 400,
    "slow recovery": lambda t: 100 if t < 180 else 200 if t < 300 else 400,
}


def run(policy, carrier_capacity, horizon=1200):
    backlog, rate, over, blocked_until = BACKLOG, 10.0, 0, -1
    overload_minutes, blocked_minutes, failed_calls = 0, 0, 0
    for t in range(horizon):
        cap = carrier_capacity(t)
        spare_agent = AGENT_CAP - BASELINE
        if policy == "naive":
            release = spare_agent
        elif policy == "scheduled":
            release = max(0.0, (cap - BASELINE * CALLS_PER_CASE) / CALLS_PER_CASE)
        else:  # feedback: additive increase, multiplicative decrease
            release = rate
        release = min(release, spare_agent, backlog)
        offered = (release + BASELINE) * CALLS_PER_CASE
        if t < blocked_until:
            blocked_minutes += 1
            ok_cases = 0.0
            failed_calls += offered
        else:
            ok_calls = min(offered, cap)
            failed_calls += offered - ok_calls
            ok_cases = ok_calls / CALLS_PER_CASE - BASELINE
            ok_cases = max(0.0, min(release, ok_cases))
            if offered > cap:
                overload_minutes += 1
            over = over + 1 if offered > PROTECT_RATIO * cap else 0
            if over >= PROTECT_AFTER:
                blocked_until, over = t + BLOCK_MIN, 0
            if policy == "feedback":
                rate = rate + 2 if offered <= cap else max(5.0, rate / 2)
        backlog -= ok_cases
        if backlog <= 0:
            return t + 1, overload_minutes, blocked_minutes, round(failed_calls)
    return None, overload_minutes, blocked_minutes, round(failed_calls)


for name, cap in SCENARIOS.items():
    for p in ("naive", "scheduled", "feedback"):
        done, ov, bl, fc = run(p, cap)
        print(f"{name}, {p:9s}: cleared at minute {done}, overload minutes {ov}, "
              f"blocked minutes {bl}, failed carrier calls {fc}")
```

The model is deliberately simple: it ignores retries (bounded separately by [Chapter 67](067-retries-doubled-carrier-load.md)), assumes the carrier fails excess calls cleanly, and represents partner self-protection as a fixed block. Its purpose is to compare policies, not to predict a particular partner's behavior.

### 84.4.4 Scheduled Ramp Arithmetic

*Calculated expectation, illustrative, steady recovery scenario.* The hand calculation matches the simulation.

| Period | Carrier capacity | Minus new arrivals (12 × 2) | Backlog cases per minute | Cases cleared |
| :--- | :--- | :--- | :--- | :--- |
| First hour | 100 | 76 | 38 | 2,280 |
| Second hour | 200 | 176 | 88 | 5,280 |
| After | 400 | 376, but agent stage allows 96.2 | 96.2 | Remaining 42,440 in about 441 minutes |
| **Total** | | | | **About 561 minutes** |

### 84.4.5 Release Sequence

```mermaid
sequenceDiagram
    autonumber
    participant CAR as Carrier
    participant REL as Relationship owner
    participant PACE as Pacer
    participant X1 as X1 Release queue
    participant X9 as X9 Gateway
    CAR->>REL: recovering, 100 per min, steps hourly
    REL->>PACE: set ceiling steps
    loop every minute
        PACE->>X1: release up to min(ceiling, feedback) cases
        X1->>X9: calls in deadline order
        X9-->>PACE: error rate and latency
    end
    PACE->>PACE: publish drain estimate
```

**Figure 84.2 Recovery release loop.**

### 84.4.6 Runbook: Dependency Recovery With Backlog

1. Hold backlog release until the partner confirms recovery and capacity.
2. Set ceiling steps; enable feedback; confirm deadline order.
3. Publish the drain estimate; trigger S5 updates for waiting customers.
4. Watch error rate, latency and retry share; the pacer should respond automatically.
5. If the partner reports distress, drop to the floor rate and re-agree capacity.
6. Report actual clear time against estimate.

---

## 84.5 Verification

### 84.5.1 Reproducible Test

1. In staging, hold 50,000 waiting cases and a simulated carrier with recovering capacity steps and self-protection.
2. Trigger recovery; run with the ramp policy; then with ceiling data withheld (feedback only).
3. Measure offered load against capacity, blocks, failed calls, clear time and deadline outcomes.

### 84.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Offered load within partner capacity | At or below ceiling in every minute with ceiling data |
| Partner self-protection triggered | Never |
| Backlog clear time | Within 10% of the published estimate |
| P2 cases past deadline due to recovery | Zero in the seven-hour scenario |
| Retries within budget | 10% or less |

### 84.5.3 Sign-Off Evidence

- Recovery test report for both scenarios.
- Carrier agreements with capacity steps.
- Drain estimate accuracy from the test.

### 84.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Offered load above ceiling | Any minute |
| Release rate at floor for 30 minutes | Partner distress; contact |
| Drain estimate shift | More than 60 minutes |
| Backlog P2 nearing deadline | Any |

### 84.5.5 What the Test Does Not Prove

The simulated partner behaves as modeled. A real partner may recover unevenly, may impose limits by endpoint, and may be serving other customers' backlogs at the same time. The test proves that the platform respects whatever ceiling it is given and backs off on errors. The partner agreement and the relationship owner's live contact during recovery are what make the ceiling accurate.

---

## 84.6 Leadership Directive

> **Directive: when a dependency recovers, the platform releases its backlog on a ramp the dependency can absorb, in deadline order, with a published clear time.**
>
> **Owner:** Head of operations with the head of AI platform engineering.
>
> **Deliver:** hold-and-release procedure now; pacer, release queue, drain estimate and carrier capacity steps within one quarter.
>
> **Evidence to bring to review:** recovery test results, carrier agreements, and estimate accuracy after real recoveries.
>
> **Escalate immediately if:** a partner blocks traffic after recovery; offered load exceeds the ceiling; or recovery threatens P2 deadlines.
