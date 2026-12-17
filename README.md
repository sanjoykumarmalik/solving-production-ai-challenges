# Solving Production AI Challenges

The full text of *Solving Production AI Challenges: A Field Guide for Technology Leaders and Architects*, for CTOs, Heads of AI, Chief AI Officers and Principal Architects. One Markdown file per chapter; diagrams are Mermaid, which GitHub renders in place.

<p align="center"><img src="book/images/cover.jpg" height="2400" width="1600" alt="Solving Production AI Challenges by Sanjoy Kumar Malik"></p>

**Read the book:** start at [book/](book/README.md), which has a linked table of contents. The [annotated table of contents](book/000c-annotated-table-of-contents.md) maps every challenge to its symptom, leadership decision, affected platform component and acceptance test.

**Repository:** https://github.com/sanjoykumarmalik/solving-production-ai-challenges

---

<p align="center"><a href="https://sanjoykumarmalik.substack.com/subscribe" target="_blank"><img src="https://raw.githubusercontent.com/sanjoykumarmalik/the-boardroom-ai-handbook/main/book/images/subscribe-to-substack.png" width="418" alt="Agentic AI Engineering"/></a></p>
<p align="center"><a href="https://sanjoykumarmalik.substack.com/subscribe" target="_blank">Subscribe to Agentic AI Engineering Publication</a></p>

---

## What the book covers

Chapter 1 defines the **Enterprise Agent Fleet Platform**, one running system that every later chapter refers to, with fixed identifiers for its components (F1–F8, X1–X10), external systems (S1–S9), contracts (K1–K8) and workload assumptions (A1–A12). Chapters 2 to 102 each address one production AI challenge and answer four questions:

1. What exactly is the challenge?
2. What evidence establishes its cause?
3. What should I direct my engineering teams to do?
4. How will we verify that the solution works?

Every challenge chapter uses the same six sections: *Decision brief, Diagnosis, Prescriptive solution, Engineering execution, Verification* and *Leadership directive*.

| Part | Subject | Chapters |
| :--- | :--- | :--- |
| I | The Enterprise Agent Fleet Platform | [1](book/001-enterprise-agent-fleet-platform.md) |
| II | Architecture decisions, workflow design, and boundaries of agent autonomy | [2](book/002-demo-agent-replace-workflow.md)–9 |
| III | Data quality, enterprise context, retrieval, grounding, and memory | [10](book/010-policy-retired-last-quarter.md)–19 |
| IV | Model behavior, prompt changes, routing, and fallback | [20](book/020-prompt-edit-broke-forty.md)–27 |
| V | Agent orchestration, durable execution, tool use, and enterprise integration | [28](book/028-timeout-after-booking-retry.md)–39 |
| VI | Evaluation, quality assurance, and human oversight | [40](book/040-cannot-tell-agent-better.md)–49 |
| VII | Security, privacy, tenant isolation, and governance | [50](book/050-carrier-email-cancel-order.md)–59 |
| VIII | Production scaling, capacity, performance, and tenant fairness | [60](book/060-forecast-outage-exceptions.md)–74 |
| IX | Reliability, failure containment, and disaster recovery | [75](book/075-slow-dependency-took-down-everything.md)–84 |
| X | Observability, incident diagnosis, and response | [85](book/085-cannot-reconstruct-what-agent-did.md)–91 |
| XI | Release engineering, fleet operations, and team ownership | [92](book/092-canary-healthy-outcomes-days-later.md)–97 |
| XII | AI FinOps, unit economics, and business value | [98](book/098-cost-of-one-resolution.md)–102 |

## Labels

Every incident narrative is marked **Illustrative incident**: it is constructed for teaching and describes no specific organization, customer or event. Every number carries one of these labels:

| Label | Meaning |
| :--- | :--- |
| Calculated expectation | Arithmetic from stated assumptions. Redo it with your own figures. |
| Simulated result | Output of a model or simulation shown in the chapter, which you can rebuild and rerun. |
| Measured | A figure taken from a cited primary source. |

The book uses no company or person names, real or fictitious. Systems and roles appear by function (*order service*, *carrier API*, *platform owner*, *Tenant A*); real names appear only in reference entries.

## Layout

| Path | What it contains |
| :--- | :--- |
| `book/README.md` | Linked table of contents by part. |
| `book/000a-title-and-copyright.md` to `book/000c-annotated-table-of-contents.md` | Front matter: title and copyright, preface, annotated table of contents. |
| `book/001-*.md` to `book/102-*.md` | The 102 chapters, named `NNN-slug.md`. Numbers and slugs never change between editions. |
| `book/103-appendix-a-platform-reference.md` | Appendix A: external systems, components, contracts, workload assumptions, capacity and the component-to-chapter index, reproduced from Chapter 1. |
| `book/104-appendix-b-source-list.md` | Appendix B: pointer to `SOURCES.md`. |
| `book/105-acronyms-and-abbreviations.md`, `book/106-index.md` | Acronyms and a section-level index. |
| `book/107-about-the-author.md` | About the author. |
| `book/images/` | Cover image. |
| `SOURCES.md` | Every chapter's references with retrieval dates. |

## Disclaimer

All materials in this repository, including architectural patterns, reference architectures, diagrams, code snippets, configurations, queries, runbooks, decision tables, calculations, implementation examples, and engineering guidance, are provided “as is,” without warranty of any kind, express or implied, for educational and informational purposes only.

This book has been developed using generative AI under human direction. The materials may contain inaccuracies, omissions, outdated information, or AI-generated errors. No guarantee is made regarding their accuracy, completeness, reliability, suitability, or fitness for any particular purpose.

The Enterprise Agent Fleet Platform presented in this book is an illustrative reference architecture designed to support learning, architectural reasoning, and problem-solving. It does not represent a universally applicable or independently certified production architecture.

All incident narratives are illustrative and do not describe any specific organization, customer, or actual event. Workload assumptions, capacity estimates, cost projections, performance metrics, service-level objectives, calculated expectations, and simulated results are context-dependent and should not be interpreted as universal benchmarks or guaranteed outcomes. Measurements obtained from cited sources should be evaluated within their original context.

The proposed solutions, architectural recommendations, diagnostic approaches, and operational procedures require independent assessment, adaptation, validation, security review, and testing before implementation. Their effectiveness depends on the specific business context, system architecture, workload characteristics, infrastructure, operational maturity, and organizational constraints.

You are responsible for independently reviewing and securing all implementations, protecting sensitive and proprietary information, verifying current technology and service provider capabilities, establishing appropriate monitoring and recovery mechanisms, and ensuring compliance with applicable laws, regulatory requirements, contractual obligations, and organizational policies.

You should use these materials only in environments you own or are authorized to use. You are responsible for assessing the impact of production changes, establishing appropriate safeguards and rollback procedures, managing associated infrastructure and AI service costs, and cleaning up any resources created.

To the maximum extent permitted by applicable law, the curator, maintainer, and contributors accept no liability for any damages, financial losses, unexpected cloud or API charges, data loss, privacy breaches, security incidents, incorrect AI-generated outputs, unintended agent actions, performance degradation, service outages, business interruptions, or other consequences arising from the use of or reliance on these materials.

These materials do not constitute legal, financial, medical, regulatory, or compliance advice. Consult qualified professionals and responsible organizational stakeholders wherever appropriate.

Use these materials at your own risk and exercise independent professional judgment.

## Open Knowledge Initiative

*Solving Production AI Challenges: A Field Guide for Technology Leaders and Architects* is an open knowledge initiative designed to help CTOs, Heads of AI, Chief AI Officers, and principal architects navigate the complexities of transitioning AI systems from pilot to production and operating them at enterprise scale.

Its goal is to equip technology leaders and architects with practical frameworks, architectural patterns, diagnostic approaches, and actionable solutions to address production AI challenges across scalability, reliability, security, governance, observability, cost efficiency, and business value realization.

This book is freely accessible to the global technology community. Readers are encouraged to explore the material, apply the concepts, share the repository, and contribute to its continuous improvement. Attribution to the original repository is appreciated.

### Open Access

This book is free for everyone.

- No registration, subscription, or membership is required.
- There is no paywall of any kind.
- It is open to technology professionals anywhere in the world.
- Readers are encouraged to share what they learn and engage with the community.

### Content Development Philosophy

The book follows a human-led, AI-generated approach to knowledge development. It draws on enterprise architecture principles, technology leadership experience, structured research, and scenario-based learning grounded in real practice.

Generative AI speeds up the work of synthesizing knowledge, exploring concepts, drafting content, and refining the writing. Human judgment stays in charge of the substance: the challenges selected, the diagnostic reasoning, the leadership directives, the verification criteria, and whether the guidance holds up in an enterprise setting.

The initiative is curated and maintained by **Sanjoy Kumar Malik**.

### Continuous Improvement

This book is a living knowledge repository. It is kept current with a commitment to technical accuracy, enterprise relevance, and practical value. Chapter references are maintained in a public source list with retrieval dates, and entries are re-dated whenever they are updated.

The material is meant for professional development and education. Incident narratives are illustrative, and workload figures, capacities, costs, and service objectives are assumptions, not benchmarks. Readers should evaluate the concepts, frameworks, and recommendations critically, apply their own professional judgment, and adapt them to their own organizational and business contexts. Anything should be reviewed and tested before it is used in systems you own or are authorized to change.

Feedback makes the book better. Suggestions, constructive criticism, and alternative perspectives are all welcome, and they help improve its quality, depth, and practical relevance.

