# Chapter 67. Retries Doubled the Load on a Struggling Carrier API

> **Context in brief.** The **X9 Tool Gateway** and the **X6 Model Gateway and Router** in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) sit between agents and their dependencies, and both retry failed calls. Retries rescue individual requests from transient faults. Against a dependency that is failing because it is overloaded, they add load at the worst moment and can prevent it from recovering. This chapter enforces retry budgets, backoff with jitter and circuit breakers, so that retry amplification stays below an agreed factor and a struggling dependency can recover.

---

## 67.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

Three hours into the outage, the primary carrier began restoring its tracking API. Its engineers brought it back at reduced capacity, able to serve about 100 successful status requests per minute from the platform (an additional assumption for this chapter). The platform was sending about 120 first-attempt status calls per minute, one per arriving case. Every failed call was retried by X9 up to three attempts (A12). The agent harness treated a failed tool result as a reason to call the tool again, up to three times, and the orchestrator retried a failed step twice. The carrier's API saw several times the platform's real demand, failed most calls, and stayed in that state. The carrier's operations team eventually blocked the platform's traffic entirely to complete their recovery.

| Item | Detail |
| :--- | :--- |
| Symptom | Retry amplification overwhelmed an already degraded dependency. |
| Expected behavior | Retries happen at one layer, within a budget, with backoff and jitter; a circuit breaker stops calls to a failing dependency and probes for recovery. |
| Observed behavior | Retries at three layers; no budget; no breaker. |
| Business exposure | Slower carrier recovery; traffic blocked by a partner; worker slots held by timeouts ([Chapter 62](062-workers-idle-cases-not-moving.md)); partner relationship damaged. |
| Urgency | High during surges and partner incidents. |
| Accountable decision-maker | Head of platform engineering. |
| Recommended first action | Disable retries above X9; open a circuit breaker for the primary carrier; use S9 feed data meanwhile. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X9 Tool Gateway; X6 Model Gateway and Router; X4 harness; X2 orchestrator; S2. |

---

## 67.2 Diagnosis

### 67.2.1 What the Guidance Says

Practitioner guidance on retries is consistent. Brooker writes that "When failures are caused by overload, retries that increase load can make matters significantly worse," and illustrates stacked retries: in a five-layer system where each layer retries independently, "the load on the database will increase 243x, making it unlikely to ever recover" [1]. The Google SRE book describes per-client retry budgets: "A request will only be retried as long as this ratio is below 10%," alongside "a per-request retry budget of up to three attempts" [2], and warns that "the retries themselves may be keeping the backend in an overloaded mode" and to "avoid amplifying retries by issuing retries at multiple levels" [3].

### 67.2.2 How Much Load the Carrier Saw

*Simulated result, from the code in 67.4.2, an illustrative fixed-point model using assumption A12, with additional assumptions of 120 first-attempt calls per minute, a carrier able to serve 100 successful calls per minute, and each call failing with probability 1 − capacity ÷ offered load when offered load exceeds capacity.*

| Retry configuration | Offered load on carrier | Amplification | Failure probability per call |
| :--- | :--- | :--- | :--- |
| X9 only, 3 attempts | About 222 per minute | 1.85× | 0.55 |
| Stacked: X9 3 × harness 3 × orchestrator 2 | About 1,055 per minute | 8.8× | 0.91 |
| X9 only, with 10% retry budget | About 132 per minute | 1.10× | 0.24 |

Even X9 alone nearly doubles the load. Stacked retries multiply it almost ninefold. At full outage (every call failing), the stacked configuration sends 3 × 3 × 2 = 18 calls per case. Each failing call also holds resources for its timeout ([Chapter 62](062-workers-idle-cases-not-moving.md)).

### 67.2.3 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Retries at multiple layers** | Multiplicative amplification. | Calls per case per layer. | X9, X4, X2 logs. |
| **No retry budget** | Retries unbounded as failures rise. | Retry share of calls over time. | X9. |
| **No backoff or jitter** | Retries synchronized in waves. | Inter-retry intervals. | X9. |
| **No circuit breaker** | Calls continue to a known-failing dependency. | Failure rate vs. call rate. | X9. |
| **Dependency capacity reduced** | Partner recovering at reduced capacity. | Partner communication. | Carrier relationship owner. |

### 67.2.4 Evidence Query

```sql
-- Attempts per case and per layer against the primary carrier, by minute
SELECT date_trunc('minute', c.ts) AS minute,
       count(DISTINCT c.case_id) AS cases,
       count(*) AS calls,
       count(*) FILTER (WHERE c.attempt > 1) AS x9_retries,
       count(DISTINCT (c.case_id, c.harness_attempt)) AS harness_invocations,
       count(DISTINCT (c.case_id, c.step_attempt)) AS step_attempts,
       avg((c.status = 'ok')::int) AS success_rate
FROM x9_tool_calls c
WHERE c.tool = 'carrier_primary_status' AND c.ts BETWEEN :start AND :end
GROUP BY 1
ORDER BY 1;
```

### 67.2.5 Retries Cost the Platform Too

Retry amplification is usually discussed from the dependency's side. The platform pays as well. *Calculated expectation, illustrative, using assumptions A3, A5 and A12.* At full outage, the stacked configuration makes 18 calls per case, each waiting up to its 30-second timeout: up to nine minutes of waiting per case. If those waits are held in worker slots, 120 cases per minute would need about 1,080 slot-minutes per minute, against 400 slots in total (A11); the runtime would stall entirely. Even with waits moved out of slots ([Chapter 62](062-workers-idle-cases-not-moving.md)), each harness-level retry passes back through the model, because the harness asks the agent what to do after a failed tool call. Three harness attempts mean up to three extra model calls per case, which pushes the per-case retry factor far above the 1.1 in A5 and consumes the token capacity [Chapter 65](065-token-rate-limit-twenty-percent.md) reserved for urgent work. One retry layer, in the gateway, keeps retries away from both the slots and the model.

---

## 67.3 Prescriptive Solution

### 67.3.1 Immediate Containment

1. Disable retries at the harness and orchestrator layers for dependency failures.
2. Open the circuit breaker for the primary carrier; use S9 feed status as fallback.
3. Tell the carrier's operations team, through the relationship owner, what the platform has done and when probes will resume.

### 67.3.2 Durable Fix

**1. Retry at exactly one layer.** X9 (and X6 for models) owns retries for transient dependency failures. The harness and orchestrator do not retry dependency errors; they handle the final outcome (fallback, wait, escalate). Orchestrator retries remain for platform faults (worker crash, [Chapter 29](029-worker-crash-case-started-over.md)), not for dependency failures.

**2. Retry budget per dependency.** Retries for a dependency may not exceed a set fraction of first attempts over a sliding window, for example 10% [2]. When the budget is exhausted, failures are returned without retry.

**3. Backoff with jitter.** Each retry waits an exponentially increasing, randomized interval, so retries from many cases spread out rather than arrive in waves [1].

**4. Circuit breaker per dependency.** When the failure rate over a window exceeds a threshold, the breaker opens: calls fail immediately without reaching the dependency. After a cool-down, the breaker allows a small number of probe calls (half-open). If probes succeed, it closes gradually; if not, it reopens.

**5. Honor the dependency's signals.** Rate-limit responses and `retry-after` headers are obeyed; a partner's request to reduce traffic is applied as a configuration change, not an email.

**6. Fallback per dependency.** Each breaker has a declared fallback: S9 feed status for carrier status, queueing for bookings, human handling for payments.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure rate above 50% over 60 s
    Open --> HalfOpen: after 120 s cool-down
    HalfOpen --> Closed: probes succeed (5 of 5)
    HalfOpen --> Open: any probe fails
    Closed --> Closed: retries within 10% budget
```

**Figure 67.1 Circuit breaker states.** Thresholds are illustrative and set per dependency.

### 67.3.3 Retry Policy by Dependency

| Dependency | Retry layer | Attempts | Budget | Backoff | Breaker | Fallback |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Primary carrier status | X9 | Up to 3 | 10% | Exponential with full jitter, base 1 s | Yes | S9 feed status |
| Alternate carrier booking | X9 | Up to 2, idempotent only | 5% | Exponential with jitter | Yes | Queue by priority ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)) |
| Order system S1 | X9 | Up to 3 | 10% | Exponential with jitter | Yes | Wait durably |
| Payments S6 | X9 | Up to 2, idempotent only | 5% | Exponential with jitter | Yes | Human handling |
| Model provider | X6 | Up to 3, honoring `retry-after` | 10% | Per provider guidance | Yes | Fallback model ([Chapter 24](024-primary-model-down-fallback.md)) |

Non-idempotent operations are retried only with idempotency keys ([Chapter 28](028-timeout-after-booking-retry.md)).

### 67.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Fewer retries | Some transient failures not rescued | Budget allows retries when failures are rare |
| Breaker opens | Dependency unused even if partly available | Half-open probes; fallback quality |
| Single retry layer | Upper layers must handle failure outcomes | Harness patterns for fallback and wait |
| Jitter | Slightly longer average latency | Negligible against case deadlines |

### 67.3.5 Residual Risk

- Breaker thresholds tuned poorly can flap; hysteresis and minimum open times reduce this.
- Fallback data (S9 feed) may be stale; decisions note their data source.
- Partner systems may fail in ways that look like success (slow but 200 responses); latency thresholds are part of breaker logic.

### 67.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Dependency is internal and elastic | Retry budget still applies; breaker thresholds can be looser. |
| No fallback exists | Breaker still opens; cases wait durably ([Chapter 63](063-fifty-thousand-workflows-waiting.md)). |
| Partner offers status endpoint | Breaker uses partner status to open and close. |

### 67.3.7 The Decision Leadership Must Make

1. **Retries at one layer only**, with a budget, for every dependency.
2. **Circuit breakers with declared fallbacks** for every external dependency.
3. **Treat partners' capacity as shared**: the platform commits to not overwhelming them during their incidents.

---

## 67.4 Engineering Execution

### 67.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Remove dependency retries from harness and orchestrator | Harness and orchestrator teams |
| 2 | Retry budgets and jittered backoff in X9 and X6 | Gateway teams |
| 3 | Circuit breakers with fallbacks | Gateway teams; agent teams for fallbacks |
| 4 | Partner communication protocol | Carrier relationship owner |
| 5 | Fault-injection tests | Platform team |

### 67.4.2 Amplification Model

```python
"""Retry amplification against a degraded dependency (illustrative).

Demand D first-attempt calls per minute; dependency serves at most C successful calls per minute;
when offered load L exceeds C, each call fails with probability f = 1 - C/L.
Layers retry independently: tries per layer, innermost first.
"""


def amplification(f, layers):
    total, fail = 1.0, f
    for i, n in enumerate(layers):
        if i == 0:
            per = sum(f ** k for k in range(n))
            total *= per
            fail = f ** n
        else:
            per = sum(fail ** k for k in range(n))
            total *= per
            fail = fail ** n
    return total, fail


def fixed_point(D, C, layers, budget=None, iters=500):
    L = D
    for _ in range(iters):
        f = max(0.0, 1 - C / L) if L > 0 else 0.0
        a, _ = amplification(f, layers)
        newL = D * a
        if budget is not None:
            newL = min(newL, D * (1 + budget))
        L = 0.5 * L + 0.5 * newL
    return L, max(0.0, 1 - C / L)


if __name__ == "__main__":
    D, C = 120.0, 100.0
    for name, layers, budget in [("X9 3 tries only", [3], None),
                                 ("stacked 3 x 3 x 2", [3, 3, 2], None),
                                 ("single layer, 10% retry budget", [3], 0.10)]:
        L, f = fixed_point(D, C, layers, budget)
        print(f"{name}: offered load {L:.0f}/min ({L/D:.2f}x), failure prob per call {f:.2f}")
```

The model is deliberately simple: it ignores timing, backoff and the further degradation real services show under overload. Its purpose is to show the order of magnitude of amplification, not to predict a specific dependency's behavior.

### 67.4.3 Gateway Retry and Breaker

```python
"""X9: one retry layer with budget, jittered backoff and circuit breaker."""
import random
import time


class RetryBudget:
    def __init__(self, ratio=0.10, window_s=60):
        self.ratio, self.window_s = ratio, window_s
        self.firsts, self.retries = [], []

    def _trim(self, now):
        cutoff = now - self.window_s
        self.firsts = [t for t in self.firsts if t > cutoff]
        self.retries = [t for t in self.retries if t > cutoff]

    def record_first(self):
        self.firsts.append(time.monotonic())

    def allow_retry(self):
        now = time.monotonic()
        self._trim(now)
        if len(self.retries) < self.ratio * max(1, len(self.firsts)):
            self.retries.append(now)
            return True
        return False


def call_with_policy(call, breaker, budget, attempts=3, base_s=1.0, cap_s=20.0):
    if not breaker.allow():
        raise RuntimeError("circuit_open")
    budget.record_first()
    for attempt in range(attempts):
        result = call()
        breaker.record(result.ok)
        if result.ok or not result.retryable:
            return result
        if attempt == attempts - 1 or not budget.allow_retry() or not breaker.allow():
            return result
        delay = result.retry_after_s or random.uniform(0, min(cap_s, base_s * 2 ** attempt))
        time.sleep(delay)   # in production: schedule, do not block a slot (Chapter 62)
    return result
```

### 67.4.4 Fault Injection

```mermaid
flowchart TD
    A["Surge load<br/>120 status calls per min"] --> B["Inject: carrier serves<br/>100 successes per min, rest fail"]
    B --> C["Measure: calls per case,<br/>retry share, breaker state,<br/>carrier offered load"]
    C --> D{"Amplification<br/>below 1.2x?"}
    D -->|No| E["Find extra retry layer<br/>or budget gap"] --> A
    D -->|Yes| F["Inject recovery:<br/>capacity restored"]
    F --> G{"Breaker closes,<br/>no retry storm?"}
    G -->|Yes| H["Pass"]
    G -->|No| E
```

**Figure 67.2 Fault-injection test for retries.**

### 67.4.5 Runbook: Partner Dependency Degraded

1. Confirm the breaker opened; if not, open it manually.
2. Confirm fallback in use and decisions record the data source.
3. Check retry share and calls per case: any layer other than X9 retrying is a defect.
4. Contact the partner through the relationship owner; agree on probe rate during their recovery.
5. Allow half-open probes at the agreed rate; close gradually.

---

## 67.5 Verification

### 67.5.1 Reproducible Test

1. Run the fault injection in 67.4.4 with each dependency.
2. Measure retry amplification (calls ÷ first attempts) and breaker transitions.
3. Restore capacity and confirm recovery without a retry storm.

### 67.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Retry amplification under fault injection | Below the agreed factor (for example, 1.2×) |
| Layers retrying dependency failures | One (X9 or X6) |
| Breaker opens on sustained failure | Within the agreed window (for example, 60 s) |
| Recovery | Dependency recovers in test without a retry storm; breaker closes |

### 67.5.3 Sign-Off Evidence

- Fault-injection results per dependency.
- Retry policy table.
- Partner communication protocol.

### 67.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Retry share per dependency | Above budget |
| Calls per case per dependency | Above expected |
| Breaker state changes | Every open; flapping |
| Retries from harness or orchestrator for dependency errors | Any |


### 67.5.5 What the Test Does Not Prove

The fault-injection test shows that the platform's own retry behavior is bounded. It does not show how a particular partner's system behaves under the residual load, or how fast it recovers; those depend on the partner. The test also cannot catch a new retry layer added later, for example an agent instruction to "try again if the tool fails." The monitoring rule that flags retries from the harness or orchestrator for dependency errors is the continuing check.

---

## 67.6 Leadership Directive

> **Directive: retries never make a struggling dependency worse; they happen once, within a budget, with jitter, behind a circuit breaker.**
>
> **Owner:** Head of platform engineering.
>
> **Deliver:** stacked retries removed and breaker for the primary carrier now; budgets, jitter, breakers and fallbacks for all dependencies within one quarter.
>
> **Evidence to bring to review:** fault-injection amplification results and breaker behavior in real incidents.
>
> **Escalate immediately if:** a partner reports overload from the platform; amplification exceeds the agreed factor; or a breaker has no fallback.

---

## References

Retrieved 2026-12-11.

1. Brooker, M. "Timeouts, retries, and backoff with jitter." Amazon Builders' Library. Original URL <https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/>, which redirected at retrieval to <https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter>.
2. Forero Cuervo, A. "Handling Overload," [Chapter 21](021-provider-updated-model.md) in Beyer, B., C. Jones, J. Petoff and N. R. Murphy (eds.), *Site Reliability Engineering: How Google Runs Production Systems*. O'Reilly, 2016. <https://sre.google/sre-book/handling-overload/>
3. Ulrich, M. "Addressing Cascading Failures," [Chapter 22](022-invalid-json-one-in-two-hundred.md) in the same volume. <https://sre.google/sre-book/addressing-cascading-failures/>
