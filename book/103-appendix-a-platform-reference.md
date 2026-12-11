# Appendix A. Platform Reference: Components, Contracts, and Assumptions

A quick reference to the identifiers used throughout the book, reproduced from [Chapter 1](001-enterprise-agent-fleet-platform.md) so that any chapter can be followed on its own. [Chapter 1](001-enterprise-agent-fleet-platform.md) remains the authoritative definition; table numbers below are [Chapter 1](001-enterprise-agent-fleet-platform.md)'s.

## External systems (S1–S9)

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

## Platform components (F1–F8, X1–X10)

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

## Core contracts (K1–K8)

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

## Workload assumptions (A1–A12)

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

## Calculated capacity by resource

**Table 1.11 Calculated capacity by resource (calculated expectation)**

| Resource | Demand per case | Capacity | Maximum sustainable arrivals | Utilization at 120 per minute |
| :--- | :--- | :--- | :--- | :--- |
| Human approval (X10) | 0.10 approvals | 20 reviewers ÷ 3 min = 6.67 approvals per minute | 6.67 ÷ 0.10 = 66.7 per minute | 1.80 |
| Alternate-carrier quota (S2 via X9) | 0.70 × 1.05 = 0.735 bookings | 60 per minute | 60 ÷ 0.735 = 81.6 per minute | 1.47 |
| Input tokens (X6) | 7.7 × 6,000 = 46,200 | 5,000,000 per minute | 108.2 per minute | 1.11 |
| Output tokens (X6) | 7.7 × 400 = 3,080 | 400,000 per minute | 129.9 per minute | 0.92 |
| Worker slots (X3), outage timeouts held in slot | 40 s + 3 × 30 s = 130 s | 400 slots | 400 × 60 ÷ 130 = 184.6 per minute | 0.65 |

## Finding a chapter by component

**Table 1.15 Finding a chapter by component**

| Component or contract | Chapters |
| :--- | :--- |
| F1 Agent Registry | [6](006-returns-team-own-platform.md), [49](049-approve-agent-for-release.md), [57](057-agent-live-without-approval.md), [58](058-third-party-tool-server-compromised.md), [94](094-two-hundred-agents-which-versions.md), [95](095-platform-team-bottleneck.md), [97](097-retiring-an-agent.md) |
| F2 Policy Decision Service | [3](003-credit-nobody-authorized.md), [45](045-segments-get-worse-remedies.md), [50](050-carrier-email-cancel-order.md), [57](057-agent-live-without-approval.md), [59](059-customer-talked-into-full-refund.md), [72](072-approval-queue-eight-hundred.md), [76](076-hundreds-of-wrong-actions.md) |
| F3 Release and Configuration | [18](018-embedding-model-changed.md), [20](020-prompt-edit-broke-forty.md), [30](030-deployed-code-broke-running-cases.md), [92](092-canary-healthy-outcomes-days-later.md), [93](093-rollback-prompt-not-behavior.md), [95](095-platform-team-bottleneck.md), [96](096-platform-upgrade-every-team-retests.md) |
| F4 Evaluation Service | [20](020-prompt-edit-broke-forty.md), [24](024-primary-model-down-fallback.md), [40](040-cannot-tell-agent-better.md)–[49](049-approve-agent-for-release.md), [82](082-agent-up-but-quietly-wrong.md), [87](087-page-someone-for-wrong-answer.md), [91](091-postmortem-blamed-the-model.md), [96](096-platform-upgrade-every-team-retests.md), [102](102-is-the-agent-fleet-worth-it.md) |
| F5 Telemetry and Trace Store | [17](017-remembers-what-customer-asked-to-forget.md), [42](042-offline-improved-resolution-fell.md), [48](048-complaints-metrics-fine.md), [54](054-secrets-in-traces.md), [60](060-forecast-outage-exceptions.md), [82](082-agent-up-but-quietly-wrong.md), [85](085-cannot-reconstruct-what-agent-did.md)–[89](089-one-tenant-reports-bad-decisions.md) |
| F6 Decision Record Ledger | [56](056-auditors-ask-why-refund.md), [77](077-undo-yesterdays-decisions.md), [78](078-region-down-in-flight-cases.md), [83](083-case-stuck-four-days.md), [88](088-model-prompt-data-or-tool.md), [91](091-postmortem-blamed-the-model.md) |
| F7 Cost Metering | [74](074-surge-cost-four-times-forecast.md), [98](098-cost-of-one-resolution.md)–[102](102-is-the-agent-fleet-worth-it.md) |
| F8 Tenant and Identity | [14](014-retrieval-ignored-permissions.md), [51](051-service-account-full-permissions.md), [52](052-cached-answer-wrong-tenant.md), [70](070-one-tenant-starved-everyone.md), [89](089-one-tenant-reports-bad-decisions.md), [101](101-charge-tenants-for-ai-usage.md) |
| X1 Event Ingress and Admission | [8](008-chat-front-end-times-out.md), [19](019-carrier-feed-bad-data.md), [39](039-webhook-twice-two-messages.md), [47](047-new-exception-type-improvised.md), [60](060-forecast-outage-exceptions.md), [66](066-queue-growing-backlog-or-spiral.md), [68](068-accept-everything-or-shed-load.md), [70](070-one-tenant-starved-everyone.md), [81](081-poison-case-crashes-every-worker.md), [84](084-carrier-recovered-backlog-overwhelmed.md) |
| X2 Workflow Orchestrator | [2](002-demo-agent-replace-workflow.md), [4](004-one-agent-or-many.md), [5](005-two-workflows-same-order.md), [29](029-worker-crash-case-started-over.md), [30](030-deployed-code-broke-running-cases.md), [33](033-rebooking-succeeded-refund-failed.md), [35](035-approval-after-offer-expired.md), [62](062-workers-idle-cases-not-moving.md)–[64](064-one-exception-two-hundred-subtasks.md), [66](066-queue-growing-backlog-or-spiral.md), [71](071-case-database-bottleneck.md), [77](077-undo-yesterdays-decisions.md), [78](078-region-down-in-flight-cases.md), [80](080-every-model-provider-degraded.md), [81](081-poison-case-crashes-every-worker.md), [83](083-case-stuck-four-days.md), [97](097-retiring-an-agent.md) |
| X3 Agent Runtime | [4](004-one-agent-or-many.md), [9](009-framework-upgrade-broke-production.md), [26](026-agent-loops-forty-tool-calls.md), [36](036-handoffs-lose-context.md), [62](062-workers-idle-cases-not-moving.md), [64](064-one-exception-two-hundred-subtasks.md), [75](075-slow-dependency-took-down-everything.md) |
| X4 Agent Harness | [2](002-demo-agent-replace-workflow.md), [9](009-framework-upgrade-broke-production.md), [13](013-sounds-right-not-in-evidence.md), [15](015-context-window-full.md), [22](022-invalid-json-one-in-two-hundred.md), [25](025-same-input-different-decision.md)–[27](027-model-refuses-legitimate-requests.md), [45](045-segments-get-worse-remedies.md)–[47](047-new-exception-type-improvised.md), [50](050-carrier-email-cancel-order.md), [59](059-customer-talked-into-full-refund.md), [100](100-token-spend-faster-than-volume.md) |
| X5 Runtime Environment | [38](038-legacy-system-only-screen.md), [53](053-data-outside-region.md), [55](055-sandbox-reached-internal-network.md), [73](073-failover-region-no-capacity.md) |
| X6 Model Gateway and Router | [21](021-provider-updated-model.md), [23](023-routing-hard-case-cheap-model.md), [24](024-primary-model-down-fallback.md), [27](027-model-refuses-legitimate-requests.md), [52](052-cached-answer-wrong-tenant.md), [53](053-data-outside-region.md), [65](065-token-rate-limit-twenty-percent.md), [67](067-retries-doubled-carrier-load.md), [70](070-one-tenant-starved-everyone.md), [73](073-failover-region-no-capacity.md), [80](080-every-model-provider-degraded.md), [99](099-cheaper-model-increased-total-cost.md), [100](100-token-spend-faster-than-volume.md) |
| X7 Context and Retrieval | [10](010-policy-retired-last-quarter.md)–[15](015-context-window-full.md), [17](017-remembers-what-customer-asked-to-forget.md), [18](018-embedding-model-changed.md), [52](052-cached-answer-wrong-tenant.md), [79](079-vector-index-corrupt-rebuild-two-days.md) |
| X8 Memory Service | [7](007-memory-disagrees-with-order-system.md), [16](016-memory-carried-preference.md), [17](017-remembers-what-customer-asked-to-forget.md), [52](052-cached-answer-wrong-tenant.md), [71](071-case-database-bottleneck.md), [78](078-region-down-in-flight-cases.md) |
| X9 Tool Gateway | [11](011-delayed-means-different-things.md), [28](028-timeout-after-booking-retry.md), [31](031-tool-description-misled-model.md)–[34](034-acted-on-changed-order.md), [37](037-every-team-own-connector.md), [38](038-legacy-system-only-screen.md), [50](050-carrier-email-cancel-order.md), [51](051-service-account-full-permissions.md), [58](058-third-party-tool-server-compromised.md), [67](067-retries-doubled-carrier-load.md), [69](069-alternate-carrier-sixty-per-minute.md), [75](075-slow-dependency-took-down-everything.md), [76](076-hundreds-of-wrong-actions.md), [84](084-carrier-recovered-backlog-overwhelmed.md) |
| X10 Human Review and Approval | [35](035-approval-after-offer-expired.md), [44](044-reviewers-approve-without-reading.md), [46](046-confident-and-wrong.md), [72](072-approval-queue-eight-hundred.md) |
| K1–K8 contracts | See Table 1.7 |
