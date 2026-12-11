# Chapter 22. The Model Returns Invalid JSON One Time in Two Hundred

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X4 Agent Harness** defines output schemas for each step, the **X6 Model Gateway and Router** makes the model call, and the **X9 Tool Gateway** validates tool arguments before any action. This chapter addresses malformed and invalid structured output: responses that fail to parse, parse but violate the schema, or match the schema but carry values that make no business sense. It sets out a layered contract (constrained generation where available, strict validation, semantic checks, bounded repair, and quarantine), so that a rare failure never becomes a wrong action or a stuck case.

---

## 22.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The remedy step of the order exception workflow asked the model for a JSON object listing the remedy type, amount, currency and justification. During testing, every output parsed. In production, the platform team noticed a steady trickle of workflow failures: about one remedy step in two hundred raised a parse error. The workflow's error handler retried the step three times and then moved the case to a generic failure queue that no team monitored closely.

A review of the failures found three different problems behind one symptom. Some outputs were cut off when the response hit the output-token limit on cases with long justifications. Some wrapped the JSON in explanatory text. A few parsed correctly but had the amount as a string with a currency symbol, which a downstream service coerced to zero and then rejected. A separate, smaller set had parsed and passed type checks but proposed a credit in a currency different from the order's.

| Item | Detail |
| :--- | :--- |
| Symptom | About 0.5% of structured outputs fail parsing or validation; failed cases stall in an unmonitored queue. |
| Expected behavior | Every structured output is either valid (syntactically, by schema and semantically) or handled by a defined path: bounded repair, fallback, or human review with an owner. |
| Observed behavior | Parse failures retried blindly; some invalid values passed through to downstream services; failure queue unowned. |
| Business exposure | Stalled customer cases; possible wrong actions from values that parsed but were wrong; token cost of blind retries. |
| Urgency | Medium, rising with volume. |
| Accountable decision-maker | Order exception workflow owner. |
| Recommended first action | Assign an owner and alert to the failure queue, and classify the failures by cause before changing anything. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X4 Agent Harness; X6 Model Gateway and Router; X9 Tool Gateway; X2 Workflow Orchestrator. |

### 22.1.1 Why One in Two Hundred Matters

> **Calculated expectation, illustrative, using assumptions A1, A3 and A5 ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.10).** At the baseline of 12 cases per minute with 7 model calls per case, the platform makes 84 calls per minute. If 0.5% of the calls that require structured output fail, and if all 7 calls require it, that is about 0.42 failures per minute, or about 600 per day. During the carrier outage surge (120 cases per minute, 7 calls × 1.1 retry factor = 7.7 calls per case), the platform makes about 924 calls per minute, and the same rate gives about 4.6 failures per minute. A rate that looked negligible in testing produces thousands of exceptions per day at production volume.

---

## 22.2 Diagnosis

### 22.2.1 The Layers of "Invalid"

| Layer | Example | Detected by |
| :--- | :--- | :--- |
| **Syntactic** | Truncated object, text around JSON, trailing commas | Parser |
| **Schema** | Missing required field, wrong type, value outside enum | JSON Schema validator |
| **Semantic** | Currency differs from the order's; amount exceeds order value; remedy type not allowed for exception type | Business rules with case facts |
| **Policy** | Amount exceeds authority limit; customer not eligible | F2 Policy Decision Service at X9 ([Chapter 3](003-credit-nobody-authorized.md)) |

Most teams handle the first layer and stop. The incident's most dangerous failures were in the third layer, which no parser can catch.

### 22.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Truncation at token limit** | Output stopped before the object closed. | Stop reason indicates the token limit; output tokens equal the maximum. | K5 records (stop reason, output tokens). |
| **Unconstrained generation** | The model was asked for JSON in instructions but not constrained to the schema. | Gateway call lacks schema-constrained mode. | X6 request parameters. |
| **Refusal or safety response** | The model declined and returned prose. | Stop reason indicates refusal; prose content. | K5 records; output text. |
| **Schema too permissive** | Schema allowed a string where a number was needed. | Schema definition; failing values. | X4 schema registry. |
| **No semantic validation** | Values were valid by type but wrong for the case. | Cases with currency or amount mismatches that reached tools. | F6 decision records; X9 logs. |
| **Blind retry** | Same prompt retried, often failing the same way on long cases. | Retry outcomes by cause. | X2 history. |

### 22.2.3 Classifying the Failures

```sql
-- Classify structured-output failures for the remedy step over 14 days
SELECT CASE
         WHEN c.stop_reason = 'max_tokens' THEN 'truncated'
         WHEN c.stop_reason = 'refusal' THEN 'refusal'
         WHEN v.parse_ok = false THEN 'unparseable_other'
         WHEN v.schema_ok = false THEN 'schema_violation'
         WHEN v.semantic_ok = false THEN 'semantic_violation'
         ELSE 'valid'
       END AS outcome,
       count(*) AS calls,
       round(100.0 * count(*) / sum(count(*)) OVER (), 3) AS pct
FROM x6_model_calls c
JOIN x4_output_validation v ON v.call_id = c.call_id
WHERE c.step = 'decide-remedy'
  AND c.started_at >= now() - interval '14 days'
GROUP BY 1
ORDER BY calls DESC;
```

The query depends on the harness recording a validation result for every structured call. Where `semantic_ok` is not recorded, the semantic layer does not exist yet, which is itself the finding.

---

## 22.3 Prescriptive Solution

### 22.3.1 Immediate Containment

1. Assign an owner and an alert to the failure queue. Cases there are customers waiting.
2. Add semantic checks for the highest-consequence fields (amount, currency, remedy type) at the harness, before any tool call.
3. Raise the output-token limit for the remedy step where truncation is the cause, and cap the justification length in the schema.
4. Stop blind retries: a retry must change something (Section 22.3.3).

### 22.3.2 Durable Fix: A Layered Output Contract

```mermaid
flowchart TD
    CALL["X6 model call<br/>with schema-constrained mode<br/>where supported"] --> STOP{"Stop reason"}
    STOP -- "token limit" --> TRUNC["Truncation path:<br/>retry with higher limit or<br/>shorter-output variant"]
    STOP -- "refusal" --> REF["Refusal path<br/>(Chapter 27)"]
    STOP -- "normal" --> PARSE{"Parse"}
    PARSE -- "fail" --> REPAIR["Bounded repair<br/>(one attempt, error fed back)"]
    PARSE -- "ok" --> SCHEMA{"Schema validation"}
    SCHEMA -- "fail" --> REPAIR
    SCHEMA -- "ok" --> SEM{"Semantic checks<br/>against case facts"}
    SEM -- "fail" --> REPAIR
    SEM -- "ok" --> PDP["X9 + F2 policy check<br/>before any action"]
    REPAIR --> AGAIN{"Valid after repair?"}
    AGAIN -- "yes" --> PDP
    AGAIN -- "no" --> FB{"Deterministic fallback<br/>available?"}
    FB -- "yes" --> DET["Deterministic remedy<br/>or default path"]
    FB -- "no" --> HUM["X10 human review<br/>with owner and deadline"]
```

**Figure 22.1 The layered output contract.** Each layer has a defined failure path; no path ends in an unowned queue.

**1. Constrain generation where the provider supports it.** Some providers offer schema-constrained output. One provider's documentation states that its structured outputs "guarantee schema-compliant responses through constrained decoding," and also lists cases where output may not match the schema: when the model refuses, and when the output reaches the token limit and "might be incomplete" [1]. Constrained generation removes most syntactic and schema failures, but not truncation, refusals or semantic errors. It also supports only part of JSON Schema [1], so schemas may need simplifying.

**2. Validate strictly after every call.** The harness validates every structured output against its schema even when generation is constrained, because constraints can fail at the edges, because fallback models may not support constrained modes ([Chapter 24](024-primary-model-down-fallback.md)), and because validation is cheap.

**3. Make schemas tight.** Numbers are numbers, currencies are enumerations, identifiers follow patterns, and free-text fields have length limits. A permissive schema moves failures downstream where they are harder to diagnose.

**4. Check semantics against case facts.** The harness compares output values with facts it already has: the order's currency, the order's value, the allowed remedy types for the exception type. These checks are deterministic code, not another model call.

**5. Repair once, with the error.** A failed output gets one repair attempt that includes the validation error and the invalid output, asking for a corrected object. A second failure goes to a fallback or human review. Repeated blind retries waste tokens and, on long cases, often fail the same way.

**6. Route terminal failures to an owned path.** A deterministic fallback (for example, the standard remedy table from the policy for this exception type) where one exists; otherwise X10 review with a deadline derived from the case priority.

### 22.3.3 Retry That Changes Something

| Failure cause | Retry change |
| :--- | :--- |
| Truncation | Higher output limit, or a variant that asks for a shorter justification |
| Parse or schema failure | Repair prompt that includes the error message and invalid output |
| Semantic failure | Repair prompt that includes the violated rule and the relevant fact |
| Refusal | No retry with the same input ([Chapter 27](027-model-refuses-legitimate-requests.md)) |
| Provider error (5xx, timeout) | Gateway retry with backoff ([Chapter 67](067-retries-doubled-carrier-load.md)), not a harness repair |

### 22.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Constrained modes limit schema features | Some schema constructs must be simplified | Keep step schemas small; validate rich constraints in code |
| Repair adds a call | Latency and tokens on failing cases | Only one attempt; failure rates are low |
| Semantic checks need facts | The harness must load order facts it might otherwise skip | Facts are already in the context recipe for consequential steps |
| Deterministic fallback quality | Standard remedy may be less tailored | Acceptable for a small share of cases; reviewed in sampling |

### 22.3.5 Residual Risk

- A value can pass all layers and still be a poor decision; quality is measured by evaluation (Part VI), not by validation.
- Semantic checks cover the rules someone thought to write; new failure patterns need new checks.
- Constrained modes differ across providers; a fallback model may reintroduce syntactic failures.

### 22.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Output feeds only a human reader | Syntactic and schema checks can be relaxed; semantic checks remain for facts shown to customers. |
| Very high volume, low consequence (tagging) | Skip repair; use the fallback directly on failure. |
| No constrained mode available | Validation and repair carry the full load; expect a higher repair rate and budget for it. |

### 22.3.7 The Decision Leadership Must Make

1. **No unowned failure queues.** Every terminal failure path has an owner, an alert and a deadline.
2. **Approve deterministic fallbacks** for consequential steps, so failures degrade to standard policy rather than to stalled cases.

---

## 22.4 Engineering Execution

### 22.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Owner and alert for failure queue | Workflow owner |
| 2 | Validation result recorded for every structured call | Platform team (X4 library) |
| 3 | Tight schemas with length limits | Workflow team |
| 4 | Semantic checks for consequential fields | Workflow team |
| 5 | Constrained mode in X6 where supported, per provider | Platform team |
| 6 | Bounded repair and fallback in harness library | Platform team |
| 7 | Failure-by-cause dashboard | Platform team (F5) |

### 22.4.2 Schema for the Remedy Step

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "RemedyProposal",
  "type": "object",
  "additionalProperties": false,
  "required": ["remedy_type", "amount_minor", "currency", "policy_clause_id", "justification"],
  "properties": {
    "remedy_type": {"type": "string", "enum": ["none", "goodwill_credit", "shipping_refund", "reship", "rebook_only"]},
    "amount_minor": {"type": "integer", "minimum": 0},
    "currency": {"type": "string", "enum": ["EUR", "GBP", "USD"]},
    "policy_clause_id": {"type": "string", "pattern": "^POL-[A-Z]{2,6}-[0-9]{1,4}$"},
    "justification": {"type": "string", "maxLength": 600}
  }
}
```

Amounts are integers in minor units, which removes currency symbols and decimal formatting as failure sources. The justification length limit also reduces truncation risk.

### 22.4.3 Validation, Semantic Checks and Repair

```python
"""Layered output validation for the remedy step (X4 harness library)."""
import json
from jsonschema import Draft202012Validator

ALLOWED_REMEDIES = {
    "carrier_delay": {"goodwill_credit", "shipping_refund", "rebook_only", "none"},
    "lost_parcel": {"reship", "shipping_refund", "goodwill_credit"},
    "address_issue": {"rebook_only", "none"},
}


def semantic_errors(out, case):
    errs = []
    if out["currency"] != case["order_currency"]:
        errs.append(f"currency {out['currency']} differs from order currency {case['order_currency']}")
    if out["amount_minor"] > case["order_value_minor"]:
        errs.append("amount exceeds order value")
    allowed = ALLOWED_REMEDIES.get(case["exception_type"], set())
    if out["remedy_type"] not in allowed:
        errs.append(f"remedy {out['remedy_type']} not allowed for {case['exception_type']}")
    if out["remedy_type"] in {"none", "rebook_only"} and out["amount_minor"] != 0:
        errs.append("non-monetary remedy with non-zero amount")
    return errs


def validate(raw_text, stop_reason, schema, case):
    if stop_reason == "max_tokens":
        return None, "truncated", ["output reached token limit"]
    if stop_reason == "refusal":
        return None, "refusal", ["model refused"]
    try:
        out = json.loads(raw_text)
    except json.JSONDecodeError as e:
        return None, "parse", [str(e)]
    schema_errs = [e.message for e in Draft202012Validator(schema).iter_errors(out)]
    if schema_errs:
        return None, "schema", schema_errs
    sem = semantic_errors(out, case)
    if sem:
        return None, "semantic", sem
    return out, "valid", []


def run_step(call_model, schema, case, fallback):
    raw, stop = call_model(case, repair=None)
    out, kind, errs = validate(raw, stop, schema, case)
    if kind == "valid":
        return {"output": out, "path": "first_pass"}
    if kind == "refusal":
        return {"route": "refusal_review", "errors": errs}
    repair = {"previous_output": raw, "errors": errs, "kind": kind}
    raw2, stop2 = call_model(case, repair=repair)
    out2, kind2, errs2 = validate(raw2, stop2, schema, case)
    if kind2 == "valid":
        return {"output": out2, "path": "repaired"}
    fb = fallback(case)
    if fb is not None:
        return {"output": fb, "path": "deterministic_fallback", "errors": errs2}
    return {"route": "human_review", "errors": errs2}
```

Every call to `run_step` records the path taken in the decision record (K3), so the share of repaired and fallback outcomes is visible per bundle version.

### 22.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Repair attempts | One per step |
| Failure queue | Owned, alerting, deadline by priority |
| Fallback | Standard remedy table from policy, recorded as such in K3 |
| Constrained mode | Enabled per provider capability in X6; validation always on |

Cases already in the unowned failure queue are triaged: re-run through the new path, with human review for any that fail again.

### 22.4.5 Runbook: Failure Path Rate Rises

| Step | Action |
| :--- | :--- |
| 1 | Open the failure-by-cause dashboard and identify which layer rose (truncation, parse, schema, semantic, refusal) |
| 2 | Check whether a bundle, gateway route or model identifier changed in the same window ([Chapter 21](021-provider-updated-model.md)) |
| 3 | For truncation, compare output-token distributions before and after; check whether a context change lengthened inputs ([Chapter 15](015-context-window-full.md)) |
| 4 | For semantic violations, group by rule; a single rule firing often points to a changed fact source or a new exception type ([Chapter 47](047-new-exception-type-improvised.md)) |
| 5 | If terminal failures exceed review capacity, switch the step to the deterministic fallback for affected slices and notify the workflow owner |
| 6 | Add representative failing outputs to the fault-injection suite before closing the incident |


---

## 22.5 Verification

### 22.5.1 Reproducible Test

A **fault-injection suite** feeds the validation path with crafted outputs: truncated objects, prose-wrapped JSON, string amounts, wrong currency, disallowed remedy for exception type, refusal stop reasons. Each must follow its defined path (repair, fallback or review), and no invalid value may reach X9. The suite runs in continuous integration for the harness library.

In addition, a **volume test** replays a few thousand historical cases through the step against the production model route, measuring the share of each path.

```mermaid
flowchart LR
    FI["Fault-injection outputs"] --> V["Validation path"]
    V --> R1["Expected path per case"]
    R1 --> CHK{"All paths as expected<br/>and no invalid value<br/>reached X9?"}
    CHK -- "yes" --> PASS["Pass"]
    CHK -- "no" --> FAIL["Fail: block release"]
```

**Figure 22.2 Fault-injection test for the output contract.**

### 22.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Invalid values reaching X9 in fault-injection suite | Zero |
| Structured calls with recorded validation outcome | 100% |
| Cases in failure path without owner or deadline | Zero |
| Terminal failure rate after repair and fallback (volume test) | Below agreed limit, reported per step |
| Blind retries (same input, no change) | Zero |

### 22.5.3 Sign-Off Evidence

- Fault-injection suite results.
- Volume test path distribution.
- Failure-by-cause dashboard showing the pre-change and post-change rates.

### 22.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Share of first-pass valid outputs by step and bundle | Drops below baseline band |
| Truncation rate | Any sustained rise |
| Semantic violation rate by rule | New rule firing frequently (possible model change, [Chapter 21](021-provider-updated-model.md)) |
| Failure queue age | Any case past its priority deadline |

---

## 22.6 Leadership Directive

> **Directive: make structured output a contract with a defined path for every failure.**
>
> **Owner:** Order exception workflow owner, with the platform team for the harness library.
>
> **Deliver:** owned failure queue now; tight schemas, semantic checks on consequential fields, one bounded repair, deterministic fallbacks and constrained generation where available within one release cycle.
>
> **Evidence to bring to review:** fault-injection results, failure-path distribution from the volume test, and the failure-by-cause dashboard.
>
> **Escalate immediately if:** any invalid value reaches a tool; a failure queue lacks an owner; or the share of repaired or fallback outcomes rises after a model or bundle change.

---

## References

Retrieved 2026-12-11.

1. Anthropic. "Structured outputs." Claude Platform Docs. <https://platform.claude.com/docs/en/build-with-claude/structured-outputs>
