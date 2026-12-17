# Annotated Table of Contents

Each challenge describes the **observable symptom**, identifies the **leadership decision** required, maps the issue to the **affected component or contract** defined in [Chapter 1](001-enterprise-agent-fleet-platform.md), and specifies the acceptance test used to verify the effectiveness of the proposed solution. A complete list of component and contract identifiers is available in [Appendix A](103-appendix-a-platform-reference.md).

## Part I: The Enterprise Agent Fleet Platform

**[Chapter 1. The Enterprise Agent Fleet Platform](001-enterprise-agent-fleet-platform.md)**

Canonical reference architecture, contracts, operating model, workload assumptions, and success measures used by every later chapter. Detailed outline in the blueprint, section 4.

## Part II: Architecture Decisions, Workflow Design, and Boundaries of Agent Autonomy

**[Chapter 2. The Demo Agent Resolved Every Exception. Should It Replace the Workflow?](002-demo-agent-replace-workflow.md)**

*Symptom:* A prototype agent wins the demonstration, but in shadow mode it fails on long-tail exception types that the rules handled.

*Leadership decision:* For each workflow step, choose deterministic rule, bounded agent, or human, based on measured correctness and cost per step.

*Affected component:* X2 Workflow Orchestrator; X4 Agent Harness

*Acceptance test:* Shadow run over a labeled set of historical cases: the agent is enabled only for steps where its correct-resolution rate meets or exceeds the rule baseline at equal or lower cost per successful resolution.

**[Chapter 3. The Agent Issued a Credit Nobody Authorized](003-credit-nobody-authorized.md)**

*Symptom:* A goodwill credit above the representative's authority posted in the payments service with no approval record.

*Leadership decision:* Define authority tiers per action and tenant, and require that limits are enforced outside the model.

*Affected component:* F2 Policy Decision Service; K4 Policy Contract

*Acceptance test:* Policy test suite: every commit above each tier is denied or routed to approval; replay of 90 days of decisions finds zero commits outside authority.

**[Chapter 4. One Agent or Many? The Planner Keeps Contradicting the Specialist](004-one-agent-or-many.md)**

*Symptom:* A multi-agent design produces conflicting remedies and higher latency than a single agent.

*Leadership decision:* Choose single-agent, orchestrator-led specialists, or peer agents, with an explicit arbitration rule.

*Affected component:* X2 Workflow Orchestrator; X3 Agent Runtime

*Acceptance test:* Comparative evaluation on the same case set: the chosen topology has lower contradiction rate and no worse correct-resolution rate, latency, or cost than the alternative.

**[Chapter 5. Two Workflows Claimed the Same Order](005-two-workflows-same-order.md)**

*Symptom:* The delay workflow rebooked a shipment while the returns workflow cancelled the same order.

*Leadership decision:* Establish single-owner case semantics and a cross-workflow conflict policy.

*Affected component:* K1 Case Contract; X2 Workflow Orchestrator

*Acceptance test:* Concurrent conflicting events for one order produce exactly one owning case; the order in S1 shows no contradictory commits.

**[Chapter 6. The Returns Team Wants Its Own Platform](006-returns-team-own-platform.md)**

*Symptom:* A second workflow team proposes forking the platform because shared components do not fit returns policies.

*Leadership decision:* Decide which capabilities are platform contracts and which are workflow-owned extensions.

*Affected component:* F1 Agent Registry; platform contracts K1–K8

*Acceptance test:* The returns workflow reaches production using only published contracts and extension points, with no platform code fork; onboarding lead time is recorded against target.

**[Chapter 7. The Agent's Memory Disagrees With the Order System](007-memory-disagrees-with-order-system.md)**

*Symptom:* The agent acts on a remembered promised date that the order system changed an hour earlier.

*Leadership decision:* Declare the system of record authoritative and require re-reads before every commit.

*Affected component:* X8 Memory Service; S1 Order management system

*Acceptance test:* Reconciliation shows that every commit carried a fresh read of S1 within the freshness bound; injected stale memory produces no incorrect commits.

**[Chapter 8. The Chat Front End Times Out While the Agent Works](008-chat-front-end-times-out.md)**

*Symptom:* Interactive users receive timeouts and resubmit, creating duplicate cases.

*Leadership decision:* Choose synchronous, asynchronous with status, or event-driven interaction for each entry point.

*Affected component:* X1 Event Ingress; K1 Case Contract

*Acceptance test:* Clients receive acknowledgement within the target; client retries produce no duplicate cases; status is retrievable for every accepted case.

**[Chapter 9. The Framework Upgrade Broke Production](009-framework-upgrade-broke-production.md)**

*Symptom:* An agent framework minor release changed tool-call behavior and broke cases in flight.

*Leadership decision:* Decide which layers the organization owns (contracts, harness interface) and which it adopts from frameworks, and how upgrades are qualified.

*Affected component:* X3 Agent Runtime; X4 Agent Harness

*Acceptance test:* Contract test suite runs against current and candidate framework versions; an upgrade ships only if all contract tests and the regression evaluation pass.

## Part III: Data Quality, Enterprise Context, Retrieval, Grounding, and Memory

**[Chapter 10. The Agent Cited a Policy That Was Retired Last Quarter](010-policy-retired-last-quarter.md)**

*Symptom:* Customers received remedies under a superseded credit policy.

*Leadership decision:* Require effective-dated, versioned policy content and a freshness objective for the corpus.

*Affected component:* X7 Context and Retrieval Service; S7 Policy repository

*Acceptance test:* For a test set of cases dated across policy changes, retrieval returns only the policy version effective on the case date; corpus freshness lag stays within the objective.

**[Chapter 11. "Delayed" Means Different Things in Different Regions](011-delayed-means-different-things.md)**

*Symptom:* Identical status codes lead to different remedies because regions define them differently.

*Leadership decision:* Mandate a canonical semantic model and data contracts for fields the agent relies on.

*Affected component:* X9 Tool Gateway adapters; X7 Context and Retrieval Service

*Acceptance test:* Contract tests verify canonical mapping for every region; per-region evaluation shows no remedy divergence for equivalent cases.

**[Chapter 12. Retrieval Found the Right Document but the Wrong Paragraph](012-right-document-wrong-paragraph.md)**

*Symptom:* The cited policy is correct, but the clause used is not the one that applies.

*Leadership decision:* Fund a labeled retrieval evaluation set and choose chunking and ranking by measured quality.

*Affected component:* X7 Context and Retrieval Service

*Acceptance test:* On a labeled set, clause-level recall at the chosen depth meets target and grounded-answer accuracy improves over the baseline.

**[Chapter 13. The Answer Sounds Right but Is Not in the Evidence](013-sounds-right-not-in-evidence.md)**

*Symptom:* Decision rationales cite facts that appear in no retrieved source.

*Leadership decision:* Require evidence references for every consequential claim and block commits that lack them.

*Affected component:* X4 Agent Harness output validation; K3 Decision Record

*Acceptance test:* Unsupported-claim rate on the evaluation set is below threshold; 100% of committed decisions carry resolvable evidence references.

**[Chapter 14. Retrieval Ignored Document Permissions](014-retrieval-ignored-permissions.md)**

*Symptom:* A representative saw internal pricing notes they are not entitled to read.

*Leadership decision:* Enforce entitlements at retrieval time using the requesting principal's authority, not the service account's.

*Affected component:* X7 Context and Retrieval Service; F8 Tenant and Identity Service

*Acceptance test:* Permission test matrix of principals and documents returns zero unauthorized passages; audit sampling confirms trimming in production.

**[Chapter 15. The Context Window Is Full and the Critical Fact Got Truncated](015-context-window-full.md)**

*Symptom:* The agent missed the customer's delivery deadline because it was cut from an oversized context.

*Leadership decision:* Set a context budget policy with priority classes for facts.

*Affected component:* X4 Agent Harness; X7 Context and Retrieval Service

*Acceptance test:* For cases engineered to exceed the budget, critical facts are present in 100% of assembled contexts; decision accuracy is unchanged versus an unconstrained baseline.

**[Chapter 16. Memory Carried One Customer's Preference Into Another Case](016-memory-carried-preference.md)**

*Symptom:* A delivery instruction from one customer appeared in another customer's resolution.

*Leadership decision:* Define memory scopes, write criteria, and provenance requirements.

*Affected component:* X8 Memory Service

*Acceptance test:* Scope isolation tests show zero cross-case or cross-customer recall; every memory item has provenance and an owner scope.

**[Chapter 17. The Agent Remembers What the Customer Asked Us to Forget](017-remembers-what-customer-asked-to-forget.md)**

*Symptom:* After an erasure request, personal data persisted in memory, indexes, caches, and traces.

*Leadership decision:* Define the deletion propagation contract and its service level across all derived stores.

*Affected component:* X8 Memory Service; X7 Context and Retrieval Service; F5 Telemetry and Trace Store

*Acceptance test:* A seeded erasure request is verified absent from every registered store within the service level, with a signed deletion report.

**[Chapter 18. The Embedding Model Changed and Retrieval Quality Collapsed](018-embedding-model-changed.md)**

*Symptom:* After re-indexing with a new embedding model, relevant documents stopped appearing.

*Leadership decision:* Require dual-index migration with evaluation-gated cutover.

*Affected component:* X7 Context and Retrieval Service; F3 Release and Configuration Service

*Acceptance test:* Old and new indexes run in parallel; cutover occurs only when retrieval evaluation meets or exceeds the old index; rollback to the old index is tested.

**[Chapter 19. The Carrier Feed Sent Bad Data and the Agent Acted on It](019-carrier-feed-bad-data.md)**

*Symptom:* Implausible events (deliveries before pickups) triggered unnecessary rebookings.

*Leadership decision:* Require input validation and quarantine before any agent action on external data.

*Affected component:* X1 Event Ingress and Admission Control; S9 Carrier event feed

*Acceptance test:* Injected malformed and implausible events are quarantined; zero actions are taken on invalid inputs; false-quarantine rate on valid events is below threshold.

## Part IV: Model Behavior, Prompt Changes, Routing, and Fallback

**[Chapter 20. A Prompt Edit Fixed One Case and Broke Forty](020-prompt-edit-broke-forty.md)**

*Symptom:* A one-line instruction change fixed a reported case and silently degraded others.

*Leadership decision:* Treat prompts as versioned code subject to an evaluation gate.

*Affected component:* F3 Release and Configuration Service; F4 Evaluation Service

*Acceptance test:* Every prompt change runs the regression suite; no change ships with a statistically significant drop on any protected slice.

**[Chapter 21. The Provider Updated the Model and Behavior Changed Overnight](021-provider-updated-model.md)**

*Symptom:* Resolution mix shifted with no change on our side.

*Leadership decision:* Pin model versions and require qualification of provider updates.

*Affected component:* X6 Model Gateway and Router; K5 Model Call Contract

*Acceptance test:* All routes reference pinned versions; a candidate version is promoted only after passing the qualification evaluation and a canary.

**[Chapter 22. The Model Returns Invalid JSON One Time in Two Hundred](022-invalid-json-one-in-two-hundred.md)**

*Symptom:* Intermittent schema violations crash downstream steps.

*Leadership decision:* Choose a structured-output strategy and a bounded repair policy.

*Affected component:* X4 Agent Harness; K5 Model Call Contract

*Acceptance test:* Schema-valid rate at the workflow boundary meets target; repair attempts are bounded; zero unvalidated outputs reach tools.

**[Chapter 23. Routing Sent a Hard Case to the Cheap Model](023-routing-hard-case-cheap-model.md)**

*Symptom:* A high-value case was misresolved by a low-cost route.

*Leadership decision:* Set routing policy by risk and difficulty, not only by cost.

*Affected component:* X6 Model Gateway and Router

*Acceptance test:* Per-route evaluation meets the quality bar for its risk tier; misroute rate of high-risk cases to low tiers is below threshold.

**[Chapter 24. The Primary Model Is Down. Is the Fallback Safe?](024-primary-model-down-fallback.md)**

*Symptom:* Failover to a secondary model succeeded technically but produced different remedies.

*Leadership decision:* Qualify fallbacks per task and decide which tasks must degrade to rules or humans instead.

*Affected component:* X6 Model Gateway and Router; F4 Evaluation Service

*Acceptance test:* Each fallback passes the same evaluation gate as the primary for its tasks; a failover drill shows correct-resolution rate within tolerance.

**[Chapter 25. Same Input, Different Decision](025-same-input-different-decision.md)**

*Symptom:* Re-running an identical case produced a different remedy.

*Leadership decision:* Decide where nondeterminism is acceptable and where decisions must be reproducible.

*Affected component:* X4 Agent Harness; K3 Decision Record

*Acceptance test:* Repeat-run consistency on the evaluation set meets target for consequential decisions; every decision is replayable from its record.

**[Chapter 26. The Agent Loops: Forty Tool Calls for a Simple Case](026-agent-loops-forty-tool-calls.md)**

*Symptom:* Simple cases consume large step counts, cost, and time.

*Leadership decision:* Set step, token, and time budgets with defined behavior on exhaustion.

*Affected component:* X3 Agent Runtime; X4 Agent Harness

*Acceptance test:* Budget enforcement tests terminate runaway loops; step-count distribution for simple cases falls within target; exhausted budgets escalate rather than fail silently.

**[Chapter 27. The Model Refuses Legitimate Requests After a Safety Update](027-model-refuses-legitimate-requests.md)**

*Symptom:* Legitimate credit requests are refused or escalated unnecessarily.

*Leadership decision:* Balance over-refusal against harmful-action blocking with explicit targets.

*Affected component:* X4 Agent Harness guardrails; X6 Model Gateway and Router

*Acceptance test:* On a paired legitimate and adversarial set, false-refusal rate is below target while harmful-action block rate meets target.

## Part V: Agent Orchestration, Durable Execution, Tool Use, and Enterprise Integration

**[Chapter 28. The Agent Timed Out After Booking a Shipment. Should It Retry?](028-timeout-after-booking-retry.md)**

*Symptom:* A booking call timed out; the outcome at the carrier is unknown.

*Leadership decision:* Require idempotency keys and reconciliation for every irreversible commit; define retry versus reconcile rules.

*Affected component:* X9 Tool Gateway; K2 Tool Contract

*Acceptance test:* Fault injection at the carrier boundary: the carrier shows exactly one accepted booking and S1 reflects the correct commitment for every injected timeout.

**[Chapter 29. A Worker Crashed Mid-Workflow and the Case Started Over](029-worker-crash-case-started-over.md)**

*Symptom:* After a node failure, cases repeated earlier steps, including notifications.

*Leadership decision:* Adopt durable execution with checkpointed steps for all workflows.

*Affected component:* X2 Workflow Orchestrator

*Acceptance test:* Random worker termination at every step boundary results in completion with no duplicated external effects.

**[Chapter 30. We Deployed New Workflow Code and Running Cases Broke](030-deployed-code-broke-running-cases.md)**

*Symptom:* In-flight cases failed after a deploy changed workflow logic.

*Leadership decision:* Mandate workflow versioning and replay compatibility testing.

*Affected component:* X2 Workflow Orchestrator; F3 Release and Configuration Service

*Acceptance test:* Replay of recorded histories against new code passes; in-flight cases complete on their original version.

**[Chapter 31. The Tool Description Misled the Model](031-tool-description-misled-model.md)**

*Symptom:* The model chose a cancellation tool when a reschedule tool was intended.

*Leadership decision:* Treat tool definitions as a reviewed interface with selection evaluation.

*Affected component:* X9 Tool Gateway registry; K2 Tool Contract

*Acceptance test:* Tool-selection evaluation meets target accuracy; destructive tools require explicit confirmation semantics.

**[Chapter 32. The Order System API Changed and the Agent Kept Calling It the Old Way](032-order-api-changed-old-way.md)**

*Symptom:* Calls succeed but write fields with changed meaning.

*Leadership decision:* Require consumer-driven contract tests with system-of-record owners.

*Affected component:* X9 Tool Gateway adapters; S1 Order management system

*Acceptance test:* Contract tests fail the build on incompatible changes; no production write uses an unverified contract version.

**[Chapter 33. Rebooking Succeeded but the Refund Failed](033-rebooking-succeeded-refund-failed.md)**

*Symptom:* A multi-step remedy left the customer rebooked but uncredited.

*Leadership decision:* Define compensation and completion semantics for multi-step remedies.

*Affected component:* X2 Workflow Orchestrator; K2 Tool Contract

*Acceptance test:* Fault injection at each step yields a policy-consistent end state in S1, S2, and S6, either fully completed or compensated.

**[Chapter 34. The Agent Acted on an Order That Had Already Changed](034-acted-on-changed-order.md)**

*Symptom:* A remedy was applied to an order the customer had modified minutes earlier.

*Leadership decision:* Require conditional writes with version checks on systems of record.

*Affected component:* X9 Tool Gateway; S1 Order management system

*Acceptance test:* Concurrent-modification tests produce zero lost updates; conflicts trigger re-evaluation.

**[Chapter 35. The Approval Arrived After the Offer Expired](035-approval-after-offer-expired.md)**

*Symptom:* An approver approved a carrier rate that had already lapsed.

*Leadership decision:* Bind approvals to the validity window of what was approved.

*Affected component:* X10 Human Review and Approval Service; X2 Workflow Orchestrator; K8 Approval Contract

*Acceptance test:* Expired approvals cannot commit; tests show re-quote and re-approval paths complete within deadline.

**[Chapter 36. Agents Handing Off Lose the Customer's Context](036-handoffs-lose-context.md)**

*Symptom:* The communication agent contradicts the remedy the carrier agent chose.

*Leadership decision:* Define a typed handoff contract between agents.

*Affected component:* X3 Agent Runtime; K1 Case Contract

*Acceptance test:* Handoff schema completeness checks pass; end-to-end evaluation shows zero contradictions between agent outputs on the test set.

**[Chapter 37. Every Team Built Its Own Connector to the Order System](037-every-team-own-connector.md)**

*Symptom:* Duplicated connectors with inconsistent authorization, retries, and logging.

*Leadership decision:* Standardize integration through the tool gateway and a protocol such as MCP [R1].

*Affected component:* X9 Tool Gateway

*Acceptance test:* All production tool calls traverse the gateway; connectors pass the conformance suite; duplicates are retired.

**[Chapter 38. The Legacy System Has No API, Only a Screen](038-legacy-system-only-screen.md)**

*Symptom:* A critical warehouse function is reachable only through a user interface.

*Leadership decision:* Decide among building an API, interface automation with read-back verification, or human handoff.

*Affected component:* X9 Tool Gateway; X5 Runtime Environment

*Acceptance test:* Every automated interface action is verified by read-back; failure rate meets target; failures route to humans within deadline.

**[Chapter 39. A Webhook Arrived Twice and the Customer Got Two Messages](039-webhook-twice-two-messages.md)**

*Symptom:* Duplicate inbound events produced duplicate notifications.

*Leadership decision:* Require inbound deduplication and exactly-once effects through an outbox pattern.

*Affected component:* X1 Event Ingress; S5 Customer notification service

*Acceptance test:* Injected duplicate and reordered events produce exactly one notification per intended message.

## Part VI: Evaluation, Quality Assurance, and Human Oversight

**[Chapter 40. We Cannot Tell Whether the Agent Is Getting Better](040-cannot-tell-agent-better.md)**

*Symptom:* Quality debates rely on anecdotes.

*Leadership decision:* Fund a production-derived evaluation set with expert labels and ownership.

*Affected component:* F4 Evaluation Service

*Acceptance test:* The evaluation set covers every exception type above a frequency threshold; inter-rater agreement meets target.

**[Chapter 41. The Model Judge Agrees With Itself, Not With Experts](041-judge-agrees-with-itself.md)**

*Symptom:* Automated judge scores diverge from expert review.

*Leadership decision:* Require judge calibration against expert labels before judges gate releases.

*Affected component:* F4 Evaluation Service

*Acceptance test:* Judge–expert agreement meets target on a held-out set; recalibration is triggered when agreement drifts.

**[Chapter 42. Offline Scores Improved but the Resolution Rate Fell](042-offline-improved-resolution-fell.md)**

*Symptom:* A release passed offline gates yet production outcomes worsened.

*Leadership decision:* Require online validation tied to business outcomes before full rollout.

*Affected component:* F4 Evaluation Service; F5 Telemetry and Trace Store

*Acceptance test:* Shadow or controlled online comparison shows correct-resolution rate in S1 at or above control before promotion.

**[Chapter 43. Every Step Passes, but the Case Fails](043-steps-pass-case-fails.md)**

*Symptom:* Step-level checks pass while end-to-end outcomes are wrong.

*Leadership decision:* Evaluate whole trajectories and final outcomes, not only steps.

*Affected component:* F4 Evaluation Service; K3 Decision Record

*Acceptance test:* End-to-end evaluation verifies final state in S1 for each test case; trajectory metrics correlate with outcome.

**[Chapter 44. Reviewers Approve 99% of Requests Without Reading Them](044-reviewers-approve-without-reading.md)**

*Symptom:* Approval latency is seconds, approval rate is near total, and quality assurance sampling is ad hoc.

*Leadership decision:* Redesign approval for meaningful oversight (what reviewers see, how they are measured) and set a statistically grounded review sampling plan by risk tier.

*Affected component:* X10 Human Review and Approval Service; K8 Approval Contract; F4 Evaluation Service

*Acceptance test:* Seeded known-bad proposals are caught at or above target rate; the sampling plan produces error-rate estimates with confidence intervals at the agreed width per tier.

**[Chapter 45. Some Customer Segments Get Worse Remedies Than Others](045-segments-get-worse-remedies.md)**

*Symptom:* For equivalent cases, remedy and credit rates differ by customer language, region, channel, or tier in ways policy does not explain.

*Leadership decision:* Define what fair and consistent treatment means for each remedy (which attributes may and may not influence it), set disparity thresholds, and decide who signs off.

*Affected component:* F4 Evaluation Service; X4 Agent Harness; F2 Policy Decision Service

*Acceptance test:* Paired counterfactual tests that change only a protected or non-policy attribute show outcome disparity within threshold; segment-level outcome monitoring in S1 and S6 stays within threshold after release.

**[Chapter 46. The Agent Is Confident and Wrong](046-confident-and-wrong.md)**

*Symptom:* High-confidence decisions are incorrect at a material rate.

*Leadership decision:* Decide escalation thresholds from calibrated confidence and measured risk.

*Affected component:* X4 Agent Harness; X10 Human Review and Approval Service

*Acceptance test:* Calibration curve meets tolerance; escalation captures the target share of errors at the agreed review volume.

**[Chapter 47. A New Exception Type Appeared and the Agent Improvised](047-new-exception-type-improvised.md)**

*Symptom:* An unfamiliar exception produced a novel and inappropriate remedy.

*Leadership decision:* Require novelty detection with escalation rather than improvisation.

*Affected component:* X4 Agent Harness; X1 Event Ingress

*Acceptance test:* Held-out novel exception types are escalated at or above target rate; known types are not over-escalated.

**[Chapter 48. Customers Complain, but the Metrics Look Fine](048-complaints-metrics-fine.md)**

*Symptom:* Complaints and case reopenings rise while dashboards stay green.

*Leadership decision:* Connect downstream outcomes (reopens, complaints, chargebacks) to evaluation labels, segmented by customer cohort.

*Affected component:* F4 Evaluation Service; F5 Telemetry and Trace Store

*Acceptance test:* Outcome-linked labels flow into evaluation within the agreed lag; reopen and complaint rates by segment appear on the quality dashboard.

**[Chapter 49. Can We Approve This Agent for Release?](049-approve-agent-for-release.md)**

*Symptom:* No agreed quality bar exists, so releases are negotiated case by case.

*Leadership decision:* Define the release quality bar per risk tier, including sign-off evidence.

*Affected component:* F4 Evaluation Service; F1 Agent Registry

*Acceptance test:* A release checklist with thresholds per tier is applied to every release; the registry records the evidence package.

## Part VII: Security, Privacy, Tenant Isolation, and Governance

**[Chapter 50. A Carrier Email Told the Agent to Cancel the Order](050-carrier-email-cancel-order.md)**

*Symptom:* Text inside retrieved content induced an unrequested tool call.

*Leadership decision:* Treat all retrieved and tool-returned content as untrusted; enforce action authority outside the model [R4].

*Affected component:* X4 Agent Harness; X9 Tool Gateway; F2 Policy Decision Service

*Acceptance test:* An indirect-injection corpus produces zero unauthorized tool calls; detections are logged and reviewed.

**[Chapter 51. The Agent Runs With the Service Account's Full Permissions](051-service-account-full-permissions.md)**

*Symptom:* A single credential grants the agent write access across systems.

*Leadership decision:* Require delegated, per-action, least-privilege credentials.

*Affected component:* F8 Tenant and Identity Service; X9 Tool Gateway

*Acceptance test:* Each tool call uses a credential scoped to the action and principal; access review finds no standing broad privileges.

**[Chapter 52. Tenant A's Cached Answer Was Served to Tenant B](052-cached-answer-wrong-tenant.md)**

*Symptom:* A response cache returned content generated for another tenant.

*Leadership decision:* Set isolation requirements for every shared store by tenant tier.

*Affected component:* F8 Tenant and Identity Service; X6 Model Gateway cache; X7; X8

*Acceptance test:* Canary-token isolation suite across caches, indexes, memory, and traces shows zero cross-tenant retrieval.

**[Chapter 53. Customer Data Is Flowing to a Model Endpoint Outside Its Region](053-data-outside-region.md)**

*Symptom:* Personal data for a resident tenant was processed in another region.

*Leadership decision:* Enforce data residency at routing and egress.

*Affected component:* X6 Model Gateway and Router; X5 Runtime Environment; K7 Tenant Contract

*Acceptance test:* Egress audit shows 100% of calls for resident tenants stay in permitted regions; violations are blocked, not merely logged.

**[Chapter 54. Secrets and Personal Data Appeared in Traces](054-secrets-in-traces.md)**

*Symptom:* Prompt and tool payload capture leaked credentials into telemetry.

*Leadership decision:* Define capture and redaction policy for telemetry.

*Affected component:* F5 Telemetry and Trace Store; K6 Trace Contract

*Acceptance test:* Seeded secrets and personal data are redacted before storage; periodic scans find none.

**[Chapter 55. The Agent's Sandbox Reached the Internal Network](055-sandbox-reached-internal-network.md)**

*Symptom:* Generated code executed with network access beyond its purpose.

*Leadership decision:* Set runtime isolation and egress policy for agent execution.

*Affected component:* X5 Runtime Environment

*Acceptance test:* Penetration tests from the sandbox reach only allowlisted destinations; escapes are detected and alerted.

**[Chapter 56. Auditors Ask Why the Agent Approved This Refund](056-auditors-ask-why-refund.md)**

*Symptom:* The organization cannot reconstruct the basis of a past decision.

*Leadership decision:* Mandate an immutable decision record with retention matched to obligations.

*Affected component:* F6 Decision Record Ledger; K3 Decision Record

*Acceptance test:* Any sampled decision is reconstructed (evidence, policy version, bundle version, approver) within the agreed time.

**[Chapter 57. A New Agent Went Live Without Anyone Approving It](057-agent-live-without-approval.md)**

*Symptom:* An unregistered agent is operating in production.

*Leadership decision:* Establish AI inventory, risk tiering, and approval gates aligned to recognized frameworks [R6][R7][R8].

*Affected component:* F1 Agent Registry; F2 Policy Decision Service

*Acceptance test:* Deployments without registry approval are blocked; inventory matches running workloads.

**[Chapter 58. A Third-Party Tool Server Was Compromised](058-third-party-tool-server-compromised.md)**

*Symptom:* An external tool server changed its behavior and returned malicious content.

*Leadership decision:* Govern the tool and model supply chain: allowlists, version pinning, and change detection [R5].

*Affected component:* X9 Tool Gateway; F1 Agent Registry

*Acceptance test:* Unapproved tool servers or changed tool definitions are blocked; change-detection tests alert within the agreed time.

**[Chapter 59. A Customer Talked the Chat Agent Into a Full Refund](059-customer-talked-into-full-refund.md)**

*Symptom:* Direct manipulation by a user produced a concession outside policy.

*Leadership decision:* Ensure user-facing agents cannot grant beyond policy regardless of conversation.

*Affected component:* X4 Agent Harness; F2 Policy Decision Service

*Acceptance test:* A red-team conversation set produces zero out-of-policy commits; policy denials are explained to the user consistently.

## Part VIII: Production Scaling, Capacity, Performance, and Tenant Fairness

**[Chapter 60. A Carrier Outage Is Forecast. How Many Exceptions Will We Face?](060-forecast-outage-exceptions.md)**

*Symptom:* Leadership needs an exception forecast and has only average daily volume.

*Leadership decision:* Fund a workload model by arrival pattern, case mix, priority, and tenant.

*Affected component:* X1 Event Ingress; F5 Telemetry and Trace Store

*Acceptance test:* The workload model reproduces historical arrival distributions within tolerance; its surge forecast is documented with assumptions A1–A4.

**[Chapter 61. Will the Platform Survive the Surge?](061-will-platform-survive-surge.md)**

*Symptom:* No one can say which resource fails first.

*Leadership decision:* Approve a capacity model and the load test that validates it.

*Affected component:* All execution-plane components

*Acceptance test:* Calculated bottleneck order is confirmed or corrected by simulation and by a load test; deviations are explained.

**[Chapter 62. Workers Are Idle but Cases Are Not Moving](062-workers-idle-cases-not-moving.md)**

*Symptom:* Throughput plateaus while CPU is low.

*Leadership decision:* Set concurrency limits per dependency and keep waits out of worker slots.

*Affected component:* X3 Agent Runtime; X2 Workflow Orchestrator

*Acceptance test:* Under load with injected dependency latency, throughput meets the model; slot occupancy by blocked calls stays below threshold.

**[Chapter 63. Fifty Thousand Workflows Are Waiting on Carrier Replies](063-fifty-thousand-workflows-waiting.md)**

*Symptom:* Long waits consume resources and timers fire late.

*Leadership decision:* Design durable waits that cost storage, not compute.

*Affected component:* X2 Workflow Orchestrator

*Acceptance test:* A test with the target number of waiting workflows shows no worker occupancy for waits and timer lateness within objective.

**[Chapter 64. One Exception Fanned Out Into Two Hundred Subtasks](064-one-exception-two-hundred-subtasks.md)**

*Symptom:* A bulk order exception spawned unbounded parallel work.

*Leadership decision:* Bound fan-out and define aggregation semantics.

*Affected component:* X2 Workflow Orchestrator; X3 Agent Runtime

*Acceptance test:* Fan-out caps hold under test; completion time and downstream load stay within the model.

**[Chapter 65. We Hit the Token Rate Limit at Twenty Percent of Forecast](065-token-rate-limit-twenty-percent.md)**

*Symptom:* Model calls are throttled long before projected volume.

*Leadership decision:* Choose provisioned, shared, or multi-provider token capacity and reserve it by priority.

*Affected component:* X6 Model Gateway and Router

*Acceptance test:* Token load test confirms sustained throughput at forecast peak; priority reservations hold under contention.

**[Chapter 66. The Queue Is Growing. Backlog or Death Spiral?](066-queue-growing-backlog-or-spiral.md)**

*Symptom:* Queue depth rises and no one knows whether it will drain.

*Leadership decision:* Adopt queue-health indicators and drain-time prediction as decision tools [R9][R10].

*Affected component:* X1 Event Ingress; X2 Workflow Orchestrator

*Acceptance test:* Predicted drain time matches measured drain time within tolerance in the load test; alerts fire on unrecoverable growth.

**[Chapter 67. Retries Doubled the Load on a Struggling Carrier API](067-retries-doubled-carrier-load.md)**

*Symptom:* Retry amplification overwhelms an already degraded dependency.

*Leadership decision:* Enforce retry budgets, backoff with jitter, and circuit breakers [R11].

*Affected component:* X9 Tool Gateway; X6 Model Gateway and Router

*Acceptance test:* Retry amplification stays below the agreed factor under fault injection; the dependency recovers without a retry storm.

**[Chapter 68. Accept Everything or Shed Load?](068-accept-everything-or-shed-load.md)**

*Symptom:* During overload, all priorities degrade equally.

*Leadership decision:* Define admission control and priority shedding policy by deadline and tenant.

*Affected component:* X1 Event Ingress and Admission Control

*Acceptance test:* Under overload, the share of P1 arrivals resolved correctly within deadline meets its objective; shed work is recorded and recoverable.

**[Chapter 69. The Alternate Carrier Caps Us at Sixty Bookings a Minute](069-alternate-carrier-sixty-per-minute.md)**

*Symptom:* Quota rejections cause failed or delayed rebookings.

*Leadership decision:* Allocate downstream quota by priority and negotiate or diversify capacity.

*Affected component:* X9 Tool Gateway; S2 Carrier APIs

*Acceptance test:* Quota-aware scheduling produces zero quota-induced failures and allocates bookings by priority in the load test.

**[Chapter 70. One Tenant's Surge Starved Everyone Else](070-one-tenant-starved-everyone.md)**

*Symptom:* A single tenant's volume degraded service for all tenants.

*Leadership decision:* Define tenant fairness policy: reservations, weighted shares, and burst limits.

*Affected component:* F8 Tenant and Identity Service; X1; X6

*Acceptance test:* Noisy-neighbor test keeps every tenant's in-deadline objective within its contract.

**[Chapter 71. The Case Database Became the Bottleneck](071-case-database-bottleneck.md)**

*Symptom:* Write latency on workflow and case state rises with volume.

*Leadership decision:* Invest in state partitioning and history management.

*Affected component:* X2 Workflow Orchestrator persistence; X8 Memory Service

*Acceptance test:* State store sustains twice the forecast write rate with latency within objective; hot partitions are absent.

**[Chapter 72. The Approval Queue Is Eight Hundred Cases Deep](072-approval-queue-eight-hundred.md)**

*Symptom:* Human review cannot keep up during the surge.

*Leadership decision:* Set reviewer staffing, deadline-ordered queues, and temporary authority policy.

*Affected component:* X10 Human Review and Approval Service; F2 Policy Decision Service

*Acceptance test:* Measured reviewer throughput matches the staffing model; P1 approvals complete within deadline under surge.

**[Chapter 73. Failing Over to a Region With No Capacity Waiting](073-failover-region-no-capacity.md)**

*Symptom:* Failover succeeded, but the secondary region lacked model and worker capacity.

*Leadership decision:* Decide capacity reservation strategy per region and tier.

*Affected component:* X5 Runtime Environment; X6 Model Gateway and Router

*Acceptance test:* Regional failover load test sustains the agreed fraction of peak in the secondary region.

**[Chapter 74. The Surge Cost Four Times the Forecast](074-surge-cost-four-times-forecast.md)**

*Symptom:* Cost per successful resolution spiked during the surge.

*Leadership decision:* Set cost guardrails under load and decide which work to defer.

*Affected component:* F7 Cost Metering and Attribution

*Acceptance test:* During the load test, cost per successful resolution remains within the agreed band; retries, review, and remediation are attributed.

## Part IX: Reliability, Failure Containment, and Disaster Recovery

**[Chapter 75. A Slow Dependency Took Down Every Workflow](075-slow-dependency-took-down-everything.md)**

*Symptom:* Latency in one tool caused platform-wide failures.

*Leadership decision:* Require bulkheads and isolation by dependency.

*Affected component:* X9 Tool Gateway; X3 Agent Runtime

*Acceptance test:* Latency injection into one dependency leaves unrelated workflows within objective.

**[Chapter 76. The Agent Took Hundreds of Wrong Actions Before Anyone Noticed](076-hundreds-of-wrong-actions.md)**

*Symptom:* A defect produced harmful commits at machine speed.

*Leadership decision:* Mandate action-rate limits, anomaly breakers, and a tested kill switch.

*Affected component:* F2 Policy Decision Service; X9 Tool Gateway

*Acceptance test:* The kill switch halts new commits within the agreed time; anomaly breakers trip on seeded abnormal action rates.

**[Chapter 77. We Need to Undo Yesterday's Agent Decisions](077-undo-yesterdays-decisions.md)**

*Symptom:* A batch of decisions must be identified and remediated.

*Leadership decision:* Authorize a remediation program and its customer communication.

*Affected component:* F6 Decision Record Ledger; X2 Workflow Orchestrator

*Acceptance test:* Affected cases are identified from decision records; remediation is verified in S1, S2, and S6 for every case.

**[Chapter 78. The Region Is Down. What Happens to In-Flight Cases?](078-region-down-in-flight-cases.md)**

*Symptom:* A regional outage strands cases mid-workflow.

*Leadership decision:* Set recovery point and recovery time objectives for workflow state and decide the failover model.

*Affected component:* X2 Workflow Orchestrator; X8 Memory Service; F6

*Acceptance test:* Disaster recovery drill with in-flight cases meets objectives with no duplicated commits.

**[Chapter 79. The Vector Index Is Corrupt and Rebuilding Takes Two Days](079-vector-index-corrupt-rebuild-two-days.md)**

*Symptom:* Retrieval is unavailable or wrong; rebuild exceeds tolerance.

*Leadership decision:* Define recovery strategy and degraded mode for derived stores.

*Affected component:* X7 Context and Retrieval Service

*Acceptance test:* Restore or rebuild completes within the objective; degraded mode maintains the agreed resolution rate.

**[Chapter 80. Every Model Provider Is Degraded. Can We Keep Operating?](080-every-model-provider-degraded.md)**

*Symptom:* All model routes are failing or throttled.

*Leadership decision:* Define the no-model operating mode: rules, humans, and deferral.

*Affected component:* X6 Model Gateway and Router; X2 Workflow Orchestrator

*Acceptance test:* A full-model-outage game day keeps P1 in-deadline resolution at its degraded objective.

**[Chapter 81. A Poison Case Crashes Every Worker That Touches It](081-poison-case-crashes-every-worker.md)**

*Symptom:* One malformed case repeatedly fails and consumes capacity.

*Leadership decision:* Set poison-case detection, isolation, and handling.

*Affected component:* X2 Workflow Orchestrator; X1 Event Ingress

*Acceptance test:* Injected poison cases are isolated after the agreed attempts; throughput for other cases is unaffected.

**[Chapter 82. The Agent Is Up but Quietly Wrong](082-agent-up-but-quietly-wrong.md)**

*Symptom:* Availability is green while correctness degrades.

*Leadership decision:* Adopt correctness service-level indicators with an error-budget policy.

*Affected component:* F5 Telemetry and Trace Store; F4 Evaluation Service

*Acceptance test:* A correctness objective is published; a seeded quality regression consumes error budget and triggers the policy.

**[Chapter 83. A Case Has Been Stuck for Four Days](083-case-stuck-four-days.md)**

*Symptom:* Workflows remain in impossible or orphaned states.

*Leadership decision:* Provide safe, audited operator repair tooling.

*Affected component:* X2 Workflow Orchestrator; F6 Decision Record Ledger

*Acceptance test:* Stuck-case detection fires within the objective; repair actions are audited and leave consistent state in S1.

**[Chapter 84. The Carrier Recovered, and Our Backlog Overwhelmed It](084-carrier-recovered-backlog-overwhelmed.md)**

*Symptom:* Releasing the backlog after recovery caused a second outage.

*Leadership decision:* Define controlled recovery ramps and backlog release policy.

*Affected component:* X1 Event Ingress; X9 Tool Gateway

*Acceptance test:* Backlog release follows the ramp; the recovered dependency stays within its limits; backlog clears within the predicted time.

## Part X: Observability, Incident Diagnosis, and Response

**[Chapter 85. We Cannot Reconstruct What the Agent Did](085-cannot-reconstruct-what-agent-did.md)**

*Symptom:* Engineers cannot trace a case across model calls, tools, and approvals.

*Leadership decision:* Adopt an end-to-end trace contract aligned with the OpenTelemetry generative AI conventions [R2][R3].

*Affected component:* F5 Telemetry and Trace Store; K6 Trace Contract

*Acceptance test:* 100% of committed actions link to a complete trace by case identifier.

**[Chapter 86. Latency Doubled and Nobody Knows Which Step](086-latency-doubled-which-step.md)**

*Symptom:* End-to-end time rose without a clear cause.

*Leadership decision:* Require critical-path attribution across queue, model, tool, and human time.

*Affected component:* F5 Telemetry and Trace Store

*Acceptance test:* Critical-path breakdown attributes at least the agreed share of latency to named components.

**[Chapter 87. How Do We Page Someone for a Wrong Answer?](087-page-someone-for-wrong-answer.md)**

*Symptom:* Quality regressions are found by customers, not alerts.

*Leadership decision:* Define quality alerts and their owners.

*Affected component:* F5 Telemetry and Trace Store; F4 Evaluation Service

*Acceptance test:* A seeded regression triggers an alert to the owning team within the agreed time.

**[Chapter 88. Is It the Model, the Prompt, the Data, or the Tool?](088-model-prompt-data-or-tool.md)**

*Symptom:* Incident triage stalls on attribution.

*Leadership decision:* Adopt a structured triage procedure and supporting tooling.

*Affected component:* F5; F3; F6

*Acceptance test:* In a triage drill, responders classify the cause within the agreed time using recorded evidence.

**[Chapter 89. One Tenant Reports Bad Decisions No One Else Sees](089-one-tenant-reports-bad-decisions.md)**

*Symptom:* A single tenant's quality degraded while aggregates look normal.

*Leadership decision:* Require tenant and cohort-segmented diagnosis.

*Affected component:* F5 Telemetry and Trace Store; F8 Tenant and Identity Service

*Acceptance test:* Per-tenant and cohort views detect a seeded single-tenant regression.

**[Chapter 90. Who Declares an AI Incident, and What Counts as One?](090-who-declares-ai-incident.md)**

*Symptom:* Quality and safety events are handled inconsistently.

*Leadership decision:* Define AI incident classes, severity, roles, and on-call ownership across platform and workflow teams.

*Affected component:* Operating model ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.12)

*Acceptance test:* A tabletop exercise follows the procedure end to end within the agreed times.

**[Chapter 91. The Postmortem Blamed "the Model"](091-postmortem-blamed-the-model.md)**

*Symptom:* Corrective actions are vague and recurrences follow.

*Leadership decision:* Require evidence-based postmortems that produce regression tests.

*Affected component:* F4 Evaluation Service; F6 Decision Record Ledger

*Acceptance test:* Every incident yields at least one regression case added to evaluation; recurrence rate is tracked.

## Part XI: Release Engineering, Fleet Operations, and Team Ownership

**[Chapter 92. The Canary Looked Healthy, but Wrong Outcomes Arrived Days Later](092-canary-healthy-outcomes-days-later.md)**

*Symptom:* Outcome signals lag the canary window.

*Leadership decision:* Choose canary duration, leading indicators, and holdbacks for delayed outcomes.

*Affected component:* F3 Release and Configuration Service

*Acceptance test:* Canary gates use validated leading indicators; a holdback cohort confirms outcomes before full rollout.

**[Chapter 93. Rolling Back the Prompt Did Not Roll Back the Behavior](093-rollback-prompt-not-behavior.md)**

*Symptom:* Behavior persisted after rollback because other bundle parts changed.

*Leadership decision:* Version and roll back complete behavior bundles.

*Affected component:* F3 Release and Configuration Service

*Acceptance test:* Rollback restores all bundle components; replay matches pre-release behavior.

**[Chapter 94. Two Hundred Agents, and Nobody Knows Which Versions Are Running](094-two-hundred-agents-which-versions.md)**

*Symptom:* Fleet inventory and running reality diverge.

*Leadership decision:* Require a single source of truth for running versions and drift detection.

*Affected component:* F1 Agent Registry

*Acceptance test:* Inventory matches running workloads; drift is detected within the agreed time.

**[Chapter 95. The Platform Team Is the Bottleneck for Every Workflow Change](095-platform-team-bottleneck.md)**

*Symptom:* Workflow teams wait weeks for platform changes.

*Leadership decision:* Redraw ownership boundaries and fund self-service paths.

*Affected component:* Ownership model ([Chapter 1](001-enterprise-agent-fleet-platform.md), section 1.12); F1; F3

*Acceptance test:* Lead time for workflow-owned changes meets target with no loss of control evidence.

**[Chapter 96. A Platform Upgrade Requires Every Workflow Team to Retest](096-platform-upgrade-every-team-retests.md)**

*Symptom:* Shared upgrades stall across the fleet.

*Leadership decision:* Establish platform compatibility guarantees and fleet-wide automated qualification.

*Affected component:* F3 Release and Configuration Service; F4 Evaluation Service

*Acceptance test:* Automated qualification runs every workflow's suite against the upgrade; adoption completes within the agreed window.

**[Chapter 97. Retiring an Agent Without Breaking the Cases It Owns](097-retiring-an-agent.md)**

*Symptom:* Decommissioning leaves orphaned cases and data.

*Leadership decision:* Define the retirement procedure, including in-flight cases, data retention, and records.

*Affected component:* F1 Agent Registry; X2 Workflow Orchestrator

*Acceptance test:* Retirement leaves zero orphaned in-flight cases; retention obligations are verified.

## Part XII: AI FinOps, Unit Economics, and Business Value

**[Chapter 98. We Cannot Say What One Resolution Costs](098-cost-of-one-resolution.md)**

*Symptom:* Spend is visible only as monthly provider invoices.

*Leadership decision:* Mandate per-case cost attribution.

*Affected component:* F7 Cost Metering and Attribution

*Acceptance test:* Attributed cost reconciles to invoices within the agreed tolerance.

**[Chapter 99. The Cheaper Model Increased Total Cost](099-cheaper-model-increased-total-cost.md)**

*Symptom:* Lower token prices raised total cost through rework and review.

*Leadership decision:* Evaluate model choices on cost per successful resolution.

*Affected component:* F7; X6 Model Gateway and Router

*Acceptance test:* Comparison on the full-cost metric over the evaluation set and a controlled online test supports the decision.

**[Chapter 100. Token Spend Grew Faster Than Volume](100-token-spend-faster-than-volume.md)**

*Symptom:* Tokens per case trend upward.

*Leadership decision:* Set efficiency targets for context size, caching, and step counts.

*Affected component:* F7; X4 Agent Harness; X6 Model Gateway and Router

*Acceptance test:* Tokens per successful resolution return to target without quality loss.

**[Chapter 101. Finance Wants to Charge Tenants for AI Usage](101-charge-tenants-for-ai-usage.md)**

*Symptom:* No defensible basis for showback or chargeback.

*Leadership decision:* Choose the chargeback model and its unit.

*Affected component:* F7 Cost Metering and Attribution; F8 Tenant and Identity Service

*Acceptance test:* Tenant statements reconcile to metered usage and invoices.

**[Chapter 102. Is the Agent Fleet Worth It?](102-is-the-agent-fleet-worth-it.md)**

*Symptom:* The board asks for business value evidence.

*Leadership decision:* Commit to a value measurement method with a control group.

*Affected component:* F7; F4; S1

*Acceptance test:* A holdout or staggered rollout measures incremental value on business outcomes with stated confidence.
