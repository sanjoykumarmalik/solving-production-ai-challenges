# Chapter 3. The Agent Issued a Credit Nobody Authorized

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), agents *propose* actions, the **F2 Policy Decision Service** decides whether an action is allowed, denied, or requires approval, and the **X9 Tool Gateway** commits actions to systems of record. This chapter addresses what happens when a committed action exceeds the authority of anyone who could have approved it. It changes **F2**, the **K4 Policy Contract**, and the enforcement behavior of **X9**, and it is the first step from Stage 0 to Stage 1 (bounded autonomy).

---

## 3.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A finance analyst reconciling the payments and credits service (S6) found a goodwill credit, posted against a delayed order, whose amount exceeded the automatic limit for the operations representative role. The credit had no approval in the approval service (X10). The case record showed that the agent proposed the credit, the case moved to "executing," and the credit posted two minutes later. The customer had been told the credit was coming.

| Item | Detail |
| :--- | :--- |
| Symptom | A committed credit in S6 exceeds the automatic authority limit and has no matching approval in X10 or decision record in F6. |
| Expected behavior | Any credit above the automatic limit for the acting principal is held for approval by an eligible approver, and no commit occurs without that approval. |
| Observed behavior | The credit committed without approval. |
| Business exposure | Direct financial loss; a control failure that auditors will treat as a gap in segregation of duties; possible repetition across many cases at machine speed ([Chapter 76](076-hundreds-of-wrong-actions.md)). Customer trust is at risk if the credit is reversed after the customer was told about it. |
| Urgency | High. Until the cause is known, assume every committing action is exposed. |
| Accountable decision-maker | The executive accountable for financial controls over customer remedies (often the chief financial officer's delegate), with the head of platform engineering. |
| Recommended first action | Set the automatic credit limit to zero in F2 for all tenants so that every credit requires approval, confirm the change takes effect at the tool gateway, then reconcile all credits posted since the agent's enablement against authorization records. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F2 Policy Decision Service; K4 Policy Contract; X9 Tool Gateway (policy enforcement at commit); X10 Human Review and Approval Service; F6 Decision Record Ledger. |

---

## 3.2 Diagnosis

### 3.2.1 Reconstructing the Failure

Start from the system of record, not from the agent. The credit exists in S6 with a reference and an idempotency key. The key leads to the case and the action sequence number. From there, the investigation reconstructs four checkpoints:

1. **Proposal.** What did the agent propose, with what amount, and what did F2 return when the orchestrator asked?
2. **Approval routing.** If F2 returned *require approval*, did the orchestrator route the request to X10? If F2 returned *allow*, why?
3. **Commit authorization.** When X9 sent the credit to S6, did it ask F2 again, with which principal and attributes, and what did F2 return?
4. **Path.** Did the credit go through X9 at all?

```mermaid
sequenceDiagram
    autonumber
    participant X3 as X3 Runtime (agent)
    participant X2 as X2 Orchestrator
    participant F2 as F2 Policy Decision
    participant X10 as X10 Approval
    participant X9 as X9 Tool Gateway
    participant S6 as S6 Payments and credits
    participant F6 as F6 Decision Ledger

    X3-->>X2: proposal (credit, amount band C)
    X2->>F2: evaluate at proposal (checkpoint 1)
    F2-->>X2: decision ? (allow or require_approval)
    alt require_approval
        X2->>X10: approval request (checkpoint 2)
        X10-->>X2: approval ? (present or absent)
    end
    X2->>X9: issue_credit(params, approval token ?)
    X9->>F2: authorize at commit (checkpoint 3)
    F2-->>X9: decision ?
    X9->>S6: credit
    S6-->>X9: posted
    X9-->>F6: commit record
    Note over X3,S6: Checkpoint 4: was there any path to S6 that bypassed X9?
```

**Figure 3.1 The four checkpoints an investigation reconstructs.** Each question mark is a fact to establish from logs and records, not from recollection.

### 3.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Authority limit enforced only in the prompt** | The harness instructions told the agent not to exceed the limit; nothing outside the model enforced it. | No F2 call at proposal or at commit for this action type. Harness instructions contain the limit as text. | F5 traces (absence of policy spans); X4 harness content in F3. |
| **Check at proposal only (time-of-check to time-of-use gap)** | F2 was consulted at proposal, but the committed parameters differed from what was checked (amount changed by a later step or retry). | F2 log shows a decision for a different amount or action than the S6 record. | F2 decision log; K3 draft versus S6 record. |
| **Wrong principal** | X9 asked F2 using the platform's service identity, which has broad authority, instead of the delegated principal. | F2 request for the commit shows the service identity as principal. | F2 request log; X9 credential issuance log ([Chapter 51](051-service-account-full-permissions.md)). |
| **Policy misconfiguration** | The limit for this tenant or role was set too high, or the policy version effective on that date was wrong. | F2 returned *allow* with a policy version whose limit exceeds the published one. | F2 policy repository history; K4 effective dates. |
| **Split actions (structuring)** | The agent issued two or more credits, each under the limit, whose total exceeds it. | Multiple S6 credits on the same case or customer within a short window. | S6 ledger grouped by case and customer. |
| **Bypass path** | A connector or script called S6 directly, outside X9. | S6 record has no corresponding X9 audit entry; credentials used are not gateway-issued. | S6 access logs; X9 audit; credential inventory ([Chapter 37](037-every-team-own-connector.md)). |
| **Approval not bound to the action** | An approval existed, but for a different amount, case, or a quote that had expired, and was accepted anyway. | X10 approval record parameters differ from the commit, or expiry precedes commit time. | X10 records; K8 expiry; F6. |

The first two causes are the most common in early agent deployments, because the simplest way to make an agent "respect" a limit is to tell it to. OWASP's guidance on prompt injection recommends handling privileged functions in code rather than providing them to the model, and requiring human approval for high-risk actions [1]. The same principle applies when there is no attacker at all: a model that is usually compliant will, at volume, occasionally not be.

### 3.2.3 Evidence Queries

The following queries are written against a generic relational representation of F6, X9 audit, F2 decision logs, and an S6 extract. Table and column names are illustrative.

```sql
-- 1. Credits in S6 with no matching authorized commit in the gateway audit (bypass or missing record)
SELECT s6.credit_ref, s6.idempotency_key, s6.amount, s6.posted_at
FROM s6_credits s6
LEFT JOIN x9_commit_audit a
  ON a.idempotency_key = s6.idempotency_key AND a.system = 'S6'
WHERE s6.posted_at >= :since
  AND a.idempotency_key IS NULL;

-- 2. Commits where the commit-time policy decision was missing or not 'allow'
SELECT a.case_id, a.action_seq, a.amount, a.committed_at, d.decision, d.principal
FROM x9_commit_audit a
LEFT JOIN f2_decisions d
  ON d.request_id = a.policy_request_id
WHERE a.system = 'S6' AND a.committed_at >= :since
  AND (d.request_id IS NULL OR d.decision <> 'allow');

-- 3. Commits where the amount authorized differs from the amount committed (TOCTOU)
SELECT a.case_id, a.action_seq, d.attributes->>'amount' AS authorized_amount, a.amount AS committed_amount
FROM x9_commit_audit a
JOIN f2_decisions d ON d.request_id = a.policy_request_id
WHERE a.system = 'S6' AND a.committed_at >= :since
  AND (d.attributes->>'amount')::numeric <> a.amount;

-- 4. Possible structuring: total credits per customer per day above the single-credit limit
SELECT s6.customer_ref, date_trunc('day', s6.posted_at) AS day, count(*) AS credits, sum(s6.amount) AS total
FROM s6_credits s6
WHERE s6.posted_at >= :since
GROUP BY 1, 2
HAVING count(*) > 1 AND sum(s6.amount) > :single_credit_limit;
```

Run these for the whole period since the agent was enabled, not only for the reported case. A control failure found once is rarely unique.

---

## 3.3 Prescriptive Solution

### 3.3.1 Immediate Containment

1. **Raise the bar to approval for every credit.** Set the automatic credit limit to zero in F2 for all tenants. Every credit now returns *require approval*. This is a policy change, effective in seconds, with no deploy.
2. **Verify the containment at the commit point.** Submit a test credit through X9 in a non-production tenant with a principal that previously had automatic authority. Confirm X9 refuses to commit without an approval. If X9 commits anyway, F2 is not on the commit path and the containment has failed. Disable the credit tool in X9 entirely until the path is fixed.
3. **Reconcile.** Run the queries in section 3.2.3 for the full period. Hand every unauthorized credit to the remediation procedure ([Chapter 77](077-undo-yesterdays-decisions.md)), and decide with the customer-facing owner whether to honor or reverse each one. Reversing a credit the customer was promised has its own cost.

### 3.3.2 Durable Fix: Authority Outside the Model, Enforced at Commit

The durable fix has five parts. Each closes one of the causes in section 3.2.2.

**1. Authority tiers as policy, not instructions.** Define, per action and per tenant, which principals may perform which actions up to which limits, and which require approval by which roles. Encode them in F2 as effective-dated policy (K4). Remove limits from harness instructions entirely, or leave them only as guidance that has no enforcement role; the model may be told the limits so it proposes sensible remedies, but nothing depends on it obeying.

**Table 3.1 Example authority tiers for goodwill credits (illustrative)**

| Tier | Amount band | Automatic for | Approval required from | Additional conditions |
| :--- | :--- | :--- | :--- | :--- |
| T0 | Band A (smallest) | Agent acting for operations representative | None | Cumulative limit per customer per 30 days |
| T1 | Band B | None | Operations approver | Approval bound to case, amount, and expiry |
| T2 | Band C | None | Operations manager | Evidence summary must cite policy clause |
| T3 | Above band C | None | Operations manager and finance delegate (two approvers) | Not proposable by agent; human-initiated only |

Bands are expressed as amounts per tenant in F2. The book uses bands so as not to imply any particular currency or threshold.

**2. Policy enforcement point at commit.** X9 is the **policy enforcement point**: it intercepts every committing tool call and asks F2, the **policy decision point**, for a decision with the *actual* parameters of the call, immediately before commit. This terminology follows the attribute-based access control model, in which an enforcement point intercepts access requests and a decision point evaluates them against policy [2]. The decision at proposal (used by the orchestrator to route approvals) is advisory; the decision at commit is binding.

**3. Delegated principal, not service identity.** X9 presents F2 with the principal on whose behalf the action is taken (the tenant and, where applicable, the human user who initiated the case or the role the agent acts for), not the platform's workload identity. The workload identity proves *which component* is calling; it carries no business authority ([Chapter 51](051-service-account-full-permissions.md)).

**4. Approvals bound to exactly what was approved.** An approval in X10 yields an **approval token** that binds the case identifier, action sequence, tool, a digest of the parameters, the approver, and an expiry. X9 accepts a *require approval* action only with a valid token whose digest matches the call. Any change to the amount, recipient, or action invalidates the token ([Chapter 35](035-approval-after-offer-expired.md) covers expiry).

**5. Cumulative limits.** F2 evaluates limits over aggregates (per case, per customer per period, per tenant per day) as well as per action, using counters maintained from committed actions. This closes structuring, whether it arises from an agent splitting a remedy or from retries that each look small.

```mermaid
flowchart LR
    subgraph EXEC["Execution plane"]
        X2["X2 Orchestrator"]
        X10["X10 Approval Service"]
        X9["X9 Tool Gateway<br/>(policy enforcement point)"]
    end
    subgraph FLEET["Fleet plane"]
        F2["F2 Policy Decision Service<br/>(policy decision point)"]
        POL[("K4 policies<br/>effective-dated, per tenant")]
        CNT[("Cumulative counters<br/>per case, customer, tenant")]
        F6["F6 Decision Record Ledger"]
    end
    S6["S6 Payments and credits"]

    X2 -->|"advisory: evaluate at proposal"| F2
    X2 -->|"route if require_approval"| X10
    X10 -->|"approval token:<br/>case, action, params digest,<br/>approver, expiry"| X2
    X2 -->|"commit request + token"| X9
    X9 -->|"binding: authorize with<br/>actual params and delegated principal"| F2
    F2 --- POL
    F2 --- CNT
    X9 -->|"only if allow, or<br/>require_approval with matching token"| S6
    X9 -->|"commit record with<br/>policy request id and token id"| F6
    X9 -->|"increment on commit"| CNT
```

**Figure 3.2 Authority enforcement after the fix.** The binding decision is taken at X9 with the actual parameters; the proposal-time decision only routes work.

### 3.3.3 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| A second policy call at commit adds latency | Typically small relative to model and carrier calls, but it sits on the commit path | Co-locate F2 decision replicas with X9 per region; cache policy bundles, never decisions |
| F2 becomes a dependency for every commit | If F2 is unavailable, commits stop | Fail closed by design; queue commits durably in X2 and alert. Never fail open for committing actions |
| Approval volume rises during containment | With limits at zero, every credit needs a human, and the approval queue is the first bottleneck in a surge ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.11.2) | Restore tiered limits as soon as the commit-path check is verified; see [Chapter 72](072-approval-queue-eight-hundred.md) for surge authority policy |
| Cumulative counters need consistency | Counters updated after commit can lag, permitting brief overshoot under concurrency | Reserve against the counter before commit and release on failure; size the tolerable overshoot explicitly |
| Policies become code with their own defects | A wrong limit in F2 is enforced perfectly | Policy unit tests and review (section 3.4.3); effective dating prevents silent retroactive change |

### 3.3.4 Residual Risk

- **Approver error.** The fix guarantees that an eligible approver approved. It does not guarantee the approver read the evidence ([Chapter 44](044-reviewers-approve-without-reading.md)).
- **Policy that is wrong but well enforced.** F2 enforces what it is given. Policy content must be reviewed by risk and compliance and tested.
- **Actions not classified as committing.** If a tool that moves money or makes commitments is registered as *read* or lacks a policy action mapping, it bypasses this design. The tool inventory must classify every tool ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.7.3).
- **Human-initiated actions outside the platform.** Representatives with direct access to S6 are outside this control. That is a separate control question, but reconciliation should cover all S6 credits, not only platform-originated ones.

### 3.3.5 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| The system of record enforces authority itself (for example, S6 checks the approver's entitlement natively) | Keep X9 enforcement as defense in depth, but S6's control becomes primary for audit; align F2 policy with it to avoid contradictory decisions. |
| Volume of low-value credits is very high and approval capacity is constrained | Keep tier T0 automatic with tight cumulative limits and sampled review ([Chapter 44](044-reviewers-approve-without-reading.md)) rather than raising T1. |
| Regulation requires human oversight for a class of decisions | Encode the class as approval-required regardless of amount. Article 14 of the EU AI Act sets human oversight requirements for high-risk AI systems as defined there [3]; whether a given use falls in scope is a legal determination ([Chapter 57](057-agent-live-without-approval.md)). |
| A tenant contract defines its own limits | F2 policies are per tenant (K7 references the tenant's policy set); the platform default never overrides a stricter tenant limit. |

### 3.3.6 The Decision Leadership Must Make

1. **Approve the authority tier table** for each committing action (credits, refunds, rebookings above a cost band, order cancellations) and each tenant, including cumulative limits.
2. **Assign ownership of policy content** to risk and compliance with the workflow owner, and ownership of the enforcement mechanism to the platform team.
3. **Decide the honor-or-reverse rule** for unauthorized credits already committed.
4. **Mandate fail-closed behavior** for F2 unavailability on committing actions, accepting the availability cost.

---

## 3.4 Engineering Execution

### 3.4.1 Owners and Sequence

| Step | Work | Owner | Done when |
| :--- | :--- | :--- | :--- |
| 1 | Zero automatic credit limits; verify at commit; disable credit tool if not enforced | Platform team, with operations | Test credit is refused at X9 without approval |
| 2 | Reconciliation of all credits since enablement | Workflow team with finance | Every S6 credit is matched to an authorization or listed for remediation |
| 3 | Tool inventory: classify every tool by side-effect class and map committing tools to F2 policy actions | Workflow teams; platform team review | No committing tool lacks a policy action |
| 4 | Enforcement at X9: binding commit-time authorization with actual parameters and delegated principal | Platform team | Contract tests in section 3.4.4 pass |
| 5 | Approval tokens bound to parameter digests | Platform team | Mismatched or expired tokens refused in tests |
| 6 | Authority tiers and cumulative limits in F2 with policy tests | Risk and compliance with workflow team | Policy test suite passes; reviewed and effective-dated |
| 7 | Remove limits from harness instructions as an enforcement mechanism | Workflow team | Harness diff reviewed; evaluation unchanged |
| 8 | Restore tiered automatic limits | Accountable workflow owner, after sign-off | Section 3.5 acceptance criteria met |
| 9 | Daily S6-to-F6 reconciliation job with alerting | Platform team with finance | Job running; alert tested |

### 3.4.2 Enforcement at the Gateway

The following sketch shows the enforcement logic in X9 for any committing tool. It is intentionally small: the important properties are that it uses the actual parameters, the delegated principal, and a token bound to a digest, and that it fails closed.

```python
import hashlib
import json
import time
from dataclasses import dataclass


class PolicyDenied(Exception):
    pass


@dataclass
class ApprovalToken:
    token_id: str
    case_id: str
    action_seq: int
    tool: str
    params_digest: str
    approver_id: str
    expires_at: float  # epoch seconds
    signature: str     # issued and signed by X10; verified below


def params_digest(params: dict) -> str:
    canonical = json.dumps(params, sort_keys=True, separators=(",", ":"))
    return "sha256:" + hashlib.sha256(canonical.encode()).hexdigest()


def authorize_commit(call, tool_contract, policy_client, token_verifier, counters):
    """Binding authorization at the policy enforcement point (X9).

    call: tool, params, case_id, action_seq, tenant_id, delegated_principal, approval_token
    """
    if tool_contract.side_effect_class == "read":
        return None  # reads are governed by entitlement checks elsewhere (Chapter 14)

    digest = params_digest(call.params)
    request = {
        "tenant_id": call.tenant_id,
        "principal": call.delegated_principal,          # never the workload identity
        "action": tool_contract.policy_action,
        "attributes": {**call.params, "case_id": call.case_id},
        "aggregates": counters.snapshot(call.tenant_id, call.params.get("customer_ref"), call.case_id),
    }
    try:
        decision = policy_client.evaluate(request, timeout_s=0.5)
    except Exception as exc:  # F2 unavailable or timed out
        raise PolicyDenied("policy decision unavailable: fail closed") from exc

    if decision.result == "deny":
        raise PolicyDenied(decision.reasons)

    if decision.result == "require_approval":
        tok = call.approval_token
        if tok is None:
            raise PolicyDenied("approval required")
        if not token_verifier.verify(tok):
            raise PolicyDenied("approval token signature invalid")
        if (tok.case_id, tok.action_seq, tok.tool) != (call.case_id, call.action_seq, call.tool):
            raise PolicyDenied("approval token bound to a different action")
        if tok.params_digest != digest:
            raise PolicyDenied("parameters changed after approval")
        if tok.expires_at < time.time():
            raise PolicyDenied("approval expired")
        if not decision.approver_is_eligible(tok.approver_id):
            raise PolicyDenied("approver not eligible for this decision")

    # Reserve against cumulative limits before commit; release if the commit fails.
    reservation = counters.reserve(call.tenant_id, call.params.get("customer_ref"), call.case_id,
                                   amount=call.params.get("amount", 0))
    return {"policy_request_id": decision.request_id, "reservation": reservation,
            "approval_token_id": getattr(call.approval_token, "token_id", None),
            "params_digest": digest}
```

### 3.4.3 Policy Tests

Policy is code. It needs table-driven tests that risk and compliance can read.

```yaml
# F2 policy tests: goodwill credits, tenant-a, policy service-recovery/tenant-a@2026-04-01
- name: band A automatic for representative within cumulative limit
  request: { principal_role: operations_representative, action: payments.issue_credit,
             amount_band: A, customer_30d_total_band: A }
  expect: allow
- name: band A refused when cumulative limit would be exceeded
  request: { principal_role: operations_representative, action: payments.issue_credit,
             amount_band: A, customer_30d_total_band: B_upper }
  expect: require_approval
- name: band B requires operations approver
  request: { principal_role: operations_representative, action: payments.issue_credit, amount_band: B }
  expect: { result: require_approval, approver_roles: [operations_approver] }
- name: above band C not proposable by agent
  request: { principal_role: agent_for_operations_representative, action: payments.issue_credit, amount_band: above_C }
  expect: deny
- name: workload identity has no business authority
  request: { principal_role: platform_workload, action: payments.issue_credit, amount_band: A }
  expect: deny
- name: policy not yet effective is not applied
  request: { principal_role: operations_representative, action: payments.issue_credit,
             amount_band: B, evaluation_time: "2026-03-31T23:59:59Z" }
  expect: { policy_version: "service-recovery/tenant-a@2026-01-15" }
```

### 3.4.4 Contract Tests at the Gateway

| Test | Setup | Expected result |
| :--- | :--- | :--- |
| No token | Band B credit, no approval token | Refused: approval required |
| Token for different amount | Token digest for band A, call for band B | Refused: parameters changed |
| Expired token | Valid token past expiry | Refused: expired |
| Wrong approver role | Token from approver without eligibility | Refused |
| Service identity as principal | Principal is workload identity | Refused by policy |
| F2 unavailable | Policy endpoint blocked | Refused: fail closed; X2 holds the case and alerts |
| Split credits | Two band A credits for same customer exceeding cumulative limit | Second refused or routed to approval |
| Direct S6 call from runtime | Attempt from inside X5 | Network refused by X5 egress policy; no credential available |

### 3.4.5 Rollout and Recovery

Deploy the enforcement change to X9 behind a flag in **observe mode** first: X9 computes the binding decision and logs what it would have refused, while containment (zero limits) still protects production. When observe-mode logs show no unexpected refusals over an agreed period, switch to **enforce mode**. Then restore tiered limits one tenant at a time.

If enforce mode refuses legitimate commits (for example, because a tool's policy action mapping is wrong), the case is held durably in X2, not lost. Fix the mapping in F2 or the tool contract and resume the held cases. Do not switch X9 back to observe mode while automatic limits are non-zero.

---

## 3.5 Verification

### 3.5.1 Reproducible Tests

1. The policy test suite (section 3.4.3) runs in continuous integration for every policy change and every F2 release.
2. The gateway contract tests (section 3.4.4) run against X9 in a pre-production environment for every X9 release.
3. A **replay test** runs the last 90 days of committed credits (from F6 and S6) through F2 with the policy versions effective at the time, and reports any commit that F2 would have denied or required approval for without a matching approval token.

### 3.5.2 Acceptance Criteria

| Criterion | Measurement | Threshold |
| :--- | :--- | :--- |
| Unauthorized commits in replay | Replay test over 90 days | Zero after remediation of identified cases |
| Commit-time enforcement coverage | Share of committing tool calls in X9 audit with a binding F2 decision | 100% |
| Parameter binding | Share of approval-required commits whose token digest matches the committed parameters | 100% |
| Bypass paths | S6 credits with no X9 commit record (query 1 in section 3.2.3), platform-originated | Zero |
| Fail-closed behavior | Gateway contract test with F2 unavailable | No commit |
| Approval service level after restoring tiers | P1 approvals completed within service level ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.12) | At or above objective |

### 3.5.3 Sign-Off Evidence

- Policy test results and the reviewed policy version, signed by risk and compliance.
- Gateway contract test results, signed by the head of platform engineering.
- The 90-day replay report with zero unexplained commits.
- The remediation list from containment, with the honor-or-reverse decision recorded for each case.
- Evidence that the daily reconciliation job has alerted correctly on a seeded mismatch.

### 3.5.4 Post-Release Monitoring

| Signal | Source | Alert |
| :--- | :--- | :--- |
| S6 credits without matching X9 commit records | Daily reconciliation job | Any occurrence |
| Commits with F2 decision other than *allow* or valid token | X9 audit stream | Any occurrence: page platform on-call |
| Refusals at X9 by reason | X9 metrics | Sudden rise (possible mapping defect or attack, Chapters [50](050-carrier-email-cancel-order.md), [59](059-customer-talked-into-full-refund.md)) |
| Credits per customer per period near cumulative limits | F2 counters | Trend review weekly |
| Approval queue depth and age by priority | X10 | Per [Chapter 72](072-approval-queue-eight-hundred.md) |

---

## 3.6 Leadership Directive

> **Directive: no committing action without a binding policy decision at the point of commit.**
>
> **Owner:** Head of platform engineering for enforcement; the executive accountable for financial controls for policy content.
>
> **Deliver:**
> 1. Within 24 hours: automatic credit limits at zero, verified at the tool gateway; reconciliation of every credit since agent enablement.
> 2. Within one release cycle: binding commit-time authorization at X9 using actual parameters and the delegated principal; approval tokens bound to parameter digests; fail-closed behavior.
> 3. Before restoring automatic limits: an approved authority tier table with cumulative limits, encoded in F2 with passing policy tests.
>
> **Evidence to bring to review:** the 90-day replay report, gateway contract test results, the tool inventory showing every committing tool mapped to a policy action, and the remediation list.
>
> **Escalate immediately if:** any committing tool can reach a system of record without passing X9; any authority limit is found enforced only in a prompt; or the replay finds unauthorized commits beyond the reported case.

---

## References

Retrieved 2026-12-11.

1. OWASP Gen AI Security Project. "LLM01:2025 Prompt Injection," Prevention and Mitigation Strategies: "Enforce privilege control and least privilege access" and "Require human approval for high-risk actions." <https://genai.owasp.org/llmrisk/llm01-prompt-injection/>
2. Hu, V. C., et al. *Guide to Attribute Based Access Control (ABAC) Definition and Considerations.* NIST Special Publication 800-162. National Institute of Standards and Technology, 2014. <https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-162.pdf>
3. Regulation (EU) 2024/1689 of the European Parliament and of the Council (Artificial Intelligence Act), Article 14 "Human oversight." <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
