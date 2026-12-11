# Chapter 56. Auditors Ask Why the Agent Approved This Refund

> **Context in brief.** The **F6 Decision Record Ledger** in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) stores one record per consequential decision, following the **K3 Decision Record** contract. Traces (F5) explain how a case ran; decision records explain why an action was taken, on what evidence, under which policy, by which agent version and with whose approval. This chapter mandates an immutable decision record with retention matched to the organization's obligations, and sets a reconstruction test as its acceptance bar.

---

## 56.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

During an internal audit of customer remedies, auditors selected 60 refunds and credits issued by agents over the previous year and asked, for each, why it was issued. The platform team could answer for refunds from the last 90 days, by searching traces. For older refunds, traces had expired. The payments system (S6) recorded amount, time and the service account ([Chapter 51](051-service-account-full-permissions.md)), but not the reason. The policy repository (S7) had been edited many times, and nobody could say which version had applied on a given date. Two refunds above the approval threshold had approval records in the review tool (X10), but the records did not show what the reviewer had seen. For 41 of the 60, the team could not reconstruct the basis of the decision.

The audit finding was not that the refunds were wrong. It was that the organization could not show that they were right.

| Item | Detail |
| :--- | :--- |
| Symptom | The basis of past agent decisions cannot be reconstructed. |
| Expected behavior | For any consequential decision, the organization can show the evidence, policy version, agent and bundle version, model, approver and outcome, within an agreed time. |
| Observed behavior | Reliance on traces with 90-day retention; no policy versioning link; approvals without context. |
| Business exposure | Audit findings; inability to defend decisions to customers, regulators or courts; inability to find and fix systematic errors. |
| Urgency | High for regulated remedies; medium otherwise. |
| Accountable decision-maker | Chief risk officer or head of internal audit, with the head of platform engineering. |
| Recommended first action | Start writing decision records for every consequential action now, before solving retention of the past. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F6 Decision Record Ledger; K3 Decision Record; X4; X10; S7; F3. |

---

## 56.2 Diagnosis

### 56.2.1 Traces Are Not Records

| Property | Trace (F5) | Decision record (F6) |
| :--- | :--- | :--- |
| Purpose | Debugging, performance, evaluation | Accountability, audit, dispute |
| Granularity | Every step, every call | One per consequential decision |
| Content | Full or redacted content ([Chapter 54](054-secrets-in-traces.md)) | Evidence references, policy and version identifiers, outcome, approver |
| Mutability | Sampled, dropped, redacted, expired | Append-only, tamper-evident |
| Retention | Short (days to months) | Matched to legal and contractual obligations (often years) |
| Access | Engineers | Audit, risk, legal, operations; read-logged |

Using traces as records fails both ways: traces are kept too briefly for audit and contain too much personal data to be kept for long ([Chapter 54](054-secrets-in-traces.md)).

### 56.2.2 What Regulators Expect, Where Applicable

For systems classified as high-risk under the EU Artificial Intelligence Act, Article 12 requires that they "shall technically allow for the automatic recording of events (logs) over the lifetime of the system" [1], with logging that supports traceability appropriate to the intended purpose, including identifying risk situations and supporting monitoring [1]. Whether a particular agent is high-risk under that regulation is a legal determination outside the scope of this chapter. Many organizations face similar expectations from financial audit, consumer protection and contractual obligations regardless, and the design below satisfies the engineering side of all of them.

### 56.2.3 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No decision record** | Basis never captured. | Schema of stored data per action. | F6 (absent); F5. |
| **Short retention** | Captured but expired. | Retention settings. | F5. |
| **Unversioned policy** | Policy cannot be matched to date. | S7 history. | Policy repository. |
| **Approvals without context** | Approver's view not captured. | X10 record contents. | X10. |
| **No link between action and record** | System actions cannot be joined to decisions. | Identifiers in S6 entries. | S6 audit log. |

### 56.2.4 Evidence Query

```sql
-- Consequential actions in the last 365 days and whether each has a complete decision record
SELECT a.system, a.action_type,
       count(*) AS actions,
       count(d.record_id) AS with_record,
       count(*) FILTER (WHERE d.policy_version IS NOT NULL
                          AND d.bundle_version IS NOT NULL
                          AND d.evidence_refs IS NOT NULL) AS complete,
       count(*) FILTER (WHERE a.requires_approval AND d.approval_ref IS NULL) AS missing_approval
FROM system_actions a
LEFT JOIN f6_decision_records d ON d.action_id = a.action_id
WHERE a.executed_at >= now() - interval '365 days'
GROUP BY 1, 2
ORDER BY actions DESC;
```

### 56.2.5 "Why" Means Different Things to Different Askers

The record must answer several audiences, and each asks a different question. Designing for only one (usually engineers) produces records that the others cannot use.

| Asker | Their question | What the record must provide |
| :--- | :--- | :--- |
| Internal auditor | Was the decision within policy and properly authorized? | Policy version and clause, F2 decision, approval |
| Customer or complaint handler | Why did I get this remedy and not another? | Reason codes and plain rationale tied to evidence |
| Regulator | Can the organization trace and oversee automated decisions? | Complete, tamper-evident records and oversight evidence |
| Legal, in a dispute | What exactly was known and done at the time? | Evidence references at the versions used, timestamps |
| Engineering, after a defect | Which decisions did a faulty version make? | Bundle, model and tool versions, to select affected records |
| Risk, after a policy change | Which decisions relied on the old clause? | Policy clause references |

The last two rows are often overlooked. When a defect is found in a bundle version ([Chapter 20](020-prompt-edit-broke-forty.md)), the ledger is how the organization finds every affected decision and corrects it.

---

## 56.3 Prescriptive Solution

### 56.3.1 Immediate Steps

1. Start writing K3 decision records for every consequential action from now on.
2. Extend trace retention for consequential cases as a stopgap, with access restricted ([Chapter 54](054-secrets-in-traces.md)).
3. Reconstruct what is possible for the audit sample from S6, X10, S7 history and remaining traces, and report honestly what cannot be reconstructed.

### 56.3.2 Durable Fix: Immutable Decision Records

**1. A record is written before the action, and the action carries its identifier.** X4 assembles the record when the agent proposes an action, F2 adds its authorization decision, X10 adds approval if needed, and X9 sends the action to the system with the record identifier ([Chapter 51](051-service-account-full-permissions.md) covers passing case and actor to systems). The outcome is appended when the system responds.

**2. The record holds references and identifiers, plus the minimum content needed.** Evidence is referenced by stable identifiers and content hashes (carrier event identifier, order version, retrieved policy clause identifier). Content that must survive the source's retention is copied, minimized.

**3. Everything that determines behavior is versioned and referenced.** Policy version (S7, [Chapter 3](003-credit-nobody-authorized.md)), behavior bundle version (F3, [Chapter 20](020-prompt-edit-broke-forty.md)), model identifier and version ([Chapter 21](021-provider-updated-model.md)), tool contract versions (K2), evaluation suite version used for release ([Chapter 49](049-approve-agent-for-release.md)).

**4. Approvals record what the approver saw.** X10 stores the presented evidence references and the approver's decision and reason code ([Chapter 44](044-reviewers-approve-without-reading.md)).

**5. Records are append-only and tamper-evident.** Corrections are new records that reference the original. Each record includes a hash of the previous record in its partition, so any alteration breaks the chain. Storage uses write-once retention where available.

**6. Retention matches obligations.** Legal and risk set retention by action type and jurisdiction; personal data in records is minimized and, where obligations allow, pseudonymized.

**7. Reconstruction is a supported operation.** A reconstruction service takes a decision identifier and returns a readable account: what happened, why, under which rules, approved by whom.

```mermaid
sequenceDiagram
    autonumber
    participant X4 as X4 Harness
    participant F2 as F2 Policy
    participant X10 as X10 Approval
    participant F6 as F6 Ledger
    participant X9 as X9 Gateway
    participant S6 as Payments

    X4->>F6: draft record (case, evidence refs, proposed action, versions)
    X4->>F2: authorize
    F2-->>X4: allow, requires approval, policy v2026.11.3 clause 4.2
    X4->>F6: append authorization
    X4->>X10: request approval with record id
    X10-->>X4: approved by approver role, reason code, evidence shown
    X4->>F6: append approval
    X4->>X9: issue_refund with record id
    X9->>S6: refund, reference = record id
    S6-->>X9: refund id
    X9->>F6: append outcome (refund id)
```

**Figure 56.1 Decision record lifecycle.** The record exists before the action and the system of record holds its identifier.

### 56.3.3 Record Content

| Field group | Contents | Why |
| :--- | :--- | :--- |
| Identity | Record id, case id, tenant, timestamp, previous-record hash | Join and tamper evidence |
| Actor | Agent id, bundle version, model id, harness version | Which software decided |
| Principal | On whose behalf (customer, policy, approver) | Accountability |
| Evidence | References and hashes: order version, carrier events, customer message id, retrieved policy clauses | What was known |
| Reasoning summary | Structured reason codes and a short generated rationale | Why, in reviewable form |
| Policy | Policy id, version, clause, F2 decision | Which rules applied |
| Approval | Approver role and id, evidence shown, decision, reason code, time | Human oversight |
| Action | Tool, parameters, idempotency key | What was done |
| Outcome | System response, external reference | What happened |
| Corrections | References to later correcting records | What changed after |

### 56.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Write before action | Latency; ledger on critical path | High-availability ledger; small records |
| Long retention | Storage and privacy obligations | References over copies; minimization |
| Immutability | Errors cannot be edited | Correction records |
| Reason summaries from the model | Rationale may not reflect the actual computation | Reason codes and evidence are primary; summaries are supporting |

### 56.3.5 Residual Risk

- Decisions made before the ledger exists cannot be fully reconstructed.
- A generated rationale is an explanation, not proof of the model's internal process; auditors should be told so.
- Evidence references depend on source systems keeping referenced versions; where they do not, minimal copies are needed.

### 56.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Action is not consequential (read-only, informational) | No decision record; trace only. |
| Regulated tier requires full evidence copies | Copy evidence into the ledger with corresponding retention and access controls. |
| Ledger unavailable | Consequential actions wait; they are not executed without a record. |

### 56.3.7 The Decision Leadership Must Make

1. **No consequential action without a decision record**, including when the ledger is degraded.
2. **Set retention by action type** with legal and risk.
3. **Agree the reconstruction time** the organization commits to (for example, any decision within one business day).

### 56.3.8 Calculated Ledger Load During the Surge

*Calculated expectation, illustrative, using assumptions A1, A2, A3 and A10, with additional assumptions of 1.5 consequential actions per case, four appends per record and about 4 KB per completed record.* At 120 cases per minute (A3), the ledger receives about 180 new records and 720 appends per minute, or 12 writes per second. That is a modest load for any durable store, and the write is on the critical path, so the design target is availability, not throughput. Approval appends follow A10: 10% of cases, or 12 per minute during the surge. Over a 180-minute outage (A2), about 32,400 records are written, roughly 130 MB. A year of normal operation at A1 (12 cases per minute) produces about 9.5 million records, around 38 GB before compression, which multi-year retention can absorb. Evidence copies, where required, dominate storage, which is why the record holds references by default.

---

## 56.4 Engineering Execution

### 56.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | K3 schema; ledger with append-only storage | Platform team |
| 2 | X4, F2, X10, X9 integration | Component owners |
| 3 | Policy, bundle, model versions referenced | Platform team; policy owners |
| 4 | Record id in system-of-record entries | System owners |
| 5 | Retention schedule by action type | Legal; risk |
| 6 | Reconstruction service and report | Platform team |
| 7 | Quarterly reconstruction drill with audit | Internal audit; platform team |

### 56.4.2 Record Example

```json
{
  "record_id": "dr-2026-11-18-000412",
  "prev_hash": "sha256:9c1e…",
  "case_id": "case-…",
  "tenant": "tenant-a",
  "actor": {"agent": "delay-remedy", "bundle": "5.3.2", "model": "model-id@version", "harness": "4.1.0"},
  "principal": {"type": "policy", "id": "auto-remedy-shipping-refund"},
  "evidence": [
    {"type": "carrier_event", "ref": "s9:evt-…", "hash": "sha256:…"},
    {"type": "order_version", "ref": "s1:ORD-…@v7", "hash": "sha256:…"},
    {"type": "policy_clause", "ref": "s7:remedies@2026.11.3#4.2"}
  ],
  "reason_codes": ["carrier_delay_gt_48h", "shipping_fee_refund_eligible"],
  "rationale": "Delivery delayed beyond 48 hours by carrier; shipping fee refund per clause 4.2.",
  "authorization": {"f2_decision": "allow", "policy_version": "2026.11.3", "requires_approval": false},
  "approval": null,
  "action": {"tool": "issue_shipping_refund", "params": {"amount": "7.99", "currency": "EUR"}, "idempotency_key": "case-…:refund:1"},
  "outcome": {"status": "succeeded", "external_ref": "s6:rf-…"}
}
```

Identifiers and amounts are illustrative.

### 56.4.3 Tamper-Evidence Check

```python
"""Verify a ledger partition's hash chain."""
import hashlib
import json


def record_hash(record):
    body = {k: v for k, v in record.items() if k != "hash"}
    return "sha256:" + hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest()


def verify_chain(records):
    prev = None
    for r in records:
        if prev is not None and r["prev_hash"] != prev:
            return False, r["record_id"]
        if r.get("hash") != record_hash(r):
            return False, r["record_id"]
        prev = r["hash"]
    return True, None
```

### 56.4.4 Reconstruction Flow

```mermaid
flowchart LR
    Q["Auditor: why was<br/>refund rf-… issued?"] --> L["Look up record id<br/>from S6 reference"]
    L --> R["F6 record and corrections"]
    R --> E["Resolve evidence refs<br/>S1 order version, S9 event"]
    R --> P["Fetch policy clause<br/>S7 at version"]
    R --> V["Bundle and model versions<br/>F3, release evidence"]
    R --> A["Approval with evidence shown"]
    E --> O["Reconstruction report"]
    P --> O
    V --> O
    A --> O
```

**Figure 56.2 Reconstruction.** Every element of the report comes from a versioned, referenced source.

### 56.4.5 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Ledger write failure | Action waits and retries; case escalated if the ledger stays unavailable beyond the step deadline |
| Chain verification | Daily per partition; failure pages security |
| Retention enforcement | Automated by action type; legal hold supported |
| Access | Read-logged; audit, risk, legal, operations |

---

## 56.5 Verification

### 56.5.1 Reproducible Test

1. Select a random sample of consequential decisions across agents, tenants and months.
2. For each, run the reconstruction service and have an auditor confirm the report answers: what, why, under which policy version, by which agent and model version, approved by whom, with what evidence.
3. Alter one stored record in a test partition and confirm chain verification fails.
4. Make the ledger unavailable in test and confirm no consequential action executes.

### 56.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Sampled decisions fully reconstructed | 100% of decisions made after ledger go-live |
| Reconstruction time | Within the agreed time (for example, one business day) |
| Consequential actions without a record | Zero |
| Chain verification | Passes daily; detects test tampering |

### 56.5.3 Sign-Off Evidence

- Reconstruction drill results signed by internal audit.
- Retention schedule approved by legal.
- Ledger completeness query results.

### 56.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| System actions without record id | Any |
| Ledger write latency or errors | Above threshold |
| Chain verification failure | Any |
| Reconstruction requests overdue | Any |

---

## 56.6 Leadership Directive

> **Directive: every consequential agent decision can be explained from an immutable record, on demand, for as long as obligations require.**
>
> **Owner:** Chief risk officer or head of internal audit, with the head of platform engineering.
>
> **Deliver:** decision records for all new consequential actions now; versioned references, approval context, tamper evidence, retention schedule and reconstruction service within two quarters.
>
> **Evidence to bring to review:** quarterly reconstruction drill results and ledger completeness.
>
> **Escalate immediately if:** any consequential action executes without a record; chain verification fails; or a reconstruction cannot be completed.

---

## References

Retrieved 2026-12-11.

1. Regulation (EU) 2024/1689 (Artificial Intelligence Act), Article 12 "Record-keeping." Text consulted at <https://artificialintelligenceact.eu/article/12/>; official text <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>.
