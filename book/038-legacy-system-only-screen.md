# Chapter 38. The Legacy System Has No API, Only a Screen

> **Context in brief.** In the Enterprise Agent Fleet Platform ([Chapter 1](001-enterprise-agent-fleet-platform.md)), the **X9 Tool Gateway** exposes actions on external systems as tools, and the **X5 Runtime Environment** provides isolated execution environments for agent work that needs them. Some systems offer no programmatic interface: a critical function is reachable only through a user interface. This chapter sets out how to decide among building an API, automating the interface with read-back verification, or handing the step to a human, and how to run interface automation safely when it is chosen.

---

## 38.1 Decision Brief

> **Illustrative incident.** The scenario below is constructed for teaching. It describes no specific organization or event.

The warehouse management system (S3) had an API for reading parcel locations but none for placing a parcel on hold, which was needed when a rebooking was in progress, so that the parcel would not be dispatched with the failed carrier. Warehouse staff placed holds through a terminal-style screen. The workflow team built an interface automation: a scripted browser session in the X5 environment that logged in, navigated to the hold screen, typed the parcel identifier and pressed the confirm key.

For weeks it worked. Then the warehouse system displayed a new confirmation dialog on some parcels ("Parcel already staged for dispatch. Hold anyway?"). The script pressed the confirm key it always pressed, which on that dialog meant "No." The script reported success because the hold screen closed. Parcels the platform believed were on hold were dispatched with the failed carrier, while the platform rebooked them with the alternate carrier. The warehouse later found parcels with two active bookings.

| Item | Detail |
| :--- | :--- |
| Symptom | Interface automation reported success for actions that did not happen after the screen changed. |
| Expected behavior | Every automated interface action is verified by reading back the resulting state; unexpected screens stop the automation; failures route to humans within the case deadline. |
| Observed behavior | Success inferred from screen navigation; no read-back; no handling of unexpected dialogs. |
| Business exposure | Duplicate shipments, failed holds, wasted carrier capacity during a surge, warehouse rework. |
| Urgency | High. |
| Accountable decision-maker | Order exception workflow owner, with the S3 owner. |
| Recommended first action | Verify every hold by reading parcel status through the S3 read API; route unverified holds to warehouse staff. |
| Affected [Chapter 1](001-enterprise-agent-fleet-platform.md) components | X9 Tool Gateway; X5 Runtime Environment; S3 Warehouse Management; X10 Human Review and Approval. |

---

## 38.2 Diagnosis

### 38.2.1 What Interface Automation Is

Interface automation drives a system through the same screens a person uses. It ranges from scripted automation (fixed sequences of clicks and keystrokes, the traditional approach of robotic process automation) to model-driven automation (an agent that reads the screen and decides what to do, sometimes called computer use). Both share the core weakness: the screen is an interface designed for people, and it changes without notice to automation.

| Approach | Strength | Weakness |
| :--- | :--- | :--- |
| Scripted | Predictable, fast, cheap per action | Breaks silently on layout or flow changes |
| Model-driven | Adapts to small changes | Variable, slower, costly per action; can be misled by screen content |
| Either | Reaches systems with no API | Success must be verified independently |

### 38.2.2 Competing Causes

| Candidate cause | What it would mean | Distinguishing evidence | Where to get it |
| :--- | :--- | :--- | :--- |
| **No read-back verification** | Success was assumed from navigation. | Automation logs show no status check after action. | X5 session logs. |
| **Unhandled new dialog** | Screen flow changed; script did not detect it. | Screen recordings show new dialog. | X5 recordings. |
| **No change notice** | S3 team changed the screen without informing consumers. | S3 release notes. | S3 change log. |
| **No failure route** | Unverified actions had nowhere to go. | Workflow definition. | X2. |
| **Strategic gap** | No API for a critical function. | S3 roadmap. | S3 owner. |

### 38.2.3 Evidence Query

```sql
-- Holds the platform believed placed vs. parcel status read back from S3
SELECT h.case_id, h.parcel_id, h.reported_at,
       s.status AS s3_status_at_check,
       s.dispatched_at
FROM x9_ui_actions h
JOIN s3_parcel_status_snapshots s
  ON s.parcel_id = h.parcel_id
 AND s.captured_at BETWEEN h.reported_at AND h.reported_at + interval '15 minutes'
WHERE h.action = 'place_hold'
  AND h.reported_outcome = 'success'
  AND s.status <> 'on_hold'
ORDER BY h.reported_at DESC;
```

Each row is a hold reported as successful that the warehouse system does not show.

### 38.2.4 Why Human Handoff Alone Did Not Fit

> **Calculated expectation, illustrative, using assumptions A3 and A8 ([Chapter 1](001-enterprise-agent-fleet-platform.md), Table 1.10).** During the outage, 120 cases arrive per minute and 70% need rebooking, so about 84 parcels per minute need a hold before rebooking. If a warehouse clerk places a hold in about one minute, holding pace requires about 84 clerks at the terminal for the duration of the surge. At the baseline of 12 cases per minute, about 8.4 holds per minute are needed, which a small team can manage. The handling time is an illustrative assumption.

The arithmetic explains the original choice to automate: human handoff fits baseline volume, not the surge. It also shows what is at stake when automation fails silently in a surge: dozens of parcels per minute dispatched with the failed carrier. A hybrid is often right: human handoff at baseline, verified automation enabled for surges, and an API as the long-term answer.


---

## 38.3 Prescriptive Solution

### 38.3.1 Immediate Containment

1. Verify every hold through the S3 read API before the workflow proceeds to rebooking.
2. Route unverified holds to warehouse staff through X10, with the case deadline.
3. Identify parcels with double bookings and cancel the unneeded one ([Chapter 28](028-timeout-after-booking-retry.md) reconciliation).

### 38.3.2 Durable Fix: Decide the Interface, Then Verify Every Action

**Step 1: Decide which option fits.** The decision is made per function, not per system.

```mermaid
flowchart TD
    F["Critical function reachable<br/>only through a screen"] --> API{"Can the system owner<br/>build an API in an acceptable time?"}
    API -- "yes" --> BUILD["Build the API<br/>(interim: human or automation)"]
    API -- "no" --> VOL{"Volume and deadline<br/>exceed human capacity?"}
    VOL -- "no" --> HUM["Human handoff via X10,<br/>with structured task"]
    VOL -- "yes" --> RB{"Can the result be verified<br/>independently (read API,<br/>report, database view)?"}
    RB -- "yes" --> AUTO["Interface automation<br/>with read-back verification"]
    RB -- "no" --> RISK["Automation without verification:<br/>not acceptable for consequential actions.<br/>Escalate for API or human handling."]
```

**Figure 38.1 Choosing the interface.** Automation is acceptable only where the outcome can be verified independently.

| Option | Choose when | Cost profile |
| :--- | :--- | :--- |
| **Build an API** | The function is critical and long-lived; the owner can deliver | Higher upfront; lowest operational risk |
| **Human handoff** | Volume is within human capacity; deadlines allow | Labor cost; predictable; scales poorly in surges |
| **Interface automation with read-back** | Volume or deadlines exceed human capacity; verification possible; API not available soon | Moderate build; ongoing maintenance; needs monitoring |

**Step 2: If automating, follow these rules.**

1. **Verify every action by read-back.** After the action, read the resulting state through an independent channel (a read API, a report, a database view) and compare it with the intended state. Only a verified state counts as success.
2. **Recognize every screen.** The automation checks that each screen it sees matches an expected screen signature before acting. An unrecognized screen or dialog stops the automation and routes the case to a human. It never presses a key on a screen it does not recognize.
3. **Run in an isolated environment.** Sessions run in X5 with no network access other than the target system, with credentials scoped to the needed functions, and with recordings kept for diagnosis.
4. **Treat screen content as untrusted input.** For model-driven automation, text on the screen can contain instructions; it is handled like any untrusted content ([Chapter 50](050-carrier-email-cancel-order.md)).
5. **Wrap it as a tool.** The automation is exposed through X9 as a normal tool with a K2 contract: idempotency key, action ledger, structured result including verification outcome. The agent never drives the screen directly.
6. **Agree change notice with the system owner.** Screen changes are announced to automation owners, and a canary run against the new screen happens before production use.

### 38.3.3 Verification States

| Automation reports | Read-back shows | Outcome |
| :--- | :--- | :--- |
| Success | Intended state | Verified success |
| Success | Not the intended state | Failure; route to human; investigate automation |
| Failure | Intended state | Verified success (record discrepancy) |
| Failure | Not the intended state | Failure; retry if safe, else human |
| Stopped on unrecognized screen | Any | Route to human; capture screen for update |
| Read-back unavailable | — | Unknown ([Chapter 28](028-timeout-after-booking-retry.md)); case waits, escalates on deadline |

### 38.3.4 Additional Rules for Model-Driven Automation

When the automation is model-driven rather than scripted, three further rules apply.

| Rule | Reason |
| :--- | :--- |
| The model proposes each interface action; a deterministic controller checks it against an allow list of screens and controls before executing | Limits the model to the intended function, even if screen content tries to steer it |
| Text read from the screen is passed to the model as labeled untrusted content ([Chapter 50](050-carrier-email-cancel-order.md)) | Screens can show customer-entered text, including instructions |
| Each session has a step budget and a time budget ([Chapter 26](026-agent-loops-forty-tool-calls.md)) | Prevents wandering sessions on unexpected screens |

Model-driven automation tolerates small layout changes better than scripts, which reduces breakage. It does not remove the need for read-back verification, because adapting to a changed screen is not the same as doing the right thing on it.

### 38.3.5 Trade-offs

| Trade-off | Consequence | Mitigation |
| :--- | :--- | :--- |
| Read-back adds latency | Each action takes longer | Required for correctness; read APIs are usually fast |
| Strict screen recognition stops often | More human routing after screen changes | Change notice and canary reduce surprises |
| Automation maintenance | Ongoing effort | Track cost against API build; set an exit date |
| Human handoff in surges | Capacity limits | Surge staffing plans; prioritize by deadline |

### 38.3.6 Residual Risk

- Read-back channels can lag; verification must wait for the system's consistency window.
- Screen signatures can match a changed screen whose behavior changed; read-back catches the outcome.
- Model-driven automation may take unexpected paths; scope of credentials limits the damage.

### 38.3.7 Conditions That Would Change the Recommendation

| Condition | Changed recommendation |
| :--- | :--- |
| No independent read channel exists | Human handling for consequential actions; push for a read API first. |
| Function is low-consequence (adding a note) | Automation with screen recognition; verification by sampling. |
| System is being replaced within months | Human handoff or minimal automation; avoid investment. |

### 38.3.8 The Decision Leadership Must Make

1. **Decide per function** among API, human handoff and verified automation, with an exit date for automation.
2. **Fund the API** for critical functions with the system owner, rather than accepting automation as permanent.
3. **Prohibit unverified automation** of consequential actions.

---

## 38.4 Engineering Execution

### 38.4.1 Owners and Sequence

| Step | Work | Owner |
| :--- | :--- | :--- |
| 1 | Read-back verification for holds; human routing | Workflow team |
| 2 | Double-booking reconciliation | Workflow team; operations |
| 3 | Screen signature recognition; stop on unknown | Automation owner |
| 4 | Wrap automation as X9 tool with K2 contract | Platform team |
| 5 | Isolated X5 environment with scoped credentials and recordings | Platform team; security |
| 6 | Change notice and canary agreement | S3 owner with automation owner |
| 7 | API build plan for hold function | S3 owner |

### 38.4.2 Automation Tool Contract

```yaml
# K2 contract: interface automation wrapped as a tool
tool: warehouse.place_hold
implementation: ui_automation
environment: x5-ui-sandbox
network_allow: [s3-terminal-host]
credential: vault://x5/s3-hold-operator          # hold function only
idempotency:
  key_template: "hold:{case_id}:{parcel_id}"
verification:
  method: read_api
  read_tool: warehouse.get_parcel_status
  expect: {status: on_hold}
  consistency_wait_seconds: 20
  max_checks: 3
screens:
  signatures_version: 12
  on_unrecognized: stop_and_route_human
recording: retain_days_30
fallback: human_task_queue:warehouse-holds
exit_plan: "replace with S3 hold API (planned)"
```

### 38.4.3 Screen Recognition and Verified Action

```python
"""Interface automation step with screen recognition and read-back."""
import time


class UnrecognizedScreen(Exception):
    pass


def expect_screen(session, signatures, expected_name):
    observed = session.capture()
    name = signatures.match(observed)
    if name != expected_name:
        session.save_evidence(observed)
        raise UnrecognizedScreen(f"expected {expected_name}, saw {name or 'unknown'}")
    return observed


def place_hold(session, signatures, parcel_id, read_status, wait_s=20, checks=3):
    expect_screen(session, signatures, "hold_entry")
    session.type_field("parcel", parcel_id)
    session.press("submit")
    screen = signatures.match(session.capture())
    if screen == "hold_confirm_dialog":
        session.press_labeled("Yes, hold")          # pressed by label, not by position
    elif screen != "hold_entry_done":
        session.save_evidence(session.capture())
        raise UnrecognizedScreen(f"unexpected screen after submit: {screen or 'unknown'}")
    for _ in range(checks):
        time.sleep(wait_s)
        status = read_status(parcel_id)
        if status == "on_hold":
            return {"outcome": "verified_success"}
    return {"outcome": "unverified", "last_status": status}
```

Pressing controls by label rather than position, and matching every screen to a known signature, would have stopped the incident's automation at the new dialog.

### 38.4.4 Rollout Controls and Recovery

```mermaid
sequenceDiagram
    autonumber
    participant S3O as S3 owner
    participant AO as Automation owner
    participant X5 as X5 canary session
    participant X9 as X9 tool

    S3O->>AO: notice of screen change (date, screens)
    AO->>AO: update signatures and flows
    AO->>X5: canary run against test environment
    X5-->>AO: verified results on sample parcels
    AO->>X9: release new signatures version
    X9->>X9: production runs with read-back
```

**Figure 38.2 Screen change process.** Signatures are updated and canaried before the change reaches production.

| Control | Setting |
| :--- | :--- |
| Unverified outcomes | Treated as failures; routed to human queue |
| Unrecognized screens | Stop and route; evidence captured |
| Automation success rate | Monitored by verified outcomes, not self-reports |
| Exit plan | Reviewed quarterly against API delivery |

### 38.4.5 Tracking the Cost of Not Having an API

Interface automation tends to become permanent because its costs are spread out. The workflow owner keeps a simple ledger to support the API decision.

| Cost item | Measure | Example source |
| :--- | :--- | :--- |
| Automation maintenance | Engineering hours per month on signatures and flows | Team time tracking |
| Screen-change incidents | Count and impact | Incident records |
| Human fallback volume | Cases routed to humans due to unverified or stopped automation | X10 metrics |
| Latency cost | Extra minutes per case from screen sessions and verification waits | X2 step durations |
| Surge risk | Share of surge volume depending on automation | Capacity plan |

When the ledger's annual cost approaches the estimated cost of the API, the case for the system owner to build it is made with numbers rather than complaints.

### 38.4.6 Runbook: Verified Failure Rate Rising

| Step | Action |
| :--- | :--- |
| 1 | Check unrecognized-screen events and saved evidence for a screen change |
| 2 | Contact the S3 owner to confirm any release |
| 3 | If a change is confirmed, pause automation for affected flows and route to humans |
| 4 | Update signatures, canary in the test environment, release |
| 5 | Reconcile any actions taken during the failure period against S3 state |


---

## 38.5 Verification

### 38.5.1 Reproducible Test

1. **Unexpected dialog:** in a test copy of the screen flow, insert a new dialog; the automation must stop and route, not press a key.
2. **Silent failure:** make the hold screen close without placing the hold; read-back must detect it.
3. **Read-back delay:** delay status updates within the consistency window; verification must wait and succeed.
4. **Isolation:** attempt network access from the X5 session to a non-allowed host; it must fail.

### 38.5.2 Acceptance Criteria

| Criterion | Threshold |
| :--- | :--- |
| Automated actions with read-back verification | 100% |
| Actions reported successful but not verified | Zero counted as success |
| Unrecognized screens acted upon | Zero |
| Verified failure rate | Below agreed target |
| Failures routed to humans within case deadline | 100% |

### 38.5.3 Sign-Off Evidence

- Test results for dialog, silent failure, delay and isolation.
- Verified outcome dashboard.
- S3 change-notice agreement and API plan.

### 38.5.4 Post-Release Monitoring

| Signal | Alert |
| :--- | :--- |
| Verified failure rate | Above target |
| Unrecognized screen stops | Any spike (screen change) |
| Human queue for holds | Above capacity plan |
| Discrepancies between automation report and read-back | Any |

---

## 38.6 Leadership Directive

> **Directive: if a system has only a screen, choose deliberately among an API, a human, or verified automation, and never count an automated action as done until the system confirms it.**
>
> **Owner:** Order exception workflow owner, with the S3 owner.
>
> **Deliver:** read-back verification and human routing now; screen recognition, tool wrapping with isolation, change notice and canary within one release cycle; an API plan for the hold function with a date.
>
> **Evidence to bring to review:** verified outcome rates, unrecognized-screen events, and the API plan.
>
> **Escalate immediately if:** any unverified action is counted as success; the human queue cannot meet deadlines; or the API plan slips beyond its agreed date.
