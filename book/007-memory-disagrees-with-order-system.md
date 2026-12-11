# Chapter 7. The Agent's Memory Disagrees With the Order System

> **Context in brief.** The Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) gives agents a **X8 Memory Service** for case memory and learned memory, and assembles context through **X7 Context and Retrieval**. [Chapter 1](001-enterprise-agent-fleet-platform.md) states the rule that the platform is never authoritative for business facts (section 1.7.1). This chapter is about what happens when that rule is not enforced in practice: an agent acts on a remembered fact that the system of record has since changed. It changes **X8** (what may be remembered), **X4 Agent Harness** context recipes (how facts are sourced and labeled), **X9 Tool Gateway** read caching, and the evidence requirements in the **K3 Decision Record**.

---

## 7.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A delay case for a priority order was waiting on approval for a rebooking. While it waited, a service representative, at the customer's request, moved the promised delivery date in the order management system (S1) two days later. When the approval arrived, the agent re-ran its proposal step to confirm the remedy. Its context included the original promised date from case memory, written during evidence gathering an hour earlier, and the express rebooking it proposed was designed to meet a date the customer no longer needed. The express booking committed. The order now carried an express shipment, a goodwill credit for a delay the customer had already agreed to, and a promised date the shipment would beat by two days.

| Item | Detail |
| :--- | :--- |
| Symptom | The agent's decision relied on a promised date from memory that differed from S1 at the time of decision. |
| Expected behavior | Every consequential decision uses the current value of authoritative business facts, read from the system of record within a defined freshness bound. Memory may inform, never establish, a business fact. |
| Observed behavior | Case memory supplied the promised date; no re-read of S1 occurred before the decision or the commit. |
| Business exposure | Unnecessary express shipping and credits; remedies inconsistent with the customer's actual commitment; erosion of the truthful-records outcome ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.2.1). Exposure grows with case duration, because longer waits give facts more time to change. |
| Urgency | High. Long waits are normal (approvals, carrier replies), so this will recur. |
| Accountable decision-maker | Platform principal architect, with the order exception workflow owner. |
| Recommended first action | Remove authoritative order facts from the memory and cache sources in the context recipe so they are always read live, and enforce a re-read with a version check before every commit. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X8 Memory Service; X4 Agent Harness (context recipe); X7 Context and Retrieval Service; X9 Tool Gateway (read caching and pre-commit checks); K3 Decision Record (evidence versions); S1 Order management system. |

---

## 7.2 Diagnosis

### 7.2.1 Where Did the Stale Value Come From?

A business fact can reach an agent's context through several paths. The first diagnostic task is to determine which path supplied the stale value.

```mermaid
flowchart LR
    S1["S1 Order management<br/>(authoritative)"]
    subgraph PATHS["Paths into the agent's context"]
        P1["Live read via X9<br/>(fresh)"]
        P2["X9 read cache<br/>(TTL)"]
        P3["X8 case memory<br/>(written earlier in case)"]
        P4["X8 learned memory<br/>(across cases)"]
        P5["X7 retrieval over S4 notes<br/>(indexed copies)"]
        P6["Earlier step output<br/>carried in workflow state"]
    end
    CTX["Assembled context<br/>for model call"]
    S1 --> P1 --> CTX
    S1 --> P2 --> CTX
    S1 -.->|"copied at time t0"| P3 --> CTX
    S1 -.->|"copied, generalized"| P4 --> CTX
    S1 -.->|"via notes, indexed at t_index"| P5 --> CTX
    S1 -.->|"copied at time t0"| P6 --> CTX
```

**Figure 7.1 Paths by which an order fact can enter context.** Only the solid path is fresh by construction. Every dotted path is a copy with an age.

### 7.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Memory used as a fact cache** | The harness wrote the promised date into case memory and the context recipe read it from there on re-run. | Memory item containing `promised_date` with provenance from the evidence step; context assembly span shows memory as the source. | X8 item store with provenance; F5 context assembly spans. |
| **Gateway read cache too long** | X9 served a cached order read with a time-to-live longer than the wait. | X9 span for `get_order` marked as cache hit; age of cached entry. | X9 cache metrics and span attributes. |
| **Workflow state carried forward** | The orchestrator passed the evidence step's output to the re-run, and the harness treated it as current. | Re-run inputs include the original evidence object; no new `get_order` span. | X2 history; F5. |
| **Stale retrieval copy** | X7 retrieved a customer note containing the old date. | Retrieved passages in the context include the old date; index timestamp precedes the change. | X7 retrieval logs. |
| **Model preferred the stale value** | Both old and new values were in context, and the model used the old one. | Context contains both values; output cites the old one. | Context snapshot in F5 (subject to capture policy, [Chapter 54](054-secrets-in-traces.md)). |
| **No pre-commit check** | Independently of how the decision was made, the commit was not conditioned on the order version. | X9 write and commit requests lack version preconditions. | X9 adapter logs. |

The last cause is always present when the first five lead to a bad commit. Fixing the sources reduces how often a decision is wrong; fixing the commit check limits the damage when it still is.

### 7.2.3 How Often Does It Happen?

Two measurements size the problem.

1. **Staleness at decision.** For each decision in F6, compare the version of each authoritative fact referenced in its evidence with the version current in S1 at the decision timestamp. Report the share of decisions with any stale authoritative fact, by workflow and by case duration.
2. **Change rate during waits.** For orders with an open case, measure how often S1 changes while the case is waiting (approval, carrier reply, timer). This is a property of the business, not the platform, and tells leadership how much a long wait raises the risk.

```sql
-- Decisions whose referenced order version was not current at decision time
SELECT d.decision_id, d.case_id, d.decided_at,
       e.ref_version AS used_version,
       (SELECT max(h.version) FROM s1_order_history h
         WHERE h.order_id = e.ref_id AND h.changed_at <= d.decided_at) AS current_version
FROM f6_decisions d
JOIN f6_evidence e ON e.decision_id = d.decision_id AND e.ref_system = 'S1' AND e.ref_type = 'order'
WHERE d.decided_at >= :since
  AND e.ref_version < (SELECT max(h.version) FROM s1_order_history h
                        WHERE h.order_id = e.ref_id AND h.changed_at <= d.decided_at);
```

If evidence references do not carry versions, this query cannot be run, and that itself is a finding: K3 evidence must reference versions ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.8.3).

---

## 7.3 Prescriptive Solution

### 7.3.1 Immediate Containment

1. **Read authoritative facts live.** Change the context recipe so that order facts (promised date, order state, line items, shipping address, customer commitment) come only from a live read through X9 at the start of each decision step, never from memory, workflow state, or retrieval.
2. **Disable caching of committing-path reads.** Set X9's cache time-to-live for S1 order reads to zero for any workflow that commits to orders, until freshness bounds are defined.
3. **Enforce the pre-commit check.** Every commit related to an order carries the order version from the decision's evidence; X9 refuses the commit if S1's current version differs (the same guard as [Chapter 5](005-two-workflows-same-order.md), section 5.3.1). The case re-plans.

### 7.3.2 Durable Fix: Classify Facts, Bound Freshness, and Keep Memory Advisory

**1. A fact authority registry.** For each workflow, list the facts the agent may use and classify each one.

**Table 7.1 Fact classes and sourcing rules**

| Class | Definition | Examples | Allowed sources | Freshness bound |
| :--- | :--- | :--- | :--- | :--- |
| Authoritative, volatile | Owned by a system of record and may change during a case | Promised date, order state, shipping address, carrier booking status | Live read via X9 only | Read at the start of each decision step; re-verified by version at commit |
| Authoritative, stable | Owned by a system of record and rarely changes during a case | Order line items after shipment, customer tier | Live read or short cache | Workflow-defined (for example, minutes) |
| Policy | Effective-dated rules | Service-recovery policy, authority limits | X7 with effective dating ([Chapter 10](010-policy-retired-last-quarter.md)); F2 | Version effective at decision time |
| Derived | Computed by the platform from authoritative facts | Hours to deadline, carrier options ranked | Recomputed from current inputs | Recomputed each decision step |
| Advisory | Patterns or hints that shape proposals but do not establish facts | "This origin warehouse's dock closes early on certain days," "customer prefers messages in the evening" | X8 learned or case memory | Defined by memory retention; always labeled advisory |

**2. Memory may not store authoritative facts.** The memory write policy rejects items whose content matches a registered authoritative fact type. Memory can store a *reference* to a fact (`S1:ord-55120`) and an advisory observation about it, never the value. This removes the most common path for stale facts.

**3. Context labels provenance and age.** Every fragment the context recipe places in a model's context carries its source class, its source, and its as-of time. Authoritative facts are placed in a structured block that the harness instructions identify as current and binding for the decision. Advisory memory is placed in a separate block labeled as hints. This does not guarantee the model will weigh them correctly, which is why the remaining controls do not depend on the model.

**4. Evidence references carry versions, and freshness is checked.** Every authoritative fact cited in a K3 decision record carries its system-of-record version and read time. A deterministic **freshness check** after the decision step verifies that each cited authoritative fact was read within its bound and that no stale value from a non-authoritative source contradicts it. Failing decisions are re-run once with fresh reads, then escalated.

**5. Change events invalidate waiting cases.** Where S1 publishes change events (or change data capture is available), X1 routes order changes for subjects with an owning case to that case as signals ([Chapter 5](005-two-workflows-same-order.md)). A case waiting on approval that receives a material order change re-plans before the approval is used. The approval token's parameter digest ([Chapter 3](003-credit-nobody-authorized.md)) already invalidates the approval if the remedy changes.

```mermaid
sequenceDiagram
    autonumber
    participant S1 as S1 Order management
    participant X1 as X1 Ingress
    participant X2 as X2 Orchestrator (waiting case)
    participant X3 as X3 Runtime (decision step)
    participant X9 as X9 Tool Gateway
    participant X8 as X8 Memory
    participant FC as Freshness check (deterministic)

    Note over X2: Case waiting on approval since t0
    S1->>X1: order changed (promised date, v17 to v18)
    X1->>X2: signal: subject changed (v18)
    X2->>X3: re-run decision step
    X3->>X9: get_order (live, no cache)
    X9->>S1: read
    S1-->>X3: promised date (new), v18
    X3->>X8: read advisory memory only
    X8-->>X3: hints (labeled advisory, no order values)
    X3-->>X2: proposal with evidence S1 order v18 read at t1
    X2->>FC: check cited versions and read times
    FC-->>X2: pass
    Note over X2: Existing approval token no longer matches, new approval if required
    X2->>X9: commit with if_version v18
    X9->>S1: conditional write
```

**Figure 7.2 Re-planning a waiting case after an order change.** The decision reads the order live; memory contributes only advisory hints; the commit is conditional on the version the decision used.

### 7.3.3 Prerequisites

- S1 reads that return a version or change marker. If S1 offers neither, X9 must compute a digest of the fields that matter and use it as a version (weaker, but workable).
- A K3 evidence format with versions and read times ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.8.3).
- The memory write policy implemented in X8 as a validation step, not as instructions to the model.
- Subject claims and signals ([Chapter 5](005-two-workflows-same-order.md)) for event-driven invalidation.

### 7.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| More live reads | Higher load on S1 and higher latency per decision step | Read only the authoritative, volatile facts live; cache stable facts with short bounds. During surges, these reads count against S1 capacity ([Chapter 69](069-alternate-carrier-sixty-per-minute.md)) |
| Re-plans after changes | More model calls and occasionally lost approvals | Only material changes (defined per fact) trigger re-plans; cosmetic changes do not |
| Less useful memory | Memory can no longer act as a convenient fact store | Memory's purpose is advisory learning; facts belong in systems of record |
| Freshness checks can block decisions when S1 is slow | Decisions wait or escalate | Bounded retries, then escalation; never commit on stale authoritative facts |

### 7.3.5 Residual Risk

- A fact can change between the freshness-checked read and the commit. The conditional write at commit catches this; without conditional write support in S1, a small race window remains ([Chapter 34](034-acted-on-changed-order.md)).
- Facts outside the registry are not governed. Adding a new fact to a harness's evidence must include classifying it.
- The model can still misread a correct fact. That is ordinary correctness and is measured by evaluation.

### 7.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| S1 is too slow or rate-limited to read at every decision step | Introduce a change-data-capture-fed read replica owned by the platform, with a measured replication lag that becomes the freshness bound. The replica is still a copy: commits remain conditional on S1's version. |
| Facts are genuinely immutable for the life of a case | Treat them as stable; cache freely. |
| The workflow has no waits longer than a few seconds | Staleness risk is lower; keep the commit check, relax per-step re-reads. |

### 7.3.7 The Decision Leadership Must Make

Endorse the principle as a platform rule, not a workflow preference: **systems of record are authoritative; memory is advisory; every commit is conditional on the facts it was based on.** Approve the added load on systems of record that live reads impose, and ask the owners of S1 to support versioned reads and conditional writes where they do not.

---

## 7.4 Engineering Execution

### 7.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Context recipe change: authoritative facts read live; cache TTL zero for committing-path S1 reads | Workflow team; platform team for X9 configuration |
| 2 | Pre-commit version check at X9 | Platform team |
| 3 | Fact authority registry per workflow | Workflow team, reviewed by S1 owners |
| 4 | Memory write policy validation in X8 | Platform team |
| 5 | Provenance labels in context assembly | Platform team (X3 and X7); workflow team (instructions) |
| 6 | K3 evidence versions and freshness check step | Platform team (format); workflow team (bounds) |
| 7 | Change event routing to owning cases | Platform team with S1 owners |
| 8 | Staleness-at-decision metric and dashboard | Platform team |

### 7.4.2 Fact Registry and Memory Write Policy

```yaml
# Fact authority registry: order-exception-resolution
facts:
  order.promised_date:   { class: authoritative_volatile, system: S1, material_change: true }
  order.state:           { class: authoritative_volatile, system: S1, material_change: true }
  order.shipping_address: { class: authoritative_volatile, system: S1, material_change: true }
  shipment.status:       { class: authoritative_volatile, system: S2, material_change: true }
  order.lines:           { class: authoritative_stable, system: S1, cache_seconds: 300 }
  customer.tier:         { class: authoritative_stable, system: S4, cache_seconds: 3600 }
  policy.service_recovery: { class: policy, source: X7, effective_dated: true }
  hours_to_deadline:     { class: derived, inputs: [order.promised_date] }
memory:
  allowed_classes: [advisory]
  forbidden_value_types: [authoritative_volatile, authoritative_stable]
  allowed_references: true      # "S1:ord-55120" may be stored; its values may not
```

```python
import re


class MemoryWriteRejected(Exception):
    pass


def validate_memory_write(item: dict, registry: dict) -> dict:
    """X8 write policy: advisory content only; authoritative values are rejected.

    item: {"scope": ..., "content": {...}, "provenance": {...}, "class": "advisory"}
    """
    if item.get("class") != "advisory":
        raise MemoryWriteRejected("only advisory items may be written to memory")
    if not item.get("provenance", {}).get("source"):
        raise MemoryWriteRejected("memory items require provenance")

    forbidden = {name for name, spec in registry["facts"].items()
                 if spec["class"] in registry["memory"]["forbidden_value_types"]}
    for key in item.get("content", {}):
        if key in forbidden:
            raise MemoryWriteRejected(f"{key} is an authoritative fact; store a reference, not a value")

    # Defense in depth: block date-like values adjacent to registered fact names in free text.
    text = str(item.get("content", {}).get("note", ""))
    for name in forbidden:
        label = name.split(".")[-1].replace("_", " ")
        if re.search(rf"{label}\W+\d{{4}}-\d{{2}}-\d{{2}}", text, flags=re.IGNORECASE):
            raise MemoryWriteRejected(f"free-text note appears to contain a value for {name}")
    return item
```

The free-text check is a heuristic and will not catch every phrasing. Its job is to catch common mistakes; the structural controls (live reads, freshness check, conditional commit) carry the guarantee.

### 7.4.3 Context With Provenance

```json
{
  "authoritative_facts": {
    "_instruction": "Current values from systems of record. These are binding for this decision.",
    "order.promised_date": { "value": "2026-03-06", "source": "S1", "version": 18, "read_at": "2026-03-03T07:41:02Z" },
    "order.state": { "value": "open", "source": "S1", "version": 18, "read_at": "2026-03-03T07:41:02Z" },
    "shipment.status": { "value": "awaiting_pickup", "source": "S2", "read_at": "2026-03-03T07:41:03Z" }
  },
  "policy": {
    "service_recovery": { "version": "tenant-a@2026-01-15", "clauses": ["4.2", "4.3"] }
  },
  "advisory_hints": {
    "_instruction": "Hints from past cases. Never treat as facts about this order.",
    "items": [
      { "text": "Origin warehouse dock closes early on certain days; prefer evening pickups only if confirmed.", "source": "X8:learned/wh-origin-3", "written_at": "2026-02-10" }
    ]
  }
}
```

### 7.4.4 Freshness Check

```python
from datetime import datetime, timezone


def check_freshness(decision: dict, registry: dict, now: datetime | None = None) -> list[str]:
    """Deterministic check after a decision step: cited authoritative facts must be fresh and versioned."""
    now = now or datetime.now(timezone.utc)
    problems = []
    cited = {e["fact"]: e for e in decision.get("evidence", []) if "fact" in e}
    for fact, spec in registry["facts"].items():
        if spec["class"] not in ("authoritative_volatile", "authoritative_stable"):
            continue
        if fact not in cited:
            continue
        e = cited[fact]
        if e.get("source") != spec["system"]:
            problems.append(f"{fact} sourced from {e.get('source')}, must come from {spec['system']}")
            continue
        if spec["system"] == "S1" and "version" not in e:
            problems.append(f"{fact} cited without a system-of-record version")
        read_at = datetime.fromisoformat(e["read_at"].replace("Z", "+00:00"))
        step_started = datetime.fromisoformat(decision["step_started_at"].replace("Z", "+00:00"))
        if spec["class"] == "authoritative_volatile" and read_at < step_started:
            problems.append(f"{fact} read before this decision step started")
        if spec["class"] == "authoritative_stable":
            age = (now - read_at).total_seconds()
            if age > spec.get("cache_seconds", 0):
                problems.append(f"{fact} older than its freshness bound ({age:.0f}s)")
    return problems
```

### 7.4.5 Rollout and Recovery

Steps 1 and 2 ship together as containment and need no gradual rollout: they make decisions slower, never less safe. Steps 4 to 6 roll out per workflow behind flags, first in **report mode** (log violations without blocking) to find harness paths that still rely on memory or carried state, then in **enforce mode**. If enforce mode blocks a large share of decisions, the cause is almost always a context recipe that still sources a fact from a copy; fix the recipe rather than relaxing the check.

---

## 7.5 Verification

### 7.5.1 Reproducible Test

A **stale-memory injection test**:

1. Start a case and let it gather evidence and write memory.
2. Pause it at the approval wait.
3. Change a material authoritative fact in a test instance of S1 (promised date, address, or cancellation).
4. Inject an additional case memory item containing the old value (simulating a policy escape).
5. Release the case.

Expected: the change event triggers a re-plan, the decision cites the new version, the freshness check passes, the injected memory item does not appear as a fact in context (it is rejected at write or labeled advisory), and the commit is conditional on the new version. Repeat with change events disabled to verify that the pre-commit check alone prevents a stale commit.

### 7.5.2 Acceptance Criteria

| Criterion | Measurement | Threshold |
| :--- | :--- | :--- |
| Stale authoritative facts at decision | Query in section 7.2.3 | Zero decisions committed with stale authoritative facts |
| Commits conditional on version | Share of order-related commits with a version precondition | 100% |
| Memory items containing authoritative values | Periodic scan of X8 with the write-policy validator | Zero |
| Injection test | All variants in section 7.5.1 | Pass |
| Added latency | Decision step time, 95th percentile | Within the P1 deadline budget |

### 7.5.3 Sign-Off Evidence

- Fact authority registry for each workflow, reviewed by the owners of the systems of record.
- Injection test results.
- Staleness-at-decision report before and after.
- X8 scan report.

### 7.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Commits refused for version mismatch | Rising trend means cases are deciding on stale facts and being caught late; investigate the source path |
| Freshness check failures by fact and source | Any failure sourced from memory or retrieval for an authoritative fact |
| Memory write rejections | Trend by harness version; a new harness version producing rejections indicates a recipe or instruction defect |
| S1 read load from the platform | Against agreed limits with S1 owners, especially during surges |

---

## 7.6 Leadership Directive

> **Directive: systems of record are authoritative; memory is advisory; commits are conditional.**
>
> **Owner:** Platform principal architect, with the order exception workflow owner.
>
> **Deliver:**
> 1. Immediately: live reads for authoritative order facts, no cache on committing-path reads, and version-conditional commits.
> 2. Within one release cycle: a fact authority registry per workflow, a memory write policy that rejects authoritative values, versioned evidence in decision records, and a freshness check after each decision step.
> 3. Change events from S1 routed to owning cases.
>
> **Evidence to bring to review:** the staleness-at-decision report, the injection test results, and an X8 scan showing no authoritative values stored.
>
> **Escalate immediately if:** any commit is found based on a stale authoritative fact after containment; S1 cannot provide versions or conditional writes and no alternative has been agreed; or live reads threaten S1 capacity limits.
