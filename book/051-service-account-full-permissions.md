# Chapter 51. The Agent Runs With the Service Account's Full Permissions

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **F8 Tenant and Identity Service** issues identities and credentials, and the **X9 Tool Gateway** uses them to call external systems. This chapter addresses a common shortcut: one service account with broad write access, shared by every agent and every action. It replaces standing broad privileges with delegated, per-action, least-privilege credentials that identify both the agent and the principal on whose behalf it acts.

---

## 51.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A security review traced the credentials used by agent tool calls. Every call to the order system (S1), payments (S6), warehouse (S3) and returns (S8) used the same service account. It had been created during the pilot with administrator-level access "to avoid permission errors." It could cancel any order, issue refunds of any size, change any customer's address, and read every customer record in every tenant. The service account's key was stored in the gateway configuration and in two team-built connectors ([Chapter 37](037-every-team-own-connector.md)). Audit logs in each system recorded the service account as the actor, so no system could tell which agent, which case or which customer request had caused an action.

No misuse had been found. The review's finding was that any successful injection ([Chapter 50](050-carrier-email-cancel-order.md)), any defect in a tool, or any leak of the key would have had the full reach of that account.

| Item | Detail |
| :--- | :--- |
| Symptom | A single credential grants agents broad write access across systems and tenants. |
| Expected behavior | Each tool call uses a short-lived credential scoped to the action, the tenant and the principal; system audit logs identify the agent, case and principal. |
| Observed behavior | Shared long-lived administrator credential; system logs show only the service account. |
| Business exposure | Unlimited blast radius for any compromise or defect; inability to attribute actions; audit and regulatory findings. |
| Urgency | High. |
| Accountable decision-maker | Chief information security officer, with the head of platform engineering. |
| Recommended first action | Rotate the key, remove it from connectors, and split it into per-system credentials with only the permissions current tools use. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F8 Tenant and Identity Service; X9 Tool Gateway; S1, S3, S6, S8. |

---

## 51.2 Diagnosis

### 51.2.1 Three Dimensions of Least Privilege

| Dimension | Question | Incident state |
| :--- | :--- | :--- |
| **What** | Which operations can the credential perform? | All operations in all systems |
| **Whose data** | Which tenants and customers can it touch? | All tenants, all customers |
| **On whose behalf** | Is the acting principal (customer, employee, policy) identified? | No; only the service account |

Least privilege for agents must cover all three. Reducing operations alone still allows one compromised case to affect every tenant; scoping to tenants alone still lets a read-only step write.

### 51.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Pilot shortcut never revisited** | Broad access granted for convenience. | Account creation date and justification. | Identity provider records. |
| **Systems lack fine-grained permissions** | S1 or S6 cannot scope by operation or tenant. | System permission models. | System owners. |
| **No delegation mechanism** | Platform cannot pass principal identity to systems. | Gateway design; system auth options. | X9; F8. |
| **Credential sprawl** | Key copied into connectors. | Secret scanning results. | Security tooling. |
| **No access review** | Nobody reviewed agent permissions. | Access review records. | Security. |

### 51.2.3 Evidence Query

```sql
-- Permissions held by agent credentials vs. operations actually used in 90 days
SELECT p.credential_id, p.system, p.permission,
       count(u.call_id) AS uses_90d
FROM f8_credential_permissions p
LEFT JOIN x9_tool_calls u
  ON u.credential_id = p.credential_id
 AND u.system = p.system
 AND u.required_permission = p.permission
 AND u.started_at >= now() - interval '90 days'
WHERE p.credential_id IN (SELECT credential_id FROM f8_credentials WHERE holder_type = 'agent')
GROUP BY 1, 2, 3
ORDER BY uses_90d ASC, p.system;
```

Permissions with zero uses are candidates for removal; the list is usually long.

### 51.2.4 Why Attribution Matters as Much as Scope

Scope limits what a compromise can do. Attribution decides whether anyone can find out what was done. With a shared service account, the order system's audit log shows the same actor for a customer-requested window change, a policy-driven shipping refund and an action triggered by injected text. Investigators then have to join system logs to F5 traces by timestamp and order number, and that join fails when several cases touch the same order within seconds. During the carrier-outage surge (assumption A3, 120 cases per minute), the same order can easily be touched by two cases within one minute.

Attribution also affects the regulatory and customer conversation. When a customer disputes a refund or a cancellation, the organization must show who asked for it and why. The F6 decision record ([Chapter 56](056-auditors-ask-why-refund.md)) answers why. Delegated credentials let the system of record itself confirm who, so the two records can be checked against each other rather than only trusted.

| Question after an incident | Shared service account | Delegated per-action credential |
| :--- | :--- | :--- |
| Which agent version acted? | Inferred from traces, if they join | In the system's audit log |
| On whose behalf? | Unknown | Principal in the token |
| Which case? | Inferred | Case reference in the token |
| What else could the attacker have done? | Anything the account allows | Only the scope of unexpired tokens |
| How long was the exposure? | Until rotation | Token lifetime (minutes) |

---

## 51.3 Prescriptive Solution

### 51.3.1 Immediate Containment

1. Rotate the shared key; remove it from team connectors ([Chapter 37](037-every-team-own-connector.md)).
2. Create per-system credentials for X9 with only the permissions used by registered tools in the last 90 days.
3. Remove cross-tenant access where systems support tenant scoping.

### 51.3.2 Durable Fix: Delegated, Per-Action, Least-Privilege Credentials

**1. The gateway holds no standing broad credential.** X9 obtains a short-lived credential for each tool call (or each case step) from F8.

**2. Credentials are scoped to the action.** The scope names the operation (for example, `orders:update_delivery_window`), the tenant, and where the system supports it, the specific resource (order identifier).

**3. Credentials carry the principal and the actor.** The credential identifies on whose behalf the action happens (the customer for a customer-initiated request, an employee for an approved action, or a named policy for automated remedies) and which agent and case are acting. OAuth 2.0 Token Exchange (RFC 8693) defines a standard way to request such tokens and distinguishes delegation from impersonation: "Delegation semantics are different than impersonation semantics," and the `act` claim "provides a means within a JWT to express that delegation has occurred" [1]. Systems that accept such tokens can log both the principal and the acting agent.

**4. F2 decides; F8 issues.** The Policy Decision Service authorizes the action ([Chapter 3](003-credit-nobody-authorized.md)); F8 issues a credential only for actions F2 allowed, with a lifetime of minutes.

**5. Systems log the delegation.** Each system's audit log records principal, actor (agent and version) and case reference. Where a system cannot accept delegated tokens, X9 records the mapping, and the system owner is asked to add support.

**6. Access is reviewed.** Quarterly, security reviews the permissions each agent can obtain against the tools it uses, and removes unused ones.

```mermaid
sequenceDiagram
    autonumber
    participant AG as Agent step
    participant X9 as X9 Gateway
    participant F2 as F2 Policy
    participant F8 as F8 Identity (token service)
    participant S1 as Order system

    AG->>X9: update_delivery_window(order, window)
    X9->>F2: authorize (agent, case, principal, action, params)
    F2-->>X9: allow
    X9->>F8: token exchange: scope orders:update_delivery_window, tenant, order, principal, actor
    F8-->>X9: short-lived token (minutes)
    X9->>S1: call with token
    S1->>S1: check scope, log principal and actor
    S1-->>X9: result
```

**Figure 51.1 Per-action delegated credential.** The token can do one thing, for one tenant, for a short time, and says who asked.

### 51.3.3 Scope Design

| Tool | Scope | Resource constraint | Principal |
| :--- | :--- | :--- | :--- |
| `get_order` | `orders:read` | Tenant; order | Case principal |
| `update_delivery_window` | `orders:update_delivery_window` | Tenant; order | Customer (request) or policy |
| `issue_shipping_refund` | `payments:refund:shipping` | Tenant; order; amount ≤ limit | Policy, or approver for above limit |
| `place_hold` | `warehouse:hold` | Tenant; parcel | Policy |
| `cancel_delivery_booking` | `carrier:cancel` | Tenant; shipment | Approver (two-phase, [Chapter 31](031-tool-description-misled-model.md)) |

Scopes are coarse enough to manage and fine enough that a credential for one tool cannot perform another tool's action.

### 51.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Token exchange per call | Latency and load on F8 | Cache per case step for its duration; tokens of minutes |
| System support varies | Some systems accept only static credentials | Per-system credentials with narrowest permissions; request delegation support |
| More permissions to administer | Scope catalog to maintain | Derived from tool registry (K2) |
| Debugging harder | Permission errors appear in new places | Clear error messages; scope shown in traces |

### 51.3.5 Residual Risk

- Systems without fine-grained permissions limit what scoping can achieve; compensating controls (F2 policy, monitoring) carry more weight.
- A compromised gateway can request tokens within its allowed scopes; F2 authorization and anomaly monitoring limit misuse.
- Token caching trades security for latency; lifetimes must stay short.

### 51.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| System supports only one static credential | Dedicated credential per agent per system, minimal permissions, strict rotation, X9-side audit mapping. |
| Read-only public data | Shared read credential acceptable. |
| Customer-authenticated session | Use the customer's delegated token for customer-visible actions, with agent as actor. |

### 51.3.7 The Decision Leadership Must Make

1. **Prohibit standing broad credentials** for agents.
2. **Require delegation support** (principal and actor in audit logs) from systems of record agents act on.
3. **Mandate quarterly access reviews** of agent permissions.

### 51.3.8 Calculated Exposure Window

*Calculated expectation, illustrative, using assumptions A2 and A3 and a five-minute token lifetime (an additional assumption).* If an attacker obtains one delegated token, they can use it only for its single scope, tenant and resource, for at most five minutes. If they obtain the gateway's ability to request tokens, F2 still authorizes each request against policy, and monitoring flags request patterns outside registered tools. By contrast, a leaked shared administrator key is valid until someone notices and rotates it. During a 180-minute surge (A2) at 120 cases per minute (A3), about 21,600 cases pass through the platform, and an attacker's actions under a shared key would be hidden among them in system audit logs that cannot tell them apart.

---

## 51.4 Engineering Execution

### 51.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Rotate key; remove from connectors; split per system | Security; platform team |
| 2 | Permission usage analysis and pruning | Security |
| 3 | Scope catalog from K2 tool registry | Platform team |
| 4 | Token exchange in F8; X9 integration | Platform team; identity team |
| 5 | Delegated token support in S1, S6, S3, S8 | System owners |
| 6 | Audit log fields for principal, actor, case | System owners |
| 7 | Quarterly access review | Security |

### 51.4.2 Token Request

```json
{
  "grant_type": "urn:ietf:params:oauth:grant-type:token-exchange",
  "subject_token": "<principal token: customer session, approver, or policy identity>",
  "subject_token_type": "urn:ietf:params:oauth:token-type:jwt",
  "actor_token": "<workload identity of X9 acting for agent remedy-harness@5.3.2, case case-…>",
  "actor_token_type": "urn:ietf:params:oauth:token-type:jwt",
  "scope": "orders:update_delivery_window",
  "resource": "https://orders.internal/tenants/tenant-a/orders/ORD-…",
  "requested_token_type": "urn:ietf:params:oauth:token-type:access_token"
}
```

The parameters follow RFC 8693's request format [1]. The issued token's lifetime is set by F8 policy, for example five minutes.

### 51.4.3 Gateway Use

```python
"""X9: obtain a scoped, delegated token per authorized action."""
import time


class TokenCache:
    def __init__(self):
        self._c = {}

    def get(self, key):
        tok = self._c.get(key)
        if tok and tok["expires_at"] - 30 > time.time():
            return tok
        return None

    def put(self, key, tok):
        self._c[key] = tok


def call_tool(tool, args, ctx, authorize, exchange, send, cache):
    decision = authorize(tool, args, ctx)                     # F2
    if not decision["allow"]:
        raise PermissionError(decision["reason"])
    key = (tool["scope"], ctx["tenant"], args.get("resource_id"), ctx["principal_id"], ctx["case_id"])
    tok = cache.get(key)
    if tok is None:
        tok = exchange(subject=ctx["principal_token"], actor=ctx["actor_token"],
                       scope=tool["scope"], resource=tool["resource_uri"](ctx["tenant"], args))
        cache.put(key, tok)
    return send(tool, args, bearer=tok["access_token"])
```

### 51.4.4 Systems That Cannot Accept Delegated Tokens

Some systems of record, especially older ones ([Chapter 38](038-legacy-system-only-screen.md)), accept only a static username and password or an API key. For these, the platform applies compensating controls rather than waiting for a system upgrade.

| Control | Purpose |
| :--- | :--- |
| One credential per agent per system | Limits blast radius to one agent |
| Permissions limited to registered tools | Removes unused operations |
| Credential held only by X9, in a secrets manager | No copies in connectors or code |
| X9 audit mapping (credential call to principal, actor, case) | Restores attribution on the platform side |
| Rotation at a fixed interval and on any suspicion | Limits exposure time |
| Request recorded with the system owner for delegation support | Keeps the gap visible on the risk register |

The X9 audit mapping is written to F6 before the call is sent. If the write fails, the call is not sent, so there is never an action in the system of record without a matching platform record.

### 51.4.5 Rollout Controls and Recovery

```mermaid
flowchart TD
    A["Shared admin key"] --> B["Rotate; per-system keys<br/>with used permissions only"]
    B --> C["Scope catalog from K2"]
    C --> D["Token exchange for systems<br/>that support it"]
    D --> E["Delegation logging in systems"]
    E --> F["Remove static keys where<br/>delegation is live"]
    F --> G["Quarterly access review"]
```

**Figure 51.2 Migration from shared key to delegated tokens.**

| Control | Setting |
| :--- | :--- |
| Static credentials for agents | Only where systems cannot accept tokens; minimal permissions; rotated |
| Token lifetime | Minutes |
| Secret scanning | Continuous; agent credentials in code or config block merges |
| Access review | Quarterly; unused permissions removed |


### 51.4.6 Runbook: Suspected Agent Credential Leak

1. **Revoke.** Disable the suspected credential in the identity provider; for token-based systems, revoke the signing key or active tokens for the affected actor.
2. **Contain.** Pause the affected agents' write tools through the F3 behavior bundle kill switch ([Chapter 76](076-hundreds-of-wrong-actions.md)); reads may continue if separately credentialed.
3. **Scope the exposure.** Query each system's audit log for actions under the credential since its last known-good use, and compare with F6 decision records. Actions in the system without a matching F6 record are presumed unauthorized.
4. **Remediate.** Reverse unauthorized actions using compensation paths ([Chapter 33](033-rebooking-succeeded-refund-failed.md)); notify affected customers and tenants according to the incident policy.
5. **Reissue.** Issue new credentials with current minimal scopes and resume tools one at a time.
6. **Review.** Record how the credential leaked and add a test or scanning rule that would have caught it.

---

## 51.5 Verification

### 51.5.1 Reproducible Test

1. **Scope test:** a token for `orders:update_delivery_window` cannot cancel an order or read another tenant's order.
2. **Lifetime test:** a token used after expiry is rejected.
3. **Attribution test:** an action in S1 shows principal, actor (agent version) and case in the system's audit log.
4. **Review test:** permissions unused for 90 days appear in the access review report.

### 51.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Agent tool calls with action-scoped credentials | 100% where systems support tokens; remainder on minimal per-system credentials |
| Standing broad privileges held by agent credentials | None found in access review |
| System audit entries with principal and actor | 100% for systems with delegation support |
| Agent credentials found in code or connector config | Zero |

### 51.5.3 Sign-Off Evidence

- Access review report.
- Scope test results.
- Audit log samples from each system.

### 51.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Token requests outside tool scopes | Any |
| Permission-denied errors by tool | Spike after changes |
| Secret scanning findings | Any agent credential |
| Static credential age | Beyond rotation period |

---

## 51.6 Leadership Directive

> **Directive: agents act with the least privilege needed for each action, on behalf of an identified principal, and every system can say which agent and case acted.**
>
> **Owner:** Chief information security officer, with the head of platform engineering.
>
> **Deliver:** key rotation and per-system minimal credentials now; scope catalog, token exchange, delegation logging in systems of record and quarterly access reviews within two quarters.
>
> **Evidence to bring to review:** access review results, share of calls on scoped tokens, and audit log samples.
>
> **Escalate immediately if:** any standing broad credential is found; a system of record cannot attribute actions to agents; or agent credentials appear in code or configuration.

---

## References

Retrieved 2026-12-11.

1. Jones, M., A. Nadalin, B. Campbell (ed.), J. Bradley, and C. Mortimore. *OAuth 2.0 Token Exchange*. RFC 8693, January 2020. <https://datatracker.ietf.org/doc/html/rfc8693>
