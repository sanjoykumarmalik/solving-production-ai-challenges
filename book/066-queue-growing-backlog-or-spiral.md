# Chapter 66. The Queue Is Growing. Backlog or Death Spiral?

> **Context in brief.** During the carrier-outage surge, queues grow in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)): at **X1 Event Ingress**, in the **X2 Workflow Orchestrator**, and in front of human approval (X10) and carrier booking (X9). [Chapter 61](061-will-platform-survive-surge.md) predicted their sizes. A growing queue is expected in a surge; the question leaders need answered is whether it will drain when the surge ends, and when. This chapter adopts queue-health indicators and a drain-time prediction as decision tools, and shows how to recognize the feedback loops that turn a backlog into a death spiral.

---

## 66.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

Two and a half hours into the outage, the approval queue held over 600 cases and was growing by four to five per minute. The operations lead asked whether to call in more reviewers, start refusing new cases, or wait for the surge to end. The dashboard showed queue depth and nothing else. Nobody could say whether the queue would drain after the outage or keep growing. In fact, approvals were tied to remedy offers valid for 60 minutes (an additional assumption for this chapter, [Chapter 35](035-approval-after-offer-expired.md)). Once the oldest waiting approval passed 60 minutes, every approval a reviewer opened was for an expired offer: the reviewer's time was spent, the case was sent back to the agent to re-propose, and it rejoined the back of the queue. Reviewers were fully busy and producing nothing.

| Item | Detail |
| :--- | :--- |
| Symptom | Queue depth rises and no one knows whether it will drain. |
| Expected behavior | Queue-health indicators show whether useful work keeps pace and predict drain time; feedback loops are detected early. |
| Observed behavior | Depth only; useful throughput fell to zero while reviewers stayed busy. |
| Business exposure | A backlog that never drains; deadlines missed across priorities; reviewers exhausted. |
| Urgency | High during a surge. |
| Accountable decision-maker | Head of customer operations, with the head of platform engineering. |
| Recommended first action | Add useful-throughput, waste-share, oldest-age and drain-time indicators per queue. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X1 Event Ingress; X2 Workflow Orchestrator; X10; X9. |

---

## 66.2 Diagnosis

### 66.2.1 Backlog Versus Spiral

A backlog grows because arrivals exceed service, and shrinks when arrivals fall. A death spiral is a backlog in which the growth itself reduces the service rate, so that the queue keeps growing even after arrivals fall. The pattern is well described in the literature on cascading failures: "A cascading failure is a failure that grows over time as a result of positive feedback" [1].

| Property | Healthy backlog | Death spiral |
| :--- | :--- | :--- |
| Raw completion rate | Steady at capacity | Steady or rising |
| Useful completion rate | Steady at capacity | Falling, possibly to zero |
| Waste share (work that produces nothing) | Near zero | Rising |
| Re-entry rate (items returning to the queue) | Near zero | Rising |
| After arrivals fall | Queue shrinks | Queue keeps growing |

### 66.2.2 Feedback Loops in an Agent Platform

| Loop | Mechanism | Chapter |
| :--- | :--- | :--- |
| Expiry and rework | Items wait past validity; reviewing them is wasted; they re-enter | This chapter; [Chapter 35](035-approval-after-offer-expired.md) |
| Retries | Throttled or timed-out calls retry and add load | [Chapter 67](067-retries-doubled-carrier-load.md) |
| Customer re-contact | Waiting customers contact again; duplicates add arrivals | [Chapter 39](039-webhook-twice-two-messages.md) |
| Timeouts in slots | Slower dependencies hold slots longer, reducing capacity | [Chapter 62](062-workers-idle-cases-not-moving.md) |
| Stale context | Waiting cases need re-analysis when facts changed | [Chapter 34](034-acted-on-changed-order.md) |

Each loop turns time in queue into extra work. The longer the queue, the more extra work, the longer the queue.

### 66.2.3 Simulated Comparison

*Simulated result, from the code in 66.4.2. Approval arrivals follow [Chapter 61](061-will-platform-survive-surge.md)'s simulated flow (10.82 per minute during the 180-minute outage, about 11.6 per minute for the 22 minutes while the agent queue drains, then 1.2 per minute). Reviewer capacity 6.67 per minute (A10), first-in-first-out order.*

| Minute | Healthy (offer valid 240 min): queue | Healthy: useful per min | Spiral (offer valid 60 min): queue | Spiral: useful per min |
| :--- | :--- | :--- | :--- | :--- |
| 60 | 249 | 7 | 249 | 7 |
| 120 | 498 | 7 | 498 | 7 |
| 180 | 747 | 7 | 897 | 0 |
| 240 | 648 | 7 | 1,198 | 0 |
| 360 | 0 | 1 | 1,342 | 0 |
| 720 | 0 | 1 | 1,774 | 0 |

In the healthy case, the queue empties at minute 359, consistent within rounding with [Chapter 61](061-will-platform-survive-surge.md)'s 356. In the spiral case, waste begins at minute 158, when the oldest item passes 60 minutes; from then on, useful throughput is zero and the queue never drains, even after arrivals fall to 1.2 per minute. Queue depth alone looks similar in both cases until minute 158.

```mermaid
flowchart LR
    Q["Queue grows"] --> W["Wait time rises"]
    W --> E{"Wait > offer validity?"}
    E -->|No| OK["Reviewed, useful"]
    E -->|Yes| X["Reviewed, wasted<br/>offer expired"]
    X --> R["Re-proposed,<br/>rejoins queue"]
    R --> Q
    X --> U["Useful throughput falls"]
    U --> Q
```

**Figure 66.1 The expiry-and-rework loop.** Once waits exceed validity, every review adds to the queue instead of shrinking it.

### 66.2.4 Competing Explanations for a Growing Queue

| Candidate | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Arrivals above capacity** | Expected surge backlog. | Useful completion steady at capacity. | Queue metrics. |
| **Capacity fell** | Fewer reviewers, slower handling. | Completion rate dropped. | X10 staffing; handling time. |
| **Waste or rework loop** | Feedback. | Waste share and re-entry rising. | X10 outcomes; X2 re-entry. |
| **Duplicates** | Same case queued more than once. | Duplicate case keys. | X1 deduplication ([Chapter 39](039-webhook-twice-two-messages.md)). |

### 66.2.5 Evidence Query

```sql
-- Queue health per minute: arrivals, completions, useful completions, re-entries, oldest age
SELECT m.minute,
       m.arrivals, m.completions,
       m.completions - m.wasted AS useful,
       m.wasted, m.reentries,
       m.depth, m.oldest_age_min
FROM x10_queue_minutely m
WHERE m.queue = 'approval' AND m.minute BETWEEN :start AND :end
ORDER BY m.minute;
```

---

## 66.3 Prescriptive Solution

### 66.3.1 Immediate Containment

1. Check waste share now. If above a few percent, find the loop.
2. For the expiry loop: extend offer validity while an approval is pending, or refresh the offer automatically before review so that the reviewer never opens an expired item.
3. Reorder by deadline and validity ([Chapter 72](072-approval-queue-eight-hundred.md)), not first-in-first-out.

### 66.3.2 Durable Fix: Queue-Health Indicators

Every significant queue publishes five indicators each minute.

| Indicator | Definition | Healthy | Warning |
| :--- | :--- | :--- | :--- |
| Net flow | Arrivals minus useful completions | Negative after surge | Positive after surge |
| Useful completion rate | Completions that produced a usable outcome | Near capacity | Falling while busy |
| Waste share | Wasted completions ÷ all completions | Near zero | Above agreed threshold (for example, 5%) |
| Oldest item age vs. limits | Age compared with validity and deadlines | Below both | Approaching either |
| Predicted drain time | See 66.3.3 | Finite and within objective | Infinite or beyond objective |

These indicators answer the operations lead's question: whether the queue will drain, when, and if not, why.

### 66.3.3 Drain-Time Prediction

For a queue of depth *Q*, with expected arrivals λ(*t*) and useful capacity μ(*t*), drain time is the first time *T* at which cumulative useful capacity exceeds the queue plus cumulative arrivals. For constant rates after the surge, *T* = *Q* ÷ (μ − λ), defined only when μ > λ.

*Calculated expectation, illustrative, from the simulated healthy case.* At minute 180, the approval queue holds 747. For the next 22 minutes, arrivals of about 11.6 per minute exceed capacity of 6.67, adding about 108 for a total of about 855. Then arrivals fall to 1.2 per minute and the queue drains at about 5.47 per minute, taking about 156 minutes. Predicted empty: about minute 358. Simulated: minute 359.

The prediction is published with its inputs, and it is recomputed every few minutes with measured useful capacity, not nominal capacity. If useful capacity is falling, the prediction moves out, which is the earliest sign of a spiral.

```mermaid
flowchart TD
    M["Each minute: depth, arrivals,<br/>useful completions, waste, oldest age"] --> F["Forecast arrivals<br/>(Ch 60 model, live)"]
    M --> C["Measured useful capacity<br/>(trailing 15 min)"]
    F --> P["Predicted drain time"]
    C --> P
    P --> D{"Finite and within<br/>objective?"}
    D -->|Yes| H["Backlog: monitor"]
    D -->|"Finite, beyond objective"| A["Add capacity or<br/>shed low priority (Ch 68)"]
    D -->|"Infinite or worsening"| S["Spiral: find and<br/>break the loop now"]
```

**Figure 66.2 Drain-time prediction as a decision tool.**

### 66.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| More indicators | Dashboard complexity | Five per queue, same everywhere |
| Defining "useful" | Requires outcome data per completion | Outcome codes in X10 and X2 |
| Prediction error | False confidence | Publish inputs; compare prediction with actual after each event |
| Extending validity | Commitments held longer | Bound validity extension; refresh offers |

### 66.3.5 Residual Risk

- Loops not yet identified will show as falling useful capacity without a known cause; the indicators flag them, investigation explains them.
- Prediction depends on the arrival forecast; extended outages move it.
- Human capacity varies with fatigue; [Chapter 72](072-approval-queue-eight-hundred.md) covers reviewer throughput.

### 66.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Queue holds items with no validity or freshness limits | Waste indicator less critical; drain prediction still needed. |
| Deadline-ordered queue in place | Spiral via expiry less likely; check other loops. |
| Very short queues by design | Indicators still apply at the admission point ([Chapter 68](068-accept-everything-or-shed-load.md)). |

### 66.3.7 The Same Indicators for Other Surge Queues

The approval queue is the example, but each surge queue has its own definition of waste and its own loop to watch.

| Queue | Wasted completion means | Loop to watch | Simulated depth at minute 180 ([Chapter 61](061-will-platform-survive-surge.md)) |
| :--- | :--- | :--- | :--- |
| Agent (X1/X2 before analysis) | Analysis of a duplicate or already-resolved case | Customer re-contact creating duplicates | 2,119 |
| Approval (X10) | Review of an expired offer | Expiry and rework | 748 |
| Booking (X9 to S2) | Booking attempt rejected by quota or for stale data | Retries against quota ([Chapter 67](067-retries-doubled-carrier-load.md)) | 2,827 |
| Waiting workflows (X2) | Resumption that finds nothing changed | Polling ([Chapter 63](063-fifty-thousand-workflows-waiting.md)) | Up to 21,600 |

Using one definition per queue, agreed in advance, is what makes the indicators comparable across queues and across events.

### 66.3.8 The Decision Leadership Must Make

1. **Adopt the five indicators** for every queue that matters during a surge.
2. **Make decisions from drain-time prediction**: add capacity, shed low priority or break a loop.
3. **Ban first-in-first-out for queues of items that expire.**

---

## 66.4 Engineering Execution

### 66.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Outcome codes for useful vs. wasted completions | X10 and X2 owners |
| 2 | Minutely queue-health table per queue | Telemetry team |
| 3 | Drain-time predictor with live inputs | Platform analyst |
| 4 | Offer refresh before review ([Chapter 35](035-approval-after-offer-expired.md)) | Delay-agent team |
| 5 | Surge dashboard and alert rules | Operations; telemetry team |

### 66.4.2 Simulation Code

```python
"""Approval queue during and after the surge: healthy backlog vs. death spiral.

Arrivals to approval follow Chapter 61 (10.82 per min for 180 min while tokens bind,
about 11.6 per min for the next 22 min while the agent queue drains, then 1.2 per min).
Reviewer capacity 6.67 per min (A10). FIFO order.
Spiral mechanism (illustrative): an approval reviewed after its offer has expired is wasted;
the case is re-proposed and rejoins the back of the queue.
"""
from collections import deque


def arrivals(t):
    if t < 180:
        return 10.82
    if t < 202:
        return 11.6
    return 1.2


def run(validity_min, horizon=1200, cap=20 / 3):
    q = deque()            # arrival minute of each queued approval
    acc_in, acc_cap = 0.0, 0.0
    out = []
    for t in range(horizon):
        acc_in += arrivals(t)
        while acc_in >= 1:
            q.append(t)
            acc_in -= 1
        acc_cap += cap
        useful = wasted = 0
        while acc_cap >= 1 and q:
            acc_cap -= 1
            born = q.popleft()
            if t - born > validity_min:
                wasted += 1
                q.append(t)      # re-proposed, rejoins queue
            else:
                useful += 1
        if not q:
            acc_cap = min(acc_cap, 1)
        oldest = t - q[0] if q else 0
        out.append((t + 1, len(q), useful, wasted, oldest))
    return out


if __name__ == "__main__":
    for validity in (240, 60):
        out = run(validity)
        empty = next((r[0] for r in out if r[0] > 180 and r[1] == 0), None)
        first_waste = next((r[0] for r in out if r[3] > 0), None)
        print(validity, "empties at", empty, "first waste at", first_waste)
```

### 66.4.3 Drain Predictor

```python
"""Predict drain time from current depth, arrival forecast and measured useful capacity."""


def predict_drain(depth, arrival_forecast, useful_capacity, horizon_min=1440):
    q = depth
    for minute, lam in enumerate(arrival_forecast[:horizon_min], start=1):
        q = max(0.0, q + lam - useful_capacity)
        if q == 0.0:
            return minute
    return None   # does not drain within horizon: escalate
```

`useful_capacity` is the trailing 15-minute average of useful completions per minute while the queue was non-empty, not the nominal reviewer capacity.

### 66.4.4 Alert Rules

| Rule | Condition | Action |
| :--- | :--- | :--- |
| Waste rising | Waste share above 5% for 10 minutes | Page operations lead; investigate loop |
| Drain infinite | Predictor returns no drain within 24 hours | Page; consider shedding ([Chapter 68](068-accept-everything-or-shed-load.md)) |
| Oldest near limit | Oldest age above 80% of validity or deadline | Reorder; refresh offers |
| Re-entry rising | Re-entries above 2% of completions | Investigate rework source |

### 66.4.5 Runbook: Queue Growing During a Surge

1. Read the five indicators for the queue.
2. If useful completion is at capacity and waste near zero: backlog. Publish predicted drain; decide on capacity or shedding if beyond objective.
3. If useful completion is falling or waste rising: spiral. Identify the loop (expiry, retries, re-contact, stale context) from outcome codes.
4. Break the loop first (refresh offers, stop retries, deduplicate), then address capacity.
5. Recompute prediction every 15 minutes and publish.

---

## 66.5 Verification

### 66.5.1 Reproducible Test

1. In the surge load test ([Chapter 61](061-will-platform-survive-surge.md)), record the five indicators per queue each minute.
2. Compare predicted drain time at minutes 120, 180 and 240 with measured drain.
3. Inject the expiry loop (short validity, FIFO) in a test run and confirm the waste alert fires before useful throughput reaches zero.

### 66.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Predicted vs. measured drain time | Within tolerance (for example, 15%) in the load test |
| Unrecoverable growth alert | Fires in the injected-loop test before useful throughput falls below half of capacity |
| Indicators available | Five indicators per queue, each minute |

### 66.5.3 Sign-Off Evidence

- Load test comparison of predicted and measured drain.
- Injected-loop test with alert timing.
- Dashboard and alert configuration.

### 66.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Waste share per queue | Above threshold |
| Prediction error after each event | Reviewed in post-event review |
| Queues without indicators | Any queue added without them |

### 66.5.5 What the Indicators Do Not Do

Indicators tell leaders which situation they are in. They do not choose the response. Adding reviewers, shedding low-priority work, extending validity or pausing intake are decisions with costs, covered in Chapters [68](068-accept-everything-or-shed-load.md), [72](072-approval-queue-eight-hundred.md) and [74](074-surge-cost-four-times-forecast.md). The value of the indicators is that those decisions are made at minute 120 with a prediction in hand, not at minute 300 with a queue that has stopped draining.

---

## 66.6 Leadership Directive

> **Directive: every surge queue reports whether useful work keeps pace and when it will drain, and feedback loops are broken before capacity is added.**
>
> **Owner:** Head of customer operations, with the head of platform engineering.
>
> **Deliver:** outcome codes and five indicators per queue within one month; drain predictor, alerts and runbook within one quarter.
>
> **Evidence to bring to review:** predicted vs. measured drain in load tests and real events, and waste share history.
>
> **Escalate immediately if:** predicted drain becomes infinite; waste share rises above threshold; or a queue of expiring items is served first-in-first-out.

---

## References

Retrieved 2026-12-11.

1. Ulrich, M. "Addressing Cascading Failures," [Chapter 22](022-invalid-json-one-in-two-hundred.md) in Beyer, B., C. Jones, J. Petoff and N. R. Murphy (eds.), *Site Reliability Engineering: How Google Runs Production Systems*. O'Reilly, 2016. <https://sre.google/sre-book/addressing-cascading-failures/>
