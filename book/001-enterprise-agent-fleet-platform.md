# Chapter 1. The Enterprise Agent Fleet Platform

> **How to read this chapter.** Every later chapter refers back to the components, contracts, assumptions, and measures defined here. Component identifiers (F1–F8, X1–X10), external systems (S1–S9), contracts (K1–K8), and workload assumptions (A1–A12) are fixed in this chapter and do not change meaning anywhere in the book. If you consult a later chapter during an incident, the one-line definitions in Table 1.3 (components) and Table 1.7 (contracts) are enough to follow it.

---

## 1.1 A Delayed Order Puts a Commitment at Risk

> **Illustrative incident.** The following case is constructed to show how the platform works. It describes no specific organization, customer, or event, and its timestamps are illustrative.

At 06:10 a customer order is sitting at an origin warehouse waiting for collection. The order carries a promised delivery date that the business has confirmed to the customer in writing: delivery by 18:00 the following day. The order management system (S1) records that promise as a *customer commitment*, and the customer has chosen the delivery date because they need the goods for a scheduled installation.

At 06:12 the primary carrier's event feed (S9) publishes a *missed pickup* event for the shipment. Nothing has gone wrong yet from the customer's point of view. But if no one acts, the shipment will be collected on the next scheduled pickup, the following morning, and the commitment will be broken.

This is an **order exception**: an event that puts a customer commitment at risk and requires a decision. A mid-sized retail or distribution business can see thousands of them a day. Most are routine. Some are expensive. A few are politically sensitive because the customer is large, the order is late already, or the remedy involves money. The work of resolving them used to belong to an operations team that read carrier events, checked the order, consulted policy, chose a remedy, and updated three or four systems by hand.

The platform described in this chapter resolves order exceptions with a combination of deterministic workflow, bounded AI agents, and human approval. We will follow this one case through eight named stages. Later chapters refer to these stages by name.

| Stage | What happens to the delayed order | Component that acts | Authoritative state after the stage |
| :--- | :--- | :--- | :--- |
| 1. Detect | The missed-pickup event is received, validated, deduplicated, and turned into a case with a deadline and a priority. | X1 Event Ingress and Admission Control | Case record created (K1) in the orchestrator (X2). |
| 2. Gather evidence | The agent reads the order, the shipment status, the warehouse state, and the customer's case history. | X3 Agent Runtime with X9 Tool Gateway and X7 Context and Retrieval Service | Evidence references stored on the case; no external system changed. |
| 3. Look up policy | The agent retrieves the service-recovery policy effective on the order date and the tenant's authority limits. | X7 Context and Retrieval Service; F2 Policy Decision Service | Policy version recorded on the case. |
| 4. Decide | The agent proposes a remedy: rebook with the alternate carrier on an express service and offer a goodwill credit. | X4 Agent Harness executed by X3; model calls through X6 | Proposed decision recorded (K3), not yet committed. |
| 5. Approve | The policy service finds the credit above the automatic limit and requires approval. An approver reviews and approves. | F2 Policy Decision Service; X10 Human Review and Approval Service | Approval recorded (K8) with expiry. |
| 6. Execute | The booking is placed with the alternate carrier, the credit is issued, and the customer is notified. | X9 Tool Gateway calling S2, S6, S5 | **External commitments exist** in S2 and S6. |
| 7. Confirm in system of record | The promised date in S1 is confirmed or updated, the booking reference is attached to the order, and the platform reconciles what it believes against what S1, S2, and S6 report. | X9 Tool Gateway; X2 reconciliation step | S1 reflects the true commitment. |
| 8. Close and learn | The case closes. Its outcome feeds evaluation labels, cost attribution, and the decision record ledger. | F4, F6, F7, F5 | Decision record finalized; outcome label scheduled. |

At 06:31 the alternate carrier accepts a booking for an evening collection with next-day express delivery. At 06:33 the goodwill credit posts. At 06:34 the customer receives a message that the delivery date stands. At 06:35 the order in S1 shows the new booking reference and an unchanged promised date.

The question this book keeps asking is not *did the agent say it fixed the problem?* It is: **how do we know the customer's commitment was actually kept?** The answer is never in the agent's transcript. It is in S1, which shows the promised date and the booking reference; in S2, which shows exactly one accepted booking; in S6, which shows exactly one credit of the approved amount; and, the following evening, in the carrier's proof-of-delivery event. Stage 8 does not close the loop. The proof-of-delivery event does. That delay between decision and verified outcome shapes evaluation ([Chapter 43](043-steps-pass-case-fails.md)), release engineering ([Chapter 92](092-canary-healthy-outcomes-days-later.md)), and value measurement ([Chapter 102](102-is-the-agent-fleet-worth-it.md)).

---

## 1.2 Purpose and Boundaries

### 1.2.1 Business Outcomes

The platform exists to produce four business outcomes. Each is measurable in a system the platform does not own.

1. **Commitments kept or remedied within deadline.** A customer commitment at risk is either preserved or replaced by a policy-compliant remedy before its deadline.
2. **Policy-compliant remedies.** Every remedy is within the policy in force on the relevant date and within the authority of whoever, or whatever, approved it.
3. **Truthful records.** After resolution, the order management system (S1), carrier records (S2), and payment records (S6) agree with each other and with what the customer was told.
4. **Bounded cost per resolution.** The full cost of a correct resolution, including model usage, tool calls, compute, human review, and later remediation, stays within an agreed band.

### 1.2.2 Users

| User | What they do with the platform | What they must never have to do |
| :--- | :--- | :--- |
| Customer service representative | Initiates cases on a customer's behalf, sees status, answers customer questions with the case's evidence. | Re-enter data the platform already holds, or approve actions outside their authority. |
| Operations manager | Monitors exception volume, backlog, and deadline attainment; adjusts priorities during disruptions. | Discover a backlog from customer complaints. |
| Approver | Reviews proposed remedies above automatic authority and approves, modifies, or rejects them. | Approve without seeing the evidence, policy, and cost of the proposal. |
| Customer (indirect) | Receives notifications and remedies. | Receive contradictory messages, duplicate messages, or remedies that are later reversed. |
| Auditor and risk officer (indirect) | Reconstructs decisions after the fact. | Rely on engineers' recollection. |

### 1.2.3 External Systems

The platform orchestrates systems that other teams own. Table 1.1 records what each is authoritative for. The platform never treats its own copy of this information as more authoritative than the system that owns it ([Chapter 7](007-memory-disagrees-with-order-system.md)).

**Table 1.1 External systems and their authority**

| ID | External system | Authoritative for | Typical platform interaction |
| :--- | :--- | :--- | :--- |
| S1 | Order management system | Orders, promised dates, customer commitments | Read order; conditionally update promised date and shipment references. |
| S2 | Carrier APIs (primary and alternate carriers) | Bookings, shipment status, labels, proof of delivery | Read status; request quotes; create and cancel bookings. |
| S3 | Warehouse management system | Inventory, picks, allocations, dock schedules | Read inventory and pick status; request reallocation. |
| S4 | Customer case system | Customer interaction history | Read history; append case notes. |
| S5 | Customer notification service | Outbound customer messages | Send templated or drafted messages. |
| S6 | Payments and credits service | Refunds and goodwill credits | Issue credits and refunds; read status. |
| S7 | Policy document repository | Published service-recovery, returns, and credit policies | Read effective policies. |
| S8 | Returns management system | Return authorizations and dispositions | Create and update return authorizations. |
| S9 | Carrier event feed | Asynchronous shipment events | Receive events. |

### 1.2.4 Team Responsibilities

Four groups share responsibility for the platform. The boundary between them is the single most common source of confusion in production incidents, so this book names the owner in every leadership directive.

- **Platform team.** Owns the shared services F1–F8 and X1–X10, their contracts (K1–K8), their service objectives, and their capacity. Does not own the business logic of any workflow.
- **Workflow teams.** Each owns one or more workflows: the workflow definition run by X2, the harness content in X4 (instructions, context recipes, output schemas), the domain tool contracts it registers with X9, its evaluation sets in F4, and business acceptance of its outcomes.
- **Operations team.** Owns on-call response, incident command, capacity planning, recovery drills, and the operational runbooks for both platform and workflows. In smaller organizations, this is the platform team wearing a second hat; the responsibilities still need names.
- **Risk and compliance.** Owns authority limits (encoded in F2), risk tiering of agents (recorded in F1), audit requirements (met by F6), and approval of high-risk releases.

### 1.2.5 Returns: The Reuse Test

A platform that serves one workflow is an application with ambitions. To test which capabilities are genuinely reusable, the book introduces a second workflow, **returns resolution**, with different triggers, policies, authority limits, and acceptance criteria.

**Table 1.2 Delay and returns workflows compared**

| Dimension | Order exception resolution | Returns resolution |
| :--- | :--- | :--- |
| Trigger | Carrier, warehouse, or monitoring event (machine-initiated) | Customer or representative request (human-initiated) |
| Deadline | Customer commitment date, often hours away | Policy service level, typically days |
| Primary evidence | Shipment status, order, inventory, carrier options | Purchase record, return reason, item condition, customer history |
| Policy | Service-recovery and goodwill-credit policy | Returns eligibility, refund, and restocking policy |
| Irreversible actions | Carrier booking, credit issuance, customer notification | Refund issuance, return label creation, disposition |
| Authority limit example | Goodwill credit above a tenant-defined amount requires approval | Refund without item return requires approval |
| System of record for the outcome | S1 order and S2 booking | S8 return authorization and S6 refund |
| Acceptance criterion | Exactly one booking; S1 commitment correct; credit within policy | Refund equals policy amount; S8 disposition consistent with item received |
| Fraud exposure | Low | Material (return abuse) |

The comparison sorts capabilities into two groups:

- **Reusable without modification:** durable orchestration (X2), the agent runtime (X3), the runtime environment (X5), the model gateway (X6), the tool gateway (X9) and its contract model (K2), the policy decision service (F2) and its contract model (K4), human approval (X10, K8), evaluation infrastructure (F4), telemetry (F5), the decision ledger (F6), cost metering (F7), and tenancy and identity (F8).
- **Workflow-specific:** harness content (instructions, context recipes, schemas), retrieval corpora, domain tool adapters, evaluation sets and judges, policy rules (not the policy engine), and business acceptance criteria.

[Chapter 6](006-returns-team-own-platform.md) uses this division to resolve the question of whether the returns team should build its own platform.

---

## 1.3 The Starting Implementation: A Deterministic Workflow

The mature architecture in section 1.4 is not where an organization should start. It is where the challenges in this book lead. The book starts from a deterministic workflow, **Stage 0**, and adds capability only when a challenge justifies it.

In Stage 0, rules choose the remedy. A model is used for one task: drafting the customer notification from a template and the case facts, which a rule then validates for required content before sending. Everything else is deterministic code calling the same tools the mature platform will use.

```mermaid
flowchart TD
    E["S9 carrier event:<br/>missed pickup"] --> V{"X1: valid,<br/>new, in scope?"}
    V -- "no" --> Q["Quarantine and<br/>alert operations"]
    V -- "yes" --> C["X2: create case<br/>(K1: tenant, order, priority, deadline)"]
    C --> G["Gather evidence via X9:<br/>S1 order, S2 status, S3 inventory"]
    G --> R{"Rule table:<br/>can the commitment<br/>still be met?"}
    R -- "same carrier<br/>later pickup in time" --> A1["Reschedule pickup with S2"]
    R -- "alternate carrier<br/>meets deadline" --> A2["Quote and book<br/>alternate carrier (S2)"]
    R -- "no carrier option<br/>meets deadline" --> A3["Propose new date<br/>and credit per policy table"]
    R -- "no rule matches" --> H["Route to human<br/>work queue (X10)"]
    A3 --> P{"Credit above<br/>automatic limit?"}
    P -- "yes" --> AP["X10 approval"]
    P -- "no" --> X["Execute commits via X9"]
    AP --> X
    A1 --> X
    A2 --> X
    X --> N["Model drafts notification;<br/>rule validates required fields"]
    N --> S5["Send via S5"]
    S5 --> U["Confirm commitment in S1<br/>and reconcile S2, S6"]
    H --> U
    U --> CL["Close case;<br/>record outcome"]
```

**Figure 1.1 Stage 0: the deterministic order exception workflow**

Starting here has three advantages that persist after autonomy is added.

1. **Auditable behavior.** Every remedy can be explained by a rule and a policy version.
2. **An evaluation baseline.** Before any agent is trusted with a decision, the rules' correct-resolution rate and cost per resolution are known. [Chapter 2](002-demo-agent-replace-workflow.md) uses this baseline to decide where an agent earns its place.
3. **A fallback path.** When every model route is degraded, the platform can fall back to Stage 0 behavior for the cases its rules cover and route the rest to humans. [Chapter 80](080-every-model-provider-degraded.md) depends on this path still existing.

Stage 0 also has well-known limits. Rule tables grow with every new exception type. Evidence arrives as unstructured text: carrier free-text remarks, warehouse notes, customer messages. The long tail of exception types falls through to the human queue. The proportion of cases the rules cannot resolve is the workload that justifies bounded autonomy, and measuring it is the first task in [Chapter 2](002-demo-agent-replace-workflow.md).

---

## 1.4 Reference Architecture

### 1.4.1 Two Planes

The mature platform separates two concerns that are easy to conflate.

- **Fleet management** decides *which* agent and workflow versions run, *where* they run, *for which tenants*, *under what limits*, and *at what cost*. It operates across many workflows and over days and months.
- **Workflow execution** runs *one case* from detection to confirmed outcome. It operates within one workflow and over seconds to days.

The **fleet plane** (F1–F8) implements fleet management. The **execution plane** (X1–X10) implements workflow execution. The planes meet at versioned configuration (the fleet plane publishes behavior bundles that the execution plane loads), at policy decisions (the execution plane asks, the fleet plane answers), and at telemetry (the execution plane emits, the fleet plane stores and evaluates).

**Table 1.3 Platform components**

| ID | Component | Plane | Responsibility | Owner |
| :--- | :--- | :--- | :--- | :--- |
| F1 | Agent Registry and Catalog | Fleet | Inventory of agent and workflow definitions, owners, risk tier, approved bundle versions, retirement state. | Platform team (records); risk and compliance (risk tier). |
| F2 | Policy Decision Service | Fleet | Evaluates business rules and authority limits outside the model; returns *allow*, *deny*, or *require approval* with reasons. | Platform team (engine); risk and compliance with workflow teams (rules). |
| F3 | Release and Configuration Service | Fleet | Versions and rolls out behavior bundles by tenant, priority, and region; supports canary and rollback. | Platform team. |
| F4 | Evaluation Service | Fleet | Runs offline evaluation, pre-release gates, and online monitoring; stores evaluation sets and judge configurations. | Platform team (service); workflow teams (sets, judges). |
| F5 | Telemetry and Trace Store | Fleet | Stores traces, metrics, and logs correlated by case, tenant, workflow, and bundle version. | Platform team. |
| F6 | Decision Record Ledger | Fleet | Append-only store of consequential decisions with evidence, policy and bundle versions, approver, and commit references. | Platform team (service); risk and compliance (retention). |
| F7 | Cost Metering and Attribution | Fleet | Attributes model, tool, compute, and human-review cost to case, tenant, workflow, and bundle. | Platform team with finance. |
| F8 | Tenant and Identity Service | Fleet | Tenant registry, isolation tier, quotas, priority classes, regions, workload identities, and delegated user authority. | Platform team. |
| X1 | Event Ingress and Admission Control | Execution | Receives events and requests; validates, deduplicates, and classifies them; applies admission control and priority. | Platform team. |
| X2 | Workflow Orchestrator | Execution | Executes workflow definitions durably; owns workflow state, timers, retries, and compensation. | Platform team (engine); workflow teams (definitions). |
| X3 | Agent Runtime | Execution | Executes agent steps defined by a harness: model calls, tool dispatch, budgets, and checkpoints to X2. | Platform team. |
| X4 | Agent Harness | Execution | Task-specific package that turns a model into an agent: instructions, context recipe, tool declarations, output schemas, guardrails, stop conditions. | Workflow teams (content); platform team (format). |
| X5 | Runtime Environment | Execution | Compute, sandboxing, network egress, secrets, and region for X3 and X4. | Platform team. |
| X6 | Model Gateway and Router | Execution | Provider abstraction, routing, fallback, rate limiting, caching, and token accounting. | Platform team. |
| X7 | Context and Retrieval Service | Execution | Assembles enterprise context; permission-aware, effective-dated retrieval over policies, documents, and history. | Platform team (service); workflow teams (corpora). |
| X8 | Memory Service | Execution | Scoped case memory and long-lived learned memory with provenance and retention. | Platform team. |
| X9 | Tool Gateway | Execution | Registry and mediation of tool calls: authorization, idempotency, quotas, timeouts, and audit. | Platform team (gateway); workflow teams and system owners (adapters). |
| X10 | Human Review and Approval Service | Execution | Review queues, approval routing, service levels, expiry, and reviewer tooling. | Platform team (service); operations (staffing). |

### 1.4.2 The Labeled Reference Architecture

```mermaid
flowchart LR
    subgraph EXT_IN["Event sources"]
        S9["S9 Carrier event feed"]
        UI["Representative and<br/>customer channels"]
    end

    subgraph FLEET["Fleet plane (control)"]
        direction TB
        F1["F1 Agent Registry<br/>and Catalog"]
        F2["F2 Policy Decision<br/>Service"]
        F3["F3 Release and<br/>Configuration Service"]
        F4["F4 Evaluation<br/>Service"]
        F5["F5 Telemetry and<br/>Trace Store"]
        F6["F6 Decision Record<br/>Ledger"]
        F7["F7 Cost Metering<br/>and Attribution"]
        F8["F8 Tenant and<br/>Identity Service"]
    end

    subgraph EXEC["Execution plane (per region)"]
        direction TB
        X1["X1 Event Ingress and<br/>Admission Control"]
        X2["X2 Workflow Orchestrator<br/>(authoritative workflow state)"]
        subgraph X5["X5 Runtime Environment (sandbox, egress, secrets)"]
            X3["X3 Agent Runtime"]
            X4["X4 Agent Harness"]
        end
        X6["X6 Model Gateway<br/>and Router"]
        X7["X7 Context and<br/>Retrieval Service"]
        X8["X8 Memory Service"]
        X9["X9 Tool Gateway"]
        X10["X10 Human Review and<br/>Approval Service"]
    end

    subgraph PROV["Model providers"]
        M1["Primary model route"]
        M2["Fallback model route"]
    end

    subgraph SOR["Enterprise systems (systems of record)"]
        S1["S1 Order management"]
        S2["S2 Carrier APIs"]
        S3["S3 Warehouse management"]
        S4["S4 Customer case system"]
        S5["S5 Notification service"]
        S6["S6 Payments and credits"]
        S7["S7 Policy repository"]
        S8["S8 Returns management"]
    end

    S9 --> X1
    UI --> X1
    X1 --> X2
    X2 <--> X3
    X3 --- X4
    X3 --> X6
    X6 --> M1
    X6 -.->|"fallback"| M2
    X3 --> X7
    X3 --> X8
    X3 --> X9
    X2 --> X9
    X2 <--> X10
    X7 --> S7
    X7 --> S4
    X9 --> S1
    X9 --> S2
    X9 --> S3
    X9 --> S5
    X9 --> S6
    X9 --> S8

    X9 -->|"authorize action"| F2
    X10 -->|"approval rules"| F2
    F3 -.->|"behavior bundles"| X2
    F3 -.->|"behavior bundles"| X4
    F3 -.->|"routes"| X6
    F8 -.->|"identity, quotas"| X1
    F8 -.->|"credentials"| X9
    X2 -.->|"traces"| F5
    X3 -.->|"traces"| F5
    X9 -.->|"decisions, commits"| F6
    X6 -.->|"usage"| F7
    F5 -.-> F4
    F1 -.-> F3
```

**Figure 1.2 Reference architecture of the Enterprise Agent Fleet Platform.** Solid arrows are request paths in the execution of a case. Dotted arrows are configuration, telemetry, and record flows between the planes. X5 encloses the agent runtime and harness to show that the runtime environment bounds what they can reach.

Three trust boundaries matter in this figure:

1. **The runtime environment boundary (X5).** Code and model output inside it are treated as untrusted with respect to the enterprise systems. Nothing inside X5 holds credentials to S1–S8; it asks X9.
2. **The tool gateway boundary (X9).** Every call to an enterprise system crosses X9, which authenticates the principal, checks authorization with F2, applies idempotency and quotas, and writes audit records. [Chapter 37](037-every-team-own-connector.md) explains why this boundary must be the only path.
3. **The provider boundary (X6).** Data leaving for a model provider crosses X6, which enforces data-handling class, residency, and tenant routing ([Chapter 53](053-data-outside-region.md)).

### 1.4.3 Fleet Management Versus Workflow Execution

**Table 1.4 Questions each plane answers**

| Question | Answered by | Time scale |
| :--- | :--- | :--- |
| Which bundle version does Tenant A's P1 traffic in region one use today? | F3, F1 | Days |
| Is this agent approved for production at its risk tier? | F1 (with risk and compliance) | Weeks |
| May this case issue this credit without approval? | F2, at execution time | Milliseconds |
| What did this case do, and why? | F5 (operational), F6 (evidentiary) | Seconds to years |
| What did resolutions cost last week by tenant? | F7 | Days |
| What is the next step for this case? | X2 | Milliseconds |
| What should the agent propose, given this evidence? | X3 executing X4 via X6 | Seconds |
| Has the carrier accepted the booking? | X9 querying S2 | Seconds |

A common failure is to let execution-plane components make fleet-plane decisions implicitly: for example, a harness that hard-codes a model version (defeating F3 and [Chapter 21](021-provider-updated-model.md)), or a tool adapter that embeds an authority limit (defeating F2 and [Chapter 3](003-credit-nobody-authorized.md)). The rule is simple. **Anything that should differ by tenant, region, risk tier, or release stage belongs to the fleet plane and is loaded at execution time.**

---

## 1.5 Agent Harness, Agent Runtime, and Runtime Environment

Three terms recur throughout the book and are used inconsistently in the industry. This book uses them precisely.

**Agent harness (X4).** The task-specific package that turns a general model into an agent for one job. A harness contains:

- the instructions (system prompt and task framing);
- the **context recipe**: which facts to retrieve, from where, in what priority, under what token budget;
- the **tool declarations** the agent may call, by reference to tool contracts (K2) registered in X9;
- the **output schemas** the agent must produce, including the decision record fields (K3);
- **guardrails**: input and output checks that run before and after model calls;
- **stop conditions and budgets**: maximum steps, tokens, wall-clock time, and the escalation behavior when any is exhausted.

A harness is data and configuration, versioned as part of a behavior bundle in F3. It is owned by a workflow team.

**Agent runtime (X3).** The execution engine that runs harnesses. It assembles context according to the recipe, calls models through X6, validates outputs against schemas, dispatches tool calls through X9, enforces budgets, and checkpoints progress to the orchestrator so that a crash does not repeat completed work ([Chapter 29](029-worker-crash-case-started-over.md)). The runtime is the same for every workflow. It is owned by the platform team.

**Runtime environment (X5).** The infrastructure in which the runtime executes: compute, isolation sandbox, network egress policy, secret delivery, and region. The runtime environment determines what the runtime *can* reach, independent of what the harness *asks* to reach. It is owned by the platform team.

```mermaid
flowchart TB
    subgraph ENV["X5 Runtime Environment: region, sandbox, egress allowlist, no enterprise credentials"]
        subgraph RT["X3 Agent Runtime (platform-owned, same for all workflows)"]
            LOOP["Step loop:<br/>assemble context → call model →<br/>validate output → dispatch tool →<br/>check budget → checkpoint"]
            BUD["Budget enforcer:<br/>steps, tokens, time"]
            VAL["Schema validator"]
        end
        subgraph HN["X4 Agent Harness (workflow-owned, versioned in F3)"]
            INS["Instructions"]
            REC["Context recipe"]
            TD["Tool declarations<br/>(references to K2)"]
            OS["Output schemas<br/>(K3 fields)"]
            GR["Guardrails"]
            SC["Stop conditions<br/>and escalation"]
        end
    end
    HN -->|"loaded by"| RT
    LOOP -->|"model calls"| X6["X6 Model Gateway"]
    LOOP -->|"context requests"| X7["X7 Context and Retrieval"]
    LOOP -->|"memory reads and writes"| X8["X8 Memory Service"]
    LOOP -->|"tool calls"| X9["X9 Tool Gateway"]
    LOOP -->|"checkpoints, results"| X2["X2 Workflow Orchestrator"]
```

**Figure 1.3 Layers of agent execution.** The harness declares; the runtime enforces; the environment constrains.

The distinction has practical consequences that later chapters rely on:

- A harness change (new instructions, a new tool declaration) is a *workflow release* and goes through the workflow team's evaluation gate ([Chapter 20](020-prompt-edit-broke-forty.md)). A runtime change is a *platform release* and must be qualified across every workflow ([Chapter 96](096-platform-upgrade-every-team-retests.md)).
- A harness can declare a tool that the runtime environment cannot reach; the call fails closed. This is deliberate. The environment, not the harness, is the security boundary ([Chapter 55](055-sandbox-reached-internal-network.md)).
- A framework adopted to build agents usually spans harness and runtime. [Chapter 9](009-framework-upgrade-broke-production.md) explains how to keep the boundary in the organization's own contracts so a framework upgrade cannot change both at once.

---

## 1.6 End-to-End Sequence

Figure 1.4 follows the delayed order from section 1.1 through the mature platform. It shows the case at Stage 1 maturity: one agent proposing remedies within policy-enforced authority limits. Specialist agents (Stage 2) would replace the single agent box with a coordinated set, without changing any other participant.

```mermaid
sequenceDiagram
    autonumber
    participant S9 as S9 Carrier event feed
    participant X1 as X1 Ingress and Admission
    participant X2 as X2 Orchestrator
    participant X3 as X3 Runtime (X4 harness)
    participant X6 as X6 Model Gateway
    participant X7 as X7 Context and Retrieval
    participant X9 as X9 Tool Gateway
    participant F2 as F2 Policy Decision
    participant X10 as X10 Approval
    participant S1 as S1 Order management
    participant S2 as S2 Carrier APIs
    participant S6 as S6 Payments and credits
    participant S5 as S5 Notification
    participant F6 as F6 Decision Ledger

    Note over S9,X1: Stage 1: Detect
    S9->>X1: missed_pickup(shipment, event_id)
    X1->>X1: validate schema and plausibility, dedupe on event_id
    X1->>X2: start case (K1: tenant, order, P1, deadline)
    X2-->>X1: case_id (idempotent on event_id)

    Note over X2,X9: Stage 2: Gather evidence
    X2->>X3: run step "propose_remedy" (bundle version pinned)
    X3->>X9: get_order(order_id)
    X9->>S1: read order (as tenant principal)
    S1-->>X9: order, promised date, version v17
    X3->>X9: get_shipment_status, get_inventory
    X9-->>X3: status: pickup missed, goods staged

    Note over X3,X7: Stage 3: Look up policy
    X3->>X7: retrieve policy (tenant, effective on order date)
    X7-->>X3: service-recovery policy clauses (version, effective dates)
    X3->>X9: quote_alternate_carriers(origin, dest, deadline)
    X9->>S2: rate quotes
    S2-->>X9: options with validity windows
    X9-->>X3: options

    Note over X3,X6: Stage 4: Decide
    X3->>X6: model call (K5: route, budget, schema)
    X6-->>X3: proposal: express rebook + goodwill credit
    X3->>X3: validate schema, evidence references, budget
    X3-->>X2: proposed decision (K3 draft)

    Note over X2,X10: Stage 5: Approve
    X2->>F2: evaluate(actions, tenant, amounts)
    F2-->>X2: booking allow, credit require_approval (limit exceeded)
    X2->>X10: approval request (K8: evidence, quote expiry)
    X10-->>X2: approved by approver (expires with quote)

    Note over X2,S5: Stage 6: Execute (external commitment)
    X2->>X9: book_shipment(idempotency_key = case_id + action_seq)
    X9->>F2: authorize(principal, action, amount)
    F2-->>X9: allow
    X9->>S2: create booking (idempotency key)
    S2-->>X9: booking accepted (reference)
    X2->>X9: issue_credit(idempotency_key)
    X9->>S6: credit (idempotency key)
    S6-->>X9: credit posted
    X2->>X9: notify_customer(idempotency_key)
    X9->>S5: send message
    X9-->>F6: commit records (booking, credit, message)

    Note over X2,S1: Stage 7: Confirm in system of record
    X2->>X9: update_order(order_id, booking ref, if_version = v17)
    X9->>S1: conditional update
    S1-->>X9: updated to v18
    X2->>X9: reconcile(S1, S2, S6)
    X9-->>X2: one booking, one credit, commitment consistent

    Note over X2,F6: Stage 8: Close and learn
    X2->>F6: finalize decision record (K3)
    X2->>X2: schedule outcome check at proof-of-delivery deadline
```

**Figure 1.4 End-to-end sequence for the delayed order**

Three places in this sequence carry most of the risk, and most of the later chapters return to one of them.

1. **The policy decision (steps after "evaluate" and "authorize").** Authority is decided by F2, not by the model's proposal. The check happens twice: once when the decision is proposed, so the orchestrator can route to approval, and again at the tool gateway immediately before commit, so a stale or manipulated decision cannot bypass it (Chapters [3](003-credit-nobody-authorized.md), [50](050-carrier-email-cancel-order.md), [59](059-customer-talked-into-full-refund.md)).
2. **The approval wait.** The orchestrator holds the case durably while the approval is pending, with a timer bound to the quote's validity window. If the quote expires, the approval expires with it ([Chapter 35](035-approval-after-offer-expired.md)). During a surge, this wait becomes the dominant contributor to resolution time ([Chapter 72](072-approval-queue-eight-hundred.md)).
3. **The external commitment.** At "create booking," something becomes true outside the platform that the platform cannot simply undo. Every call of this kind carries an idempotency key and has a defined reconciliation query, so that an ambiguous outcome can be resolved by asking the system of record rather than by guessing ([Chapter 28](028-timeout-after-booking-retry.md)).

---

## 1.7 State, Policy, and Commitment Points

### 1.7.1 Where State Lives

**Table 1.5 Authoritative locations of state**

| State | Authoritative location | Who may write | Copies elsewhere | Reconciliation rule |
| :--- | :--- | :--- | :--- | :--- |
| Case lifecycle (opened, awaiting approval, executing, closed) | X2 Workflow Orchestrator | X2 only | F5 traces, X10 queue view | X10 and dashboards derive from X2; never the reverse. |
| Workflow progress (completed steps, timers, retries) | X2 Workflow Orchestrator | X2 only | None | Recovery replays from X2 history (Chapters [29](029-worker-crash-case-started-over.md), [78](078-region-down-in-flight-cases.md)). |
| Agent working state within a step | X3 Agent Runtime, checkpointed to X2 | X3 | None | Discarded on step failure; the step restarts from its last checkpoint. |
| Case memory and learned memory | X8 Memory Service | X3 via memory write policy | Retrieval index (X7) | Memory is advisory; never authoritative for business facts ([Chapter 7](007-memory-disagrees-with-order-system.md)). |
| Order and customer commitment | S1 Order management | S1's own logic; platform via conditional update | Case evidence snapshot | Re-read S1 before every commit; conditional writes ([Chapter 34](034-acted-on-changed-order.md)). |
| Carrier booking | S2 Carrier APIs | S2; platform requests via X9 | Case record, F6 | Reconcile by idempotency key or booking reference ([Chapter 28](028-timeout-after-booking-retry.md)). |
| Credits and refunds | S6 Payments and credits | S6; platform requests via X9 | Case record, F6 | Reconcile by idempotency key. |
| Decision evidence and approval | F6 Decision Record Ledger | X2 and X9, append only | F5 traces (sampled) | F6 is the evidentiary record ([Chapter 56](056-auditors-ask-why-refund.md)). |

The rule underneath the table: **the platform is authoritative for the progress of its own work and for the evidence of its own decisions. It is never authoritative for business facts.** When the two disagree, the system of record wins and the platform re-plans.

### 1.7.2 Where Policy Is Enforced

Policy is enforced at five points, each with a distinct purpose. A control at one point does not substitute for a control at another.

**Table 1.6 Policy enforcement points**

| Enforcement point | Component | Enforces | Fails |
| :--- | :--- | :--- | :--- |
| Admission | X1 | Tenant quotas, priority, input validity, scope of the workflow | Closed: reject or quarantine (Chapters [19](019-carrier-feed-bad-data.md), [68](068-accept-everything-or-shed-load.md)). |
| Model routing | X6 | Data-handling class, residency, provider allowlist, token budgets | Closed for residency; degrade for capacity (Chapters [53](053-data-outside-region.md), [65](065-token-rate-limit-twenty-percent.md)). |
| Tool authorization | X9 with F2 | Principal's authority for the action and amount; tool allowlist per harness; quotas | Closed (Chapters [3](003-credit-nobody-authorized.md), [51](051-service-account-full-permissions.md)). |
| Approval | X10 with F2 | Who may approve what; approval expiry | Closed: no approval, no commit (Chapters [35](035-approval-after-offer-expired.md), [44](044-reviewers-approve-without-reading.md)). |
| Egress | X5 | Network destinations reachable from the runtime | Closed ([Chapter 55](055-sandbox-reached-internal-network.md)). |

### 1.7.3 The Point of External Commitment

An action becomes **externally committed** at the moment a system outside the platform accepts it: the carrier accepts the booking, the credit posts, the message leaves the notification service. Before that moment, any step can be retried, abandoned, or recomputed at the cost of time and tokens. After it, the platform must assume that the world has changed.

```mermaid
stateDiagram-v2
    [*] --> Proposed: agent proposes action
    Proposed --> Authorized: F2 allow
    Proposed --> AwaitingApproval: F2 require approval
    Proposed --> Rejected: F2 deny
    AwaitingApproval --> Authorized: approver approves within expiry
    AwaitingApproval --> Expired: expiry passes
    Expired --> Proposed: re-quote and re-propose
    Authorized --> Dispatched: X9 sends request with idempotency key
    Dispatched --> Committed: system of record confirms
    Dispatched --> Ambiguous: timeout or connection loss
    Ambiguous --> Committed: reconciliation finds the action
    Ambiguous --> NotCommitted: reconciliation finds no action
    NotCommitted --> Dispatched: retry with the same idempotency key
    Committed --> Compensated: later step fails and policy requires undo
    Committed --> [*]
    Compensated --> [*]
    Rejected --> [*]

    note right of Dispatched
        Everything to the right of Dispatched
        must be idempotent and reconcilable.
    end note
```

**Figure 1.5 Lifecycle of an action that commits externally.** The *Ambiguous* state is where [Chapter 28](028-timeout-after-booking-retry.md) begins.

The tool contract (K2) classifies every tool by side-effect class so that the gateway and the orchestrator can apply the right discipline:

- **Read**: no external effect. Retry freely.
- **Reversible write**: an effect that can be undone by a defined compensating action (for example, cancelling a booking within the carrier's free-cancellation window). Retry only with an idempotency key; compensation defined.
- **Irreversible commit**: an effect that cannot be fully undone (a customer message, a posted credit after settlement). Retry only with an idempotency key and only after reconciliation; requires F2 authorization at the gateway every time.

---

## 1.8 Core Contracts

Contracts are what make the platform a platform rather than a collection of services. Each contract has an owner, a version, and a compatibility rule. Workflow teams build against contracts; the platform team may change implementations freely as long as contracts hold.

**Table 1.7 Core contracts**

| ID | Contract | Owner | Versioning rule | Primary chapters |
| :--- | :--- | :--- | :--- | :--- |
| K1 | Case Contract | Platform team | Additive changes only within a major version | 5, 8, 36 |
| K2 | Tool Contract | Tool owner, reviewed by platform team | Breaking changes require a new tool version; both run in parallel during migration | 28, 31, 32, 33 |
| K3 | Decision Record | Platform team with risk and compliance | Append-only fields; never remove | 13, 25, 56, 77 |
| K4 | Policy Contract | Risk and compliance with workflow teams | Policy versions are effective-dated and immutable once effective | 3, 10, 72 |
| K5 | Model Call Contract | Platform team | Routes reference pinned model versions | 21, 22, 23, 24 |
| K6 | Trace Contract | Platform team | Aligned with the OpenTelemetry generative AI conventions [1]; local extensions namespaced | 54, 85, 86 |
| K7 | Tenant Contract | Platform team with account owners | Changes to isolation tier or region are migrations, not edits | 52, 53, 70 |
| K8 | Approval Contract | Platform team with risk and compliance | Approval rules are versioned with policy (K4) | 35, 44, 72 |

The examples below are deliberately compact. They show the fields that later chapters depend on, not a complete schema.

### 1.8.1 K1 Case Contract

```json
{
  "case_id": "case-7f3c2a",
  "contract_version": "1.4",
  "tenant_id": "tenant-a",
  "workflow": "order-exception-resolution",
  "origin": { "type": "carrier_event", "source": "S9", "event_id": "evt-91d0" },
  "subject": { "order_id": "ord-55120", "shipment_id": "shp-30871" },
  "priority": "P1",
  "deadline": "2026-03-04T18:00:00Z",
  "owner_workflow_instance": "wf-order-exception/7f3c2a",
  "bundle_version": "order-exception@2026.03.1",
  "state": "awaiting_approval",
  "region": "region-1"
}
```

The case identifier is derived deterministically from the triggering event so that a duplicate event cannot create a second case ([Chapter 39](039-webhook-twice-two-messages.md)). Exactly one workflow instance owns a case at a time ([Chapter 5](005-two-workflows-same-order.md)).

### 1.8.2 K2 Tool Contract

```yaml
tool: carrier.book_shipment
version: 3
owner: carrier-integration workflow team
side_effect_class: reversible_write        # read | reversible_write | irreversible_commit
input_schema_ref: schemas/carrier/book_shipment.v3.json
idempotency:
  required: true
  key_template: "{case_id}:{action_seq}"
  provider_support: native                  # native | emulated_by_gateway
timeouts:
  connect_ms: 2000
  response_ms: 15000
  on_timeout: reconcile_then_retry          # never blind retry
reconciliation:
  query_tool: carrier.find_booking_by_reference
  match_on: [idempotency_key, shipment_id]
compensation:
  tool: carrier.cancel_booking
  window: "until carrier pickup cutoff"
authorization:
  policy_action: shipment.rebook
  requires_principal: delegated_tenant_operator
quota:
  provider_limit_per_minute: 60             # Assumption A9
  allocation: by_priority
```

### 1.8.3 K3 Decision Record

```json
{
  "decision_id": "dec-7f3c2a-04",
  "case_id": "case-7f3c2a",
  "bundle_version": "order-exception@2026.03.1",
  "model_route": "remedy-proposal/primary@pinned-version",
  "policy_version": "service-recovery/tenant-a@2026-01-15",
  "evidence": [
    { "ref": "S1:ord-55120@v17", "role": "commitment" },
    { "ref": "S2:status/shp-30871@2026-03-03T06:12Z", "role": "cause" },
    { "ref": "S7:service-recovery/tenant-a#clause-4.2", "role": "policy" },
    { "ref": "S2:quote/q-8812", "role": "option", "valid_until": "2026-03-03T07:00Z" }
  ],
  "proposed_actions": [
    { "action_seq": 1, "tool": "carrier.book_shipment", "params_digest": "sha256:…" },
    { "action_seq": 2, "tool": "payments.issue_credit", "amount": "policy_band_B" }
  ],
  "policy_result": { "1": "allow", "2": "require_approval" },
  "approval": { "approver_role": "operations_approver", "approved_at": "2026-03-03T06:29Z", "expires_at": "2026-03-03T07:00Z" },
  "commits": [
    { "action_seq": 1, "system": "S2", "reference": "bk-…", "committed_at": "2026-03-03T06:31Z" },
    { "action_seq": 2, "system": "S6", "reference": "cr-…", "committed_at": "2026-03-03T06:33Z" }
  ],
  "outcome_check": { "due": "2026-03-04T18:00Z", "source": "S2 proof_of_delivery" }
}
```

### 1.8.4 K4 Policy Contract

The policy decision service receives a structured request and returns a structured result. The model never evaluates authority; it only proposes.

```yaml
request:
  tenant_id: tenant-a
  principal: { type: agent_on_behalf_of, role: operations_representative }
  action: payments.issue_credit
  attributes: { amount_band: B, order_value_band: 3, customer_tier: standard, priority: P1 }
  policy_version: service-recovery/tenant-a@2026-01-15
response:
  decision: require_approval        # allow | deny | require_approval
  approver_roles: [operations_approver]
  reasons: ["amount band B exceeds automatic limit for role"]
  obligations: ["approval expires with quote validity"]
```

Policy rules can be written in any engine the organization trusts. What matters is that the contract is stable, policies are effective-dated and immutable once effective ([Chapter 10](010-policy-retired-last-quarter.md)), and the same evaluation runs at proposal and at commit.

### 1.8.5 K5 Model Call Contract

```yaml
call: remedy-proposal
route: { primary: provider-1/model-x@pinned, fallback: provider-2/model-y@pinned, fallback_qualified: true }
budget: { max_input_tokens: 12000, max_output_tokens: 800, timeout_ms: 20000 }
output_schema_ref: schemas/remedy_proposal.v5.json
data_handling_class: customer_personal_data
residency: tenant_home_region
```

### 1.8.6 K6 Trace Contract

Every span carries `case_id`, `tenant_id`, `workflow`, and `bundle_version`. Model and agent spans follow the OpenTelemetry generative AI semantic conventions, which define span types for agent invocation (`invoke_agent`), workflow invocation (`invoke_workflow`), and tool execution (`execute_tool`), and attributes such as `gen_ai.usage.input_tokens` [1][2]. These conventions are marked *Development* status at the time of writing [2]; the trace contract therefore pins the convention version it implements and namespaces local extensions so that a convention change is a deliberate migration, not a surprise.

### 1.8.7 K7 Tenant Contract

```yaml
tenant_id: tenant-a
isolation_tier: logically_isolated        # shared | logically_isolated | dedicated
home_region: region-1
residency: { personal_data: region-1-only }
quotas: { cases_per_minute: 30, input_tokens_per_minute: 1200000 }
priority_classes: { P1: { reserved_share: 0.4 }, P2: {}, P3: { sheddable: true } }
```

### 1.8.8 K8 Approval Contract

```yaml
approval_rule: credit-above-automatic-limit
applies_to: { action: payments.issue_credit, decision: require_approval }
eligible_roles: [operations_approver]
must_display: [evidence_summary, policy_clause, proposed_amount, alternatives_considered, quote_expiry]
service_level: { P1: 15m, P2: 4h, P3: 24h }
expiry: min(quote_valid_until, case_deadline)
on_expiry: re_propose
four_eyes: false
```

---

## 1.9 How the Capabilities Fit Together

This section describes each capability's role in the delayed-order case, the contract that governs it, and where later chapters change it.

### 1.9.1 Orchestration (X2)

The orchestrator owns the case's progress. It decides which step runs next, waits durably on timers and approvals, retries failed steps according to policy, and runs compensation when a multi-step remedy cannot complete. It is the only component allowed to move a case between lifecycle states. The book is engine-neutral; durable-execution engines that replay recorded event histories require workflow code to be deterministic, which has direct consequences for how workflow changes are deployed [3]. *Changed by:* Chapters [4](004-one-agent-or-many.md), [5](005-two-workflows-same-order.md), [29](029-worker-crash-case-started-over.md), [30](030-deployed-code-broke-running-cases.md), [33](033-rebooking-succeeded-refund-failed.md), [63](063-fifty-thousand-workflows-waiting.md), [64](064-one-exception-two-hundred-subtasks.md), [71](071-case-database-bottleneck.md), [78](078-region-down-in-flight-cases.md), [81](081-poison-case-crashes-every-worker.md), [83](083-case-stuck-four-days.md).

### 1.9.2 Model Routing (X6)

The gateway abstracts providers, routes each model call by task, risk, tenant, and region, falls back under defined conditions, enforces token budgets and rate limits, and records usage for F7. Routes reference pinned model versions. *Changed by:* Chapters [21](021-provider-updated-model.md), [23](023-routing-hard-case-cheap-model.md), [24](024-primary-model-down-fallback.md), [65](065-token-rate-limit-twenty-percent.md), [73](073-failover-region-no-capacity.md), [80](080-every-model-provider-degraded.md), [99](099-cheaper-model-increased-total-cost.md).

### 1.9.3 Enterprise Context and Retrieval (X7)

The context service assembles what the agent needs to know: the order and shipment facts (fetched live through X9), the effective policy (retrieved from S7 with effective dates), relevant customer history (from S4), and similar past cases. Retrieval is filtered by the requesting principal's entitlements and the tenant's isolation tier before ranking. *Changed by:* Chapters [10](010-policy-retired-last-quarter.md)–[15](015-context-window-full.md), [18](018-embedding-model-changed.md), [79](079-vector-index-corrupt-rebuild-two-days.md).

### 1.9.4 Memory (X8)

The memory service stores two kinds of memory. **Case memory** lives and dies with a case and records what the agent has learned during it. **Learned memory** persists across cases (for example, that a particular origin warehouse's dock closes early on certain days) and is written only through a memory write policy that requires provenance and scope. Memory is advisory: it may shape a proposal but cannot establish a business fact. *Changed by:* Chapters [7](007-memory-disagrees-with-order-system.md), [16](016-memory-carried-preference.md), [17](017-remembers-what-customer-asked-to-forget.md), [52](052-cached-answer-wrong-tenant.md).

### 1.9.5 Tools (X9)

The tool gateway is the only path from the platform to enterprise systems. It resolves the tool contract, obtains a scoped credential for the principal, asks F2 to authorize the action, applies idempotency and quotas, calls the adapter, records the commit in F6, and emits a trace. The Model Context Protocol is one standard way to expose tools and context to agents; its current revision, 2026-07-28, negotiates protocol version per request rather than in an initialization handshake, and its specification states that descriptions of tool behavior, such as annotations, should be considered untrusted unless obtained from a trusted server [4][5]. The platform treats any such protocol as a transport behind the gateway, not as a replacement for it. *Changed by:* Chapters [28](028-timeout-after-booking-retry.md), [31](031-tool-description-misled-model.md)–[34](034-acted-on-changed-order.md), [37](037-every-team-own-connector.md)–[39](039-webhook-twice-two-messages.md), [58](058-third-party-tool-server-compromised.md), [67](067-retries-doubled-carrier-load.md), [69](069-alternate-carrier-sixty-per-minute.md), [75](075-slow-dependency-took-down-everything.md).

### 1.9.6 Identity (F8 with X9)

Three identities are involved in every commit:

1. the **workload identity** of the runtime, which proves which platform component is calling;
2. the **delegated principal**: the tenant, and where applicable the human user, on whose behalf the action is taken;
3. a **per-action credential** issued by the gateway, scoped to one tool, one tenant, and a short lifetime.

No component inside the runtime environment holds a standing credential to an enterprise system. *Changed by:* Chapters [14](014-retrieval-ignored-permissions.md), [51](051-service-account-full-permissions.md), [52](052-cached-answer-wrong-tenant.md).

### 1.9.7 Human Approval (X10)

The approval service routes approval requests to eligible approvers, displays the evidence required by the approval contract, enforces service levels and expiry, and records the approval in F6. It also hosts review queues for cases routed to humans because no rule or agent could resolve them. Human approval is a capacity-constrained resource and is modeled as such in Part VIII. *Changed by:* Chapters [3](003-credit-nobody-authorized.md), [35](035-approval-after-offer-expired.md), [44](044-reviewers-approve-without-reading.md), [46](046-confident-and-wrong.md), [72](072-approval-queue-eight-hundred.md).

---

## 1.10 Production Operating Model

### 1.10.1 Tenancy and Isolation

The platform serves multiple **tenants**: business units, brands, or external clients, each with its own policies, authority limits, data, and contractual expectations. The tenant contract (K7) assigns each tenant one of three isolation tiers.

**Table 1.8 Isolation tiers**

| Resource | Shared tier | Logically isolated tier | Dedicated tier |
| :--- | :--- | :--- | :--- |
| Workflow state (X2) | Shared store; tenant key on every record | Shared store; tenant-partitioned namespaces | Dedicated store |
| Retrieval index (X7) | Shared index; tenant filter applied before ranking | Per-tenant index | Per-tenant index in dedicated infrastructure |
| Memory (X8) | Tenant-scoped keys | Per-tenant namespace | Dedicated store |
| Response and prompt caches (X6) | Tenant key mandatory in cache key | Per-tenant cache partition | Dedicated cache |
| Compute (X5) | Shared pools with per-tenant concurrency limits | Shared pools with reserved capacity | Dedicated pools |
| Model capacity (X6) | Shared quota with weighted fair share | Reserved share | Dedicated provisioned capacity |
| Telemetry (F5) | Shared with tenant attribute | Shared with tenant attribute and access control | Separate project or account |

Every shared resource is a potential path for cross-tenant leakage ([Chapter 52](052-cached-answer-wrong-tenant.md)) and for one tenant's load to harm another ([Chapter 70](070-one-tenant-starved-everyone.md)). The tier is chosen by risk and contract, recorded in K7, and changed only by migration.

### 1.10.2 Regional Deployment

The execution plane is deployed per region. Each tenant has a **home region** recorded in K7. Personal data for a resident tenant is processed only in permitted regions, which X6 enforces for model calls and X5 enforces for egress. The fleet plane is global in its configuration functions (F1, F3) but stores telemetry, decision records, and cost data in-region where residency requires it.

```mermaid
flowchart TB
    subgraph GLOBAL["Global fleet functions"]
        F1G["F1 Registry"]
        F3G["F3 Release and Configuration"]
        F8G["F8 Tenant directory (non-personal metadata)"]
    end
    subgraph R1["Region 1 (home of Tenant A)"]
        X_R1["X1–X10 execution plane"]
        ST_R1[("X2 state, X7 index,<br/>X8 memory")]
        OBS_R1[("F5, F6, F7<br/>in-region stores")]
        MP_R1["Model endpoints<br/>permitted for region 1"]
    end
    subgraph R2["Region 2 (home of Tenant B; recovery for Tenant A where permitted)"]
        X_R2["X1–X10 execution plane"]
        ST_R2[("X2 state, X7 index,<br/>X8 memory")]
        OBS_R2[("F5, F6, F7<br/>in-region stores")]
        MP_R2["Model endpoints<br/>permitted for region 2"]
    end
    F3G -.->|"bundles"| X_R1
    F3G -.->|"bundles"| X_R2
    F8G -.->|"tenant contracts"| X_R1
    F8G -.->|"tenant contracts"| X_R2
    X_R1 --> ST_R1
    X_R1 --> OBS_R1
    X_R1 --> MP_R1
    X_R2 --> ST_R2
    X_R2 --> OBS_R2
    X_R2 --> MP_R2
    ST_R1 -.->|"replication where residency permits"| ST_R2
```

**Figure 1.6 Regional deployment.** Replication of workflow state between regions is permitted only where the tenant's residency terms allow it. [Chapter 73](073-failover-region-no-capacity.md) addresses capacity in the recovery region; [Chapter 78](078-region-down-in-flight-cases.md) addresses recovery of in-flight cases.

### 1.10.3 Evaluation

Evaluation runs at four points:

1. **Offline,** against curated evaluation sets derived from production cases with expert labels ([Chapter 40](040-cannot-tell-agent-better.md)).
2. **Pre-release,** as a gate on every behavior-bundle change (Chapters [20](020-prompt-edit-broke-forty.md), [49](049-approve-agent-for-release.md)).
3. **Online,** by sampling production decisions for automated and human review, and by shadow or controlled comparisons (Chapters [42](042-offline-improved-resolution-fell.md), [44](044-reviewers-approve-without-reading.md)).
4. **Outcome-linked,** by joining decisions in F6 to verified outcomes in systems of record days later (Chapters [43](043-steps-pass-case-fails.md), [48](048-complaints-metrics-fine.md)).

```mermaid
flowchart LR
    PROD["Production cases<br/>(F6 decisions)"] --> SAMPLE["Sampling by<br/>risk tier"]
    SAMPLE --> LABEL["Expert labels<br/>and calibrated judges"]
    SOR["S1, S2, S6<br/>verified outcomes"] --> JOIN["Outcome join<br/>(days later)"]
    PROD --> JOIN
    JOIN --> LABEL
    LABEL --> SETS[("F4 evaluation sets")]
    SETS --> GATE["Pre-release gate<br/>on bundle changes"]
    GATE -->|"pass"| CANARY["Canary by tenant<br/>and priority (F3)"]
    GATE -->|"fail"| BACK["Return to<br/>workflow team"]
    CANARY --> PROD
    INC["Incidents and<br/>postmortems"] --> SETS
```

**Figure 1.7 The evaluation loop.** Incidents feed evaluation sets so that every failure becomes a regression test ([Chapter 91](091-postmortem-blamed-the-model.md)).

### 1.10.4 Observability

Operational observability and evidentiary records are separate systems with different requirements.

- **F5 Telemetry and Trace Store** holds traces, metrics, and logs for engineers. It may sample, it applies redaction at capture ([Chapter 54](054-secrets-in-traces.md)), and it retains data for operational periods.
- **F6 Decision Record Ledger** holds the evidence for every consequential decision. It does not sample, it is append-only, and it retains records for the period that audit and legal obligations require ([Chapter 56](056-auditors-ask-why-refund.md)).

Both are correlated by `case_id`, `tenant_id`, and `bundle_version`, so that an engineer can move from a decision record to its trace and back.

### 1.10.5 Release and Rollback

The unit of release is the **behavior bundle**: a versioned set comprising the workflow definition version, harness content, model routes, tool contract versions, policy version references, and retrieval index version. Releasing a prompt change alone, or a model change alone, makes rollback incomplete, because behavior depends on the combination ([Chapter 93](093-rollback-prompt-not-behavior.md)). F3 rolls bundles out by tenant, priority, and region, with canaries and holdbacks for delayed outcomes ([Chapter 92](092-canary-healthy-outcomes-days-later.md)). In-flight cases continue on the bundle they started with unless a migration is explicitly defined ([Chapter 30](030-deployed-code-broke-running-cases.md)).

### 1.10.6 Recovery

**Table 1.9 Illustrative recovery objectives**

> **Assumption.** The values below are illustrative design targets for the running example, not recommendations for any particular organization. Chapters [78](078-region-down-in-flight-cases.md) and [79](079-vector-index-corrupt-rebuild-two-days.md) explain how to derive them from business impact.

| Store | What is lost if it is lost | Illustrative recovery point objective | Illustrative recovery time objective |
| :--- | :--- | :--- | :--- |
| X2 workflow state | Progress of in-flight cases; risk of duplicated commits on restart | Near zero (synchronous replication within region) | 15 minutes |
| F6 decision ledger | Evidence of past decisions | Zero | 4 hours (reads); writes buffered |
| X8 memory | Learned operational hints | 24 hours | 24 hours (platform operates without it) |
| X7 retrieval index | Policy and history retrieval | Rebuildable from S4, S7 | 4 hours via standby index ([Chapter 79](079-vector-index-corrupt-rebuild-two-days.md)) |
| X10 approval queue | Pending approvals | Derived from X2; no independent loss | With X2 |

The platform also defines **degraded modes**: operation without memory, without retrieval (rules only for policy lookup), and without any model (Stage 0 rules plus humans, [Chapter 80](080-every-model-provider-degraded.md)).

### 1.10.7 Cost Attribution

Every model call, tool call, compute second, and human review minute is attributed to a case, tenant, workflow, and bundle version by F7. Attribution makes the third business success measure, cost per successful resolution, computable (section 1.11.3), and it makes cost regressions visible as release effects rather than as invoice surprises (Chapters [98](098-cost-of-one-resolution.md)–[101](101-charge-tenants-for-ai-usage.md)).

---

## 1.11 Workload Assumptions, Service Objectives, and Business Success Measures

### 1.11.1 Workload Assumptions

> **Assumption.** All values in Table 1.10 are illustrative. They were chosen to make the arithmetic in Part VIII instructive. They are not measurements of any system and must be replaced with the reader's own data before use.

**Table 1.10 Workload assumptions for the running example**

| ID | Assumption | Value |
| :--- | :--- | :--- |
| A1 | Baseline exception arrivals, all tenants | 12 per minute |
| A2 | Primary carrier unavailable during the surge scenario | 180 minutes |
| A3 | Total arrivals during the outage (baseline plus surge) | 120 per minute |
| A4 | Priority mix: P1 (deadline 2 hours), P2 (24 hours), P3 (72 hours) | 20% / 60% / 20% |
| A5 | Model calls per case, nominal; retry factor | 7; 1.1 (7.7 calls) |
| A6 | Tokens per model call, input / output | 6,000 / 400 |
| A7 | Model gateway provisioned limit, input / output tokens per minute | 5,000,000 / 400,000 |
| A8 | Cases requiring rebooking; booking attempts per rebooked case | 70%; 1.05 |
| A9 | Alternate-carrier booking quota | 60 requests per minute |
| A10 | Cases requiring human approval; handling time; reviewers on shift | 10%; 3 minutes; 20 |
| A11 | Agent-step worker slots; active slot time per case | 400; 40 seconds |
| A12 | Primary-carrier status call timeout and attempts during outage | 30 seconds × 3 |

### 1.11.2 A First Look at the Surge

[Chapter 60](060-forecast-outage-exceptions.md) develops the forecast and [Chapter 61](061-will-platform-survive-surge.md) the full capacity model. Here we compute only enough to show why the operating model must treat human approval, token capacity, and downstream quotas as first-class capacity.

**Table 1.11 Calculated capacity by resource (calculated expectation)**

| Resource | Demand per case | Capacity | Maximum sustainable arrivals | Utilization at 120 per minute |
| :--- | :--- | :--- | :--- | :--- |
| Human approval (X10) | 0.10 approvals | 20 reviewers ÷ 3 min = 6.67 approvals per minute | 6.67 ÷ 0.10 = 66.7 per minute | 1.80 |
| Alternate-carrier quota (S2 via X9) | 0.70 × 1.05 = 0.735 bookings | 60 per minute | 60 ÷ 0.735 = 81.6 per minute | 1.47 |
| Input tokens (X6) | 7.7 × 6,000 = 46,200 | 5,000,000 per minute | 108.2 per minute | 1.11 |
| Output tokens (X6) | 7.7 × 400 = 3,080 | 400,000 per minute | 129.9 per minute | 0.92 |
| Worker slots (X3), outage timeouts held in slot | 40 s + 3 × 30 s = 130 s | 400 slots | 400 × 60 ÷ 130 = 184.6 per minute | 0.65 |

Three conclusions follow from arithmetic alone, before any simulation or test:

1. **The predicted first bottleneck is human approval,** not models or compute. Approval demand during the surge is 0.10 × 120 = 12 per minute against capacity of 6.67, so the approval backlog grows at 5.33 cases per minute, reaching about 960 cases after 180 minutes.
2. **Model capacity is the second constraint,** and because tokens are consumed at every step, throttling at X6 slows all cases, which partly masks the downstream carrier quota deficit. The order of resources along the case path matters; [Chapter 61](061-will-platform-survive-surge.md) resolves it with simulation, and the reader's load test resolves it with measurement.
3. **Timeouts are capacity decisions.** If the A12 timeout is raised to 60 seconds, slot time becomes 220 seconds and slot capacity falls to 109.1 cases per minute, making worker slots a co-bottleneck with tokens (Chapters [62](062-workers-idle-cases-not-moving.md), [67](067-retries-doubled-carrier-load.md)).

### 1.11.3 Business Success Measures

Three measures are used throughout the book. Each is computed from systems of record, not from agent output.

1. **Correctly resolved exceptions per minute.** The number of cases closed per minute whose committed outcome in S1 (and in S2, S6, or S8 where applicable) matches policy and the customer commitment. This is *goodput*: throughput counts only correct work.
2. **Percentage of arrivals resolved correctly within deadline, by tenant and priority.** For each tenant and priority class, correct resolutions completed before the case deadline divided by arrivals in the period. Arrivals, not completions, form the denominator, so that shed, stuck, and abandoned cases count against the measure.
3. **Cost per successful resolution.**

$$
\text{Cost per successful resolution} = \frac{C_{\text{model}} + C_{\text{tools}} + C_{\text{compute}} + C_{\text{review}} + C_{\text{remediation}}}{N_{\text{correct}}}
$$

The numerator includes retries, human review, and the cost of later remediating incorrect resolutions ([Chapter 77](077-undo-yesterdays-decisions.md)). The denominator counts only correct resolutions. A change that lowers token cost but raises review or remediation cost shows up as a worse number ([Chapter 99](099-cheaper-model-increased-total-cost.md)).

Prices are written as symbols in this book unless a chapter cites a provider's published price with its retrieval date, because prices change faster than books.

### 1.11.4 Illustrative Service Objectives

> **Assumption.** Objectives in Table 1.12 are illustrative targets for the running example.

**Table 1.12 Illustrative service objectives**

| Objective | Indicator | Illustrative target | Primary chapters |
| :--- | :--- | :--- | :--- |
| P1 deadline attainment | Percentage of P1 arrivals resolved correctly within deadline, per tenant, rolling 28 days | 98% | 68, 72, 82 |
| P2 deadline attainment | Same, for P2 | 99% | 68 |
| Decision correctness | Share of sampled decisions judged correct by calibrated review, per tier | 97% for automatic decisions | 45, 82 |
| Unauthorized commits | Commits without a valid authorization in F6 | Zero tolerance; any occurrence is an incident | 3, 76 |
| Duplicate external effects | Duplicate bookings, credits, or messages per 10,000 cases | Below 1 | 28, 39 |
| Approval service level | P1 approvals completed within 15 minutes | 95% | 72 |
| Ingress acknowledgement | Events acknowledged within 5 seconds | 99.9% | 8, 66 |

Error budgets derived from these objectives drive release and incident decisions as described in [Chapter 82](082-agent-up-but-quietly-wrong.md).

---

## 1.12 Ownership Boundaries

**Table 1.13 Responsibility matrix.** R = responsible for doing the work; A = accountable for the outcome; C = consulted; I = informed.

| Area | Platform team | Workflow team | Operations | Risk and compliance |
| :--- | :--- | :--- | :--- | :--- |
| F1 registry records and risk tier | R | C | I | A (risk tier) |
| F2 policy engine | A, R | C | I | C |
| F2 policy rules and authority limits | C | R | I | A |
| F3 bundle rollout | A, R (mechanism) | R (bundle content) | C | I (C for high-risk tier) |
| F4 evaluation sets and quality bar | C | A, R | I | C |
| F5 and F6 telemetry and records | A, R | C | C | C (retention) |
| F7 cost attribution | A, R | C | I | I |
| X1–X10 service objectives and capacity | A, R | C | R (capacity, on-call) | I |
| Harness content (X4) | C | A, R | I | C (high-risk tier) |
| Domain tool contracts (K2) | C (review) | A, R | I | C |
| Incident command | C | C | A, R | I (C for AI incidents with customer harm) |
| Business acceptance of outcomes | I | A, R | I | C |

The matrix has one rule that prevents most ownership disputes: **the platform team is accountable for the platform's contracts and service objectives; workflow teams are accountable for business outcomes.** When an incident crosses the boundary, the leadership directive in each chapter names which side leads.

---

## 1.13 From Stage 0 to Fleet: The Maturity Path

```mermaid
stateDiagram-v2
    direction LR
    S0: Stage 0 Deterministic workflow
    S1: Stage 1 Bounded autonomy
    S2: Stage 2 Multi-agent coordination
    S3: Stage 3 Fleet

    [*] --> S0
    S0 --> S1: Rules fall short on the long tail (Ch 2), with authority limits in F2 (Ch 3)
    S1 --> S2: Specialization measurably improves outcomes (Ch 4), with typed handoffs (Ch 36) and bounded fan-out (Ch 64)
    S2 --> S3: Second workflow and more tenants (Ch 6), with registry and governance (Ch 57) and fleet operations (Ch 94, 96)
    S1 --> S0: Degraded mode, no usable model (Ch 80)
    S2 --> S1: Coordination cost exceeds benefit (Ch 4)
```

**Figure 1.8 Maturity path.** Transitions are justified by measured outcomes, not by capability. Backward transitions are legitimate design choices and operating modes.

**Table 1.14 What each stage adds**

| Stage | Adds | Required before entering |
| :--- | :--- | :--- |
| 0 | X1, X2, X9, X10, F5, S1–S9 integrations; one model task (notification drafting) | Tool contracts with side-effect classes and idempotency for every commit |
| 1 | X3, X4, X6, X7, F2 as a separate service, F4, F6 | A baseline from Stage 0; authority limits in F2; an evaluation set; decision records |
| 2 | Multiple harnesses per workflow; handoff contracts; fan-out controls | Evidence that specialization improves correctness or cost on the evaluation set |
| 3 | F1, F3 at fleet scale, F7, F8 with isolation tiers, regional execution planes | A second workflow onboarded through contracts only; registry and governance in place |

---

## 1.14 How to Use the Rest of This Book

Chapters [2](002-demo-agent-replace-workflow.md)–[102](102-is-the-agent-fleet-worth-it.md) each address one challenge, in six sections:

1. **Decision brief:** the symptom, expected versus observed behavior, business exposure, urgency, the accountable decision-maker, the recommended first action, and the affected component from this chapter.
2. **Diagnosis:** competing causes and the evidence that distinguishes them.
3. **Prescriptive solution:** containment, durable fix, trade-offs, residual risk, and the decision leadership must make.
4. **Engineering execution:** owners, sequencing, rollout, recovery, and an executable artifact.
5. **Verification:** the test, acceptance criteria, sign-off evidence, and monitoring, verified in the system of record.
6. **Leadership directive:** the instruction to give your teams today.

**Table 1.15 Finding a chapter by component**

| Component or contract | Chapters |
| :--- | :--- |
| F1 Agent Registry | 6, 49, 57, 58, 94, 95, 97 |
| F2 Policy Decision Service | 3, 45, 50, 57, 59, 72, 76 |
| F3 Release and Configuration | 18, 20, 30, 92, 93, 95, 96 |
| F4 Evaluation Service | 20, 24, 40–49, 82, 87, 91, 96, 102 |
| F5 Telemetry and Trace Store | 17, 42, 48, 54, 60, 82, 85–89 |
| F6 Decision Record Ledger | 56, 77, 78, 83, 88, 91 |
| F7 Cost Metering | 74, 98–102 |
| F8 Tenant and Identity | 14, 51, 52, 70, 89, 101 |
| X1 Event Ingress and Admission | 8, 19, 39, 47, 60, 66, 68, 70, 81, 84 |
| X2 Workflow Orchestrator | 2, 4, 5, 29, 30, 33, 35, 62–64, 66, 71, 77, 78, 80, 81, 83, 97 |
| X3 Agent Runtime | 4, 9, 26, 36, 62, 64, 75 |
| X4 Agent Harness | 2, 9, 13, 15, 22, 25–27, 45–47, 50, 59, 100 |
| X5 Runtime Environment | 38, 53, 55, 73 |
| X6 Model Gateway and Router | 21, 23, 24, 27, 52, 53, 65, 67, 70, 73, 80, 99, 100 |
| X7 Context and Retrieval | 10–15, 17, 18, 52, 79 |
| X8 Memory Service | 7, 16, 17, 52, 71, 78 |
| X9 Tool Gateway | 11, 28, 31–34, 37, 38, 50, 51, 58, 67, 69, 75, 76, 84 |
| X10 Human Review and Approval | 35, 44, 46, 72 |
| K1–K8 contracts | See Table 1.7 |

---

## 1.15 Leadership Directive

> **Directive: establish the platform's contracts and measures before scaling autonomy.**
>
> **Owner:** Head of platform engineering, jointly with the accountable owner of the order exception workflow.
>
> **Deliver within one quarter:**
> 1. Written contracts K1–K8, each with a named owner and versioning rule.
> 2. A tool inventory in which every tool that touches S1–S8 has a side-effect class, an idempotency key, and a reconciliation query.
> 3. Authority limits for every committing action, enforced in F2 and checked again at X9.
> 4. A Stage 0 baseline: correctly resolved exceptions per minute, percentage of arrivals resolved correctly within deadline by tenant and priority, and cost per successful resolution, each computed from systems of record.
> 5. A responsibility matrix in the form of Table 1.13, signed by the platform, workflow, operations, and risk and compliance leads.
>
> **Evidence to bring to review:** the contract documents, the tool inventory, a replay showing that every commit in a 30-day sample passed F2 authorization, and the three baseline measures with their queries.
>
> **Escalate immediately if:** any committing tool lacks an idempotency key or reconciliation query; any authority limit is enforced only inside a prompt; or the baseline measures cannot be computed from systems of record.

---

## References

Retrieved 2026-12-11.

1. OpenTelemetry. *Semantic conventions for generative AI systems*, maintained in the semantic-conventions-genai repository (the former page on opentelemetry.io now points there). <https://github.com/open-telemetry/semantic-conventions-genai>
2. OpenTelemetry. *Semantic conventions for GenAI agent and framework spans* (status: Development), maintained in the semantic-conventions-genai repository. <https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md>
3. Temporal Technologies. *Temporal Workflow Definition*, sections on deterministic constraints and workflow versioning. <https://docs.temporal.io/workflow-definition>
4. Model Context Protocol. *Specification*, revision 2026-07-28, "Security and Trust & Safety." <https://modelcontextprotocol.io/specification/2026-07-28>
5. Model Context Protocol. *Versioning.* <https://modelcontextprotocol.io/docs/learn/versioning>
