# Chapter 100. Token Spend Grew Faster Than Volume

> **Context in brief.** [Chapter 98](098-cost-of-one-resolution.md) attributed cost to cases; [Chapter 99](099-cheaper-model-increased-total-cost.md) used that to choose models. This chapter looks at a slower problem: tokens per case creeping upward month after month in the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), with no single change to blame. Each fix adds a line to the prompt, each tool returns a little more, retrieval fetches a few more passages, and conversation history accumulates across steps. This chapter sets efficiency targets for context size, caching and step counts in the **X4 Agent Harness** and **X6 Model Gateway and Router**, tracked by **F7 Cost Metering and Attribution**, and requires that tokens per successful resolution return to target without quality loss.

---

## 100.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

Over twelve months, case volume grew by 30% and model spend by about 200%. Per-token prices had not changed. Tokens per case had more than doubled. Investigation found no single cause: the system prompt had grown by 75% through a year of incident fixes; tool definitions had grown as tools were added; retrieval had been raised from five passages to ten to fix a missed-clause incident ([Chapter 12](012-right-document-wrong-paragraph.md)); every step now carried the full history of prior steps; and average steps per case had risen from seven to nine. Each change had been reviewed for quality, none for tokens. Rate limits ([Chapter 65](065-token-rate-limit-twenty-percent.md)) were being reached at volumes the original capacity plan had called safe.

| Item | Detail |
| :--- | :--- |
| Symptom | Tokens per case trend upward; spend grows faster than volume. |
| Expected behavior | Efficiency targets for context size, caching and steps; every release reports its token effect; tokens per successful resolution are held to target without quality loss. |
| Observed behavior | Quality-only release review; uncapped history; growing prompts; no caching of stable prefixes. |
| Business exposure | Spend growth; capacity limits reached early; latency growth. |
| Urgency | Medium; compounds steadily. |
| Accountable decision-maker | Head of AI platform engineering, with workflow owners. |
| Recommended first action | Decompose tokens per case into its parts and set a target per part. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | F7; X4 Agent Harness; X6 Model Gateway and Router; X7 Retrieval. |

---

## 100.2 Diagnosis

### 100.2.1 Decomposing Tokens per Case

Input tokens per case equal the sum, over steps, of the context sent at each step, multiplied by the retry factor. Each step's context has parts with different owners and growth patterns.

| Part | Grows when | Owner |
| :--- | :--- | :--- |
| System prompt and instructions | Fixes add instructions | Workflow team |
| Tool definitions | Tools are added or descriptions lengthened | Tool owners |
| Retrieved passages | Top-k raised; passages longer | Retrieval team |
| Case data and tool results | Tools return more fields | Tool owners |
| History of prior steps | Every step carries all previous steps | Harness team |
| Steps per case | Loops, extra verification calls ([Chapter 26](026-agent-loops-forty-tool-calls.md)) | Workflow and harness teams |

### 100.2.2 The Drift, Quantified

*Calculated expectation, illustrative. Baseline parts are extra assumptions chosen to match assumption A6 (about 6,000 input tokens per call) and A5 (7 calls × 1.1 retry factor): system prompt 2,000, tool definitions 1,000, retrieval 1,500, case data 1,000, history growing by 167 tokens per step. The twelve-month values are extra assumptions matching the incident. The cache factor (cached prefix tokens costing 0.1 of normal input) is a symbolic assumption; actual caching rules and prices are provider-specific. Code in 100.4.3.*

| Scenario | Steps | System + tools | Retrieval | History per step | Raw input tokens per case | Cost-equivalent input tokens |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Baseline | 7 | 3,000 | 1,500 | 167 | 46,208 | 46,208 |
| After 12 months | 9 | 5,100 | 3,000 | 400 | 105,930 | 105,930 |
| Fix: cache stable prefix only | 9 | 5,100 (cached) | 3,000 | 400 | 105,930 | 60,489 |
| Fix: all measures | 7 | 5,100 (cached) | 1,500 | 400, capped at 800 | 63,360 | 28,017 |

Tokens per case rose about 2.3 times, matching the incident's spend growth with 30% more volume (1.3 × 2.3 ≈ 3.0). No individual change was large; history and steps multiplied the others, because every extra step re-sends everything.

### 100.2.3 Why History Dominates Long Cases

When every step carries all prior steps, total history tokens grow with the square of the number of steps: step i carries i × (history per step). Nine steps at 400 tokens per step add 400 × (0 + 1 + … + 8) = 14,400 history tokens per case before retries; at seven steps and 167 tokens it was about 3,500. Capping history (summarizing older steps) turns quadratic growth into linear growth.

### 100.2.4 Why Each Change Looked Harmless

*Calculated expectation, illustrative, using the code in 100.4.3: each change applied alone to the baseline.*

| Change, applied alone | Raw input tokens per case | Increase over baseline |
| :--- | :--- | :--- |
| System prompt 2,000 → 3,500 | 57,758 | +25% |
| Tool definitions 1,000 → 1,600 | 50,828 | +10% |
| Retrieval 1,500 → 3,000 | 57,758 | +25% |
| History per step 167 → 400 | 51,590 | +12% |
| Steps 7 → 9 | 61,063 | +32% |
| **All together** | **105,930** | **+129%** |

Each change, reviewed on its own, added between 10% and 32%, and each came with a quality reason. Together they more than doubled tokens per case, because the effects multiply: more steps re-send a larger prompt, longer retrieval and more history. A release review that sees only its own change's increment will approve every one of them. The target per workflow, and the cumulative trend, are what make the total visible.

### 100.2.5 Efficiency Must Not Cost Quality

Every token reduction is a change to what the model sees. [Chapter 15](015-context-window-full.md) showed a critical fact truncated from an oversized context; [Chapter 12](012-right-document-wrong-paragraph.md) raised retrieval depth for a reason. Efficiency work therefore runs through the same evaluation gate as any behavior change, and the target is tokens per **successful** resolution: a reduction that lowers correctness raises the metric.

### 100.2.6 Competing Explanations for Rising Tokens per Case

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Prompt growth** | Instructions accumulate | System prompt size by bundle version | F3 manifests |
| **History accumulation** | Full history per step | Tokens per step rising with step index | F5 spans |
| **Retrieval depth** | More passages | Retrieved tokens per call | X7 |
| **More steps** | Loops or added calls | Calls per case | F5 |
| **Case mix** | Harder cases | Tokens by case type | F7 |
| **Retries** | Retry factor rose | Retry share ([Chapter 67](067-retries-doubled-carrier-load.md)) | X6 |

### 100.2.7 Evidence Query

```sql
-- Monthly decomposition of input tokens per case
SELECT date_trunc('month', s.ts) AS month,
       count(DISTINCT s.case_id) AS cases,
       sum(s.input_tokens)::float / count(DISTINCT s.case_id) AS input_per_case,
       count(*)::float / count(DISTINCT s.case_id) AS calls_per_case,
       avg(s.tokens_system + s.tokens_tools) AS prefix_per_call,
       avg(s.tokens_retrieval) AS retrieval_per_call,
       avg(s.tokens_history) AS history_per_call,
       avg(s.cached_tokens::float / nullif(s.input_tokens, 0)) AS cached_share
FROM f5_inference_spans s
WHERE s.workflow = :wf AND s.ts > now() - interval '12 months'
GROUP BY 1
ORDER BY 1;
```

The query relies on the harness recording the size of each context part on the span, as a platform extension of the K6 contract ([Chapter 85](085-cannot-reconstruct-what-agent-did.md)).

---

## 100.3 Prescriptive Solution

### 100.3.1 Immediate Containment

1. Enable caching of the stable prefix (system prompt and tool definitions) where the provider supports it.
2. Cap history per step with summarization of older steps; evaluate before release.
3. Report tokens per successful resolution per workflow, monthly.

### 100.3.2 Durable Fix: Targets per Part, Reported per Release

**1. Tokens per successful resolution has a target per workflow**, set from the evaluated design, not from the current state.

**2. Targets per part.**

| Part | Example target | Mechanism |
| :--- | :--- | :--- |
| Stable prefix | Cached share at least 80% of prefix tokens | Prefix ordering; cache-friendly prompt layout |
| System prompt | Size budget; fixes replace, not append | Prompt review consolidates instructions |
| Retrieval | Top-k with reranking; passage budget | [Chapter 12](012-right-document-wrong-paragraph.md) evaluation decides depth |
| History | Cap with summarization of older steps | Harness history policy |
| Steps | Step budget per case type ([Chapter 26](026-agent-loops-forty-tool-calls.md)) | Harness limit and alert |
| Tool results | Field selection per tool | Tool contracts return what the agent uses |

**3. Every release reports its token effect.** The evaluation gate ([Chapter 49](049-approve-agent-for-release.md)) records tokens per successful resolution before and after, and the release review sees it alongside correctness and latency ([Chapter 86](086-latency-doubled-which-step.md)).

**4. Efficiency changes are behavior changes.** They pass the evaluation gate, and their holdback ([Chapter 92](092-canary-healthy-outcomes-days-later.md)) checks delayed outcomes.

**5. Budgets connect to capacity.** The capacity plan ([Chapter 61](061-will-platform-survive-surge.md)) uses tokens per case; when tokens per case rise, the plan's sustainable rate falls, and the efficiency target protects it.

```mermaid
flowchart LR
    subgraph CTX["Context per step"]
        P["Stable prefix<br/>system, tools<br/>(cached)"]
        R["Retrieval<br/>top-k budget"]
        D["Case data<br/>field selection"]
        H["History<br/>capped, summarized"]
    end
    CTX --> S["x steps<br/>(step budget)"]
    S --> T["x retry factor"]
    T --> TPC["Tokens per case"]
    TPC --> TPS["Tokens per successful resolution<br/>vs target"]
    Q["Correctness (Ch 82)"] --> TPS
```

**Figure 100.1 The parts of tokens per case and their controls.**

### 100.3.3 Effect on Capacity

*Calculated expectation, illustrative, using the A7 input limit of 5 million tokens per minute, and counting raw tokens.* At 46,208 raw input tokens per case, the limit sustains about 108 cases per minute ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.11). At 105,930 it sustains about 47. At 63,360 it sustains about 79. Whether cached tokens count fully against provider rate limits is provider-specific ([Chapter 65](065-token-rate-limit-twenty-percent.md) discussed one provider's rules); the capacity plan must use the provider's rule, not the cost-equivalent figure.

### 100.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| History cap | Some context from early steps lost | Summaries keep facts; evaluation checks |
| Lower retrieval depth | Possible missed clauses | Reranking; depth chosen by evaluation |
| Step budgets | Some hard cases escalate | Budgets by case type |
| Prompt consolidation | Review effort | Periodic, not per fix |

### 100.3.5 Residual Risk

- Summarization can drop a critical fact; critical facts are pinned outside the summarized history ([Chapter 15](015-context-window-full.md)).
- Caching depends on stable prefix layout; a minor prompt edit early in the prefix can invalidate caching.
- Provider changes to caching or tokenization alter the figures without any change on the platform side.

### 100.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Committed capacity with spare headroom | Cost pressure lower; capacity and latency still benefit. |
| Very short cases (one or two steps) | History irrelevant; focus on prefix and retrieval. |
| Provider without prefix caching | Prefix size budget matters more. |

### 100.3.7 The Decision Leadership Must Make

1. **Set tokens per successful resolution targets** per workflow.
2. **Require token effect in every release review**, alongside correctness.
3. **Fund the efficiency measures** (caching layout, history policy, retrieval tuning) as engineering work with capacity and cost returns.

---

## 100.4 Engineering Execution

### 100.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Context part sizes on spans | Harness team |
| 2 | Prefix caching and layout | Harness team; gateway team |
| 3 | History cap with summarization and pinned facts | Harness team |
| 4 | Retrieval depth by evaluation | Retrieval team |
| 5 | Step budgets per case type | Workflow teams |
| 6 | Token effect in release gate | Evaluation team; release team |

### 100.4.2 Efficiency Policy

```yaml
token_efficiency:
  workflow: carrier_delay_exceptions
  target_tokens_per_successful_resolution: 30000   # cost-equivalent input, illustrative
  context:
    prefix: {cache: true, order: [system, tools], max_tokens: 5500}
    retrieval: {top_k: 5, rerank: true, max_tokens: 1500}
    case_data: {field_selection: per_tool_contract}
    history: {cap_tokens: 800, summarize_older: true, pinned_facts: chapter_15_classes}
  steps:
    budget_by_case_type: {easy_single_parcel: 5, multi_parcel: 8, policy_exception: 9}
    on_exceed: escalate
  release_gate:
    report: [tokens_per_successful_resolution, cached_share, steps_per_case]
    block_if_increase_above: 0.10
    unless: approved_with_reason
```

### 100.4.3 Token Model Code

```python
"""Input tokens per case: drift and fixes (illustrative assumptions)."""

RETRY = 1.1                      # assumption A5 retry factor


def tokens_per_case(steps, system, tools, retrieval, case_data, history_per_step,
                    cached_prefix=False, cache_factor=0.1, history_cap=None):
    billed, raw = 0.0, 0.0
    for i in range(steps):
        history = history_per_step * i
        if history_cap is not None:
            history = min(history, history_cap)
        prefix = system + tools
        rest = retrieval + case_data + history
        raw += prefix + rest
        billed += (prefix * cache_factor if cached_prefix else prefix) + rest
    return raw * RETRY, billed * RETRY


SCEN = {
    "Baseline (A6)":       dict(steps=7, system=2000, tools=1000, retrieval=1500, case_data=1000, history_per_step=167),
    "After 12 months":     dict(steps=9, system=3500, tools=1600, retrieval=3000, case_data=1000, history_per_step=400),
    "Fixed: cache prefix": dict(steps=9, system=3500, tools=1600, retrieval=3000, case_data=1000, history_per_step=400,
                                cached_prefix=True),
    "Fixed: all measures": dict(steps=7, system=3500, tools=1600, retrieval=1500, case_data=1000, history_per_step=400,
                                cached_prefix=True, history_cap=800),
}
for name, kw in SCEN.items():
    raw, billed = tokens_per_case(**kw)
    print(f"{name:20s} raw input tokens {raw:8.0f}  billed-equivalent {billed:8.0f}")
```

### 100.4.4 Release Review With Token Effect

```mermaid
sequenceDiagram
    autonumber
    participant WT as Workflow team
    participant G as Evaluation gate
    participant F7 as F7 Cost
    participant REV as Release review
    WT->>G: bundle v16 adds instruction and tool
    G->>G: correctness and tokens per successful resolution
    G->>F7: price token change
    G->>REV: correctness +0.4 pt, tokens +14%
    REV->>WT: approve only with prompt consolidation, or reason recorded
```

**Figure 100.2 A release blocked by its token effect until consolidated.**

### 100.4.5 Runbook: Tokens per Case Above Target

1. Decompose by part and step using the evidence query.
2. Identify the parts that grew; map to releases (F3).
3. Apply the matching control (cache, cap, depth, field selection, step budget).
4. Evaluate; release through the gate with holdback.
5. Confirm tokens per successful resolution return to target and correctness holds.

---

## 100.5 Verification

### 100.5.1 Reproducible Test

1. Run the evaluation set on the current bundle and on the bundle with efficiency measures, paired.
2. Measure tokens per successful resolution, correctness and critical-fact presence ([Chapter 15](015-context-window-full.md)).
3. Confirm the release gate blocks a test release that raises tokens by more than the threshold without reason.

### 100.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Tokens per successful resolution | At or below target |
| Correctness | No significant loss (paired test, [Chapter 96](096-platform-upgrade-every-team-retests.md)) |
| Critical facts present | 100% of engineered cases |
| Token effect reported | Every release |

### 100.5.3 Sign-Off Evidence

- Paired evaluation report.
- Token decomposition before and after.
- Release gate records.

### 100.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Tokens per successful resolution | Above target for a week |
| Cached share of prefix | Below 80% |
| Steps per case | Above budget for a case type |
| System prompt size | Above budget |

### 100.5.5 What the Test Does Not Prove

The evaluation shows that the efficient bundle is as correct on the evaluation set. Cases at the edge of the context budget may be underrepresented; the engineered oversized cases of [Chapter 15](015-context-window-full.md) are the check. Provider changes to tokenization or caching can move the numbers independently of the platform, so the decomposition is monitored, not computed once.

---

## 100.6 Leadership Directive

> **Directive: tokens per successful resolution have a target, every release reports its effect on it, and efficiency is achieved without quality loss.**
>
> **Owner:** Head of AI platform engineering, with workflow owners.
>
> **Deliver:** prefix caching, history cap and monthly reporting now; per-part targets, step budgets and the release gate within one quarter.
>
> **Evidence to bring to review:** tokens per successful resolution by workflow, decomposition trends, release gate results.
>
> **Escalate immediately if:** tokens per case grow faster than volume for two months; a release raises tokens by more than the threshold without reason; or efficiency work reduces correctness.
