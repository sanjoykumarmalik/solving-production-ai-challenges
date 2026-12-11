# Chapter 81. A Poison Case Crashes Every Worker That Touches It

> **Context in brief.** A poison case is one whose content reliably causes the processing that touches it to fail: a malformed attachment that crashes a parser, an input that makes a worker exhaust memory, a field value that triggers an unhandled path. In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), cases enter through the **X1 Event Ingress** and are scheduled by the **X2 Workflow Orchestrator** onto worker slots. If the orchestrator redelivers a failed case indefinitely, one poison case can consume a meaningful share of fleet capacity. This chapter sets the detection, isolation and handling policy for poison cases, including the part most implementations miss: protecting the innocent cases that share a worker with the poison one.

---

## 81.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

During the carrier surge, a handful of cases arrived with a scanned delivery document whose embedded image crashed the document-extraction library used by the harness. Each crash took down the worker process, which hosted several case slots. The orchestrator redelivered each poison case after a visibility timeout, to another worker, which crashed in turn. Within minutes, a noticeable share of slots was always restarting. The team added an attempt limit, which helped, but then found that ordinary cases had been sent to the dead-letter queue too: they had been running on the same processes when the crashes happened, and their attempt counters had reached the limit.

| Item | Detail |
| :--- | :--- |
| Symptom | A few cases crash every worker that processes them; capacity falls; innocent cases are quarantined. |
| Expected behavior | Poison cases are identified and isolated after an agreed number of attempts; innocent cases are not penalized; capacity is unaffected beyond a bounded transient. |
| Observed behavior | Unlimited redelivery; then a crash counter that blamed every case on a crashed process. |
| Business exposure | Lost capacity during the surge; innocent cases delayed by quarantine; poison cases unresolved. |
| Urgency | High during surges, when spare capacity is smallest. |
| Accountable decision-maker | Head of AI platform engineering. |
| Recommended first action | Count attempts before execution, and attribute crashes to the case that caused them. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X2 Workflow Orchestrator; X1 Event Ingress; X4 Agent Harness; X10 Human Review. |

---

## 81.2 Diagnosis

### 81.2.1 How Much Capacity a Few Poison Cases Take

*Calculated expectation, illustrative, using assumption A11 (400 slots, 40-second slot time) and extra assumptions: 8 slots per worker process (50 processes), 60 seconds to restart a crashed process, and a poison case recrashing a worker every 40 seconds (redelivery delay plus time to crash).*

| Quantity | Five poison cases, unlimited redelivery |
| :--- | :--- |
| Crashes per minute | 5 × 60 ÷ 40 = 7.5 |
| Slots offline on average | 7.5 crashes × 8 slots × 1 minute = 60 (15% of 400) |
| Innocent in-flight cases killed per minute | 7.5 × 7 = 52.5 |

Fifteen percent of slots lost would be tolerable in quiet periods. During the surge, [Chapter 61](061-will-platform-survive-surge.md) showed that the platform has no spare capacity, so every lost slot adds to the backlog. And the 52.5 innocent cases per minute are re-run, adding load on top.

### 81.2.2 Why a Naive Attempt Counter Quarantines Innocent Cases

*Calculated expectation, illustrative, using the figures in 81.2.1, assumption A3, and an assumption that crashes are independent of which innocent cases are on the process.*

Suppose poison cases keep arriving, so that the crash rate stays at 7.5 per minute; for example, every scanned document from one source triggers the crash, and about 2.5 new poison cases arrive each minute, each crashing three workers before a limit of three stops it. An innocent case runs for about 40 seconds on one of 50 processes. With 7.5 crashes per minute spread across 50 processes, the chance that its process crashes while it runs is about 7.5 ÷ 50 × (40 ÷ 60) = 0.10. If the attempt counter blames every case on a crashed process, the chance that an innocent case hits a limit of three is about 0.10³ = 0.001. At 120 cases per minute, that is about 0.12 innocent cases quarantined per minute, about 7 per hour, and they look exactly like poison cases in the dead-letter queue.

The fix is attribution: decide which case caused the crash, and count only that case's attempts.

### 81.2.3 Poison or Systemic?

Not every repeated failure is poison. If a dependency is down ([Chapter 75](075-slow-dependency-took-down-everything.md)), many cases fail in the same way, and quarantining them all would empty the workflow into the dead-letter queue.

| Pattern | Likely cause | Response |
| :--- | :--- | :--- |
| Few cases, each failing on every worker, others healthy | Poison content | Isolate the case |
| Many cases failing with the same dependency error | Dependency outage | Circuit breaker; do not quarantine |
| Many cases failing after a release | Code regression | Roll back (F3) |
| A worker crashing with whatever case it runs | Bad host | Drain the host |

### 81.2.4 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Malformed or adversarial input** | Content triggers a crash | Same case crashes on different hosts | X2 attempt history |
| **Resource exhaustion by large input** | Memory or time limit exceeded | Size of attachments; out-of-memory exits | Worker exit codes |
| **Unhandled data path** | Valid but unusual input hits a bug | Exceptions in a specific code path | Traces (F5) |
| **Dependency failure** | Not poison | Many cases, same dependency error | X9 metrics |
| **Host fault** | Not poison | Crashes follow a host, not a case | Host-level crash counts |

### 81.2.5 Evidence Query

```sql
-- Cases that crashed on two or more distinct hosts: poison candidates
SELECT a.case_id,
       count(*) AS crashes,
       count(DISTINCT a.host_id) AS distinct_hosts,
       max(a.exit_reason) AS sample_exit_reason
FROM x2_attempts a
WHERE a.outcome = 'worker_crash'
  AND a.started_ts > now() - interval '1 hour'
  AND a.was_sole_suspect          -- set by attribution (81.3.2)
GROUP BY a.case_id
HAVING count(DISTINCT a.host_id) >= 2
ORDER BY crashes DESC;
```

---

## 81.3 Prescriptive Solution

### 81.3.1 Immediate Containment

1. Set an attempt limit on crash-redelivery; quarantine cases above it.
2. Release cases from quarantine whose only crashes occurred alongside an identified poison case.
3. Block the triggering content type at ingress until the fix ships, routing those cases to humans.

### 81.3.2 Durable Fix: Count, Attribute, Isolate, Handle

**1. Count before execution.** X2 increments a case's attempt counter when it starts, before the worker runs it. A crash cannot lose the increment.

**2. Attribute crashes.** When a process crashes, every case on it is a suspect. Suspects are re-run, but a suspect that was on a crashed process is re-run alone, on a single-slot isolated worker. A case that crashes alone is the cause; the others are cleared and their counters are not charged.

**3. Isolate after the agreed attempts.** A case that crashes alone twice (on two different hosts) is quarantined: its state is preserved, it is removed from the active queue, and it is routed to a human with the failure evidence.

**4. Guard against systemic misclassification.** If the quarantine rate exceeds a threshold (for example, more than 10 cases in 10 minutes), quarantining pauses and the on-call engineer is paged, because that pattern indicates a systemic cause.

**5. Prevent at ingress.** X1 validates attachments by type, size and structure, and runs risky extraction in a constrained sandbox ([Chapter 55](055-sandbox-reached-internal-network.md)) with memory and time limits, so a malformed file fails one extraction step, not the process.

**6. Handle the business case.** A quarantined case is still a customer's exception. It goes to a human with its deadline; it does not disappear into a dead-letter queue.

```mermaid
flowchart TD
    S["Case starts<br/>attempt counter +1"] --> R{"Outcome"}
    R -->|Success| DONE["Continue workflow"]
    R -->|Ordinary error| RETRY["Normal retry policy"]
    R -->|Process crash| SUS["All cases on process are suspects"]
    SUS --> ISO["Re-run each suspect alone<br/>on isolated single-slot worker"]
    ISO --> A{"Crashes alone?"}
    A -->|No| CLEAR["Cleared, attempt not charged<br/>back to normal pool"]
    A -->|Yes| CNT{"Solo crashes on 2 hosts?"}
    CNT -->|No| ISO
    CNT -->|Yes| Q["Quarantine: preserve state<br/>route to human with deadline"]
    Q --> G{"Quarantine rate above threshold?"}
    G -->|Yes| PAGE["Pause quarantine, page on-call"]
```

**Figure 81.1 Crash attribution and isolation.**

### 81.3.3 Effect of the Policy

*Calculated expectation, illustrative, using the figures in 81.2.1.*

| Policy | Crashes caused by five poison cases | Innocent cases quarantined |
| :--- | :--- | :--- |
| Unlimited redelivery | 7.5 per minute, indefinitely | None, but capacity lost |
| Naive counter, limit 3 | 3 per poison case | About 7 per hour while poison cases keep arriving (81.2.2) |
| Attribution with isolated re-run, limit 2 solo | 1 shared-process crash, then 2 crashes of single-slot isolated workers, per poison case | Zero by design |

Isolated re-runs cost capacity: each crash makes 7 innocent cases re-run alone, briefly. That is bounded and short, unlike unlimited redelivery.

### 81.3.4 Sizing the Isolated Pool

*Calculated expectation, illustrative, using the figures in 81.2.1 and 81.2.2, with 2.5 new poison cases per minute.*

| Quantity | Value |
| :--- | :--- |
| Shared-process crashes per minute (one per new poison case) | 2.5 |
| Suspects re-run alone per minute (8 per crash) | 20 |
| Isolated slot-minutes per minute for suspects (40 seconds each) | About 13.3 |
| Second isolated attempt for each poison case | 2.5 more re-runs per minute, about 1.7 slot-minutes |
| Isolated workers busy on average | About 15 |

The configured maximum of 32 isolated workers (81.4.2) covers about twice this rate. Under attribution, the shared pool loses one process restart per poison case instead of three, and isolated crashes take down only one slot each.

### 81.3.5 Why Two Solo Crashes on Two Hosts

One solo crash could be a host fault or a transient resource problem that happened while the case ran alone. A second solo crash on a different host rules out the host and makes a transient coincidence unlikely. A third attempt would add little evidence and cost another crash. The two-host rule also gives the evidence an engineer needs: the same exit reason on two machines points at the content, not the infrastructure. Cases with intermittent failure modes are the exception, covered in residual risk.

### 81.3.6 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Isolated single-slot workers | A small reserved pool | Pool sized for the suspect rate; scales on demand |
| Attempts charged at start | A case killed by an unrelated host fault is charged | Attribution clears it |
| Quarantine rate guard | Delays isolation during true mass poison | Page within minutes; human decides |
| Ingress sandboxing | Extraction latency | Applied to risky types only |

### 81.3.7 Residual Risk

- Non-deterministic poison (crashes sometimes) may escape attribution; it needs a higher solo limit or human review on any solo crash.
- A poison case that hangs rather than crashes is caught by timeouts, not crash attribution; the same policy applies to repeated timeouts.
- Quarantined cases rely on human handling; during a surge those humans are scarce ([Chapter 72](072-approval-queue-eight-hundred.md)).

### 81.3.8 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| One case per process (single-slot workers everywhere) | Attribution is automatic; still need the attempt limit and rate guard. |
| Crash-proof extraction (all parsing in sandbox) | Poison becomes an ordinary error; keep the policy for unknown paths. |
| Cases with strict regulatory deadlines | Quarantine pages immediately; no waiting for batch review. |

### 81.3.9 The Decision Leadership Must Make

1. **Approve the attempt limit and quarantine policy**, including human handling of quarantined cases within deadline.
2. **Fund the isolated worker pool and ingress sandboxing.**

---

## 81.4 Engineering Execution

### 81.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Attempt counter incremented at start | Orchestrator team |
| 2 | Crash attribution with isolated re-run | Orchestrator team |
| 3 | Quarantine with preserved state and human routing | Orchestrator team; review tooling |
| 4 | Quarantine rate guard and paging | Operations |
| 5 | Ingress validation and sandboxed extraction | Ingress team; harness team |
| 6 | Poison injection test | Platform test team |

### 81.4.2 Policy Configuration

```yaml
poison_policy:
  attempt_counted_at: start
  on_process_crash:
    suspects: all_cases_on_process
    rerun: isolated_single_slot
  quarantine:
    after_solo_crashes: 2
    distinct_hosts_required: 2
    preserve_state: true
    route_to: human_review
    keep_deadline: true
  rate_guard:
    max_quarantines: 10
    window_minutes: 10
    action: pause_and_page
  timeouts:
    treat_repeated_solo_timeouts_as_crash: true
isolated_pool:
  min_workers: 4
  max_workers: 32
ingress:
  attachment_max_mb: 25
  extraction: sandboxed
  extraction_memory_mb: 512
  extraction_timeout_s: 20
```

### 81.4.3 Attribution Logic

```python
"""X2: attribute a process crash to the case that caused it."""


def on_process_crash(cases_on_process, schedule_isolated):
    for case in cases_on_process:
        case["suspect"] = True
        schedule_isolated(case)                # re-run alone; not charged yet


def on_isolated_result(case, outcome, host_id, quarantine, policy):
    if outcome != "crash":
        case["suspect"] = False                # cleared; innocent bystander
        case["attempts_charged"] = case.get("attempts_charged", 0)
        return "cleared"
    case.setdefault("solo_crash_hosts", set()).add(host_id)
    case["attempts_charged"] = case.get("attempts_charged", 0) + 1
    hosts = case["solo_crash_hosts"]
    if case["attempts_charged"] >= policy["after_solo_crashes"] and \
            len(hosts) >= policy["distinct_hosts_required"]:
        quarantine(case)
        return "quarantined"
    return "retry_isolated"
```

### 81.4.4 Quarantine Record

```json
{
  "case_id": "case-…",
  "quarantined_at": "…",
  "reason": "solo_crash",
  "solo_crash_hosts": ["host-a", "host-b"],
  "exit_reasons": ["SIGSEGV in document extraction", "SIGSEGV in document extraction"],
  "last_completed_step": "classify",
  "deadline": "…",
  "priority": "P1",
  "routed_to": "human_review",
  "content_refs": ["attachment-…"]
}
```

### 81.4.5 Poison Path Sequence

```mermaid
sequenceDiagram
    autonumber
    participant X2 as X2 Orchestrator
    participant W as Shared worker process
    participant ISO as Isolated worker
    participant Q as Quarantine
    participant HR as Human review
    X2->>W: start 8 cases (counters +1 at start)
    W--xX2: process crashes
    X2->>ISO: re-run each of 8 cases alone
    ISO-->>X2: 7 succeed, cleared
    ISO--xX2: 1 crashes alone on host A
    X2->>ISO: re-run on host B
    ISO--xX2: crashes alone again
    X2->>Q: quarantine with state and evidence
    Q->>HR: case with deadline and failure evidence
```

**Figure 81.2 One poison case among eight.**

### 81.4.6 Runbook: Poison Cases

1. Confirm the pattern is poison (few cases, solo crashes, distinct hosts), not systemic (81.2.3).
2. Check quarantined cases' deadlines; assign P1 to reviewers immediately.
3. Identify the trigger from exit reasons and content; block that content type at ingress if needed.
4. Ship the fix; replay quarantined cases in staging; release them when they pass.
5. Add the triggering input to the ingress test corpus.

---

## 81.5 Verification

### 81.5.1 Reproducible Test

1. At surge load in staging, inject poison cases (for example, crafted attachments that crash extraction) at a known rate.
2. Measure total crashes, slots offline over time, time to quarantine, innocent cases quarantined, and throughput of other cases.
3. Inject a dependency failure to confirm the rate guard prevents mass quarantine.

### 81.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Poison cases isolated | After 2 solo crashes on distinct hosts |
| Innocent cases quarantined | Zero |
| Throughput of other cases | Within normal variation, apart from a bounded transient |
| Dependency outage | No mass quarantine; rate guard pages |
| Quarantined cases routed to humans with deadlines | 100% |

### 81.5.3 Sign-Off Evidence

- Injection test report.
- Rate-guard test report.
- Ingress test corpus with known-bad inputs.

### 81.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Process crashes per minute | Above baseline |
| Quarantine count | Any P1; rate guard breach |
| Quarantined cases unresolved near deadline | Any |
| Isolated pool saturation | Above 80% |

### 81.5.5 What the Test Does Not Prove

Injected poison is known poison. Real poison can be intermittent, can depend on combinations of fields, or can crash only under memory pressure during a surge. The test proves the mechanism; production evidence (solo-crash counts, quarantine outcomes) proves its tuning. Every real quarantine should add its input to the test corpus.

---

## 81.6 Leadership Directive

> **Directive: one bad case may not take fleet capacity, and an innocent case may never be quarantined for sharing a worker with it.**
>
> **Owner:** Head of AI platform engineering.
>
> **Deliver:** attempt limit and start-time counting now; crash attribution, isolated pool, rate guard and ingress sandboxing within one quarter.
>
> **Evidence to bring to review:** injection test results, quarantine records and their outcomes.
>
> **Escalate immediately if:** process crashes rise during a surge without quarantine; any innocent case is quarantined; or a quarantined P1 case misses its deadline.
