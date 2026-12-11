# Chapter 61. Will the Platform Survive the Surge?

> **Context in brief.** [Chapter 60](060-forecast-outage-exceptions.md) produced a forecast: 120 exceptions per minute for 180 minutes, 20% of them P1 with a two-hour deadline. This chapter answers the question that follows: which resource in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) fails first, how large the backlogs become, and whether urgent cases still meet their deadlines. It sets out a capacity model across all execution-plane components, refines it with a simulation that respects the order of resources along the case path, and defines the load test that confirms or corrects both.

---

## 61.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

With the carrier outage forecast for the afternoon, the chief technology officer asked which part of the platform would fail first. Each team answered for its own component. The gateway team said the token limit would be "fine, we have five million a minute." The runtime team said worker slots were at 20% utilization on a normal day. The operations lead said reviewers "always cope." Nobody had multiplied the forecast by per-case demand for each resource, and nobody knew that the resources interact: a bottleneck early in the case path limits what reaches later stages, so the backlog appears somewhere other than where a simple calculation predicts.

| Item | Detail |
| :--- | :--- |
| Symptom | No one can say which resource fails first under the forecast surge. |
| Expected behavior | A capacity model names the bottleneck order, backlog sizes and deadline outcomes, and a load test confirms or corrects it. |
| Observed behavior | Per-team opinions about per-team components. |
| Business exposure | Surprise failures during the surge; P1 deadlines missed; wrong investments. |
| Urgency | High before a forecast event; medium otherwise. |
| Accountable decision-maker | Chief technology officer, with the head of platform engineering. |
| Recommended first action | Build the per-resource capacity table from assumptions A1–A12, then simulate the case path. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | All execution-plane components, especially X3, X6, X9, X10, with S2 quota. |

---

## 61.2 Diagnosis

### 61.2.1 Step One: Per-Resource Capacity

*Calculated expectation, illustrative, using assumptions A1–A12.* For each resource, divide its capacity by demand per case to get the maximum sustainable arrival rate, then compare with 120 per minute.

| Resource | Demand per case | Capacity | Max sustainable arrivals per minute | Utilization at 120 per minute |
| :--- | :--- | :--- | :--- | :--- |
| Human approval (X10) | 0.10 approvals × 3 min | 20 reviewers → 6.67 approvals per min | 66.7 | 1.80 |
| Alternate-carrier quota (S2 via X9) | 0.70 × 1.05 = 0.735 bookings | 60 per min | 81.6 | 1.47 |
| Input tokens (X6) | 7.7 × 6,000 = 46,200 | 5,000,000 per min | 108.2 | 1.11 |
| Output tokens (X6) | 7.7 × 400 = 3,080 | 400,000 per min | 129.9 | 0.92 |
| Worker slots (X3), no outage timeouts | 40 s | 400 slots | 600 | 0.20 |
| Worker slots (X3), A12 timeouts in slot | 40 + 90 = 130 s | 400 slots | 184.6 | 0.65 |

Read alone, this table says: approval fails first (utilization 1.80), then booking quota (1.47), then input tokens (1.11). The naive backlog for approval is (12 − 6.67) × 180 ≈ 960 cases.

### 61.2.2 Step Two: Why the Table Is Not the Answer

Resources sit in sequence along the case path. A case is analyzed by the agent (worker slots and tokens), then, if needed, approved, then, if needed, rebooked. An upstream bottleneck limits the flow reaching downstream resources. If input tokens cap agent processing at 108.2 cases per minute, approvals and bookings see 108.2 per minute, not 120. The backlog is split across stages, and its location matters: a case waiting for the agent has not been looked at, so a P1 among them cannot be identified unless triage happens before the token-heavy steps.

```mermaid
flowchart LR
    A["Arrivals<br/>120 per min"] --> Q1[("Agent queue")]
    Q1 --> AG["Agent processing<br/>X3 slots, X6 tokens<br/>cap 108.2 per min"]
    AG -->|"10%"| Q2[("Approval queue")]
    Q2 --> AP["X10 approval<br/>cap 6.67 per min"]
    AG -->|"90%"| R{"Needs rebooking?<br/>70%"}
    AP --> R
    R -->|Yes| Q3[("Booking queue")]
    Q3 --> BK["S2 booking via X9<br/>cap 57.1 cases per min"]
    R -->|No| DONE["Resolved"]
    BK --> DONE
```

**Figure 61.1 The case path as a sequence of capacity-limited stages.** Booking capacity is 60 attempts per minute ÷ 1.05 attempts per case = 57.1 cases per minute.

### 61.2.3 Competing Views of the Bottleneck

| Candidate | Argument for | Evidence that decides | Where to get it |
| :--- | :--- | :--- | :--- |
| **Approval (X10)** | Highest utilization | Simulated and measured approval queue | Simulation; load test with reviewer stand-ins |
| **Booking quota (S2)** | Largest backlog by count | Booking queue in simulation and test | Simulation; quota stub |
| **Input tokens (X6)** | First on path; throttles everything after | Token throttling events at X6 | Load test ([Chapter 65](065-token-rate-limit-twenty-percent.md)) |
| **Worker slots (X3)** | Sensitive to timeouts | Slot occupancy by blocked calls | Load test with injected latency ([Chapter 62](062-workers-idle-cases-not-moving.md)) |

---

## 61.3 Prescriptive Solution

### 61.3.1 The Capacity Model

The capacity model has three layers, each checking the one before.

1. **Per-resource table** (61.2.1): fast, transparent, ignores interactions.
2. **Case-path simulation** (61.4.2): respects order and routing fractions; shows where backlogs form and how they drain.
3. **Load test** (61.4.4): runs synthetic arrivals from the [Chapter 60](060-forecast-outage-exceptions.md) model through a production-like environment and measures what the simulation predicts.

### 61.3.2 Simulated Results

*Simulated result, from the code in 61.4.2, a per-minute fluid model of the case path using assumptions A1–A12.*

| Minute of outage | Agent queue | Approval queue | Booking queue |
| :--- | :--- | :--- | :--- |
| 60 | 706 | 249 | 942 |
| 120 | 1,413 | 499 | 1,885 |
| 180 (end of outage) | 2,119 | 748 | 2,827 |

| Queue | Empties at minute (from outage start) | Time after outage ends |
| :--- | :--- | :--- |
| Agent | 203 | 23 minutes |
| Booking | 273 | 93 minutes |
| Approval | 356 | 176 minutes |

Three differences from the per-resource table:

- **The approval backlog is smaller than the naive 960.** Token throttling upstream limits approval demand to 10.8 per minute rather than 12, so the backlog grows at about 4.15 per minute and reaches 748.
- **The booking queue is the largest backlog by count.** Booking demand is about 72.8 cases per minute (direct and after approval) against 57.1, growing at about 15.7 per minute.
- **A queue appears in front of the agent.** About 2,100 cases wait without having been analyzed. They clear quickly after the outage, but during it they hide priority, because priority is assigned during analysis.

The approval queue still takes longest to drain: 176 minutes after the outage, matching the blueprint's calculated expectation.

### 61.3.3 What This Means for P1 Deadlines

*Calculated expectation, illustrative, from the simulated queue sizes at minute 180, assuming first-in-first-out ordering at every queue.* A P1 case arriving at minute 180 waits about 2,119 ÷ 108.2 ≈ 20 minutes for the agent; if it needs approval, about 748 ÷ 6.67 ≈ 112 minutes; if it needs rebooking, about 2,827 ÷ 57.1 ≈ 49 minutes. A P1 case that needs both waits about 181 minutes, beyond its two-hour deadline.

Under strict priority ordering at every queue, P1 demand is 24 per minute at the agent (capacity 108.2), 2.4 per minute at approval (6.67) and about 17.6 booking attempts per minute (60). Every stage can serve P1 alone with room to spare, so P1 cases meet their deadline in this model. Two design requirements follow: priority must be known before the agent queue (a cheap triage step at X1, [Chapter 68](068-accept-everything-or-shed-load.md)), and every queue must order by deadline (Chapters [68](068-accept-everything-or-shed-load.md), [69](069-alternate-carrier-sixty-per-minute.md) and [72](072-approval-queue-eight-hundred.md)).

```mermaid
flowchart TD
    S["Surge: 120 per min"] --> T["X1 triage assigns priority<br/>before token-heavy steps"]
    T --> P1["P1: 24 per min"]
    T --> P23["P2 and P3: 96 per min"]
    P1 --> F["Served first at agent,<br/>approval and booking"]
    P23 --> W["Absorb backlogs<br/>within 24 h and 72 h deadlines"]
    F --> OK["P1 within 2 h<br/>(model)"]
```

**Figure 61.2 Priority ordering moves the backlog onto cases whose deadlines can absorb it.**

### 61.3.4 The Hidden Risk: Timeouts as Capacity

*Simulated result, from the code in 61.4.2 with A12 timeout changed to 60 seconds.* Slot capacity falls from 184.6 to 109.1 cases per minute, almost exactly the token cap of 108.2. The simulated queues do not change, because tokens still bind first. The margin, however, disappears: any additional per-case slot time (a slower tool, one more retry) makes worker slots the bottleneck. A configuration change that looks like a resilience improvement is a capacity decision (Chapters [62](062-workers-idle-cases-not-moving.md) and [67](067-retries-doubled-carrier-load.md)).

### 61.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Fluid model vs. stochastic simulation | Fluid model ignores variability; peaks larger in reality | Add [Chapter 60](060-forecast-outage-exceptions.md) arrival process for percentiles |
| Fixed routing fractions | Real fractions vary by case | Measure fractions in F5; update model |
| Load test cost | Environment and synthetic data | Run before forecast events and quarterly |
| Stubbed externals in test | Real S2 quota behavior unknown | Quota stub configured from contract; confirm with provider |

### 61.3.6 Residual Risk

- The model covers the resources listed. Others (case database writes, [Chapter 71](071-case-database-bottleneck.md); regional capacity, [Chapter 73](073-failover-region-no-capacity.md)) need their own rows.
- Human reviewer throughput may differ from three minutes under surge stress; [Chapter 72](072-approval-queue-eight-hundred.md) measures it.
- External dependency behavior under load cannot be fully tested without the provider.

### 61.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Token limit raised ([Chapter 65](065-token-rate-limit-twenty-percent.md)) | Approval and booking become the visible bottlenecks; their backlogs grow. |
| Approval rules changed to 5% of cases | Approval utilization falls below 1 at 120 per minute; booking dominates. |
| Second booking carrier | Booking capacity rises; recompute. |

### 61.3.8 The Decision Leadership Must Make

1. **Approve the capacity model and the load test** as the basis for surge readiness.
2. **Fund priority triage at X1** before token-heavy steps, and deadline ordering at every queue.
3. **Decide which bottleneck to relieve first.** Relieving tokens without relieving approval and booking moves the backlog downstream, where it is slower to drain.

---

## 61.4 Engineering Execution

### 61.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Per-resource table from A1–A12 and measured fractions | Platform analyst |
| 2 | Case-path simulation | Platform analyst |
| 3 | Load test environment, synthetic arrivals, stubs | Platform team; QA |
| 4 | Load test run and comparison | Platform team |
| 5 | Deviations explained and model corrected | Platform analyst; component owners |
| 6 | Readiness report to leadership | Head of platform engineering |

### 61.4.2 Case-Path Simulation Code

```python
"""Fluid (per-minute) capacity simulation of the case path during the surge.

Stages in case-path order: agent processing (X3 slots, X6 tokens) -> approval (X10) -> booking (S2 quota).
Assumptions A1-A12; all outputs are simulated results of this model, not measurements.
"""

A1, A2, A3 = 12.0, 180, 120.0
CALLS = 7 * 1.1                       # A5
TOK_IN, TOK_OUT = 6000, 400           # A6
LIM_IN, LIM_OUT = 5_000_000, 400_000  # A7
REBOOK, ATTEMPTS, QUOTA = 0.70, 1.05, 60.0   # A8, A9
APPROVAL, REVIEW_MIN, REVIEWERS = 0.10, 3.0, 20  # A10
SLOTS, SLOT_S = 400, 40.0             # A11
TIMEOUT_S, TRIES = 30.0, 3            # A12


def capacities(timeout_s=TIMEOUT_S):
    token_cap = min(LIM_IN / (CALLS * TOK_IN), LIM_OUT / (CALLS * TOK_OUT))
    slot_cap = SLOTS * 60 / (SLOT_S + timeout_s * TRIES)
    return {
        "agent": min(token_cap, slot_cap),
        "token_cap": token_cap,
        "slot_cap": slot_cap,
        "approval": REVIEWERS / REVIEW_MIN,      # approvals per minute
        "booking": QUOTA / ATTEMPTS,             # rebooked cases per minute
    }


def run(timeout_s=TIMEOUT_S, horizon=900):
    cap = capacities(timeout_s)
    q = {"agent": 0.0, "approval": 0.0, "booking": 0.0}
    log = []
    for t in range(horizon):
        arrivals = A3 if t < A2 else A1
        # after outage, carrier timeouts stop holding slots
        agent_cap = cap["agent"] if t < A2 else min(cap["token_cap"], SLOTS * 60 / SLOT_S)
        q["agent"] += arrivals
        done_agent = min(q["agent"], agent_cap)
        q["agent"] -= done_agent
        q["approval"] += APPROVAL * done_agent
        to_booking_direct = (1 - APPROVAL) * done_agent * REBOOK
        done_appr = min(q["approval"], cap["approval"])
        q["approval"] -= done_appr
        q["booking"] += to_booking_direct + done_appr * REBOOK
        done_book = min(q["booking"], cap["booking"])
        q["booking"] -= done_book
        log.append((t + 1, dict(q)))
    return cap, log


if __name__ == "__main__":
    for to in (30.0, 60.0):
        cap, log = run(to)
        end = log[A2 - 1][1]
        empty = {s: next((t for t, q in log if t > A2 and q[s] < 1), None) for s in end}
        print(f"timeout {to:.0f}s", {k: round(v, 1) for k, v in cap.items()})
        print("  queues at minute 180:", {k: round(v) for k, v in end.items()})
        print("  minute each queue empties:", empty)
```

The model treats the approval and booking requirements as independent and applies the rebooking fraction after approval. Running it produces the simulated results in 61.3.2 and 61.3.4.

### 61.4.3 Model Inputs Register

```yaml
capacity_model:
  version: 2026.12.1
  workload: ch60-forecast-2026-12-10
  assumptions: [A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12]
  measured_fractions:
    approval_rate: {value: 0.10, source: f5, window_days: 90}
    rebook_rate: {value: 0.70, source: f5, window_days: 90}
  stage_order: [x1_triage, agent, approval, booking]
  outputs:
    first_binding_resource: input_tokens
    largest_backlog_end_of_outage: booking
    slowest_drain: approval
  load_test_ref: lt-2026-12-…
```

### 61.4.4 Load Test Design

| Element | Design |
| :--- | :--- |
| Arrivals | Generated from the [Chapter 60](060-forecast-outage-exceptions.md) model, including its arrival process |
| Agents | Production bundles in a production-like environment |
| X6 | Real gateway with token limits configured as A7, against provider test capacity or a calibrated stub |
| S2 booking | Stub enforcing 60 requests per minute with realistic latency and rejection codes |
| Primary carrier | Stub that times out after 30 seconds, as A12 |
| X10 approvals | Automated reviewer stand-ins with three-minute mean handling time, 20 concurrent |
| Measures | Queue depth per stage per minute, throughput per stage, P1 time-to-resolution, throttling and quota rejections |
| Comparison | Measured vs. simulated per stage; deviations above 15% investigated |

```mermaid
sequenceDiagram
    autonumber
    participant GEN as Arrival generator (Ch 60 model)
    participant X1 as X1 Ingress
    participant PL as Platform under test
    participant ST as Stubs S2, carrier, reviewers
    participant MON as F5 metrics
    GEN->>X1: synthetic cases at forecast rate
    X1->>PL: admitted cases
    PL->>ST: bookings, status calls, approvals
    ST-->>PL: quota-limited and delayed responses
    PL->>MON: queue depth, throughput, deadlines per minute
    MON-->>GEN: compare with simulation
```

**Figure 61.3 Load test loop.** The test is judged by agreement with the simulation, and every disagreement is explained.

### 61.4.5 Runbook: Surge Readiness Review

1. Two days before a forecast event: update the [Chapter 60](060-forecast-outage-exceptions.md) forecast and rerun the simulation.
2. Confirm the first binding resource and its expected backlog.
3. Confirm priority triage and deadline ordering are enabled in X1, X10 and X9.
4. Confirm reviewer staffing against [Chapter 72](072-approval-queue-eight-hundred.md)'s model.
5. Confirm token reservations by priority ([Chapter 65](065-token-rate-limit-twenty-percent.md)) and booking allocation ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)).
6. Publish expected backlogs and drain times to operations and customer communication teams.

---

## 61.5 Verification

### 61.5.1 Reproducible Test

1. Run the simulation with the current model inputs.
2. Run the load test with the same inputs.
3. Compare bottleneck order, queue depth per stage at minutes 60, 120 and 180, drain times and P1 deadline attainment.

### 61.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Bottleneck order | Calculated order confirmed or corrected by simulation and load test; corrections explained |
| Queue depth per stage | Measured within 15% of simulated, or deviation explained and model updated |
| P1 resolved within deadline under priority ordering | Meets objective in the load test |
| Readiness report | Published before each forecast event |

### 61.5.3 Sign-Off Evidence

- Simulation outputs and code version.
- Load test report with per-stage comparison.
- List of deviations and model corrections.

### 61.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Live queue depth per stage vs. simulation during an event | Divergence beyond 15% for 15 minutes |
| Routing fractions (approval, rebook) drift | Beyond 3 percentage points |
| Capacity inputs changed (limits, staffing, timeouts) | Model rerun required |

### 61.5.5 What Agreement Does Not Prove

Agreement between simulation and load test shows that the model describes the platform for the inputs tested. It does not show that inputs will hold during a real event: reviewer behavior under stress, provider limits that differ from contract, and arrival shapes beyond the forecast. The live comparison during each real event, and the refit afterwards, close that gap over time.

---

## 61.6 Leadership Directive

> **Directive: surge readiness is decided from a capacity model that follows the case path, confirmed by a load test, not from component owners' opinions.**
>
> **Owner:** Chief technology officer, with the head of platform engineering.
>
> **Deliver:** per-resource table and case-path simulation within one month; load test and readiness review process within one quarter.
>
> **Evidence to bring to review:** bottleneck order, backlog and drain forecasts, P1 deadline attainment in test, and deviations explained.
>
> **Escalate immediately if:** the load test contradicts the model without explanation; P1 deadlines fail under priority ordering; or capacity inputs change without a model rerun.
