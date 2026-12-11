# Chapter 60. A Carrier Outage Is Forecast. How Many Exceptions Will We Face?

> **Context in brief.** Part VIII follows one quantified scenario through the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)): the primary carrier becomes unavailable for three hours, and delayed-delivery exceptions surge. This chapter builds the first piece, a workload model that turns "average daily volume" into arrivals per minute by priority and tenant, with their variability. The **X1 Event Ingress** component receives the arrivals; the **F5 Telemetry and Trace Store** supplies the history the model is validated against. Every later chapter in Part VIII takes its demand from this model.

---

## 60.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

On a Thursday morning the primary carrier announced planned maintenance on its tracking and booking systems for an afternoon window, with a warning that the window could extend. The head of operations asked the platform team a direct question: how many delivery exceptions should we expect, and can we handle them? The answer available was "we usually see about 17,000 exceptions a day." That number was correct, and useless. It said nothing about how many would arrive in the worst minute, how many would be urgent, which tenants would be hit, or whether arrivals would come smoothly or in bursts when the carrier's feed resumed.

| Item | Detail |
| :--- | :--- |
| Symptom | Leadership needs an exception forecast and has only an average daily volume. |
| Expected behavior | A workload model forecasts arrivals per minute by priority and tenant, with variability, under named assumptions. |
| Observed behavior | A single daily average; no per-minute shape, mix or variance. |
| Business exposure | Capacity planned for averages fails at peaks; urgent cases are not distinguished; staffing decisions made blind. |
| Urgency | Medium in calm periods; high when an event is forecast. |
| Accountable decision-maker | Head of platform engineering, with the head of customer operations. |
| Recommended first action | Fund a workload model built from F5 history, and publish its surge forecast with assumptions A1–A4. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X1 Event Ingress; F5 Telemetry and Trace Store; K1 Case Contract (priority and deadline fields). |

---

## 60.2 Diagnosis

### 60.2.1 Why a Daily Average Fails

*Calculated expectation, illustrative, using assumption A1.* A baseline of 12 arrivals per minute (A1) is 17,280 per day, the figure leadership heard. Capacity sized to that average fails in three ways.

| What the average hides | Why it matters |
| :--- | :--- |
| **Time shape** | An outage concentrates arrivals: the platform's problem is the worst minutes, not the day. |
| **Mix** | A P1 case with a two-hour deadline (A4) needs different handling than a P3 case with 72 hours. |
| **Tenant distribution** | Capacity reservations and fairness ([Chapter 70](070-one-tenant-starved-everyone.md)) are per tenant. |
| **Variability** | Even at a steady average, some minutes see far more arrivals; bursts from batched feeds are larger still. |

### 60.2.2 Competing Explanations for Past Forecast Misses

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Averages, not distributions** | Peaks underestimated. | Ratio of peak-minute to mean in history. | F5 arrival counts by minute. |
| **Mix assumed constant** | Surges skew to urgent cases. | Priority mix in past surges vs. baseline. | K1 priority on historical cases. |
| **Batch delivery ignored** | Feed batches create spikes. | Arrival timestamps clustered at feed intervals. | X1 ingress logs; S9 feed timing. |
| **Tenant concentration ignored** | One tenant dominates a surge. | Tenant share in past surges. | F5. |
| **Duplicates counted** | Same parcel event creates multiple cases. | Deduplication rate. | X1 ([Chapter 39](039-webhook-twice-two-messages.md)). |

### 60.2.3 Evidence Query

```sql
-- Arrival distribution per minute, by priority and tenant, for baseline and past surge windows
SELECT date_trunc('minute', c.created_at) AS minute,
       c.tenant_id, c.priority,
       count(*) AS arrivals
FROM k1_cases c
WHERE c.created_at >= now() - interval '180 days'
  AND c.case_type IN ('delivery_delay', 'delivery_exception')
GROUP BY 1, 2, 3;
```

From this table, the team computes per-minute mean, variance, peak-to-mean ratio and inter-arrival clustering for baseline periods and for each past carrier incident.

---

## 60.3 Prescriptive Solution

### 60.3.1 The Workload Model

The model has four parts.

**1. Arrival rate over time.** A rate function λ(t): baseline A1, rising to A3 during the outage (A2 duration), returning to baseline. Past incidents supply the shape of ramps; this chapter uses a step for clarity.

**2. Arrival process.** How individual arrivals scatter around the rate: Poisson if events are independent, overdispersed if they cluster, batched if the S9 feed delivers events on an interval.

**3. Case mix.** Priority (A4: 20% P1 with a 2-hour deadline, 60% P2 at 24 hours, 20% P3 at 72 hours) and case type, which determine downstream demand per case ([Chapter 61](061-will-platform-survive-surge.md)).

**4. Tenant split.** Shares by tenant, needed for reservations and fairness.

### 60.3.2 The Surge Forecast

*Calculated expectation, illustrative, using assumptions A1–A4, with an additional assumption of tenant shares 50% / 30% / 15% / 5%.*

| Quantity | Value |
| :--- | :--- |
| Baseline arrivals (A1) | 12 per minute |
| Outage duration (A2) | 180 minutes |
| Mean arrivals during outage (A3) | 120 per minute |
| Total arrivals during outage | 21,600 |
| Of which above baseline | 19,440 |
| P1 / P2 / P3 during outage (A4) | 4,320 / 12,960 / 4,320 |
| P1 arrivals per minute | 24 |

| Tenant (illustrative share) | Arrivals per minute in outage | Arrivals in outage |
| :--- | :--- | :--- |
| Tenant A (50%) | 60 | 10,800 |
| Tenant B (30%) | 36 | 6,480 |
| Tenant C (15%) | 18 | 3,240 |
| Tenant D (5%) | 6 | 1,080 |

```mermaid
flowchart LR
    H["F5 history<br/>arrivals by minute,<br/>priority, tenant"] --> FIT["Fit: rate shape,<br/>dispersion, batching,<br/>mix, tenant shares"]
    EV["Event forecast<br/>outage window A2,<br/>intensity A3"] --> M["Workload model"]
    FIT --> M
    M --> F["Forecast:<br/>arrivals per minute<br/>by priority and tenant,<br/>with percentiles"]
    F --> C61["Chapter 61<br/>capacity model"]
    F --> OPS["Operations<br/>staffing (Chapter 72)"]
    F --> TEN["Tenant reservations<br/>(Chapter 70)"]
```

**Figure 60.1 Where the workload model sits.** History calibrates the model; the event forecast drives it; capacity, staffing and fairness decisions consume it.

### 60.3.3 Variability: The Worst Minute Is Not the Average Minute

The mean is 120 per minute, but X1 admission ([Chapter 68](068-accept-everything-or-shed-load.md)), worker pools ([Chapter 62](062-workers-idle-cases-not-moving.md)) and gateway rate limits ([Chapter 65](065-token-rate-limit-twenty-percent.md)) react to individual minutes and seconds. The model therefore forecasts percentiles, not only means.

*Simulated result, from the code in 60.4.2, 200 runs (seeds 0–199) of the 180-minute outage window.*

| Arrival process | Median of the busiest minute across runs |
| :--- | :--- |
| Poisson at 120 per minute | 150 |
| Overdispersed (negative binomial, shape 20) at mean 120 | 211 |
| Poisson, delivered in 5-minute feed batches | 651.5 (arriving in one minute) |

For a single minute of a Poisson process at 120 per minute, the 99th percentile is about 146 arrivals (simulated, 100,000 draws). Over 180 minutes, the busiest minute is typically around 150. If arrivals cluster (which past incidents will show or rule out), the busiest minute rises to around 210. If the S9 carrier feed delivers events in five-minute batches, X1 sees roughly 600 cases in a single minute and none in the next four: the same average, a very different load. These three rows are the reason the model must be fitted to history rather than assumed.

```mermaid
flowchart TD
    Q{"How do carrier events<br/>arrive in history?"} -->|"Independent, steady"| P["Poisson<br/>busiest minute ~1.25 × mean"]
    Q -->|"Clustered"| N["Overdispersed<br/>busiest minute ~1.75 × mean"]
    Q -->|"Feed batches"| B["Batched<br/>spike = interval × mean"]
    P --> D["Size X1 buffer and<br/>admission for this peak"]
    N --> D
    B --> S["Smooth at X1:<br/>queue batch, release at rate"]
    S --> D
```

**Figure 60.2 The arrival process determines the peak the platform must absorb.** Ratios are from the simulated results above.

### 60.3.4 Validating the Model

The model is accepted when it reproduces history. For baseline periods and for each past carrier incident, the team compares the model's distribution of per-minute arrivals with the observed distribution, using the same rate and process fitted from other periods.

| Check | Tolerance (to agree) |
| :--- | :--- |
| Mean arrivals per minute | Within 5% |
| 95th and 99th percentile minute | Within 10% |
| Priority mix | Within 3 percentage points per priority |
| Tenant shares | Within 3 percentage points per tenant |
| Peak-to-mean ratio | Within 15% |

When history has no comparable incident, the forecast states that its surge shape is an assumption, not a fit, and the capacity plan carries more margin.

### 60.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Simple step rate vs. fitted ramps | Step overstates early load, understates tails | Use fitted ramps once history supports them |
| Poisson vs. fitted dispersion | Poisson underestimates peaks if events cluster | Fit dispersion; default to overdispersed when unknown |
| One model for all event types | Different events have different shapes | Parameter sets per event type (carrier outage, weather, warehouse) |
| Model maintenance | Analyst time | Refit quarterly and after each incident |

### 60.3.6 Residual Risk

- A new kind of event has no history; the forecast is assumption-led.
- Intensity (A3) is the least certain input; it depends on how many parcels are in transit with the affected carrier, which the S1 order system can estimate at forecast time.
- Customer-initiated contacts (chat, email) may surge separately from carrier events; the model should include them as a second arrival stream.

### 60.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| S1 can count parcels in transit per carrier | Derive A3 from in-transit volume instead of assuming it. |
| History shows strong time-of-day effects | Add time-of-day multipliers to λ(t). |
| Feed batching can be changed | Ask for streaming delivery; otherwise smooth at X1. |

### 60.3.8 Scenario Range Around Intensity

Intensity (A3) drives everything downstream, and it is the least certain input. The forecast therefore publishes a range, not a point.

*Calculated expectation, illustrative, using assumptions A2, A4 and A10, with A3 varied.*

| Scenario | Arrivals per minute | Outage arrivals | P1 per minute | Approvals needed per minute (10%) |
| :--- | :--- | :--- | :--- | :--- |
| Lower | 90 | 16,200 | 18 | 9 |
| Central (A3) | 120 | 21,600 | 24 | 12 |
| Upper | 150 | 27,000 | 30 | 15 |

Even the lower scenario needs more approvals per minute than A10 reviewers can provide (6.67), so the approval queue grows in every scenario ([Chapter 72](072-approval-queue-eight-hundred.md)). That is the kind of conclusion that holds across the range and can be acted on before the event, regardless of which scenario materializes.

### 60.3.9 The Decision Leadership Must Make

1. **Fund the workload model** as a maintained platform asset, not a one-off spreadsheet.
2. **Require forecasts to state assumptions** (A1–A4 and any extras) and percentiles, not only averages.
3. **Use the forecast as the input** to capacity, staffing and tenant reservation decisions in Chapters [61](061-will-platform-survive-surge.md), [70](070-one-tenant-starved-everyone.md) and [72](072-approval-queue-eight-hundred.md).

---

## 60.4 Engineering Execution

### 60.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Arrival history extract from F5 and K1 | Data engineering |
| 2 | Fit rate shapes, dispersion, batching, mix, tenant shares | Platform analyst |
| 3 | Model code with parameters per event type | Platform analyst |
| 4 | Validation against history | Platform analyst; operations reviewer |
| 5 | Forecast publication template | Platform team |
| 6 | In-transit volume estimate from S1 | Order system owner |

### 60.4.2 Model Code

```python
"""Workload model for the carrier-outage surge (assumptions A1-A4, plus labeled extras)."""
import numpy as np

A1_BASE = 12.0          # arrivals per minute, baseline
A2_OUTAGE_MIN = 180     # minutes
A3_SURGE = 120.0        # arrivals per minute during outage (mean)
A4_MIX = {"P1": 0.20, "P2": 0.60, "P3": 0.20}
TENANT_SHARE = {"tenant-a": 0.50, "tenant-b": 0.30, "tenant-c": 0.15, "tenant-d": 0.05}  # extra assumption
BATCH_MIN = 5           # extra assumption: S9 delivers events in 5-minute batches


def rate(minute, pre=60, post=120):
    """Arrival rate per minute: baseline, then outage at A3, then baseline."""
    if pre <= minute < pre + A2_OUTAGE_MIN:
        return A3_SURGE
    return A1_BASE


def simulate(seed, pre=60, post=120, batched=False, dispersion=None):
    rng = np.random.default_rng(seed)
    total = pre + A2_OUTAGE_MIN + post
    lam = np.array([rate(m, pre, post) for m in range(total)])
    if dispersion:  # negative binomial with shape k: variance = mean + mean^2/k
        k = dispersion
        counts = rng.negative_binomial(k, k / (k + lam))
    else:
        counts = rng.poisson(lam)
    if batched:
        b = counts.reshape(-1, BATCH_MIN).sum(axis=1)
        counts = np.zeros_like(counts)
        counts[::BATCH_MIN] = b
    return lam, counts


if __name__ == "__main__":
    pre, post = 60, 120
    peaks_p, peaks_nb, peaks_b = [], [], []
    for seed in range(200):
        _, cp = simulate(seed, pre, post)
        _, cn = simulate(seed, pre, post, dispersion=20)
        _, cb = simulate(seed, pre, post, batched=True)
        peaks_p.append(cp[pre:pre + A2_OUTAGE_MIN].max())
        peaks_nb.append(cn[pre:pre + A2_OUTAGE_MIN].max())
        peaks_b.append(cb[pre:pre + A2_OUTAGE_MIN].max())
    print("median max minute poisson", np.median(peaks_p))
    print("median max minute negbin k=20", np.median(peaks_nb))
    print("median max minute batched 5", np.median(peaks_b))
```

The negative binomial shape of 20 is an illustrative choice; the fitted value comes from history. Running this code produces the simulated results in 60.3.3.

### 60.4.3 Forecast Publication

```yaml
forecast:
  event: primary-carrier-maintenance
  issued: 2026-12-10T09:00
  window: {start: "13:00", duration_min: 180, extension_risk: "possible"}
  assumptions:
    A1_baseline_per_min: 12
    A2_outage_min: 180
    A3_outage_per_min: 120
    A4_priority_mix: {P1: 0.20, P2: 0.60, P3: 0.20}
    tenant_shares: {tenant-a: 0.50, tenant-b: 0.30, tenant-c: 0.15, tenant-d: 0.05}
    arrival_process: poisson   # replace with fitted process
    feed_batching_min: 0       # 5 if S9 batches
  outputs:
    outage_arrivals_total: 21600
    p1_per_min: 24
    busiest_minute_median: 150
  validation_ref: f4:workload-model-validation-2026-q4
  consumers: [ch61-capacity-model, ch70-tenant-reservations, ch72-staffing]
```

The time stamps and validation reference are illustrative.

### 60.4.4 Runbook: Forecast on Short Notice

1. Confirm the event window and extension risk with the carrier relationship owner.
2. Ask S1 for the count of parcels in transit with the affected carrier; derive A3 if possible.
3. Run the model with the fitted process for carrier outages; publish the forecast with assumptions.
4. Hand the forecast to the capacity model ([Chapter 61](061-will-platform-survive-surge.md)) and to operations for staffing.
5. During the event, compare actual arrivals per minute with the forecast every 15 minutes and republish if they diverge by more than the agreed tolerance.
6. After the event, add its arrivals to the history and refit.

---

## 60.5 Verification

### 60.5.1 Reproducible Test

1. Hold out one past carrier incident; fit the model on other history; forecast the held-out incident from its announced window and the in-transit count at the time.
2. Compare per-minute distribution, mix and tenant shares with actual arrivals.
3. Repeat for baseline weeks.

### 60.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Model reproduces historical arrival distributions | Within the tolerances in 60.3.4 |
| Surge forecast documented with assumptions | A1–A4 and every extra assumption stated |
| Percentile forecasts published | Mean, 95th, 99th percentile minute, busiest minute |
| Forecast available | Within the agreed time of an event notice (for example, one hour) |

### 60.5.3 Sign-Off Evidence

- Validation report against held-out history.
- Model code and parameters under version control.
- A published forecast for the scenario, consumed by [Chapter 61](061-will-platform-survive-surge.md).

### 60.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Actual vs. forecast arrivals during an event | Divergence beyond tolerance for 15 minutes |
| Model age since last refit | Beyond one quarter |
| Priority mix drift in baseline | Beyond 3 percentage points |

### 60.5.5 What a Validated Model Does Not Promise

A model that reproduces past incidents forecasts future incidents of the same kind. It does not forecast the intensity of an unprecedented event, and it does not say whether the platform will cope. The first limit is handled by stating intensity as an assumption and running scenarios around it (for example, A3 at 90, 120 and 150 per minute). The second is the subject of [Chapter 61](061-will-platform-survive-surge.md).

---

## 60.6 Leadership Directive

> **Directive: plan surge capacity from a validated workload model that forecasts arrivals per minute by priority and tenant, with variability and stated assumptions.**
>
> **Owner:** Head of platform engineering, with the head of customer operations.
>
> **Deliver:** history extract and model within one month; validation against past incidents and a forecast template within one quarter.
>
> **Evidence to bring to review:** validation results, the current surge forecast with assumptions, and actual-versus-forecast for the last event.
>
> **Escalate immediately if:** an event is announced and no forecast can be produced within the agreed time; or actual arrivals exceed the forecast's 99th percentile for a sustained period.
