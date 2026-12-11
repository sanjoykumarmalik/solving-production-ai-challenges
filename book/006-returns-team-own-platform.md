# Chapter 6. The Returns Team Wants Its Own Platform

> **Context in brief.** [Chapter 1](001-enterprise-agent-fleet-platform.md) introduced returns resolution as the second workflow, to test which capabilities of the Enterprise Agent Fleet Platform are reusable ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.2.5). This chapter takes up the moment that test becomes political: the returns team proposes building, or forking, its own platform. It decides which capabilities are platform contracts and which are workflow-owned extensions. It changes **F1 Agent Registry** (onboarding), the platform contracts **K1–K8** (extension points), and the operating model between the platform team and workflow teams. It is the gate from Stage 2 to Stage 3 ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.13).

---

## 6.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The returns team spent six weeks trying to bring returns resolution onto the platform. They hit four obstacles. The policy decision service (F2) could not express a rule that depends on an item's inspection grade. The case contract (K1) assumed a deadline measured in hours, while returns have service levels measured in days. The approval service (X10) had no way to show a reviewer a photograph of a returned item. And three platform change requests had been waiting in the platform team's backlog for over a month. The returns lead presented a proposal to leadership: copy the platform's code into the returns team's repository, adapt it, and run it independently.

| Item | Detail |
| :--- | :--- |
| Symptom | A second workflow team proposes forking the platform because shared components do not fit its needs and platform changes are slow. |
| Expected behavior | A new workflow reaches production by using published contracts and extension points, and requests contract changes through a process with a predictable lead time. |
| Observed behavior | Contracts lack extension points the returns workflow needs; platform change requests have no service level; the cheapest path for the returns team appears to be a fork. |
| Business exposure | A fork duplicates the controls the platform provides: authority enforcement ([Chapter 3](003-credit-nobody-authorized.md)), subject ownership ([Chapter 5](005-two-workflows-same-order.md)), idempotent commits ([Chapter 28](028-timeout-after-booking-retry.md)), audit records ([Chapter 56](056-auditors-ask-why-refund.md)). Each control then has two implementations, two sets of defects, and two audits. The returns workflow carries material fraud exposure ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.2), which raises the cost of weaker controls. |
| Urgency | Medium. The decision shapes every later workflow. |
| Accountable decision-maker | The executive who owns both the platform and the workflow teams' delivery (often the CTO or Head of AI). |
| Recommended first action | Do not approve the fork. Commission a two-week gap analysis that classifies each obstacle as a missing extension point, a contract defect, or a genuine platform non-goal, with a delivery date for each. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F1 Agent Registry and Catalog; platform contracts K1–K8; F2 Policy Decision Service; X10 Human Review and Approval Service; operating model and ownership boundaries ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.12). |

---

## 6.2 Diagnosis

### 6.2.1 Four Kinds of Obstacle

The returns team's obstacles are real. The diagnosis must decide what kind each one is, because each kind has a different remedy.

| Kind | Definition | Remedy |
| :--- | :--- | :--- |
| **Missing extension point** | The platform's contract is sound, but it offers no supported way for a workflow to add something workflow-specific. | Add the extension point to the contract. |
| **Contract defect** | The contract encodes an assumption specific to the first workflow (for example, deadlines in hours). | Generalize the contract in a new version, with migration. |
| **Platform non-goal** | The need is genuinely workflow-specific and should never be in the platform (for example, a returns fraud score). | Workflow team builds it as a workflow-owned component that integrates through existing contracts (usually as a tool behind X9). |
| **Delivery bottleneck** | The contract is fine or easily fixed, but the platform team cannot deliver changes fast enough. | Change the operating model ([Chapter 95](095-platform-team-bottleneck.md)): service levels for contract changes, contribution paths, and capacity. |

### 6.2.2 Classifying the Obstacles

| Obstacle | Initial hypothesis | Distinguishing evidence | Classification |
| :--- | :--- | :--- | :--- |
| F2 cannot express rules on inspection grade | Contract defect or missing extension | Does K4 allow workflow-defined attributes with declared types? If attributes are a fixed list from the first workflow, it is a defect. | Missing extension point: workflow-declared attribute schemas in K4 |
| K1 assumes hour-scale deadlines | Contract defect | K1 deadline field type, X2 timer limits, and SLO definitions all assume hours | Contract defect: generalize deadline and service-level model |
| X10 cannot show item photographs | Missing extension point | Does K8 allow workflow-defined evidence renderers? | Missing extension point: typed evidence attachments with renderers |
| Returns fraud scoring | Platform non-goal | Is the capability useful to any other workflow? Is it domain logic? | Non-goal: workflow-owned tool registered in X9 |
| Change requests waiting over a month | Delivery bottleneck | Platform change lead time distribution; share of requests blocked on platform capacity versus design questions | Delivery bottleneck |

The evidence to make these classifications is mostly documentary: the contract definitions in the platform repository, the change request history, and a short **onboarding spike** in which a returns engineer and a platform engineer pair to implement one returns case end to end against the current contracts, logging every point of friction.

### 6.2.3 Why Forks Look Cheap

A fork looks cheap because its costs arrive later and land on other people.

```mermaid
flowchart LR
    subgraph NOW["Visible at decision time"]
        N1["Returns team unblocked<br/>within weeks"]
        N2["No dependency on<br/>platform backlog"]
    end
    subgraph LATER["Arrives over the following quarters"]
        L1["Second implementation of<br/>authority enforcement (Ch 3)"]
        L2["Second implementation of<br/>idempotent commits (Ch 28)"]
        L3["Second audit trail<br/>for auditors to examine (Ch 56)"]
        L4["Subject conflicts between<br/>forked and main platform (Ch 5)"]
        L5["Security fixes applied<br/>twice, or once"]
        L6["Two capacity models,<br/>two on-call rotations"]
        L7["Cost attribution<br/>split across systems (Ch 98)"]
    end
    NOW --> LATER
```

**Figure 6.1 Costs of a fork by when they become visible.**

Subject conflicts deserve particular attention. Returns and delay resolution both act on orders. [Chapter 5](005-two-workflows-same-order.md)'s subject claims only work if both workflows consult the same registry. A forked returns platform with its own orchestrator cannot participate in claims without a cross-platform coordination mechanism, which is harder to build than the extension points the fork was meant to avoid.

---

## 6.3 Prescriptive Solution

### 6.3.1 Immediate Containment

1. **Decline the fork** and say why in terms of the controls it would duplicate, not in terms of platform ownership.
2. **Unblock the returns team now** on the delivery bottleneck: assign a platform engineer to the returns team for the duration of onboarding, with authority to change contracts within the process below.
3. **Fix the three waiting change requests** or explain, within one week, why each is a non-goal.

### 6.3.2 Durable Fix: An Explicit Platform Boundary With Extension Points

The durable fix states what the platform provides, what workflows provide, and how each workflow extends the platform without changing it.

**Table 6.1 The platform boundary**

| Capability | Platform provides (contract) | Workflow provides (extension) |
| :--- | :--- | :--- |
| Case lifecycle and subjects | K1 with subject declaration, generalized deadline and service-level model | Subject types, priorities, deadlines, precedence rules ([Chapter 5](005-two-workflows-same-order.md)) |
| Durable orchestration | X2 engine, timers, signals, compensation primitives | Workflow definitions and signal handlers |
| Agent execution | X3 runtime, X5 environment, budgets, checkpointing | Harnesses (X4): instructions, context recipes, schemas, guardrails |
| Model access | X6 routes, fallbacks, quotas | Route choices per task within approved catalog |
| Context and retrieval | X7 service, entitlement filtering, effective dating | Corpora and context recipes |
| Memory | X8 scopes and write policy | What to remember, within policy |
| Tools | X9 gateway, K2 contract, idempotency, authorization, quotas | Domain tool adapters and contracts (registered, reviewed) |
| Policy | F2 engine, K4 with workflow-declared attribute schemas | Policy rules and authority tiers (approved by risk and compliance) |
| Human approval | X10 queues, K8 with typed evidence attachments and renderers | Approval rules, evidence to display, renderers for domain evidence |
| Evaluation | F4 runner, judges framework, gates | Evaluation sets, judges, thresholds |
| Telemetry and records | F5, F6, K6, K3 | Domain attributes (namespaced) |
| Cost | F7 attribution | Business value measures ([Chapter 102](102-is-the-agent-fleet-worth-it.md)) |
| Registry and release | F1, F3 | Bundle content, risk tier proposal |

The rule that decides where a new capability belongs:

```mermaid
flowchart TD
    Q["A workflow needs<br/>capability C"] --> Q1{"Is C a control the business<br/>needs to be identical across<br/>workflows? (authority, audit,<br/>idempotency, isolation, residency)"}
    Q1 -- "yes" --> P["Platform capability.<br/>Extend contract if needed."]
    Q1 -- "no" --> Q2{"Will two or more workflows<br/>need C within a year,<br/>in the same form?"}
    Q2 -- "yes" --> P
    Q2 -- "no" --> Q3{"Can C be built by the workflow<br/>through existing contracts<br/>(tool behind X9, harness content,<br/>policy rules, renderer)?"}
    Q3 -- "yes" --> W["Workflow-owned extension"]
    Q3 -- "no" --> EP["Missing extension point.<br/>Platform adds the extension point,<br/>workflow builds C on it."]
```

**Figure 6.2 Deciding whether a capability belongs to the platform or the workflow.** Controls are always platform capabilities, because their value comes from being uniform.

**The contract change process.** Workflows will keep finding contract defects. The process for changing contracts needs a service level as much as any production system does.

| Element | Rule |
| :--- | :--- |
| Request | A short written proposal: need, proposed contract change, compatibility impact, workflows affected |
| Triage | Platform team classifies (extension point, defect, non-goal) within an agreed number of working days |
| Contribution | Workflow engineers may implement contract changes in the platform repository, reviewed by platform owners, so delivery is not limited to platform team capacity |
| Compatibility | Contract changes are additive within a major version; breaking changes get a new version and a migration plan ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.7) |
| Qualification | Every platform change runs every registered workflow's contract and evaluation suites ([Chapter 96](096-platform-upgrade-every-team-retests.md)) |

### 6.3.3 Applying It to Returns

| Obstacle | Resolution | Owner |
| :--- | :--- | :--- |
| Inspection grade in policy rules | K4 gains workflow-declared attribute schemas: a workflow registers typed attributes (for example, `inspection_grade: enum[A, B, C, unsellable]`); F2 validates requests against them | Platform team, with returns engineer contributing |
| Day-scale deadlines | K1 deadline model generalized to a service-level reference (absolute deadline plus calendar and business-hours rules); X2 timers verified for multi-day waits ([Chapter 63](063-fifty-thousand-workflows-waiting.md)) | Platform team |
| Item photographs in approvals | K8 gains typed evidence attachments with registered renderers; returns registers an image renderer with access controlled by X7 entitlements ([Chapter 14](014-retrieval-ignored-permissions.md)) | Platform team for the extension point; returns team for the renderer |
| Fraud scoring | Workflow-owned scoring service registered as a read tool in X9; its score becomes an attribute in F2 policy | Returns team |
| Change lead time | Embedded platform engineer during onboarding; contract change service level; contribution path | Platform leadership |

### 6.3.4 Trade-offs

| Trade-off | Consequence |
| :--- | :--- |
| Contract generalization takes time | The first workflow's simple contracts become more abstract; every change must preserve compatibility for the first workflow |
| Platform team accepts contributions | Review load rises; contributors need onboarding; but delivery capacity is no longer a single team's |
| Workflow teams accept platform controls | Returns gives up the ability to bypass F2, X9, or claims for speed; in return it inherits audited controls it does not have to build |
| Extension points are surface area | Each extension point is a contract that must be maintained and secured (for example, renderers that display images need isolation) |

### 6.3.5 Residual Risk

- Extension points can be used to smuggle control logic into workflows (for example, a renderer that also makes decisions). Review of extensions must check that controls stay on the platform side.
- A workflow with genuinely different non-functional requirements (for example, strict real-time latency) may not fit the platform's execution plane. That is a legitimate reason to run a separate execution plane, which should still use the fleet plane (F1–F8) so that controls, records, and cost remain uniform.

### 6.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| The returns workflow shares no subjects and no committing systems with other workflows | A separate execution plane becomes less risky; still require fleet-plane registration, policy, records, and cost attribution. |
| The platform team cannot commit to a contract change service level | The organization does not yet have a platform, only a shared codebase. Fund platform capacity before onboarding more workflows. |
| Regulatory separation is required between business units | Separate execution planes with dedicated isolation tier ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.8) under the same contracts, not a fork. |

### 6.3.7 The Decision Leadership Must Make

1. **Rule on the fork:** no forks of platform controls; separate execution planes only under the conditions above and only on the same fleet plane.
2. **Fund the boundary:** approve the contract changes for returns and a platform engineer embedded in onboarding.
3. **Set the contract change service level** and approve the contribution path.

---

## 6.4 Engineering Execution

### 6.4.1 Onboarding Sequence

```mermaid
sequenceDiagram
    autonumber
    participant RT as Returns team
    participant PT as Platform team
    participant RC as Risk and compliance
    participant F1 as F1 Registry
    participant F3 as F3 Release
    participant F4 as F4 Evaluation

    RT->>PT: onboarding request (subjects, tools, policies, evidence types)
    PT->>RT: gap analysis within agreed days (extension, defect, non-goal)
    par contract changes
        PT->>PT: K4 attribute schemas, K1 deadline model, K8 attachments
        RT->>PT: contributed changes for review
    and workflow build
        RT->>RT: workflow definition, harnesses, tool adapters, renderers
        RT->>RC: authority tiers for refunds and dispositions
        RC-->>RT: approved policy rules (effective-dated)
    end
    RT->>F1: register workflow (subjects, risk tier proposal, owners)
    RC-->>F1: risk tier approved
    RT->>F4: evaluation set and gates
    PT->>F4: qualification of contract changes against all workflows
    RT->>F3: first bundle, shadow mode
    F3-->>RT: canary by tenant after gates pass
```

**Figure 6.3 Onboarding a workflow through contracts.**

### 6.4.2 Contract Change Examples

```yaml
# K4 extension: workflow-declared attribute schema (registered by the returns workflow)
attribute_schema:
  workflow: returns-resolution
  version: 1
  attributes:
    inspection_grade: { type: enum, values: [A, B, C, unsellable], source: tool:returns.inspection_result }
    fraud_score_band: { type: enum, values: [low, medium, high], source: tool:returns.fraud_score }
    days_since_delivery: { type: integer, source: derived }
  pii: false
```

```yaml
# K8 extension: typed evidence attachment with a registered renderer
evidence_attachment_types:
  - type: item_photo
    registered_by: returns-resolution
    renderer: renderers/returns/item-photo@2
    storage: tenant_scoped_object_store
    access: x7_entitlement_check          # reviewer must be entitled to the case
    retention: per_returns_policy
```

### 6.4.3 Onboarding Checklist

| Item | Required evidence |
| :--- | :--- |
| Subjects declared and precedence rules agreed with every workflow sharing them | Signed precedence policy ([Chapter 5](005-two-workflows-same-order.md)) |
| Every committing tool has K2 contract with side-effect class, idempotency key, reconciliation query | Tool inventory |
| Authority tiers in F2 with policy tests | Policy test results, risk and compliance approval ([Chapter 3](003-credit-nobody-authorized.md)) |
| Evaluation set and release gate | F4 configuration and baseline (Chapters [40](040-cannot-tell-agent-better.md), [49](049-approve-agent-for-release.md)) |
| Decision records complete | Sample K3 records from shadow |
| Cost attribution | F7 report for shadow period |
| Registry entry with owners and risk tier | F1 record |

### 6.4.4 Rollout and Recovery

Returns runs in shadow mode against live returns requests, with existing manual processing as the incumbent, exactly as [Chapter 2](002-demo-agent-replace-workflow.md) prescribes for any new executor. Contract changes are qualified against the order exception workflow's suites before release; if a contract change regresses the first workflow, it is rolled back as part of the platform bundle ([Chapter 93](093-rollback-prompt-not-behavior.md)), and returns onboarding waits.

---

## 6.5 Verification

### 6.5.1 Reproducible Test

The test of reusability is the onboarding itself, measured:

1. **Fork check:** returns reaches production with zero copied platform code. Verified by repository analysis: the returns repository contains workflow definitions, harnesses, adapters, renderers, policies, and evaluation sets, and depends on platform contracts by version.
2. **Control check:** every returns commit in shadow and canary passed X9 with an F2 decision, held a subject claim, and produced a K3 record.
3. **Regression check:** order exception evaluation suites pass on every platform version that includes returns-driven contract changes.

### 6.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Platform code copied into workflow repositories | None |
| Returns commits with F2 decision, subject claim, and K3 record | 100% |
| Order exception workflow quality after contract changes | No regression at the release gate |
| Contract change lead time | Within the agreed service level for 90% of requests over the onboarding period |
| Onboarding lead time | Recorded against target, to calibrate the next workflow's onboarding |

### 6.5.3 Sign-Off Evidence

- Gap analysis with classification and outcome for each obstacle.
- Repository analysis showing no fork.
- Control coverage report from F6 and X9 audit for the returns canary.
- Order exception regression results for each contract change.
- Returns business acceptance against its own criteria ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.2), verified in S8 and S6.

### 6.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Contract change requests by age | Any request beyond service level |
| Workflow commits outside X9 | Any occurrence |
| Extension usage review | Quarterly review that extensions contain no control logic |
| Onboarding lead time per new workflow | Trend reviewed by leadership |

---

## 6.6 Leadership Directive

> **Directive: one platform for controls; workflows extend it, they do not copy it.**
>
> **Owner:** Head of platform engineering, with the returns workflow lead.
>
> **Deliver:**
> 1. Within two weeks: a gap analysis classifying every returns obstacle and a dated plan for each.
> 2. Within one quarter: the contract extensions returns needs, a contract change service level, and a contribution path for workflow engineers.
> 3. Returns in production using only published contracts and extension points.
>
> **Evidence to bring to review:** the gap analysis, contract change lead times, repository analysis showing no fork, and control coverage for returns commits.
>
> **Escalate immediately if:** any team proposes a second implementation of authority enforcement, idempotent commits, subject claims, or audit records; or contract change requests exceed the service level for two consecutive review periods.
