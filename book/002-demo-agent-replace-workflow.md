# Chapter 2. The Demo Agent Resolved Every Exception. Should It Replace the Workflow?

> **Context in brief.** The order exception workflow from [Chapter 1](001-enterprise-agent-fleet-platform.md) runs at Stage 0: deterministic rules choose remedies, and cases the rules cannot handle go to a human work queue (X10). A team has built a prototype agent that resolves every case in a demonstration. This chapter decides where an agent should replace rules, where rules should stay, and where humans should remain. It changes **X2 Workflow Orchestrator** (which step runs which executor) and introduces the first production **X4 Agent Harness**.

---

## 2.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A prototype agent was shown to the executive team resolving twenty order exceptions end to end: it read carrier remarks, found alternate carriers, applied the service-recovery policy, and drafted a customer message. Every demonstration case ended with a sensible remedy. The sponsoring executive asked for the agent to replace the rule-based workflow "next quarter."

The platform team then ran the same agent in **shadow mode** against two weeks of production exceptions. The agent's proposals were recorded but not executed. On exception types that the rules already handle, the agent's proposals disagreed with the verified correct remedy more often than the rules did. On exception types that the rules send to the human queue, the agent's proposals were correct often enough to be interesting.

| Item | Detail |
| :--- | :--- |
| Symptom | Demonstration success did not carry over to shadow results. The agent underperforms the rules on routine exception types and outperforms the human-queue fallback on long-tail types. |
| Expected behavior | A replacement executor is at least as correct as what it replaces, at equal or lower cost per successful resolution, on the cases it will actually see. |
| Observed behavior | Correctness varies sharply by exception type. Aggregate shadow accuracy hides that the agent is worse where the rules are good and better where the rules are absent. |
| Business exposure | Replacing the workflow wholesale would lower correctness on the high-volume routine slice, which carries most commitments. Not adopting the agent leaves the long tail in a human queue that saturates first during surges ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.11.2). |
| Urgency | Medium. Nothing is broken in production. The risk is a decision made on demonstration evidence. |
| Accountable decision-maker | Accountable owner of the order exception workflow, with the head of platform engineering. |
| Recommended first action | Freeze the "replace" decision. Commission a step-level, slice-level shadow comparison against the Stage 0 baseline using a labeled replay set, and decide per exception type and per step. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X2 Workflow Orchestrator (executor selection per step); X4 Agent Harness (first production harness); F4 Evaluation Service (baseline and gate); F3 Release and Configuration Service (per-slice enablement). |

---

## 2.2 Diagnosis

### 2.2.1 Reconstructing the Gap

A demonstration answers the question *can this system produce a good outcome?* A production decision needs the answer to a different question: *on the distribution of cases we will actually receive, how often does it produce the correct outcome, at what cost, and how does that compare with what we do today?*

Three facts about the order exception workload make the gap predictable:

1. **The distribution is skewed.** A small number of exception types (missed pickup with same-carrier recovery available, address correction, weather delay with no customer commitment at risk) account for most volume. Rules handle these well because they were written for them.
2. **The long tail is where rules fail.** Unusual combinations, free-text carrier remarks, partial shipments, and multi-order customers fall through to the human queue. These are the cases where reading unstructured evidence matters.
3. **Correctness is defined by the system of record.** A remedy that *sounds* reasonable is not correct unless it complies with the effective policy, stays within authority, and keeps or validly replaces the commitment recorded in S1.

The diagnosis therefore needs slice-level evidence, not an aggregate.

### 2.2.2 Competing Causes

Several explanations could account for the difference between the demonstration and the shadow results. Each implies a different response, so each must be tested.

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| Selection bias in the demonstration | The twenty cases were unrepresentative: chosen, consciously or not, from types the agent handles well. | Compare the exception-type mix of the demonstration set with the production mix over the same period. | Case records in X2; exception-type classification from X1. |
| Information leakage in the demonstration | The prototype had information production will not have: resolved outcomes in its context, hand-curated policy excerpts, or mocked tools that always succeed. | Diff the prototype's context and tool configuration against the production harness. Rerun demonstration cases through the production harness. | Prototype configuration; F5 traces for the rerun. |
| Evaluation criterion mismatch | The demonstration was judged on plausibility by observers; shadow results are judged against verified outcomes. | Re-label the demonstration outcomes against S1 and policy. Measure agreement between observer judgment and verified correctness. | Labels from operations approvers; S1 order history. |
| Distribution shift by slice | The agent is genuinely better on some slices and worse on others. | Paired comparison, per exception type, of agent versus rules on identical cases. | Shadow run results joined to verified labels in F4. |
| Tool and data quality differences | Production tool calls time out, return stale data, or use region-specific semantics the prototype never saw ([Chapter 11](011-delayed-means-different-things.md)). | Error and timeout rates on tool spans in shadow, by slice; proportion of incorrect proposals that follow a tool error. | F5 traces (`execute_tool` spans); X9 gateway logs. |
| Insufficient budget or context | Production budgets (steps, tokens, time) truncate reasoning or context that the prototype had. | Rerun failing shadow cases with relaxed budgets in a sandbox; compare correctness. | X3 budget-exhaustion events; offline rerun. |

In most organizations more than one cause is present. The point of the table is to make sure the decision rests on **distribution shift by slice**, which is a property of the problem, and not on artifacts of how the demonstration was staged.

### 2.2.3 The Shape of the Evidence

```mermaid
flowchart TD
    START["Shadow results disagree<br/>with demonstration"] --> MIX{"Does the demo set's<br/>exception-type mix match<br/>production?"}
    MIX -- "no" --> SB["Selection bias present.<br/>Discard demo as evidence.<br/>Continue with replay set."]
    MIX -- "yes" --> LEAK
    SB --> LEAK{"Do demo cases rerun<br/>through the production<br/>harness reproduce demo results?"}
    LEAK -- "no" --> IL["Leakage or mocked tools.<br/>Fix prototype configuration<br/>before further comparison."]
    LEAK -- "yes" --> CRIT
    IL --> CRIT{"Do observer judgments<br/>agree with verified<br/>correctness?"}
    CRIT -- "no" --> CM["Criterion mismatch.<br/>Adopt S1-verified labels<br/>as the only criterion."]
    CRIT -- "yes" --> SLICE
    CM --> SLICE{"Paired comparison<br/>by exception type:<br/>agent vs rules"}
    SLICE --> TOOL{"Are agent errors<br/>concentrated after tool<br/>errors or budget exhaustion?"}
    TOOL -- "yes" --> FIXT["Fix tools, data, or budgets<br/>(Chapters 11, 26, 28).<br/>Re-run comparison."]
    TOOL -- "no" --> DEC["Decide per slice and per step<br/>(section 2.3)"]
    FIXT --> SLICE
```

**Figure 2.1 Diagnostic sequence.** Each branch removes one artifact so that the final comparison reflects the problem, not the way it was presented.

### 2.2.4 Step-Level, Not Only Case-Level

A case passes through several steps: classify the exception, gather evidence, select a remedy, compute any credit, draft the notification, and commit. The question "should the agent replace the workflow?" bundles these together. They differ in how well rules handle them and in what an error costs.

| Step | How well rules typically handle it | Cost of an error | Natural executor candidate |
| :--- | :--- | :--- | :--- |
| Classify exception type | Well for structured event codes; poorly for free-text carrier remarks | Moderate: wrong path | Rules for coded events; agent for free text |
| Gather evidence | Well: deterministic tool calls | Low if tools are reliable | Rules (deterministic code) |
| Select remedy | Well for common types; fails on the long tail | High: wrong commitment | Rules where covered; agent for the residual |
| Compute credit amount | Well: a policy table | High: money | Rules and F2 only; never the model |
| Draft customer notification | Templates are rigid; models draft well | Moderate: customer confusion | Model with rule validation (already Stage 0) |
| Commit to systems of record | Must be deterministic | Very high | Orchestrator and tool gateway only |

Two steps never move to the agent at any maturity stage: **computing amounts that policy defines** and **committing to systems of record**. The agent may propose; deterministic components compute, authorize, and commit ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.7).

---

## 2.3 Prescriptive Solution

### 2.3.1 Immediate Containment

Nothing in production needs to be contained. What needs to be contained is the decision. Leadership should:

1. **Withdraw the demonstration as evidence** for the replacement decision, and say so explicitly to the sponsoring executive so the discussion moves to production evidence.
2. **Keep the agent in shadow mode** on all exception types while the comparison runs. Shadow mode means the agent receives the same evidence as the workflow, produces a proposal and a decision record draft (K3), and the proposal is stored, never executed.
3. **Fix the evaluation criterion** before anyone looks at results: correctness is judged against the effective policy and the verified outcome in S1, by labelers who do not know which executor produced the proposal.

### 2.3.2 Durable Fix: Rules First, Agent for the Residual, Decided per Slice

The durable design is a **hybrid executor** inside the existing workflow, not a replacement of it.

- The orchestrator (X2) runs deterministic steps as today.
- At the **remedy selection** step, the workflow first asks the rule table. If a rule matches *and* that exception type is on the rules-retained list, the rule decides.
- If no rule matches, or the exception type is on the agent-enabled list, the agent proposes a remedy through the harness (X4).
- Every proposal, whatever its source, goes through the policy decision service (F2) and, where required, human approval (X10), and every commit goes through the tool gateway (X9).
- Exception types not yet qualified for either remain with the human queue.

```mermaid
flowchart TD
    C["X2: case at 'select remedy' step<br/>(evidence gathered)"] --> T{"F3 slice configuration:<br/>executor for this<br/>exception type?"}
    T -- "rules_retained" --> R{"Rule table match?"}
    R -- "yes" --> RP["Rule proposes remedy"]
    R -- "no" --> AGQ{"Agent qualified<br/>as residual executor?"}
    T -- "agent_enabled" --> AP["X3 runs X4 harness:<br/>agent proposes remedy<br/>with evidence references"]
    T -- "human_only" --> HQ["X10 human work queue"]
    AGQ -- "yes" --> AP
    AGQ -- "no" --> HQ
    T -- "shadow_only" --> SH["Rules or human decide.<br/>Agent proposes in shadow,<br/>result stored in F4"]
    RP --> POL["F2 policy decision"]
    AP --> VAL{"Schema valid,<br/>evidence resolvable,<br/>within budget?"}
    VAL -- "no" --> HQ
    VAL -- "yes" --> POL
    POL -- "allow" --> EX["X2 executes via X9<br/>(idempotent commits)"]
    POL -- "require_approval" --> APR["X10 approval"]
    POL -- "deny" --> HQ
    APR --> EX
    HQ --> EX
    EX --> CONF["Confirm in S1, reconcile S2 and S6"]
```

**Figure 2.2 The hybrid executor at the remedy selection step.** The configuration that assigns each exception type to an executor lives in F3, so it can change per tenant and per release without code changes.

**Mechanism.** The design works because it assigns each slice to the executor with the best measured result on that slice, and keeps every agent proposal inside the same policy, approval, and commit discipline as rule proposals. The agent changes *who proposes*, never *who authorizes* or *who commits*.

**Prerequisites.**

1. A **labeled replay set**: a sample of recent production cases, stratified by exception type, each with the evidence available at decision time and a verified correct remedy. Labels come from experienced approvers using the effective policy and S1 history, with a second labeler on a subset to measure agreement ([Chapter 40](040-cannot-tell-agent-better.md)).
2. A **Stage 0 baseline** per slice: rule correctness, human-queue rate, time to resolution, and cost per successful resolution ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.15).
3. A **production harness** (X4) that has the same tools, budgets, and context the production platform will provide. No hand-curated context, no mocked tools.
4. **Decision records** (K3) for both rule and agent proposals, so comparisons are paired on identical cases.
5. **Policy enforcement in F2** for every action an agent could propose ([Chapter 3](003-credit-nobody-authorized.md)). If authority limits exist only in prompts, the agent is not ready for any slice.

**Decision rule per slice.** For each exception type *s*, enable the agent as the executor only if all of the following hold on the replay set, then again in a live canary:

| Criterion | Requirement | Why |
| :--- | :--- | :--- |
| Correctness | Agent correct-resolution rate on *s* is not worse than the incumbent's (rules, or human queue for residual slices), established by a paired test at the agreed significance level, with at least the agreed minimum number of cases in the slice | Prevents replacing a good executor with a worse one on any slice |
| Severity | No agent error on *s* in the replay set falls in the highest severity class (unauthorized commitment, wrong customer, policy-prohibited remedy) | Some errors are disqualifying regardless of rate |
| Cost | Agent cost per successful resolution on *s*, including the review and remediation it induces, is at or below the incumbent's, or the leadership-approved premium | Correctness bought at any price is not a business decision |
| Latency | Agent time to proposal on *s* keeps P1 cases within the deadline budget | A correct remedy after the deadline is a failed resolution |
| Escalation behavior | When the agent is uncertain or exhausts a budget, it escalates rather than guesses (Chapters [26](026-agent-loops-forty-tool-calls.md), [46](046-confident-and-wrong.md)) | Makes residual risk visible |

**Trade-offs.**

- **Complexity.** Two executors per step means two things to evaluate, monitor, and maintain. This is the price of not degrading the slices rules already handle well.
- **Rule debt.** Keeping rules means keeping rule maintenance. Over time some rule-retained slices may be re-qualified for the agent; that is a later decision on later evidence.
- **Evaluation cost.** Labeled replay sets are expensive in expert time. That cost is unavoidable: without it there is no basis for the decision, only a demonstration.
- **Slower headline.** "We automated the long tail and kept rules where they work" is a less dramatic announcement than "we replaced the workflow with an agent." It is also the one that survives contact with the order management system.

**Residual risk.**

- Replay sets age. The exception-type mix and carrier behavior change, so slice qualifications must be re-run on a schedule and on any bundle change ([Chapter 20](020-prompt-edit-broke-forty.md)).
- Rare but severe errors may not appear in a replay set of practical size. A slice with zero observed severe errors in *n* cases still has an upper bound on the severe-error rate that can be uncomfortably high when *n* is small; section 2.5 shows how to compute it.
- The agent's correctness on residual slices is measured against a human queue, which has its own error rate. If human labels are noisy, the comparison is noisy ([Chapter 41](041-judge-agrees-with-itself.md)).

**Conditions that would change the recommendation.**

| Condition | Changed recommendation |
| :--- | :--- |
| The rules are already failing on high-volume slices (stale, unmaintained, or the business changed) | Re-qualify those slices too; the incumbent is weaker than assumed. |
| The human queue is the binding constraint during surges and the agent's residual-slice correctness is close to the human baseline | Consider enabling the agent with mandatory approval on those slices, converting a queue of full investigations into a queue of faster reviews ([Chapter 72](072-approval-queue-eight-hundred.md)). |
| The agent is better on every slice by a wide margin with no severe errors | Retain rules only as the degraded-mode fallback ([Chapter 80](080-every-model-provider-degraded.md)); do not delete them. |
| Labels cannot be produced at sufficient quality | Do not enable the agent on any slice. Fund labeling first ([Chapter 40](040-cannot-tell-agent-better.md)). |
| Regulation or contract requires an explainable rule for a class of decisions | Keep rules on that class regardless of comparative accuracy. |

### 2.3.3 The Decision Leadership Must Make

Leadership is not deciding "agent or no agent." It is deciding three things:

1. **The evidence standard.** Approve the slice-level decision rule above, including the minimum cases per slice, the significance level for the paired test, and the definition of disqualifying severe errors.
2. **The cost premium, if any.** Decide whether an agent that is more correct but more expensive on a slice may be enabled, and by how much it may exceed the incumbent's cost per successful resolution.
3. **The ownership of the slice map.** Assign the accountable owner of the order exception workflow to own the configuration that maps each exception type to an executor, with the platform team owning the mechanism.

---

## 2.4 Engineering Execution

### 2.4.1 Owners

| Work item | Owner | Contributors |
| :--- | :--- | :--- |
| Replay set construction and labeling | Workflow team (order exceptions) | Operations approvers as labelers; F4 platform engineers |
| Production harness (X4) for remedy proposal | Workflow team | Platform team for runtime (X3) and model routes (X6) |
| Shadow execution path in X2 | Platform team | Workflow team for workflow definition changes |
| Slice configuration in F3 | Platform team (mechanism); workflow team (content) | Risk and compliance review of the initial map |
| Comparison analysis and decision package | Workflow team | Platform team for cost attribution (F7) |
| Policy coverage in F2 for agent-proposable actions | Risk and compliance with workflow team | Platform team |

### 2.4.2 Work Sequence

```mermaid
gantt
    title Illustrative sequence for slice-level adoption (durations are placeholders)
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d
    section Evidence
    Stratified sample and labeling guide      :e1, 2026-01-05, 10d
    Expert labeling with double-labeled subset :e2, after e1, 15d
    Stage 0 baseline per slice                 :e3, 2026-01-05, 10d
    section Harness and shadow
    Production harness (no mocks)              :h1, 2026-01-05, 15d
    Shadow path in X2 and K3 drafts            :h2, after h1, 10d
    Replay run on labeled set                  :h3, after e2, 5d
    Live shadow on all slices                  :h4, after h2, 20d
    section Decision
    Slice comparison and decision package      :d1, after h3, 5d
    Leadership review of slice map             :milestone, d2, after d1, 0d
    section Rollout
    Canary on first qualified slices (one tenant) :r1, after d2, 10d
    Expand by tenant and priority              :r2, after r1, 15d
```

**Figure 2.3 Work sequence.** Durations are placeholders for planning, not estimates from any measured project. Live shadow continues during and after the decision so that the evidence keeps accumulating.

### 2.4.3 The Slice Configuration

The executor map is configuration in F3, versioned as part of the behavior bundle, and resolved by the orchestrator at the remedy selection step.

```yaml
# F3 behavior bundle fragment: executor selection for "select_remedy"
bundle: order-exception@2026.04.0
step: select_remedy
default_executor: human_only
slices:
  - exception_type: missed_pickup_same_carrier_recoverable
    executor: rules_retained
    shadow_agent: true            # keep measuring the agent here
  - exception_type: address_correction_structured
    executor: rules_retained
    shadow_agent: true
  - exception_type: carrier_free_text_remark
    executor: agent_enabled
    approval: required_for_all     # first enablement: every proposal reviewed
    qualified_by: evidence/slice-qual/carrier_free_text_remark/2026-03-28
  - exception_type: partial_shipment_multi_order
    executor: agent_enabled
    approval: policy_driven        # F2 decides
    qualified_by: evidence/slice-qual/partial_shipment_multi_order/2026-03-28
  - exception_type: customs_hold_international
    executor: shadow_only          # not yet qualified
rollout:
  tenants: [tenant-a]
  priorities: [P2, P3]             # P1 joins after canary review
kill_switch: executor_override=rules_or_human   # one switch reverts every slice
```

Three properties of this configuration matter operationally:

1. **Every enabled slice references its qualification evidence.** A reviewer can open the evidence package that justified the decision.
2. **A single kill switch** reverts every slice to rules or human without a deploy ([Chapter 76](076-hundreds-of-wrong-actions.md)).
3. **Shadow measurement continues on rule-retained slices,** so the organization learns when the agent catches up.

### 2.4.4 The Paired Comparison

The comparison must be **paired**: the same case evaluated under both executors. Paired comparison removes case difficulty as a source of variance. For a binary outcome (correct or not), McNemar's test uses only the discordant pairs, the cases where one executor was correct and the other was not.

The following code is a minimal, executable sketch of the slice-level analysis. It assumes a table of labeled replay results with one row per case. It computes per-slice correctness, a McNemar exact test on discordant pairs, an upper confidence bound on the severe-error rate when none were observed, and cost per successful resolution.

```python
"""Slice-level comparison of incumbent executor versus agent on a labeled replay set.

Input: CSV with columns
  case_id, exception_type, incumbent_correct (0/1), agent_correct (0/1),
  agent_severe_error (0/1), incumbent_cost, agent_cost
Costs are fully loaded per case (model, tools, compute, review, expected remediation).
"""
import csv
import sys
from collections import defaultdict
from math import comb


def mcnemar_exact_p(b: int, c: int) -> float:
    """Two-sided exact McNemar p-value from discordant counts.

    b = incumbent correct, agent wrong
    c = incumbent wrong, agent correct
    Under the null hypothesis, discordant pairs split 50/50 (binomial with p = 0.5).
    """
    n = b + c
    if n == 0:
        return 1.0
    k = min(b, c)
    tail = sum(comb(n, i) for i in range(k + 1)) / 2 ** n
    return min(1.0, 2 * tail)


def zero_event_upper_bound(n: int, confidence: float = 0.95) -> float:
    """Exact one-sided upper bound on an event rate when 0 events are seen in n trials.

    Solves (1 - p)^n = 1 - confidence for p.
    """
    if n == 0:
        return 1.0
    return 1 - (1 - confidence) ** (1 / n)


def analyze(path: str, min_cases: int = 200, alpha: float = 0.05) -> None:
    rows = defaultdict(list)
    with open(path, newline="") as f:
        for r in csv.DictReader(f):
            rows[r["exception_type"]].append(r)

    print(f"{'slice':40} {'n':>5} {'inc_acc':>8} {'agt_acc':>8} {'b':>4} {'c':>4} "
          f"{'p':>7} {'sev':>4} {'sev_ub95':>9} {'inc_cpsr':>9} {'agt_cpsr':>9}  verdict")
    for slice_name, rs in sorted(rows.items()):
        n = len(rs)
        inc_ok = sum(int(r["incumbent_correct"]) for r in rs)
        agt_ok = sum(int(r["agent_correct"]) for r in rs)
        b = sum(1 for r in rs if r["incumbent_correct"] == "1" and r["agent_correct"] == "0")
        c = sum(1 for r in rs if r["incumbent_correct"] == "0" and r["agent_correct"] == "1")
        p = mcnemar_exact_p(b, c)
        severe = sum(int(r["agent_severe_error"]) for r in rs)
        sev_ub = zero_event_upper_bound(n) if severe == 0 else float("nan")
        inc_cpsr = sum(float(r["incumbent_cost"]) for r in rs) / max(inc_ok, 1)
        agt_cpsr = sum(float(r["agent_cost"]) for r in rs) / max(agt_ok, 1)

        if n < min_cases:
            verdict = "INSUFFICIENT DATA"
        elif severe > 0:
            verdict = "DISQUALIFIED (severe)"
        elif b > c and p < alpha:
            verdict = "AGENT WORSE"
        elif agt_cpsr > inc_cpsr:
            verdict = "NOT WORSE, COSTLIER (needs premium approval)"
        else:
            verdict = "QUALIFIES FOR CANARY"

        print(f"{slice_name:40} {n:5d} {inc_ok/n:8.3f} {agt_ok/n:8.3f} {b:4d} {c:4d} "
              f"{p:7.4f} {severe:4d} {sev_ub:9.4f} {inc_cpsr:9.2f} {agt_cpsr:9.2f}  {verdict}")


if __name__ == "__main__":
    analyze(sys.argv[1])
```

Two cautions about this sketch:

- **"Not significantly worse" is not "as good as."** A McNemar test that fails to find a difference may simply lack power. The decision rule in section 2.3.2 therefore also requires a minimum number of cases per slice. Teams that want to claim equivalence should pre-register a non-inferiority margin and test against it; the decision rule should state which approach is used.
- **Many slices means many tests.** Testing twenty slices at a 5% significance level will produce false positives by chance. Either correct for multiple comparisons or treat replay results as a screen and require the live canary to confirm.

### 2.4.5 Rollout Controls

| Control | Setting for first enablement | Purpose |
| :--- | :--- | :--- |
| Tenants | One tenant, chosen by volume and willingness | Limits blast radius |
| Priorities | P2 and P3 first; P1 after review | Protects the tightest deadlines |
| Approval | All agent proposals reviewed on newly enabled slices for an agreed period | Converts errors into review catches while live evidence accumulates |
| Shadow continuation | Shadow on all other slices | Keeps evidence flowing |
| Kill switch | One configuration change reverts to rules or human | Instant rollback without deploy |
| Monitoring | Per-slice correctness from sampled review, approval override rate, time to proposal, cost per successful resolution | Detects a slice that regresses |

The **approval override rate** is especially informative in the first weeks: the share of agent proposals that approvers modify or reject. A rising override rate on a slice is an early signal of a problem the replay set did not contain. It is also a measure of whether approvers are reviewing at all ([Chapter 44](044-reviewers-approve-without-reading.md)).

### 2.4.6 Recovery Steps

If a slice regresses after enablement:

1. Flip that slice's executor back to `rules_retained` or `human_only` in F3. This is a configuration change that takes effect for new cases at the next step boundary. In-flight proposals awaiting approval remain in X10 and are reviewed normally.
2. Query F6 for agent-proposed decisions on that slice since enablement. Join to S1 to identify committed remedies that were incorrect.
3. Hand the list to the remediation procedure ([Chapter 77](077-undo-yesterdays-decisions.md)).
4. Add the failing cases to the replay set with verified labels ([Chapter 91](091-postmortem-blamed-the-model.md)), so the next qualification includes them.

---

## 2.5 Verification

### 2.5.1 Reproducible Test

The qualification test for each slice is reproducible because it is defined by data and configuration under version control:

1. **Inputs:** the labeled replay set (identified by version), the behavior bundle under test (identified by version), and the Stage 0 rule set version.
2. **Procedure:** run every replay case through both executors in an isolated environment where tools are replaced by recorded responses from the original case (so that the evidence is identical and nothing commits), record K3 decision drafts for both, and score against labels.
3. **Outputs:** the per-slice table produced by the analysis in section 2.4.4, stored as an evidence package referenced by the slice configuration.

### 2.5.2 Acceptance Criteria

A slice is accepted for canary when it meets the decision rule in section 2.3.2. Acceptance for full rollout additionally requires:

| Criterion | Measurement | Threshold (set by leadership) |
| :--- | :--- | :--- |
| Live correctness | Sampled review of canary decisions on the slice, verified against S1 | Not worse than incumbent at the agreed confidence |
| Zero severe errors | All canary decisions on the slice, from F6 joined to S1 | Zero |
| Approval override rate | Overrides ÷ agent proposals on the slice | Stable or falling, below agreed level |
| Deadline attainment | Percentage of arrivals on the slice resolved correctly within deadline, by tenant and priority | At or above Stage 0 baseline |
| Cost per successful resolution | F7 attribution for the slice, including review and remediation | At or below incumbent, or within approved premium |

### 2.5.3 Interpreting "Zero Severe Errors"

Zero observed severe errors does not mean a zero rate. With *n* cases and no severe errors, the exact one-sided 95% upper bound on the severe-error rate is 1 − 0.05^(1/n), which is close to 3/*n* for large *n* (the familiar "rule of three"). This is a calculated property of the binomial distribution, not an empirical claim.

| Cases on the slice with zero severe errors | 95% upper bound on severe-error rate (calculated) |
| :--- | :--- |
| 100 | about 3.0% |
| 300 | about 1.0% |
| 1,000 | about 0.3% |
| 3,000 | about 0.1% |

Leadership should compare this bound with the tolerable severe-error rate for the slice. If the tolerable rate is lower than the bound achievable with a practical replay set, the slice should stay with mandatory approval, accumulating live evidence under human review, until the bound falls far enough.

### 2.5.4 Sign-Off Evidence

The decision package for each slice contains:

1. The replay set version, its stratification, and the labeler agreement statistic on the double-labeled subset.
2. The per-slice comparison table and the analysis code version.
3. A list of every discordant case where the agent was wrong, with the labeler's explanation.
4. The bundle version and the F2 policy version in force during the test.
5. Canary results from F6 joined to S1, with override rate and deadline attainment by tenant and priority.
6. Signatures: accountable workflow owner (business correctness), head of platform engineering (operational readiness), and risk and compliance for any slice involving credits or refunds.

### 2.5.5 Post-Release Monitoring

| Signal | Source | Alert condition |
| :--- | :--- | :--- |
| Per-slice sampled correctness | F4 online sampling ([Chapter 44](044-reviewers-approve-without-reading.md)) | Falls below the qualification level at the agreed confidence |
| Severe error | F6 joined to S1, plus complaint and reopen signals ([Chapter 48](048-complaints-metrics-fine.md)) | Any occurrence: page workflow owner, consider kill switch |
| Approval override rate per slice | X10 | Rises above agreed level for a sustained period |
| Slice volume drift | X1 classification counts | Exception-type mix shifts beyond agreed bounds, triggering re-qualification |
| Shadow catch-up on rule-retained slices | F4 shadow results | Agent qualifies on a rule-retained slice: schedule a decision review |

Verification is complete only when the outcome check scheduled at the end of each case ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.1, Stage 8) confirms in S2 proof-of-delivery data and S1 that the commitment was kept or validly remedied.

---

## 2.6 Leadership Directive

> **Directive: decide agent adoption per exception type, on production evidence, without giving up what rules do well.**
>
> **Owner:** Accountable owner of the order exception workflow, with the head of platform engineering.
>
> **Deliver:**
> 1. A labeled, stratified replay set with labeler agreement measured.
> 2. A slice-level comparison of the agent against the Stage 0 incumbent, using paired tests and fully loaded cost per successful resolution.
> 3. A proposed executor map (rules retained, agent enabled with approval, agent enabled with policy-driven approval, human only, shadow only), as F3 configuration with a single kill switch.
>
> **Evidence to bring to review:** the per-slice table, every case where the agent was wrong with its explanation, the severe-error upper bounds, and the cost comparison.
>
> **Escalate immediately if:** any agent proposal in shadow or replay would have committed an action outside authority (this means F2 coverage is incomplete, [Chapter 3](003-credit-nobody-authorized.md)); labels cannot be produced at agreed quality; or anyone proposes enabling a slice on demonstration evidence alone.
