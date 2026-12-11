# Chapter 96. A Platform Upgrade Requires Every Workflow Team to Retest

> **Context in brief.** [Chapter 95](095-platform-team-bottleneck.md) moved workflow changes off the platform team's queue. This chapter handles the reverse direction: platform changes that every workflow depends on. When the platform team upgrades the harness, the gateway, the retrieval service or the orchestrator SDK in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), each workflow team must confirm that its agents still behave correctly. At fleet scale, that becomes dozens of teams retesting by hand on their own schedules, and the upgrade stalls for months. This chapter sets platform compatibility guarantees and replaces manual retesting with fleet-wide automated qualification in the **F4 Evaluation Service**, released through the **F3 Release and Configuration Service**.

---

## 96.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The platform team released a new harness version with a security fix and a changed default for tool-call retries. They asked 40 workflow teams to retest and adopt it within a month. After a month, 14 had adopted. After three months, 31. Two teams had found regressions (one from the retry default, one from a change in how tool errors were presented to the model), and several had not started because their own roadmap was full. The platform team supported two harness versions for most of a year, backported the security fix by hand, and delayed the next upgrade because the previous one was not finished. [Chapter 9](009-framework-upgrade-broke-production.md) had described a framework upgrade that broke production; this organization had avoided that, at the cost of not upgrading at all.

| Item | Detail |
| :--- | :--- |
| Symptom | Shared upgrades stall because every workflow team must retest manually. |
| Expected behavior | Compatibility guarantees by change class; automated qualification of every workflow's evaluation suite against the upgrade; adoption within an agreed window. |
| Observed behavior | Manual retests on team schedules; months to adopt; long-lived parallel versions. |
| Business exposure | Slow security fixes; platform team capacity consumed by old versions; upgrades avoided. |
| Urgency | High at fleet scale; urgent when security fixes are involved. |
| Accountable decision-maker | Head of AI platform engineering. |
| Recommended first action | Run every workflow's evaluation suite against the next upgrade automatically, before asking teams to do anything. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F3 Release and Configuration Service; F4 Evaluation Service; X4 Harness; X6; X7; X2. |

---

## 96.2 Diagnosis

### 96.2.1 The Cost of Manual Retesting

*Calculated expectation, illustrative, with extra assumptions: 40 workflows, about 3 team-days of effort per manual retest, and teams scheduling retests within their own priorities.*

| Quantity | Value |
| :--- | :--- |
| Effort for one upgrade | About 120 team-days across the fleet |
| Upgrades per year (quarterly harness, plus gateway and SDK) | About 8 |
| Effort per year | About 960 team-days, around four people's full year |
| Calendar time to full adoption | Set by the slowest team, typically months |

The effort is large, but the calendar time is worse: the slowest team decides when the old version can be retired, and the platform supports every version still in use.

### 96.2.2 What Automated Qualification Costs

*Calculated expectation, illustrative, using assumptions A5 and A6 (46,200 input tokens per case), with extra assumptions: 400 evaluation cases per workflow, each run once on the current and once on the candidate version (paired), with recorded tool outputs so no live systems are touched.*

| Quantity | Value |
| :--- | :--- |
| Case runs | 40 × 400 × 2 = 32,000 |
| Input tokens | About 1.48 billion |
| Time at the full A7 limit of 5 million per minute | About 296 minutes, but that limit serves production |
| Time at a dedicated evaluation allocation of 1 million per minute | About 25 hours |

A fleet qualification fits in a day with a dedicated evaluation allocation ([Chapter 65](065-token-rate-limit-twenty-percent.md) discussed reserving token capacity). That is far less than the months of manual adoption, and it runs without any team's time unless a regression is found.

### 96.2.3 Why Retesting Is Needed at All

A platform upgrade can change agent behavior in ways a platform test suite cannot see, because the effect depends on each workflow's prompts, tools and cases. In the incident, the retry default and tool-error presentation both changed what the model saw. Those are behavior-visible changes, and only the workflow's own evaluation set can say whether they matter for that workflow.

| Upgrade change | Behavior-visible? | Example |
| :--- | :--- | :--- |
| Internal refactoring, same inputs to model and tools | Should not be | Must still be verified |
| Default values (retries, timeouts, limits) | Yes | Retry default change |
| Presentation to the model (tool results, errors, context assembly) | Yes | Tool error format |
| New capability, off by default | No, until enabled | New tool type |
| Removed or changed contract | Yes, breaking | Deprecated parameter removed |

### 96.2.4 Paired Comparison

Each case is run on both versions, so the comparison is paired: for each case, did the decision stay correct, become wrong, or become correct? A paired test on the discordant cases ([Chapter 20](020-prompt-edit-broke-forty.md) used McNemar's test for this) shows whether the change in correctness is larger than run-to-run variation would produce. Unpaired comparison of two accuracy figures wastes most of the evidence.

### 96.2.5 How Large a Regression a Suite Can See

*Simulated result, from the code below: 400 paired cases; on each case the candidate either keeps the outcome, turns a correct decision wrong, or turns a wrong decision correct, at the stated rates; a regression is flagged at z above 1.96 (one side of a 5% two-sided test).*

| Cases turned wrong | Cases turned right | Probability the check flags a regression |
| :--- | :--- | :--- |
| 2% | 1% | 0.20 |
| 3% | 1% | 0.54 |
| 4% | 1% | 0.82 |
| 5% | 1% | 0.94 |

```python
"""Power of the paired (McNemar) check on a 400-case suite, by simulation."""
import math
import random

random.seed(7)


def detects(n, p_wrong, p_right, trials=20000, z_crit=1.96):
    hits = 0
    for _ in range(trials):
        b = c = 0
        for _ in range(n):
            u = random.random()
            if u < p_wrong:
                b += 1
            elif u < p_wrong + p_right:
                c += 1
        if b + c and (b - c) / math.sqrt(b + c) > z_crit:
            hits += 1
    return hits / trials


for pw, pr in ((0.02, 0.01), (0.03, 0.01), (0.04, 0.01), (0.05, 0.01)):
    print(f"became wrong {pw:.0%}, became right {pr:.0%}: power {detects(400, pw, pr, 4000):.2f}")
```

A 400-case suite reliably catches a net loss of three to four points of accuracy, not one point. That matches what a platform upgrade qualification should be for: catching changes large enough to matter before adoption. Smaller effects are left to holdbacks and production quality signals. A workflow that needs finer protection needs a larger suite, and its owner should know that the suite's size sets the platform's promise.

### 96.2.6 Competing Explanations for Stalled Upgrades

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Manual retest effort** | Teams lack time | Adoption correlates with team load | Adoption tracker |
| **Real regressions** | Upgrade breaks some workflows | Regression reports | Team feedback; qualification |
| **No guarantees** | Teams cannot tell what changed | Questions about change scope | Upgrade notes |
| **No deadline** | Nothing forces adoption | Old version supported indefinitely | Support policy |

### 96.2.7 Evidence Query

```sql
-- Adoption of a platform version across workflows over time
SELECT date_trunc('week', a.attested_ts) AS week,
       a.harness_version,
       count(DISTINCT a.agent_id) AS agents
FROM worker_attestations a          -- Chapter 94
WHERE a.attested_ts > :upgrade_release_ts
GROUP BY 1, 2
ORDER BY 1, 2;
```

---

## 96.3 Prescriptive Solution

### 96.3.1 Immediate Containment

1. Run every workflow's evaluation suite against the pending harness version automatically, with recorded tool outputs.
2. Contact only the teams whose suites show a regression; auto-adopt the rest through staged rollout.
3. Set a retirement date for the old version.

### 96.3.2 Durable Fix: Guarantees, Fleet Qualification and Adoption Windows

**1. Compatibility classes.** Every platform change is classified.

| Class | Promise | Qualification | Adoption |
| :--- | :--- | :--- | :--- |
| Patch | No behavior-visible change | Fleet qualification must show no significant change for any workflow | Automatic, staged |
| Minor | Additive; defaults unchanged | Fleet qualification | Automatic, staged; teams opt in to new capabilities |
| Behavior-visible default change | Changed default with opt-out | Fleet qualification; affected teams notified | Automatic where no regression; teams with regressions pin and fix within window |
| Major (breaking) | Contract changes | Fleet qualification plus migration guide | Within deprecation window (for example, two quarters) |

**2. Every workflow's evaluation suite is registered** with F4 in a form the platform can run: cases, recorded inputs, expected decisions or graders. A workflow without a runnable suite cannot be qualified automatically and is flagged.

**3. Fleet qualification runs before any team is asked.** The platform team runs all suites, paired, against the candidate. Results per workflow: no significant change, improvement, or regression.

**4. Adoption is automatic where qualification passes**, through staged rollout with holdback ([Chapter 92](092-canary-healthy-outcomes-days-later.md)), per workflow.

**5. Regressions go to the owning team** with the discordant cases, and a pin to the old version with a date. The platform team helps diagnose whether the platform or the workflow should change.

**6. Old versions have retirement dates.** Support ends at the window's close; security fixes are not backported beyond it.

```mermaid
flowchart TD
    U["Platform upgrade candidate"] --> CL["Classify change"]
    CL --> FQ["Fleet qualification<br/>all workflow suites, paired"]
    FQ --> R{"Per workflow result"}
    R -->|No significant change| AR["Auto-adopt via staged rollout"]
    R -->|Improvement| AR
    R -->|Regression| PN["Pin old version with date<br/>notify owning team<br/>discordant cases attached"]
    PN --> FX["Fix workflow or platform"]
    FX --> FQ
    AR --> RT["Retire old version at window end"]
```

**Figure 96.1 Fleet qualification and adoption.**

### 96.3.3 The Incident Replayed

With fleet qualification, the harness upgrade would have run 40 suites in about a day. Thirty-eight would have shown no significant change and adopted automatically over the following week. Two would have shown regressions, with the discordant cases pointing at retries and tool-error format. The platform team, seeing two workflows affected by the same default change, could have kept the old default and made the new one opt-in, reclassifying the change. The security fix would have reached all 40 workflows within two weeks.

### 96.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Evaluation token cost | About 1.5 billion input tokens per fleet run in the illustrative model | Dedicated allocation; caching; run only affected workflows for narrow changes |
| Workflow suites must be runnable by the platform | Workflow teams maintain suites to a standard | Required by [Chapter 95](095-platform-team-bottleneck.md)'s paths anyway |
| Auto-adoption | Teams do not choose timing | Holdback and rollback protect them |
| Retirement dates | Some teams forced to act | Window long enough; help from platform team |

### 96.3.5 Residual Risk

- A workflow's suite may not cover the behavior an upgrade changes; production monitoring (Chapters [82](082-agent-up-but-quietly-wrong.md), [87](087-page-someone-for-wrong-answer.md)) is the backstop.
- Recorded tool outputs hide changes in how the platform calls live tools; integration tests in staging cover those.
- Emergency security fixes may need adoption faster than qualification allows; the emergency path adopts first and qualifies immediately after, with rollback ready.

### 96.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Few workflows | Manual retest may be cheaper; still use paired suites. |
| Workflows without evaluation suites | Build suites first; until then, manual retest with a deadline. |
| Very large fleets | Qualify by sampling cases per workflow; full suites for high-risk tiers. |

### 96.3.7 The Decision Leadership Must Make

1. **Adopt compatibility classes** and publish them with every platform change.
2. **Fund the evaluation allocation** for fleet qualification.
3. **Set adoption windows and retirement dates**, and enforce them.

---

## 96.4 Engineering Execution

### 96.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Compatibility classes in release process | Platform team |
| 2 | Standard for runnable workflow suites | Evaluation team |
| 3 | Fleet qualification runner with paired comparison | Evaluation team |
| 4 | Auto-adoption through F3 per workflow | Release team |
| 5 | Pinning and retirement dates | Release team |
| 6 | Dedicated evaluation token allocation | Gateway team |

### 96.4.2 Upgrade Policy

```yaml
platform_upgrade:
  component: harness
  candidate: "2.19.0"
  class: behavior_visible_default_change
  changes:
    - {kind: default, name: tool_call_retries, from: 1, to: 2, opt_out: true}
    - {kind: presentation, name: tool_error_format, opt_out: true}
  qualification:
    suites: all_registered
    mode: paired
    tool_outputs: recorded
    significance: {test: mcnemar, alpha: 0.05}
    token_allocation: evaluation_pool
  adoption:
    on_pass: staged_rollout_with_holdback
    on_regression: {pin_previous: true, notify: owning_team, fix_by_days: 30}
  retirement:
    previous_version_end_of_support: "+90 days"
```

### 96.4.3 Paired Result per Workflow

```python
"""Classify a workflow's paired qualification result."""
import math


def paired_result(cases, alpha_z=1.96):
    # cases: list of (correct_on_current, correct_on_candidate)
    b = sum(1 for cur, cand in cases if cur and not cand)    # became wrong
    c = sum(1 for cur, cand in cases if not cur and cand)    # became right
    if b + c == 0:
        return {"result": "no_change", "became_wrong": 0, "became_right": 0}
    z = (b - c) / math.sqrt(b + c)                           # McNemar, normal approximation
    if z > alpha_z:
        result = "regression"
    elif z < -alpha_z:
        result = "improvement"
    else:
        result = "no_significant_change"
    return {"result": result, "became_wrong": b, "became_right": c, "z": round(z, 2)}
```

The discordant cases (became wrong) are attached to any regression notice.

### 96.4.4 Qualification Run

```mermaid
sequenceDiagram
    autonumber
    participant PT as Platform team
    participant QR as Qualification runner
    participant F4 as F4 suites (40)
    participant X6 as X6 evaluation pool
    participant F3 as F3 Release
    participant WT as Workflow teams (2)
    PT->>QR: candidate harness 2.19.0
    QR->>F4: load suites with recorded inputs
    QR->>X6: run current and candidate, paired
    X6-->>QR: decisions
    QR->>F3: 38 pass, schedule staged adoption
    QR->>WT: 2 regressions with discordant cases, pinned 30 days
```

**Figure 96.2 One fleet qualification run.**

### 96.4.5 Runbook: Platform Upgrade

1. Classify the change; write the change notes per class.
2. Run fleet qualification; review results by workflow.
3. If several workflows regress on the same change, consider reclassifying (make the change opt-in).
4. Start staged adoption for passing workflows; pin and notify regressing ones.
5. Track adoption via attestations ([Chapter 94](094-two-hundred-agents-which-versions.md)); retire the old version on its date.

---

## 96.5 Verification

### 96.5.1 Reproducible Test

1. Prepare a candidate with a known behavior-visible change.
2. Run fleet qualification; confirm affected workflows are flagged and unaffected ones pass.
3. Measure time from candidate to full adoption.

### 96.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Automated qualification covers every workflow's suite | 100% of registered workflows |
| Known regression flagged | Yes, in affected workflows only |
| Adoption completes within the agreed window | For example, 30 days for minor, 90 for behavior-visible |
| Old version retired on date | Yes |

### 96.5.3 Sign-Off Evidence

- Qualification run report.
- Adoption timeline from attestations.
- Workflows without runnable suites (should be zero).

### 96.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Workflows pinned past fix date | Any |
| Versions in use beyond retirement | Any |
| Production regressions after auto-adoption | Any; check suite coverage |
| Qualification duration | Above one day |

### 96.5.5 What the Test Does Not Prove

Qualification proves that each workflow's evaluation suite did not regress. A suite is a sample of cases; an upgrade can change behavior on cases it does not contain. Holdbacks during staged adoption ([Chapter 92](092-canary-healthy-outcomes-days-later.md)) and production quality signals catch what suites miss, and each such miss should add cases to the suite.

---

## 96.6 Leadership Directive

> **Directive: platform upgrades are qualified against every workflow automatically and adopted fleet-wide within an agreed window, with no team retesting by hand unless its suite shows a regression.**
>
> **Owner:** Head of AI platform engineering.
>
> **Deliver:** fleet qualification for the next harness upgrade now; compatibility classes, runnable suite standard, auto-adoption and retirement dates within two quarters.
>
> **Evidence to bring to review:** adoption times, workflows pinned, qualification coverage.
>
> **Escalate immediately if:** a security fix cannot reach all workflows within its window; a workflow has no runnable suite; or an old version outlives its retirement date.
