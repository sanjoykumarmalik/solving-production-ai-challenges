# Chapter 97. Retiring an Agent Without Breaking the Cases It Owns

> **Context in brief.** Agents in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) are released, upgraded and eventually retired: a workflow is merged into another, a business process changes, a pilot ends. Retirement looks like deleting a deployment. In fact an agent leaves behind in-flight cases in the **X2 Workflow Orchestrator**, timers set to fire weeks later, memory and retrieval data, credentials, subscriptions, and decision records that must stay readable for years. This chapter defines the retirement procedure through the **F1 Agent Registry**, so that retirement leaves zero orphaned cases and verifiably meets retention obligations.

---

## 97.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A returns-exception agent was retired when its workflow was merged into the delay-exception workflow. The team stopped new intake, waited three days for in-flight cases to finish, and removed the deployment. Three weeks later, customers began to complain that promised follow-ups had not happened: the retired agent had scheduled 30-day "confirm refund received" checks, and the timers fired into a workflow type that no longer had workers. Separately, an audit asked why a remedy had been granted to a returns case the previous year; the decision record existed, but it referenced a bundle version whose manifest had been deleted with the agent, and nobody could say what policy version it had used. The agent's service credential was still active two months later.

| Item | Detail |
| :--- | :--- |
| Symptom | Retirement leaves orphaned future work, unreadable records and live credentials. |
| Expected behavior | A retirement procedure covers intake, in-flight cases, future timers, data, records, credentials and subscriptions, with verification of each. |
| Observed behavior | Intake stopped, short drain, deployment deleted. |
| Business exposure | Missed customer commitments; audit gaps; security exposure. |
| Urgency | Medium; rises with fleet size and churn. |
| Accountable decision-maker | Owner of the retiring agent, with the head of AI platform. |
| Recommended first action | Inventory everything the agent owns before retiring it. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F1 Agent Registry; X2 Workflow Orchestrator; X8; X7; F6; F8; X9. |

---

## 97.2 Diagnosis

### 97.2.1 What an Agent Owns

| Asset | Where | Retirement treatment |
| :--- | :--- | :--- |
| New intake | X1 routing | Redirect to successor or humans |
| In-flight cases | X2 | Drain, migrate, or hand to humans |
| Future timers and scheduled follow-ups | X2 | Migrate to successor with the same commitment |
| Waiting cases (customer reply, external event) | X2 | Migrate or hand over before their wait ends |
| Memory | X8 | Retain or delete per retention rules ([Chapter 17](017-remembers-what-customer-asked-to-forget.md)) |
| Retrieval collections | X7 | Merge into successor or delete |
| Traces | F5 | Expire normally |
| Decision records | F6 | Retain; keep interpretable |
| Bundle manifests and evaluation suites | F3, F4 | Archive; needed to interpret records |
| Credentials and permissions | F8, X9 | Revoke |
| Subscriptions and webhooks | X1, X9 | Unsubscribe |
| Cost attribution | F7 | Close cost center |

### 97.2.2 Future Work Is the Hidden Part

*Calculated expectation, illustrative, with extra assumptions: the retiring agent handles 2 cases per minute; 80% of cases finish in about 2 hours and 20% wait about 36 hours for a customer reply; and 5% of cases schedule a 30-day follow-up.*

| Quantity | Value |
| :--- | :--- |
| Mean case duration | 0.8 × 2 h + 0.2 × 36 h = 8.8 hours |
| In-flight cases at intake stop (Little's law, [Chapter 62](062-workers-idle-cases-not-moving.md)) | 2 × 60 × 8.8 ≈ 1,056 |
| Time for all ordinary cases to finish | About 3 days (the longest customer waits) |
| Pending 30-day follow-ups at intake stop | 2 × 1,440 × 30 × 5% = 4,320 |
| Time until the last follow-up fires | 30 days |

The incident's three-day drain finished the 1,056 visible cases and missed the 4,320 commitments scheduled for the following month. A drain is finished only when every timer and wait has been migrated or has fired.

### 97.2.3 Records Must Outlive the Agent

A decision record ([Chapter 56](056-auditors-ask-why-refund.md)) states what was decided and references the bundle, policy version and evidence. If the bundle manifest, policy version or evaluation suite is deleted with the agent, the record becomes a statement without an explanation. Retention for these artifacts must match the retention of the records that reference them.

### 97.2.4 Competing Causes of Post-Retirement Failures

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Timers not migrated** | Future work fires into nothing | Timer fires for retired workflow type | X2 dead timer log |
| **Waits not handed over** | Customer replies arrive to retired agent | Inbound events unmatched | X1 unrouted events |
| **Artifacts deleted** | Records not interpretable | References to missing manifests | F6 reference check |
| **Credentials not revoked** | Security exposure | Active credentials for retired agent | F8 |
| **Subscriptions left** | Events delivered nowhere, or to stale endpoints | Partner webhook errors | X9 |

### 97.2.5 Drain, or Migrate Early?

*Calculated expectation, illustrative, using the figures in 97.2.2.*

| Approach | Agent infrastructure kept | Risk | Fits |
| :--- | :--- | :--- | :--- |
| Drain everything in place | 30 days (until the last follow-up fires) | Low; same code runs everything | Few timers, short horizon |
| Drain running cases, migrate waits and timers at once | About 3 days | Mapping errors in migrated work | Many long timers, successor exists |
| Migrate everything immediately | Hours | Running cases change behavior mid-step | Urgent retirement (security) |

The middle option is the usual choice. Running cases finish on the code that started them, which avoids mid-case behavior changes ([Chapter 30](030-deployed-code-broke-running-cases.md)). Waits and timers, which hold no in-progress computation, move to the successor early, while the people who understand the retiring agent are still available to check the mapping. In the illustrative numbers it shortens the retirement from a month to about three days without dropping any of the 4,320 follow-ups.

### 97.2.6 What a Retirement Costs if Done Late

Every retired agent that still owns something is a small, permanent liability: a credential that can be misused, a timer that will fail, a record that cannot be explained. Fleets with frequent churn accumulate them. A quarterly scan that lists agents marked retired in F1 but still owning work, access or unarchived references (the checks in 97.4) measures that liability and should trend to zero.

### 97.2.7 Evidence Query

```sql
-- Everything the retiring agent still owns in X2
SELECT 'in_flight' AS kind, count(*) FROM x2_workflows
 WHERE agent_id = :agent AND status = 'running'
UNION ALL
SELECT 'waiting', count(*) FROM x2_workflows
 WHERE agent_id = :agent AND status = 'waiting'
UNION ALL
SELECT 'future_timers', count(*) FROM x2_timers
 WHERE agent_id = :agent AND fire_at > now()
UNION ALL
SELECT 'latest_timer_days', max(extract(epoch FROM (fire_at - now())) / 86400)::int FROM x2_timers
 WHERE agent_id = :agent AND fire_at > now();
```

---

## 97.3 Prescriptive Solution

### 97.3.1 Immediate Containment

1. Restore workers for the retired workflow type in a minimal form, or migrate its pending timers to the successor.
2. Contact customers whose follow-ups were missed; fulfill the commitment.
3. Restore archived manifests from backups; revoke the credential.

### 97.3.2 Durable Fix: A Retirement Procedure in F1

**1. Retirement is a registry state machine.** F1 moves the agent through states, each with exit criteria verified by checks, not by declaration.

| State | Exit criteria |
| :--- | :--- |
| Active | Retirement approved; successor or human path named |
| Intake closed | X1 routes new cases to the successor; zero new cases for 24 hours |
| Draining | No running cases; waiting cases and timers migrated or fired |
| Migrated | Zero workflows, waits or timers owned by the agent |
| Data resolved | Memory and retrieval data retained or deleted per rules, with report |
| Access revoked | Credentials, permissions and subscriptions removed; verified |
| Archived | Manifests, policies, suites archived with retention matching F6 records |
| Retired | Final record in F1; cost center closed |

**2. Migration of future work.** Waiting cases and timers are migrated to the successor workflow with their commitments intact: same fire time, same customer promise. Where no successor exists, they go to a human queue before their fire time.

**3. Records stay interpretable.** F6 references are checked: every bundle, policy version and evaluation suite referenced by a retained record is archived, read-only, for the record's retention period.

**4. Access is revoked and verified.** Credentials are revoked in F8; X9 confirms no tool permissions remain; a test call with the retired identity fails.

**5. Retention obligations are verified.** Memory and retrieval data are deleted or retained per policy ([Chapter 17](017-remembers-what-customer-asked-to-forget.md)), with a signed report listing each store.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> IntakeClosed: approved, successor named
    IntakeClosed --> Draining: no new cases 24 h
    Draining --> Migrated: running 0, waits and timers migrated
    Migrated --> DataResolved: retention report signed
    DataResolved --> AccessRevoked: credentials and subscriptions removed
    AccessRevoked --> Archived: artifacts archived for record retention
    Archived --> Retired: final record, cost center closed
    Retired --> [*]
```

**Figure 97.1 Retirement states in F1.**

### 97.3.3 Migrating Timers

A timer is a promise. Migration preserves the promise, not the mechanism: the successor may implement "confirm refund received" differently, but it must fire at the same time for the same customer and do at least what was promised. The migration maps each timer type to a successor action; any type without a mapping blocks the transition to Migrated.

### 97.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Full drain takes weeks | Agent's infrastructure kept longer | Migrate timers early; minimal footprint while draining |
| Archiving artifacts | Storage for years | Small; manifests and policies are text |
| Verification at each state | Slower retirement | Checks are automated queries |
| Mapping timer types | Successor team effort | Required anyway to honor commitments |

### 97.3.5 Residual Risk

- Commitments made in free text by the agent (for example, "we will call you next week") may not be timers; a review of recent customer messages finds them.
- External partners may keep sending events to retired endpoints; X1 must route unknown events to a dead-letter queue with alerts, not drop them.
- Records retained beyond the archive's life (if retention periods differ) lose interpretability; align them.

### 97.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| No successor workflow | All migrated work goes to humans; plan the staffing. |
| Regulated records | Archive with compliance sign-off; retention set by regulation. |
| Agent replaced by a new version of itself | Normal version migration ([Chapter 30](030-deployed-code-broke-running-cases.md)), not retirement. |

### 97.3.7 The Decision Leadership Must Make

1. **Make retirement a registry procedure** with verified exit criteria, owned by the agent's owner.
2. **Require archived artifacts** to be retained as long as the records that reference them.
3. **Require customer commitments** to be migrated, not dropped, with no exceptions.

---

## 97.4 Engineering Execution

### 97.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Retirement states and checks in F1 | Platform team |
| 2 | Timer and wait migration tooling in X2 | Orchestrator team |
| 3 | F6 reference check and artifact archive | Ledger team; release team |
| 4 | Access revocation verification | Security; gateway team |
| 5 | Retention report generator | Data team |
| 6 | Unrouted event dead-letter queue in X1 | Ingress team |

### 97.4.2 Retirement Plan

```yaml
retirement:
  agent_id: agent-returns-exceptions
  owner: wf-returns
  successor: agent-carrier-delay-remedy
  intake:
    redirect_to: successor
    quiet_period_hours: 24
  migration:
    timers:
      - {type: confirm_refund_received, successor_action: confirm_refund_received_v2}
      - {type: reminder_customer_reply, successor_action: reminder_customer_reply}
    waits: migrate_to_successor
    unmapped_types: block
  data:
    x8_memory: {action: delete, per: chapter_17_contract}
    x7_collections: {returns_policies: merge_into_successor, case_notes: delete}
  archive:
    artifacts: [bundle_manifests, policy_versions, evaluation_suites]
    retention: match_f6_records
  access:
    revoke: [service_credentials, tool_permissions, webhook_subscriptions]
    verify: test_call_must_fail
  close: [cost_center, registry_final_record]
```

### 97.4.3 Exit Check for Migration

```python
"""F1: verify that a retiring agent owns no runtime work before leaving Draining."""


def migration_complete(agent_id, x2):
    remaining = {
        "running": x2.count(agent_id=agent_id, status="running"),
        "waiting": x2.count(agent_id=agent_id, status="waiting"),
        "future_timers": x2.count_timers(agent_id=agent_id, future=True),
        "unmapped_timer_types": x2.unmapped_timer_types(agent_id=agent_id),
    }
    done = all(v == 0 for k, v in remaining.items() if k != "unmapped_timer_types") \
        and not remaining["unmapped_timer_types"]
    return {"complete": done, "remaining": remaining}
```

### 97.4.4 Record Interpretability Check

```sql
-- Every artifact referenced by a retained F6 record of the agent must be archived
SELECT DISTINCT d.bundle_version, d.policy_version
FROM f6_decisions d
LEFT JOIN artifact_archive a1 ON a1.kind = 'bundle'  AND a1.ref = d.bundle_version
LEFT JOIN artifact_archive a2 ON a2.kind = 'policy'  AND a2.ref = d.policy_version
WHERE d.agent_id = :agent
  AND d.retention_until > now()
  AND (a1.ref IS NULL OR a2.ref IS NULL);
```

### 97.4.5 Retirement Sequence

```mermaid
sequenceDiagram
    autonumber
    participant OWN as Agent owner
    participant F1 as F1 Registry
    participant X1 as X1 Ingress
    participant X2 as X2 Orchestrator
    participant SUC as Successor workflow
    participant SEC as Security
    OWN->>F1: request retirement, successor named
    F1->>X1: redirect intake
    X2->>SUC: migrate waits and 4,320 timers
    F1->>X2: migration check passes
    F1->>F1: retention report, archive check
    F1->>SEC: revoke credentials, verify test call fails
    F1->>F1: state Retired, final record
```

**Figure 97.2 Retirement sequence.**

### 97.4.6 Runbook: Retiring an Agent

1. Name the successor or human path; approve in F1.
2. Redirect intake; wait for the quiet period.
3. Migrate waits and timers by type; resolve unmapped types.
4. Run the migration check; then the record interpretability check.
5. Resolve data per retention rules; sign the report.
6. Revoke access; verify with a failing test call.
7. Close cost center; record final state.

---

## 97.5 Verification

### 97.5.1 Reproducible Test

1. In staging, retire an agent with running cases, waiting cases and timers up to 30 days ahead.
2. Advance time; confirm every timer fires in the successor with the same commitment.
3. Run the record interpretability check; attempt a call with the retired identity.

### 97.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Orphaned in-flight cases, waits or timers | Zero |
| Commitments honored by successor | 100% of migrated timers |
| Records referencing missing artifacts | Zero |
| Retired identity test call | Fails |
| Retention report | Signed, all stores listed |

### 97.5.3 Sign-Off Evidence

- Retirement record in F1 with each state's check output.
- Retention report.
- Access revocation verification.

### 97.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Timers firing for retired workflow types | Any |
| Unrouted inbound events | Any; dead-letter review |
| Active credentials for retired agents | Any |
| Records with missing artifacts | Any, in periodic scan |

### 97.5.5 What the Test Does Not Prove

The test covers commitments that the platform represents as timers and waits. Commitments the agent made only in message text, and expectations partners hold about the retired integration, are not in X2. A review of recent outbound messages for promises, and a notice to partners, close those gaps.

---

## 97.6 Leadership Directive

> **Directive: an agent is retired only when it owns no work, no access and no unreadable records, and every customer commitment it made has been carried forward.**
>
> **Owner:** Owner of the retiring agent, with the head of AI platform.
>
> **Deliver:** retirement inventory and timer migration now; registry states, checks, archive and verification within one quarter.
>
> **Evidence to bring to review:** retirement records with check outputs, post-retirement monitoring results.
>
> **Escalate immediately if:** a timer fires into a retired workflow; a retired identity is still active; or a retained record cannot be interpreted.
