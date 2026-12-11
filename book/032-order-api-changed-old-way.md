# Chapter 32. The Order System API Changed and the Agent Kept Calling It the Old Way

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), every call to a system of record passes through an adapter in the **X9 Tool Gateway**, described by a **K2 Tool Contract**. The **S1 Order Management System** is owned by another team with its own release schedule. This chapter addresses the most dangerous kind of integration change: one where calls keep succeeding but their meaning has changed. It introduces consumer-driven contract tests owned jointly with system-of-record teams, versioned adapters, and runtime checks that stop writes when the platform cannot verify the contract it is using.

---

## 32.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The order management team released a new version of its order update API. Among several changes, the field `refund_amount`, which had meant "amount to refund in the order's currency, in minor units," was redefined to mean "amount in major units," and a new field `refund_amount_minor` was added for the old meaning. The old field was still accepted. The release notes mentioned the change in one line.

The agent's adapter kept sending `refund_amount` in minor units. Every call succeeded. For three days, every shipping refund issued through the order system was one hundred times larger than intended, capped only by the order system's own maximum-refund check, which limited the damage on high-value orders but not on ordinary ones. The finance team found the problem during a daily reconciliation.

| Item | Detail |
| :--- | :--- |
| Symptom | After a system-of-record API change, agent calls kept succeeding but wrote values with a changed meaning. |
| Expected behavior | Changes to fields the platform depends on are detected before release by contract tests; writes use only verified contract versions; runtime checks catch semantic mismatches. |
| Observed behavior | No contract tests; adapter unaware of the change; success responses masked the error. |
| Business exposure | Large overpayments; financial recovery effort; customer confusion when refunds are corrected. |
| Urgency | Critical. |
| Accountable decision-maker | Head of platform engineering, with the S1 owner. |
| Recommended first action | Stop refund writes through the adapter, quantify overpayments from S6 records, and agree a recovery approach with finance. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X9 Tool Gateway (adapters); K2 Tool Contract; S1 Order Management System; S6 Payments and Credits. |

---

## 32.2 Diagnosis

### 32.2.1 Breaking Changes That Do Not Break

Integration failures that produce errors are visible and usually fixed fast. The harmful ones are changes that keep calls succeeding:

| Change | Why calls still succeed | Effect |
| :--- | :--- | :--- |
| Field meaning or unit changed | Same name, same type | Wrong values written |
| Default value changed | Field omitted by consumer | Different behavior for unchanged calls |
| Enumeration value reinterpreted | Value still valid | Different state set |
| Field deprecated and ignored | Accepted, silently dropped | Intended write does not happen |
| Validation relaxed | Bad values now accepted | Errors that used to be caught now persist |
| Response field renamed, old name kept with stale data | Parsing works | Agent reasons on stale facts |

None of these is caught by schema compatibility alone. They require tests that check the **meaning** the consumer depends on.

### 32.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No consumer contract** | S1 did not know which fields and meanings the platform relied on. | No registered contract for the platform as consumer. | S1 team; contract broker. |
| **Adapter not version-aware** | Adapter did not know which API version it was calling. | Requests lack version header; responses not checked for version. | X9 adapter code. |
| **No semantic runtime check** | Nothing compared the refund written with the refund decided. | Refund in S6 differs from K3 decision amount. | S6; F6. |
| **Change communicated weakly** | One-line release note. | S1 release notes. | S1 change log. |
| **No reconciliation alert sooner** | Daily reconciliation found it after three days. | Reconciliation schedule and thresholds. | Finance operations. |

### 32.2.3 Evidence Query

```sql
-- Decided refund (K3) vs. refund recorded in payments (S6), by day
SELECT date_trunc('day', d.decided_at) AS day,
       count(*) AS refunds,
       sum(CASE WHEN p.amount_minor <> d.amount_minor THEN 1 ELSE 0 END) AS mismatches,
       avg(p.amount_minor::numeric / NULLIF(d.amount_minor, 0)) AS avg_ratio
FROM f6_decisions d
JOIN s6_refunds p ON p.case_id = d.case_id AND p.decision_id = d.decision_id
WHERE d.remedy_type = 'shipping_refund'
  AND d.decided_at >= :s1_release - interval '7 days'
GROUP BY 1
ORDER BY 1;
```

A ratio near 100 from the release date onward confirms the unit change. The same query, run continuously, is the runtime check this incident lacked.

```mermaid
sequenceDiagram
    autonumber
    participant X4 as X4 Remedy step
    participant X9 as X9 Adapter (old contract)
    participant S1 as Order system (new version)
    participant S6 as Payments

    X4->>X9: refund 450 (minor units)
    X9->>S1: refund_amount = 450
    Note over S1: new meaning: major units
    S1->>S6: refund 450.00
    S1-->>X9: 200 OK
    X9-->>X4: success
    Note over X4,S6: decided 4.50, paid 450.00
```

**Figure 32.1 Reconstruction.** Every call succeeded; every refund was wrong.

### 32.2.4 Why the Agent Could Not Have Noticed

It is tempting to expect an intelligent agent to notice that something is wrong. In this incident it had no way to. The agent decided a refund of 4.50, called a tool, and received a success response. The tool's response did not include the amount actually paid, so nothing in the agent's context contradicted its belief. Even if it had, the agent's job at that point was to proceed to notification, not to audit the payments system.

This is a general point about agent platforms. Agents are not integration monitors. Semantic integrity between the platform and systems of record must be enforced by deterministic mechanisms (contracts, version checks, read-back), and tool responses should report the effect that actually occurred ([Chapter 26](026-agent-loops-forty-tool-calls.md)), so that a mismatch is at least visible in the trace. The design principle is that **the gateway, not the model, is responsible for knowing whether a write did what was intended.**


---

## 32.3 Prescriptive Solution

### 32.3.1 Immediate Containment

1. Stop refund writes through the adapter. Route refunds to a manual path until the adapter is fixed.
2. Quantify overpayments by comparing decided amounts (K3) with paid amounts (S6); agree recovery with finance and customer service, respecting consumer rules on reclaiming funds.
3. Fix the adapter to send `refund_amount_minor`, verified against the S1 team's specification and a test in S1's staging environment.

### 32.3.2 Durable Fix: Contracts the Provider Must Honor

**1. Consumer-driven contract tests.** The platform publishes, for each system of record, a contract describing exactly the requests it sends and the response fields and meanings it relies on, with examples. The system-of-record team runs these contracts in its own build: a change that breaks them fails S1's build, before release. This approach was described by Ian Robinson as consumer-driven contracts, in which "provider contracts emerge to meet consumer expectations and demands" [1]. Contract-testing tools implement the pattern; the choice of tool matters less than the agreement that the provider runs the consumer's tests.

**2. Contracts include semantics, not only shape.** Each contract states units, currencies, enumerations and their meanings, and includes example interactions with expected effects ("a refund of 450 minor units results in a payment of 4.50 in the order currency"). Where possible, the provider's test verifies the effect in its test environment.

**3. Adapters are versioned and pin the provider version.** The adapter sends an explicit API version and checks the version in the response. A response from an unverified version blocks writes and alerts. Reads may continue with a warning when the response shape is still verified.

**4. A contract registry records verification status.** For each adapter and provider version, the registry records whether the contract has been verified. X9 refuses writes through any adapter whose current provider version lacks a verified contract.

**5. Runtime semantic checks on consequential writes.** After a consequential write (refund, credit, booking), the adapter or a follow-up step reads back the effect (amount paid, booking created) and compares it with the decision. A mismatch stops further writes through that adapter and opens an incident ([Chapter 87](087-page-someone-for-wrong-answer.md)).

**6. Change notice is part of the agreement.** System-of-record teams commit to a notice period and a deprecation process for fields in the platform's contract, recorded in the integration agreement.

```mermaid
flowchart LR
    subgraph Platform
        CT["Consumer contract<br/>(requests, fields, meanings,<br/>example effects)"]
        AD["X9 adapter<br/>pinned to verified version"]
        RB["Read-back check<br/>after consequential writes"]
    end
    subgraph S1Team["Order system team"]
        BUILD["S1 build runs<br/>platform contract tests"]
        REL["S1 release"]
    end
    REG["Contract registry:<br/>adapter × provider version → verified?"]
    CT --> BUILD
    BUILD -- "pass" --> REL
    BUILD -- "fail" --> STOP["Release blocked or<br/>coordinated change"]
    BUILD --> REG
    REG --> AD
    AD --> RB
    RB -- "mismatch" --> HALT["Halt writes, incident"]
```

**Figure 32.2 Contract lifecycle.** The provider's build is the first line of defense; the registry and read-back are the second and third.

### 32.3.3 Coordinated Change

When a system-of-record team needs to change something in the platform's contract, the change follows a coordinated path:

```mermaid
sequenceDiagram
    autonumber
    participant S1 as Order system team
    participant P as Platform team
    participant REG as Contract registry
    participant X9 as X9 Adapter

    S1->>P: proposed change with notice period
    P->>P: update consumer contract for new version
    P->>X9: adapter supports both versions
    S1->>S1: build runs old and new contracts
    S1->>REG: new version verified
    S1->>S1: release new version alongside old
    X9->>REG: switch to new version after verification
    S1->>S1: deprecate old version after agreed period
```

**Figure 32.3 Coordinated change.** The provider runs both contracts until the consumer has switched.

### 32.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Provider teams run consumer tests | Extra work and a new dependency in their build | Agreement at leadership level; tests limited to what the platform uses |
| Writes blocked on unverified versions | Agent writes may stop after an uncoordinated release | That outcome is better than silent wrong writes; manual path available |
| Read-back costs a call | Extra load on systems of record | Only for consequential writes |
| Dual-version adapters | More adapter code during transitions | Time-limited by deprecation agreements |

### 32.3.5 Residual Risk

- Semantics not captured in the contract remain unprotected; contracts grow from incidents.
- A provider that releases without running contracts (emergency fixes) bypasses the first line; version checks and read-back remain.
- Read-back verifies the immediate effect, not downstream consequences in other systems.

### 32.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| System of record is a vendor product with no ability to run consumer tests | Run contracts against each vendor release in a test environment before upgrading production; pin versions. |
| Read-only integration | Contracts still valuable; blocking is replaced by warnings and fact-freshness checks ([Chapter 7](007-memory-disagrees-with-order-system.md)). |
| Provider is an external carrier API | Monitor provider changelogs, run contracts against their sandbox on a schedule, and rely more on read-back. |

### 32.3.7 The Decision Leadership Must Make

1. **Agree with system-of-record owners** that they run the platform's consumer contracts in their builds.
2. **Approve the rule** that agent writes stop when the contract version is unverified.
3. **Set change-notice and deprecation terms** in integration agreements.

---

## 32.4 Engineering Execution

### 32.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Stop refund writes; quantify and recover overpayments | Platform team; finance; customer service |
| 2 | Fix adapter for new field | Platform team |
| 3 | Consumer contracts for S1 and S6 with semantic examples | Platform team |
| 4 | Contracts in S1 and S6 builds | S1 and S6 teams |
| 5 | Contract registry and write gating in X9 | Platform team |
| 6 | Read-back checks for consequential writes | Platform team |
| 7 | Integration agreements with notice terms | Head of platform engineering with S1 and S6 owners |

### 32.4.2 Consumer Contract Excerpt

```yaml
# Consumer contract: platform → order management system (S1)
consumer: agent-platform
provider: order-management
provider_api_version: "2026-11"
interactions:
  - name: issue_shipping_refund
    request:
      method: POST
      path: /orders/{order_id}/refunds
      headers: {Api-Version: "2026-11", Idempotency-Key: "<key>"}
      body:
        refund_amount_minor: 450
        currency: EUR
        reason_code: carrier_delay
    response:
      status: 201
      body_fields:
        refund_id: {type: string}
        amount_minor: {type: integer, equals_request: refund_amount_minor}
        currency: {type: string, equals_request: currency}
    semantics:
      - "refund_amount_minor is in minor units of the order currency"
      - "a refund of 450 EUR minor units results in a payment of 4.50 EUR"
    effect_check:
      system: payments
      query: "refund by refund_id"
      expect: {amount_minor: 450, currency: EUR}
```

### 32.4.3 Write Gating and Read-Back

```python
"""Adapter write gating by contract verification, with read-back."""


class ContractUnverified(Exception):
    pass


class EffectMismatch(Exception):
    pass


def write_refund(adapter, registry, decision, send, read_back, halt):
    version = adapter.pinned_version
    if not registry.is_verified(adapter.name, version):
        raise ContractUnverified(f"{adapter.name} has no verified contract for {version}")
    resp = send(
        headers={"Api-Version": version, "Idempotency-Key": decision["idempotency_key"]},
        body={"refund_amount_minor": decision["amount_minor"],
              "currency": decision["currency"],
              "reason_code": decision["reason_code"]},
    )
    if resp.headers.get("Api-Version") != version:
        halt(adapter.name, reason="response version differs from pinned version")
        raise ContractUnverified("response version mismatch")
    effect = read_back(resp.body["refund_id"])
    if effect["amount_minor"] != decision["amount_minor"] or effect["currency"] != decision["currency"]:
        halt(adapter.name, reason="refund effect differs from decision")
        raise EffectMismatch({"decided": decision["amount_minor"], "effect": effect["amount_minor"]})
    return resp.body
```

`halt` sets the adapter's write state to blocked in the registry, so all subsequent writes through it fail fast until a human clears it.

### 32.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Writes through adapters without verified contracts | Refused |
| Read-back on consequential writes | Required for refunds, credits, bookings |
| Halt on mismatch | Automatic, cleared by a human after investigation |
| Reconciliation | Hourly comparison of K3 decisions with S6 effects during the first month after any provider change |

Recovery of overpayments follows finance and consumer rules; corrections are made through the normal remedy path as compensating actions ([Chapter 33](033-rebooking-succeeded-refund-failed.md)), recorded and linked to the original decisions.

### 32.4.5 Contract Inventory

The platform maintains an inventory of every system it writes to, with the state of its contract protections. The inventory is reviewed quarterly with system-of-record owners.

| System | Writes | Consumer contract in provider build | Version pinning | Read-back | Notice terms agreed |
| :--- | :--- | :--- | :--- | :--- | :--- |
| S1 Order management | Refunds, order status, addresses | Required | Required | Refunds, address changes | Required |
| S2 Carrier APIs | Bookings, cancellations | Not possible (external); sandbox contract runs on schedule | Required | Bookings | Monitor changelogs |
| S3 Warehouse management | Holds, releases | Required | Required | Holds | Required |
| S5 Notification service | Messages | Required | Required | Delivery status | Required |
| S6 Payments and credits | Credits, refunds | Required | Required | All writes | Required |
| S8 Returns management | Return authorizations | Required | Required | Authorizations | Required |

### 32.4.6 Runbook: Read-Back Mismatch

| Step | Action |
| :--- | :--- |
| 1 | Confirm the adapter is halted; confirm the manual path is active for affected actions |
| 2 | Compare the provider's current version with the pinned version and the registry |
| 3 | Contact the system-of-record owner with the mismatch example |
| 4 | Quantify affected writes since the last verified state using decision-versus-effect reconciliation |
| 5 | Fix the adapter or contract, re-verify, then clear the halt |


---

## 32.5 Verification

### 32.5.1 Reproducible Test

1. **Provider build test:** in S1's staging, apply the incident's change (redefining `refund_amount`); the platform contract must fail S1's build.
2. **Version gating test:** point the adapter at a provider version not in the registry; writes are refused, reads warn.
3. **Read-back test:** simulate a provider that pays a different amount than requested; the adapter halts and raises a mismatch.
4. **Coordinated change test:** run old and new contracts in parallel; switch the adapter; confirm no write uses an unverified version.

### 32.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Systems of record with consumer contracts in provider builds | 100% of those receiving agent writes |
| Production writes through unverified contract versions | Zero |
| Consequential writes with read-back | 100% |
| Mismatches detected by read-back in test | 100% |
| Time to detect a semantic mismatch in production | Within one write (read-back), not days |

### 32.5.3 Sign-Off Evidence

- Contract files and provider build results.
- Registry state for each adapter.
- Read-back and gating test results.
- Overpayment recovery report.

### 32.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Read-back mismatches | Any |
| Adapter halts | Any |
| Provider version changes observed in responses | Any not in registry |
| Decision vs effect reconciliation | Any discrepancy |

---

## 32.6 Leadership Directive

> **Directive: no agent writes to a system of record through a contract we have not verified, and every consequential write is checked against what we decided.**
>
> **Owner:** Head of platform engineering, with system-of-record owners.
>
> **Deliver:** stop and recover refunds now; consumer contracts in provider builds, version-pinned adapters with write gating, read-back checks and integration agreements within one quarter.
>
> **Evidence to bring to review:** provider build results with platform contracts, registry state, and read-back mismatch history.
>
> **Escalate immediately if:** any read-back mismatch occurs; a system-of-record team declines to run consumer contracts; or a provider release changes a field in the contract without notice.

---

## References

Retrieved 2026-12-11.

1. Robinson, I. "Consumer-Driven Contracts: A Service Evolution Pattern." martinfowler.com, 12 June 2006. <https://martinfowler.com/articles/consumerDrivenContracts.html>
