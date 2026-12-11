# Chapter 11. "Delayed" Means Different Things in Different Regions

> **Context in brief.** The Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)) reads order and shipment facts from systems of record through domain tool adapters behind the **X9 Tool Gateway**. In a multi-region business, the "same" system of record is often several deployments with local configuration. This chapter addresses agents producing different remedies for equivalent cases because the facts they read carry different meanings by region. It changes the **X9** adapters (canonical semantics), the **K2 Tool Contract** (output vocabulary), **X7** context assembly, and evaluation slicing in **F4**.

---

## 11.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

An analysis of remedies by region showed that, for shipments with an identical status code of `DELAYED` in the order management system (S1), agents in one region proposed rebooking in most cases while agents in another region proposed rebooking rarely. Investigation found that the two regional deployments of S1 used the code differently. In one, `DELAYED` was set automatically from any late carrier scan. In the other, it was set by a warehouse supervisor only after confirming the customer commitment would be missed; the automatic case was represented by `LATE_SCAN`, a code the first region did not have. The agent, reading `DELAYED` in both, treated them as the same fact.

| Item | Detail |
| :--- | :--- |
| Symptom | Equivalent cases receive different remedies by region because identical field values have different meanings. |
| Expected behavior | The agent receives facts with one meaning across regions; equivalent cases receive equivalent remedies under the applicable policy. |
| Observed behavior | Adapters pass through regional codes unchanged; the agent infers meaning from code names. |
| Business exposure | Over-remediation in one region (unnecessary rebookings and credits), under-remediation in another (missed commitments); inconsistent treatment of customers that may also raise fairness concerns ([Chapter 45](045-segments-get-worse-remedies.md)). |
| Urgency | Medium; high if the divergence affects financial remedies at volume. |
| Accountable decision-maker | Owner of the order exception workflow, with the owners of the regional S1 deployments. |
| Recommended first action | Inventory every field the agent relies on, by region, with its documented meaning, and route cases with ambiguous codes to human review until a canonical mapping exists. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X9 Tool Gateway (domain adapters); K2 Tool Contract; X7 Context and Retrieval Service; F4 Evaluation Service (regional slices); S1 Order management system. |

---

## 11.2 Diagnosis

### 11.2.1 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **Same code, different meaning** | Regional configurations assign different business meanings to the same value. | Regional documentation or configuration of status transitions; the events that set the status in each region. | S1 configuration per region; S1 owners. |
| **Different codes, same meaning** | Regions use different values for the same state; the agent treats an unfamiliar value as something else. | Distinct value sets per region; values present in one region only. | Distinct-value profiling of adapter outputs by region. |
| **Policy genuinely differs** | Regional policy legitimately produces different remedies. | Effective policy versions differ by region and explain the remedy difference. | Policy versions in K3 evidence ([Chapter 10](010-policy-retired-last-quarter.md)). |
| **Population differs** | Regions have different case mixes, so different remedy rates are expected. | Remedy rates differ even after matching on canonical case attributes. | Matched comparison in F4. |
| **Model inference from names** | The model interprets codes from their labels instead of from definitions supplied in context. | Context lacks definitions; outputs reference code names. | Context snapshots; harness content. |

The third and fourth causes are not defects. A diagnosis that does not rule them out will "fix" legitimate differences.

### 11.2.2 Profiling the Semantics

```sql
-- Distinct values of a field by region, with frequency and the events that set them
SELECT region, field_value, count(*) AS n,
       array_agg(DISTINCT set_by_event ORDER BY set_by_event) AS set_by_events
FROM x9_adapter_outputs
WHERE tool = 'order.get_shipment_status' AND field_name = 'status'
  AND observed_at >= :since
GROUP BY region, field_value
ORDER BY region, n DESC;
```

The output, reviewed with each region's S1 owner, becomes the input to the canonical mapping. A value whose meaning nobody can state is a finding in itself.

### 11.2.3 Separating Semantics From Policy and Population

The analysis that started this incident compared remedy rates by region. Raw rate differences are weak evidence, because regions differ in policy and case mix. The diagnosis needs a comparison that holds those constant.

```mermaid
sequenceDiagram
    autonumber
    participant AN as Analyst (workflow team)
    participant F6 as F6 Decision records
    participant X9 as X9 adapter outputs
    participant S1o as Regional S1 owners
    participant F4 as F4 Evaluation

    AN->>F6: remedy rates by region and raw status value
    F6-->>AN: divergence for raw value DELAYED
    AN->>X9: distinct values, frequencies, setting events by region
    X9-->>AN: value profiles (section 11.2.2)
    AN->>S1o: what business event sets each value?
    S1o-->>AN: definitions (including "unknown" for some values)
    AN->>F4: build matched pairs on canonical attributes and policy version
    F4-->>AN: remedy agreement on matched pairs
    Note over AN,F4: Disagreement on matched pairs with same policy is a semantic defect. Agreement means the raw-rate gap was population or policy.
```

**Figure 11.2 Diagnostic sequence.** The decisive evidence is remedy agreement on matched pairs, not raw remedy rates.

A **matched pair** is two cases from different regions that share the same canonical exception state (as determined by experts reading the underlying records, not by the codes), the same product category, the same priority, and the same effective policy version. If agents propose different remedies for matched pairs, something other than policy and population is responsible.

```sql
-- Candidate matched pairs: same expert-labeled state, category, priority, and policy version
SELECT a.case_id AS case_a, b.case_id AS case_b,
       a.region AS region_a, b.region AS region_b,
       a.remedy_type AS remedy_a, b.remedy_type AS remedy_b
FROM labeled_cases a
JOIN labeled_cases b
  ON a.expert_state = b.expert_state
 AND a.product_category = b.product_category
 AND a.priority = b.priority
 AND a.policy_version = b.policy_version
 AND a.region < b.region
WHERE a.labeled_at >= :since AND b.labeled_at >= :since;
```

Expert labeling of the underlying state is the expensive part. A sample of a few hundred cases per region, stratified by raw status value, is usually enough to show whether divergence is systematic; [Chapter 45](045-segments-get-worse-remedies.md) discusses the sample sizes needed to bound disparity with confidence.


---

## 11.3 Prescriptive Solution

### 11.3.1 Immediate Containment

Route cases to human review when an agent-relied field carries a value whose cross-region meaning is unconfirmed. This reduces automation temporarily; it prevents further divergent remedies while the mapping is built.

### 11.3.2 Durable Fix: Canonical Semantics at the Adapter Boundary

**1. A canonical vocabulary for agent-relied facts.** For each fact the agent uses ([Chapter 7](007-memory-disagrees-with-order-system.md), Table 7.1), define canonical values with business definitions, owned by the workflow team and agreed with system-of-record owners.

**Table 11.1 Canonical shipment exception states (illustrative)**

| Canonical value | Definition | Example regional sources |
| :--- | :--- | :--- |
| `late_scan_unconfirmed` | A carrier scan is later than planned; impact on the customer commitment not yet assessed | Region 1 `DELAYED` (automatic); region 2 `LATE_SCAN` |
| `commitment_at_risk_confirmed` | Impact on the customer commitment confirmed by a person or rule | Region 2 `DELAYED` (supervisor-set); region 1 `DELAYED` + flag `IMPACT=Y` |
| `pickup_missed` | Scheduled collection did not occur | Region 1 `NO_PICKUP`; region 2 `PU_FAIL` |
| `held_by_carrier` | Carrier is holding the shipment | Both regions `HOLD` with reason code in a carrier set |

**2. Mapping in the adapter, not in the model.** Each domain adapter in X9 maps regional values to canonical values using a versioned mapping table, and returns both: the canonical value for the agent and the raw value with its source for audit. The harness context contains canonical values with their definitions; raw values are not shown to the model unless a definition is also shown.

**3. Unmapped values fail closed.** An adapter that receives a value not present in the mapping returns `unmapped` with the raw value, and the case escalates. It never passes through an unmapped value as if it were understood.

**4. Data contracts with system-of-record owners.** The mapping is backed by contract tests that run against each region's S1 test environment: for each canonical state, the test drives S1 into the corresponding regional state and asserts the adapter's output. A configuration change in a regional S1 that alters meanings must fail these tests before it reaches production. This requires S1 owners to run the tests in their change process, which is an organizational agreement as much as a technical one.

**5. Evaluation by region on canonical attributes.** F4 evaluation sets are stratified by region, and comparisons match cases on canonical attributes, so legitimate regional policy differences are separated from semantic defects.

```mermaid
flowchart LR
    subgraph R1["Region 1 S1"]
        A1["DELAYED (automatic)"]
        A2["DELAYED + IMPACT=Y"]
        A3["NO_PICKUP"]
    end
    subgraph R2["Region 2 S1"]
        B1["LATE_SCAN"]
        B2["DELAYED (supervisor)"]
        B3["PU_FAIL"]
        B4["XFER (undocumented)"]
    end
    subgraph X9["X9 adapter with mapping v7"]
        M["Map regional value<br/>to canonical value"]
        U["Unmapped: escalate"]
    end
    subgraph CAN["Canonical facts to agent"]
        C1["late_scan_unconfirmed"]
        C2["commitment_at_risk_confirmed"]
        C3["pickup_missed"]
    end
    A1 --> M
    A2 --> M
    A3 --> M
    B1 --> M
    B2 --> M
    B3 --> M
    B4 --> U
    M --> C1
    M --> C2
    M --> C3
```

**Figure 11.1 Canonical mapping at the adapter boundary.** An undocumented value fails closed rather than reaching the agent.

### 11.3.3 Trade-offs and Residual Risk

| Trade-off or risk | Consequence |
| :--- | :--- |
| Mapping maintenance | Every regional configuration change may require a mapping update; contract tests make this visible rather than silent |
| Loss of nuance | Canonical values may flatten distinctions a region cares about; add canonical values rather than overloading existing ones |
| Organizational dependency | Contract tests only protect if S1 owners run them; without that agreement, the mapping drifts and the unmapped-value alarm is the only defense |
| Semantic drift without value change | A region can change *when* it sets a value without changing the value; only process documentation and periodic re-profiling detect that |

### 11.3.4 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| The organization has an enterprise semantic layer or master data service with governed definitions | Use it as the source of canonical values; adapters consume it rather than maintaining their own mapping. |
| Regions are being consolidated onto one S1 configuration | Keep the mapping as a transitional measure with a retirement date. |
| A region's semantics cannot be determined | Exclude that region's cases from agent remedy selection until they can. |

### 11.3.5 The Decision Leadership Must Make

Make canonical semantics for agent-relied facts a **requirement for enabling agents in a region**, and obtain the agreement of system-of-record owners to run adapter contract tests in their change process.

### 11.3.6 Governing the Canonical Vocabulary

A canonical vocabulary is a contract. Without governance it decays into a second set of regional dialects.

**Table 11.2 Vocabulary governance**

| Element | Rule |
| :--- | :--- |
| Owner | The workflow team owns canonical values and definitions for its workflow; a fact shared by several workflows is owned by the platform's data contract function, with each workflow as a consumer |
| Change process | New canonical values are added by versioned change with a definition, examples, and the regional mappings; removing or redefining a value is a breaking change with a migration window |
| Definitions | Each value has a one-sentence business definition, the business event that causes it, and at least one example per region |
| Review with system-of-record owners | Mappings are reviewed with each region's S1 owner at creation and whenever either side changes |
| Consumers | Evaluation sets, dashboards, and policies (F2 attributes) reference canonical values only |
| Audit | Raw values are retained alongside canonical values in adapter outputs and decision evidence so that mappings can be audited and re-applied |

Two practices keep the vocabulary small and stable. First, define canonical values by **business consequence**, not by source system mechanics: the agent needs to know whether the commitment is confirmed at risk, not which screen set the flag. Second, prefer **adding a value** to overloading an existing one when a region introduces a genuinely new state; an overloaded value is exactly the defect this chapter fixes.


---

## 11.4 Engineering Execution

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Escalate ambiguous values; profile fields by region | Workflow team; platform team for profiling |
| 2 | Canonical vocabulary with definitions | Workflow team with S1 owners |
| 3 | Versioned mapping tables in adapters; unmapped fails closed | Workflow team (adapters); platform team review |
| 4 | Contract tests per region, run in S1 owners' pipelines | Workflow team with S1 owners |
| 5 | Context recipe: canonical values with definitions | Workflow team |
| 6 | Regional evaluation slices with matching on canonical attributes | Workflow team with F4 platform engineers |

```yaml
# X9 adapter mapping: order.get_shipment_status, version 7
mapping_version: 7
canonical_field: shipment_exception_state
regions:
  region-1:
    - { raw: DELAYED, when: { IMPACT: "Y" }, canonical: commitment_at_risk_confirmed }
    - { raw: DELAYED, canonical: late_scan_unconfirmed }
    - { raw: NO_PICKUP, canonical: pickup_missed }
    - { raw: HOLD, canonical: held_by_carrier }
  region-2:
    - { raw: LATE_SCAN, canonical: late_scan_unconfirmed }
    - { raw: DELAYED, canonical: commitment_at_risk_confirmed }
    - { raw: PU_FAIL, canonical: pickup_missed }
    - { raw: HOLD, canonical: held_by_carrier }
on_unmapped: escalate
emit_raw_for_audit: true
```

```python
"""Contract test, run in each region's S1 change pipeline against its test environment."""
import pytest

from adapters.order import get_shipment_status
from s1_test_env import drive_to_state   # provided by S1 owners per region

CASES = [
    ("region-1", "automatic_late_scan", "late_scan_unconfirmed"),
    ("region-1", "late_scan_with_confirmed_impact", "commitment_at_risk_confirmed"),
    ("region-1", "missed_collection", "pickup_missed"),
    ("region-2", "automatic_late_scan", "late_scan_unconfirmed"),
    ("region-2", "supervisor_confirmed_delay", "commitment_at_risk_confirmed"),
    ("region-2", "missed_collection", "pickup_missed"),
]


@pytest.mark.parametrize("region,business_state,expected", CASES)
def test_canonical_mapping(region, business_state, expected):
    shipment = drive_to_state(region, business_state)
    result = get_shipment_status(shipment.id, region=region)
    assert result["shipment_exception_state"] == expected
    assert result["raw"]["source"] == f"S1:{region}"
```

**Rollout and recovery.** Deploy the mapping region by region in report mode (canonical value computed and logged alongside the pass-through value), compare remedies on canonical attributes, then switch the context recipe to canonical values. If a mapping version is wrong, revert to the previous mapping version through F3 and route affected cases to review.

### 11.4.1 Rollout Controls

| Control | Setting | Purpose |
| :--- | :--- | :--- |
| Report mode per region | Canonical value computed and logged alongside the raw pass-through for an agreed period | Measures mapping coverage and unmapped-value rate before the agent depends on it |
| Region-by-region switch | Context recipe switched to canonical values one region at a time | Limits blast radius of a mapping error |
| Approval on first enablement | Agent proposals in a newly switched region require approval for an agreed period | Converts mapping errors into review catches |
| Mapping version pinning | Bundles reference a mapping version; mappings change only through F3 releases | Makes mapping changes reviewable and reversible |
| Unmapped-value alarm | Any unmapped value in a switched region pages the workflow on-call | Detects regional configuration changes immediately |

### 11.4.2 Recovery Steps

If a mapping is found to be wrong after a region is switched:

1. Release the previous mapping version through F3, or, if the error predates all versions, set the affected raw value to `unmapped` so that cases escalate.
2. Query F6 for decisions in that region whose evidence includes the affected raw value since the mapping version took effect; route incorrect remedies to remediation ([Chapter 77](077-undo-yesterdays-decisions.md)).
3. Add a contract test that would have caught the error and run it in the region's S1 pipeline.
4. Re-profile the region's values; a wrong mapping is often a symptom of an undocumented configuration change.

### 11.4.3 Runbook: A Region Changes Its Configuration

| Step | Actor | Action |
| :--- | :--- | :--- |
| 1 | Regional S1 owner | Proposes a configuration change affecting a mapped field; runs the adapter contract tests in the S1 change pipeline |
| 2 | Contract tests | Fail if any canonical mapping changes meaning; the failure names the affected canonical value |
| 3 | Workflow team | Updates the mapping (new version), with definitions and examples, or agrees a different S1 change |
| 4 | Both | Schedule the S1 change and the mapping release together; report mode for the new mapping during the transition |
| 5 | Workflow team | Monitor unmapped values and remedy agreement on matched pairs after the change |


---

## 11.5 Verification

| Element | Content |
| :--- | :--- |
| Reproducible test | Contract tests per region (section 11.4); a matched-pairs evaluation: pairs of cases from different regions with identical canonical attributes and the same effective policy |
| Acceptance criteria | 100% of contract tests pass in every region; zero unmapped values reaching the agent; on matched pairs, remedy agreement at or above the agreed threshold, with every disagreement explained by policy |
| Sign-off evidence | Canonical vocabulary signed by workflow and S1 owners; contract test results; matched-pairs report |
| Post-release monitoring | Unmapped-value escalations by region (any spike means a regional change); remedy rates by region on canonical attributes; quarterly re-profiling of distinct values |

Verification of the business outcome uses the systems of record: for matched pairs, S1 commitments and S2 bookings should show equivalent outcomes where policy is equivalent.

### 11.5.1 Matched-Pairs Acceptance in Detail

The matched-pairs evaluation is the acceptance test that connects semantics to outcomes. Its design choices determine whether it can detect the defect:

| Design choice | Recommendation | Reason |
| :--- | :--- | :--- |
| Pair construction | Expert-labeled state, not raw or canonical codes | Testing the mapping with its own output would be circular |
| Sample size | Stratified by raw value and region, sized so that the agreed disparity can be detected with stated confidence | Small samples can hide systematic disagreement |
| Outcome compared | Remedy type and, where applicable, amount band | Both carry business consequence |
| Disagreement review | Every disagreeing pair reviewed by an expert who records the cause (policy, data, model) | Separates semantic defects from ordinary decision errors |
| Repeat cadence | After every mapping change and quarterly | Regional configurations drift |

```python
def matched_pair_agreement(pairs):
    """pairs: [{'remedy_a':..., 'remedy_b':..., 'cause_if_disagree': None|'policy'|'data'|'model'}]"""
    n = len(pairs)
    agree = sum(1 for p in pairs if p["remedy_a"] == p["remedy_b"])
    unexplained = sum(1 for p in pairs
                      if p["remedy_a"] != p["remedy_b"] and p.get("cause_if_disagree") in (None, "data"))
    return {"pairs": n, "agreement": agree / n if n else None,
            "unexplained_disagreements": unexplained}
```

A disagreement whose recorded cause is *data* means a mapping or upstream data defect remains; the acceptance criterion requires zero of them. Disagreements caused by *model* error are counted in ordinary decision quality ([Chapter 43](043-steps-pass-case-fails.md)), not here.


---

## 11.6 Leadership Directive

> **Directive: one meaning per fact across regions, enforced at the adapter, tested by the system-of-record owners.**
>
> **Owner:** Order exception workflow owner, with the regional S1 owners.
>
> **Deliver:** a canonical vocabulary for agent-relied facts, versioned mappings with fail-closed handling, contract tests in each region's change process, and regional evaluation on canonical attributes.
>
> **Evidence to bring to review:** the field profile by region, contract test results, and the matched-pairs report.
>
> **Escalate immediately if:** a region's S1 owners will not run contract tests; unmapped values appear in production; or matched pairs show remedy divergence not explained by policy.
