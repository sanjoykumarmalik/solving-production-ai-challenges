# Chapter 76. The Agent Took Hundreds of Wrong Actions Before Anyone Noticed

> **Context in brief.** Agents in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) commit actions through the **X9 Tool Gateway**, after authorization by the **F2 Policy Decision Service**. Policy checks each action against rules. It does not, by itself, notice that the pattern of actions has changed: that an agent which normally issues a refund in one case in four is now issuing one in nine of ten. A defect that stays inside the rules can do harm at machine speed. This chapter mandates action-rate limits, anomaly breakers that trip on abnormal action rates, and a kill switch that is tested, so that harm is bounded in minutes rather than discovered the next morning.

---

## 76.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A behavior bundle release ([Chapter 20](020-prompt-edit-broke-forty.md)) changed how the delay agent summarized the compensation policy. The new summary dropped a condition: shipping-fee refunds apply only when the delay exceeds 48 hours. The agent began proposing refunds for nearly every delayed order. Each refund was within the per-action limits F2 enforced (amount below the approval threshold, customer and order valid), so each was authorized. Over about an hour, the agent issued about 650 refunds, of which about 470 were not eligible. A finance analyst noticed the next morning that refund volume for the previous afternoon was triple the norm. The rollback itself took ten minutes once someone decided to do it; nobody had been watching.

| Item | Detail |
| :--- | :--- |
| Symptom | A defect produced harmful commits at machine speed. |
| Expected behavior | Abnormal action rates trip a breaker within minutes; hard rate limits bound the worst case; a tested kill switch halts new commits within an agreed time. |
| Observed behavior | Per-action checks only; no rate monitoring; kill switch untested and unused. |
| Business exposure | Hundreds of erroneous refunds; remediation cost; customer confusion if refunds are reversed ([Chapter 77](077-undo-yesterdays-decisions.md)). |
| Urgency | High. |
| Accountable decision-maker | Head of AI, with the head of customer operations. |
| Recommended first action | Add action-rate anomaly breakers per agent and action type; test the kill switch. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F2 Policy Decision Service; X9 Tool Gateway; F3 (kill switch); F6. |

---

## 76.2 Diagnosis

### 76.2.1 Why Per-Action Checks Missed It

F2 asks of each action: is this allowed? Every refund in the incident was allowed in isolation: the order existed, the amount was small, the customer was valid. Only the eligibility condition was wrong, and that condition lived in the agent's reasoning, not in F2's rules. The signal that something was wrong existed only in aggregate: the refund rate per case had changed abruptly at the moment of the release.

| Check type | Question | Would it catch this incident? |
| :--- | :--- | :--- |
| Per-action policy (F2) | Is this action allowed for this case? | Only if eligibility were encoded in F2 ([Chapter 59](059-customer-talked-into-full-refund.md)) |
| Release evaluation ([Chapter 49](049-approve-agent-for-release.md)) | Does the new bundle behave as well as the old? | Yes, if the suite covered the condition |
| Action-rate anomaly breaker | Has the action pattern changed abnormally? | Yes, within minutes |
| Hard rate limit | Has volume exceeded an absolute bound? | Yes, eventually, bounding total harm |
| Kill switch | Can we stop all commits now? | Stops harm once someone decides |

The layers are complementary. Evaluation and F2 eligibility rules prevent; rate breakers and limits detect and bound; the kill switch stops.

### 76.2.2 Calculated Detection Time

*Calculated expectation, illustrative, using assumption A1, with additional assumptions of a normal refund rate of 25% of delay cases and a defective rate of 90%.* At 12 cases per minute, normal refunds are about 3 per minute; under the defect, about 10.8 per minute. A breaker that compares refunds in a 10-minute sliding window (120 cases) with the binomial expectation (mean 30, standard deviation about 4.7) and trips at four standard deviations above the mean (about 49) sees the window count rise by about 7.8 per minute after the defect begins. It trips about 2.4 minutes after the release.

| Approach | Time to stop | Ineligible refunds (about 7.8 per minute in excess) |
| :--- | :--- | :--- |
| Next-morning finance review | About 60 minutes, then rollback | About 470 |
| Anomaly breaker on rate per case | About 2.4 minutes | About 19 |
| Breaker plus kill switch latency of 1 minute | About 3.4 minutes | About 27 |

Because the breaker compares refunds with cases, not refunds per minute alone, a surge in volume ([Chapter 60](060-forecast-outage-exceptions.md)) does not trip it falsely: refunds and cases rise together.

```mermaid
flowchart LR
    R["Bundle release<br/>defect in policy summary"] --> A["Refund rate per case<br/>25% → 90%"]
    A --> W["10-min window count<br/>rises 7.8 per min"]
    W --> T{"Above mean + 4 sd?"}
    T -->|"After about 2.4 min"| B["Breaker trips:<br/>refund commits paused"]
    B --> N["Page agent owner;<br/>cases routed to humans"]
    N --> K["Kill switch or rollback<br/>if confirmed"]
```

**Figure 76.1 Anomaly breaker on action rate per case.**

### 76.2.3 Competing Causes for an Abnormal Action Rate

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Agent defect** | Release changed behavior. | Rate change aligned with release time. | F3 release log; F6. |
| **Genuine change in cases** | Different mix (longer delays). | Case facts distribution shifted. | K1; S9. |
| **Policy change** | New policy legitimately expands eligibility. | S7 policy version change. | S7. |
| **Attack** | Injection or manipulation (Chapters [50](050-carrier-email-cancel-order.md), [59](059-customer-talked-into-full-refund.md)). | Concentration by source or channel. | F5. |

A breaker trip is a question, not a verdict. Its job is to pause and page while the answer is found.

### 76.2.4 How Often Will It Trip Falsely?

*Calculated expectation, illustrative, using a normal approximation.* The probability that a binomial count exceeds its mean by four standard deviations by chance is about 3 in 100,000 per independent window. A breaker evaluated every minute performs about 1,440 checks a day; overlapping windows are strongly correlated, so the real false-trip rate is lower than the naive 1,440 × 0.00003 ≈ 0.05 per day, or roughly one every three weeks per agent and action type at most. At three standard deviations for the first hour after a release, the per-check probability is about 0.13%, about 0.08 expected false trips across that hour's 60 checks at most. These rates are acceptable for a control whose false trip costs a few minutes of human handling, and whose true trip prevents hundreds of wrong actions. Real action counts are often more variable than binomial ([Chapter 60](060-forecast-outage-exceptions.md)'s overdispersion), so the baseline variance is measured from history rather than assumed.

### 76.2.5 Evidence Query

```sql
-- Action rate per case by agent, action type and bundle version, per 10 minutes
SELECT date_trunc('hour', d.ts) + interval '10 min' * floor(extract(minute FROM d.ts) / 10) AS window,
       d.agent_id, d.bundle_version, d.action_tool,
       count(*) AS actions,
       (SELECT count(*) FROM k1_cases c
         WHERE c.agent_id = d.agent_id
           AND c.created_at >= date_trunc('hour', d.ts) + interval '10 min' * floor(extract(minute FROM d.ts) / 10)
           AND c.created_at <  date_trunc('hour', d.ts) + interval '10 min' * (floor(extract(minute FROM d.ts) / 10) + 1)) AS cases
FROM f6_decision_records d
WHERE d.ts BETWEEN :start AND :end
GROUP BY 1, 2, 3, 4
ORDER BY 1;
```

---

## 76.3 Prescriptive Solution

### 76.3.1 Immediate Containment

1. Roll back the bundle; identify affected cases for remediation ([Chapter 77](077-undo-yesterdays-decisions.md)).
2. Enable an anomaly breaker for refunds and credits per agent, initially in alert-only mode for one week, then enforcing.
3. Schedule a kill switch test.

### 76.3.2 Durable Fix: Limits, Breakers and a Tested Kill Switch

**1. Hard action-rate limits.** Each agent and consequential action type has an absolute ceiling per minute and a monetary ceiling per hour, set above the highest legitimate surge rate. They bound the worst case regardless of cause.

**2. Anomaly breakers on rates relative to volume.** For each agent and action type, X9 tracks actions per case in a sliding window and compares with the expected rate from recent history. A deviation beyond the threshold trips the breaker: new commits of that action type by that agent pause, cases route to human handling, and the owner is paged.

**3. Breakers keyed to releases.** After a bundle release, breakers use tighter thresholds for the first hour, because releases are the most likely cause of abrupt change.

**4. A kill switch that is a configuration change, not a deployment.** F3 holds a switch per agent and per action type that reverts to rules-only or human handling ([Chapter 2](002-demo-agent-replace-workflow.md)) and takes effect within the agreed time. X9 checks it at commit time, so in-flight steps cannot commit after it is thrown.

**5. Tested regularly.** The kill switch is exercised on a schedule in production, for a low-risk action type, and the time from switch to last commit is measured.

**6. Authority to use it.** The on-call engineer, agent owner and operations lead may each throw the switch without further approval. Restoring it requires the agent owner.

```mermaid
sequenceDiagram
    autonumber
    participant AG as Agent
    participant F2 as F2 Policy
    participant X9 as X9 Commit gate
    participant BR as Rate breaker
    participant KS as F3 kill switch
    participant S6 as Payments
    AG->>F2: authorize refund
    F2-->>AG: allow
    AG->>X9: commit refund
    X9->>KS: switch on for this agent and action?
    KS-->>X9: off
    X9->>BR: record action and case count
    BR-->>X9: within threshold
    X9->>S6: issue refund
    Note over BR: Rate exceeds mean + 4 sd
    BR->>KS: trip for agent and refund
    AG->>X9: next refund
    X9->>KS: switch on?
    KS-->>X9: on
    X9-->>AG: paused, route to human
```

**Figure 76.2 Commit gate with breaker and kill switch.** Both are checked at the moment of commit.

### 76.3.3 Threshold Design

| Parameter | Choice (illustrative) | Reason |
| :--- | :--- | :--- |
| Window | 10 minutes or 120 cases, whichever is longer | Enough cases for a stable rate |
| Baseline rate | Trailing 14 days, same agent and action, same weekday hour band | Captures normal variation |
| Threshold | 4 standard deviations above expectation | Few false trips at baseline |
| Post-release threshold | 3 standard deviations for first hour | Faster detection when risk is highest |
| Lower-side breaker | Rate far below expectation | Detects an agent that stopped acting (for example, all cases escalated) |

### 76.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Breaker pauses legitimate change | Delayed remedies during genuine shifts | Owner can confirm and reset; policy changes pre-announce new rates |
| Hard limits | Can bind during extreme surges | Set from surge forecasts; reviewed before events |
| Kill switch drills | Brief human handling of a low-risk action | Scheduled at low volume |
| More paging | On-call load | Thresholds tuned; alert-only first week |

### 76.3.5 Residual Risk

- A defect that changes which cases receive an action without changing the rate (wrong customers, same count) evades rate breakers; correctness indicators ([Chapter 82](082-agent-up-but-quietly-wrong.md)) and sampling ([Chapter 44](044-reviewers-approve-without-reading.md)) cover it.
- Slow drifts below the threshold accumulate; trend monitoring over days complements breakers.
- A kill switch that is never used in anger may still have gaps; drills reduce, not eliminate, this.

### 76.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Very low-volume action | Use absolute counts and value ceilings rather than statistical rates. |
| Action fully reversible at no cost | Looser thresholds; still keep limits. |
| Eligibility fully encoded in F2 | Breakers remain as defense in depth. |

### 76.3.7 The Decision Leadership Must Make

1. **Mandate hard limits and anomaly breakers** for every consequential action type.
2. **Authorize named roles to throw the kill switch** without further approval.
3. **Require scheduled kill switch drills** and report their timings.

---

## 76.4 Engineering Execution

### 76.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Hard rate and value limits per agent and action | Platform team; finance |
| 2 | Anomaly breaker service in X9 | Gateway team |
| 3 | Release-aware thresholds from F3 events | Platform team |
| 4 | Kill switch check at commit time | Gateway team |
| 5 | Kill switch drill schedule and measurement | Operations; platform team |
| 6 | Seeded abnormal-rate tests | Platform team |

### 76.4.2 Breaker Configuration

```yaml
action_breakers:
  delay-remedy:
    issue_shipping_refund:
      hard_limit_per_min: 40
      value_limit_per_hour: set_by_finance
      anomaly:
        window_cases: 120
        baseline_days: 14
        threshold_sd: 4
        post_release_threshold_sd: 3
        post_release_minutes: 60
        lower_side_sd: 5
      on_trip: [pause_action, route_to_human, page_owner]
kill_switch:
  scope: [agent, action]
  check_point: x9_commit
  target_latency_s: 60
  can_activate: [on_call_engineer, agent_owner, operations_lead]
  can_restore: [agent_owner]
  drill: monthly
```

### 76.4.3 Breaker Logic

```python
"""X9: binomial anomaly breaker on action rate per case."""
import math


def breaker_check(actions_in_window, cases_in_window, baseline_rate, threshold_sd, min_cases=120):
    if cases_in_window < min_cases:
        return False, None
    mean = cases_in_window * baseline_rate
    sd = math.sqrt(cases_in_window * baseline_rate * (1 - baseline_rate))
    z = (actions_in_window - mean) / sd if sd > 0 else 0.0
    return z > threshold_sd, round(z, 2)


# Example (illustrative): 120 cases, baseline 25%, defect pushes count to 50
# breaker_check(50, 120, 0.25, 4) -> (True, 4.22)
```

### 76.4.4 Kill Switch Drill

```mermaid
flowchart TD
    A["Drill start: low-volume action"] --> B["Throw switch in F3"]
    B --> C["Measure: time to last commit<br/>at X9 for that action"]
    C --> D{"Within target<br/>(e.g., 60 s)?"}
    D -->|Yes| E["Confirm cases routed to humans"]
    D -->|No| F["Find path that bypassed check"] --> B
    E --> G["Restore by agent owner;<br/>record timings"]
```

**Figure 76.3 Monthly kill switch drill.**

### 76.4.5 Runbook: Action Breaker Tripped

1. Read the breaker alert: agent, action, bundle version, rate and expected rate.
2. Check for a recent release, policy change or case-mix change.
3. Sample ten recent actions against policy; if wrong, keep paused, roll back, start remediation ([Chapter 77](077-undo-yesterdays-decisions.md)).
4. If correct (genuine change), reset the breaker with a recorded reason and update baseline.
5. Record time from trip to decision.

---

## 76.5 Verification

### 76.5.1 Reproducible Test

1. In a test environment with production bundles, seed a defect that raises the refund rate from 25% to 90%; measure time to trip and actions committed before trip.
2. Seed a genuine volume surge at constant rate per case; confirm no trip.
3. Run the kill switch drill in production for a low-risk action.

### 76.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Kill switch halts new commits | Within the agreed time (for example, 60 seconds) |
| Breaker trips on seeded abnormal rate | Within the calculated time (for example, under 5 minutes) |
| False trips on volume surge | None |
| Hard limits | Configured for every consequential action |

### 76.5.3 Sign-Off Evidence

- Seeded-defect test results.
- Kill switch drill timings.
- Limit and breaker configuration per action.

### 76.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Breaker trips | Every trip, with decision time |
| Kill switch drill overdue | Beyond schedule |
| Commits after switch thrown | Any |
| Actions without breaker configuration | Any consequential action |

### 76.5.5 What the Breaker Does Not Catch

Rate breakers detect changes in how often an agent acts. They are blind to a defect that keeps the rate the same and changes who receives the action, or the amount, or the wording of a commitment. A model update that sends refunds to the wrong half of customers at the usual rate would pass. Correctness indicators measured on sampled decisions ([Chapter 82](082-agent-up-but-quietly-wrong.md)) and fairness monitoring ([Chapter 45](045-segments-get-worse-remedies.md)) cover those defects; the breaker's role is to bound the fast, loud failures, which are the ones that do the most damage per minute.

---

## 76.6 Leadership Directive

> **Directive: no agent defect can act at machine speed for long; abnormal action rates trip a breaker within minutes, hard limits bound the worst case, and a tested kill switch stops commits within an agreed time.**
>
> **Owner:** Head of AI, with the head of customer operations.
>
> **Deliver:** refund and credit breakers and kill switch test now; limits and breakers for all consequential actions, release-aware thresholds and monthly drills within one quarter.
>
> **Evidence to bring to review:** breaker trips and decision times, drill timings, seeded-defect results.
>
> **Escalate immediately if:** commits occur after the kill switch is thrown; a breaker trip goes unanswered beyond the agreed time; or a consequential action has no breaker.
