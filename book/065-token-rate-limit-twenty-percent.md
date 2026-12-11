# Chapter 65. We Hit the Token Rate Limit at Twenty Percent of Forecast

> **Context in brief.** The **X6 Model Gateway and Router** in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) is the only path from agents to model providers. [Chapter 61](061-will-platform-survive-surge.md) found that input tokens are the first resource to bind on the case path during the surge, capping agent processing at about 108 cases per minute against 120 arriving. This chapter covers the case where tokens bind far earlier than any calculation predicted, explains how provider rate limits are actually enforced, and sets the decisions leadership must make: which kind of token capacity to buy, and how to reserve it by priority.

---

## 65.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

In the first surge load test, agent throughput flattened at about 22 cases per minute, roughly 18% of the 120-per-minute forecast and far below the 108 the capacity model predicted. The gateway logged a steady stream of rate-limit errors from the provider. The organization's contracted limit was 5 million input tokens per minute (A7). Investigation found two causes. First, during the pilot, the platform's workspace with the provider had been given its own input-token limit of 1 million per minute to contain spend, and nobody had removed it. Second, when the carrier feed delivered events in five-minute batches ([Chapter 60](060-forecast-outage-exceptions.md)), hundreds of cases started analysis within the same few seconds, and the provider's limiter rejected requests in bursts even when the per-minute average was within limit.

| Item | Detail |
| :--- | :--- |
| Symptom | Model calls are throttled long before projected volume. |
| Expected behavior | Token capacity matches the forecast peak, with headroom; capacity is reserved by priority; bursts are smoothed before reaching the provider. |
| Observed behavior | A forgotten workspace limit; burst arrivals; no priority reservation. |
| Business exposure | Surge throughput at a fraction of plan; P1 cases throttled alongside P3. |
| Urgency | High. |
| Accountable decision-maker | Head of platform engineering, with procurement for provider capacity. |
| Recommended first action | Inventory every limit between agents and the provider; remove or resize the workspace limit; smooth bursts at X6. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X6 Model Gateway and Router; X1 (arrival smoothing); F7 (spend). |

---

## 65.2 Diagnosis

### 65.2.1 How Provider Limits Are Enforced

Provider rate limits are not a single number. Using one provider's documentation as an example: limits for its messages interface "are measured in requests per minute (RPM), input tokens per minute (ITPM), and output tokens per minute (OTPM) for each model class" [1]. Limits are "set at the organization level," and organizations can also "set custom spend and rate limits for each workspace," while "Organization-wide limits always apply, even if workspace limits add up to more" [1]. Enforcement uses a token bucket, so "capacity is continuously replenished up to your maximum limit, rather than being reset at fixed intervals" [1], and the documentation warns: "You might hit rate limits over shorter time intervals. For instance, a rate of 60 requests per minute (RPM) might be enforced as 1 request per second. Short bursts of requests can exceed the limit and trigger rate limit errors" [1].

The same documentation notes that its default input-token limits "count only uncached input tokens," and that "only `input_tokens` + `cache_creation_input_tokens` count toward your ITPM limit" [1]. Other providers differ in detail; the point for leaders is that the effective limit depends on the limiter type, the model class, the organizational scope, the time window and caching.

### 65.2.2 Limits Between the Agent and the Provider

| Layer | Example limit | Who sets it |
| :--- | :--- | :--- |
| Provider organization | ITPM, OTPM, RPM per model class | Provider, by contract or tier |
| Provider workspace or project | Lower custom limits | The organization's administrators |
| X6 gateway | Per-tenant and per-priority budgets | Platform team |
| Agent bundle | Per-case token budget ([Chapter 26](026-agent-loops-forty-tool-calls.md)) | Agent team |
| Region or endpoint | Capacity per regional endpoint ([Chapter 53](053-data-outside-region.md)) | Provider |

The lowest applicable limit at each moment is the real limit. In the incident, the workspace limit of 1 million per minute capped throughput at about 1,000,000 ÷ 46,200 ≈ 21.6 cases per minute.

### 65.2.3 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Lower limit at another scope** | Workspace or project limit binds. | Rate-limit error details naming the limiter; workspace settings. | Provider console; error bodies. |
| **Burst enforcement** | Average fine, short windows exceeded. | Errors clustered after batch arrivals. | X6 logs aligned with X1 arrivals. |
| **Wrong model class** | Router concentrates traffic on one class. | Calls by model class. | X6 routing log. |
| **Retries amplifying load** | Throttled calls retried immediately. | Retry share of requests. | X6 ([Chapter 67](067-retries-doubled-carrier-load.md)). |
| **Larger prompts than assumed** | Tokens per call above A6. | Measured input tokens per call. | X6 usage records. |

### 65.2.4 Evidence Query

```sql
-- Rate-limit errors by limiter type and second, aligned with arrivals
SELECT date_trunc('second', e.ts) AS sec,
       e.limiter,                     -- itpm, otpm, rpm, from error body
       e.scope,                       -- organization, workspace
       count(*) AS errors,
       (SELECT count(*) FROM x1_admitted a WHERE date_trunc('second', a.ts) = date_trunc('second', e.ts)) AS admitted
FROM x6_provider_errors e
WHERE e.status = 429 AND e.ts BETWEEN :start AND :end
GROUP BY 1, 2, 3
ORDER BY 1;
```

### 65.2.5 Why Nobody Noticed at Baseline

*Calculated expectation, illustrative, using assumptions A1, A5 and A6.* At baseline (A1, 12 cases per minute), the platform needs about 12 × 46,200 ≈ 554,000 input tokens per minute, comfortably inside the forgotten 1 million workspace limit. The limit was invisible for months because normal traffic used just over half of it. It became binding only when arrivals passed about 21.6 per minute, a level reached in the first minutes of any meaningful surge. This is the general shape of hidden limits: set for a pilot, sized against pilot traffic, and discovered on the first day that matters. The only reliable defense is an inventory of every limit on the path, reconciled against the capacity plan, and a load test against the real provider limiter rather than a local stub.

---

## 65.3 Prescriptive Solution

### 65.3.1 Immediate Containment

1. Remove or resize the workspace limit to match the capacity plan, with a spend guardrail in F7 instead ([Chapter 74](074-surge-cost-four-times-forecast.md)).
2. Smooth admission at X1 so that batched arrivals reach X6 at a steady rate.
3. Configure X6 to honor `retry-after` and to stop immediate retries ([Chapter 67](067-retries-doubled-carrier-load.md)).

### 65.3.2 Durable Fix, Part 1: Reduce Counted Tokens

The cheapest capacity is tokens that are not counted. Agent prompts share a large, stable prefix: system instructions, policy excerpts, tool definitions. Where the provider supports prompt caching and does not count cached reads against input-token limits [1], structuring prompts so that the stable prefix is cached reduces counted input tokens per call.

*Calculated expectation, illustrative, using assumptions A5, A6 and A7, with the additional assumption that 70% of each 6,000-token input is a cacheable prefix read from cache, and ignoring periodic cache-creation tokens.*

| Quantity | Without caching | With caching |
| :--- | :--- | :--- |
| Counted input tokens per call | 6,000 | 1,800 |
| Counted input tokens per case (7.7 calls) | 46,200 | 13,860 |
| Cases per minute under 5 million ITPM | 108.2 | 360.8 |
| Output-token cap (unchanged, A7) | 129.9 | 129.9 |

With caching, input tokens stop binding, and output tokens become the token limit at about 130 cases per minute, above the 120 forecast. Cache-creation tokens and cache expiry reduce the gain somewhat; the load test measures the real figure.

### 65.3.3 Durable Fix, Part 2: Choose the Capacity Type

| Capacity type | What it gives | Risk | Fits |
| :--- | :--- | :--- | :--- |
| Shared, rate-limited (standard tier) | Limits per minute; no guarantee under provider-wide load | Throttling or latency when the provider is busy | Baseline and P3 work |
| Reserved or priority capacity | Committed throughput | Paid whether used or not | P1 and P2 at forecast peak |
| Multi-provider | Independence from one provider's limits and outages | Quality differences, evaluation and residency work (Chapters [23](023-routing-hard-case-cheap-model.md), [24](024-primary-model-down-fallback.md), [53](053-data-outside-region.md)) | Large fleets; regulated continuity needs |
| Smaller model for some steps | More cases per token budget | Quality on hard cases ([Chapter 23](023-routing-hard-case-cheap-model.md)) | Classification and extraction steps |

The decision is commercial as well as technical: reserved capacity is a fixed cost sized to the peak, while shared capacity is cheap until the day it is needed most.

### 65.3.4 Durable Fix, Part 3: Reserve by Priority Inside the Gateway

Whatever the provider capacity, X6 divides it by priority, so that P1 cases are never throttled because P3 cases arrived first.

*Calculated expectation, illustrative, using assumptions A4, A5 and A6, without caching.* P1 arrivals during the surge are 24 per minute; their input-token demand is 24 × 46,200 ≈ 1.11 million per minute, and output-token demand 24 × 3,080 ≈ 74,000 per minute.

| Priority | Reserved input tokens per minute (illustrative) | Can borrow unused capacity? |
| :--- | :--- | :--- |
| P1 | 1.2 million | Yes, from P2 and P3 |
| P2 | 2.8 million | Yes, from P3 |
| P3 | 1.0 million | Only when others are idle |

```mermaid
flowchart LR
    AG["Agent calls<br/>(priority tagged)"] --> SM["X1/X6 smoothing<br/>steady release per second"]
    SM --> RES{"X6 priority budgets<br/>token buckets per priority"}
    RES -->|"P1 within reserve"| PR["Provider<br/>(reserved capacity)"]
    RES -->|"P2, P3 within budget"| PS["Provider<br/>(shared capacity)"]
    RES -->|"over budget"| Q["Queue by deadline<br/>or route to smaller model"]
    PR --> R["Responses"]
    PS --> R
```

**Figure 65.1 Token capacity reserved by priority, with smoothing before the provider.**

### 65.3.5 Smoothing Bursts

The provider's limiter may enforce over short windows [1]. X6 therefore releases calls at a steady rate per second derived from the per-minute budget, rather than passing bursts through. A batch of 600 cases arriving in one minute ([Chapter 60](060-forecast-outage-exceptions.md)) is admitted by X1 and its model calls are released by X6 across the following minutes at the budgeted rate, in deadline order.

### 65.3.6 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Reserved capacity | Fixed cost | Size to P1 and P2 peak only; shared for the rest |
| Prompt caching | Prompt structure constraints; cache-write cost | Stable prefix design; measure hit rate |
| Priority reservation | P3 slows first | By design; P3 deadlines absorb it |
| Smoothing | Adds seconds of latency | Negligible against case deadlines |

### 65.3.7 Residual Risk

- Provider-wide incidents can reduce real throughput below contracted limits; multi-provider fallback ([Chapter 24](024-primary-model-down-fallback.md)) addresses this, with residency constraints ([Chapter 53](053-data-outside-region.md)).
- Prompt growth over time silently reduces capacity; tokens per call are monitored against A6.
- Workspace and organization limits can be changed by administrators; changes are tracked.

### 65.3.8 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Caching unavailable for the model in use | Capacity must be bought; reserve for P1 and P2. |
| Output tokens bind | Shorter outputs, structured responses, or more output capacity. |
| Very high variability in volume | Reserved capacity for a base, shared or multi-provider for peaks. |

### 65.3.9 The Decision Leadership Must Make

1. **Choose the capacity mix**: reserved for urgent work at forecast peak, shared for the rest, with or without a second provider.
2. **Fund prompt caching work** as a capacity investment.
3. **Own every limit**: no workspace or project limit exists without an owner and a link to the capacity plan.

---

## 65.4 Engineering Execution

### 65.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Inventory all provider-side limits; resize workspace limit | Platform team; provider account owner |
| 2 | Smoothing at X1 and X6 | Ingress and gateway teams |
| 3 | Priority token buckets in X6 | Gateway team |
| 4 | Prompt prefix restructuring for caching | Agent teams; harness team |
| 5 | Capacity purchase decision | Head of platform engineering; procurement |
| 6 | Token load test | Platform team |

### 65.4.2 Gateway Budget Configuration

```yaml
x6_token_budgets:
  provider_limits:            # mirrored from provider, reviewed monthly
    input_tokens_per_min: 5000000
    output_tokens_per_min: 400000
    scope: organization
    workspace_override: none
  release:
    smoothing: per_second
  priorities:
    P1: {input_reserved: 1200000, output_reserved: 90000, borrow_from: [P2, P3]}
    P2: {input_reserved: 2800000, output_reserved: 230000, borrow_from: [P3]}
    P3: {input_reserved: 1000000, output_reserved: 80000, borrow_from: []}
  on_exhausted:
    P1: queue_by_deadline
    P2: queue_by_deadline
    P3: queue_or_route_small_model
  honor_retry_after: true
```

### 65.4.3 Priority Token Bucket

```python
"""X6: per-priority token buckets with borrowing, refilled continuously."""
import time


class Bucket:
    def __init__(self, per_min):
        self.capacity = per_min
        self.tokens = per_min
        self.rate = per_min / 60.0
        self.ts = time.monotonic()

    def refill(self):
        now = time.monotonic()
        self.tokens = min(self.capacity, self.tokens + (now - self.ts) * self.rate)
        self.ts = now

    def take(self, n):
        self.refill()
        if self.tokens >= n:
            self.tokens -= n
            return True
        return False


def admit_call(priority, est_input_tokens, buckets, borrow):
    if buckets[priority].take(est_input_tokens):
        return True
    for lender in borrow.get(priority, []):
        if buckets[lender].take(est_input_tokens):
            return True
    return False
```

Input-token estimates use counted tokens (uncached plus cache creation) where the provider counts that way; actual usage from responses corrects the buckets.

### 65.4.4 Token Load Test

```mermaid
sequenceDiagram
    autonumber
    participant GEN as Surge generator (Ch 60, batched arrivals)
    participant X6 as X6 Gateway
    participant PV as Provider (test capacity)
    participant MON as Metrics
    GEN->>X6: calls tagged P1, P2, P3 at forecast peak
    X6->>X6: smooth per second, priority buckets
    X6->>PV: steady release
    PV-->>X6: responses, any 429 with limiter type
    X6->>MON: counted tokens per min, 429s by limiter, P1 latency
    MON-->>GEN: sustained throughput vs forecast peak
```

**Figure 65.2 Token load test.** The test must use the provider's real limiter, not a local stub, because enforcement windows matter.

### 65.4.5 Runbook: Rate-Limit Errors During a Surge

1. Read the limiter type and scope from the error details.
2. If workspace scope: check for an unexpected workspace limit; escalate to the account owner.
3. If short-window bursts: confirm smoothing is active; reduce release granularity.
4. If organization limit: confirm priority buckets are protecting P1; route P3 to a smaller model or queue.
5. Confirm retries honor `retry-after` and the retry budget ([Chapter 67](067-retries-doubled-carrier-load.md)).

---

## 65.5 Verification

### 65.5.1 Reproducible Test

1. Run the surge load with batched arrivals against provider test capacity configured as in production.
2. Measure sustained counted tokens per minute, 429 errors by limiter, cache hit rate and P1 latency.
3. Add contention: inject extra P3 load beyond capacity and confirm P1 reservations hold.

### 65.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Sustained throughput at forecast peak | Token load test confirms 120 cases per minute, or the agreed peak, without throttling of P1 or P2 |
| P1 reservation under contention | P1 calls admitted within objective while P3 is throttled |
| Provider 429 errors | Below agreed rate; none caused by unknown limits |
| Limit inventory | Every provider-side limit documented with owner |

### 65.5.3 Sign-Off Evidence

- Token load test report, including cache hit rate.
- Limit inventory.
- Capacity purchase decision with rationale.

### 65.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| 429 errors by limiter and scope | Any workspace-scope error; sustained organization-scope errors |
| Counted tokens per call vs. A6 and cached plan | Drift beyond 10% |
| Cache hit rate | Below plan |
| P1 bucket exhaustion | Any |


### 65.5.5 What the Test Does Not Prove

A passing token load test shows the platform reached forecast peak against the provider's limiter on the day of the test. It does not show that the provider will have the same capacity available during a real event, which may coincide with high demand from other customers on shared tiers. Reserved capacity reduces that risk for the work it covers; multi-provider routing reduces it further at the cost of evaluation and residency work. The test also does not cover prompt growth after the test, which is why counted tokens per call are monitored continuously.

---

## 65.6 Leadership Directive

> **Directive: token capacity is planned, purchased and reserved by priority to meet the forecast peak, and no hidden limit can cap the platform below plan.**
>
> **Owner:** Head of platform engineering, with procurement.
>
> **Deliver:** limit inventory, workspace fix and smoothing now; priority buckets, caching and capacity purchase decision within one quarter.
>
> **Evidence to bring to review:** token load test results, cache hit rate, 429 errors by limiter, and P1 admission under contention.
>
> **Escalate immediately if:** throughput is capped below plan by any limit; P1 calls are throttled; or a limit is changed without capacity review.

---

## References

Retrieved 2026-12-11.

1. Anthropic. "Rate limits," Claude Developer Platform documentation. <https://platform.claude.com/docs/en/api/rate-limits>
