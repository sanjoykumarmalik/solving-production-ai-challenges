# Preface

A production AI system rarely fails in the way its demonstration suggested it might. The model answers fluently, the dashboards are green, and the trouble shows up somewhere else: a credit that nobody authorized, a shipment booked twice after a timeout, a retired policy quoted to a customer, a tenant whose cases stopped moving while the platform looked healthy. The person who must decide what happens next is usually not the engineer closest to the code. It is the CTO, the Head of AI, the Chief AI Officer or the Principal Architect, and that person needs a precise answer quickly, not a survey of the field.

This book is written for that moment. Open it during an incident, an architecture review or a release decision, turn to the chapter whose title matches what you are seeing, and it will help you answer four questions:

1. **What exactly is the challenge?** The symptom, the expected and observed behavior, and the business exposure.
2. **What evidence establishes its cause?** The competing explanations, and the trace, metric, evaluation or system-of-record evidence that tells them apart.
3. **What should I direct my engineering teams to do?** Immediate containment, a durable fix, its prerequisites and trade-offs, and the decision that belongs to leadership rather than to engineering.
4. **How will we verify that the solution works?** A reproducible test, measurable acceptance criteria, the sign-off evidence to demand, and what to watch after release, all checked where the business actually records the outcome.

## Who this book is for

- **CTOs, Heads of AI and Chief AI Officers** who are accountable for AI systems that take consequential actions in production, and who must decide what to fund, what to stop and what to demand as evidence.
- **Principal and enterprise architects** who design agent platforms, set their contracts and boundaries, and review the changes that teams propose.
- **Platform, workflow and operations leads** who run shared AI capabilities for several teams or tenants and must keep them correct, fair, recoverable and affordable under load.

You should be comfortable reading architecture diagrams, sequence diagrams, short Python and SQL listings and YAML configuration. You do not need to be a machine learning researcher. The book does not survey models, rank vendors or promise benchmark numbers.

## How the book is organized

One hundred and two chapters in twelve parts. [Chapter 1](001-enterprise-agent-fleet-platform.md) describes the **Enterprise Agent Fleet Platform**, the single running system that every later chapter refers to. It follows one delayed order from detection through evidence gathering, policy lookup, decision, approval, tool execution and confirmation in the system of record, and it fixes the component identifiers, contracts, workload assumptions, service objectives and ownership boundaries that the rest of the book uses.

Chapters [2](002-demo-agent-replace-workflow.md) to [102](102-is-the-agent-fleet-worth-it.md) each address one production challenge, grouped by subject: architecture and the boundaries of agent autonomy (Part II); data, context, retrieval, grounding and memory (Part III); model behavior, prompt changes, routing and fallback (Part IV); orchestration, durable execution, tools and enterprise integration (Part V); evaluation and human oversight (Part VI); security, privacy, tenant isolation and governance (Part VII); production scaling, capacity and tenant fairness (Part VIII); reliability and recovery (Part IX); observability and incident response (Part X); release engineering and fleet operations (Part XI); and unit economics and business value (Part XII). The [annotated table of contents](000c-annotated-table-of-contents.md) maps every challenge to its symptom, leadership decision, affected component and acceptance test.

## The running system

The platform in [Chapter 1](001-enterprise-agent-fleet-platform.md) resolves order exceptions, such as a delayed delivery that puts a customer commitment at risk, and a second workflow, returns, tests which capabilities are genuinely reusable. Its parts carry fixed identifiers: fleet-plane components **F1–F8**, execution-plane components **X1–X10**, external systems **S1–S9**, contracts **K1–K8** and workload assumptions **A1–A12**. Each challenge chapter names the component or contract it changes and explains how that component's behavior changes. [Appendix A](103-appendix-a-platform-reference.md) reproduces the reference tables so you can follow any chapter on its own.

Part VIII carries one quantified scenario, a carrier-outage surge, from forecast through capacity modeling, load testing and backlog recovery. It tracks three measures throughout: **correctly resolved exceptions per minute**, **the percentage of arrivals resolved correctly within deadline by tenant and priority**, and **cost per successful resolution**.

## Conventions

**Chapter template.** Every challenge chapter has the same six sections, in the same order: *Decision brief, Diagnosis, Prescriptive solution, Engineering execution, Verification* and *Leadership directive*. Each opens with a short *Context in brief* box that restates the minimum you need from [Chapter 1](001-enterprise-agent-fleet-platform.md), so a chapter can be read on its own.

**Labels for evidence.** Every incident narrative opens with the marker **Illustrative incident**: it is constructed for teaching and describes no specific organization, customer or event. Every number is one of three kinds:

| Label | Meaning |
| :--- | :--- |
| **Calculated expectation** | Arithmetic from stated assumptions. The assumptions are given, so you can redo the calculation with your own figures. |
| **Simulated result** | The output of a model or simulation shown in the chapter, which you can rebuild and rerun. |
| **Measured** | A figure taken from a cited primary source. The book reports no production measurement that it cannot cite. |

**Assumptions.** Workload assumptions carry identifiers (A1 to A12, defined in Table 1.10) so that later chapters can refer to them. Where a chapter adds an assumption of its own, it says so.

**Names.** The book uses no company or person names, real or fictitious. Systems and people appear by function: *order service*, *carrier API*, *platform owner*, *Tenant A*. Real names appear only in reference entries.

**Diagrams and code.** Diagrams are written in Mermaid, which GitHub renders in place. Code listings, configuration, queries and runbooks are written to make a prescription executable and to show its shape. Read them, adapt them to your own systems and test them before you rely on them.

**Citations.** External technical claims cite primary sources: specifications, standards, official documentation and peer-reviewed papers. A chapter that relies on external sources ends with a References section: numbered entries with their retrieval date, each linking to a freely accessible copy. A chapter that rests only on its own assumptions and calculations has no References section. The companion repository collects them all in [`SOURCES.md`](../SOURCES.md) (see [Appendix B](104-appendix-b-source-list.md)).

**Companion repository.** The full text is at <https://github.com/sanjoykumarmalik/solving-production-ai-challenges>, one Markdown file per chapter, with a linked table of contents.
