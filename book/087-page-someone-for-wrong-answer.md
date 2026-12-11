# Chapter 87. How Do We Page Someone for a Wrong Answer?

> **Context in brief.** [Chapter 82](082-agent-up-but-quietly-wrong.md) set a correctness objective with an error budget, measured mainly through sampled review over days. Some quality failures cannot wait days: a release that starts giving full refunds to every delayed order, or an agent that begins refusing a whole category of legitimate requests. This chapter defines which quality signals in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) are fast enough to page someone, who that someone is, and what the page must contain. The signals come from the **F5 Telemetry and Trace Store** and the **F4 Evaluation Service**.

---

## 87.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

On a Friday evening, a policy content update changed how a remedy threshold was worded. From then on, the agent offered the full remedy to about twice the usual share of delayed orders. Every operational alert stayed quiet. The weekly sampled-review report would have shown it the following Wednesday. A customer-operations lead noticed an unusual number of generous remedies on Saturday morning and posted in a chat channel. No one on the platform on-call rotation thought a "quality" question was theirs, the workflow team had no on-call rotation, and the content team that made the change did not know it had any effect. The change was reverted on Monday.

| Item | Detail |
| :--- | :--- |
| Symptom | Quality regressions are found by customers and business staff, not by alerts. |
| Expected behavior | Fast quality signals page the owning team within an agreed time; slow signals open tickets; each alert names an owner and carries evidence. |
| Observed behavior | No fast quality signals; no quality on-call; ownership unclear between platform, workflow and content teams. |
| Business exposure | A weekend of systematic over-remedy. |
| Urgency | High; every consequential workflow needs this before scale. |
| Accountable decision-maker | Head of AI, with the business owner of each workflow. |
| Recommended first action | Assign a quality on-call owner for each workflow and add a remedy-mix alert. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F5 Telemetry and Trace Store; F4 Evaluation Service; F3 Release and Configuration Service; X10. |

---

## 87.2 Diagnosis

### 87.2.1 Which Quality Signals Are Fast Enough to Page

| Signal | Speed | What it catches | Page or ticket |
| :--- | :--- | :--- | :--- |
| Action-mix shift (share of each remedy, refusal, escalation) | 30 minutes | Systematic changes in what the agent does | Page |
| Automated check failure rate (policy conformance, grounding) | Minutes | Errors the checks can see | Page |
| Action circuit breaker trip ([Chapter 76](076-hundreds-of-wrong-actions.md)) | Minutes | Wrong actions at machine speed | Page (breaker already acted) |
| Refusal or escalation rate spike | 30 minutes | Over-caution after a change ([Chapter 27](027-model-refuses-legitimate-requests.md)) | Page during business hours; ticket otherwise unless P1 |
| Sampled-review burn rate ([Chapter 82](082-agent-up-but-quietly-wrong.md)) | Days | All error types | Ticket, or page on fast burn |
| Outcome signals (reversals, repeat contact) | Weeks | Confirmation | Ticket |

The incident's regression changed what the agent did, not whether it ran. An action-mix signal is the fastest general detector of that, because it needs no judgment of correctness: it only asks whether the agent's behavior distribution has changed.

### 87.2.2 How Fast an Action-Mix Alert Can Detect

*Calculated expectation, illustrative, using assumption A1 and extra assumptions: the full remedy is normally given in 15% of decisions, a 30-minute window, and an alert threshold of 4 standard deviations above normal. Normal approximation; code below.*

| Quantity | Value |
| :--- | :--- |
| Decisions per 30-minute window at 12 per minute | 360 |
| Alert threshold (full-remedy share) | 22.5% |
| False-alarm probability per window | About 3.2 × 10⁻⁵ |
| False alarms per day (48 windows) | About 0.0015 |
| Detection probability per window if share doubles to 30% | 0.999 |
| Detection probability if share rises to 25% | 0.861 |
| Detection probability if share rises to 20% | 0.115 |

```python
"""Remedy-mix shift alert: false-alarm and detection probability (normal approximation)."""
import math


def norm_sf(z):
    return 0.5 * math.erfc(z / math.sqrt(2))


N = 12 * 30                 # decisions in a 30-minute window at baseline (A1)
P0, P1, K = 0.15, 0.30, 4   # normal full-remedy share, regressed share, threshold in sd
sd0 = math.sqrt(P0 * (1 - P0) / N)
threshold = P0 + K * sd0
false_alarm = norm_sf(K)
sd1 = math.sqrt(P1 * (1 - P1) / N)
detect = norm_sf((threshold - P1) / sd1)
print(f"window {N} decisions, threshold share {threshold:.3f}")
print(f"false alarm per window {false_alarm:.1e}, per day {false_alarm * 48:.4f}")
print(f"detection per window at {P1:.0%}: {detect:.3f}")
for p in (0.20, 0.25):
    sd = math.sqrt(p * (1 - p) / N)
    print(f"detection at {p:.0%}: {norm_sf((threshold - p) / sd):.3f}")
```

A doubling of the full-remedy share would page within the first 30-minute window, Friday evening rather than Saturday morning or the next Wednesday. Smaller shifts (15% to 20%) are not reliably caught in one window; they are the job of the slower sampled-review signal in [Chapter 82](082-agent-up-but-quietly-wrong.md). The normal share varies by time of day and by surge (the mix during a carrier outage is different), so the baseline is computed per workflow, per hour band and per operating mode, not as a single number.

### 87.2.3 Who Owns a Wrong Answer

A wrong answer can come from any of several teams' changes. Ownership for paging is by workflow, not by cause, because the cause is unknown when the page fires.

| Role | Responsibility on a quality page |
| :--- | :--- |
| Workflow quality on-call (first responder) | Acknowledge, assess, contain (roll back, route to humans), start triage |
| Platform on-call | Support when the evidence points to platform components (X6, X7, X9) |
| Content or policy owner | Join when the change aligned with a policy or content release |
| Model relationship owner | Join when evidence points to a provider change ([Chapter 21](021-provider-updated-model.md)) |
| Business owner | Informed on every quality page; decides on customer remediation |

The workflow quality on-call can be a rotation within the workflow's team, or a shared rotation across several small workflows. What matters is that every consequential workflow has one named rotation that a quality page reaches.

### 87.2.4 Competing Causes of a Quality Page

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Our behavior change** | Prompt, policy, content or model release | Onset aligns with an F3 release | Release log |
| **Input mix change** | Legitimately different cases (for example, surge) | Case-category mix shifted too | X1 intake metrics |
| **Provider change** | Model behavior shifted | Model version metadata; no release of ours | X6 records |
| **Data change** | Source systems returned different data | Tool output distributions changed | X9 traces |
| **Alert baseline wrong** | Normal variation flagged | Same pattern at same hour last week | Alert history |

### 87.2.5 Evidence Query

```sql
-- Action mix in the last 30 minutes vs the same hour band over the previous 4 weeks
WITH recent AS (
  SELECT action_type, count(*) AS n
  FROM f6_decisions
  WHERE workflow = :wf AND decided_ts > now() - interval '30 minutes'
  GROUP BY 1
), baseline AS (
  SELECT action_type, count(*) AS n
  FROM f6_decisions
  WHERE workflow = :wf
    AND decided_ts > now() - interval '28 days'
    AND extract(hour FROM decided_ts) = extract(hour FROM now())
    AND operating_mode = :mode
  GROUP BY 1
)
SELECT coalesce(r.action_type, b.action_type) AS action_type,
       r.n::float / sum(r.n) OVER () AS recent_share,
       b.n::float / sum(b.n) OVER () AS baseline_share
FROM recent r FULL JOIN baseline b USING (action_type)
ORDER BY abs(coalesce(r.n::float / sum(r.n) OVER (), 0)
           - coalesce(b.n::float / sum(b.n) OVER (), 0)) DESC;
```

---

## 87.3 Prescriptive Solution

### 87.3.1 Immediate Containment

1. Name a quality on-call owner for each consequential workflow this week.
2. Add the action-mix alert for the largest workflow, with a 30-minute window.
3. Route customer-operations observations to the quality on-call through a defined channel, not an open chat.

### 87.3.2 Durable Fix: Quality Alerts With Owners

**1. A catalog of quality alerts per workflow**, each with signal, window, threshold, severity, owner and first action.

**2. Fast signals page; slow signals ticket.** Action-mix shift, automated check failures and breaker trips page. Sampled-review burn pages only on fast burn ([Chapter 82](082-agent-up-but-quietly-wrong.md)).

**3. Baselines by hour band and operating mode.** Surge and constrained modes ([Chapter 80](080-every-model-provider-degraded.md)) have their own baselines, so an expected change in mix does not page.

**4. Alerts carry evidence.** Each page includes the shifted metric, the baseline, recent releases to the workflow, sample case identifiers with trace links ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)), and the containment options.

**5. Releases announce expected effects.** A release that is expected to change the action mix (a policy change raising a threshold, for example) records its expected shift; the alert compares against it, so an intended change does not page and an unintended one does.

**6. Human reports enter the same path.** Customer operations and reviewers can raise a quality report that pages the same on-call, with case identifiers.

```mermaid
flowchart TD
    S1["Action-mix shift"] --> R["Alert router<br/>by workflow"]
    S2["Automated check failures"] --> R
    S3["Breaker trip (Ch 76)"] --> R
    S4["Fast budget burn (Ch 82)"] --> R
    S5["Human quality report"] --> R
    S6["Slow burn, outcomes"] --> T["Ticket to workflow team"]
    R --> E["Enrich: baseline, releases,<br/>sample cases, trace links"]
    E --> P["Page workflow quality on-call"]
    P --> C{"Containment"}
    C --> RB["Roll back via F3"]
    C --> HR["Route category to humans"]
    C --> TR["Triage (Ch 88)"]
    P -.-> BO["Inform business owner"]
```

**Figure 87.1 Quality alert routing.**

### 87.3.3 Alert Fatigue

A quality alert that pages for noise is soon ignored. The threshold in 87.2.2 gives about one false page per two years per signal at baseline volume; with ten signals per workflow, about one every two months. Every page is reviewed weekly: a false page leads to a baseline or threshold change; a true page leads to a regression case ([Chapter 91](091-postmortem-blamed-the-model.md)). Signals that page more than once a month without a real issue are demoted to tickets until fixed.

### 87.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Quality on-call per workflow | Staffing cost | Shared rotation for small workflows |
| High threshold (4 sd) | Small shifts missed by fast signals | Caught by sampled review within days |
| Expected-effect declarations | Release overhead | Only for changes to behavior bundles |
| Mode-specific baselines | More baselines to maintain | Computed automatically |

### 87.3.5 Residual Risk

- A regression that keeps the action mix unchanged (wrong recipient of the right remedy) is invisible to action-mix signals.
- Low-volume workflows have too few decisions in 30 minutes for a reliable mix alert; they rely on longer windows.
- An on-call engineer may lack authority to roll back a content change; the policy must grant it (87.3.7).

### 87.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Very low volume | Windows of hours, not minutes; human review of every consequential decision. |
| Highly variable mix by design | Condition the baseline on case category. |
| Strong automated checks | Page primarily on check failures; mix alerts as backup. |

### 87.3.7 The Decision Leadership Must Make

1. **Require a named quality on-call rotation** for every consequential workflow.
2. **Grant the on-call authority to roll back** any behavior change to the workflow, including content and policy, without prior approval.
3. **Approve the paging catalog** and the weekly review of pages.

---

## 87.4 Engineering Execution

### 87.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Quality on-call rotations | Workflow teams; head of AI |
| 2 | Action-mix baselines by hour band and mode | Observability team |
| 3 | Alert catalog and routing | Observability team |
| 4 | Evidence enrichment with release and trace links | Observability team |
| 5 | Expected-effect field in F3 releases | Release team |
| 6 | Human quality report channel | Customer operations; tooling |
| 7 | Seeded regression test | Evaluation team |

### 87.4.2 Alert Catalog

```yaml
quality_alerts:
  workflow: carrier_delay_exceptions
  owner_rotation: wf-carrier-delay-quality
  inform: [business_owner_carrier_delay]
  alerts:
    - name: action_mix_shift
      signal: share_by_action_type
      window_minutes: 30
      baseline: {by: [hour_band, operating_mode], days: 28}
      threshold_sd: 4
      compare_to_release_expected_effect: true
      severity: page
    - name: automated_check_failures
      signal: policy_conformance_fail_rate
      window_minutes: 15
      threshold: "baseline + 4 sd"
      severity: page
    - name: action_breaker_trip
      signal: chapter_76_breaker
      severity: page
    - name: fast_budget_burn
      signal: chapter_82_fast_burn
      severity: page
    - name: slow_budget_burn
      signal: chapter_82_slow_burn
      severity: ticket
  page_payload: [metric, baseline, recent_releases, sample_case_ids, trace_links, containment_options]
  rollback_authority: on_call
```

### 87.4.3 Page Payload Builder

```python
"""Build the evidence attached to a quality page."""


def build_page(alert, metric, baseline, releases, sample_cases, trace_url):
    return {
        "title": f"{alert['workflow']}: {alert['name']}",
        "observed": metric,
        "baseline": baseline,
        "recent_releases": [r for r in releases if r["age_hours"] <= 72],
        "sample_cases": [{"case_id": c, "trace": trace_url(c)} for c in sample_cases[:10]],
        "containment": ["rollback_latest_release", "route_category_to_humans", "start_triage"],
        "owner": alert["owner_rotation"],
    }
```

### 87.4.4 Page Lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant MON as Quality monitor
    participant ONC as Quality on-call
    participant F3 as F3 Release
    participant BO as Business owner
    participant TRI as Triage (Ch 88)
    MON->>ONC: page with evidence (full remedy 31% vs 15%)
    ONC->>ONC: acknowledge within 15 minutes
    ONC->>F3: roll back policy content release
    MON-->>ONC: share returning to baseline
    ONC->>BO: inform, affected decisions estimate
    ONC->>TRI: open triage and remediation (Ch 77)
```

**Figure 87.2 From page to containment.**

### 87.4.5 Runbook: Quality Page

1. Acknowledge; read the evidence; open sample cases.
2. Check recent releases; if one aligns and its expected effect does not explain the shift, roll it back.
3. If no release aligns, check input mix and provider changes; consider routing the category to humans.
4. Inform the business owner; estimate affected decisions.
5. Start triage ([Chapter 88](088-model-prompt-data-or-tool.md)) and remediation ([Chapter 77](077-undo-yesterdays-decisions.md)).

---

## 87.5 Verification

### 87.5.1 Reproducible Test

1. Seed a regression through a behavior bundle release in a shadow environment or limited cohort: double a remedy share.
2. Measure time from release to page, and from page to acknowledgement.
3. Seed an intended change with a declared expected effect; confirm it does not page.

### 87.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Seeded doubling of an action share | Page to owning rotation within 45 minutes of onset |
| Acknowledgement | Within 15 minutes |
| Declared intended change | No page |
| Every consequential workflow | Has a quality on-call rotation and catalog |
| False pages | Reviewed weekly; below one per signal per month |

### 87.5.3 Sign-Off Evidence

- Seeded regression test report.
- Rotation schedule and catalog per workflow.
- Weekly page review records.

### 87.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Quality pages per week | Trend; any unacknowledged |
| Quality issues found by humans before alerts | Any; review the gap |
| Workflows without rotation | Any |

### 87.5.5 What the Test Does Not Prove

A seeded doubling is a large, clean change in one action. Real regressions may be smaller, may shift the mix among several actions, or may leave the mix unchanged while applying actions to the wrong cases. The test proves the paging path and ownership work; the catalog's coverage determines which regressions it can see. Every issue found by a human before an alert should add a signal or adjust one.

---

## 87.6 Leadership Directive

> **Directive: a wrong-answer regression pages a named owner within the hour, with evidence and the authority to contain it.**
>
> **Owner:** Head of AI, with the business owner of each workflow.
>
> **Deliver:** rotations and an action-mix alert for the largest workflow now; full catalogs, mode-aware baselines, expected-effect declarations and the human report channel within one quarter.
>
> **Evidence to bring to review:** time from onset to page in seeded tests, pages per week, issues found by humans before alerts.
>
> **Escalate immediately if:** a quality issue is first reported by a customer; a page goes unacknowledged; or on-call lacks authority to roll back.
