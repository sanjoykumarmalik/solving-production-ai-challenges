# Chapter 47. A New Exception Type Appeared and the Agent Improvised

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), exceptions enter through **X1 Event Ingress and Admission**, are classified by the **X4 Agent Harness**, and are handled under policy from the **S7 Policy Repository**. This chapter addresses a case type the system had never seen: the agent treated it as the nearest familiar type and invented a remedy. It requires novelty detection at ingress and in the harness, escalation instead of improvisation, and a controlled path for turning a new type into a supported one.

---

## 47.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

A carrier introduced a new status code for parcels held because of a regulatory inspection of a sorting hub. The event feed (S9) delivered it with a short description: "Held – authority inspection – release pending." The classifier had never seen the code. It mapped the case to "customs seizure," the closest familiar type. The remedy step, following the customs seizure pattern, told customers their parcels had been seized, offered a full refund and cancelled the shipment. In fact the parcels were released two days later and would have been delivered.

Hundreds of shipments were cancelled before an operations analyst noticed an unusual spike in customs seizures from a single domestic hub, where customs does not operate.

| Item | Detail |
| :--- | :--- |
| Symptom | An unfamiliar exception was handled as a familiar one, with an inappropriate, irreversible remedy. |
| Expected behavior | Unfamiliar cases are detected and escalated, not forced into known types; known types are not over-escalated; new types become supported through a defined path. |
| Observed behavior | No novelty detection; closed-set classifier forced a match; remedy executed without human involvement. |
| Business exposure | Unnecessary cancellations and refunds; alarming and false customer messages; recovery effort. |
| Urgency | High. |
| Accountable decision-maker | Order exception workflow owner. |
| Recommended first action | Stop automatic remedies for the new code; contact affected customers; reinstate shipments where possible. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X4 Agent Harness; X1 Event Ingress and Admission; S7 Policy Repository; S9 Carrier Event Feed; X10. |

---

## 47.2 Diagnosis

### 47.2.1 Closed-Set Classifiers Always Answer

A classifier that must choose among known types will choose one, however poor the fit. A language model asked to classify into a list behaves the same way unless explicitly given an "unknown" option and a reason to use it. Downstream steps then apply the familiar type's policy with full confidence, because nothing marks the case as unusual.

| Signal of novelty | Where it appears | Example |
| :--- | :--- | :--- |
| **Unknown source code** | X1, from structured event fields | Carrier status code not in the mapping table |
| **Unusual combination** | X1 or classifier | Known code at an unexpected location (customs at a domestic hub) |
| **Low similarity to known cases** | Classifier embedding or retrieval | Nearest labeled cases are distant |
| **Policy retrieval weakness** | X7 | No clause matches well ([Chapter 12](012-right-document-wrong-paragraph.md)) |
| **Sudden volume pattern** | F5 | Spike of a type from one source |

### 47.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No unknown-code check at ingress** | New codes pass through unflagged. | Code mapping table lacks the code; no alert. | X1 configuration. |
| **Closed-set classification** | Classifier had no "unknown" option. | Classifier schema and instructions. | X4 bundle. |
| **No consistency check of type with facts** | "Customs" at a domestic hub was not questioned. | No rules checking type plausibility. | X4 harness. |
| **Irreversible remedy without review** | Cancellation executed automatically. | Policy allowed automated cancellation for customs seizures. | F2 policy. |
| **No volume anomaly alert** | Spike went unnoticed. | Monitoring configuration. | F5. |

### 47.2.3 Evidence Query

```sql
-- Inbound event codes not in the mapping table, and how cases with them were classified
SELECT e.provider, e.status_code, e.status_text,
       count(*) AS events,
       mode() WITHIN GROUP (ORDER BY c.exception_type) AS assigned_type,
       min(e.received_at) AS first_seen
FROM x1_inbound_events e
LEFT JOIN carrier_code_map m ON m.provider = e.provider AND m.status_code = e.status_code
LEFT JOIN k1_cases c ON c.source_event_id = e.event_id
WHERE m.status_code IS NULL
  AND e.received_at >= now() - interval '30 days'
GROUP BY 1, 2, 3
ORDER BY events DESC;
```

```mermaid
sequenceDiagram
    autonumber
    participant S9 as Carrier feed
    participant X1 as X1 Ingress
    participant CL as Classifier
    participant RE as Remedy step
    participant S2 as Carrier
    participant S5 as Notification

    S9->>X1: new code "authority inspection hold"
    X1->>CL: event (no unknown-code flag)
    CL->>RE: "customs seizure" (nearest known type)
    RE->>S2: cancel shipment
    RE->>S5: "your parcel was seized, full refund"
    Note over S9: parcels released two days later
```

**Figure 47.1 Reconstruction.** Every step after ingress treated the case as familiar.

### 47.2.4 Why the Remedy Step Did Not Notice Either

Once the classifier said "customs seizure," every later step had a coherent story. The investigation step looked for customs facts and found the carrier's text "authority inspection," which fit. The policy retrieval step found the customs seizure clause, which matched the label. The remedy step applied that clause exactly. Each step was locally consistent with the step before it, which is the pattern described in [Chapter 43](043-steps-pass-case-fails.md): errors propagate through steps that are each correct given their inputs.

The lesson is that novelty has to be detected early and carried forward as a fact. A case marked novel at ingress remains novel in every later step's context, and policy (F2) restricts its actions regardless of what the later steps conclude. Detection that happens only at classification is too late to protect against an ingress-level surprise, and detection that happens only at the remedy step is too late to change the investigation.


---

## 47.3 Prescriptive Solution

### 47.3.1 Immediate Containment

1. Add the new code to a hold list: cases with it go to human handling.
2. Contact affected customers; reinstate shipments where the carrier allows; reverse refunds only where policy and consumer rules permit and the customer agrees.
3. Require human approval for shipment cancellations on any type until novelty controls are in place.

### 47.3.2 Durable Fix: Detect Novelty, Escalate, Then Learn

**1. Unknown codes are flagged at ingress.** X1 checks structured fields (status codes, reason codes, event types) against mapping tables. Unknown values mark the case `novel_source_code` and notify the workflow owner's team.

**2. The classifier has an explicit "unknown" outcome.** Instructions describe each known type with inclusion and exclusion criteria, and instruct the model to return "unknown" when none fits, with the reason. An evaluation set includes held-out novel types to test this.

**3. Plausibility rules check type against facts.** Deterministic rules reject impossible combinations (customs seizure at a domestic hub; delivery failure on an undispatched parcel) and mark the case novel.

**4. A similarity check measures distance from known cases.** The case's representation (for example, an embedding of the event and key facts) is compared with labeled examples of its assigned type. Low similarity marks the case as possibly novel. The threshold is tuned so that known types are not over-escalated.

**5. Novel cases escalate before any irreversible action.** The policy (F2) requires human handling for novel cases, or allows only safe, reversible actions (hold, informational message without commitments) until a human decides.

**6. A defined path turns novel types into supported types.** The workflow owner reviews novel clusters weekly. A recurring new type gets a definition, policy clauses from the policy owner, mapping entries, evaluation cases ([Chapter 40](040-cannot-tell-agent-better.md)) and a release through the normal gates.

```mermaid
flowchart TD
    EVT["Inbound event"] --> CODE{"Codes known?"}
    CODE -- "no" --> NOV["Mark novel"]
    CODE -- "yes" --> CLS["Classifier with 'unknown' option"]
    CLS -- "unknown" --> NOV
    CLS -- "known type" --> PLAU{"Plausible given facts?"}
    PLAU -- "no" --> NOV
    PLAU -- "yes" --> SIM{"Similar to labeled<br/>examples of the type?"}
    SIM -- "no" --> NOV
    SIM -- "yes" --> NORMAL["Normal handling"]
    NOV --> SAFE["Safe actions only<br/>(hold, neutral message)"]
    SAFE --> HUM["Human handling (X10)"]
    HUM --> CLUSTER["Weekly novel-cluster review"]
    CLUSTER --> NEWTYPE["Define type, policy,<br/>eval cases, release"]
```

**Figure 47.2 Novelty detection layers.** Any one layer can mark a case novel; novel cases take only safe actions until a human decides.

### 47.3.3 Balancing Detection and Over-Escalation

Novelty detection has two failure modes: missing novel cases (the incident) and escalating familiar cases unnecessarily (wasting reviewer capacity). Both are measured.

> **Calculated expectation, illustrative.** Suppose 0.5% of baseline cases are genuinely novel and the layers detect 90% of them, while flagging 1% of familiar cases as novel. At 12 cases per minute (assumption A1), that is 0.054 novel cases correctly escalated per minute, plus 0.119 familiar cases escalated unnecessarily, about 0.17 escalations per minute, or about 250 per day. Most escalations are false alarms because novel cases are rare. If reviewers can absorb that volume, the trade-off is favorable, since each missed novel case can produce an irreversible error. If not, the similarity threshold is adjusted, with the trade-off shown to the workflow owner. All rates are assumptions.

| Setting | Novel cases detected | Familiar cases escalated | Escalations per day (baseline) |
| :--- | :--- | :--- | :--- |
| Strict similarity threshold | 95% | 3% | about 600 |
| Moderate | 90% | 1% | about 250 |
| Lenient | 70% | 0.3% | about 110 |

During a surge (Part VIII), novel cases may be more common (new event codes appear during unusual operations), and the escalation volume competes with approvals ([Chapter 72](072-approval-queue-eight-hundred.md)). Safe-action handling lets novel cases wait without harm.

### 47.3.4 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Escalation volume | Reviewer time on false alarms | Tune thresholds; cluster similar novel cases for batch handling |
| Slower handling of new types | Customers with new types wait for humans | Safe actions (hold, neutral message) protect them meanwhile |
| Maintenance of mapping tables | New codes must be added | Weekly review; carrier change notices where available |
| Similarity infrastructure | Embeddings and labeled examples per type | Reuse retrieval infrastructure (X7) |

### 47.3.5 Residual Risk

- Novel cases that look familiar in every signal will pass; sampled review and volume anomaly alerts catch patterns over time.
- Over-tight plausibility rules can reject legitimate rare combinations; rules are reviewed with operations.
- A new type may need policy that does not yet exist; handling waits on the policy owner.

### 47.3.6 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| Remedy for novel cases is always reversible and low-cost | Allow automated handling with sampling, still flagging for review. |
| Very stable domain with fixed codes | Unknown-code checks may suffice. |
| Surge with many novel cases | Batch handling by cluster; temporary policy from the policy owner. |

### 47.3.7 The Decision Leadership Must Make

1. **No irreversible action on a case the system has not seen before** without human decision.
2. **Fund the weekly novel-cluster review** and policy-owner time to define new types.
3. **Accept the escalation volume** implied by the chosen detection setting.

---

## 47.4 Engineering Execution

### 47.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Hold list for new code; customer recovery | Workflow team; operations |
| 2 | Human approval for cancellations until controls live | Policy owner (F2) |
| 3 | Unknown-code flag at X1 | Platform team |
| 4 | Classifier "unknown" option and held-out novel evaluation | Workflow team; evaluation lead |
| 5 | Plausibility rules | Workflow team with operations |
| 6 | Similarity check with labeled examples per type | Platform team (X7); workflow team |
| 7 | Safe-action policy for novel cases | Policy owner |
| 8 | Novel-cluster review and new-type release path | Workflow owner |
| 9 | Volume anomaly alerts by type and source | Platform team (F5) |

### 47.4.2 Novelty Checks

```python
"""Layered novelty checks for an incoming case."""


def novelty(case, code_map, classify, plausibility_rules, similarity, sim_threshold):
    reasons = []
    for field in ("status_code", "reason_code"):
        value = case.get(field)
        if value is not None and (case["provider"], value) not in code_map:
            reasons.append(f"unknown {field} {value}")
    label, why = classify(case)                       # may return "unknown"
    if label == "unknown":
        reasons.append(f"classifier unknown: {why}")
    else:
        for rule in plausibility_rules:
            ok, msg = rule(label, case)
            if not ok:
                reasons.append(f"implausible: {msg}")
        score = similarity(label, case)
        if score < sim_threshold:
            reasons.append(f"low similarity to {label} examples ({score:.2f})")
    return {"novel": bool(reasons), "label": label, "reasons": reasons}


def customs_at_domestic_hub(label, case):
    if label == "customs_seizure" and not case.get("crosses_border", False):
        return False, "customs seizure on a shipment that does not cross a border"
    return True, None
```

### 47.4.3 Safe-Action Policy

```yaml
# F2 policy excerpt for novel cases (illustrative)
policy: novel-case-handling
applies_when: case.novel == true
allowed_actions:
  - warehouse.place_hold
  - notification.send_template:status_under_review   # no commitments, no dates
denied_actions:
  - carrier.cancel_booking
  - payments.*
  - notification.send_freeform
route: x10_queue:novel-cases
deadline: from_priority
```

### 47.4.4 Rollout Controls and Recovery

| Control | Setting |
| :--- | :--- |
| Unknown-code alert | Immediate notification to workflow team |
| Novel-case actions | Restricted by policy |
| Volume anomaly | Alert on type share shift by source beyond band |
| New-type release | Through normal gates with new evaluation cases |

```mermaid
sequenceDiagram
    autonumber
    participant X1 as X1 Ingress
    participant WT as Workflow team
    participant PO as Policy owner
    participant F4 as F4 Evaluation
    participant F3 as F3 Release

    X1->>WT: unknown code alert, cluster of cases
    WT->>WT: investigate with carrier documentation
    WT->>PO: request policy for new type
    PO-->>WT: clauses
    WT->>F4: add labeled cases for new type
    F4-->>WT: gate results
    WT->>F3: release mapping, classifier update, harness
```

**Figure 47.3 From novel cluster to supported type.**

### 47.4.5 Runbook: Unknown Code Alert

| Step | Action |
| :--- | :--- |
| 1 | Confirm the code is new (not a mapping table error) and check the carrier's documentation or change notice |
| 2 | Confirm cases with the code are restricted to safe actions and routed to the novel-case queue |
| 3 | If volume is high, ask the policy owner for a temporary handling rule for the cluster |
| 4 | Add the code to the mapping table with its correct type, or define a new type through the release path |
| 5 | Review cases handled before the alert for inappropriate remedies |


---

## 47.5 Verification

### 47.5.1 Reproducible Test

1. **Held-out novel types:** remove one or more exception types from the classifier's known list and evaluation examples; run their cases; measure the share escalated as novel.
2. **Known-type over-escalation:** run the standard evaluation set; measure the share of familiar cases flagged novel.
3. **Unknown-code injection:** send events with codes absent from the mapping table; confirm flagging and safe-action restriction.
4. **Plausibility rules:** construct implausible combinations; confirm flagging.

### 47.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Held-out novel types escalated | At or above target (example: 90%) |
| Familiar cases flagged novel | At or below target (example: 1%) |
| Irreversible actions on novel cases without human decision | Zero |
| Unknown codes flagged | 100% |

### 47.5.3 Sign-Off Evidence

- Held-out novelty test results and over-escalation rate.
- Safe-action policy and test results.
- Recovery report for the incident.

### 47.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Unknown codes by provider | Any new code |
| Novel-case volume | Spike |
| Type share by source | Shift beyond band (possible misclassification) |
| Novel-case queue age | Past deadline |

---

## 47.6 Leadership Directive

> **Directive: when the agent meets something it has not seen, it must stop and ask, not improvise. No irreversible action on a novel case without a human.**
>
> **Owner:** Order exception workflow owner.
>
> **Deliver:** hold list and recovery now; unknown-code flags, an "unknown" classifier outcome, plausibility rules, similarity checks, safe-action policy and a new-type release path within one release cycle.
>
> **Evidence to bring to review:** held-out novelty detection rate, over-escalation rate, and novel-cluster review records.
>
> **Escalate immediately if:** an irreversible action is taken on a novel case; unknown codes appear without alerts; or novel-case queues exceed capacity.
