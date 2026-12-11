# Chapter 90. Who Declares an AI Incident, and What Counts as One?

> **Context in brief.** Chapters [85](085-cannot-reconstruct-what-agent-did.md) to [89](089-one-tenant-reports-bad-decisions.md) built the evidence and alerts that reveal quality problems in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)). This chapter decides what happens next: when a quality, safety or fairness event becomes an incident, who declares it, how severe it is, who leads, and who must be told. [Chapter 1](001-enterprise-agent-fleet-platform.md)'s responsibility matrix (section 1.12, Table 1.13) made operations accountable for incident command and risk and compliance consulted on AI incidents with customer harm. This chapter turns that line into AI incident classes, a severity scheme, roles and on-call ownership across platform and workflow teams.

---

## 90.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

Within one month, three events were handled in three different ways. A model-provider outage was declared a major incident within minutes, with a bridge call and status updates. A release that over-remedied for a weekend ([Chapter 87](087-page-someone-for-wrong-answer.md)) was treated as a bug ticket and fixed on Monday; no one assessed customer impact or informed risk and compliance. A report that the agent gave worse remedies to customers writing in one language was discussed in a product meeting for two weeks before anyone decided it was a problem at all. The organization had a mature incident process for outages and none for wrong, unsafe or unfair decisions.

| Item | Detail |
| :--- | :--- |
| Symptom | Quality and safety events are handled inconsistently, or not as incidents at all. |
| Expected behavior | Defined AI incident classes and severities; anyone can raise; on-call declares by criteria; roles are known; notification obligations are checked. |
| Observed behavior | Incident process covers availability only; quality and fairness events go to tickets or meetings. |
| Business exposure | Unmanaged customer harm; missed obligations to report or remediate; repeated events. |
| Urgency | High before scale; the first serious event will otherwise define the process ad hoc. |
| Accountable decision-maker | Chief operating officer or equivalent owner of incident management, with the head of AI. |
| Recommended first action | Extend the incident policy with AI incident classes and declaration criteria. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | Operating model (section 1.12); F5; F4; F6; X10. |

---

## 90.2 Diagnosis

### 90.2.1 What Counts as an AI Incident

An AI incident is an event in which the agent's decisions or actions cause, or are likely to cause, harm to customers, the business or third parties, or breach a policy or obligation, whether or not the platform is available. The platform's availability incidents stay in the existing process; this chapter adds the classes that process misses.

| Class | Examples | Typical first signal |
| :--- | :--- | :--- |
| Decision quality | Systematic wrong remedies; wrong actions ([Chapter 76](076-hundreds-of-wrong-actions.md)) | Quality page ([Chapter 87](087-page-someone-for-wrong-answer.md)); breaker trip |
| Safety and authority | Action outside authority; injection-driven action ([Chapter 50](050-carrier-email-cancel-order.md)) | Policy denials; security alert |
| Fairness | Worse outcomes for a customer segment ([Chapter 45](045-segments-get-worse-remedies.md)) | Segment review; complaint |
| Privacy and data | Data in wrong tenant, region or trace (Chapters [52](052-cached-answer-wrong-tenant.md)–[54](054-secrets-in-traces.md)) | Isolation test; audit |
| Transparency and record | Decisions without records ([Chapter 56](056-auditors-ask-why-refund.md)) | Completeness check ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)) |
| Degraded AI operation | No-model mode, retrieval loss (Chapters [79](079-vector-index-corrupt-rebuild-two-days.md), [80](080-every-model-provider-degraded.md)) | Gateway mode signal |
| Cost | Runaway spend ([Chapter 74](074-surge-cost-four-times-forecast.md)) | Cost alert |

### 90.2.2 Why Availability Severity Does Not Fit

Availability incidents are graded by how many users cannot use the service and for how long. AI incidents need different dimensions, because the service is "up" while the harm accumulates.

| Dimension | Question | Why it matters |
| :--- | :--- | :--- |
| Harm | Did customers lose money, service or rights? Could they? | Primary driver of severity |
| Breadth | How many decisions or customers are affected? | Scales response and remediation |
| Reversibility | Can the effects be undone ([Chapter 77](077-undo-yesterdays-decisions.md))? | Irreversible harm raises severity |
| Velocity | Is harm still accumulating? | Drives urgency of containment |
| Obligation | Does it touch a regulatory, contractual or policy obligation? | Brings in risk and compliance |

### 90.2.3 Severity Scheme

| Severity | Criteria (any one) | Response |
| :--- | :--- | :--- |
| SEV1 | Ongoing harm at scale; actions outside authority; data exposure across tenants or regions; obligation likely breached | Incident commander now; containment within 30 minutes; risk and compliance engaged; executive informed |
| SEV2 | Systematic wrong decisions contained or slow; fairness concern with evidence; P1 deadlines missed by degraded AI operation | Incident commander within 1 hour; containment same day; risk and compliance informed |
| SEV3 | Limited wrong decisions, reversible, contained; single-tenant quality regression | Workflow team leads; postmortem; remediation tracked |
| SEV4 | Near miss; caught by checks before commit | Tracked; reviewed weekly |

Severity can rise as evidence arrives; it is never lowered without a recorded reason.

### 90.2.4 What Standards Expect

The NIST AI Risk Management Framework includes, in its GOVERN function, "Organizational practices are in place to enable AI testing, identification of incidents, and information sharing" (GOVERN 4.3), and in its MANAGE function, "Incidents and errors are communicated to relevant AI actors, including affected communities" (MANAGE 4.3) [1]. The framework is voluntary; it describes outcomes, not procedures. This chapter's classes, roles and communication steps are one way to meet those outcomes. Whether a particular incident triggers a legal reporting obligation depends on jurisdiction and on how the system is classified; that determination belongs to risk and compliance, and the procedure ensures they are asked in time.

### 90.2.5 Competing Explanations for Inconsistent Handling

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No AI classes in policy** | Quality events have no path | Incident policy text | Policy document |
| **No declaration criteria** | Each person judges differently | Same kind of event handled differently | Incident history |
| **No quality on-call** | Nobody to declare | Pages unacknowledged | On-call records ([Chapter 87](087-page-someone-for-wrong-answer.md)) |
| **Ownership dispute** | Platform and workflow teams each defer | Long time to assign a lead | Incident timelines |

### 90.2.6 Evidence Query

```sql
-- Quality and safety events in the last quarter and how they were handled
SELECT e.event_id, e.class, e.first_signal_ts,
       i.declared_ts, i.severity, i.commander_role,
       i.declared_ts - e.first_signal_ts AS time_to_declare,
       e.handled_as                               -- incident, ticket, meeting, none
FROM ai_events e
LEFT JOIN incidents i ON i.event_id = e.event_id
WHERE e.first_signal_ts > now() - interval '90 days'
ORDER BY e.first_signal_ts;
```

---

## 90.3 Prescriptive Solution

### 90.3.1 Immediate Containment

1. Publish interim declaration criteria: any event meeting SEV1 or SEV2 criteria is an incident, declared by the quality on-call or platform on-call.
2. Review the last quarter's quality events; open postmortems for any that would have been SEV2 or above.
3. Inform risk and compliance of any past event that may have touched an obligation.

### 90.3.2 Durable Fix: An AI Incident Procedure

**1. Classes and severity** as in 90.2.1 and 90.2.3, added to the organization's incident policy, not kept as a separate AI process.

**2. Anyone can raise; on-call declares.** Any employee, reviewer, account owner or tenant can raise a suspected AI incident through the quality report channel ([Chapter 87](087-page-someone-for-wrong-answer.md)). The workflow quality on-call or platform on-call declares, using the criteria. When in doubt, declare at the lower severity and adjust.

**3. Roles.**

| Role | Who | Responsibility |
| :--- | :--- | :--- |
| Incident commander | Operations (Table 1.13) | Coordinates; decides; keeps timeline |
| Workflow lead | Workflow team on-call | Business impact; containment in the workflow; triage ([Chapter 88](088-model-prompt-data-or-tool.md)) |
| Platform lead | Platform on-call | Platform containment (kill switch, rollback, mode change) |
| Risk and compliance liaison | Risk and compliance | Obligations; regulatory and contractual notification decisions |
| Communications | Customer operations | Customer and tenant messages |
| Scribe | Assigned at declaration | Timeline and decision log |

**4. Fixed first actions by class.** For decision-quality incidents: contain (roll back, route to humans, kill switch per [Chapter 76](076-hundreds-of-wrong-actions.md)), estimate affected decisions, start triage. For privacy incidents: contain and engage risk and compliance immediately.

**5. Notification check.** At declaration of SEV1 or SEV2, the risk and compliance liaison records whether any notification obligation applies and its deadline.

**6. Closure criteria.** Containment confirmed; affected decisions identified; remediation plan ([Chapter 77](077-undo-yesterdays-decisions.md)); postmortem scheduled ([Chapter 91](091-postmortem-blamed-the-model.md)).

```mermaid
flowchart TD
    A["Signal: page, report,<br/>audit finding, tenant"] --> B["Quality or platform on-call"]
    B --> C{"Meets AI incident criteria?"}
    C -->|No| T["Ticket; weekly review"]
    C -->|Yes| D["Declare with severity"]
    D --> E["Incident commander assigned"]
    E --> F["Roles join:<br/>workflow, platform, risk, comms"]
    F --> G["Contain"]
    F --> H["Notification check<br/>(risk and compliance)"]
    G --> I["Triage (Ch 88)"]
    I --> J["Remediate (Ch 77)"]
    J --> K["Close and postmortem (Ch 91)"]
```

**Figure 90.1 From signal to closure.**

### 90.3.3 Ownership Across Platform and Workflow Teams

Most AI incidents cross the boundary in Table 1.13. The rule from [Chapter 1](001-enterprise-agent-fleet-platform.md) resolves who leads: if the harm is in business outcomes (wrong remedies, unfair treatment), the workflow lead leads technical work and the platform lead supports; if the cause is in a platform contract or component (isolation failure, gateway fault), the platform lead leads. The incident commander, from operations, does not change with the cause, so coordination is stable while the diagnosis moves.

### 90.3.4 Time Objectives

| Step | SEV1 | SEV2 |
| :--- | :--- | :--- |
| Signal to declaration | 30 minutes | 2 hours |
| Declaration to commander engaged | 15 minutes | 1 hour |
| Declaration to containment | 30 minutes | Same business day |
| Notification check recorded | 4 hours | 1 business day |
| Affected decisions estimated | 24 hours | 3 business days |

### 90.3.5 Communicating With Affected Customers and Tenants

MANAGE 4.3 names "affected communities" among those to be told about incidents [1]. For this platform, the affected parties are customers whose cases received a wrong or unfair decision and tenants whose customers were affected. Communication is a decision made in the incident, not after it.

| Question | Who decides | Input |
| :--- | :--- | :--- |
| Do affected customers need to be contacted? | Incident commander with workflow lead | Harm and reversibility; remediation plan ([Chapter 77](077-undo-yesterdays-decisions.md)) |
| What is said, and through which channel (S5)? | Communications with risk and compliance | Legal and contractual constraints |
| Which tenants are informed, and when? | Account owners | Tenant contract terms; per-tenant impact ([Chapter 89](089-one-tenant-reports-bad-decisions.md)) |
| Is a regulator or other authority notified? | Risk and compliance | Notification check |

The F6 decision records make this practical: the affected decisions, and therefore the affected customers, can be listed by query, so communication can be specific rather than general.

### 90.3.6 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| More events become incidents | Load on operations | Severity scheme keeps most at SEV3 and SEV4 |
| Declare when in doubt | Some incidents downgraded later | Cheaper than late declaration |
| Risk and compliance on SEV1 and SEV2 | Their time | Clear criteria limit calls |

### 90.3.7 Residual Risk

- Fairness incidents are slow to establish; the procedure must allow declaration on credible evidence before proof.
- Tenants and customers may experience harm before any internal signal; the external report channel must reach on-call.
- Severity judgments vary; the weekly review of declarations corrects drift.

### 90.3.8 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Systems in a regulated high-risk category | Notification check at every severity; legal on the declaration list. |
| Small organization | Roles combined, but commander and scribe still named. |
| External tenants under contract | Tenant notification terms added to the notification check. |

### 90.3.9 The Decision Leadership Must Make

1. **Add AI incident classes and severity** to the organization's incident policy.
2. **Confirm operations as incident commander** for AI incidents, with risk and compliance engaged at SEV1 and SEV2.
3. **Approve the time objectives** and fund the quarterly tabletop exercise.

---

## 90.4 Engineering Execution

### 90.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Policy update with classes, severity and roles | Operations; head of AI; risk and compliance |
| 2 | Declaration tooling with AI classes | Operations tooling |
| 3 | Notification check template | Risk and compliance |
| 4 | Role rotations | Operations; workflow and platform teams |
| 5 | Tabletop exercise | Operations |

### 90.4.2 Incident Policy Extract

```yaml
ai_incident_policy:
  classes: [decision_quality, safety_authority, fairness, privacy_data, record, degraded_ai, cost]
  who_can_raise: anyone
  who_declares: [workflow_quality_on_call, platform_on_call, incident_commander]
  severity:
    SEV1: {any_of: [ongoing_harm_at_scale, action_outside_authority, cross_tenant_or_region_data,
                    obligation_likely_breached]}
    SEV2: {any_of: [systematic_wrong_decisions_contained, credible_fairness_evidence,
                    p1_deadlines_missed_degraded_ai]}
    SEV3: {any_of: [limited_reversible_contained, single_tenant_regression]}
    SEV4: {any_of: [near_miss_caught_before_commit]}
  roles: [incident_commander, workflow_lead, platform_lead, risk_compliance_liaison, comms, scribe]
  objectives:
    SEV1: {declare_min: 30, commander_min: 15, contain_min: 30, notification_check_h: 4}
    SEV2: {declare_h: 2, commander_h: 1, contain: same_business_day, notification_check: 1_business_day}
  closure: [contained, affected_decisions_identified, remediation_plan, postmortem_scheduled]
```

### 90.4.3 Declaration Record

```json
{
  "incident_id": "inc-…",
  "class": "decision_quality",
  "severity": "SEV2",
  "declared_by_role": "workflow_quality_on_call",
  "signal": {"type": "quality_page", "alert": "action_mix_shift", "ts": "…"},
  "harm": "over-remedy, financial, reversible in part",
  "breadth_estimate": "decisions since release, from F6 query",
  "velocity": "contained by rollback",
  "obligation_check": {"by": "risk_compliance_liaison", "result": "none identified", "ts": "…"},
  "roles": {"commander": "operations-ic", "workflow_lead": "wf-carrier-delay", "platform_lead": "platform-oncall"}
}
```

### 90.4.4 Tabletop Exercise

```mermaid
sequenceDiagram
    autonumber
    participant FAC as Facilitator
    participant ONC as Quality on-call
    participant IC as Incident commander
    participant RC as Risk and compliance
    participant CO as Communications
    FAC->>ONC: scenario, fairness report with evidence
    ONC->>IC: declare SEV2 fairness
    IC->>RC: notification check
    IC->>CO: customer message decision
    FAC->>IC: inject, evidence shows ongoing harm
    IC->>IC: raise to SEV1, contain by routing segment to humans
    FAC->>FAC: time each step against objectives
```

**Figure 90.2 A tabletop exercise.**

### 90.4.5 Runbook: Declaring an AI Incident

1. Classify the event by class; check severity criteria.
2. Declare in the incident tool; assign commander and scribe.
3. Call in roles by severity; start containment.
4. Record the notification check.
5. Update severity as evidence arrives, with reasons.

---

## 90.5 Verification

### 90.5.1 Reproducible Test

1. Run quarterly tabletop exercises, each with a different class (quality, fairness, privacy, degraded AI).
2. Time each step against the objectives.
3. Check that roles joined, the notification check was recorded, and closure criteria were applied.

### 90.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Tabletop follows procedure end to end | Every step completed |
| Steps within agreed times | All objectives met for the exercised severity |
| Notification check recorded | 100% of SEV1 and SEV2 |
| Past-quarter review | Every SEV2-or-above event has a postmortem |

### 90.5.3 Sign-Off Evidence

- Updated incident policy.
- Tabletop reports.
- Declaration records.

### 90.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Time to declare | Above objective |
| Events handled as tickets that met criteria | Any; weekly review |
| Severity changes without reason | Any |
| Tabletop overdue | Beyond one quarter |

### 90.5.5 What the Exercise Does Not Prove

A tabletop has a facilitator, a scenario and people who know they are being tested. Real incidents begin ambiguously, often outside business hours, and the hardest step is recognizing that a vague report is an incident. Weekly review of events that were not declared, and why, is the continuing check on that step.

---

## 90.6 Leadership Directive

> **Directive: wrong, unsafe or unfair decisions are incidents, declared by criteria, led by a named commander, with obligations checked in time.**
>
> **Owner:** Owner of incident management, with the head of AI.
>
> **Deliver:** interim criteria now; updated policy, roles, tooling and the first tabletop within one quarter.
>
> **Evidence to bring to review:** declarations by class and severity, time to declare, tabletop results.
>
> **Escalate immediately if:** an event meeting SEV1 criteria is not declared; a notification check is missed; or ownership of an incident is disputed for more than an hour.

---

## References

Retrieved 2026-12-11.

1. National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1, Core: GOVERN 4.3 and MANAGE 4.3. <https://airc.nist.gov/airmf-resources/airmf/5-sec-core/>
