# Chapter 95. The Platform Team Is the Bottleneck for Every Workflow Change

> **Context in brief.** [Chapter 1](001-enterprise-agent-fleet-platform.md) (section 1.12, Table 1.13) separated what the platform team owns (contracts, mechanisms, service objectives) from what workflow teams own (bundle content, evaluation sets, domain tool contracts, business outcomes). In practice, many organizations route every workflow change through the platform team anyway, because the platform team holds the deployment rights and the control evidence. This chapter shows why that queue becomes weeks long, redraws the boundary so workflow teams make their own changes through self-service paths in the **F1 Agent Registry** and the **F3 Release and Configuration Service**, and keeps the control evidence that the central queue was meant to provide.

---

## 95.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A workflow team needed to add three evaluation cases and adjust one prompt instruction after a minor incident. The change took four weeks to reach production. It entered the platform team's request queue, waited a week, came back with questions about the evaluation format, waited again, was deployed to staging, failed a check the workflow team could not see, and waited a third time. Meanwhile the platform team, five engineers, was fully booked with similar requests from twenty workflows, and had postponed its own reliability work for two quarters. Both sides were frustrated, and both were acting reasonably: the platform team was the only group allowed to release, and it was the only group producing the release evidence auditors expected.

| Item | Detail |
| :--- | :--- |
| Symptom | Workflow teams wait weeks for changes they own; the platform team has no capacity for platform work. |
| Expected behavior | Workflow-owned changes flow through self-service paths with automated controls; the platform team owns mechanisms, not content. |
| Observed behavior | Every change routed through a central queue; controls applied by hand. |
| Business exposure | Slow fixes after incidents; stalled platform improvements; workarounds that bypass controls. |
| Urgency | High once more than a handful of workflows exist. |
| Accountable decision-maker | Head of AI platform, with workflow leadership. |
| Recommended first action | Classify change types by owner; automate the controls for the most common workflow-owned type. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | Ownership model (section 1.12); F1 Agent Registry; F3; F4. |

---

## 95.2 Diagnosis

### 95.2.1 Why the Queue Is Weeks Long

*Calculated expectation, illustrative, using a queueing approximation for a team of several servers (Sakasegawa's approximation), with extra assumptions: 5 platform engineers handle workflow change requests; each request takes on average one engineer-day of effort with high variability; requests arrive at random; a change typically passes through the queue three times (initial request and two rounds of questions or fixes). Code below.*

| Requests per week | Utilization | Mean wait per pass | Elapsed time per change (3 passes) |
| :--- | :--- | :--- | :--- |
| 24 | 0.96 | 2.3 weeks | 7.4 weeks |
| 23 | 0.92 | 1.0 week | 3.7 weeks |
| 20 | 0.80 | 0.3 weeks | 1.5 weeks |
| 15 | 0.60 | 0.07 weeks | 0.8 weeks |
| 7 | 0.28 | 0.01 weeks | 0.6 weeks |

```python
"""Platform-team queue: mean wait per request (Sakasegawa approximation for c servers)."""
import math

C = 5                        # platform engineers handling workflow change requests
SERVICE_WEEKS = 0.2          # mean effort per request: one engineer-day (5-day week)
CA2, CS2 = 1.0, 4.0          # squared coefficients of variation: arrivals, effort
PASSES = 3                   # typical trips through the queue per change (review rounds)


def wait_weeks(arrivals_per_week):
    rho = arrivals_per_week * SERVICE_WEEKS / C
    if rho >= 1:
        return float("inf"), rho
    wq = (rho ** (math.sqrt(2 * (C + 1)) - 1) / (C * (1 - rho))) * ((CA2 + CS2) / 2) * SERVICE_WEEKS
    return wq, rho


for arrivals in (24, 23, 20, 15, 7):
    w, rho = wait_weeks(arrivals)
    print(f"arrivals {arrivals}/week, utilization {rho:.2f}: wait per pass {w:.2f} weeks, "
          f"per change ({PASSES} passes) {PASSES * (w + SERVICE_WEEKS):.1f} weeks")
```

Two facts dominate. Wait time rises steeply as utilization approaches 1: going from 80% to 96% utilization multiplies elapsed time by about five. And every extra pass through the queue multiplies elapsed time again. A fully booked central team with review rounds produces the incident's four weeks without anyone working slowly. Both levers work: adding capacity or removing requests. 95.2.5 compares them. The approximation is a planning tool; real queues should be measured.

### 95.2.2 What Is in the Queue

| Change type | Owner per Table 1.13 | Needs platform engineering? |
| :--- | :--- | :--- |
| Prompt and instruction content | Workflow team | No |
| Evaluation cases and sets | Workflow team | No |
| Policy rules and authority limits | Workflow team, risk and compliance accountable | No, but needs risk approval for some |
| Domain tool contract changes (K2) | Workflow team | No, if the gateway mechanism supports the tool type |
| Thresholds and routing within approved options | Workflow team | No |
| New tool type or new integration pattern | Platform team | Yes |
| Changes to platform contracts (K1–K8) | Platform team | Yes |
| New isolation tier or region | Platform team | Yes |

In most organizations the majority of requests are in the first five rows. They are in the platform queue only because the release mechanism and controls live there.

### 95.2.3 What the Central Queue Was Providing

The queue was not only a bottleneck; it supplied controls. Removing it without replacing them would trade delay for risk.

| Control the queue provided | Self-service replacement |
| :--- | :--- |
| Someone checks the change is well formed | Schema validation and linting in the pipeline |
| Someone checks evaluation ran | Evaluation gate ([Chapter 49](049-approve-agent-for-release.md)) runs automatically |
| Someone checks risk approval for policy changes | Policy-as-code rule requiring a recorded approver for defined change types |
| Release happens safely | Staged rollout with holdback ([Chapter 92](092-canary-healthy-outcomes-days-later.md)) |
| Evidence exists for auditors | Release record generated by the pipeline (gate results, approvals, rollout outcome) |
| Someone can undo it | Whole-bundle rollback ([Chapter 93](093-rollback-prompt-not-behavior.md)) |

### 95.2.4 Competing Explanations for Slow Changes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Central queue at high utilization** | Wait dominates | Wait time far exceeds effort time | Request tracker |
| **Review rounds** | Unclear requirements | Passes per change | Request tracker |
| **Slow evaluation** | Gate takes long | Gate duration | F4 |
| **Approvals waiting on risk** | Risk review is the queue | Time in approval state | Approval records |

### 95.2.5 Hire, or Remove Requests?

*Calculated expectation, illustrative, using the code in 95.2.1 with a different number of engineers, and an extra assumption that the number of workflows doubles within a year, doubling requests to 46 a week.*

| Option | Engineers on requests | Requests per week | Utilization | Elapsed time per change |
| :--- | :--- | :--- | :--- | :--- |
| Today | 5 | 23 | 0.92 | 3.7 weeks |
| Hire one | 6 | 23 | 0.77 | 1.1 weeks |
| Hire two | 7 | 23 | 0.66 | 0.8 weeks |
| Workflows double, hire to keep pace | 12 | 46 | 0.77 | 0.8 weeks |
| Self-service removes 70% of requests | 5 | 7 | 0.28 | 0.6 weeks |

Hiring one more engineer cuts today's elapsed time sharply, because the queue is so close to full. But request volume grows with the number of workflows, and keeping pace means the platform team's request-handling staff grows in proportion: twelve engineers doing workflow teams' changes by the time the fleet doubles. Self-service scales differently: the cost of a path is paid once, and each new workflow adds work to its own team, not to the platform queue. Hiring is the right short-term relief; self-service is the structural fix.

### 95.2.6 Evidence Query

```sql
-- Where time goes for workflow changes: waiting vs effort vs passes
SELECT change_type,
       count(*) AS changes,
       avg(passes) AS avg_passes,
       avg(extract(epoch FROM (released_ts - requested_ts)) / 86400) AS avg_elapsed_days,
       avg(effort_hours) / 8 AS avg_effort_days,
       avg(extract(epoch FROM time_waiting) / 86400) AS avg_waiting_days
FROM workflow_change_requests
WHERE requested_ts > now() - interval '90 days'
GROUP BY change_type
ORDER BY changes DESC;
```

---

## 95.3 Prescriptive Solution

### 95.3.1 Immediate Containment

1. Classify the current queue by change type (95.2.2).
2. For the most common workflow-owned type (often prompt and evaluation changes), enable workflow teams to release through the pipeline with automated gates this quarter.
3. Publish the requirements for that type so review rounds disappear.

### 95.3.2 Durable Fix: Redraw the Boundary, Fund the Paths

**1. Ownership follows Table 1.13.** Workflow teams release changes to content they own. The platform team owns mechanisms, contracts and the paths.

**2. Self-service paths per change type.** Each path is a pipeline with validation, evaluation gate, required approvals for the change type, staged rollout and automatic release record.

**3. Guardrails are code.** Policy-as-code defines which change types need which approvals (for example, authority-limit increases need risk and compliance), which gates must pass, and which tiers ([Chapter 1](001-enterprise-agent-fleet-platform.md), isolation tiers) are allowed. Workflow teams cannot change the guardrails; the platform team and risk own them.

**4. Evidence is a product of the path.** Every release produces a record: bundle manifest, gate results, approvals, rollout stages, holdback result. Auditors get more consistent evidence than the manual queue gave.

**5. The platform team's queue holds only platform work.** New mechanisms, contract changes, and help for teams stuck on a path.

**6. Measure lead time.** Lead time from change ready to production, per change type, with a target.

```mermaid
flowchart LR
    WT["Workflow team change<br/>prompt, eval, policy, tool contract"] --> V["Validate<br/>schema, lint"]
    V --> G["Evaluation gate (Ch 49)"]
    G --> PA{"Policy-as-code:<br/>approval needed?"}
    PA -->|Yes| AP["Recorded approval<br/>(risk, owner)"]
    PA -->|No| RO
    AP --> RO["Staged rollout<br/>and holdback (Ch 92)"]
    RO --> REC[("Release record<br/>evidence")]
    PT["Platform team"] -. "owns path, guardrails" .-> V
    PT -.-> PA
```

**Figure 95.1 A self-service path with controls as code.**

### 95.3.3 Effect on the Queue

Using the table in 95.2.1: if self-service removes about 70% of requests (23 to 7 a week), elapsed time per remaining platform request falls from about 3.7 weeks to about 0.6 weeks, and the platform team regains about 16 engineer-days a week, roughly three engineers, for platform work. Workflow-owned changes take as long as their gates and rollout take, typically days, with no queue.

### 95.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Building paths | Platform engineering investment up front | Start with the most common change type |
| Workflow teams carry more responsibility | Need training and on-call ([Chapter 87](087-page-someone-for-wrong-answer.md)) | Paths make the right thing the easy thing |
| Guardrails as code | Must be maintained | Owned by platform and risk jointly |
| Less human review of each change | Some issues a reviewer might spot pass | Gates and holdbacks catch behavior; human review remains for high-risk tiers |

### 95.3.5 Residual Risk

- A path with a weak gate lets poor changes through quickly; gate quality (Chapters [40](040-cannot-tell-agent-better.md), [49](049-approve-agent-for-release.md)) matters more under self-service.
- Workflow teams may pressure for guardrail exceptions; exceptions go through the platform queue with a record.
- High-risk tiers may still require human review, keeping some queue.

### 95.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Few workflows, one team | A central queue may be fine; still automate evidence. |
| Highly regulated workflow | Self-service with mandatory human approval step for that tier. |
| Immature evaluation | Build gates first; self-service without gates is uncontrolled change. |

### 95.3.7 The Decision Leadership Must Make

1. **Confirm the ownership boundary** in Table 1.13 and fund self-service paths for workflow-owned changes.
2. **Approve guardrails as code**, owned jointly by platform and risk.
3. **Set lead-time targets** per change type, and require no loss of control evidence.

---

## 95.4 Engineering Execution

### 95.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Classify change types and current queue | Platform team |
| 2 | First path: prompt and evaluation changes | Platform team |
| 3 | Policy-as-code guardrails | Platform team; risk and compliance |
| 4 | Release record generation | Release team |
| 5 | Paths for policy rules and tool contracts | Platform team |
| 6 | Lead-time measurement | Platform team |

### 95.4.2 Guardrails as Code

```yaml
change_paths:
  prompt_or_instruction:
    owner: workflow_team
    gates: [schema, lint, evaluation_gate]
    approvals: [workflow_owner]
    rollout: staged_with_holdback
  evaluation_cases:
    owner: workflow_team
    gates: [schema, label_review_sample]
    approvals: [workflow_owner]
    rollout: immediate          # evaluation content, not behavior
  policy_rules:
    owner: workflow_team
    gates: [schema, evaluation_gate, policy_simulation]
    approvals:
      default: [workflow_owner]
      if: authority_limit_increase
      then: [workflow_owner, risk_and_compliance]
    rollout: staged_with_holdback
  tool_contract_k2:
    owner: workflow_team
    gates: [schema, contract_tests, evaluation_gate]
    approvals: [workflow_owner, tool_owner]
    rollout: staged_with_holdback
  tier_restrictions:
    high_risk_tier: {additional_approvals: [risk_and_compliance]}
release_record: [manifest, gate_results, approvals, rollout_stages, holdback_result]
```

### 95.4.3 Approval Check

```python
"""Pipeline: decide which approvals a change needs, from guardrails as code."""


def required_approvals(change, paths, tier_rules):
    path = paths[change["type"]]
    approvals = path["approvals"]
    if isinstance(approvals, dict):
        needed = set(approvals["default"])
        if change.get(approvals["if"]):
            needed |= set(approvals["then"])
    else:
        needed = set(approvals)
    needed |= set(tier_rules.get(change["tier"], {}).get("additional_approvals", []))
    return sorted(needed)
```

### 95.4.4 Path Sequence

```mermaid
sequenceDiagram
    autonumber
    participant WT as Workflow team
    participant PL as Pipeline
    participant F4 as F4 Evaluation
    participant RC as Risk and compliance
    participant F3 as F3 Release
    WT->>PL: policy rule change (authority limit +10%)
    PL->>PL: validate, policy simulation
    PL->>F4: evaluation gate
    F4-->>PL: pass
    PL->>RC: approval request (authority increase)
    RC-->>PL: approved with record
    PL->>F3: staged rollout with holdback
    F3-->>PL: release record complete
```

**Figure 95.2 A workflow team changes a policy rule through its path.**

### 95.4.5 Runbook: Moving a Change Type to Self-Service

1. Write down every check the platform team performs today for that type.
2. Automate each as a gate or policy-as-code rule; anything that cannot be automated becomes a named approval.
3. Pilot with two workflow teams; compare evidence with the manual process.
4. Open to all teams; remove the type from the platform queue.
5. Track lead time and incidents for the type for one quarter.

---

## 95.5 Verification

### 95.5.1 Reproducible Test

1. For each self-service path, submit changes that should pass and changes that should fail each guardrail.
2. Compare release records with the evidence the manual process produced.
3. Measure lead time per change type before and after.

### 95.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Lead time for workflow-owned changes | Meets target (for example, under 3 business days to full rollout start) |
| Release records complete | 100% of releases |
| Guardrail test cases | All pass or fail as designed |
| Control evidence vs manual process | No loss (every previous check present) |

### 95.5.3 Sign-Off Evidence

- Guardrail test results.
- Evidence comparison.
- Lead-time report.

### 95.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Lead time per change type | Above target |
| Guardrail exceptions | Any; reviewed monthly |
| Incidents from self-service changes | Compared with manual-era rate |
| Platform team utilization on workflow requests | Above 50% |

### 95.5.5 What the Test Does Not Prove

Guardrail tests show the rules work as written. They do not show the rules are the right ones, and they cannot replace the judgment a reviewer sometimes added. The comparison of incident rates before and after, by change type, is the measure of whether self-service kept control; it needs a few quarters of data to be meaningful.

---

## 95.6 Leadership Directive

> **Directive: workflow teams release the changes they own through self-service paths whose controls are code and whose evidence is automatic; the platform team owns the paths, not the queue.**
>
> **Owner:** Head of AI platform, with workflow leadership.
>
> **Deliver:** change classification and the first self-service path this quarter; remaining paths and guardrails as code within two quarters.
>
> **Evidence to bring to review:** lead time per change type, release record completeness, platform team time on platform work.
>
> **Escalate immediately if:** a self-service release lacks a complete record; a guardrail is bypassed; or lead time for workflow changes exceeds target for a month.
