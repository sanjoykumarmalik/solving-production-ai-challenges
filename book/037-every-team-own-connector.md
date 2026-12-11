# Chapter 37. Every Team Built Its Own Connector to the Order System

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X9 Tool Gateway** is the single path from agents to external systems: it authenticates, authorizes with **F2 Policy Decision Service**, applies idempotency ([Chapter 28](028-timeout-after-booking-retry.md)), contract checks ([Chapter 32](032-order-api-changed-old-way.md)), rate limits and logging. This chapter addresses what happens when teams bypass it: several connectors to the same system, each with its own credentials, retry logic and audit gaps. It standardizes integration through the gateway, uses a standard protocol such as the Model Context Protocol (MCP) where it fits, defines a conformance suite for connectors, and retires duplicates.

---

## 37.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

An audit of agent access to the order management system (S1) found five separate connectors. The returns team had built one into its agent. The customer service pilot had another. Two analytics experiments had their own. The platform's X9 adapter was the fifth. They used three different service accounts, two of which had write permissions that their agents did not need ([Chapter 51](051-service-account-full-permissions.md)). Two connectors retried failed writes without idempotency keys. One logged full request bodies, including customer addresses, to a general-purpose log store ([Chapter 54](054-secrets-in-traces.md)). Only the X9 adapter recorded tool calls in the trace store and decision ledger.

The audit started because the order system team saw a load spike they could not attribute: one of the experimental connectors was polling for order changes every few seconds.

| Item | Detail |
| :--- | :--- |
| Symptom | Multiple independently built connectors to the same system, with inconsistent authorization, retries, logging and load behavior. |
| Expected behavior | All agent access to external systems goes through X9; connectors are built once, conform to a suite of required behaviors, and are reused across agents. |
| Observed behavior | Five connectors; three service accounts; inconsistent safety properties; unattributable load. |
| Business exposure | Excess privilege, duplicate writes, data exposure in logs, gaps in audit trail, load incidents on systems of record. |
| Urgency | High for connectors with write access; medium otherwise. |
| Accountable decision-maker | Head of platform engineering, with the chief information security officer for access. |
| Recommended first action | Inventory all agent connectors; revoke write permissions from any connector not behind X9; route writes through X9 immediately. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X9 Tool Gateway; F2 Policy Decision Service; F1 Agent Registry; F5 Telemetry and Trace Store; S1 Order Management System. |

---

## 37.2 Diagnosis

### 37.2.1 Why Teams Build Their Own

Duplicated connectors are a symptom of a platform that is slower to use than to bypass. Teams build their own when the gateway lacks the operation they need, when adding it requires a long queue, or when they do not know it exists. Each local decision is reasonable; the sum is a fleet with no consistent controls ([Chapter 95](095-platform-team-bottleneck.md) addresses the platform-team bottleneck).

| Property | X9 adapter | Typical team-built connector |
| :--- | :--- | :--- |
| Authorization through F2 | Yes | Rarely; uses its own service account |
| Least-privilege credentials | Yes, per tool | Often broad, shared |
| Idempotency and action ledger | Yes | Rarely |
| Contract version pinning | Yes | Rarely |
| Rate limiting toward the system | Yes, shared budget | Per connector, uncoordinated |
| Trace and decision record | Yes | Local logs at best |
| Data redaction in logs | Yes | Inconsistent |

### 37.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Gateway missing operations** | Teams needed calls X9 did not offer. | Connector operations not in X9 catalog. | Connector code; X9 registry. |
| **Slow onboarding** | Adding a tool to X9 took weeks. | Lead time for tool requests. | Platform team backlog. |
| **No enforcement** | Network and credential policy allowed direct access. | Agents reach S1 without passing X9. | Network policy; credential inventory. |
| **Unknown platform** | Teams were unaware of X9. | Team interviews; documentation reach. | Teams. |
| **Protocol mismatch** | Teams' agent frameworks expected a different tool interface. | Connectors built to framework-specific interfaces. | Connector code. |

### 37.2.3 Evidence Query

```sql
-- Calls to S1 observed at the system's edge, attributed by credential, vs. calls seen by X9
SELECT e.client_credential,
       count(*) AS s1_calls,
       sum(CASE WHEN x.call_id IS NOT NULL THEN 1 ELSE 0 END) AS seen_by_x9,
       sum(CASE WHEN e.method IN ('POST', 'PUT', 'PATCH', 'DELETE') THEN 1 ELSE 0 END) AS writes
FROM s1_edge_access_log e
LEFT JOIN x9_tool_calls x ON x.downstream_request_id = e.request_id
WHERE e.ts >= now() - interval '7 days'
GROUP BY e.client_credential
ORDER BY s1_calls DESC;
```

Any credential with calls not seen by X9 is a bypass; any with writes is urgent.

```mermaid
flowchart LR
    subgraph Before["Observed"]
        A1["Returns agent"] --> C1["Connector A<br/>(own account, writes)"]
        A2["Service pilot"] --> C2["Connector B<br/>(own account)"]
        A3["Experiment 1"] --> C3["Connector C<br/>(polling)"]
        A4["Experiment 2"] --> C4["Connector D"]
        A5["Order exception agent"] --> X9a["X9 adapter"]
        C1 --> S1a["S1"]
        C2 --> S1a
        C3 --> S1a
        C4 --> S1a
        X9a --> S1a
    end
```

**Figure 37.1 Observed state.** Four of five paths bypass every platform control.

### 37.2.4 The Cost of Duplication

Duplication has a cost that is easy to underestimate because it is spread across teams.

| Cost | How it appears | Who pays |
| :--- | :--- | :--- |
| Repeated build effort | Each team writes authentication, retries, pagination, error mapping | Every team building a connector |
| Repeated incident exposure | A provider change ([Chapter 32](032-order-api-changed-old-way.md)) breaks five connectors, each discovered separately | Each team, plus customers |
| Privilege sprawl | Each connector's credential is scoped by its builder, often broadly | Security, auditors |
| Load unpredictability | Uncoordinated rates toward the system of record | System-of-record team, other consumers |
| Audit gaps | Actions without decision records or traces | Compliance, incident responders ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)) |
| Inconsistent behavior | The same action behaves differently by which agent took it | Customers, operations |

The last row matters for fairness and trust: if the returns agent's refund connector rounds amounts differently from the order exception agent's, two customers in the same situation receive different outcomes ([Chapter 45](045-segments-get-worse-remedies.md)).


---

## 37.3 Prescriptive Solution

### 37.3.1 Immediate Containment

1. Inventory connectors from S1 access logs and credential records.
2. Revoke write permissions from credentials not used by X9; route writes through X9.
3. Stop the polling connector and replace it with event subscriptions ([Chapter 63](063-fifty-thousand-workflows-waiting.md)).
4. Purge logs containing customer data written by connectors outside the trace store's redaction rules ([Chapter 54](054-secrets-in-traces.md)).

### 37.3.2 Durable Fix: One Gateway, One Connector per System, a Standard Protocol

**1. All agent access to external systems goes through X9.** Network policy and credential issuance enforce it: agent runtimes have no network route to systems of record except through X9, and system-of-record credentials are issued only to X9.

**2. One connector per system, owned and shared.** Each external system has one connector, owned by a named team (often the system-of-record team or an integration team), exposing a catalog of tools that any authorized agent can use. New operations are added to that connector, not built elsewhere.

**3. A standard tool protocol where it fits.** The Model Context Protocol defines how servers expose tools that "can be invoked by language models," with discovery through `tools/list` and invocation through `tools/call` [1]. Using a standard protocol between the gateway and connectors lets teams write a connector once and use it from any agent framework the platform supports. The specification places obligations on servers that align with the gateway's needs: servers "MUST" validate all tool inputs, implement proper access controls, rate limit tool invocations and sanitize tool outputs [1]. In this design, X9 acts as the MCP client toward connectors (or hosts them), and exposes the approved tools to agent harnesses.

**4. Protocol versions are managed.** The current MCP revision requires protocol metadata on every request, including the protocol version [1], and connectors and the gateway must agree on versions. X9 records the protocol version per connector and tests upgrades like any contract change ([Chapter 32](032-order-api-changed-old-way.md)).

**5. Connectors pass a conformance suite.** Before a connector's tools are available to agents, it passes a suite that checks required behaviors: authentication and authorization, idempotency for side-effecting tools, error semantics, rate limiting, redaction, response contracts and tool definitions to the standard ([Chapter 31](031-tool-description-misled-model.md)).

**6. Onboarding is fast.** The platform publishes connector templates and an onboarding path measured in days, so that building inside the platform is easier than building around it.

```mermaid
flowchart LR
    subgraph Agents
        H1["Returns harness"]
        H2["Service harness"]
        H3["Order exception harness"]
    end
    subgraph X9["X9 Tool Gateway"]
        AUTH["AuthN/AuthZ (F2)"]
        POL["Idempotency, contracts,<br/>rate limits, redaction"]
        TR["Trace (F5), ledger"]
    end
    subgraph Conn["Connectors (one per system, MCP)"]
        CS1["S1 connector<br/>(owned by integration team)"]
        CS3["S3 connector"]
        CS6["S6 connector"]
    end
    H1 --> AUTH
    H2 --> AUTH
    H3 --> AUTH
    AUTH --> POL --> TR
    TR --> CS1 --> S1b["S1"]
    TR --> CS3 --> S3b["S3"]
    TR --> CS6 --> S6b["S6"]
```

**Figure 37.2 Target state.** Every harness reaches every system through the same controls and the same connector.

### 37.3.3 Conformance Suite

| Area | Test | Pass condition |
| :--- | :--- | :--- |
| Authorization | Call a tool without the required scope | Rejected |
| Least privilege | Inspect connector credential permissions | Only permissions needed by registered tools |
| Idempotency | Commit-then-timeout injection ([Chapter 28](028-timeout-after-booking-retry.md)) | Exactly one effect |
| Error semantics | Validation, not-found, rate-limit, unavailable | Structured errors with retry guidance ([Chapter 26](026-agent-loops-forty-tool-calls.md)) |
| Rate limiting | Burst above configured rate | Throttled with retry-after, no downstream overload |
| Redaction | Call with personal data | Logs and traces contain redacted values only |
| Contracts | Consumer contract tests ([Chapter 32](032-order-api-changed-old-way.md)) | Pass against current provider version |
| Tool definitions | Registry linter ([Chapter 31](031-tool-description-misled-model.md)) | Meets standard |
| Protocol | Version negotiation and required metadata | Conforms to the platform's supported revision |

### 37.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Central gateway is a dependency | Gateway outages affect all agents | High-availability design; recovery objectives in [Chapter 1](001-enterprise-agent-fleet-platform.md) |
| Connector owners become a bottleneck | New operations wait for the owning team | Contribution model: other teams contribute operations, owners review |
| Migration effort | Existing connectors must be retired | Prioritize by write access and data sensitivity |
| Protocol churn | Standard protocols evolve | Pin and test versions; upgrade deliberately |

### 37.3.5 Residual Risk

- Experiments may still create shadow paths if network enforcement has gaps; periodic access-log audits catch them.
- A shared connector's defect affects every agent using it; conformance tests and canaries reduce this.
- Third-party MCP servers bring their own risks ([Chapter 58](058-third-party-tool-server-compromised.md)).

### 37.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Read-only access to public data | Gateway still recommended for audit and rate limits; conformance can be lighter. |
| System offers its own MCP server | Use it behind X9, treating its tool definitions and annotations as untrusted until reviewed. |
| Agent framework cannot speak the standard protocol | X9 exposes tools in the framework's format; connectors remain standard behind it. |

### 37.3.7 The Decision Leadership Must Make

1. **Mandate the gateway** as the only path to external systems for agents, enforced by network and credential policy.
2. **Assign connector ownership** per system, with a contribution model.
3. **Fund fast onboarding** so that the gateway is the easiest path.

---

## 37.4 Engineering Execution

### 37.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Inventory, revoke bypass writes, stop polling | Platform team; security |
| 2 | Network policy: agents reach systems only via X9 | Platform operations; security |
| 3 | Credential issuance only to X9 and connectors | Security |
| 4 | Assign connector owners; publish catalogs | Head of platform engineering |
| 5 | Conformance suite in CI for connectors | Platform team |
| 6 | Migrate team connectors' operations into shared connectors | Owning teams; platform team |
| 7 | Onboarding templates and lead-time target | Platform team |

### 37.4.2 Connector Registration

```yaml
# F1/X9 connector registration (illustrative)
connector: s1-order-management
system: S1
owner: order-integration-team
protocol: mcp
protocol_revision: "2026-07-28"
credential: vault://x9/s1-order-management     # issued only to this connector
tools:
  - get_order
  - get_order_history
  - update_order_fields          # conditional, field-level (Chapter 34)
  - issue_shipping_refund        # idempotent, read-back (Chapters 28, 32)
rate_limits:
  shared_budget_per_minute: 1200
  per_tenant_share: fair          # Chapter 70
conformance:
  suite_version: 7
  last_passed: 2026-12-09
consumers_allowed: [order-exception, returns, customer-service]
```

### 37.4.3 Bypass Detection

```python
"""Daily bypass detection: system-of-record access not attributable to X9."""


def find_bypasses(edge_log_rows, x9_request_ids, allowed_credentials):
    findings = []
    by_cred = {}
    for row in edge_log_rows:
        c = by_cred.setdefault(row["credential"], {"calls": 0, "writes": 0, "unattributed": 0})
        c["calls"] += 1
        if row["method"] in ("POST", "PUT", "PATCH", "DELETE"):
            c["writes"] += 1
        if row["request_id"] not in x9_request_ids:
            c["unattributed"] += 1
    for cred, c in by_cred.items():
        if cred not in allowed_credentials or c["unattributed"] > 0:
            severity = "critical" if c["writes"] else "high"
            findings.append({"credential": cred, **c, "severity": severity})
    return sorted(findings, key=lambda f: (f["severity"] != "critical", -f["calls"]))
```

### 37.4.4 Rollout Controls and Recovery

```mermaid
flowchart TD
    INV["Inventory connectors"] --> W{"Has write access?"}
    W -- "yes" --> R1["Revoke now, route via X9"]
    W -- "no" --> R2["Schedule migration"]
    R1 --> MIG["Move operations into<br/>shared connector"]
    R2 --> MIG
    MIG --> CONF["Conformance suite"]
    CONF --> NET["Close network path"]
    NET --> AUD["Daily bypass audit"]
```

**Figure 37.3 Migration sequence.** Write access is removed first; network paths are closed last, after operations exist in the shared connector.

| Control | Setting |
| :--- | :--- |
| Network path from agent runtimes to systems of record | Denied except through X9 |
| Connector credentials | Issued per connector, least privilege |
| Conformance | Required before tools are visible to agents; re-run on connector changes |
| Bypass audit | Daily, findings routed to security |

### 37.4.5 Contribution Model

Connector ownership must not become the new bottleneck. The platform publishes a contribution model:

| Step | Who | Target time |
| :--- | :--- | :--- |
| Request a new operation with a use case and consumer contract ([Chapter 32](032-order-api-changed-old-way.md)) | Requesting team | — |
| Triage: accept, adjust or redirect to an existing tool | Connector owner | 2 working days |
| Implement from template, or the requesting team implements and the owner reviews | Either | 1–2 weeks |
| Conformance suite and tool definition review | Platform CI; owner | Automated |
| Release to requesting team's harness, then to others | Owner | With bundle release |

The template carries the required behaviors (authentication through the gateway, idempotency hooks, structured errors, redaction), so a contributed operation is conformant by construction in most cases. The time targets are examples; each organization sets its own and measures against them.

### 37.4.6 Runbook: Bypass Detected

| Step | Action |
| :--- | :--- |
| 1 | Identify the credential's owner and the agent using it |
| 2 | If it has write access, revoke writes immediately and notify the owner |
| 3 | Determine which operations it uses that the shared connector lacks |
| 4 | Fast-track those operations through the contribution model |
| 5 | Close the network path once the agent is migrated |


---

## 37.5 Verification

### 37.5.1 Reproducible Test

1. **Network test:** from an agent runtime, attempt a direct connection to S1; it must fail.
2. **Credential test:** confirm no agent runtime holds S1 credentials.
3. **Conformance:** each shared connector passes the suite.
4. **Bypass audit:** inject a test request with an unregistered credential in a test environment; the audit flags it.

### 37.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Agent calls to external systems not passing X9 | Zero |
| Connectors per external system | One |
| Connectors passing conformance | 100% |
| Credentials with write access not belonging to X9 connectors | Zero |
| Tool onboarding lead time | Within agreed target |

### 37.5.3 Sign-Off Evidence

- Connector inventory before and after.
- Network and credential test results.
- Conformance results per connector.
- Bypass audit history.

### 37.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Bypass audit findings | Any |
| Load on systems of record by connector | Above shared budget |
| Tool request lead time | Above target (risk of new bypasses) |
| Conformance failures after connector changes | Any |

---

## 37.6 Leadership Directive

> **Directive: agents reach external systems only through the tool gateway, using one conforming connector per system.**
>
> **Owner:** Head of platform engineering, with the chief information security officer.
>
> **Deliver:** inventory and revocation of bypass write access now; network and credential enforcement, connector ownership, conformance suite, migration of team connectors and fast onboarding within one quarter.
>
> **Evidence to bring to review:** connector inventory, bypass audit results, conformance results and onboarding lead time.
>
> **Escalate immediately if:** any bypass with write access is found; onboarding lead time grows beyond target; or a team requests an exception to build its own connector.

---

## References

Retrieved 2026-12-11.

1. Model Context Protocol. "Tools." Specification, revision 2026-07-28. <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>
