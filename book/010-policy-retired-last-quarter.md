# Chapter 10. The Agent Cited a Policy That Was Retired Last Quarter

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X7 Context and Retrieval Service** retrieves service-recovery policy text from the **S7 Policy document repository** so that agents can propose remedies, while the **F2 Policy Decision Service** enforces authority limits from structured, effective-dated rules (K4). This chapter addresses an agent grounding its proposal in policy text that is no longer in force. It changes **X7** (effective-dated retrieval), the ingestion pipeline from **S7**, the link between policy text and **K4** rule versions, and the evidence requirements of **K3**.

---

## 10.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A quality reviewer sampling decisions noticed that several remedies offered a goodwill credit for a category of delay that the current service-recovery policy no longer compensates. The decision records cited clause 4.2 of the policy. Clause 4.2 existed, but in the version retired at the end of the previous quarter. The current version renumbered the clauses and removed the credit for that category. Customers had been told they would receive credits the business no longer offers. F2 had allowed the credits because the amounts were within authority; it enforces *how much*, not *whether the remedy type is offered*.

| Item | Detail |
| :--- | :--- |
| Symptom | Decision records cite clauses from a superseded policy version; remedies follow rules no longer in force. |
| Expected behavior | Every policy-grounded decision uses the policy version effective on the governing date for the case, and the decision record identifies that version. |
| Observed behavior | Retrieval returned passages from both the retired and current versions; the agent used the retired one. |
| Business exposure | Remedies the business no longer offers, honored or reversed at cost; inconsistency between customers; audit finding that decisions do not follow published policy. |
| Urgency | High for any remedy with financial effect. |
| Accountable decision-maker | Owner of the service-recovery policy (business), with the platform owner of X7. |
| Recommended first action | Remove superseded policy versions from the active retrieval index immediately, then identify decisions since the effective date of the current version that cite superseded clauses. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X7 Context and Retrieval Service; S7 Policy document repository; K4 Policy Contract; K3 Decision Record; F2 Policy Decision Service. |

---

## 10.2 Diagnosis

### 10.2.1 How Two Versions Ended Up in Context

```mermaid
flowchart LR
    S7["S7 Policy repository:<br/>v2025-10 (retired 2026-01-14)<br/>v2026-01 (effective 2026-01-15)"] --> ING["Ingestion job:<br/>new documents added,<br/>old documents never removed"]
    ING --> IDX[("X7 index:<br/>both versions,<br/>no effective-date metadata")]
    Q["Query: credit for<br/>missed pickup, P1"] --> IDX
    IDX --> R["Top passages by similarity:<br/>v2025-10 clause 4.2 (more specific wording)<br/>v2026-01 clause 5.1"]
    R --> CTX["Context: both passages,<br/>no version labels"]
    CTX --> M["Model cites 4.2"]
```

**Figure 10.1 Reconstruction.** The retired version ranked higher because its wording matched the query more closely, and nothing in the context told the model which version was in force.

### 10.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No effective-date metadata in the index** | X7 cannot filter by date because the index does not know dates. | Index records for policy passages lack effective-from and effective-to fields. | X7 index schema. |
| **Superseded versions not retired from the index** | Ingestion adds but never removes or marks. | Passages from versions whose effective-to date has passed are retrievable. | X7 index inventory against S7 version list. |
| **Ingestion lag** | The new version was published in S7 but not yet indexed when decisions were made. | Time between S7 publication and X7 availability; decisions in that window. | Ingestion job logs; S7 publication timestamps. |
| **Wrong governing date** | X7 filtered by date, but by the wrong one (for example, today instead of the order date, or the order date instead of the exception date). | Retrieval request date parameter versus the policy's stated applicability rule. | X7 request logs; policy text on applicability. |
| **Policy cached in memory or prompt** | A harness or memory item embedded policy text that was not updated. | Policy text in harness instructions or X8 items. | X4 harness content; X8 scan ([Chapter 7](007-memory-disagrees-with-order-system.md)). |
| **Text and rules out of step** | F2 rules were updated but the retrieved text was not, or the reverse. | F2 rule version and X7 text version differ for the same decision. | F2 decision logs versus K3 evidence. |

### 10.2.3 Measuring the Exposure

```sql
-- Decisions citing policy versions not effective on the governing date
SELECT d.decision_id, d.case_id, d.decided_at, e.ref_id AS cited_policy_version,
       pv.effective_from, pv.effective_to, c.governing_date
FROM f6_decisions d
JOIN f6_evidence e ON e.decision_id = d.decision_id AND e.role = 'policy'
JOIN policy_versions pv ON pv.version_id = e.ref_version
JOIN cases c ON c.case_id = d.case_id
WHERE d.decided_at >= :since
  AND NOT (c.governing_date >= pv.effective_from
           AND (pv.effective_to IS NULL OR c.governing_date < pv.effective_to));
```

If decision records cite clauses without a policy version, the query cannot be run reliably and the exposure must be estimated by matching cited clause text against each version. That is another reason K3 must carry policy versions.

### 10.2.4 Separating the Causes With Evidence

The causes in the table interact, so the investigation should proceed in a fixed order that rules each one in or out with a specific observation rather than with judgment.

```mermaid
flowchart TD
    A["Decision cites a superseded clause"] --> B{"Did the index contain<br/>passages from the<br/>superseded version at<br/>decision time?"}
    B -- "no" --> C{"Was the text embedded<br/>in harness instructions<br/>or memory?"}
    C -- "yes" --> C1["Embedded policy text.<br/>Remove; route policy<br/>through X7 only."]
    C -- "no" --> C2["Model produced a clause<br/>not in context: grounding<br/>failure (Chapter 13)."]
    B -- "yes" --> D{"Did index records carry<br/>effective-date metadata?"}
    D -- "no" --> D1["No metadata: X7 could not<br/>filter. Durable fix required."]
    D -- "yes" --> E{"Was a governing date<br/>passed with the query?"}
    E -- "no" --> E1["Filter not applied.<br/>Fix request construction."]
    E -- "yes" --> F{"Was it the date the<br/>policy owner specifies?"}
    F -- "no" --> F1["Wrong governing date.<br/>Agree rule with policy owner."]
    F -- "yes" --> G{"Was the current version<br/>indexed before its<br/>effective date?"}
    G -- "no" --> G1["Ingestion lag.<br/>Set freshness objective."]
    G -- "yes" --> H["Filter defect: reproduce<br/>with time-travel test."]
```

**Figure 10.3 Diagnostic order.** Each question is answered from a log, an index record, or a configuration, not from interviews.

Two observations from this sequence are worth recording for every incident of this kind, because they become the baseline that the durable fix is measured against:

1. **The exposure window.** The period between the current version's effective date and the moment superseded passages were removed from retrieval. Every policy-grounded decision in that window is a candidate for review.
2. **The cited-version distribution.** For decisions in the window, the share citing each version. A high share citing the superseded version points to ranking effects (the old wording matched queries better); a low share points to occasional ingestion races.

Neither number requires a model or a judge to compute. Both require that decision records carry policy version identifiers, which is why [Chapter 1](001-enterprise-agent-fleet-platform.md) made that field mandatory in K3.


---

## 10.3 Prescriptive Solution

### 10.3.1 Immediate Containment

1. **Retire superseded versions from the active index.** Delete or mark as inactive every passage whose policy version is not currently effective. This is safe for current cases; a case whose governing date falls in an earlier period is rare enough to route to a human until the durable fix exists.
2. **Identify and remediate.** Run the query in section 10.2.3 (or the text-matching fallback) from the current version's effective date, and route affected cases to remediation ([Chapter 77](077-undo-yesterdays-decisions.md)) with the policy owner deciding whether to honor or reverse.
3. **Remove embedded policy text** from harness instructions and memory.

### 10.3.2 Durable Fix: Effective-Dated Policy as a First-Class Corpus

**1. Policy versions carry effective dates and status in S7 and X7.** Each policy version has an identifier, an effective-from date, an effective-to date (open until superseded), and a status (draft, effective, superseded, withdrawn). X7 indexes every passage with these attributes and the version identifier.

**2. A governing-date rule per policy.** The policy owner states which date determines the applicable version: for service recovery, typically the date the exception occurred; for returns, often the purchase date or delivery date. The rule is recorded with the policy and applied by X7, not left to the agent.

**Table 10.1 Governing-date rules (illustrative)**

| Policy | Governing date | Rationale |
| :--- | :--- | :--- |
| Service recovery (delays) | Exception date | Remedies respond to the event, under the policy in force when it happened |
| Returns eligibility | Delivery date | The return window is defined from delivery |
| Refund method | Refund date | Payment rules in force when the refund is issued |
| Authority limits (F2) | Decision date | Authority is assessed when the decision is made |

**3. Filter before ranking.** X7 applies the effective-date filter, using the governing date for the case, *before* similarity ranking. A superseded passage is never a candidate, so its better wording cannot win.

**4. Text and rules share a version.** The structured rules F2 enforces (K4) and the text X7 retrieves are two views of one policy version. Publishing a new version publishes both, with the same identifier and effective date. A decision record cites the version identifier for text and F2 records the version it evaluated; the freshness check ([Chapter 7](007-memory-disagrees-with-order-system.md)) verifies they match.

**5. Corpus freshness has an objective.** The time from a new version's publication in S7 to its availability in X7 must be shorter than the lead time between publication and effective date. Policy owners publish in advance; X7 indexes in advance with the future effective date; the filter makes the new version active at the right moment without a race.

**6. Context labels versions.** Retrieved policy passages enter context with their version identifier and effective period, so the model's output can cite them and the decision record can carry them.

```mermaid
sequenceDiagram
    autonumber
    participant OWN as Policy owner
    participant S7 as S7 Policy repository
    participant ING as Ingestion pipeline
    participant X7 as X7 Retrieval
    participant F2 as F2 Policy Decision
    participant X3 as X3 Runtime

    OWN->>S7: publish v2026-04 (effective 2026-04-01, text and rules)
    S7->>ING: version published event
    ING->>X7: index passages with version, effective dates, status
    ING->>F2: load rule set v2026-04 (effective 2026-04-01)
    ING->>S7: supersede v2026-01 effective_to 2026-04-01
    Note over X7,F2: Both views ready before the effective date
    X3->>X7: retrieve(query, tenant, governing_date = exception date)
    X7->>X7: filter effective on governing_date, then rank
    X7-->>X3: passages from the single applicable version, labeled
    X3-->>X3: proposal cites version and clause
```

**Figure 10.2 Publishing and retrieving an effective-dated policy.**

### 10.3.3 Prerequisites

- Policy owners willing to publish versions with effective dates and to state governing-date rules. This is a business process change, not only an engineering one.
- A case attribute for each governing date the workflow needs (exception date, delivery date), captured in K1 from systems of record.
- An X7 index that supports metadata filtering before ranking.

### 10.3.4 Trade-offs

| Trade-off | Consequence |
| :--- | :--- |
| Keeping historical versions | The index grows; historical versions must remain for cases with older governing dates and for audit replay |
| Publishing in advance | Policy owners must plan changes ahead; urgent changes need an expedited path that accepts a short window of human review |
| Single version per decision | Agents cannot "compare versions" in context; when a transition matters (for example, a case straddling the change), the rule decides, and edge cases go to humans |

### 10.3.5 Residual Risk

- A policy with ambiguous applicability (the owner has not stated a governing date) cannot be filtered correctly. Default to the most recent effective version and flag such cases for review.
- Policies that reference other documents (for example, a carrier contract appendix) inherit those documents' versioning problems. Bring referenced documents under the same regime or exclude them from retrieval.
- Correct version, wrong clause remains possible ([Chapter 12](012-right-document-wrong-paragraph.md)).

### 10.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Policies change rarely and never retroactively | The filter is still required; ingestion can be simpler. |
| Policy is fully expressible as structured rules | Prefer F2 rules alone for decisions; use text only for explanation to customers. |
| The organization cannot get effective dates from policy owners | Treat policy retrieval as unreliable for remedy selection; restrict agents to remedies F2 can validate. |

### 10.3.7 The Decision Leadership Must Make

1. **Require policy owners** to publish versions with effective dates and governing-date rules, in advance of the effective date, as a condition of agents using the policy.
2. **Set the corpus freshness objective** and the expedited path for urgent changes.
3. **Decide the honor-or-reverse rule** for remedies already granted under retired policy.

### 10.3.8 Cases That Straddle a Policy Change

The governing-date rule settles most cases. A minority straddle a change in ways the rule does not anticipate, and they need explicit handling rather than whatever the retrieval filter happens to do.

**Table 10.2 Straddling cases and their treatment**

| Situation | Example | Treatment |
| :--- | :--- | :--- |
| Case opened under the old version, decided after the new one takes effect | A delay detected the day before a policy change, approval granted the day after | Governing date (exception date) selects the old version. The decision record cites it explicitly so reviewers are not surprised. |
| Customer was promised a remedy under the old version | A representative told the customer a credit was coming, then the policy changed | Policy owner decides whether promises made before the change are honored; encode as a policy rule keyed on the promise timestamp in S4, not as an agent judgment. |
| New version is more generous than the old | A new version adds a remedy that did not exist before | Policy owner decides whether to apply it retroactively; if so, the new version's effective date is backdated in S7 with an explicit retroactivity flag, and X7 treats it as effective from that date. |
| Version withdrawn after publication | A version is published, then withdrawn because of an error, before or after taking effect | Withdrawal is a status change in S7. X7 removes withdrawn passages immediately. Decisions already made under it are identified by version and reviewed. |
| Emergency change with no lead time | A regulatory change requires an immediate policy update | Expedited path: publish with immediate effect, index with priority, and route policy-grounded decisions to human approval until indexing completes. |

Each of these rows is a business decision that platform engineers should not make by default. The platform's role is to make the decision expressible (status, retroactivity flag, promise timestamp) and to enforce it consistently.


---

## 10.4 Engineering Execution

### 10.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Retire superseded passages; remove embedded policy text | Platform team (X7); workflow team (harnesses) |
| 2 | Exposure query and remediation | Workflow team with policy owner |
| 3 | Version metadata in S7 and governing-date rules | Policy owners with workflow team |
| 4 | Ingestion pipeline: version events, advance indexing, supersession | Platform team |
| 5 | Filter-before-rank in X7 with governing date from K1 | Platform team |
| 6 | Joint publication of text and F2 rules under one version | Platform team with risk and compliance |
| 7 | K3 evidence with policy version; consistency check against F2 version | Platform team |

### 10.4.2 Passage Metadata and Retrieval Request

```json
{
  "passage_id": "svc-recovery/tenant-a/v2026-04#5.1",
  "tenant_id": "tenant-a",
  "policy": "service-recovery",
  "version_id": "v2026-04",
  "status": "effective",
  "effective_from": "2026-04-01",
  "effective_to": null,
  "governing_date_rule": "exception_date",
  "clause": "5.1",
  "text": "…",
  "rules_ref": "f2:service-recovery/tenant-a@v2026-04"
}
```

```python
def retrieve_policy(index, query_embedding, tenant_id, policy, governing_date, k=6):
    """Filter to the single version effective on the governing date, then rank."""
    candidates = index.filter(
        tenant_id=tenant_id,
        policy=policy,
        status_in=("effective", "superseded"),          # superseded kept for historical cases
        effective_from_lte=governing_date,
        effective_to_gt_or_null=governing_date,
    )
    versions = {p.version_id for p in candidates}
    if len(versions) != 1:
        raise PolicyVersionAmbiguous(f"{policy}: {sorted(versions)} effective on {governing_date}")
    return candidates.rank(query_embedding, k=k)


class PolicyVersionAmbiguous(Exception):
    """Overlapping or missing effective periods: a publishing defect. Escalate, do not guess."""
```

### 10.4.3 Freshness Monitor

```sql
-- Versions not yet indexed, and their remaining lead time before becoming effective
SELECT v.policy, v.version_id, v.published_at, v.effective_from,
       x.indexed_at,
       v.effective_from - now() AS lead_time_remaining
FROM s7_policy_versions v
LEFT JOIN x7_index_versions x ON x.version_id = v.version_id
WHERE v.status IN ('effective', 'scheduled')
  AND (x.indexed_at IS NULL OR x.indexed_at > v.effective_from);
```

### 10.4.4 Rollout and Recovery

Build the metadata and filter on a parallel index ([Chapter 18](018-embedding-model-changed.md) describes dual-index migration), validate it with the time-travel test below, then switch retrieval. If a new version is published with overlapping effective periods, retrieval raises an ambiguity error; X2 routes those cases to humans, and the policy owner corrects the publication. Never resolve ambiguity by picking the newest version silently.

### 10.4.5 Work Sequence and Rollout Controls

```mermaid
gantt
    title Illustrative sequence for effective-dated policy (durations are placeholders)
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d
    section Containment
    Retire superseded passages            :c1, 2026-04-06, 1d
    Exposure query and remediation list   :c2, after c1, 3d
    Remove embedded policy text           :c3, 2026-04-06, 2d
    section Publishing
    Version metadata and statuses in S7   :p1, 2026-04-08, 10d
    Governing-date rules signed by owners :p2, 2026-04-08, 10d
    section Retrieval
    Parallel index with metadata          :r1, after p1, 5d
    Filter-before-rank and ambiguity error:r2, after p1, 5d
    Time-travel test set and run          :r3, after r2, 4d
    section Linkage
    Joint text and rule publication       :l1, after p2, 8d
    Version consistency check in K3       :l2, after l1, 4d
    section Cutover
    Switch retrieval by bundle release    :milestone, m1, after r3, 0d
```

**Figure 10.4 Work sequence.** Durations are placeholders for planning, not estimates from any measured project.

| Control | Setting | Purpose |
| :--- | :--- | :--- |
| Parallel index | New index with metadata built beside the current one ([Chapter 18](018-embedding-model-changed.md)) | Allows comparison and rollback |
| Time-travel gate | Cutover only after 100% pass | Proves the filter before it matters |
| Tenant canary | One tenant first; its policy owner reviews a sample of decisions | Catches tenant-specific publishing gaps |
| Ambiguity handling | Ambiguity errors route cases to humans, never to the newest version | Prevents silent wrong guesses |
| Kill switch | Revert to containment mode (current version only, no historical retrieval) | Safe fallback if the filter misbehaves |

### 10.4.6 Recovery Steps

If, after cutover, decisions are found citing a non-applicable version:

1. Switch retrieval to containment mode: only the currently effective version is retrievable; cases with earlier governing dates escalate to humans.
2. Run the exposure query for the period since cutover and route results to remediation ([Chapter 77](077-undo-yesterdays-decisions.md)).
3. Reproduce the failure with a time-travel case and add it to the test set permanently.
4. Fix and re-run the full time-travel set before leaving containment mode.

If a policy owner publishes a version with an error that is discovered after it takes effect, the owner withdraws it in S7 (a status change, not a deletion), publishes a corrected version, and decides with the workflow owner how decisions made under the withdrawn version are treated. The platform supplies the list of affected decisions from F6 by version identifier.

### 10.4.7 Runbook: Publishing a Policy Change

| Step | Actor | Action | Evidence |
| :--- | :--- | :--- | :--- |
| 1 | Policy owner | Draft new version with effective date, governing-date rule, and change summary | Draft in S7 |
| 2 | Risk and compliance | Approve structured rule changes for F2 | Approval record |
| 3 | Policy owner | Publish at least the agreed lead time before the effective date | S7 publication event |
| 4 | Platform (automated) | Index text and load rules with the future effective date; run version consistency check | Freshness monitor shows version ready |
| 5 | Workflow team | Run time-travel cases spanning the new effective date | Test results |
| 6 | Platform (automated) | On the effective date, the filter makes the new version applicable; no deploy needed | Decisions citing new version from effective date |
| 7 | Workflow team | Review a sample of decisions in the first days after the change | Review notes |


---

## 10.5 Verification

### 10.5.1 Reproducible Test: Time Travel

Construct a test set of cases whose governing dates fall before, on, and after each recent policy change, including the day of transition. For each, assert that retrieval returns passages from exactly one version, the one effective on the governing date, and that the decision cites that version. Include cases where the retired version's wording matches the query better than the current version's.

### 10.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Time-travel test | 100% of cases retrieve only the applicable version |
| Decisions citing non-applicable versions (query in section 10.2.3) | Zero after rollout |
| Text and rule version agreement | 100% of decisions cite the same version that F2 evaluated |
| Corpus freshness | Every new version indexed before its effective date |

### 10.5.3 Sign-Off Evidence

Time-travel test results; the freshness monitor showing all versions indexed in advance; the exposure report and remediation outcomes; signed governing-date rules from policy owners.

### 10.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Version ambiguity errors | Any occurrence: publishing defect |
| Versions approaching effective date without indexing | Lead time below threshold |
| Text-rule version mismatch in decisions | Any occurrence |
| Share of decisions citing policy | Sudden drop may indicate retrieval failures |

### 10.5.5 Interpreting the Results

A clean time-travel run proves that the filter works on the cases in the set. It does not prove that every policy owner publishes correctly. Two further checks close that gap:

- **Publishing audit.** Quarterly, compare the list of policy versions in S7 with the versions loaded in F2 and indexed in X7. Any version present in one and absent in another is a publishing defect.
- **Cited-version drift.** In the days after each policy change, the share of decisions citing the new version should rise to match the share of cases whose governing date falls after the effective date. If it lags, either cases are being decided under the old version legitimately (straddling cases) or something is wrong; the sample review in step 7 of the runbook distinguishes the two.

The business outcome is verified in S6 and S1: after a change that removes a remedy, credits of the removed type should stop appearing in S6 for cases with governing dates after the effective date. A query over S6 joined to F6 decisions makes this a routine check rather than an investigation.


---

## 10.6 Leadership Directive

> **Directive: agents use only the policy in force on the governing date, and every decision says which version that was.**
>
> **Owner:** Owner of the service-recovery policy, with the platform owner of X7.
>
> **Deliver:** retirement of superseded passages and remediation of affected decisions now; effective-dated publication with governing-date rules, filter-before-rank retrieval, joint publication of text and rules, and versioned evidence within one release cycle.
>
> **Evidence to bring to review:** time-travel test results, the freshness monitor, and the exposure report.
>
> **Escalate immediately if:** any decision after rollout cites a non-applicable version; a policy change is planned without an effective date; or text and rule versions diverge.
