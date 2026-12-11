# Chapter 49. Can We Approve This Agent for Release?

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **F1 Agent Registry** records every agent and version, and the **F4 Evaluation Service** produces the evidence that releases depend on. Chapters [40](040-cannot-tell-agent-better.md) to [48](048-complaints-metrics-fine.md) describe the pieces of that evidence. This chapter assembles them into a release quality bar per risk tier: what evidence is required, what thresholds apply, who signs off, and how the registry records the evidence package so that every release decision can be reconstructed later.

---

## 49.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The returns team asked to release a new agent that would decide return eligibility and issue return labels. In the release meeting, the workflow team showed an evaluation score of 93%. Customer operations asked about the escalation rate; nobody had it. Risk asked whether the agent had been tested for consistent treatment across customer segments; it had not. Security asked which tools it could call; the answer was "the same as the order exception agent," which included refund tools the returns agent did not need. The meeting ended without a decision. Two weeks later, under schedule pressure, the release was approved by email with a promise to "follow up on the open items."

Every release in the program had been negotiated this way. Some went out with thorough evidence; others with very little. Nobody could say, for any given agent in production, what evidence had supported its release.

| Item | Detail |
| :--- | :--- |
| Symptom | No agreed quality bar; releases negotiated case by case; evidence inconsistent and unrecorded. |
| Expected behavior | A release checklist with thresholds per risk tier is applied to every release; the registry records the evidence package and sign-offs. |
| Observed behavior | Ad hoc evidence; approvals by email; open items never closed. |
| Business exposure | Under-tested agents in production; inconsistent risk posture; inability to show auditors or regulators why an agent was released. |
| Urgency | High, growing with the number of agents ([Chapter 94](094-two-hundred-agents-which-versions.md)). |
| Accountable decision-maker | Head of AI (or chief AI officer), with the chief risk officer. |
| Recommended first action | Adopt a tiered release checklist and apply it retroactively to agents in production, starting with the highest tier. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F4 Evaluation Service; F1 Agent Registry; F3 Release and Configuration Service; F2 Policy Decision Service. |

---

## 49.2 Diagnosis

### 49.2.1 Why Negotiated Releases Fail

| Pattern | Consequence |
| :--- | :--- |
| Evidence chosen by the presenting team | Teams show what flatters the release |
| Questions raised in the meeting, not in advance | Missing evidence discovered too late |
| No thresholds | Every number is debatable |
| Approval by email with open items | Conditions forgotten after release |
| No record of evidence | Audits and incident reviews cannot reconstruct the decision ([Chapter 56](056-auditors-ask-why-refund.md)) |

### 49.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No risk tiering** | All agents treated the same, so the bar is either too high or too low. | No tier field in F1. | F1. |
| **No checklist** | Evidence requirements unwritten. | Absence of a release standard. | Governance documents. |
| **No thresholds** | Evidence without pass criteria. | Release records lack thresholds. | Release records. |
| **No registry evidence package** | Decisions not stored with their evidence. | F1 entries lack evidence links. | F1. |
| **Schedule pressure overrides** | Approvals bypass process under deadlines. | Approvals with open conditions. | Email and meeting records. |

### 49.2.3 Inventory Query

```sql
-- Agents in production and the evidence recorded for their current version
SELECT a.agent_id, a.current_version, a.risk_tier,
       e.eval_report_id IS NOT NULL AS has_eval,
       e.online_comparison_id IS NOT NULL AS has_online,
       e.disparity_report_id IS NOT NULL AS has_fairness,
       e.security_review_id IS NOT NULL AS has_security,
       array_length(s.signers, 1) AS signoffs
FROM f1_agents a
LEFT JOIN f1_release_evidence e ON e.agent_id = a.agent_id AND e.version = a.current_version
LEFT JOIN f1_signoffs s ON s.agent_id = a.agent_id AND s.version = a.current_version
WHERE a.status = 'production'
ORDER BY a.risk_tier NULLS FIRST, a.agent_id;
```

Agents with a null tier or missing evidence are the retroactive review list.

### 49.2.4 What the Returns Release Should Have Looked Like

Each question raised in the meeting maps to an item on a tier 1 checklist. Had the checklist existed, the questions would have been answered before the meeting, or the meeting would not have been scheduled.

| Question raised | Checklist item | Evidence that answers it |
| :--- | :--- | :--- |
| "What is the escalation rate?" | Escalation calibration and capacity check | Reliability diagram, capture curve, escalations per minute vs. reviewer capacity ([Chapter 46](046-confident-and-wrong.md)) |
| "Is treatment consistent across segments?" | Fairness | Attribute policy, counterfactual flip rates, sign-off ([Chapter 45](045-segments-get-worse-remedies.md)) |
| "Which tools can it call?" | Least privilege | Tool list with justification; refund tools removed ([Chapter 51](051-service-account-full-permissions.md)) |
| "Is 93% good?" | Thresholds and online comparison | Score by slice with intervals on a versioned set; planned online comparison (Chapters [40](040-cannot-tell-agent-better.md), [42](042-offline-improved-resolution-fell.md)) |

The checklist turns a debate into a status check: each item is complete, pending under an enforced condition, or missing.


---

## 49.3 Prescriptive Solution

### 49.3.1 Immediate Containment

1. Classify every production agent into a risk tier.
2. For tier 1 agents, assemble the evidence package within an agreed period; restrict any agent that cannot meet the bar (for example, lower its authority limits or add mandatory review) until it does.
3. Close the returns agent's open items before it goes beyond a canary.

### 49.3.2 Durable Fix: Tiered Release Bar With a Recorded Evidence Package

**1. Risk tiers by consequence.** Tiers are defined by what the agent can do and to whom, not by how sophisticated it is.

| Tier | Definition | Examples |
| :--- | :--- | :--- |
| Tier 1 | Takes or recommends actions with financial, legal or irreversible consequences for customers, or acts above authority limits with approval | Remedy decisions, cancellations, eligibility decisions |
| Tier 2 | Takes reversible actions or communicates with customers within templates and policy limits | Notifications, rebooking within policy, return labels under a value limit |
| Tier 3 | Internal assistance with no direct customer effect | Summaries for staff, internal triage |

**2. A checklist per tier.** Each tier requires specific evidence with thresholds, drawn from the chapters of this book.

**3. Thresholds set in advance.** The workflow owner proposes thresholds; the head of AI and the chief risk officer approve them for each tier. Thresholds are revisited annually or after incidents.

**4. The registry holds the evidence package.** F1 records, for each agent version: tier, evidence documents with versions (evaluation set, judge, calibration), results against thresholds, conditions, and sign-offs. F3 refuses to release a version without a complete package for its tier.

**5. Conditional releases have enforced conditions.** A release can carry conditions (for example, "canary only until the online comparison completes"). Conditions are recorded as machine-checkable constraints in F3 and F2 (traffic share, authority limits, mandatory review), not as promises.

**6. Retroactive application.** Agents already in production are brought under the bar, starting with tier 1.

```mermaid
flowchart TD
    REQ["Release request<br/>(agent, version, tier)"] --> CHK["Checklist for tier"]
    CHK --> EV["Evidence assembled by F4 and teams"]
    EV --> THR{"All thresholds met?"}
    THR -- "no" --> COND{"Conditional release<br/>acceptable?"}
    COND -- "no" --> REJ["Not released"]
    COND -- "yes" --> CONS["Conditions encoded in F3/F2<br/>(traffic share, limits, review)"]
    THR -- "yes" --> SIGN["Sign-offs per tier"]
    CONS --> SIGN
    SIGN --> REG["F1 evidence package recorded"]
    REG --> F3["F3 release (refuses if package incomplete)"]
```

**Figure 49.1 Release decision flow.** The registry, not a meeting, holds the decision and its evidence.

### 49.3.3 Release Checklist by Tier

| Evidence | Tier 1 | Tier 2 | Tier 3 | Chapter |
| :--- | :--- | :--- | :--- | :--- |
| Expert-labeled, versioned evaluation set with coverage and agreement | Required | Required | Recommended | 40 |
| End-to-end outcome and trajectory evaluation | Required | Required | Not required | 43 |
| Protected-slice regression gate and severe-error set | Required, zero severe errors | Required | Smoke test | 20 |
| Judge calibration (if judges used) | Required | Required | Not required | 41 |
| Online comparison on correct resolution within deadline | Required | Required for customer-facing | Not required | 42 |
| Fairness: attribute policy, counterfactual tests, sign-off | Required | Required if remedies or eligibility vary | Not required | 45 |
| Escalation signal calibration and capacity check | Required | Required if escalation used | Not required | 46 |
| Novelty detection test | Required | Recommended | Not required | 47 |
| Outcome-linked monitoring in place | Required | Required | Not required | 48 |
| Tool permissions least privilege; destructive tools two-phase | Required | Required | Required | 31, 51 |
| Security review (injection, data handling) | Required | Required | Required, lighter | Part VII |
| Degradation modes declared | Required | Required | Not required | 24 |
| Budgets and loop guards | Required | Required | Required | 26 |
| Reviewer oversight tested (seeded catch rate) | Required if approvals used | Not required | Not required | 44 |
| Rollback tested | Required | Required | Recommended | 93 |

### 49.3.4 Sign-Offs by Tier

| Tier | Sign-offs |
| :--- | :--- |
| Tier 1 | Workflow owner; head of AI; chief risk officer (or delegate); security; legal counsel where fairness or regulation applies |
| Tier 2 | Workflow owner; head of AI delegate; security |
| Tier 3 | Workflow owner; platform team |

### 49.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Slower first releases | Tier 1 evidence takes weeks | Platform automation produces most evidence; reuse across versions |
| Process overhead for small changes | Every version needs a package | Packages for minor versions reuse unchanged evidence with automated re-runs |
| Rigid thresholds | Some good releases fail on a narrow miss | Conditional release path with enforced conditions |
| Retroactive work | Existing agents need packages | Prioritize by tier and volume |

### 49.3.6 Residual Risk

- Evidence measures known risks; new risk classes need new checklist items.
- Thresholds can be gamed by narrow optimization ([Chapter 41](041-judge-agrees-with-itself.md)); held-out sets and online comparisons limit this.
- Sign-offs can become formalities like approvals ([Chapter 44](044-reviewers-approve-without-reading.md)); periodic audit of release decisions against outcomes keeps them honest.

### 49.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Regulated use (for example, a high-risk system under applicable law) | Checklist extended to regulatory requirements; legal sign-off mandatory. |
| Emergency fix for a severe error | Expedited path ([Chapter 20](020-prompt-edit-broke-forty.md)) with post-release completion of the package within a fixed period. |
| Experimental agent in a sandbox with no customer exposure | Tier 3 or sandbox status; no production traffic. |

### 49.3.8 The Decision Leadership Must Make

1. **Approve the tiers, checklists, thresholds and sign-offs.**
2. **Mandate that F3 refuses releases** without a complete package.
3. **Commit to retroactive application** for agents already in production.

---

## 49.4 Engineering Execution

### 49.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Tier all production agents | Head of AI with workflow owners |
| 2 | Checklist and thresholds approved | Head of AI; chief risk officer |
| 3 | Evidence package schema in F1 | Platform team |
| 4 | F3 release check against package completeness | Platform team |
| 5 | Automated evidence generation in F4 | Platform team; evaluation lead |
| 6 | Conditional release constraints in F3 and F2 | Platform team |
| 7 | Retroactive packages for tier 1 | Workflow teams |

### 49.4.2 Evidence Package

```yaml
# F1 evidence package (illustrative)
agent: returns-eligibility
version: 1.0.0
risk_tier: 1
evidence:
  eval_set: {name: returns-e2e, version: v3, coverage_report: rpt-401, kappa_remedy: 0.79}
  end_to_end: {report: rpt-402, pass_rate: 0.94, threshold: 0.92, severe_errors: 0}
  regression_gate: {report: rpt-403, protected_slices_regressed: 0}
  online_comparison: {report: rpt-410, status: pending}
  fairness: {attribute_policy: ap-returns-1, counterfactual_report: rpt-405, max_flip_upper: 0.008, threshold: 0.01}
  escalation: {signal: composite-err@1, ece: 0.024, capture_at_10pct: 0.58, capacity_check: rpt-406}
  novelty: {report: rpt-407, held_out_detect: 0.91, over_escalation: 0.009}
  security: {review: sec-118, tools: [returns.create_label, returns.check_eligibility, notification.send]}
  degradation: {declared: true}
  budgets: {declared: true}
  rollback_test: rpt-409
conditions:
  - type: traffic_share
    max: 0.10
    until: online_comparison.status == passed
  - type: authority_limit
    max_order_value_minor: 20000
signoffs:
  - {role: workflow_owner, at: 2026-12-10}
  - {role: head_of_ai, at: 2026-12-10}
  - {role: chief_risk_officer_delegate, at: 2026-12-11}
  - {role: security, at: 2026-12-09}
```

### 49.4.3 Release Check

```python
"""F3 release check: package completeness and thresholds for the agent's tier."""

REQUIRED = {
    1: ["eval_set", "end_to_end", "regression_gate", "online_comparison", "fairness",
        "escalation", "novelty", "security", "degradation", "budgets", "rollback_test"],
    2: ["eval_set", "end_to_end", "regression_gate", "security", "degradation", "budgets", "rollback_test"],
    3: ["security", "budgets"],
}
SIGNERS = {1: {"workflow_owner", "head_of_ai", "chief_risk_officer_delegate", "security"},
           2: {"workflow_owner", "head_of_ai_delegate", "security"},
           3: {"workflow_owner", "platform_team"}}


def release_check(pkg):
    tier = pkg["risk_tier"]
    missing = [k for k in REQUIRED[tier] if k not in pkg["evidence"]]
    signed = {s["role"] for s in pkg.get("signoffs", [])}
    missing_signers = sorted(SIGNERS[tier] - signed)
    pending = [k for k, v in pkg["evidence"].items() if isinstance(v, dict) and v.get("status") == "pending"]
    conditions_cover_pending = all(
        any(c.get("until", "").startswith(p) for c in pkg.get("conditions", [])) for p in pending)
    ok = not missing and not missing_signers and conditions_cover_pending
    return {"release_allowed": ok, "missing_evidence": missing,
            "missing_signoffs": missing_signers, "pending_without_condition": [] if conditions_cover_pending else pending}
```

Pending evidence is allowed only if a condition restricts the release until it completes, which is how the canary-before-online-comparison pattern is enforced.

### 49.4.4 Rollout Controls and Recovery

```mermaid
sequenceDiagram
    autonumber
    participant WT as Workflow team
    participant F4 as F4 Evaluation
    participant F1 as F1 Registry
    participant SO as Sign-off holders
    participant F3 as F3 Release

    WT->>F4: request evidence runs for version
    F4-->>F1: reports attached to package
    WT->>F1: conditions, security review
    F1->>SO: package ready for sign-off
    SO-->>F1: sign-offs
    WT->>F3: release request
    F3->>F1: release_check
    F1-->>F3: allowed with conditions
    F3->>F3: release with traffic and authority limits
```

**Figure 49.2 Release with a recorded package.**

| Control | Setting |
| :--- | :--- |
| Releases without complete package | Refused by F3 |
| Conditions | Enforced in F3 and F2; lifted only by evidence status change |
| Retroactive packages | Tier 1 within one quarter; tier 2 within two |
| Audit | Quarterly sample of releases compared with post-release outcomes |

### 49.4.5 Reusing Evidence Across Versions

Most releases are minor: an instruction refinement, a context recipe tweak. Requiring a full package from scratch would push teams toward fewer, larger releases, which are riskier. The registry therefore allows evidence reuse with rules.

| Change type | Evidence that must be re-run | Evidence that may be reused |
| :--- | :--- | :--- |
| Instructions or context recipe | Regression gate, end-to-end, counterfactual tests, escalation calibration check | Security review, degradation declaration |
| Model change ([Chapter 21](021-provider-updated-model.md)) | Everything except security review of unchanged tools | Security review |
| Tool added | Security review, tool selection evaluation ([Chapter 31](031-tool-description-misled-model.md)), end-to-end | Fairness if decision inputs unchanged |
| Threshold or budget change | Capacity check; end-to-end | Fairness, security |

Reuse is recorded explicitly in the package ("reused from version 1.2.0, report rpt-…"), so an auditor sees which evidence applies to which version.


---

## 49.5 Verification

### 49.5.1 Reproducible Test

1. **Refusal test:** submit a tier 1 release with missing fairness evidence; F3 refuses and names the gap.
2. **Condition enforcement:** release with a pending online comparison; traffic share above the condition's maximum is refused.
3. **Reconstruction:** for a released version, an auditor can retrieve every evidence document and sign-off from F1 alone.

### 49.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Production agents with a tier | 100% |
| Production agent versions with complete package for their tier | 100% (tier 1 first) |
| Releases bypassing F3 check | Zero |
| Conditions enforced in configuration | 100% |
| Release decisions reconstructable from F1 | 100% in audit sample |

### 49.5.3 Sign-Off Evidence

- Tiering of all production agents.
- Approved checklists, thresholds and sign-off matrix.
- Audit of release decisions against packages.

### 49.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Agents without packages | Any in production |
| Conditions unresolved beyond expected time | Pending evidence stalled |
| Incidents on recently released versions | Review whether the checklist missed a risk |

---

## 49.6 Leadership Directive

> **Directive: release agents against a written bar for their risk tier, with evidence recorded in the registry, and let the release system refuse anything less.**
>
> **Owner:** Head of AI, with the chief risk officer.
>
> **Deliver:** tiering of all production agents and approved checklists now; evidence package schema, F3 enforcement, conditional releases and retroactive packages for tier 1 within one quarter.
>
> **Evidence to bring to review:** package completeness by tier, refused releases and reasons, and the audit of release decisions against outcomes.
>
> **Escalate immediately if:** any release bypasses the check; a tier 1 agent operates without a complete package beyond the retroactive deadline; or conditions are lifted without the evidence that should lift them.
