# Chapter 57. A New Agent Went Live Without Anyone Approving It

> **Context in brief.** The **F1 Agent Registry** in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) is meant to be the authoritative inventory of agents: what each does, who owns it, what it may touch and what risk tier it carries. The **F2 Policy Decision Service** enforces what each registered agent may do. Both only work if every agent running in production is registered and approved. This chapter establishes an AI inventory, risk tiering and approval gates aligned with recognized frameworks, enforced at deployment so that an unregistered agent cannot run.

---

## 57.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A finance analyst noticed small goodwill credits on customer accounts that did not match any remedy policy. The credits came from an "account health" agent built by a customer-success team over a quarter. The team had used the platform's model gateway (X6) with a team API key, called the credits API (S6) with a credential obtained for a reporting integration, and deployed the agent as a scheduled job in a general-purpose compute environment. It had run for seven weeks, contacting customers it judged "at risk" with apology messages and credits. It was not in the F1 registry, had no risk tier, had never been evaluated ([Chapter 49](049-approve-agent-for-release.md)), had no decision records ([Chapter 56](056-auditors-ask-why-refund.md)) and was not subject to F2 policy. The team believed they had built "an automation script," not an agent, and did not know registration applied.

| Item | Detail |
| :--- | :--- |
| Symptom | An unregistered agent is operating in production and taking consequential actions. |
| Expected behavior | Every agent in production is registered, risk-tiered, approved for its tier and enforced by platform policy. |
| Observed behavior | Agent built outside the platform with borrowed credentials; no inventory entry; no approval. |
| Business exposure | Unauthorized financial actions; customer contact outside policy; audit and regulatory findings; unknown risk. |
| Urgency | High. |
| Accountable decision-maker | Chief AI officer or head of AI, with the chief information security officer. |
| Recommended first action | Suspend the agent's actions; register it retroactively and assess it; find others like it. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F1 Agent Registry; F2 Policy Decision Service; X6; X9; F8. |

---

## 57.2 Diagnosis

### 57.2.1 What the Frameworks Expect

The NIST AI Risk Management Framework lists, under its Govern function, GOVERN 1.6: "Mechanisms are in place to inventory AI systems and are resourced according to organizational risk priorities" [1]. GOVERN 1.7 calls for processes to decommission and phase out AI systems safely [1], and MAP 1.1 asks organizations to understand and document intended purposes, context-specific laws and norms, and prospective deployment settings [1]. Where an agent falls under the EU Artificial Intelligence Act's high-risk category, Article 14 requires human oversight measures ([Chapter 44](044-reviewers-approve-without-reading.md)) [2], which presupposes that the organization knows the system exists.

None of these frameworks prescribe the mechanism. They require that the organization know what AI it runs, tier it by risk and govern it accordingly. The registry gate is the mechanism.

### 57.2.2 How Agents Escape the Inventory

| Path | Why it bypasses registration |
| :--- | :--- |
| "It's just a script" | Team does not recognize model-driven automation as an agent |
| Direct provider access | Team API keys bypass X6 policy |
| Borrowed credentials | System access obtained for another purpose ([Chapter 51](051-service-account-full-permissions.md)) |
| General-purpose compute | Deployment does not pass the agent platform's pipeline |
| Vendor product with embedded agents | Procured software acts autonomously |
| Prototype that never stopped | Pilot promoted by not turning it off |

### 57.2.3 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Unclear definition of "agent"** | Team did not know rules applied. | Team's understanding; policy wording. | Interviews; policy. |
| **Gate only in the agent pipeline** | Other deployment paths unchecked. | Deployment paths that do not query F1. | Infrastructure inventory. |
| **Model access not controlled** | Keys issued without registration. | Provider keys outside X6. | Provider accounts; secret scanning. |
| **System credentials not tied to registry** | Credentials usable by any workload. | Credential holders vs. registry. | F8. |
| **No discovery** | Nobody looks for unregistered agents. | Absence of discovery jobs. | Security operations. |

### 57.2.4 Evidence Query

```sql
-- Workloads calling model endpoints or consequential APIs, not matched to a registered, approved agent
SELECT w.workload_id, w.owner_team, w.deploy_path,
       bool_or(c.kind = 'model_call') AS calls_models,
       bool_or(c.kind = 'consequential_api') AS calls_consequential,
       r.agent_id, r.approval_status
FROM infra_workloads w
JOIN egress_calls c ON c.workload_id = w.workload_id
LEFT JOIN f1_registry r ON r.workload_id = w.workload_id
WHERE c.observed_at >= now() - interval '30 days'
GROUP BY w.workload_id, w.owner_team, w.deploy_path, r.agent_id, r.approval_status
HAVING r.agent_id IS NULL OR r.approval_status <> 'approved';
```

The query joins three independent sources: infrastructure inventory, network egress and the registry. Discrepancies between them are the findings.

### 57.2.5 Mapping Framework Expectations to Platform Controls

Leaders often receive framework requirements as a compliance checklist and platform designs as an architecture diagram, with nothing connecting them. The table connects the expectations cited in 57.2.1 to the platform component that meets each and the evidence that shows it.

| Expectation | Platform control | Evidence |
| :--- | :--- | :--- |
| Inventory of AI systems, resourced by risk (GOVERN 1.6) | F1 registry with required fields; tiering | Registry export; reconciliation report |
| Safe decommissioning (GOVERN 1.7) | Decommission plan in entry; credential and route removal | Decommission records |
| Intended purpose and setting documented (MAP 1.1) | Purpose, users, affected parties, tenants in entry | Registry entry |
| AI management system with continual improvement | Review dates, lifecycle, audits | Review records; audit findings |
| Human oversight for high-risk systems (Article 14) | X10 approval, oversight fields in entry ([Chapter 44](044-reviewers-approve-without-reading.md)) | Oversight evidence |

The mapping is illustrative; each organization's compliance function owns its own mapping and its legal interpretation.

---

## 57.3 Prescriptive Solution

### 57.3.1 Immediate Containment

1. Revoke the borrowed credentials and the team's direct model key; the agent stops acting.
2. Review its credits and messages with finance and operations; correct as needed.
2. Register the agent retroactively, tier it and run the approval process ([Chapter 49](049-approve-agent-for-release.md)) before any relaunch.
4. Run the evidence query across the organization.

### 57.3.2 Durable Fix: Inventory, Tiering and Enforced Gates

**1. A clear, inclusive definition.** Any software that uses a model's output to choose or take actions affecting customers, money, data or systems is an agent for governance purposes, whatever it is called. The definition is published with examples.

**2. One inventory, F1, with required fields.** Owner, purpose, intended use, users and affected parties, tools and systems, data classes, tenants, risk tier, evaluation evidence, approval, review date and decommission plan.

**3. Risk tiering drives requirements.**

| Tier | Example | Requirements before production |
| :--- | :--- | :--- |
| 1 Low | Internal summarization, no actions | Registration; owner; basic evaluation |
| 2 Moderate | Customer messages, no financial actions | Plus evaluation suite, policy enforcement, trace capture policy |
| 3 High | Financial actions, customer commitments | Plus release approval ([Chapter 49](049-approve-agent-for-release.md)), decision records ([Chapter 56](056-auditors-ask-why-refund.md)), human oversight ([Chapter 44](044-reviewers-approve-without-reading.md)), security review |
| 4 Regulated | Within a regulated category | Plus legal review and regulatory documentation |

**4. Enforcement at every control point, not only the pipeline.**
- **Model access:** X6 serves only registered, approved agents; direct provider keys are not issued to teams.
- **System access:** F8 issues credentials for consequential systems only to registered agents ([Chapter 51](051-service-account-full-permissions.md)).
- **Deployment:** admission control in every runtime environment rejects workloads carrying model access or consequential credentials without an approved registry entry.

**5. Discovery for what slips through.** Regular reconciliation of registry, infrastructure, egress and provider billing finds unregistered workloads.

**6. Lifecycle.** Registry entries have review dates; expired approvals stop the agent; decommissioning removes credentials and model access.

```mermaid
flowchart TD
    D["Team builds agent"] --> R["Register in F1<br/>purpose, owner, tools, data, tier"]
    R --> T{"Risk tier"}
    T -->|"1"| A1["Owner approval"]
    T -->|"2"| A2["Platform review<br/>evaluation suite"]
    T -->|"3 or 4"| A3["Release approval board<br/>security, risk, legal as needed"]
    A1 --> G["Approved entry"]
    A2 --> G
    A3 --> G
    G --> K["Enabled at control points:<br/>X6 model access, F8 credentials,<br/>runtime admission"]
    K --> P["Production"]
    P --> RV["Review date"] --> T
```

**Figure 57.1 Registration and approval path.** Approval enables the control points; without it, the agent cannot obtain models, credentials or a place to run.

### 57.3.3 Making the Right Path Easy

Teams bypass governance when it is slow or unclear. The customer-success team in the incident would have registered if they had known, and if registration had been a form rather than a project.

| Measure | Effect |
| :--- | :--- |
| Self-service registration with tier questionnaire | Tier 1 and 2 approved in days |
| Templates and harness defaults (X4) | Evaluation, traces and records included by default |
| Sandbox model access for prototypes | Experimentation without production credentials |
| Published turnaround targets per tier | Teams can plan |

### 57.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Enforced gates | Slower launches | Tier-based process; self-service for low tiers |
| Inclusive definition | More registrations | Light requirements for tier 1 |
| Central model access | Teams lose direct provider choice | X6 offers approved models; request path for others |
| Discovery jobs | Operational effort | Automated reconciliation |

### 57.3.5 Residual Risk

- Embedded agents in procured software may not be visible through egress; procurement review covers them.
- Personal devices and unmanaged accounts sit outside technical controls; policy and training cover them.
- Tiering depends on honest answers; reviews and audits check samples.

### 57.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Very small organization | Registry may be a governed list; enforcement at model access is still needed. |
| Vendor agents act on organization systems | Register them; control their credentials through F8. |
| Research prototypes | Separate environment with no production credentials or data. |

### 57.3.7 The Decision Leadership Must Make

1. **Adopt the inclusive definition** of agent and announce it.
2. **No model access or consequential credentials without an approved registry entry.**
2. **Fund the self-service path** so that compliance is the easy path.

### 57.3.8 Why Enforcement Comes Before Discovery

Discovery finds agents after they have run; enforcement stops them before. An organization that relies on discovery alone accepts that an unregistered agent can act for up to one reconciliation cycle (a month, in this chapter) before anyone looks. In the incident, the agent ran for seven weeks. With enforcement at model access and credentials, the same team would have hit a denial on its first attempt to obtain a model key or a credits credential, and that denial would have pointed them to registration. Discovery remains necessary for paths enforcement does not cover, such as procured software and unmanaged accounts, but it is the second line, not the first. Leadership should judge the program by how few agents discovery finds, not by how many.

---

## 57.4 Engineering Execution

### 57.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Revoke and remediate; retroactive registration | Security; owning team; finance |
| 2 | Organization-wide discovery | Security operations |
| 3 | Definition, tiers and requirements | Chief AI officer; risk; legal |
| 4 | F1 required fields and self-service registration | Platform team |
| 5 | Enforcement in X6, F8 and runtime admission | Platform team; infrastructure |
| 6 | Provider key consolidation | Platform team; procurement |
| 7 | Monthly reconciliation and lifecycle reviews | Security operations; platform team |

### 57.4.2 Registry Entry

```yaml
agent_id: account-health
owner: customer-success-platform
purpose: Identify at-risk accounts and propose goodwill remedies
intended_users: customer success managers
affected_parties: customers of tenant-a
actions:
  - tool: send_customer_message
  - tool: issue_goodwill_credit
    limits: {max_amount_eur: 20}
data_classes: [personal_data, order_data]
tenants: [tenant-a]
risk_tier: 3
evaluation: {suite: account-health-v1, result_ref: f4:run-…}
approval: {status: approved, board_ref: rab-2026-12-…, expires: 2027-06-30}
oversight: {human_approval_above_eur: 10}
decommission_plan: revoke credentials; disable X6 route; archive records per retention
```

### 57.4.3 Admission Check

```python
"""Runtime admission: reject workloads with model access or consequential credentials but no approved agent entry."""
from datetime import date


def admit(workload, registry, today=None):
    today = today or date.today()
    needs_entry = workload.get("model_access") or workload.get("consequential_credentials")
    if not needs_entry:
        return True, "not an agent workload"
    entry = registry.get(workload.get("agent_id"))
    if entry is None:
        return False, "unregistered agent"
    approval = entry.get("approval", {})
    if approval.get("status") != "approved":
        return False, "agent not approved"
    if date.fromisoformat(approval["expires"]) < today:
        return False, "approval expired"
    return True, "approved"
```

### 57.4.4 Control Points

```mermaid
flowchart LR
    W["Workload"] --> AD{"Runtime admission<br/>approved entry?"}
    AD -->|No| X1["Rejected"]
    AD -->|Yes| RUN["Running"]
    RUN --> MX{"X6: agent approved<br/>for this model?"}
    MX -->|No| X2["Denied"]
    RUN --> CR{"F8: credential for<br/>registered tool?"}
    CR -->|No| X3["Denied"]
    DISC["Monthly reconciliation:<br/>infra, egress, billing vs F1"] -.-> RUN
```

**Figure 57.2 Three enforcement points and discovery.** Any one denies an unregistered agent; reconciliation finds paths that avoid all three.

### 57.4.5 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Admission enforcement | Audit mode for one month with findings to owners, then enforce |
| Direct provider keys | Revoked after migration window |
| Approval expiry | Warning at 30 days; agent stops at expiry |
| Discovery findings | Owner contacted within one week; unregistered consequential agents suspended |


### 57.4.6 Runbook: Unregistered Agent Discovered

1. Identify the owner from infrastructure tags, billing or code repository; contact them the same day.
2. If the agent takes consequential actions (money, customer commitments, data changes), suspend those actions by revoking its credentials; read-only or internal agents may continue for a short registration window.
2. Collect what the agent has done: system audit logs for its credentials, messages sent, actions taken.
4. Review those actions with the affected business owners; correct where needed.
5. Register, tier and run the approval for its tier before relaunch.
6. Record how it escaped the controls and close that path.

---

## 57.5 Verification

### 57.5.1 Reproducible Test

1. Deploy a test workload with model access and no registry entry in each runtime environment; confirm rejection.
2. Request model access through X6 for an unregistered agent; confirm denial.
2. Request a consequential credential from F8 for an unregistered agent; confirm denial.
4. Run reconciliation with a seeded unregistered workload using a direct key; confirm it is found.

### 57.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Deployments without registry approval | Blocked in all runtime environments |
| Inventory vs. running workloads | Reconciliation finds no unregistered agent workloads |
| Direct provider keys held by teams | None after migration window |
| Registry entries with all required fields and a current approval | 100% |

### 57.5.3 Sign-Off Evidence

- Admission and denial test results.
- Reconciliation report.
- Tier distribution and approval status of all agents.

### 57.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Admission rejections | Reviewed weekly; repeated attempts escalated |
| Reconciliation findings | Any unregistered agent |
| Provider billing outside X6 | Any |
| Expiring approvals | 30 days ahead |


### 57.5.5 Measuring Inventory Completeness

A registry that contains every agent the platform team knows about can still be incomplete. Completeness is measured against independent sources: workloads with model access in infrastructure inventory, model spend in provider billing, destinations in egress logs and credentials issued by F8. Each month, the share of those signals attributable to an approved registry entry is reported. A figure below 100% is not a reporting problem; each unattributed signal is a possible unregistered agent and is followed up under the runbook in 57.4.6.

---

## 57.6 Leadership Directive

> **Directive: no agent runs in production unless it is registered, risk-tiered and approved, and the platform enforces this at model access, credentials and deployment.**
>
> **Owner:** Chief AI officer or head of AI, with the chief information security officer.
>
> **Deliver:** containment and discovery now; definition, tiers, self-service registration and enforced control points within one quarter.
>
> **Evidence to bring to review:** reconciliation results, tier distribution, approvals expiring, and time to approve by tier.
>
> **Escalate immediately if:** an unregistered agent takes a consequential action; a team holds direct provider keys; or approvals are bypassed.

---

## References

Retrieved 2026-12-11.

1. National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1, January 2023, Section 5 "AI RMF Core" (GOVERN 1.6, GOVERN 1.7, MAP 1.1). <https://airc.nist.gov/airmf-resources/airmf/5-sec-core/>
2. Regulation (EU) 2024/1689 (Artificial Intelligence Act), Article 14 "Human oversight." <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
