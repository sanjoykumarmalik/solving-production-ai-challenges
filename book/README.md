<p align="center"><img src="images/cover.jpg" width="320" alt="Solving Production AI Challenges by Sanjoy Kumar Malik"></p>

# Solving Production AI Challenges

**A Field Guide for Technology Leaders and Architects**

**Sanjoy Kumar Malik**

The full text of the book in Markdown, one file per chapter. Chapter 1 defines the Enterprise Agent Fleet Platform, the running system every later chapter refers to; Chapters 2 to 102 each address one production AI challenge. Every chapter's references are collected in [SOURCES.md](../SOURCES.md). Read the [Copyright and Notices](000a-title-and-copyright.md#copyright-and-notices) page, including the limitation of liability, before you rely on any code, configuration or runbook.

## Front matter

- [Title, Copyright and Notices](000a-title-and-copyright.md)
- [Preface](000b-preface.md)
- [Annotated Table of Contents](000c-annotated-table-of-contents.md)

## Part I: The Enterprise Agent Fleet Platform

- [Chapter 1. The Enterprise Agent Fleet Platform](001-enterprise-agent-fleet-platform.md)

## Part II: Architecture Decisions, Workflow Design, and Boundaries of Agent Autonomy

- [Chapter 2. The Demo Agent Resolved Every Exception. Should It Replace the Workflow?](002-demo-agent-replace-workflow.md)
- [Chapter 3. The Agent Issued a Credit Nobody Authorized](003-credit-nobody-authorized.md)
- [Chapter 4. One Agent or Many? The Planner Keeps Contradicting the Specialist](004-one-agent-or-many.md)
- [Chapter 5. Two Workflows Claimed the Same Order](005-two-workflows-same-order.md)
- [Chapter 6. The Returns Team Wants Its Own Platform](006-returns-team-own-platform.md)
- [Chapter 7. The Agent's Memory Disagrees With the Order System](007-memory-disagrees-with-order-system.md)
- [Chapter 8. The Chat Front End Times Out While the Agent Works](008-chat-front-end-times-out.md)
- [Chapter 9. The Framework Upgrade Broke Production](009-framework-upgrade-broke-production.md)

## Part III: Data Quality, Enterprise Context, Retrieval, Grounding, and Memory

- [Chapter 10. The Agent Cited a Policy That Was Retired Last Quarter](010-policy-retired-last-quarter.md)
- [Chapter 11. "Delayed" Means Different Things in Different Regions](011-delayed-means-different-things.md)
- [Chapter 12. Retrieval Found the Right Document but the Wrong Paragraph](012-right-document-wrong-paragraph.md)
- [Chapter 13. The Answer Sounds Right but Is Not in the Evidence](013-sounds-right-not-in-evidence.md)
- [Chapter 14. Retrieval Ignored Document Permissions](014-retrieval-ignored-permissions.md)
- [Chapter 15. The Context Window Is Full and the Critical Fact Got Truncated](015-context-window-full.md)
- [Chapter 16. Memory Carried One Customer's Preference Into Another Case](016-memory-carried-preference.md)
- [Chapter 17. The Agent Remembers What the Customer Asked Us to Forget](017-remembers-what-customer-asked-to-forget.md)
- [Chapter 18. The Embedding Model Changed and Retrieval Quality Collapsed](018-embedding-model-changed.md)
- [Chapter 19. The Carrier Feed Sent Bad Data and the Agent Acted on It](019-carrier-feed-bad-data.md)

## Part IV: Model Behavior, Prompt Changes, Routing, and Fallback

- [Chapter 20. A Prompt Edit Fixed One Case and Broke Forty](020-prompt-edit-broke-forty.md)
- [Chapter 21. The Provider Updated the Model and Behavior Changed Overnight](021-provider-updated-model.md)
- [Chapter 22. The Model Returns Invalid JSON One Time in Two Hundred](022-invalid-json-one-in-two-hundred.md)
- [Chapter 23. Routing Sent a Hard Case to the Cheap Model](023-routing-hard-case-cheap-model.md)
- [Chapter 24. The Primary Model Is Down. Is the Fallback Safe?](024-primary-model-down-fallback.md)
- [Chapter 25. Same Input, Different Decision](025-same-input-different-decision.md)
- [Chapter 26. The Agent Loops: Forty Tool Calls for a Simple Case](026-agent-loops-forty-tool-calls.md)
- [Chapter 27. The Model Refuses Legitimate Requests After a Safety Update](027-model-refuses-legitimate-requests.md)

## Part V: Agent Orchestration, Durable Execution, Tool Use, and Enterprise Integration

- [Chapter 28. The Agent Timed Out After Booking a Shipment. Should It Retry?](028-timeout-after-booking-retry.md)
- [Chapter 29. A Worker Crashed Mid-Workflow and the Case Started Over](029-worker-crash-case-started-over.md)
- [Chapter 30. We Deployed New Workflow Code and Running Cases Broke](030-deployed-code-broke-running-cases.md)
- [Chapter 31. The Tool Description Misled the Model](031-tool-description-misled-model.md)
- [Chapter 32. The Order System API Changed and the Agent Kept Calling It the Old Way](032-order-api-changed-old-way.md)
- [Chapter 33. Rebooking Succeeded but the Refund Failed](033-rebooking-succeeded-refund-failed.md)
- [Chapter 34. The Agent Acted on an Order That Had Already Changed](034-acted-on-changed-order.md)
- [Chapter 35. The Approval Arrived After the Offer Expired](035-approval-after-offer-expired.md)
- [Chapter 36. Agents Handing Off Lose the Customer's Context](036-handoffs-lose-context.md)
- [Chapter 37. Every Team Built Its Own Connector to the Order System](037-every-team-own-connector.md)
- [Chapter 38. The Legacy System Has No API, Only a Screen](038-legacy-system-only-screen.md)
- [Chapter 39. A Webhook Arrived Twice and the Customer Got Two Messages](039-webhook-twice-two-messages.md)

## Part VI: Evaluation, Quality Assurance, and Human Oversight

- [Chapter 40. We Cannot Tell Whether the Agent Is Getting Better](040-cannot-tell-agent-better.md)
- [Chapter 41. The Model Judge Agrees With Itself, Not With Experts](041-judge-agrees-with-itself.md)
- [Chapter 42. Offline Scores Improved but the Resolution Rate Fell](042-offline-improved-resolution-fell.md)
- [Chapter 43. Every Step Passes, but the Case Fails](043-steps-pass-case-fails.md)
- [Chapter 44. Reviewers Approve 99% of Requests Without Reading Them](044-reviewers-approve-without-reading.md)
- [Chapter 45. Some Customer Segments Get Worse Remedies Than Others](045-segments-get-worse-remedies.md)
- [Chapter 46. The Agent Is Confident and Wrong](046-confident-and-wrong.md)
- [Chapter 47. A New Exception Type Appeared and the Agent Improvised](047-new-exception-type-improvised.md)
- [Chapter 48. Customers Complain, but the Metrics Look Fine](048-complaints-metrics-fine.md)
- [Chapter 49. Can We Approve This Agent for Release?](049-approve-agent-for-release.md)

## Part VII: Security, Privacy, Tenant Isolation, and Governance

- [Chapter 50. A Carrier Email Told the Agent to Cancel the Order](050-carrier-email-cancel-order.md)
- [Chapter 51. The Agent Runs With the Service Account's Full Permissions](051-service-account-full-permissions.md)
- [Chapter 52. Tenant A's Cached Answer Was Served to Tenant B](052-cached-answer-wrong-tenant.md)
- [Chapter 53. Customer Data Is Flowing to a Model Endpoint Outside Its Region](053-data-outside-region.md)
- [Chapter 54. Secrets and Personal Data Appeared in Traces](054-secrets-in-traces.md)
- [Chapter 55. The Agent's Sandbox Reached the Internal Network](055-sandbox-reached-internal-network.md)
- [Chapter 56. Auditors Ask Why the Agent Approved This Refund](056-auditors-ask-why-refund.md)
- [Chapter 57. A New Agent Went Live Without Anyone Approving It](057-agent-live-without-approval.md)
- [Chapter 58. A Third-Party Tool Server Was Compromised](058-third-party-tool-server-compromised.md)
- [Chapter 59. A Customer Talked the Chat Agent Into a Full Refund](059-customer-talked-into-full-refund.md)

## Part VIII: Production Scaling, Capacity, Performance, and Tenant Fairness

- [Chapter 60. A Carrier Outage Is Forecast. How Many Exceptions Will We Face?](060-forecast-outage-exceptions.md)
- [Chapter 61. Will the Platform Survive the Surge?](061-will-platform-survive-surge.md)
- [Chapter 62. Workers Are Idle but Cases Are Not Moving](062-workers-idle-cases-not-moving.md)
- [Chapter 63. Fifty Thousand Workflows Are Waiting on Carrier Replies](063-fifty-thousand-workflows-waiting.md)
- [Chapter 64. One Exception Fanned Out Into Two Hundred Subtasks](064-one-exception-two-hundred-subtasks.md)
- [Chapter 65. We Hit the Token Rate Limit at Twenty Percent of Forecast](065-token-rate-limit-twenty-percent.md)
- [Chapter 66. The Queue Is Growing. Backlog or Death Spiral?](066-queue-growing-backlog-or-spiral.md)
- [Chapter 67. Retries Doubled the Load on a Struggling Carrier API](067-retries-doubled-carrier-load.md)
- [Chapter 68. Accept Everything or Shed Load?](068-accept-everything-or-shed-load.md)
- [Chapter 69. The Alternate Carrier Caps Us at Sixty Bookings a Minute](069-alternate-carrier-sixty-per-minute.md)
- [Chapter 70. One Tenant's Surge Starved Everyone Else](070-one-tenant-starved-everyone.md)
- [Chapter 71. The Case Database Became the Bottleneck](071-case-database-bottleneck.md)
- [Chapter 72. The Approval Queue Is Eight Hundred Cases Deep](072-approval-queue-eight-hundred.md)
- [Chapter 73. Failing Over to a Region With No Capacity Waiting](073-failover-region-no-capacity.md)
- [Chapter 74. The Surge Cost Four Times the Forecast](074-surge-cost-four-times-forecast.md)

## Part IX: Reliability, Failure Containment, and Disaster Recovery

- [Chapter 75. A Slow Dependency Took Down Every Workflow](075-slow-dependency-took-down-everything.md)
- [Chapter 76. The Agent Took Hundreds of Wrong Actions Before Anyone Noticed](076-hundreds-of-wrong-actions.md)
- [Chapter 77. We Need to Undo Yesterday's Agent Decisions](077-undo-yesterdays-decisions.md)
- [Chapter 78. The Region Is Down. What Happens to In-Flight Cases?](078-region-down-in-flight-cases.md)
- [Chapter 79. The Vector Index Is Corrupt and Rebuilding Takes Two Days](079-vector-index-corrupt-rebuild-two-days.md)
- [Chapter 80. Every Model Provider Is Degraded. Can We Keep Operating?](080-every-model-provider-degraded.md)
- [Chapter 81. A Poison Case Crashes Every Worker That Touches It](081-poison-case-crashes-every-worker.md)
- [Chapter 82. The Agent Is Up but Quietly Wrong](082-agent-up-but-quietly-wrong.md)
- [Chapter 83. A Case Has Been Stuck for Four Days](083-case-stuck-four-days.md)
- [Chapter 84. The Carrier Recovered, and Our Backlog Overwhelmed It](084-carrier-recovered-backlog-overwhelmed.md)

## Part X: Observability, Incident Diagnosis, and Response

- [Chapter 85. We Cannot Reconstruct What the Agent Did](085-cannot-reconstruct-what-agent-did.md)
- [Chapter 86. Latency Doubled and Nobody Knows Which Step](086-latency-doubled-which-step.md)
- [Chapter 87. How Do We Page Someone for a Wrong Answer?](087-page-someone-for-wrong-answer.md)
- [Chapter 88. Is It the Model, the Prompt, the Data, or the Tool?](088-model-prompt-data-or-tool.md)
- [Chapter 89. One Tenant Reports Bad Decisions No One Else Sees](089-one-tenant-reports-bad-decisions.md)
- [Chapter 90. Who Declares an AI Incident, and What Counts as One?](090-who-declares-ai-incident.md)
- [Chapter 91. The Postmortem Blamed "the Model"](091-postmortem-blamed-the-model.md)

## Part XI: Release Engineering, Fleet Operations, and Team Ownership

- [Chapter 92. The Canary Looked Healthy, but Wrong Outcomes Arrived Days Later](092-canary-healthy-outcomes-days-later.md)
- [Chapter 93. Rolling Back the Prompt Did Not Roll Back the Behavior](093-rollback-prompt-not-behavior.md)
- [Chapter 94. Two Hundred Agents, and Nobody Knows Which Versions Are Running](094-two-hundred-agents-which-versions.md)
- [Chapter 95. The Platform Team Is the Bottleneck for Every Workflow Change](095-platform-team-bottleneck.md)
- [Chapter 96. A Platform Upgrade Requires Every Workflow Team to Retest](096-platform-upgrade-every-team-retests.md)
- [Chapter 97. Retiring an Agent Without Breaking the Cases It Owns](097-retiring-an-agent.md)

## Part XII: AI FinOps, Unit Economics, and Business Value

- [Chapter 98. We Cannot Say What One Resolution Costs](098-cost-of-one-resolution.md)
- [Chapter 99. The Cheaper Model Increased Total Cost](099-cheaper-model-increased-total-cost.md)
- [Chapter 100. Token Spend Grew Faster Than Volume](100-token-spend-faster-than-volume.md)
- [Chapter 101. Finance Wants to Charge Tenants for AI Usage](101-charge-tenants-for-ai-usage.md)
- [Chapter 102. Is the Agent Fleet Worth It?](102-is-the-agent-fleet-worth-it.md)

## Appendices and back matter

- [Appendix A. Platform Reference: Components, Contracts, and Assumptions](103-appendix-a-platform-reference.md)
- [Appendix B. Source List with Retrieval Dates](104-appendix-b-source-list.md)
- [Acronyms and Abbreviations](105-acronyms-and-abbreviations.md)
- [Index](106-index.md)
- [About the Author](107-about-the-author.md)
