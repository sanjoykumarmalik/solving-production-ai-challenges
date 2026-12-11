# Source List with Retrieval Dates

Appendix B of *Solving Production AI Challenges*, kept in the companion repository so it can be updated after publication. It collects the References section of every chapter, in chapter order, numbered as in the chapter so that a bracketed citation such as [2] in the text can be found here.

47 of the 102 chapters cite external sources, with 67 reference entries in all. The remaining chapters rest only on the platform definitions in Chapter 1, stated assumptions and calculations shown in the chapter, and have no References section.

After publication, edit this file directly. When a source moves or changes, update the entry and give it a new retrieval date, and note what changed; the chapters stay tied to the first-edition retrieval dates.

## Chapter 1. The Enterprise Agent Fleet Platform

Chapter file: [book/001-enterprise-agent-fleet-platform.md](book/001-enterprise-agent-fleet-platform.md)

Retrieved 2026-12-11.

1. OpenTelemetry. *Semantic conventions for generative AI systems*, maintained in the semantic-conventions-genai repository (the former page on opentelemetry.io now points there). <https://github.com/open-telemetry/semantic-conventions-genai>
2. OpenTelemetry. *Semantic conventions for GenAI agent and framework spans* (status: Development), maintained in the semantic-conventions-genai repository. <https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md>
3. Temporal Technologies. *Temporal Workflow Definition*, sections on deterministic constraints and workflow versioning. <https://docs.temporal.io/workflow-definition>
4. Model Context Protocol. *Specification*, revision 2026-07-28, "Security and Trust & Safety." <https://modelcontextprotocol.io/specification/2026-07-28>
5. Model Context Protocol. *Versioning.* <https://modelcontextprotocol.io/docs/learn/versioning>

## Chapter 3. The Agent Issued a Credit Nobody Authorized

Chapter file: [book/003-credit-nobody-authorized.md](book/003-credit-nobody-authorized.md)

Retrieved 2026-12-11.

1. OWASP Gen AI Security Project. "LLM01:2025 Prompt Injection," Prevention and Mitigation Strategies: "Enforce privilege control and least privilege access" and "Require human approval for high-risk actions." <https://genai.owasp.org/llmrisk/llm01-prompt-injection/>
2. Hu, V. C., et al. *Guide to Attribute Based Access Control (ABAC) Definition and Considerations.* NIST Special Publication 800-162. National Institute of Standards and Technology, 2014. <https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-162.pdf>
3. Regulation (EU) 2024/1689 of the European Parliament and of the Council (Artificial Intelligence Act), Article 14 "Human oversight." <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>

## Chapter 4. One Agent or Many? The Planner Keeps Contradicting the Specialist

Chapter file: [book/004-one-agent-or-many.md](book/004-one-agent-or-many.md)

Retrieved 2026-12-11.

1. Anthropic. "Building effective agents." Published 19 December 2024. <https://www.anthropic.com/engineering/building-effective-agents>
2. Cemri, M., Pan, M. Z., Yang, S., et al. "Why Do Multi-Agent LLM Systems Fail?" arXiv:2503.13657, revised 26 October 2025. <https://arxiv.org/abs/2503.13657>

## Chapter 5. Two Workflows Claimed the Same Order

Chapter file: [book/005-two-workflows-same-order.md](book/005-two-workflows-same-order.md)

Retrieved 2026-12-11.

1. Burrows, M. "The Chubby lock service for loosely-coupled distributed systems." *Proceedings of the 7th USENIX Symposium on Operating Systems Design and Implementation (OSDI '06)*, 2006. Section 2.4, "Locks and sequencers." <https://www.usenix.org/legacy/event/osdi06/tech/full_papers/burrows/burrows_html/>

## Chapter 8. The Chat Front End Times Out While the Agent Works

Chapter file: [book/008-chat-front-end-times-out.md](book/008-chat-front-end-times-out.md)

Retrieved 2026-12-11.

1. Fielding, R., Nottingham, M., and Reschke, J., eds. *HTTP Semantics.* RFC 9110, June 2022. Section 15.3.3, "202 Accepted." <https://www.rfc-editor.org/rfc/rfc9110>
2. Jena, J., Dalal, S., and Tishkin, D. "The Idempotency-Key HTTP Header Field." Internet-Draft draft-ietf-httpapi-idempotency-key-header-09, 21 November 2026, work in progress. <https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/>

## Chapter 9. The Framework Upgrade Broke Production

Chapter file: [book/009-framework-upgrade-broke-production.md](book/009-framework-upgrade-broke-production.md)

Retrieved 2026-12-11.

1. Preston-Werner, T. *Semantic Versioning 2.0.0.* <https://semver.org/>

## Chapter 12. Retrieval Found the Right Document but the Wrong Paragraph

Chapter file: [book/012-right-document-wrong-paragraph.md](book/012-right-document-wrong-paragraph.md)

Retrieved 2026-12-11.

1. Robertson, S., and Zaragoza, H. "The Probabilistic Relevance Framework: BM25 and Beyond." *Foundations and Trends in Information Retrieval* 3, no. 4 (2009): 333–389. Author's copy: <https://staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf>
2. Cormack, G. V., Clarke, C. L. A., and Büttcher, S. "Reciprocal rank fusion outperforms Condorcet and individual rank learning methods." *Proceedings of the 32nd International ACM SIGIR Conference on Research and Development in Information Retrieval*, 2009, 758–759. Author's copy: <https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf>

## Chapter 13. The Answer Sounds Right but Is Not in the Evidence

Chapter file: [book/013-sounds-right-not-in-evidence.md](book/013-sounds-right-not-in-evidence.md)

Retrieved 2026-12-11.

1. OWASP Gen AI Security Project. "LLM09:2025 Misinformation," mitigation strategies on retrieval-augmented generation, cross-verification, and human oversight. <https://genai.owasp.org/llmrisk/llm092025-misinformation/>

## Chapter 15. The Context Window Is Full and the Critical Fact Got Truncated

Chapter file: [book/015-context-window-full.md](book/015-context-window-full.md)

Retrieved 2026-12-11.

1. Liu, N. F., Lin, K., Hewitt, J., et al. "Lost in the Middle: How Language Models Use Long Contexts." *Transactions of the Association for Computational Linguistics* 12 (2024): 157–173. <https://aclanthology.org/2024.tacl-1.9/>
2. Anthropic. "Prompt caching." Claude Platform documentation. <https://platform.claude.com/docs/en/build-with-claude/prompt-caching>

## Chapter 17. The Agent Remembers What the Customer Asked Us to Forget

Chapter file: [book/017-remembers-what-customer-asked-to-forget.md](book/017-remembers-what-customer-asked-to-forget.md)

Retrieved 2026-12-11.

1. Regulation (EU) 2016/679 of the European Parliament and of the Council (General Data Protection Regulation), Article 17, "Right to erasure ('right to be forgotten')," including paragraph 3 on exceptions. <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
2. Morris, J., Kuleshov, V., Shmatikov, V., and Rush, A. "Text Embeddings Reveal (Almost) As Much As Text." *Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing*, 2023, 12448–12460. <https://aclanthology.org/2023.emnlp-main.765>

## Chapter 21. The Provider Updated the Model and Behavior Changed Overnight

Chapter file: [book/021-provider-updated-model.md](book/021-provider-updated-model.md)

Retrieved 2026-12-11.

1. Anthropic. "Model IDs and versioning." Claude Platform Docs. <https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions>

## Chapter 22. The Model Returns Invalid JSON One Time in Two Hundred

Chapter file: [book/022-invalid-json-one-in-two-hundred.md](book/022-invalid-json-one-in-two-hundred.md)

Retrieved 2026-12-11.

1. Anthropic. "Structured outputs." Claude Platform Docs. <https://platform.claude.com/docs/en/build-with-claude/structured-outputs>

## Chapter 24. The Primary Model Is Down. Is the Fallback Safe?

Chapter file: [book/024-primary-model-down-fallback.md](book/024-primary-model-down-fallback.md)

Retrieved 2026-12-11.

1. Gabrielson, J. "Avoiding fallback in distributed systems." Amazon Builders' Library, 2019. <https://builder.aws.com/content/3EuS9Sakq7L3VLQIF3qzfMfke1Y/avoiding-fallback-in-distributed-systems> (redirected from the original aws.amazon.com/builders-library address)

## Chapter 25. Same Input, Different Decision

Chapter file: [book/025-same-input-different-decision.md](book/025-same-input-different-decision.md)

Retrieved 2026-12-11.

1. He, H., with Thinking Machines Lab. "Defeating Nondeterminism in LLM Inference." Thinking Machines Lab: Connectionism, 10 September 2025. <https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/>

## Chapter 26. The Agent Loops: Forty Tool Calls for a Simple Case

Chapter file: [book/026-agent-loops-forty-tool-calls.md](book/026-agent-loops-forty-tool-calls.md)

Retrieved 2026-12-11.

1. OWASP Foundation, OWASP Top 10 for LLM Applications project. "LLM10:2025 Unbounded Consumption." <https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/>
2. Anthropic. "Building effective agents." 19 December 2024. <https://www.anthropic.com/engineering/building-effective-agents>

## Chapter 27. The Model Refuses Legitimate Requests After a Safety Update

Chapter file: [book/027-model-refuses-legitimate-requests.md](book/027-model-refuses-legitimate-requests.md)

Retrieved 2026-12-11.

1. Anthropic. "Structured outputs." Claude Platform Docs. <https://platform.claude.com/docs/en/build-with-claude/structured-outputs>

## Chapter 28. The Agent Timed Out After Booking a Shipment. Should It Retry?

Chapter file: [book/028-timeout-after-booking-retry.md](book/028-timeout-after-booking-retry.md)

Retrieved 2026-12-11.

1. Featonby, M. "Making retries safe with idempotent APIs." Amazon Builders' Library. <https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/>
2. Temporal Technologies. "Activity Definition." Temporal Documentation. <https://docs.temporal.io/activity-definition>

## Chapter 29. A Worker Crashed Mid-Workflow and the Case Started Over

Chapter file: [book/029-worker-crash-case-started-over.md](book/029-worker-crash-case-started-over.md)

Retrieved 2026-12-11.

1. Temporal Technologies. "Temporal Workflow Execution overview." Temporal Documentation. <https://docs.temporal.io/workflow-execution>

## Chapter 30. We Deployed New Workflow Code and Running Cases Broke

Chapter file: [book/030-deployed-code-broke-running-cases.md](book/030-deployed-code-broke-running-cases.md)

Retrieved 2026-12-11.

1. Temporal Technologies. "Temporal Workflow Definition." Temporal Documentation. <https://docs.temporal.io/workflow-definition>

## Chapter 31. The Tool Description Misled the Model

Chapter file: [book/031-tool-description-misled-model.md](book/031-tool-description-misled-model.md)

Retrieved 2026-12-11.

1. Model Context Protocol. "Tools." Specification, revision 2026-07-28. <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>

## Chapter 32. The Order System API Changed and the Agent Kept Calling It the Old Way

Chapter file: [book/032-order-api-changed-old-way.md](book/032-order-api-changed-old-way.md)

Retrieved 2026-12-11.

1. Robinson, I. "Consumer-Driven Contracts: A Service Evolution Pattern." martinfowler.com, 12 June 2006. <https://martinfowler.com/articles/consumerDrivenContracts.html>

## Chapter 33. Rebooking Succeeded but the Refund Failed

Chapter file: [book/033-rebooking-succeeded-refund-failed.md](book/033-rebooking-succeeded-refund-failed.md)

Retrieved 2026-12-11.

1. Garcia-Molina, H., and K. Salem. "Sagas." In *Proceedings of the 1987 ACM SIGMOD International Conference on Management of Data*, 249–259. Also issued as Princeton University Department of Computer Science Technical Report TR-070-87, January 1987, freely available: <https://www.cs.princeton.edu/research/techreps/598>

## Chapter 34. The Agent Acted on an Order That Had Already Changed

Chapter file: [book/034-acted-on-changed-order.md](book/034-acted-on-changed-order.md)

Retrieved 2026-12-11.

1. Fielding, R., M. Nottingham, and J. Reschke, eds. *HTTP Semantics*. RFC 9110, June 2022. Sections 8.8.3 (ETag), 13.1.1 (If-Match), and 15.5.13 (412 Precondition Failed). <https://datatracker.ietf.org/doc/html/rfc9110>

## Chapter 36. Agents Handing Off Lose the Customer's Context

Chapter file: [book/036-handoffs-lose-context.md](book/036-handoffs-lose-context.md)

Retrieved 2026-12-11.

1. Cemri, M., M. Z. Pan, S. Yang, L. A. Agrawal, et al. "Why Do Multi-Agent LLM Systems Fail?" arXiv:2503.13657. <https://arxiv.org/abs/2503.13657>

## Chapter 37. Every Team Built Its Own Connector to the Order System

Chapter file: [book/037-every-team-own-connector.md](book/037-every-team-own-connector.md)

Retrieved 2026-12-11.

1. Model Context Protocol. "Tools." Specification, revision 2026-07-28. <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>

## Chapter 39. A Webhook Arrived Twice and the Customer Got Two Messages

Chapter file: [book/039-webhook-twice-two-messages.md](book/039-webhook-twice-two-messages.md)

Retrieved 2026-12-11.

1. Richardson, C. "Pattern: Transactional outbox." microservices.io. <https://microservices.io/patterns/data/transactional-outbox.html>

## Chapter 41. The Model Judge Agrees With Itself, Not With Experts

Chapter file: [book/041-judge-agrees-with-itself.md](book/041-judge-agrees-with-itself.md)

Retrieved 2026-12-11.

1. Zheng, L., et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." NeurIPS 2023 Datasets and Benchmarks Track. arXiv:2306.05685. <https://arxiv.org/abs/2306.05685>

## Chapter 44. Reviewers Approve 99% of Requests Without Reading Them

Chapter file: [book/044-reviewers-approve-without-reading.md](book/044-reviewers-approve-without-reading.md)

Retrieved 2026-12-11.

1. European Parliament and Council of the European Union. Regulation (EU) 2024/1689 (Artificial Intelligence Act), Article 14 "Human oversight," paragraph 4(b). Text as reproduced at <https://artificialintelligenceact.eu/article/14/>; official text in the Official Journal of the European Union, L series, 12 July 2024, <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>.

## Chapter 45. Some Customer Segments Get Worse Remedies Than Others

Chapter file: [book/045-segments-get-worse-remedies.md](book/045-segments-get-worse-remedies.md)

Retrieved 2026-12-11.

1. National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1, January 2023, Section 3, "AI Risks and Trustworthiness." <https://airc.nist.gov/airmf-resources/airmf/3-sec-characteristics/>; full text <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf>

## Chapter 46. The Agent Is Confident and Wrong

Chapter file: [book/046-confident-and-wrong.md](book/046-confident-and-wrong.md)

Retrieved 2026-12-11.

1. Guo, C., G. Pleiss, Y. Sun, and K. Q. Weinberger. "On Calibration of Modern Neural Networks." *Proceedings of the 34th International Conference on Machine Learning*, PMLR 70 (2017): 1321–1330. <https://proceedings.mlr.press/v70/guo17a.html>

## Chapter 50. A Carrier Email Told the Agent to Cancel the Order

Chapter file: [book/050-carrier-email-cancel-order.md](book/050-carrier-email-cancel-order.md)

Retrieved 2026-12-11.

1. OWASP Foundation, OWASP Gen AI Security Project. "LLM01:2025 Prompt Injection." <https://genai.owasp.org/llmrisk/llm01-prompt-injection/>

## Chapter 51. The Agent Runs With the Service Account's Full Permissions

Chapter file: [book/051-service-account-full-permissions.md](book/051-service-account-full-permissions.md)

Retrieved 2026-12-11.

1. Jones, M., A. Nadalin, B. Campbell (ed.), J. Bradley, and C. Mortimore. *OAuth 2.0 Token Exchange*. RFC 8693, January 2020. <https://datatracker.ietf.org/doc/html/rfc8693>

## Chapter 54. Secrets and Personal Data Appeared in Traces

Chapter file: [book/054-secrets-in-traces.md](book/054-secrets-in-traces.md)

Retrieved 2026-12-11.

1. OpenTelemetry. *Semantic conventions for generative AI*, "Generative AI spans" (section "Content capture configuration") and attribute registry entry `gen_ai.input.messages`. Status: Development. <https://github.com/open-telemetry/semantic-conventions-genai> (files `docs/gen-ai/gen-ai-spans.md` and `docs/registry/attributes/gen-ai.md`).

## Chapter 55. The Agent's Sandbox Reached the Internal Network

Chapter file: [book/055-sandbox-reached-internal-network.md](book/055-sandbox-reached-internal-network.md)

Retrieved 2026-12-11.

1. OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications 2026*, "ASI05: Unexpected Code Execution (RCE)." <https://genai.owasp.org/agentic-applications-2026/asi05-unexpected-code-execution-rce/>

## Chapter 56. Auditors Ask Why the Agent Approved This Refund

Chapter file: [book/056-auditors-ask-why-refund.md](book/056-auditors-ask-why-refund.md)

Retrieved 2026-12-11.

1. Regulation (EU) 2024/1689 (Artificial Intelligence Act), Article 12 "Record-keeping." Text consulted at <https://artificialintelligenceact.eu/article/12/>; official text <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>.

## Chapter 57. A New Agent Went Live Without Anyone Approving It

Chapter file: [book/057-agent-live-without-approval.md](book/057-agent-live-without-approval.md)

Retrieved 2026-12-11.

1. National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1, January 2023, Section 5 "AI RMF Core" (GOVERN 1.6, GOVERN 1.7, MAP 1.1). <https://airc.nist.gov/airmf-resources/airmf/5-sec-core/>
2. Regulation (EU) 2024/1689 (Artificial Intelligence Act), Article 14 "Human oversight." <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>

## Chapter 58. A Third-Party Tool Server Was Compromised

Chapter file: [book/058-third-party-tool-server-compromised.md](book/058-third-party-tool-server-compromised.md)

Retrieved 2026-12-11.

1. Model Context Protocol. *Specification, revision 2026-07-28*, "Tools" (Capabilities, List Changed Notification, Tool data type, Security Considerations). <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>
2. OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications 2026*, "ASI04: Agentic Supply Chain Vulnerabilities." <https://genai.owasp.org/agentic-applications-2026/asi04-agentic-supply-chain-vulnerabilities/>

## Chapter 59. A Customer Talked the Chat Agent Into a Full Refund

Chapter file: [book/059-customer-talked-into-full-refund.md](book/059-customer-talked-into-full-refund.md)

Retrieved 2026-12-11.

1. OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2025*, "LLM01:2025 Prompt Injection." <https://genai.owasp.org/llmrisk/llm01-prompt-injection/>

## Chapter 65. We Hit the Token Rate Limit at Twenty Percent of Forecast

Chapter file: [book/065-token-rate-limit-twenty-percent.md](book/065-token-rate-limit-twenty-percent.md)

Retrieved 2026-12-11.

1. Anthropic. "Rate limits," Claude Developer Platform documentation. <https://platform.claude.com/docs/en/api/rate-limits>

## Chapter 66. The Queue Is Growing. Backlog or Death Spiral?

Chapter file: [book/066-queue-growing-backlog-or-spiral.md](book/066-queue-growing-backlog-or-spiral.md)

Retrieved 2026-12-11.

1. Ulrich, M. "Addressing Cascading Failures," [Chapter 22](book/022-invalid-json-one-in-two-hundred.md) in Beyer, B., C. Jones, J. Petoff and N. R. Murphy (eds.), *Site Reliability Engineering: How Google Runs Production Systems*. O'Reilly, 2016. <https://sre.google/sre-book/addressing-cascading-failures/>

## Chapter 67. Retries Doubled the Load on a Struggling Carrier API

Chapter file: [book/067-retries-doubled-carrier-load.md](book/067-retries-doubled-carrier-load.md)

Retrieved 2026-12-11.

1. Brooker, M. "Timeouts, retries, and backoff with jitter." Amazon Builders' Library. Original URL <https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/>, which redirected at retrieval to <https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter>.
2. Forero Cuervo, A. "Handling Overload," [Chapter 21](book/021-provider-updated-model.md) in Beyer, B., C. Jones, J. Petoff and N. R. Murphy (eds.), *Site Reliability Engineering: How Google Runs Production Systems*. O'Reilly, 2016. <https://sre.google/sre-book/handling-overload/>
3. Ulrich, M. "Addressing Cascading Failures," [Chapter 22](book/022-invalid-json-one-in-two-hundred.md) in the same volume. <https://sre.google/sre-book/addressing-cascading-failures/>

## Chapter 68. Accept Everything or Shed Load?

Chapter file: [book/068-accept-everything-or-shed-load.md](book/068-accept-everything-or-shed-load.md)

Retrieved 2026-12-11.

1. Forero Cuervo, A. "Handling Overload," [Chapter 21](book/021-provider-updated-model.md) in Beyer, B., C. Jones, J. Petoff and N. R. Murphy (eds.), *Site Reliability Engineering: How Google Runs Production Systems*. O'Reilly, 2016. <https://sre.google/sre-book/handling-overload/>
2. Ulrich, M. "Addressing Cascading Failures," [Chapter 22](book/022-invalid-json-one-in-two-hundred.md) in the same volume. <https://sre.google/sre-book/addressing-cascading-failures/>

## Chapter 75. A Slow Dependency Took Down Every Workflow

Chapter file: [book/075-slow-dependency-took-down-everything.md](book/075-slow-dependency-took-down-everything.md)

Retrieved 2026-12-11.

1. OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications 2026*, "ASI08: Cascading Failures." <https://genai.owasp.org/agentic-applications-2026/asi08-cascading-failures/>

## Chapter 82. The Agent Is Up but Quietly Wrong

Chapter file: [book/082-agent-up-but-quietly-wrong.md](book/082-agent-up-but-quietly-wrong.md)

[1] Thurgood, S. "Example Error Budget Policy." In *The Site Reliability Workbook*, Google. https://sre.google/workbook/error-budget-policy/. Retrieved 2026-12-11.

## Chapter 85. We Cannot Reconstruct What the Agent Did

Chapter file: [book/085-cannot-reconstruct-what-agent-did.md](book/085-cannot-reconstruct-what-agent-did.md)

Retrieved 2026-12-11. All three documents are marked Development status.

1. OpenTelemetry. *Semantic Conventions for GenAI agent and framework spans* (`docs/gen-ai/gen-ai-agent-spans.md`). <https://github.com/open-telemetry/semantic-conventions-genai>
2. OpenTelemetry. *Execute Tool* semantic conventions (`docs/gen-ai/execute-tool.md`). <https://github.com/open-telemetry/semantic-conventions-genai>
3. OpenTelemetry. *Client Inference* semantic conventions (`docs/gen-ai/client-inference.md`). <https://github.com/open-telemetry/semantic-conventions-genai>

## Chapter 90. Who Declares an AI Incident, and What Counts as One?

Chapter file: [book/090-who-declares-ai-incident.md](book/090-who-declares-ai-incident.md)

Retrieved 2026-12-11.

1. National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1, Core: GOVERN 4.3 and MANAGE 4.3. <https://airc.nist.gov/airmf-resources/airmf/5-sec-core/>

## Chapter 91. The Postmortem Blamed "the Model"

Chapter file: [book/091-postmortem-blamed-the-model.md](book/091-postmortem-blamed-the-model.md)

Retrieved 2026-12-11.

1. Lunney, J., and Lueder, S. "Postmortem Culture: Learning from Failure." In *Site Reliability Engineering*, Google. <https://sre.google/sre-book/postmortem-culture/>
