# Chapter 54. Secrets and Personal Data Appeared in Traces

> **Context in brief.** The **F5 Telemetry and Trace Store** in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) records what agents did, following the **K6 Trace Contract**. Traces are essential for debugging, evaluation ([Chapter 40](040-cannot-tell-agent-better.md)) and audit ([Chapter 56](056-auditors-ask-why-refund.md)), and they are most useful when they include prompts, tool arguments and tool results. Those same fields carry customer personal data and, through tool payloads, sometimes credentials. This chapter defines a capture and redaction policy so that sensitive values are removed before storage, and proves it with seeded tests and periodic scans.

---

## 54.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A support engineer investigating a failed refund searched the trace store for the order number and found the full tool call. The tool result from the payments system (S6) included an `Authorization` header echoed back in an error payload, containing a live API key, and the prompt included the customer's full name, home address, phone number and the last digits of a payment card. The trace store was accessible to about two hundred engineers, retained traces for 13 months, and was replicated to a central analytics environment. A scan found the same key pattern in about 4,000 traces over two months, and personal data in most traces of every agent.

Content capture had been turned on during the pilot so that engineers could debug prompts. Nobody had defined what should be captured, who could read it or how long it should be kept.

| Item | Detail |
| :--- | :--- |
| Symptom | Credentials and personal data stored in traces readable by many people. |
| Expected behavior | Traces capture what is needed for debugging, evaluation and audit; secrets never stored; personal data minimized, redacted or access-controlled. |
| Observed behavior | Full prompt and payload capture with no redaction, broad access and long retention. |
| Business exposure | Credential compromise; privacy breach; violation of data minimization and retention commitments. |
| Urgency | High. |
| Accountable decision-maker | Chief information security officer and data protection officer, with the head of platform engineering. |
| Recommended first action | Rotate exposed credentials; restrict trace access; purge or redact stored secrets. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F5 Telemetry and Trace Store; K6 Trace Contract; X4; X6; X9. |

---

## 54.2 Diagnosis

### 54.2.1 Where Sensitive Values Enter Traces

| Entry point | Example | Typical cause |
| :--- | :--- | :--- |
| Prompt text | Customer name, address, message body | Full prompt capture |
| Tool arguments | Order identifiers, addresses | Arguments logged verbatim |
| Tool results | Echoed headers, tokens, card fragments | Error payloads from systems |
| Retrieved documents | Policy text (usually safe), customer history | Retrieval content captured |
| Memory records | Customer preferences, prior complaints | Memory reads captured |
| Exceptions | Stack traces including request bodies | Error handlers log the request |
| Model outputs | Drafted messages restating personal data | Output capture |

### 54.2.2 What the Telemetry Standard Says

The OpenTelemetry generative AI semantic conventions, which the K6 Trace Contract follows, treat content as sensitive and optional. The conventions state that "Capturing model instructions, prompts, completions, tool definitions, retrieval queries, prompt template variables, and memory records is gated by an explicit user opt-in," and that instrumentations supporting content capture "MUST provide a configuration option to control whether content is captured and which telemetry signals receive it" [1]. The `gen_ai.input.messages` attribute carries the warning that it "is likely to contain sensitive information including user/PII data," and instrumentations "MAY provide a way for users to filter or truncate input messages" [1]. The conventions are marked with status Development [1], so field names may change; K6 pins the version it follows.

The standard therefore provides the switch. It does not decide, for a given organization, what to capture, how to redact or who may read the result. That is the policy this chapter defines.

### 54.2.3 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Capture on by default** | All content stored everywhere. | Instrumentation configuration. | X4, X6, X9 config. |
| **No redaction step** | Values stored as received. | Pipeline stages. | F5 collector configuration. |
| **Systems echo secrets** | Error payloads contain credentials. | Raw responses in test. | S6 behavior. |
| **Broad access** | Many readers of sensitive traces. | Access grants. | F5 access policy. |
| **Long retention and replication** | Copies persist and spread. | Retention settings; export jobs. | F5; analytics platform. |

### 54.2.4 Evidence Query

```sql
-- Traces containing patterns that look like credentials or personal data, by attribute
SELECT attribute_name,
       count(*) FILTER (WHERE value ~ '(?i)bearer\\s+[a-z0-9._-]{20,}') AS bearer_tokens,
       count(*) FILTER (WHERE value ~ '(?i)(api[_-]?key|secret)["'':= ]+[a-z0-9]{16,}') AS key_like,
       count(*) FILTER (WHERE value ~ '\\b[0-9]{13,19}\\b') AS long_digit_runs,
       count(*) FILTER (WHERE value ~ '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}') AS email_like
FROM f5_span_attributes
WHERE recorded_at >= now() - interval '60 days'
GROUP BY attribute_name
ORDER BY bearer_tokens + key_like DESC;
```

Pattern scans find likely leaks; they do not prove absence. The seeded tests in 54.5 provide stronger evidence for the paths they cover.

---

## 54.3 Prescriptive Solution

### 54.3.1 Immediate Containment

1. Rotate every credential pattern found in traces.
2. Restrict trace content access to a small on-call group while remediation runs.
3. Purge or redact stored content containing secrets, including replicas and exports.
4. Turn content capture off for tool results until redaction is in place.

### 54.3.2 Durable Fix: Capture Policy and Redaction Before Storage

**1. Capture by purpose, not by default.** K6 defines three capture levels per attribute and per agent:

| Level | What is stored | Default use |
| :--- | :--- | :--- |
| Metadata | Span names, timings, model, token counts, tool names, outcome codes, hashes of content | All traces |
| Redacted content | Content with secrets removed and personal data replaced by typed placeholders | Sampled traces for debugging and evaluation |
| Full content | Content with secrets removed, personal data intact | Restricted store, short retention, named access, case-specific investigations |

**2. Secrets are never stored at any level.** Credentials, tokens and keys are removed by the collector before any write. Headers like `Authorization` are dropped by name; values matching credential patterns are replaced.

**3. Redaction happens before storage, in the pipeline, not in the viewer.** A viewer that hides values still leaves them in storage, backups and exports.

**4. Structured redaction first, pattern redaction second.** Tools declare in their K2 contract which argument and result fields carry personal data or secrets. The collector removes or replaces those fields by name. Pattern-based detection then catches values in free text (messages, error bodies). Neither alone is enough.

**5. Personal data is replaced with typed, consistent placeholders.** `[PERSON_1]`, `[ADDRESS_1]` within a trace keep the trace readable and allow evaluation of reasoning without the values.

**6. Access and retention follow the level.** Redacted content is available to engineers working on the agent; full content to a named group with logged access; retention shorter for higher levels.

**7. Audit records are separate.** The F6 decision record ([Chapter 56](056-auditors-ask-why-refund.md)) holds what audit requires, with its own retention and access rules. Traces are not the audit system.

```mermaid
flowchart LR
    I["Instrumentation<br/>X4, X6, X9"] --> C["F5 collector"]
    C --> S1["Stage 1: drop secret fields<br/>by name (headers, token fields)"]
    S1 --> S2["Stage 2: K2-declared<br/>personal data fields to placeholders"]
    S2 --> S3["Stage 3: pattern detection<br/>in free text"]
    S3 --> L{"Capture level<br/>for this trace"}
    L -->|Metadata| M[("Metadata store<br/>broad access, 13 months")]
    L -->|Redacted| R[("Redacted store<br/>agent teams, 90 days")]
    L -->|Full| F[("Restricted store<br/>named access, 14 days")]
```

**Figure 54.1 Redaction pipeline before storage.** Secrets are removed for all levels; the capture level chooses which store receives the remaining content. Retention periods are illustrative.

### 54.3.3 Tool Contract Fields

```json
{
  "tool": "issue_shipping_refund",
  "version": "3.1.0",
  "fields": {
    "arguments": {
      "order_id": {"class": "order_identifier", "trace": "keep"},
      "amount": {"class": "business", "trace": "keep"},
      "customer_note": {"class": "personal_free_text", "trace": "placeholder"}
    },
    "result": {
      "refund_id": {"class": "business", "trace": "keep"},
      "payment_method_last4": {"class": "payment", "trace": "drop"},
      "debug": {"class": "untrusted_free_text", "trace": "pattern_redact"}
    },
    "transport": {
      "headers": {"Authorization": "drop", "Cookie": "drop", "Set-Cookie": "drop"}
    }
  }
}
```

### 54.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Less content in traces | Harder debugging | Redacted content keeps structure; full content available on request |
| Pattern redaction false positives | Useful values removed | Tune patterns; structured fields first |
| Pattern redaction false negatives | Leaks remain | Seeded tests; periodic scans; short retention |
| Pipeline latency and cost | Collector work | Applied asynchronously before write |

### 54.3.5 Residual Risk

- Free text can contain personal data in forms patterns do not recognize; redacted content may still contain some.
- Model outputs may restate personal data in unexpected forms.
- Instrumentation outside the platform (a team's own logging) bypasses the pipeline; logging standards and scans cover it.

### 54.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Regulated tenant with strict minimization | Metadata only; full content never stored. |
| Evaluation requires real text | Use the restricted store with approval, or de-identified evaluation sets. |
| Low-risk internal agent with no personal data | Redacted content by default is acceptable. |

### 54.3.7 The Decision Leadership Must Make

1. **Secrets are never stored in telemetry**; any found is an incident.
2. **Approve capture levels, access and retention** per level.
3. **Require tool contracts to declare sensitive fields** before registration.

### 54.3.8 Calculated Exposure From One Surge

*Calculated expectation, illustrative, using assumptions A2, A3, A5 and A6, with an additional assumption of 5% sampling for redacted content.* A 180-minute carrier outage (A2) at 120 cases per minute (A3) produces 21,600 cases. At 7.7 model calls per case (A5), that is about 166,000 model-call spans, each with a prompt of about 6,000 input tokens (A6). Under full capture, every one of those prompts, with its customer names, addresses and messages, is copied into the trace store and from there into replicas and exports. That is one afternoon.

Under the policy in this chapter, all 166,000 spans carry metadata, about 8,300 carry redacted content, and full content exists only for the handful of cases an investigator requests. The debugging value of a surge is mostly in the metadata (which step slowed, which tool failed, which model was routed) and in a sample of redacted content. Engineers rarely need every prompt from a surge; they need the right few.

| Capture approach | Spans with content from one surge | Personal data values stored |
| :--- | :--- | :--- |
| Full capture, no redaction | About 166,000 | All |
| Redacted content on every span | About 166,000 | Placeholders, plus detector misses |
| Policy: metadata, 5% redacted, full on request | About 8,300 redacted, plus requested cases | Placeholders in sample; full only for requested cases |

---

## 54.4 Engineering Execution

### 54.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Rotate credentials; restrict access; purge | Security; telemetry team |
| 2 | Capture levels in K6; instrumentation defaults to metadata | Telemetry team |
| 3 | Three-stage redaction pipeline in F5 collector | Telemetry team |
| 4 | K2 sensitive field declarations for all tools | Tool owners |
| 5 | Separate stores with access and retention by level | Telemetry team; security |
| 6 | Seeded tests in CI; periodic scans | Security |
| 7 | Fix systems that echo secrets in errors | System owners |

### 54.4.2 Collector Redaction

```python
"""F5 collector: redact before storage."""
import re

DROP_HEADERS = {"authorization", "cookie", "set-cookie", "x-api-key"}
SECRET_PATTERNS = [
    re.compile(r"(?i)bearer\s+[a-z0-9._\-]{20,}"),
    re.compile(r"(?i)(api[_-]?key|secret|token)([\"':= ]+)[a-z0-9._\-]{16,}"),
]
PII_PATTERNS = {
    "EMAIL": re.compile(r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}"),
    "LONG_NUMBER": re.compile(r"\b\d{13,19}\b"),
}


def redact_free_text(text, mapping):
    for p in SECRET_PATTERNS:
        text = p.sub("[SECRET]", text)
    for label, p in PII_PATTERNS.items():
        def repl(m, label=label):
            key = (label, m.group(0))
            if key not in mapping:
                mapping[key] = f"[{label}_{sum(1 for k in mapping if k[0] == label) + 1}]"
            return mapping[key]
        text = p.sub(repl, text)
    return text


def redact_span(span, field_rules):
    mapping = {}
    headers = span.get("headers", {})
    span["headers"] = {k: v for k, v in headers.items() if k.lower() not in DROP_HEADERS}
    for name, value in list(span.get("fields", {}).items()):
        rule = field_rules.get(name, "pattern_redact")
        if rule == "drop":
            del span["fields"][name]
        elif rule == "placeholder":
            span["fields"][name] = "[PERSONAL]"
        elif rule == "pattern_redact" and isinstance(value, str):
            span["fields"][name] = redact_free_text(value, mapping)
    return span
```

The patterns shown are examples; a production collector uses a maintained detection library and organization-specific credential formats.

### 54.4.3 Rollout Controls and Recovery

```mermaid
flowchart TD
    A["Capture: full content, no redaction"] --> B["Containment: rotate, restrict, purge"]
    B --> C["Metadata default for all agents"]
    C --> D["Redaction pipeline live<br/>seeded tests pass"]
    D --> E["Redacted level enabled<br/>for sampled traces"]
    E --> F["Restricted full-content store<br/>for investigations"]
    F --> G["Daily scans, quarterly review"]
```

**Figure 54.2 Migration to policy-based capture.**

| Control | Setting |
| :--- | :--- |
| Default capture | Metadata |
| Redacted content sampling | For example, 5% of traces per agent, plus failed cases |
| Full content | On request, per case, approval logged |
| Scan cadence | Daily over new traces |
| Finding action | Secret: rotate and purge within 24 hours; personal data at wrong level: purge and fix rule |

### 54.4.4 Runbook: Secret Found in Telemetry

1. Rotate the credential immediately; confirm the old one is rejected.
2. Identify all copies: primary store, replicas, exports, backups within the retention window.
3. Purge or redact the values in each; record the action.
4. Find the source: which tool, which field, which code path.
5. Add a drop rule or K2 field declaration; add a seeded test for that path.
6. Review access logs for reads of affected traces in the exposure window.

---

## 54.5 Verification

### 54.5.1 Reproducible Test

1. **Seeded secrets:** a test tool returns a known fake credential in a header, a JSON field and an error message; confirm none reach any store.
2. **Seeded personal data:** test cases include known fake names, addresses, emails and card-like numbers in messages and tool payloads; confirm the redacted store contains only placeholders.
3. **Level routing:** traces marked metadata contain no content attributes.
4. **Bypass check:** application log output from X4 and X9 is scanned with the same detectors.

### 54.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Seeded secrets in any store | Zero |
| Seeded personal data in metadata or redacted stores | Zero |
| Periodic scan findings of secrets | Zero; any finding handled under runbook |
| Tools with declared sensitive fields | 100% of registered tools |
| Readers of full content store | Named group only; access logged |

### 54.5.3 Sign-Off Evidence

- Seeded test results for every registered tool.
- Scan results for 30 days.
- Access and retention configuration per store.

### 54.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Secret pattern in any store | Any |
| Personal data detector hits in redacted store | Above baseline |
| Content attributes in metadata store | Any |
| Full content access requests | Weekly review |


### 54.5.5 Measuring Redaction Recall

Pattern redaction is a detector, and detectors miss things. The seeded test set provides the measurement: for each class of sensitive value (credentials of each format in use, names, addresses, phone numbers, emails, card-like numbers), the set contains enough seeded instances in realistic positions (inside customer messages, inside JSON error bodies, split across lines) to estimate recall per class. The acceptance bar for secrets is no misses in the seeded set and no findings in scans. For personal data in free text, recall is reported per class, and any class below the agreed level is either improved or moved to structured handling, where the field is dropped by name rather than detected.

---

## 54.6 Leadership Directive

> **Directive: telemetry never stores secrets, and stores personal data only at the level, for the people and for the time the policy allows.**
>
> **Owner:** Chief information security officer and data protection officer, with the head of platform engineering.
>
> **Deliver:** rotation, restriction and purge now; capture levels, redaction before storage, tool field declarations and seeded tests within one quarter.
>
> **Evidence to bring to review:** seeded test results, scan findings and access to the restricted store.
>
> **Escalate immediately if:** any secret is found in telemetry; content capture is enabled outside policy; or trace data is exported without redaction.

---

## References

Retrieved 2026-12-11.

1. OpenTelemetry. *Semantic conventions for generative AI*, "Generative AI spans" (section "Content capture configuration") and attribute registry entry `gen_ai.input.messages`. Status: Development. <https://github.com/open-telemetry/semantic-conventions-genai> (files `docs/gen-ai/gen-ai-spans.md` and `docs/registry/attributes/gen-ai.md`).
