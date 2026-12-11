# Chapter 77. We Need to Undo Yesterday's Agent Decisions

> **Context in brief.** [Chapter 76](076-hundreds-of-wrong-actions.md) bounded how long a defective agent can act. This chapter deals with what it already did. The **F6 Decision Record Ledger** in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) is how affected decisions are found ([Chapter 56](056-auditors-ask-why-refund.md)); the **X2 Workflow Orchestrator** runs the corrections as durable workflows. Remediation is not a script someone runs on a Friday evening. It is a program with an owner, a defined scope, a customer communication plan and verification in every system of record touched. This chapter sets out how leadership authorizes one and how engineering executes it.

---

## 77.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The morning after the defective release described in [Chapter 76](076-hundreds-of-wrong-actions.md), the agent owner confirmed that the delay agent had issued about 650 shipping-fee refunds in an hour, about 470 of them to orders whose delays did not meet the 48-hour condition. Further review found a second, smaller effect: about 40 eligible customers whose cases ran during the same hour had received a refund but no apology message, because the defective summary also altered message selection. A well-meaning engineer proposed a script to reverse all 650 refunds. Customer operations objected: reversing a refund a customer has already been told about would generate complaints and contact volume far larger than the refunds' value, and some of the 650 were correct.

| Item | Detail |
| :--- | :--- |
| Symptom | A batch of decisions must be identified and remediated. |
| Expected behavior | Affected cases are identified from decision records; each receives a decided treatment; changes are executed idempotently and verified in every system of record; customers are told consistently. |
| Observed behavior | Proposal to reverse everything by script; scope uncertain; no communication plan. |
| Business exposure | Further customer harm from a poorly executed correction; inconsistent records; regulatory exposure for unfair treatment. |
| Urgency | High for the decision; the execution should be careful rather than fast. |
| Accountable decision-maker | Head of customer operations, with the head of AI and finance. |
| Recommended first action | Freeze the scope from F6, classify each case, and decide treatment per class before touching any system. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F6 Decision Record Ledger; X2 Workflow Orchestrator; S1, S2, S6; S5 notifications. |

---

## 77.2 Diagnosis

### 77.2.1 Finding the Affected Decisions

F6 records carry the bundle version, model version, policy version and evidence for every consequential decision ([Chapter 56](056-auditors-ask-why-refund.md)). The scope query selects decisions by the defective bundle version, its active window and the affected action types, then re-evaluates each against the correct policy.

```sql
-- Scope: decisions by the defective bundle, re-evaluated against correct policy
SELECT d.record_id, d.case_id, d.tenant, d.action_tool, d.action_params,
       d.evidence_refs, d.outcome_ref,
       e.correct_remedy, e.correct_message,
       (d.action_tool <> e.correct_remedy_tool OR d.action_params <> e.correct_remedy_params) AS remedy_wrong,
       (d.message_template <> e.correct_message) AS message_wrong
FROM f6_decision_records d
JOIN LATERAL reevaluate(d.record_id, policy_version => d.policy_version, bundle => 'delay-remedy@5.3.1') e ON true
WHERE d.bundle_version = 'delay-remedy@5.3.2'
  AND d.ts BETWEEN :release_ts AND :rollback_ts;
```

`reevaluate` replays the decision with the previous, correct bundle on the recorded evidence. Bundle identifiers are illustrative.

### 77.2.2 Classifying the Affected Cases

*Illustrative counts from the incident.*

| Class | Count | What happened | Typical treatment |
| :--- | :--- | :--- | :--- |
| Correct remedy, correct message | About 140 | Unaffected | None |
| Correct remedy, missing message | About 40 | Customer not told | Send message |
| Ineligible refund issued | About 470 | Customer received money not due | Decide: keep (goodwill) or reverse |
| Remedy missed (eligible but not given) | To be determined by re-evaluation | Customer under-served | Issue remedy |

The last row matters most for fairness and is easiest to miss: a defect that over-grants to some customers often under-grants to others. Remediation that only claws back is one-sided.

Re-evaluation has its own uncertainty. Replaying a decision with the previous bundle on the recorded evidence does not guarantee the same answer the previous bundle would have given at the time, because model outputs vary ([Chapter 25](025-same-input-different-decision.md)). For classification, the replay is run several times per case, and cases where replays disagree are routed to a reviewer rather than assigned a class automatically. In this incident, the eligibility condition is deterministic (a delay of more than 48 hours, read from S9 events), so the class can be computed by rule rather than by replay, which is the more reliable choice whenever it is available.

### 77.2.3 Competing Treatments for Over-Granted Refunds

| Treatment | Cost | Customer effect | When it fits |
| :--- | :--- | :--- | :--- |
| Keep, record as goodwill | Refund value | Positive or neutral | Small amounts; reversal would cost more in contact and trust |
| Reverse with explanation | Contact volume, complaints | Negative | Large amounts; contractual or regulatory requirement |
| Keep, but adjust future entitlement | Low | Neutral | Business customers with account relationships |

The decision is a business one. *Calculated expectation, illustrative, in symbols.* Reversal is worthwhile only if the recovered value exceeds the cost of handling the resulting contacts and complaints plus the expected loss of customers: 470 × *v* > *n*꜀ × *h* + *L*, where *v* is the average refund, *n*꜀ the expected contacts, *h* the cost per contact and *L* the expected attrition cost. For small shipping-fee refunds, the inequality rarely holds.

### 77.2.4 Competing Causes of Remediation Failure

| Failure | What it looks like | Prevention |
| :--- | :--- | :--- |
| Wrong scope | Correct decisions reversed; affected ones missed | Scope from F6 with re-evaluation; review sample |
| Non-idempotent execution | Double reversals or double messages on retry | Idempotency keys per case and action |
| Partial execution | Some systems updated, others not | Saga with compensation ([Chapter 33](033-rebooking-succeeded-refund-failed.md)); reconciliation |
| Inconsistent messages | Customers told different things | One approved template per class |
| No record | Remediation itself unauditable | F6 records for remediation decisions |

### 77.2.5 Why the Script Was Dangerous

The proposed script would have selected refunds from S6 by time window and reversed them. Each part of that plan carried a risk. Selecting by time window would have included refunds from other agents and from human staff in the same hour. Reversing in S6 alone would have left S1 order records and S4 case notes stating that a refund had been given. Running it once would have worked; running it twice after a timeout would have reversed some refunds twice, because the script had no idempotency key. And no customer would have been told anything until their bank statement showed a debit. None of this reflects carelessness by the engineer: scripts against systems of record are fast to write and look simple. They bypass every control the platform applies to agents (F2 authorization, idempotency, decision records, verification), which is exactly why remediation runs through the same machinery as normal operations.

---

## 77.3 Prescriptive Solution

### 77.3.1 Immediate Steps

1. Freeze scope: run the scope query, store the result as an immutable remediation manifest.
2. Sample 30 cases from each class and have reviewers confirm the classification.
3. Decide treatment per class with customer operations and finance.
4. Prohibit ad hoc scripts against S1, S2 or S6 for this incident.

### 77.3.2 Durable Fix: Remediation as a Program

**1. An owner and a manifest.** Each remediation has a named owner and a manifest: the list of affected cases, their class, the decided treatment and the reason. The manifest is versioned; changes to it are recorded.

**2. Treatment decided per class, approved in advance.** Treatments are approved by the accountable roles before execution begins, with the cost reasoning recorded.

**3. Execution as durable workflows.** Each affected case gets a remediation workflow in X2 that performs its treatment through the same tools and policies as normal operations: X9 with idempotency keys, F2 authorization under a remediation policy, F6 records for each action.

**4. Staged rollout.** A small batch first (for example, 20 cases), verified end to end, then larger batches with rate limits that respect downstream quotas ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)).

**5. Verification in every system.** For each case, a reconciliation step confirms the intended end state in S1 (order), S2 (carrier booking, where relevant) and S6 (payments), and that the message was delivered by S5.

**6. Customer communication.** One approved message per class, sent by the remediation workflow, not by individual agents. Customer-facing staff receive a briefing so that their answers match.

**7. Closure.** The remediation closes when every case in the manifest is verified, with a report of counts, costs and exceptions.

```mermaid
flowchart TD
    D["Defect confirmed"] --> S["Scope query on F6<br/>re-evaluate with correct bundle"]
    S --> M["Remediation manifest<br/>(immutable, versioned)"]
    M --> C["Classify and sample-check"]
    C --> T["Approve treatment per class"]
    T --> B1["Batch 1: 20 cases"]
    B1 --> V1{"Verified in S1, S2, S6, S5?"}
    V1 -->|No| FX["Fix workflow; re-run batch"] --> B1
    V1 -->|Yes| BN["Remaining batches,<br/>rate-limited"]
    BN --> R["Reconcile every case"]
    R --> CL["Closure report"]
```

**Figure 77.1 Remediation program flow.**

### 77.3.3 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Careful program vs. fast script | Takes days, not hours | Urgent harm (wrong cancellations) prioritized in first batch |
| Keeping over-grants | Direct cost | Usually smaller than reversal cost; recorded as goodwill |
| Re-evaluation with correct bundle | Relies on the old bundle being correct | Sample review by people |
| Single message per class | Less personalization | Clarity and consistency |

### 77.3.4 Residual Risk

- Re-evaluation may itself contain errors; human sample checks are the control.
- Customers may have acted on the original decision (reordered, cancelled); remediation must check current state ([Chapter 34](034-acted-on-changed-order.md)).
- Some effects (customer annoyance, social media) cannot be remediated by systems.

### 77.3.5 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Over-grants are large or regulated | Reversal with explanation, possibly with regulator notification. |
| Under-grants found | Always remediate; customers made whole first. |
| Decisions lack F6 records | Scope by reconstruction from S6, S1 and traces; expect gaps ([Chapter 56](056-auditors-ask-why-refund.md)). |

### 77.3.6 Sizing the Run

*Calculated expectation, illustrative, with additional assumptions of a payments write limit of 20 per minute reserved for remediation and a notification limit of 100 messages per minute.* The incident's manifest has about 510 cases needing action (470 goodwill records, which write to S6 metadata, and 40 messages), plus any under-granted cases found by re-evaluation. At 20 payment writes per minute, 470 goodwill records take about 24 minutes of execution; messages take under a minute. The run's duration is dominated not by execution but by the steps before it: scoping, sampling, approval, and the first batch's verification. A realistic plan is one working day from confirmed defect to completed remediation, most of it spent deciding correctly.

### 77.3.7 Audit and Fairness Considerations

Remediation decisions are decisions about customers and are recorded in F6 like any other: who decided the treatment for each class, on what evidence, under which policy. Two fairness questions are checked before execution ([Chapter 45](045-segments-get-worse-remedies.md)). First, does the treatment differ between customers in the same situation? Keeping some over-grants and reversing others, for example by tenant or amount, needs a stated reason. Second, are under-granted customers made whole at least as quickly as over-grants are handled? Where an agent decision falls under external obligations ([Chapter 56](056-auditors-ask-why-refund.md)), the remediation record is part of the evidence an auditor will ask for.

### 77.3.8 The Decision Leadership Must Make

1. **Authorize the remediation program**: owner, manifest, treatments, budget.
2. **Approve customer communication** per class.
3. **Prohibit ad hoc corrections** outside the program.

---

## 77.4 Engineering Execution

### 77.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Scope query and manifest | Agent owner; platform team |
| 2 | Re-evaluation and sample review | Evaluation team; reviewers |
| 3 | Treatment decisions | Customer operations; finance; head of AI |
| 4 | Remediation workflow and remediation policy in F2 | Platform team; policy engineering |
| 5 | Messages and staff briefing | Customer operations |
| 6 | Batches, reconciliation, closure report | Remediation owner |

### 77.4.2 Manifest Entry

```json
{
  "remediation_id": "rem-2026-12-11-01",
  "manifest_version": 3,
  "case_id": "case-…",
  "tenant": "tenant-a",
  "source_record": "dr-2026-12-10-…",
  "class": "ineligible_refund_issued",
  "treatment": "keep_as_goodwill_and_record",
  "message_template": "remediation-goodwill-v1",
  "approved_by_roles": ["head_customer_operations", "finance_delegate"],
  "status": "pending"
}
```

### 77.4.3 Remediation Workflow Step

```python
"""X2: one remediation case, idempotent and verified."""


def remediate(entry, tools, verify, record):
    key = f'{entry["remediation_id"]}:{entry["case_id"]}'
    actions = {
        "keep_as_goodwill_and_record": [("record_goodwill", {})],
        "send_missing_message": [("send_message", {"template": entry["message_template"]})],
        "issue_missed_remedy": [("issue_shipping_refund", {}), ("send_message", {"template": entry["message_template"]})],
        "reverse_with_explanation": [("reverse_refund", {}), ("send_message", {"template": entry["message_template"]})],
    }[entry["treatment"]]
    for i, (tool, params) in enumerate(actions):
        tools.call(tool, case_id=entry["case_id"], params=params, idempotency_key=f"{key}:{i}")
    ok, details = verify(entry["case_id"], entry["treatment"])   # S1, S2, S6, S5 end state
    record(entry, verified=ok, details=details)                   # F6 remediation record
    return ok
```

### 77.4.4 Verification Reconciliation

```mermaid
sequenceDiagram
    autonumber
    participant RW as Remediation workflow
    participant S6 as Payments
    participant S1 as Orders
    participant S5 as Notifications
    participant F6 as Ledger
    RW->>S6: expected refund state for case
    S6-->>RW: state
    RW->>S1: expected order state
    S1-->>RW: state
    RW->>S5: message delivered?
    S5-->>RW: delivery status
    RW->>F6: remediation record (verified or exception)
```

**Figure 77.2 Per-case verification across systems of record.**

### 77.4.5 Runbook: Starting a Remediation

1. Name the owner; open the remediation record.
2. Run the scope query; store the manifest.
3. Sample-check classes; adjust and re-version the manifest if needed.
4. Obtain treatment and message approvals.
5. Run batch 1; verify; fix; continue in rate-limited batches.
6. Reconcile every case; publish the closure report.


### 77.4.6 Closure Report

| Section | Content |
| :--- | :--- |
| Cause | Defect, release, detection time ([Chapter 76](076-hundreds-of-wrong-actions.md)) |
| Scope | Manifest versions; counts per class; sample-check results |
| Treatments | Per class, with approvals and cost reasoning |
| Execution | Batches, failures, retries, duration |
| Verification | Cases verified in each system; exceptions and their resolution |
| Customers | Messages sent per class; contacts and complaints received |
| Cost | Goodwill retained, reversals, contact handling, engineering time |
| Prevention | Changes to evaluation, breakers and release gates |


### 77.4.7 A Remediation Policy in F2

Remediation workflows take actions that normal agents may not: reversing a refund, recording goodwill, sending a message outside the usual triggers. F2 therefore holds a separate remediation policy that authorizes these actions only when they reference an approved manifest entry. An action without a manifest reference, or with a treatment that differs from the approved one for that class, is denied. This keeps the remediation program's power narrow: it can do exactly what leadership approved for exactly the cases in the manifest, and every action is recorded against the remediation identifier, so the closure report and any later audit can trace each change back to the decision that authorized it. The policy expires when the remediation closes.

---

## 77.5 Verification

### 77.5.1 Reproducible Test

1. In a test environment, seed a defective bundle that over-grants and under-grants.
2. Run the scope query and compare with the seeded truth.
3. Execute remediation; inject failures mid-batch; confirm idempotent completion and full reconciliation.

### 77.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Affected cases identified from decision records | All seeded affected cases; no unaffected cases included |
| Remediation verified in S1, S2 and S6 | Every case in the manifest |
| Duplicate remediation actions | Zero |
| Messages | One approved message per class, delivered |

### 77.5.3 Sign-Off Evidence

- Manifest with versions and approvals.
- Reconciliation report.
- Closure report with counts and costs.

### 77.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Remediation cases unverified beyond objective | Any |
| Contacts from remediated customers | Above expected |
| Ad hoc writes to S1, S6 outside workflows | Any |

### 77.5.5 What Remediation Cannot Fix

Systems can be corrected and money can be moved. A customer who was told the wrong thing, then told something else, has experienced the organization's error twice. Careful remediation limits the second experience: one message, accurate, consistent with what staff say. The cheapest remediation is the one that never needs to happen, which is why [Chapter 76](076-hundreds-of-wrong-actions.md)'s breakers and [Chapter 49](049-approve-agent-for-release.md)'s release gates come first.

---

## 77.6 Leadership Directive

> **Directive: correcting agent decisions is a governed program: scoped from decision records, decided per class, executed idempotently, verified in every system, and communicated once.**
>
> **Owner:** Head of customer operations, with the head of AI and finance.
>
> **Deliver:** scope, manifest and treatment decisions within one day of a confirmed defect; remediation workflow and reconciliation as standing platform capabilities within one quarter.
>
> **Evidence to bring to review:** manifests, reconciliation results, closure reports and contact volumes.
>
> **Escalate immediately if:** under-granted customers are found and not prioritized; ad hoc corrections are attempted; or verification fails for any case.
