# Chapter 80. Every Model Provider Is Degraded. Can We Keep Operating?

> **Context in brief.** [Chapter 24](024-primary-model-down-fallback.md) qualified a fallback model for when the primary fails. This chapter covers the case that fallback does not solve: every model route behind the **X6 Model Gateway and Router** of the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) is failing or throttled at once, through a shared dependency, a regional event, or simultaneous provider incidents. The question is whether the business can keep resolving its most urgent exceptions without a model. This chapter defines the no-model operating mode in three parts: rules, humans and deferral, coordinated by the **X2 Workflow Orchestrator**, and the game day that proves it.

---

## 80.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

During a broad provider incident, the primary model route returned errors and the qualified fallback route was throttled to a fraction of normal capacity, because many other customers failed over to it at the same moment. The gateway retried, the retries were throttled too, and cases accumulated in X2 with no progress. The rules engine that the platform had replaced ([Chapter 2](002-demo-agent-replace-workflow.md)) still existed but was no longer wired in. Reviewers were idle because the agents were producing no approvals. P1 cases, with a two-hour deadline, began to miss it after about two hours, and the platform had no switch to send them anywhere else.

| Item | Detail |
| :--- | :--- |
| Symptom | All model routes failing or throttled; cases stop progressing. |
| Expected behavior | The platform detects the condition, allocates scarce model capacity to P1, sends rule-resolvable cases to rules, P1 cases needing judgment to humans, and defers P2 and P3 within their deadlines. |
| Observed behavior | Retries against throttled routes; no rules path; idle reviewers; P1 missed deadlines. |
| Business exposure | Missed P1 commitments during a provider event outside the organization's control. |
| Urgency | Medium likelihood, high impact; the plan must exist before the event. |
| Accountable decision-maker | Chief technology officer with the head of operations. |
| Recommended first action | Define the no-model mode and measure what rules alone can resolve. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X6 Model Gateway and Router; X2 Workflow Orchestrator; X10 Human Review; F3; F2. |

---

## 80.2 Diagnosis

### 80.2.1 Degraded Is Usually Not Zero

"Every provider is down" is rare. "Every provider is degraded" is more common: errors on one route, throttling on another, latency on a third. The platform needs modes for partial capacity as well as for none.

| Mode | Model capacity | Platform behavior |
| :--- | :--- | :--- |
| Normal | Full | All priorities, normal routing |
| Constrained | Reduced (for example, fallback route only, throttled) | Model capacity reserved for P1; P2 and P3 deferred or rules-first |
| No-model | None usable | Rules for rule-resolvable cases; humans for P1 needing judgment; deferral for P2 and P3 |

### 80.2.2 What Constrained Capacity Supports

*Calculated expectation, illustrative, using assumptions A5 and A6 (7 calls × 1.1 retry factor × 6,000 input tokens = 46,200 input tokens per case), and an extra assumption that degraded routes provide 20% of the A7 input limit, that is 1,000,000 input tokens per minute.*

| Load | Cases per minute | Input tokens needed per minute | Fits in 1,000,000? |
| :--- | :--- | :--- | :--- |
| Baseline, all priorities (A1) | 12 | 554,400 | Yes |
| Surge, all priorities (A3) | 120 | 5,544,000 | No |
| Surge, P1 only (20% of A3) | 24 | 1,108,800 | No, short by about 10% |
| Capacity limit | 21.6 | 1,000,000 | — |

At baseline, constrained capacity is enough if retries do not consume it. At surge, even P1 alone slightly exceeds it, so rules must absorb some P1 work. The same 21.6 cases per minute appeared in [Chapter 65](065-token-rate-limit-twenty-percent.md) for a workspace limit of the same size.

### 80.2.3 What Humans Can Absorb

*Calculated expectation, illustrative, using assumption A10 (20 reviewers) and an extra assumption that a reviewer handles a full P1 case without the agent in 10 minutes. Computed with the Erlang C formula; code below.*

In no-model mode, the agents generate no approvals, so the 20 reviewers become case handlers. Whether they can keep P1 within its deadline depends on how many P1 cases rules can resolve first.

| Share of P1 resolved by rules | P1 to humans per minute (baseline) | Offered load | Probability a case waits | Probability it waits over 30 minutes |
| :--- | :--- | :--- | :--- | :--- |
| 50% | 1.20 | 12.0 of 20 | 0.024 | About 9 × 10⁻¹³ |
| 30% | 1.68 | 16.8 of 20 | 0.356 | About 2.4 × 10⁻⁵ |
| 0% | 2.40 | 24.0 of 20 | 1.0 (overloaded) | 1.0 |

```python
"""Erlang C: probability a P1 case waits, and waits beyond a bound, in no-model mode."""
import math


def erlang_c(arrival_per_min, service_min, servers):
    a = arrival_per_min * service_min          # offered load in Erlangs
    if a >= servers:
        return 1.0, a
    s = sum(a**k / math.factorial(k) for k in range(servers))
    top = a**servers / math.factorial(servers) * servers / (servers - a)
    return top / (s + top), a


def p_wait_beyond(arrival_per_min, service_min, servers, t_min):
    pw, a = erlang_c(arrival_per_min, service_min, servers)
    if a >= servers:
        return 1.0
    return pw * math.exp(-(servers - a) * t_min / service_min)


for share_rules in (0.5, 0.3, 0.0):
    lam = 2.4 * (1 - share_rules)              # P1 per minute to humans at baseline
    pw, a = erlang_c(lam, 10, 20)
    print(f"rules {share_rules:.0%}: to humans {lam:.2f}/min, load {a:.1f} Erl, "
          f"P(wait) {pw:.3f}, P(wait>30 min) {p_wait_beyond(lam, 10, 20, 30):.2e}")
```

Without any rules, 20 reviewers cannot keep up with baseline P1 alone: 2.4 cases per minute at 10 minutes each needs 24 reviewers. With rules resolving at least one sixth of P1, the load falls below 20, and with half, waits are negligible. The share rules can resolve is therefore the most important number in the no-model plan, and it must be measured, not assumed (80.4.4). The queueing model assumes random arrivals and exponential handling times; it is a planning estimate, not a prediction.

### 80.2.4 How Long Deferral Is Safe

*Calculated expectation, illustrative, using assumptions A1 and A4 and the blueprint sustainable rate of 108.2 cases per minute ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.11).*

At baseline, P2 and P3 arrive at 9.6 cases per minute. If they are deferred for T minutes, the backlog is 9.6 × T. When models return, spare capacity is 108.2 − 12 = 96.2 cases per minute, so the backlog drains in about 0.1 × T. Served oldest first, the longest wait is about T. P2's 24-hour deadline is therefore safe for any model outage shorter than about 24 hours less the drain and handling time. This book uses 20 hours as the planning limit. A surge on top of a model outage is a different matter, covered in 80.3.6.

### 80.2.5 Competing Causes of "No Progress"

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **All routes degraded** | Provider-side capacity loss | Error and throttle rates on every route | X6 route metrics |
| **Gateway fault** | Our gateway failing, providers fine | Direct provider health probes succeed | Synthetic probes bypassing X6 |
| **Retry storm consuming quota** | Our retries exhaust the degraded capacity | Retry share of calls | X6 metrics ([Chapter 67](067-retries-doubled-carrier-load.md)) |
| **Credentials or quota exhausted** | Account-level issue | Specific error codes | Provider responses |

### 80.2.6 Evidence Query

```sql
-- Route health per minute: are all routes degraded, or is it us?
SELECT date_trunc('minute', ts) AS minute, route,
       count(*) AS calls,
       avg(CASE WHEN status IN ('error','timeout') THEN 1.0 ELSE 0.0 END) AS error_rate,
       avg(CASE WHEN status = 'throttled' THEN 1.0 ELSE 0.0 END) AS throttle_rate,
       avg(CASE WHEN is_retry THEN 1.0 ELSE 0.0 END) AS retry_share
FROM x6_calls
WHERE ts BETWEEN :start AND :end
GROUP BY 1, 2
ORDER BY 1, 2;
```

---

## 80.3 Prescriptive Solution

### 80.3.1 Immediate Containment

1. Stop retries against throttled routes; apply the retry budget ([Chapter 67](067-retries-doubled-carrier-load.md)).
2. Reserve remaining model capacity for P1.
3. Route P1 cases to reviewers; defer P2 and P3 with deadlines tracked.

### 80.3.2 Durable Fix: Three Operating Modes

**1. The gateway declares the mode.** X6 computes route health continuously. When usable capacity falls below the level needed for current demand, it signals constrained mode; when no route is usable, no-model mode. Mode changes are published to X2 and recorded.

**2. Constrained mode reserves capacity by priority.** P1 calls take reserved capacity ([Chapter 65](065-token-rate-limit-twenty-percent.md)); P2 and P3 are deferred or routed to rules first.

**3. No-model mode has three paths.**

| Path | Cases | Mechanism |
| :--- | :--- | :--- |
| Rules | Cases matching deterministic patterns, for example a single-parcel delay with a standard remedy | A versioned rules engine evaluated against F2 policy; actions through X9 with the same authority limits |
| Humans | P1 cases rules cannot resolve | X10 presents the case with structured data assembled without a model |
| Deferral | P2 and P3 cases rules cannot resolve | X2 holds them with deadlines; released oldest-deadline-first on recovery |

**4. Rules are maintained, not abandoned.** The rules engine from before the agent platform ([Chapter 2](002-demo-agent-replace-workflow.md)) is kept current with policy and evaluated against the same F4 set, so it is usable when needed.

**5. Recovery is ramped.** When models return, the deferred backlog is released at a controlled rate ([Chapter 84](084-carrier-recovered-backlog-overwhelmed.md)) so the recovering provider is not overwhelmed.

```mermaid
flowchart TD
    C["Case arrives or resumes"] --> M{"Gateway mode"}
    M -->|Normal| A["Agent path"]
    M -->|Constrained| P{"Priority"}
    P -->|P1| A
    P -->|P2 or P3| R1{"Rules match?"}
    R1 -->|Yes| RU["Rules resolve"]
    R1 -->|No| D["Defer with deadline"]
    M -->|No-model| R2{"Rules match?"}
    R2 -->|Yes| RU
    R2 -->|No| P2{"Priority"}
    P2 -->|P1| H["Human handler via X10"]
    P2 -->|P2 or P3| D
```

**Figure 80.1 Routing by gateway mode.**

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Constrained: usable capacity below demand
    Constrained --> NoModel: no usable route
    NoModel --> Constrained: some capacity returns
    Constrained --> Normal: capacity above demand for 10 minutes
    Normal --> Recovering: deferred backlog exists
    Recovering --> Normal: backlog cleared at ramped rate
```

**Figure 80.2 Gateway mode states.** Returning to Normal requires sustained capacity, to avoid flapping.

### 80.3.3 Why Not Just Add More Providers

More providers reduce the probability of a total outage, but correlated failures happen: many customers fail over to the same secondary at once, as in the incident, and shared upstream dependencies can affect several providers. Each added provider also needs qualification ([Chapter 24](024-primary-model-down-fallback.md)). Providers reduce the frequency of no-model mode; they do not remove the need for it.

### 80.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Maintaining a rules engine | Ongoing cost for a mode rarely used | Rules evaluated in shadow continuously; used also for simple cases in normal mode |
| Reviewers as case handlers | Requires training on full-case handling | Quarterly game day |
| Deferral | P2 and P3 customers wait longer | Within deadline; customer notification (S5) |
| Mode hysteresis | Slower return to normal | Avoids flapping |

### 80.3.5 Residual Risk

- If rules coverage of P1 falls below about one sixth, reviewers cannot keep up at baseline (80.2.3).
- Outages longer than about 20 hours put P2 deadlines at risk.
- Rules may diverge from current policy if not maintained, producing wrong remedies in the mode where oversight is thinnest.

### 80.3.6 Compound Event: Model Outage During the Carrier Surge

During the surge, P1 arrives at 24 per minute. Even with rules resolving half, 12 per minute go to humans, needing about 120 reviewers at 10 minutes each. No staffing plan covers that. The compound event therefore needs a separate degraded objective, approved in advance, such as: P1 cases with a hard customer commitment are handled by humans in deadline order; remaining P1 cases receive a proactive notification (S5) and a promised follow-up time. That is a business decision, not an engineering one, and it belongs in the decision below.

### 80.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Provisioned capacity with contractual availability | Constrained mode rarer; still keep no-model mode for regional events. |
| Very low rules coverage for the business | Plan more human capacity, or accept longer P1 deadlines in no-model mode. |
| Self-hosted model available | Treat it as a constrained-mode route; qualify it like any fallback. |

### 80.3.8 The Decision Leadership Must Make

1. **Approve the three modes** and the degraded P1 objective for no-model mode.
2. **Fund the rules engine** as a maintained capability, with a coverage target for P1.
3. **Approve the compound-event objective** for a model outage during a surge.

---

## 80.4 Engineering Execution

### 80.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Route health and mode signal in X6 | Gateway team |
| 2 | Mode-aware routing in X2 | Orchestrator team |
| 3 | Rules engine reconnected and evaluated | Rules owner; evaluation team |
| 4 | X10 full-case handling view without model | Review tooling team |
| 5 | Deferral with deadline tracking and ramped release | Orchestrator team |
| 6 | Game day | Platform team; operations |

### 80.4.2 Mode Configuration

```yaml
x6_modes:
  health_window_s: 60
  constrained_when: usable_capacity_below_demand
  no_model_when: no_route_below_error_rate_0_5
  return_to_normal_after_s: 600
x2_routing:
  constrained:
    P1: agent_reserved_capacity
    P2: rules_then_defer
    P3: rules_then_defer
  no_model:
    P1: rules_then_human
    P2: rules_then_defer
    P3: rules_then_defer
deferral:
  order: earliest_deadline_first
  max_planned_hours: 20
  notify_customer_after_minutes: 60
recovery:
  ramp: chapter_84_policy
```

### 80.4.3 Rules Path

```python
"""No-model path: resolve with rules, or route by priority."""


def no_model_route(case, rules, policy_check, priority):
    match = rules.evaluate(case)               # deterministic, versioned
    if match is not None:
        decision = policy_check(case, match)   # same F2 limits as the agent path
        if decision["allowed"]:
            return {"path": "rules", "action": match, "rules_version": rules.version}
    if priority == "P1":
        return {"path": "human"}
    return {"path": "defer"}
```

Rules decisions write decision records to F6 with the rules version as the basis, so they are auditable like agent decisions ([Chapter 56](056-auditors-ask-why-refund.md)).

### 80.4.4 Measuring Rules Coverage

Replay the last quarter's P1 cases through the rules engine in shadow. Report the share it resolves and its agreement with the remedies actually given. That share is the input to 80.2.3. If coverage is below one sixth, reviewers cannot hold baseline P1, and either rules or staffing must change.

### 80.4.5 Game Day

```mermaid
sequenceDiagram
    autonumber
    participant GD as Game day controller
    participant X6 as X6 Gateway
    participant X2 as X2 Orchestrator
    participant RU as Rules engine
    participant X10 as Reviewers
    GD->>X6: block all model routes
    X6->>X2: mode no-model
    X2->>RU: rule-resolvable cases
    X2->>X10: P1 needing judgment
    X2->>X2: defer P2 and P3
    GD->>X6: restore routes after 2 hours
    X6->>X2: mode recovering
    X2->>X2: ramped release of deferred cases
```

**Figure 80.3 No-model game day.**

### 80.4.6 Runbook: All Model Routes Degraded

1. Confirm with direct provider probes that the issue is provider-side, not the gateway.
2. Confirm the mode signal; if not automatic, set it manually through F3.
3. Stop retries against throttled routes.
4. Call reviewers to case-handling duty; confirm queue view.
5. Notify P2 and P3 customers after 60 minutes of deferral.
6. On recovery, confirm ramped release; report cases by path and deadline outcomes.

---

## 80.5 Verification

### 80.5.1 Reproducible Test

1. Game day at baseline load in production hours, with all model routes blocked for 2 hours.
2. Measure P1 in-deadline rate, cases by path, rules accuracy by sampled review, and deferral waits.
3. Repeat in staging at surge P1 rate to test the compound objective.

### 80.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Mode change after routes fail | Within 2 minutes |
| P1 in-deadline resolution during no-model mode | At or above the approved degraded objective |
| Rules decisions within policy | 100% of sampled |
| P2 and P3 deferred, none lost | 100% |
| Retries against throttled routes | Within budget |

### 80.5.3 Sign-Off Evidence

- Game day report.
- Rules coverage and agreement from shadow replay.
- Reviewer case-handling training record.

### 80.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Mode changes | Any change to constrained or no-model |
| Rules shadow agreement | Below threshold |
| Deferred backlog age | Approaching P2 deadline |
| Time since last game day | Beyond six months |

### 80.5.5 What the Game Day Does Not Prove

A planned game day has reviewers ready and leadership watching. A real provider incident may arrive at night, with fewer reviewers, and may be partial and fluctuating rather than a clean block. The mode logic should be tested with flapping route health, and the staffing plan should state who is called at night and how quickly.

---

## 80.6 Leadership Directive

> **Directive: the business keeps resolving P1 exceptions when every model route is degraded, through rules, humans and deferral that are planned, measured and drilled.**
>
> **Owner:** Chief technology officer with the head of operations.
>
> **Deliver:** retry stop and P1 reservation now; mode signal, rules path, reviewer case handling and a game day within two quarters.
>
> **Evidence to bring to review:** game day results, rules coverage, and the approved degraded and compound objectives.
>
> **Escalate immediately if:** no-model mode fails to engage; rules coverage of P1 falls below one sixth; or deferred P2 cases approach their deadline.
