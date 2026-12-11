# Chapter 9. The Framework Upgrade Broke Production

> **Context in brief.** The Enterprise Agent Fleet Platform separates the workflow-owned **X4 Agent Harness** from the platform-owned **X3 Agent Runtime** ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.5). Many organizations build one or both with an open-source or vendor agent framework. This chapter decides which layers the organization must own as its own contracts, which it can adopt from frameworks, and how framework upgrades are qualified. It changes **X3**, the format of **X4**, and the release qualification performed by **F3** and **F4**.

---

## 9.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The platform team upgraded the agent framework used by the runtime from one minor release to the next to pick up a fix. Unit tests passed. Within an hour of deployment, cases resumed after approval waits began failing: their saved agent state could not be loaded by the new version. New cases ran, but traces showed the model now issuing several tool calls in parallel where previously it issued one at a time, because the new release enabled parallel tool calls by default. Two cases issued a carrier quote request and a booking request in the same turn, booking an option before its quote had been returned.

| Item | Detail |
| :--- | :--- |
| Symptom | A framework minor release changed behavior: saved state from in-flight cases became unreadable, and tool-call execution semantics changed from sequential to parallel by default. |
| Expected behavior | Framework upgrades do not change platform behavior unless the change is deliberate, tested, and released as a platform change. In-flight cases resume across upgrades. |
| Observed behavior | Behavior and persisted formats were determined by framework internals and defaults, not by platform contracts. |
| Business exposure | Stuck cases past their deadlines ([Chapter 83](083-case-stuck-four-days.md)); bookings without valid quotes; a release process that cannot predict the effect of dependency updates. Every workflow on the platform is exposed at once, because the runtime is shared ([Chapter 96](096-platform-upgrade-every-team-retests.md)). |
| Urgency | High. |
| Accountable decision-maker | Head of platform engineering. |
| Recommended first action | Roll back the runtime to the previous framework version, verify that in-flight cases resume, and freeze framework upgrades until contract tests exist. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X3 Agent Runtime; X4 Agent Harness (format); X2 Workflow Orchestrator (checkpoint compatibility); F3 Release and Configuration Service; F4 Evaluation Service (qualification). |

---

## 9.2 Diagnosis

### 9.2.1 Reconstruction

```mermaid
sequenceDiagram
    autonumber
    participant X2 as X2 Orchestrator
    participant RTo as X3 Runtime (framework v1.n)
    participant RTn as X3 Runtime (framework v1.n+1)
    participant X6 as X6 Model Gateway
    participant X9 as X9 Tool Gateway

    Note over X2,RTo: Before upgrade
    X2->>RTo: run step (case A)
    RTo->>RTo: save agent state (framework-native serialization)
    RTo-->>X2: checkpoint blob, waiting for approval
    Note over RTo,RTn: Runtime upgraded
    X2->>RTn: resume step (case A, checkpoint blob)
    RTn-->>X2: error: cannot deserialize state
    X2->>RTn: run step (case B, new)
    RTn->>X6: model call (parallel tool calls now enabled by default)
    X6-->>RTn: two tool calls: get_quote, book_shipment
    par executed concurrently
        RTn->>X9: get_quote
    and
        RTn->>X9: book_shipment (option not yet quoted)
    end
```

**Figure 9.1 Two failures from one upgrade.** The persisted state belonged to the framework's format, and tool-call concurrency was a framework default.

### 9.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Persisted state in framework-native format** | Checkpoints are framework objects serialized by the framework, so a framework change can break them. | Checkpoint blobs contain framework class names or version tags; deserialization errors only for cases started before the upgrade. | X2 checkpoint store; runtime error logs by case start time. |
| **Changed defaults** | The platform relied on a framework default (sequential tool execution) instead of setting it explicitly. | Framework release notes; runtime configuration lacks an explicit setting for the behavior. | Changelog; runtime configuration. |
| **Use of framework internals** | Platform code calls undocumented framework functions that changed. | Imports from private or internal modules. | Static analysis of runtime code. |
| **Transitive dependency change** | A model provider SDK or serialization library upgraded along with the framework. | Lockfile diff shows changes beyond the framework itself. | Dependency lockfile history. |
| **Versioning promise not what was assumed** | The framework does not follow semantic versioning strictly, or is at major version zero, where any change is permitted. | Framework's stated versioning policy; version number. | Project documentation. |
| **Tests do not cover behavior** | Unit tests mock the framework, so behavior changes pass. | Test suite contains no tests that execute the real framework against recorded model responses. | Test inventory. |

Semantic versioning reserves the major version for incompatible API changes, the minor version for backward-compatible additions, and the patch version for backward-compatible fixes; it also states that major version zero is for initial development and anything may change at any time [1]. Many agent frameworks are young, change quickly, and treat behavior changes (defaults, prompt formatting, retry logic) as compatible because the *API* is unchanged. For a production platform, behavior is the API.

### 9.2.3 Inventory of Coupling

Before choosing a remedy, list every point where the platform depends on the framework. The list is usually longer than expected.

| Coupling point | Example | Risk if the framework changes it |
| :--- | :--- | :--- |
| Persisted state format | Agent memory objects pickled into checkpoints | In-flight cases cannot resume |
| Tool-call semantics | Parallel versus sequential, retry on tool error, argument coercion | Actions in the wrong order or repeated |
| Prompt and message assembly | Framework injects system text or reformats tool results | Model behavior shifts; evaluation results invalid |
| Model client | Framework wraps provider SDKs, sets parameters | Silent parameter changes; routing bypasses X6 |
| Retry and timeout behavior | Framework retries model or tool calls internally | Duplicate tool calls; budgets exceeded ([Chapter 26](026-agent-loops-forty-tool-calls.md)) |
| Telemetry | Framework emits its own spans | Trace contract K6 broken ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)) |
| Output parsing | Framework repairs or coerces model output | Invalid outputs accepted ([Chapter 22](022-invalid-json-one-in-two-hundred.md)) |

---

## 9.3 Prescriptive Solution

### 9.3.1 Immediate Containment

1. **Roll back** the runtime to the previous framework version as a platform bundle rollback ([Chapter 93](093-rollback-prompt-not-behavior.md)). Verify that the cases failing to resume now resume, and that no case resumed on the new version made commits that need reconciliation.
2. **Reconcile** the cases that ran on the new version: identify bookings made without a returned quote and route them to remediation ([Chapter 77](077-undo-yesterdays-decisions.md)).
3. **Freeze** framework and transitive dependency upgrades for the runtime until the qualification process below exists.

### 9.3.2 Durable Fix: Own the Contracts, Adopt the Machinery

The organization should **own** the contracts that determine behavior and persistence, and may **adopt** framework machinery behind those contracts.

```mermaid
flowchart TB
    subgraph OWN["Owned by the organization (stable contracts)"]
        H["Harness format (X4):<br/>instructions, context recipe,<br/>tool declarations, schemas,<br/>budgets, stop conditions"]
        TC["Tool contract (K2) and<br/>tool-call semantics:<br/>sequencing, retries, idempotency"]
        CP["Checkpoint format:<br/>platform-defined, versioned,<br/>framework-independent"]
        MC["Model call contract (K5)<br/>via X6 only"]
        TR["Trace contract (K6)"]
        OUT["Output validation (schemas)"]
    end
    subgraph ADAPT["Adapter layer (owned, thin)"]
        AD["Runtime adapter:<br/>maps owned contracts to<br/>framework calls and back"]
    end
    subgraph ADOPT["Adopted (replaceable machinery)"]
        FW["Agent framework:<br/>step loop, message handling,<br/>tool dispatch helpers"]
    end
    H --> AD
    TC --> AD
    CP --> AD
    MC --> AD
    TR --> AD
    OUT --> AD
    AD --> FW
```

**Figure 9.2 Ownership layers in the runtime.** The adapter is the only code that knows the framework exists. Everything above it is expressed in the platform's own terms.

The specific rules:

1. **Harness format is the platform's.** Workflow teams write harnesses in the platform's format ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.5). The runtime adapter translates them for the framework. A workflow team never imports the framework.
2. **Checkpoint format is the platform's.** The runtime persists agent state as a platform-defined, versioned document: the messages exchanged, tool calls and results with their identifiers, budgets consumed, and the harness version. It never persists framework objects. Resuming means rebuilding framework state from the platform document.
3. **Behavioral settings are explicit.** Every behavior the platform depends on, including tool-call concurrency, internal retries, output repair, and message formatting, is set explicitly in the adapter, never left to a default. Where the platform needs a guarantee the framework cannot provide (for example, strictly sequential execution of committing tools), the adapter enforces it.
4. **Model and tool calls go through platform gateways.** The framework's built-in model clients and tool executors are configured to call X6 and X9, so routing, quotas, authorization, and idempotency are not framework concerns.
5. **Telemetry follows the platform's trace contract.** Framework spans are either mapped to K6 or suppressed.

**Tool-call sequencing.** The parallel-tool-call failure deserves its own rule, independent of frameworks. The tool contract (K2) classifies tools by side-effect class ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.7.3). The runtime may execute **read** tools in parallel. It executes **reversible writes** and **irreversible commits** one at a time, in the order proposed, and only after the reads they depend on have returned. A model's request to run a commit in parallel with the read it depends on is executed as a sequence, or refused and returned to the model with an explanation.

### 9.3.3 Upgrade Qualification

A framework upgrade is a platform release. It passes the same gates as any platform change, plus checks specific to dependencies.

```mermaid
flowchart LR
    U["Candidate framework<br/>or dependency version"] --> L["Lockfile diff review:<br/>every changed package<br/>and its changelog"]
    L --> CT["Contract tests:<br/>adapter against owned contracts<br/>with real framework,<br/>recorded model responses"]
    CT --> CK["Checkpoint compatibility:<br/>resume a corpus of saved<br/>checkpoints from production"]
    CK --> RE["Regression evaluation:<br/>every workflow's suite (F4)<br/>on recorded tool responses"]
    RE --> TRC["Trace diff:<br/>tool-call order, counts,<br/>tokens per case"]
    TRC --> CAN["Canary by tenant<br/>and priority (F3)"]
    CAN --> GA["General availability"]
    CT -- "fail" --> STOP["Block upgrade"]
    CK -- "fail" --> STOP
    RE -- "fail" --> STOP
    TRC -- "unexplained change" --> STOP
```

**Figure 9.3 Qualification pipeline for framework and dependency upgrades.**

The **trace diff** is the step most teams omit. Running the same recorded cases on the old and new versions and comparing the sequence of tool calls, the number of model calls, and tokens per case reveals behavior changes that pass functional tests: a change in tool-call ordering, an extra internal retry, or a larger prompt.

### 9.3.4 Prerequisites

- A corpus of checkpoints sampled from production (redacted as required, [Chapter 54](054-secrets-in-traces.md)) for compatibility tests.
- Recorded model and tool responses for the evaluation sets, so that tests are deterministic.
- A lockfile that pins all transitive dependencies of the runtime.
- Every workflow's evaluation suite registered in F4, so platform qualification can run them all ([Chapter 96](096-platform-upgrade-every-team-retests.md)).

### 9.3.5 Trade-offs

| Trade-off | Consequence |
| :--- | :--- |
| Owning formats and an adapter is engineering work | The platform team maintains an adapter and a checkpoint format instead of using the framework's directly |
| Slower adoption of framework features | New capabilities arrive after qualification, not on release day |
| Explicit settings can lag framework improvements | A better default in a new release is not used until the platform chooses it |
| Swap-out becomes possible | The same adapter boundary that protects against upgrades makes replacing the framework a bounded project rather than a rewrite |

### 9.3.6 Residual Risk

- An adapter can leak framework concepts if it is not reviewed; check that workflow code and harnesses never import the framework.
- Recorded-response tests cannot detect changes in how a framework formats prompts if the recorded responses are replayed regardless of the prompt. Include a **prompt snapshot test**: the exact assembled model input for each test case is compared against a stored snapshot, and any difference requires review.
- Security fixes in frameworks may need to ship faster than full qualification allows. Define an expedited path: contract tests, checkpoint compatibility, and a reduced regression set, followed by full qualification within an agreed window.

### 9.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| The organization runs a single, low-risk workflow with no long waits | A thinner adapter may suffice; still own the checkpoint format if any case waits across deploys. |
| The framework is the organization's own, or a vendor contract guarantees behavioral compatibility | Contract tests are still required; the adapter can be thinner. |
| The framework provides durable execution as well | Durable state is then a framework format by definition; require its documented versioning and replay guarantees ([Chapter 30](030-deployed-code-broke-running-cases.md)) and test them in qualification. |

### 9.3.8 The Decision Leadership Must Make

1. **Decide what the organization owns:** harness format, tool-call semantics, checkpoint format, model and tool access, telemetry, and output validation. Approve the engineering cost of the adapter.
2. **Classify framework upgrades as platform releases** subject to qualification, with an expedited path for security fixes.
3. **Approve the freeze** until qualification exists.

---

## 9.4 Engineering Execution

### 9.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Rollback, reconciliation, freeze | Platform team; workflow teams for remediation |
| 2 | Coupling inventory (Table in section 9.2.3) | Platform team |
| 3 | Platform checkpoint format and migration of existing checkpoints | Platform team |
| 4 | Runtime adapter with explicit settings and sequencing rule | Platform team |
| 5 | Contract, checkpoint, prompt snapshot, and trace-diff tests | Platform team |
| 6 | Qualification pipeline wired into F3 and F4 | Platform team |
| 7 | Static check: no framework imports outside the adapter | Platform team |

### 9.4.2 Platform Checkpoint Format

```json
{
  "checkpoint_format": "agent-step-state/2",
  "case_id": "case-7f3c2a",
  "step_id": "decide",
  "harness": "remedy-decision@4",
  "bundle_version": "order-exception@2026.05.0",
  "budget_consumed": { "steps": 3, "input_tokens": 18450, "output_tokens": 1210, "elapsed_ms": 14200 },
  "transcript": [
    { "role": "system_ref", "content_ref": "harness:remedy-decision@4#instructions" },
    { "role": "context", "content_ref": "context-snapshot:cs-55a1" },
    { "role": "model", "turn": 1, "tool_calls": [ { "id": "tc-1", "tool": "carrier.get_quote", "args_digest": "sha256:…" } ] },
    { "role": "tool_result", "tool_call_id": "tc-1", "result_ref": "x9-result:r-881", "status": "ok" },
    { "role": "model", "turn": 2, "output_ref": "proposal:p-17" }
  ],
  "pending": null
}
```

The checkpoint references content by identifier rather than embedding it, so that sensitive content stays in governed stores ([Chapter 54](054-secrets-in-traces.md)) and checkpoints stay small ([Chapter 71](071-case-database-bottleneck.md)).

### 9.4.3 Adapter Settings and Contract Tests

```yaml
# Runtime adapter: every behavior the platform depends on is explicit
framework_settings:
  parallel_tool_calls: platform_controlled    # adapter applies the sequencing rule
  internal_model_retries: 0                   # retries belong to X6 policy
  internal_tool_retries: 0                    # retries belong to X9 and K2 policy
  output_repair: disabled                     # schema validation is the platform's (Chapter 22)
  system_prompt_injection: disabled           # no framework-added instructions
  telemetry: map_to_k6
sequencing_rule:
  parallel_allowed: [read]
  sequential_required: [reversible_write, irreversible_commit]
  commit_requires_completed_reads: true
```

```python
"""Contract tests: run the real framework through the adapter with recorded model responses."""
import pytest

from runtime.adapter import RuntimeAdapter          # the only module that imports the framework
from runtime.checkpoint import load_checkpoint, save_checkpoint
from tests.recordings import recorded_model, recorded_tools, checkpoint_corpus


@pytest.fixture
def adapter():
    return RuntimeAdapter.from_config("config/adapter.yaml",
                                      model_client=recorded_model("parallel_quote_and_book"),
                                      tool_client=recorded_tools())


def test_commit_never_runs_in_parallel_with_its_read(adapter):
    result = adapter.run_step(harness="remedy-decision@4", case_fixture="delay_p1_basic")
    calls = result.tool_call_log
    quote = next(c for c in calls if c.tool == "carrier.get_quote")
    book = next(c for c in calls if c.tool == "carrier.book_shipment")
    assert book.started_at >= quote.completed_at


def test_no_framework_retries(adapter):
    result = adapter.run_step(harness="remedy-decision@4", case_fixture="tool_error_once")
    assert result.tool_call_log.count_for("carrier.get_quote") == 1   # retry decided by X9 policy, not framework


@pytest.mark.parametrize("ckpt", checkpoint_corpus())
def test_production_checkpoints_resume(adapter, ckpt):
    state = load_checkpoint(ckpt)
    resumed = adapter.resume(state)
    assert resumed.harness == state["harness"]
    assert save_checkpoint(resumed)["checkpoint_format"] == "agent-step-state/2"


def test_prompt_snapshot_unchanged(adapter, snapshot):
    assembled = adapter.assemble_model_input(harness="remedy-decision@4", case_fixture="delay_p1_basic")
    assert assembled == snapshot("remedy-decision@4/delay_p1_basic")
```

### 9.4.4 Dependency Policy

| Rule | Setting |
| :--- | :--- |
| Pinning | All runtime dependencies pinned in a lockfile, including transitive ones |
| Update cadence | Scheduled qualification windows; no ad hoc upgrades |
| Security fixes | Expedited path with reduced gates, full qualification within an agreed window |
| Major version zero dependencies | Treated as if every release were a major version |
| Framework imports | Only in the adapter module; enforced by static check in continuous integration |

### 9.4.5 Rollout and Recovery

Introduce the platform checkpoint format with a dual-write period: the runtime writes both formats and reads the platform format first, falling back to the framework format for older checkpoints. Once every in-flight case has a platform-format checkpoint (or has closed), stop writing the framework format. After that, a framework upgrade that breaks its own serialization can no longer strand cases. Rollback of a framework upgrade is a platform bundle rollback ([Chapter 93](093-rollback-prompt-not-behavior.md)) and is always available because checkpoints no longer depend on the framework version.

---

## 9.5 Verification

### 9.5.1 Reproducible Test

The qualification pipeline in Figure 9.3 is the reproducible test. Its inputs (candidate lockfile, checkpoint corpus, recorded responses, evaluation sets, prompt snapshots) are versioned, and its outputs are stored as the evidence package for the upgrade.

### 9.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Contract tests | All pass |
| Checkpoint corpus resumes on candidate version | 100% |
| Regression evaluation for every workflow | No significant regression on any protected slice ([Chapter 20](020-prompt-edit-broke-forty.md)) |
| Trace diff | No unexplained change in tool-call order, tool-call counts, or tokens per case beyond agreed tolerance |
| Prompt snapshots | Identical, or differences reviewed and accepted |
| Framework imports outside adapter | None |

### 9.5.3 Sign-Off Evidence

- Lockfile diff with reviewed changelogs.
- Qualification pipeline results.
- Canary results by tenant and priority, including deadline attainment and correctness from sampled review.
- Reconciliation report for the incident's affected cases.

### 9.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Checkpoint resume failures | Any occurrence |
| Commits issued concurrently with dependent reads | Any occurrence (X9 can detect by correlating tool-call timing within a step) |
| Tool calls and tokens per case by runtime version | Shift beyond tolerance after a runtime release |
| Framework version running per region | Drift from the registered platform version ([Chapter 94](094-two-hundred-agents-which-versions.md)) |

---

## 9.6 Leadership Directive

> **Directive: own the contracts that determine behavior and persistence; treat every framework upgrade as a platform release.**
>
> **Owner:** Head of platform engineering.
>
> **Deliver:**
> 1. Immediately: rollback, reconciliation of affected cases, and a freeze on runtime dependency upgrades.
> 2. Within one quarter: a platform-defined checkpoint format, a runtime adapter with explicit behavioral settings and the commit sequencing rule, and a qualification pipeline with contract, checkpoint, regression, prompt snapshot, and trace-diff tests.
>
> **Evidence to bring to review:** the coupling inventory, qualification results for the next framework version, and the static check showing no framework imports outside the adapter.
>
> **Escalate immediately if:** any in-flight case cannot resume after a release; any committing tool runs concurrently with a read it depends on; or a security fix cannot be shipped within the expedited path.

---

## References

Retrieved 2026-12-11.

1. Preston-Werner, T. *Semantic Versioning 2.0.0.* <https://semver.org/>
