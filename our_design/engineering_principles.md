# Engineering principles for the Odoo ERP

**Design review · 24 December 2026 · local baseline `f13e45b`**

**Reading this review after V3.** The worked examples, V2 test numbers and source comparisons below record the original production review. The current [delivery scope](../prd.md#scope), [verification register](../prd.md#acceptance), [gates](../prd.md#gates) and [module catalogue](../modules.md#coverage) distinguish Project II from first production. Use the [migration register](../docs/v3/traceability.md) to translate IDs. Vendor observations below are dated evidence. Confirm the actual plan before provisioning.

The main risk is losing the connection between a business decision, its authority and the state that actually changed. A purchase request can return success while it still awaits approval. Restoring a customer's database can leave the wrong document versions in place. Work through the [failure scenarios](#production-failure-scenarios) before accepting the [design options](#design-options-and-costs).

This reference supports the owner discussion. The [PRD](../prd.md) and [module definitions](../modules.md) own requirements. The [stack](../tech_stack.md) names engineering choices. The [drawing](ai_erp_architecture.png) illustrates a proposed arrangement. Only owner decisions can settle conflicts or change product scope. No deployment, workload measurement or integration result is recorded here.

## How to read the evidence

- **Confirmed** means an explicit project constraint. All eight domains operate at first production release. Odoo owns transactions. Customers are isolated. Custom components can evolve independently. Core work continues during an AI outage. Use managed infrastructure for the central platform. Customers may run Odoo on-premise or through a compatible host. No personal spending.
- **Observed** means a passage, source implementation or vendor statement. A library version, diagram or published capability alone cannot prove behavior on a deployment.
- **Proposed** covers the ERP applications, safeguards and alternatives below. A principle guides judgment. A pattern is one possible mechanism. An interview problem supplies a counterexample or a workload to compare.
- **Open** means evidence or a business decision is missing. All failure scenarios are hypothetical. The evidence column describes what would resolve each claim during authorized verification.

### Trace through the local sources

Graphify's local graph (an untracked build artifact) was built at `de4c012`. It describes the baseline before the Q21–Q34 edits. Use the current documents for the updated scope and dependencies. The graph holds 108 nodes and 169 edges. Its manifest covers five Markdown files. The eight links from primary use cases to module nodes are extracted relationships. The links from the stack to the two product documents are references. Neither kind of edge proves coverage. The graph excludes the books and omits the drawing. The working image matches the tracked image formerly under `references/our_design` byte for byte by Git blob ID.

| Question | Controlling evidence | Interpretation for the review |
|---|---|---|
| What must ship? | [PRD V3 §§1–2](../prd.md#scope), [module scope](../modules.md#coverage) | Sales and CRM with permitted invoice inputs in Project II. Eight operational domains for production. Use [PRD §8](../prd.md#workflows) for current workflows. Plan for 10–20 intermittent users. |
| Which stack? | [PRD V3](../prd.md#scope), [Modules §0](../modules.md#coverage) and [Stack](../tech_stack.md) §§1, 3 and 10. | Community 20 is the compatibility target. [ADR-001](../ADR.md#adr-001--independent-erp-and-ai-deployments) covers both hosting types. Cloud Run is selected for AI execution. Eligibility and costs need proof. |
| Which actions require approval? | [V3-GOV-04](../prd.md#v3-gov-04), ADR-002 and ADR-005. | A sensitive change requires explicit approval and a fresh check in Odoo. A proposal or an acknowledgement cannot prove that a transaction committed. Technical jobs also require a defined authority. |
| What is a tenant? | ADR-006 and ADR-007. Stack §7. | An independent customer is an isolation boundary. A company inside it may share specific records. A Kinde organization is an identity mapping. A database, a recovery boundary and a billing boundary can each have different scopes. |
| What was known about V2 acceptance? | [V2 checks](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/prd.md?plain=1#L485-L550) and [historical gates](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/prd.md?plain=1#L733-L760). | The 66 entries were design records. No execution status transfers into V3. |
| What constitutes operational proof? | Original V2-VAL-03 and AC-VAL-03. The [V3 protocol](../prd.md#protocol) controls current tests. [Referenced survey §9](../all_done/Industrial_Survey.md), lines 2498–2506, used only to identify the existing protocol. | T-01 authentication, T-02 reading business records, T-03 pagination and filters, T-04 create and update, T-05 restricted user, T-06 controlled custom action. T-10 extraction, T-11 field access and T-12 transport are optional in that protocol. Pair T-11 with T-05. The six checks alone do not cover recovery, cost or all eight workflows. |

## Source catalogue

The inventory covers all nine PDFs in `references/Architecture` and all five in `references/System Design`. Page numbers count from the first PDF page, including covers. The scan traversed the text layer of 5,975 pages. Review focused on chapter content, explicit principles, examples, summaries and selected illustrations. The tables consolidate repeated ideas and distinguish editions. They do not certify an exhaustive reading of every diagram or every implicit recommendation.

Reading limits matter. Clean Architecture p.376 introduces image-based code snippets after the index. Head First has irregular fonts and composite diagrams. Grokking p.31 renders as a damaged image, and some other figures contain viewer placeholders. Brown is a slide deck. The Google file is an early release. No conclusion below depends on reconstructing missing visual content. AI and machine learning textbooks are outside the two requested folders.

| ID | Local source | PDF pages |
|---|---|---:|
| A1 | [Architecting Modern Web Applications with ASP.NET Core and Azure](../references/Architecture/Architecting-Modern-Web-Applications-with-ASP.NET-Core-and-Azure.pdf) | 110 |
| A2 | [Building Microservices, first edition](../references/Architecture/Building%20Microservices%20-%20Designing%20Fine-Grained%20Systems.pdf) | 280 |
| A3 | [Building Microservices, second edition](../references/Architecture/Building%20Microservices%20Designing%20Fine-Grained%20Systems%202nd%20By%20Sam%20Newman.pdf) | 754 |
| A4 | [Clean Architecture](../references/Architecture/Clean%20Architecture.pdf) | 429 |
| A5 | [Software Architecture for Developers, Codemotion](../references/Architecture/codemotion2013-software-architecture-for-developers.pdf) | 85 |
| A6 | [Head First Design Patterns](../references/Architecture/Head%20First%20Design%20Patterns.pdf) | 681 |
| A7 | [Fundamentals of Software Architecture, 2020](../references/Architecture/OReilly.Fundamentals.of.Software.Architecture.2020.1.pdf) | 422 |
| A8 | [Patterns of Enterprise Application Architecture](../references/Architecture/Patterns%20of%20Enterprise%20Application%20Architecture%20-%20Martin%20Fowler.pdf) | 559 |
| A9 | [Systems Analysis and Design, ninth edition](../references/Architecture/Systems%20Analysis%20and%20Design,%209th%20Edition%20%28Shelly%20Cashman%29.pdf) | 761 |
| S1 | [Designing Data-Intensive Applications](../references/System%20Design/Designing%20Data%20Intensive%20Applications.pdf) | 613 |
| S2 | [Designing Web APIs](../references/System%20Design/Designing%20Web%20APIs%20Building%20APIs%20That%20Developers%20Love.pdf) | 232 |
| S3 | [Grokking System Design Interview](../references/System%20Design/Grokking%20System%20Design%20Interview.pdf) | 163 |
| S4 | [Software Engineering at Google](../references/System%20Design/Software%20Engineering%20at%20Google.pdf) | 617 |
| S5 | [System Design Interview, An Insider’s Guide](../references/System%20Design/system-design-interview-an-insiders-guide.pdf) | 269 |

### A1. Application boundaries

| PDF pages | Principle or practice | ERP implication and limit |
|---|---|---|
| 10–18, 24–31 | Choose the interaction model from user needs. Logical layers and physical tiers are separate decisions. | A native screen and an optional web client can share one business operation. A second client creates another authorization and compatibility obligation. |
| 19–21 | Separate concerns. Encapsulate mutable state. Invert dependencies around policy. Make required dependencies explicit. | Keep provider clients out of order rules. Declare credentials, configuration and failure behavior at the integration boundary. |
| 22–23 | Single responsibility, one authoritative definition of a rule, persistence ignorance and bounded contexts. Similar code can reflect unrelated policies. | Keep purchasing rules in one place. Avoid a shared customer model that forces CRM, invoices and predictions to evolve together. Preserve the native ORM. |
| 53–68, 75–85 | Organize by feature. Isolate cross-cutting behavior. Distinguish authentication from authorization. Scope caching, transactions and retries. | A cache hit must preserve access restrictions. Retrying a read and retrying a confirmation have different consequences. |
| 86–104 | Match verification to the risk. Automate repeatable delivery and monitor the running application. | Provider-specific examples describe one implementation. Odoo integration still needs evidence from the selected version. |

### A2. Services and ownership

| PDF pages | Principle or practice | ERP implication and limit |
|---|---|---|
| 37–42, 265–269 | Derive principles from goals. Model around business concepts. Automate operations. Hide internals. Decentralize decisions. Enable independent deployment. Isolate failure. Make behavior observable. | Require a named owner, a change reason and a failure boundary before adding a service. Eight domains do not imply eight deployments. |
| 50–56, 61–85, 93–98 | Seek high cohesion and low coupling. Encapsulate third-party systems. Choose synchronous requests or asynchronous events according to the interaction. | A narrow Odoo operation can shield consumers from addon details. Shared mutable tables or a shared client release can couple deployments. |
| 109–128, 163–168 | Splitting data changes transaction guarantees. Build independently. Exercise contracts that real consumers rely on. | A reporting copy needs a freshness contract. A consumer contract cannot establish a server-side record rule. |
| 175–185, 202–208, 218–222, 227–236 | Correlate work across components. Use layered defenses. Align ownership with boundaries. Degrade gracefully and make retries safe. | Trace an order through delivery without logging sensitive payloads. A failed model lookup must leave the native path usable. |

### A3. Distributed workflows and operations

| PDF pages | Principle or practice | ERP implication and limit |
|---|---|---|
| 21–55, 58–76 | Information hiding, independent deployability, cohesion and loose coupling. Distinguish domain dependencies, pass-through data, shared mutable state and access to another component's internals. | Check whether changing an AI prompt, provider or record shape forces coordinated ERP releases. Passing a complete employee record through unrelated services creates avoidable exposure. |
| 77–89, 101–112 | Use shared domain language, aggregates, bounded contexts and event discovery. Separate incrementally for a concrete goal. | Name the difference between a planned receipt and a completed stock move. Keep invariants that change together under one authority. |
| 121–155, 158–200 | Choose the interaction before its transport. Distinguish an event about the past from a command. Preserve compatible semantics as contracts evolve. | A purchase recommendation never means that a purchase was approved. Unknown optional fields can be tolerated. Unsupported permissions must be rejected. |
| 223–248 | Keep atomic changes together. For work spanning systems, weigh a coordinator against event collaboration. Sagas depend on valid compensation or forward recovery. | A carrier booking may survive an ERP rollback. Establish who can reconcile or cancel it. A compensating action can itself fail. |
| 250–301, 341–382 | Reproducible builds, resource isolation, incremental rollout and proportionate verification. | Release workers separately. Account for queued messages produced by older code. Schema changes restrict rollback. |
| 389–423, 432–437 | Investigate unforeseen failures through correlated observations. Apply least privilege, layered defenses, automated controls and security throughout delivery. | Track outcomes, duration and retries. Separate operational telemetry from protected audit evidence. |
| 481–505, 681 | Absorb expected faults, recover, adapt to surprises and learn. Timeouts, backoff, circuit breakers and bulkheads serve different purposes. Measure idempotence by business effect. | Limit concurrent AI work and repeated calls. A timeout protects a caller's time. It leaves the remote outcome uncertain. |
| 520–539, 556–558, 682 | Scale resources, replicas, data or functions according to the bottleneck. | Adding Odoo instances can exhaust connection capacity. Bound concurrent work across all instances, deployments and jobs. |
| 561–601, 603–640, 655–658 | Align team responsibilities, interface ownership, goals and constraints. Conway's law links communication and system structure. | A separate frontend backend earns its cost only when a consumer needs it. Record who owns each cross-domain handoff. |

### A4. Source dependencies and policy

| PDF pages | Principles | ERP implication and limit |
|---|---|---|
| 28–40, 43–70 | Preserve the ability to change behavior over time. Structure control flow, invert dependencies through polymorphism and contain mutable state. | Separate computing a suggested quantity from changing a purchase order. |
| 75–103 | Single Responsibility groups changes requested by the same actor. Open–Closed protects stable policy from extension churn. Liskov Substitution preserves behavioral contracts. Interface Segregation limits what consumers must depend on. Dependency Inversion points source dependencies toward stable abstractions. | A replacement model must preserve the target, data scope, uncertainty and errors. Matching field names alone is insufficient. |
| 105–117 | Reuse–Release Equivalence aligns distribution with reuse. Common Closure groups items that change together. Common Reuse avoids forcing unrelated dependencies onto consumers. | Shared definitions ease coordination but can force synchronized upgrades. Publish only the contract shared by actual consumers. |
| 119–138 | Acyclic Dependencies prevent component cycles. Stable Dependencies point toward more stable components. Stable Abstractions keep stable components extensible. | Inspect addon manifests and runtime callbacks. A cycle between approval and AI would make core purchasing dependent on AI availability. |
| 141–179, 206–232 | Separate use cases, source boundaries, deployment boundaries and network boundaries. A partial boundary costs less and enforces less. | Start with the smallest boundary that preserves independent custom deployment and native workflow ownership. |
| 180–205, 233–236, 255–291 | The Dependency Rule keeps inner business policy independent of external details. Express use cases in business terms. Isolate presentation, gateways and framework-specific details. | Use Odoo extension points for Odoo state. Keep provider-specific protocols out of the business contract. A separate folder alone gives no enforcement. |

### A5. Showing and reducing architectural risk

| PDF slides | Principle or technique | Application |
|---|---|---|
| 5–6, 18, 26–42 | Prioritize decisions by cost of change, required quality and source of constraints. State the consequences of a principle. | Classify a billing prohibition separately from a preferred hosting provider. |
| 45–57, 59–67 | Use different diagram levels for different audiences. Label relationships, ownership, responsibility and intent. | The current drawing mixes systems, runtime calls, logical checks and deployment. Identify who calls whom, the identity in transit and the data written on each arrow. |
| 69–83 | Rank risks by likelihood and impact. Resolve high-impact uncertainties with concrete evidence. | Resolve cross-customer reads, duplicate commitments and restore boundaries before optimizing optional realtime delivery. No incident frequencies were measured. |

### A6. Object design and patterns

| PDF pages | Principle or pattern | Context and cost |
|---|---|---|
| 47–61, 91, 124, 177, 303–304, 334–335, 377 | Encapsulate variation. Program to behavioral interfaces. Favor composition. Minimize coupling. Extend stable code. Depend on abstractions. Limit knowledge of neighbors. Let the framework call extensions. Keep one reason to change. | Make the provider replaceable through a small operation. Follow supported addon hooks. Avoid exposing a chain of internal framework objects to the UI. |
| 70, 89–93, 129, 169, 194, 215–224 | Strategy varies an algorithm. Observer distributes updates. Decorator adds behavior. Factory Method and Abstract Factory select compatible implementations. Singleton scopes an instance. | A local observer offers no recovery contract. A singleton cannot coordinate replicas. Never store a current customer in process-global mutable state. |
| 234–244, 281, 302, 327–335 | Command separates intent from execution. Adapter translates an interface. Facade narrows it. Template Method fixes a sequence with extension points. | A saved command is evidence of intent. The native result establishes execution. Reversing a posted action requires a valid business operation. |
| 374–405, 448, 498–499, 567–569 | Iterator hides traversal. Composite represents trees. State restricts transitions. Proxy controls access. MVC separates model, view and control. | Re-check allowed transitions on the server. A view or proxy may be bypassed through another entry point. |
| 617, 633–645, 650–667 | Match a recurring problem to a pattern. The appendix covers Bridge, Builder, Chain of Responsibility, Flyweight, Interpreter, Mediator, Memento, Prototype and Visitor. | These are alternatives for specific problems. Adding a pattern without a variation point increases maintenance. |

### A7. Architecture characteristics and styles

| PDF pages | Principle or comparison | ERP application |
|---|---|---|
| 23–40, 43–54, 75–95 | Every decision has trade-offs. Record its reason. Derive the few architecture characteristics that constrain each workflow. | Inventory correctness and AI response freshness can require different guarantees. |
| 57–73, 97–117, 119–136 | Assess cohesion and coupling, including dependencies on names, order, timing and values. Consider strength, locality and the number of participants. Evaluate a deployable unit with its dependencies. Use measurable fitness functions where meaningful. | A shared synchronous identity call can stop two independently released services. Check both deployability and operation during an outage. |
| 143–159 | Challenge assumptions about network reliability, latency, bandwidth, safety, topology, administration, transport cost and homogeneity. Layering can introduce pass-through work. | Model network crossings between Google Cloud, Neon, Kinde and the model provider. Include egress, timeouts and operator ownership. |
| 163–197 | Pipelines suit staged transformation. A microkernel suits stable plugin contracts. Broad services reduce coordination at the cost of a larger change boundary. | Version AI inputs and stages. Use existing native extension capability when it fits. A shared table still couples releases. |
| 199–227 | A broker reduces direct coupling. A mediator makes progress easier to inspect. Acknowledgement, processing and durable storage can fail independently. | Define who notices an undelivered job and how an operator discovers a partial outcome. |
| 231–253, 255–285, 287–290 | Space-based systems trade coordination and conflict handling for scale. Orchestration centralizes workflow knowledge. Microservices trade independent evolution for distributed data and failure handling. | No observed demand supports an in-memory grid or an independent service per business domain. |
| 301–341, 345–392 | Preserve decision context, alternatives and consequences. Review risks, draw unambiguous boundaries, negotiate priorities, share expertise and revisit assumptions. | An ADR should name evidence that would overturn the choice. A team member must own recovery across service boundaries. |

### A8. Enterprise application patterns

| PDF pages | Principle or alternatives | Application and limit |
|---|---|---|
| 31–56, 120–125, 134–167 | Measure performance in context. Separate logical layers. Transaction Script suits simple operations, Domain Model suits interacting rules, Table Module suits tabular work and Service Layer coordinates use cases. | Reuse native operations before writing a parallel business implementation. |
| 58–78, 168–239 | Compare Table Data Gateway, Row Data Gateway, Active Record and Data Mapper. Unit of Work coordinates changes. Identity Map gives one representation per scope. Lazy Load can multiply calls. | Preserve the ORM boundary. Review repeated reads per line item. Keep cached records scoped to the authorized context. |
| 240–353 | Map identity, associations, dependent objects, embedded values and inheritance deliberately. Metadata Mapping, Query Object and Repository trade abstraction for cost. | Keep external references qualified by customer and source. A new abstraction must solve an actual mapping problem. |
| 88–102, 440–479 | A business transaction can outlive many short system transactions. Optimistic locking detects conflicts. Pessimistic locking reserves access. Coarse-grained and implicit locking change contention and enforcement. | Never hold a transaction open during human review. Revalidate the approved version, terms and authority at execution. |
| 80–87, 106–111, 354–411, 480–489 | Separate controller and presentation. Session state can live on the client, server or database. Each choice changes confidentiality, durability, traffic and failover. | A replaced replica must preserve a valid session or require safe sign-in. Restoring an old session must never restore lost authority. |
| 112–118, 412–439, 490–535 | Remote Facade and Data Transfer Object reduce calls. Gateway isolates a dependency. Value Object and Money make units and rounding explicit. A stub isolates a dependency during development. | Submit one authorized business operation. Preserve currency, precision, units and dates. A stub cannot demonstrate platform authorization. |

### A9. Systems analysis and lifecycle

| PDF pages | Principles and techniques | Application |
|---|---|---|
| 32–49, 80–94, 132–145, 165–192 | Establish operational, technical, economic and schedule feasibility. Identify stakeholders, dependencies, risks, inputs, outputs, processing, controls and performance. | A timetable, dataset or subscription assumption can invalidate an otherwise sound design. |
| 222–253, 281–289 | Balance data flows across diagram levels. Use a data dictionary, decision tables, use cases, sequences and state transitions. | Trace the actor, customer, company, allowed fields and approval from request to stored effect. |
| 315–338, 363–371, 392–394 | Compare buying, customizing and building over their lifecycle. Design for consistent interaction, clear feedback and input and output controls. | Show pending review, confirmed, rejected and uncertain outcomes distinctly. Give a safe recovery action. |
| 427–457, 476–497, 538 | Preserve identity, relationships and integrity. Choose real-time or batch by need. Seek cohesive components and limited coupling. | A stale purchasing forecast can carry its observation time. A receipt needs the current business state. |
| 547–570, 596–616, 629–631, 692–706 | Separate component, integration and system evidence. Plan conversion, support, security, backup, recovery and lifecycle cost. | Include onboarding, migration, user training, incidents and restore labor when comparing managed options. |

### S1. Data correctness under failure

| PDF pages | Principles and trade-offs | Application |
|---|---|---|
| 25–48 | Reliability under hardware, software and human faults. Describe load before scaling. Inspect latency distributions, operability, simplicity and evolvability. | Separate interactive order latency, queue wait and batch throughput. No production targets follow from book examples. |
| 49–90, 91–132 | Choose models by access patterns and relationships. Normalization reduces update anomalies. Denormalization creates synchronization work. Indexes exchange write and storage cost for retrieval speed. Analytical and operational access differ. | Derived AI data needs an owner, freshness and rebuild path. A relationship in ERP data alone cannot justify a graph database. |
| 133–157 | Forward and backward compatibility allow mixed-version operation. Remote failures differ from local exceptions. | Old jobs may execute against new services. Preserve units, defaults and error semantics across versions. |
| 173–220 | Distinguish synchronous and asynchronous replication, lag, failover, conflicting writes, read-your-writes, monotonic reads and consistent prefixes. | A user who just approved an order should see authoritative state. Analytics may lag if marked. Avoid displaying a receipt before its prerequisite order. |
| 221–242 | Distribution by range or hash changes locality, hot keys, secondary indexes, rebalancing and routing. | A high-volume customer can exhaust shared resources. Isolating records alone does not limit noisy neighbors. |
| 243–294, especially 254 and 267–274 | Separate atomicity, durability and isolation. Dirty reads, lost updates, phantoms and write skew require different controls. Protect a business invariant across the rows it spans. Account for aborted transactions. | Two workers can both pass a read of available stock. An operation ID prevents repetition of one intent. It cannot arbitrate two distinct competing intents. |
| 295–342, especially 301, 314 and 325 | Partial failure leaves remote results unknown. Clocks drift. A process may resume after losing its lease. If fencing is used, the resource must reject stale writers. | Never infer approval order solely from client clocks. An old indexing job must be unable to publish over a newer result. |
| 343–406 | Distinguish linearizability, ordering, causality, consensus and atomic commit. During a partition, decide which operations must wait or refuse service. | An order acceptance requires stronger evidence than a dashboard. Avoid reducing CAP to a generic database selection rule. |
| 411–460 | Retain reproducible inputs, separate transformation stages and publish complete outputs. Reprocessing trades compute against simpler recovery. | Record source cutoffs, dataset and model versions. An interrupted training job cannot promote a partial output. |
| 461–510, especially 474–477, 491 and 500 | Duplicate delivery, missing updates, backpressure, ordering, event time, processing time and replay matter. Independent writes can diverge. Change capture depends on access and retention. | A database commit followed by a failed enqueue needs a recoverable source of pending work. An event receiver must detect stale results and reconcile gaps. |
| 511–574, especially 540–555 | Ensure end-to-end integrity, durable request identity and auditability. Derived views should be repairable. Consider data minimization, retention and consequences for people. | A queue acknowledgement cannot prove a single financial effect. Persist evidence of the decision and result without copying private fields into logs. |

### S2. API consumers and evolution

| PDF pages | Principles and techniques | Application |
|---|---|---|
| 16–39, 61–93, 213–219 | Start with a consumer's task. Select a request, event or query interface. Keep vocabulary, errors, input and output consistent. Specify examples. | Describe what “confirm” can return, including waiting for approval. Document uncertainty and a lookup path. |
| 41–59 | Separate authentication, authorization, delegation and revocation. Scope credentials. Authenticate callbacks and handle replay. Minimize event payloads. | A service credential establishes the service. Re-establish the effective actor and permitted company before performing the business operation. |
| 96–129 | Identify the bottleneck before batching, caching or queuing. Bound pagination, throughput and rate-limit behavior. | Offset traversal can skip records on a changing dataset. Define a stable traversal order, deletion handling and reconciliation. |
| 131–156 | Preserve observable behavior, communicate changes and migrate consumers before removing support. | A new optional status can still break a client that treats every unfamiliar response as success. |
| 157–212 | Give consumers usable examples, change history, documentation and feedback routes. | Maintain the contract used by Odoo, jobs and the UI. A public developer program requires a separate need. |

### S3. System design exercises

| PDF pages | Transferable question | Limit of the analogy |
|---|---|---|
| 1–3, 4–19 | Define requirements and constraints before sizing. How are identifiers made unique, expired and reclaimed? | A short URL's lifetime cannot define retention of a financial request identity. |
| 20–39, 40–55, 56–70 | Compare read and write intensity. Recover interrupted uploads. Handle conflicting edits, ordering, async processing and stale indexes. | A delivered message and a committed ERP operation have different success criteria. |
| 71–82, 83–94 | What happens when two callers consume the same quota? How are search partitions, duplicate intake and source rate limits handled? | A per-instance counter loses global accuracy when replicas multiply. |
| 95–115, 116–124 | Compare fan-out at write or read time, moving locations, temporary reservations and expiry concurrent with payment. | Last-seat contention suggests the last-item scenario. The book's lock choice gives no assurance about native stock behavior. |
| 126–148 | Balance availability, reliability, efficiency and serviceability. Account for load balancer failure, eviction, invalidation, skew, index cost, proxies and redundancy. | A cache invalidation message can be lost. Preserve the record's access check on a cache hit. |
| 149–163 | Compare data access and polling, long polling, server-sent events and WebSockets. | Choose by actual direction and freshness needs. Use S1 pp.359–360 to qualify the simplified CAP discussion. |

### S4. Sustainable engineering

| PDF pages | Principles and practices | Application |
|---|---|---|
| 6–23, 42–62, 88, 127–154 | Consider time, scale and trade-offs. Hyrum's law warns that consumers rely on observable behavior. Share knowledge, reduce single-person dependency, account for bias and delegate responsibility. Define goals, signals and metrics in that order. | A clean model score can hide false purchase recommendations. Define the decision owner and observable business consequence. |
| 170, 198–217, 254–270, 296, 322–325 | Favor consistent conventions, explicit ownership, small reviews and documentation for a specific audience. Verify behavior. Balance fast feedback against realistic dependencies. | A mocked permission response gives weak evidence for field restrictions on installed addons. |
| 355, 370, 398, 429, 454, 473, 486, 495–504, 525 | Inventory consumers. Retire contracts gradually. Declare build inputs. Review changes before integration. Control false positives, dependency drift and broad migrations. | Pin the actual revision and addon graph for evidence. Migrate both deployed callers and queued work. |
| 540–541, 570, 576, 584–585, 593, 614 | Keep feedback actionable. Detect flaky checks. Limit rollout exposure, prepare rollback and manage resource requirements and isolation. | Bound parallel imports and model jobs. Separate service rollback from customer recovery. Google's internal tooling and operating scale are contextual. |

### S5. Design alternatives from worked examples

| PDF pages | Principle or pattern | ERP use and caution |
|---|---|---|
| 5–33, 34–50 | Document assumptions, estimate from a workload, isolate bottlenecks and distinguish stateful from replaceable workers. | An estimate of people gives no document volume or peak concurrency. |
| 51–86, 87–109 | Rate limiting trades bursts for predictability. Atomic coordination matters. Consistent hashing redistributes keys. Replication and quorum choices affect latency and conflicts. | Protect a customer's capacity. No evidence requires implementing a distributed key-value store. |
| 110–131, 132–150, 151–165 | Distinguish uniqueness from ordering. Handle collisions, duplicate discovery, upstream limits, delivery preferences and queue backlog. | A trace ID connects observations. A durable business identifier and an atomic check prevent duplicate local effects. |
| 166–199, 200–219 | Compare precomputation with work at read time, ordering across devices and delayed search refresh. | A second browser tab may display an obsolete approval. Re-read authoritative state. A search index needs a separate access check. |
| 220–243, 244–264 | Parallelize independent stages. Plan for interrupted transfer, synchronization conflicts, version ownership and incremental updates. | A new file version must be linked to the intended record. An uploaded file alone cannot become the current attachment. |

## Implementation evidence

These observations concern upstream sources retrieved on 24 December 2026. Branch URLs and price pages can change. None identifies a deployed build of this project. The applicable contract must be checked again against the pinned revision, installed addons, provider region and plan.

### Native dependencies hidden by the drawing

The [20.0 release file](https://github.com/odoo/odoo/blob/20.0/odoo/release.py#L13) identifies a final release. The [JSON-2 controller](https://github.com/odoo/odoo/blob/20.0/addons/rpc/controllers/json2.py) and [external API documentation source](https://github.com/odoo/documentation/blob/20.0/content/developer/reference/external_api.rst#L353-L405) establish the interface, the authenticated user's access checks and the separate transaction per call. The presence of source does not settle managed subscription rights, the enabled database methods or the effective identity.

| Domain path | Observed addon dependency or method | Consequence |
|---|---|---|
| CRM to Sales | [sale_crm](https://github.com/odoo/odoo/blob/20.0/addons/sale_crm/__manifest__.py) joins sale and crm. [sale_management](https://github.com/odoo/odoo/blob/20.0/addons/sale_management/__manifest__.py) uses sale. | Exercise conversion with the installed bridge. Do not assume every opportunity has an order. |
| Sales to inventory and dispatch | [sale_stock](https://github.com/odoo/odoo/blob/20.0/addons/sale_stock/__manifest__.py) depends on sale and stock_account. [Confirmation launches stock rules](https://github.com/odoo/odoo/blob/20.0/addons/sale_stock/models/sale_order.py#L190-L193). | Availability, route and configuration determine downstream effects. A confirmed sale does not establish physical delivery. |
| Procurement to Finance | [purchase](https://github.com/odoo/odoo/blob/20.0/addons/purchase/__manifest__.py) depends on account. [stock_account](https://github.com/odoo/odoo/blob/20.0/addons/stock_account/__manifest__.py) depends on stock and account. | Confirm which operations create bills and accounting entries. Prevent an integration from posting an extra entry. |
| Procurement to Warehouse | [purchase_stock](https://github.com/odoo/odoo/blob/20.0/addons/purchase_stock/__manifest__.py) depends on stock_account and purchase. Its [approval hook](https://github.com/odoo/odoo/blob/20.0/addons/purchase_stock/models/purchase_order.py#L211-L215) calls [picking creation](https://github.com/odoo/odoo/blob/20.0/addons/purchase_stock/models/purchase_order.py#L392-L402) for eligible orders. | A planned receipt is distinct from received stock. Confirm the resulting operation, quantity, company and related documents. |
| Warehouse to Logistics | [stock_delivery](https://github.com/odoo/odoo/blob/20.0/addons/stock_delivery/__manifest__.py) names printer, sale_stock and delivery. [delivery](https://github.com/odoo/odoo/blob/20.0/addons/delivery/__manifest__.py) depends on sale and payment_custom. | Verify the actual addon closure. Carrier booking, route optimization and proof of delivery require separate evidence. |
| HR and Finance | [hr](https://github.com/odoo/odoo/blob/20.0/addons/hr/__manifest__.py) and [account](https://github.com/odoo/odoo/blob/20.0/addons/account/__manifest__.py) are present. See Modules §§5–6. | Presence cannot establish required reports, jurisdiction, payroll, attendance, licensing or permission fidelity. |

### Worked failure trace for a purchase

[PRD V2 §6.4](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/prd.md?plain=1#L362-L385) separates preparation and confirmation. [Project II](../modules.md#pur) does not require an AI purchase write. Consider a permitted production draft. The example below proposes behavior for discussion.

1. An operator requests confirmation of a particular revision. Record the authenticated actor, customer, company, operation, target, terms, request identifier and applicable approval reference. Derive authority from trusted server context. Never trust an actor field supplied by a client.
2. Another operator edits the quantity. The first approval may no longer describe the order. Revalidate the material terms and business conditions inside the operation that changes state. A check in a preceding JSON-2 call leaves a race.
3. In the [purchase implementation](https://github.com/odoo/odoo/blob/20.0/addons/purchase/models/purchase_order.py#L714-L727), `button_confirm` skips orders outside draft or sent, can leave an order in `to approve`, and returns `True` after the loop. A caller needs the resulting state for each order. The implementation also exposes a separate approval path.
4. Odoo can [retry a failing transaction](https://github.com/odoo/odoo/blob/20.0/odoo/http/retrying.py#L25-L105). An external email or booking inside the retried section can escape the rollback. One option is to commit an intent with the business change and deliver it later with reconciliation. This adds storage, scheduling and support work.
5. [Cloud Run can return 504 while processing continues](https://docs.cloud.google.com/run/docs/configuring/request-timeout). [Cloud Tasks permits duplicates](https://docs.cloud.google.com/tasks/docs/common-pitfalls). The caller now has an unknown outcome. Resolve it against the authorized operation record and current ERP state before another attempt.
6. Proposed local guarantee for a repeated request is a single committed business effect. Couple the operation record and local effect atomically. Scope the key to its authority and command, bind it to the payload, reject mismatched reuse and recheck access before returning an earlier result. Distinct keys for the same business intent still need a business constraint. Define retention across retries and restores.
7. A rolled-back audit entry disappears with the failed transaction. Keep successful effects linked to committed evidence. Provide a durable, protected path for denials and aborted attempts. Agree what happens if that path is unavailable. A separate log write can also fail.

A trace ID links observations. An idempotency key identifies one intent across repeated deliveries. An approval authorizes specified terms. The ERP state records what happened. A remote carrier's acceptance requires evidence from that carrier. These facts can disagree after a fault.

### Infrastructure findings that change the review

| Observed upstream behavior | Missing capability or decision |
|---|---|
| Odoo has a [filesystem session store](https://github.com/odoo/odoo/blob/20.0/odoo/http/session.py#L427-L440) and [file-backed attachments](https://github.com/odoo/odoo/blob/20.0/odoo/addons/base/models/ir_attachment.py#L106-L118). | The customer or host maintains those files and sessions. Verify that the addon handles reauthentication and respects attachment permissions after a restart. No migration of the ERP filestore to Neon is required. |
| [Odoo cron](https://github.com/odoo/odoo/blob/20.0/odoo/service/server.py#L424-L440) runs in the Odoo environment. | Confirm custom addon installation, scheduled actions, persistent storage and outbound HTTPS in both environments. If a plan forbids the addon, mark it incompatible. |
| [Kinde documents stale token claims](https://docs.kinde.com/authenticate/manage-authentication/sync-with-kinde/). [Odoo JSON-2 uses the credential owner's permissions and attribution](https://github.com/odoo/documentation/blob/20.0/content/developer/reference/external_api.rst#L353-L367). | A shared bot plus an actor parameter cannot prove user authority. Verify the Odoo user and company separately from the platform installation identity and entitlement in ADR-006. |
| [Neon branch restore](https://neon.com/docs/postgres/backup-restore/branch-restore) rewinds every database on that branch. Object Storage remains at its current state. [Storage availability and access](https://neon.com/docs/storage/overview) vary by region. Database IP restrictions do not protect storage requests. | Prove one-customer recovery without changing another. Retain retrievable file versions and their links. Reconcile external effects, invalidate sessions and stop old queued jobs from replaying before reopening. |
| The [Neon plan description](https://neon.com/docs/introduction/plans) shares public transfer across services within a project. Exhausting the free allowance can suspend compute. | An AI reindex may affect other tenants on the shared platform. Limit concurrency and ensure customer ERP commits never depend on that quota. |

## Dependencies after Q21–Q34

This review applies the [owner decisions](../ADR.md#architecture-review-status) to the 26 original failure scenarios and the quality scenarios below. It uses the published free plans and upstream code available at review time. No credentials, account configuration or deployment were verified. The options below do not activate a provider.

### What changes in the drawing

| Original area | Change to carry into the next revision | What would break without it |
|---|---|---|
| Clients and central request path | Show native Odoo login and role checks before the outbound addon call. Show Kinde on the platform service boundary. | Treating a machine token as employee authority could expose another employee's data. Requiring platform login on every native operation couples the ERP to a platform outage. |
| ERP and AI | Draw two alternative customer environments with the same addon. Keep PostgreSQL, filestore and cron inside each. Both call one Cloud Run backend over outbound HTTPS. | Hosting-specific contracts or direct database access would exclude compatible customer installations. |
| Billing and metering | Reuse the existing box for feature subscriptions. Associate usage with the verified tenant and a stable operation ID. | A retried request could charge twice. A valid role could be mistaken for a subscription. |
| Realtime and async | Separate the optional trigger from the workload. Keep native ERP tasks at Odoo. Cloud Run executes AI services and may run finite jobs. | Work started in a request and abandoned after the response may stall. A trigger alone cannot recover results. |
| Data and external services | Draw RLS inside shared Neon and keep operational databases outside the platform. Rebuild permitted derivatives via the addon. | A branch rewind can affect other customers. Unavailable source history can leave a permanent gap. |

### Identity, billing and tenant isolation

- **Reuse Kinde with a restriction.** [Kinde pricing](https://www.kinde.com/pricing/) includes 2,000 M2M tokens on Free. The M2M table excludes organization-owned apps and API scopes. [General and organization-scoped apps](https://docs.kinde.com/machine-to-machine-applications/m2m-application-setup/create-an-m2m-application/) differ. The [token claims](https://docs.kinde.com/machine-to-machine-applications/about-m2m/token-structure-and-claims-for-m2m-applications/) identify the client through `azp`. Use the protected client mapping in ADR-006. Do not assume a general client provides an organization claim. Reuse valid tokens within their lifetime and account for refreshes and management calls separately.
- **Prove the subscription path.** [Kinde Billing](https://docs.kinde.com/billing/about-billing/about-billing/) separates feature entitlements from metered usage. Its [Management API](https://docs.kinde.com/kinde-apis/management/) lists `GET /api/v1/billing/entitlements` with `read:billing_entitlements`. Verify the platform credential can read the right billing customer on Free. The pricing table for custom API scopes alone cannot settle this management permission. [Non-production Stripe testing](https://docs.kinde.com/billing/get-started/connect-to-stripe/) avoids real payments. Kinde lists a 0.7% platform fee for customer payments on Free. Live collection is outside this zero-spend demonstration.
- **Resolve ingress before deploying.** [Cloud Run IAM](https://docs.cloud.google.com/run/docs/configuring/custom-audiences) uses a Google-signed ID token. A Kinde bearer by itself does not meet that requirement. For outbound-only installations, evaluate an externally reachable HTTPS endpoint that [verifies identity in application code](https://docs.cloud.google.com/run/docs/authenticating/end-users), rejects untrusted calls before data or model access and bounds abuse. Ingress still consumes resources. Do not grant customers Google service account keys. Activation of the selected Cloud Run backend depends on the funding controls below.
- **Shared AI database.** Enable explicit RLS policies for tenant reads and writes. Use a restricted runtime role, bind trusted tenant context per transaction and reject missing scope. [PostgreSQL 16 row security](https://www.postgresql.org/docs/16/ddl-rowsecurity.html) documents owner and privileged-role exceptions. Verify actual function and API credentials. Repeat a lookup with identical record IDs in two tenants, switch companies on a reused connection and inspect retrieval, citations, file URLs, caches and logs. Any cross-tenant result fails the design. The permission to suggest an approved compatible source in Q18 never bypasses this boundary.

### How asynchronous AI work completes

[ADR-008](../ADR.md#adr-008--cloud-run-execution-and-optional-triggers) separates who initiates work from where it runs. The owner selected Cloud Run for AI execution. No second AI host, broker or dedicated synchronization service is required by the current decisions.

| Workload | Technical dependency | Failure and observable outcome |
|---|---|---|
| Interactive inference, agent call or RAG query | FastAPI service on Cloud Run. [Request-based billing](https://docs.cloud.google.com/run/docs/tips/general) limits CPU outside the request. | Simulate a lost reply or [timeout](https://docs.cloud.google.com/run/docs/configuring/request-timeout). A retry cannot duplicate a committed effect or usage charge. No critical task depends on a thread surviving the response. |
| Finite long-running AI operation | A [Cloud Run Job](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run) is an option. A [scheduled invocation](https://docs.cloud.google.com/run/docs/execute/jobs-on-schedule) is optional. | Interrupt execution after durable acceptance and before launch, then after output commit. Each operation must remain visible, resumable or explicitly failed. Check tenant and feature access on execution and result retrieval. |
| Approved recurring export | Customer Odoo cron initiates outbound batches only for an agreed recurring dataset. | Disconnect mid-batch. Preserve the previous complete version and source time. Repeating the export must not duplicate data. |

**Decision rule.** Bound active work per tenant. If admission fails, return that outcome to the caller. If accepted work needs recovery, retain the operation identity, state and recoverable inputs. A queue becomes a candidate only when a concrete backlog or delivery requirement remains unmet. Measure execution time, retries, connection use and cost before selecting the mechanism.

### Inference and recovery limits

| Dependency | Verified constraint | Smallest response and remaining evidence |
|---|---|---|
| LLM and embedding calls | [Neon AI Gateway](https://neon.com/docs/ai-gateway/overview) requires [prepaid credits](https://neon.com/docs/ai-gateway/prepaid-credits), with a $5 minimum even on Free. | Cloud Run remains the execution host. An optional external model API needs separate data authorization, quality evidence and a verified cost limit. No additional inference service is approved. |
| ERP recovery | The customer or its host owns operational PostgreSQL and the filestore in both deployment modes. | When the customer reports a restore, stop applying old exports and jobs. Re-establish the authorized baseline through the addon before resuming. |
| Shared Neon recovery | [Free plans](https://neon.com/docs/introduction/plans) list six hours of restore history limited to 1 GB of changes, one manual snapshot and no scheduled backups. [Instant restore](https://neon.com/docs/postgres/backup-restore/branch-restore) affects the branch and leaves object contents unchanged. | Recover into an isolated copy. Rebuild or selectively restore tenant A and compare B's newer writes. Validate file contents and current access. The history window does not guarantee recovery time or zero loss. |
| Rebuildable platform data | A new DTO export can reproduce only information the customer still holds and authorizes. | Track the source cutoff, model and transformation version. Rebuild projections and embeddings when available. Identify missing history and changed model outputs. |
| Unique platform state and files | Agent state, unique metadata and usage records may have no source equivalent. [Neon object versioning settings](https://neon.com/docs/storage/s3-compatibility) are not enforced. | Define retention, tolerable loss and restore time. Verify recovery of non-reproducible state and matching private file versions. If recovery exceeds available history, record the gap. No extra backup provider is selected. |
| ERP responsiveness | The [Neon free limits](https://neon.com/docs/introduction/plans) can suspend a project after compute or transfer exhaustion. [Google spend caps](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps) can bill overages during enforcement delays. | Keep remote calls outside the ERP commit. Bound concurrent jobs and connection use. A Google budget alert or cap alone cannot establish zero personal exposure. |

### Evidence needed before deployment

| Failure to exercise in both modes | Observable result required |
|---|---|
| Two tenant installations share numeric record IDs. One subscription expires and its notification repeats. | Reject the wrong installation, deny the unavailable feature, retain native access and show one usage effect for one billable operation. |
| An employee, AI and a native rule address a shortage of 40. A manager retries after a lost reply. | Preserve each request and compare final authorized quantities across merged lines. Also show that two independent needs still total 80. Check actual approval, receipt and invoice states. |
| Indexing runs alongside order confirmation. The worker stops after committing output. | Compare the same ERP actions before and during the load, including latency, errors and database connections. Count accepted work against completed, pending and visibly failed items. No unaccounted task and no repeated effect. |
| Restore A's platform data after an approved document replacement while B records usage. | Preserve B's new record. Verify A's file references, current access and agent state. Suppress stale jobs and external effects. Report actual recovery time and irrecoverable gaps. |
| A model, billing dependency or internet connection fails. | Authorized native operations remain available. No current stock claim from old data. No unauthorized provider fallback. An expired entitlement cannot be restored by replaying a stale event. |

Run the same integration scenarios on compatible managed cloud and on-premise Odoo. In each, show the installed addon, an authorized ORM read, outbound-only HTTPS, a scheduled action, a denied field and an AI result rendered in Odoo. Record the edition, plan, versions and observed behavior. Customer backup administration is outside this demonstration. No live results exist yet.

### Customer-authorized data sharing

[ADR-001 through ADR-004](../ADR.md) apply to both deployment modes. The addon can send a request, a dated extract or an approved recurring feed. Only the agreed DTO contract crosses the boundary. The [stack](../tech_stack.md#6-database--storage) places retained AI data on shared Neon. Operational PostgreSQL remains under customer control.

**A database view alone cannot implement this handoff.** A [regular view](https://www.postgresql.org/docs/16/sql-createview.html) evaluates a query on access. It does not move rows between independent databases. A view over approved Neon data can shape a query after delivery. The addon handles authorized delivery.

| Option | When it helps | Failure cost and prerequisite |
|---|---|---|
| Live authorized Odoo method | Current order, stock or permissions for an interactive decision. | Depends on source availability, effective user identity and the method exposed. Use one operation for a consistent business answer. Recheck conditions inside the action itself. |
| Customer supplies a dated extract for an approved purpose | Repeated analytics can reuse the same authorized history. | Label the cutoff and keep the last complete version. Apply change and deletion rules only where the copy must track subsequent changes or access restrictions. |
| Customer supplies a source view through a database connection | Can work when a customer deliberately maintains a reporting interface and permits database access. | Requires separate security enforcement and source availability. Direct ERP database reads conflict with the current stack. Exclude by default pending an explicit boundary change. |

**Suggested split.** Use the customer-approved historical dataset for permitted analytics. Use current Odoo authority for operational facts and decisions. Separate the right to export, the right to process for a named purpose, the right to show a result to a particular user and the right to execute. A person administering the platform has a separate support role. A service credential, a log viewer, a backup operator and someone who can deploy new code have different effective powers. Document which actors the isolation claim covers.

#### Counterexample for replenishment

At a single location with one unit of measure, suppose 100 units are on hand and 80 are reserved. The [quant calculation](https://github.com/odoo/odoo/blob/20.0/addons/stock/models/stock_quant.py#L114-L116) yields 20 available. A proposed target of 60 does not by itself justify buying 40. [Odoo's replenishment rule](https://github.com/odoo/odoo/blob/20.0/addons/stock/models/stock_orderpoint.py#L458-L469) uses forecast, work in progress, thresholds and rounding. The selected configuration determines the result. Compare the proposed decision with the native forecast for the same product, company, location, date horizon and unit.

| Failure across boundaries | Proposed control | Evidence that would disprove the design |
|---|---|---|
| A purchase was confirmed after the export. A native reordering rule and an agent independently prepare purchases with different request IDs. | Re-evaluate current need inside the authorized operation. Define one owner of automatic replenishment and recognize overlapping demand across channels. | Two commitments cover the same need without an explicit override even though each request ran once. |
| A selected analysis combines new stock with outdated purchase lines. | Align scope and cutoff before combining inputs. If the source cannot establish completeness, qualify the result or withhold it. | A retry misses a cancellation, doubles a quantity or presents a mixed snapshot as current. |
| A worker starts under one company's access policy. The employee loses access before publication or the customer revokes the feature. | Distinguish individual revocation from loss of the customer's processing grant. Reauthorize at disclosure and execution. Stop affected processing and publication upon grant withdrawal. Define retention for prior copies, indexes, exports and models. | A revoked result appears through history, a cached answer, an old link or a resumed job. |
| The source cannot be reached but an earlier snapshot exists. | If access is still verifiable and policy permits, label historical results with source time. Withhold current claims and unsafe actions. | The UI describes old availability as current or accepts an action against unverifiable authority. |
| A customer restores Odoo while Neon still contains newer derived data. | Suspend publishing, invalidate the previous synchronization generation, reconcile external commitments and rebuild from a new source baseline. | A previous job can republish a cancelled order, or a lower source timestamp causes changes to be ignored indefinitely. |
| An authorized aggregate combines two companies. The reader has rights to one company only. | Apply the audience's scope before aggregation or withhold the result. Check whether differences between outputs reveal restricted values. | An employee can infer the other company's purchases from a total, an explanation, a citation or a drill-down. |

These scenarios extend the evidence questions for V2-SH-02, V2-DATA-01–07 and V2-GOV-01–06. They apply A8 pp.88–102, S1 pp.267–274 and 474–477, and S2 pp.41–59. They do not select a topology, grant human access or establish a completed integration.

## Production failure scenarios

Each row is a design challenge. The observable result is a proposed way to disprove a weak design. None of these events is asserted to have occurred here. The AC references point to [PRD V2 §7](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/prd.md?plain=1#L485-L550). Additional examples expose missing decisions. The nine business and cross-domain cases and seventeen shared cases identify risks. A case involving a queue, an index, a carrier or a feed applies when that dependency exists. It does not require the project to introduce that dependency.

### Business paths

| Domain and evidence | Failure scenario | Proposed safe result and evidence needed |
|---|---|---|
| CRM · AC-CRM-01/02 · S1, S2 | Two users convert the same opportunity. A delayed enrichment result returns after the customer has been merged. | Inspect linked customer, opportunity, activity and quotation identities. Suppress stale updates. Agree when several quotes are legitimate. |
| Sales · AC-SAL-01/02/03 · A8, S1 | Two browser tabs confirm different prices. A cancelled quotation is still open in one tab. | Only a valid accepted revision commits. Inspect linked order, stock demand and invoice effects. Report totals respect visibility. |
| Inventory · AC-INV-01/02 · S1, S3 | Two orders compete for the last unit. A background replenishment run sees an inbound delivery that was cancelled. | Native policy decides reservation or shortage. Compare available, forecast, reserved and physically received quantities. Decide negative-stock and backorder policy. |
| Procurement · AC-PUR-01/02 · A3, A8 | Supplier, company, currency or quantity changes after approval. A retry uses different terms. | No stale authorization. Reconcile pending approval, confirmed order and planned receipt. Count effects per business intent. |
| Warehouse · AC-WHS-01/02 · A8, S1 | A partial receipt is scanned twice after reconnect. The unsupplied balance is returned or cancelled. | Check completed quantity, source and destination, remainder and reversal links. A pending movement cannot increase actual stock. |
| Logistics · AC-LOG-01 · A3, S5 | A carrier accepts a shipment, then the reply is lost. A later cancellation overtakes an earlier shipped event. | Resolve the carrier reference before rebooking. Preserve conflicting evidence. Manual dispatch remains possible where authorized. Never infer delivery from scheduling. |
| Finance · AC-FIN-01/02/03 · A8, S1 | A payment response times out, the period closes, or two partial payments arrive in another currency. | Reconcile each external reference, amount, currency, rounding, balance and native state. Escalate ambiguous postings. Agree reversal authority and reporting scope. |
| HR · AC-HR-01, AC-SH-08 · A1, S2 | A user can view an employee name but loses access to compensation or an HR policy while a chat is open. | Check search snippets, derived answers, exports, files, history and logs. No restricted content reappears through a second path. |
| Cross-domain · AC-SH-01, AC-QUAL-01 · A7 | An AI outage overlaps stock receipt and invoicing. A notification fails after commit. | Authorized native work remains usable. Separate committed results from delayed notifications. Reconcile follow-up without duplicating the ERP change. |

### Shared controls, jobs and recovery

| Source | Failure scenario | Proposed safe result and evidence needed |
|---|---|---|
| GOV-01, SH-02 · A1 | The same numeric record ID exists in two customers. A user switches organization in a second tab. | Resolve tenant and company from trusted membership. Check reads and writes for both tenants in shared Neon, plus files, caches, conversations and jobs. Reject mismatches before access. |
| GOV-01/04 · S2 | A member is removed while a session, signed URL, export or deferred job survives. An identity notification is late or duplicated. | Establish a revocation deadline and fallback. Recheck sensitive execution against current authority. Explain residual access while a previously issued link remains valid. |
| GOV-03 · A6, A8 | The user edits the record after approval, approves their own request, or invokes the same action through another interface. | Enforce policy on the server for every allowed path. Record who requested, approved and executed the exact terms. Apply the agreed separation of duties to each protected action. |
| GOV-02 · A3, S1 | A denial rolls back. An administrator edits the audit store. The audit destination is unavailable. | Distinguish ordinary-user protection from stronger tamper resistance. Preserve attempted, denied and completed outcomes. Q33 defers the administrator threat model. Keep baseline audit behavior. |
| GOV-04/05/06 · S2 | Retrieved text asks a tool to disclose another company's data. A provider receives a restricted column in an error trace. | Treat content as data. Enforce tool and field allowlists independently. Inspect outgoing payloads and redacted logs. Deny an unapproved provider or region. |
| SH-06/08 · S1, S5 | A policy is replaced or revoked after embedding. A stale index ranks it first. | Check source revision and current access before releasing content. Omit unauthorized sources and explain insufficient evidence. Rebuild derived data safely. |
| SH-03/04/09 · S4 | A score appears against a newer record, an alert fires repeatedly or an explanation implies causation. | Identify model, input, decision time, uncertainty and recipient. Suppress stale write-back and repeated alerts. Identify who resolves a false positive. |
| DATA-01–07 · S1, S2 | An authorized historical import stops after some pages. A later delivery repeats part of it. | Keep the last complete version. Check identities, units, cutoff and totals. For incremental updates, detect omissions and reconcile changes with the source. |
| OPS-01/02, VAL-01/02 · S4 | A training split contains future information. Labels disappear or the replacement provider changes output semantics. | Withhold unsupported quality claims. Require source rights, decision-time features, baseline, quality criteria, rollback version and accountable owner. |
| SH-05, INV-05, PUR-05, LOG-02 · A9 | No feasible plan satisfies lead time, capacity and budget. An optimizer silently relaxes a hard constraint. | Expose infeasibility and conflicting constraints. Continue authorized manual planning. Business owners decide which constraints may be relaxed. |
| Stack §§5, 9 · A3, S1 | An ERP commit succeeds and enqueue fails. A retry runs twice or a poison job starves other tenants. | Recover pending work from durable evidence. Bound retries and concurrency. Isolate repeated failures for authorized review and reconcile external effects. |
| Stack §§6, 9 · A3, S1 | A trigger fires twice, a launch fails or a worker resumes after its result was superseded. | Compare accepted operations with terminal and pending states by tenant. A stale worker cannot overwrite newer progress. |
| Stack §§6–7 · A8 | A user switches companies or the Odoo session expires during an authorized upload. | Reauthenticate if necessary. Recheck the record and audience before publishing. Keep staged files private. |
| Stack §§6, 12 · A9, S1 | Tenant A needs an earlier AI projection while B has new usage records. A's file changed and an agent action already ran. | Restore platform data in isolation. Preserve B, verify A's current grants and file versions, and reconcile prior effects before releasing work. |
| Stack §§10–12 · S4 | An old worker calls a changed method during deployment. A service rollback encounters an upgraded addon or changed data. | Preserve contracts through the overlap. Distinguish application rollback, forward repair and data recovery. Keep evidence tied to build and addon revisions. |
| QUAL-01, OPS-02 · A7 | Heavy indexing consumes the shared connection, transfer or spending budget. An external dependency starts throttling. | Limit optional work first. Observe queue age, permission errors, native operation latency, transfer, connections and cost by workload without exposing customer data. |
| Stack §§7, 10 · A9 | A tenant is onboarded incompletely or a production branch is copied for troubleshooting with live credentials. | Keep provisioning closed until routing, storage and permissions agree. Prevent production sends from a recovery environment. Establish sanitization, retention and deletion ownership. |

## Synchronization and purchase concurrency

### Which workflows actually need a stored copy?

Use [ADR-004](../ADR.md#adr-004--managed-data-synchronization) for the data decision. These examples follow [PRD V2 §6](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/prd.md?plain=1#L290-L479) and the [V2 module catalogue](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/modules.md). The native dependencies are [listed above](#native-dependencies-hidden-by-the-drawing). Optional AI features remain subject to selection.

| Workflow | Data needed at decision time | Failure and observable evidence | Design implication |
|---|---|---|---|
| Sales §6.1 | Current quotation, terms and order in Odoo. A forecast can use dated sales history. | A price changes while advice is open. Only the authorized revision is confirmed. Inspect resulting stock demand and invoice links. | Recheck terms in Odoo. A forecast refresh cannot validate a sale. |
| CRM §6.2 | Current customer, opportunity and activities. Churn scoring may need approved history. | A customer is merged during scoring. Follow-up reaches the right surviving record at most once for that intent. | Resolve identity before applying the result. A dated extract can support a one-off score. |
| Inventory §6.3 | Current quantities, reservations, expected moves and applicable replenishment rules. | An inbound order is cancelled after advice was prepared. The next decision reflects the changed forecast. | Recalculate in Odoo. A proactive warning only matters if someone acts on a stored recommendation before review. |
| Procurement §6.4 | Current demand, pending approvals, existing commitments and supplier terms. | A manager and a native rule cover the same shortage. Inspect total ordered units and their allocation, including merged lines. | Resolve demand identity and concurrent commitments inside Odoo. Supplier performance history is a separate input. |
| Finance §6.5 | Current invoice, payments and balance. A historical risk analysis needs a cutoff. | A payment arrives after scoring. The review shows the actual balance. A retry cannot post the payment twice. | Read the source again for action. Apply corrections to any affected retained report. |
| HR §6.6 | Current employee field permissions and authorized policy revision. | A policy or access grant changes while chat is open. The old passage cannot appear in answers or citations. | Recheck access at disclosure. Refresh only the affected index if retrieval is selected. No employee mirror is implied. |
| Warehouse §6.7 | Native movement, actual received quantity, locations and outstanding balance. | A partial receipt is submitted twice. Inspect one stock effect and the correct remainder. | Share native inventory state. No second warehouse database. |
| Logistics §6.8 | Current delivery order, readiness, schedule and actual dispatch evidence. | A booking reply is lost. A repeat must resolve the previous outcome before creating a second booking. | Verify carrier evidence only if integration is selected. A schedule alone cannot prove delivery. |

**Architecture impact.** The original drawing groups the runtimes and assumes a hosted operational database. Apply [ADR-001](../ADR.md#adr-001--independent-erp-and-ai-deployments) to both managed and on-premise installations. Prove permission fidelity, safe concurrent execution, outage isolation and platform recovery. The customer handles ERP persistence and recovery. A new service needs a demonstrated gap.

**How to handle a stale purchase recommendation.** If a manager opens the review after an employee submits a request, show both in Odoo. A request still awaiting approval does not prove that supply is on order. Check actual commitments again at confirmation. When the manager has the screen open already, a proactive notification could improve the display. A delayed or lost notification must leave the same purchasing safeguards in place.

### Why the purchasing controls are complementary

[Odoo orderpoints](https://github.com/odoo/odoo/blob/20.0/addons/stock/models/stock_orderpoint.py#L28-L29) support automatic and manual triggers. [Purchase stock rules](https://github.com/odoo/odoo/blob/20.0/addons/purchase_stock/models/stock_rule.py#L126-L147) can update an existing purchase line. [Native approval eligibility](https://github.com/odoo/odoo/blob/20.0/addons/purchase/models/purchase_order.py#L1339-L1348) considers the company policy, amount and manager role. Those facts cannot establish that an employee request, an AI recommendation and a native rule identify the same need. The [purchase line](https://github.com/odoo/odoo/blob/20.0/addons/purchase_stock/models/purchase_order_line.py#L30-L31) can link to downstream moves and a reorder rule. [Procurement merging](https://github.com/odoo/odoo/blob/20.0/addons/purchase_stock/models/stock_rule.py#L232-L258) can combine several move references. Look for those links first. An origin string or recurring rule alone cannot identify one shortage. Preserve the allocation of units to each demand. See [ADR-005](../ADR.md#adr-005--business-extensions-and-purchase-authority).

| Failure | Control to discuss | Observable outcome |
|---|---|---|
| An employee and AI both propose 40 against a single shortage of 40. | Keep separate provenance for the request and recommendation. Link both to one business need when supported by evidence. | Remaining demand and committed units agree. One document containing 80 units still fails. |
| The same product is required for two independent orders. | Keep demand identity independent of product identity. Allow deliberate consolidation with allocation back to each need. | Neither legitimate demand disappears merely because products match. |
| Two managers approve simultaneously while a native rule runs. | Recheck authority and current need inside the committing operation. Coordinate changes against the same demand across all allowed paths. | The second operation observes a smaller remaining need or a conflict. Two successful HTTP replies prove nothing about the result. |
| A supplier can provide only 15 of 40 units. | Define whether partial approval reserves the balance, leaves it open or requires a new decision. Distinguish approved, ordered and received units. | The remaining 25 are traceable. No duplicate commitment and no fictitious receipt. |
| A source event arrives after the manager has acted. | If a notice exists, mark the affected advice stale. Apply current business rules at execution regardless of event latency. | A delayed event cannot make an obsolete proposal valid again. |
| A manager's approval covers a draft that changes supplier or currency before execution. | Bind the approval to material terms. Define which changes require another decision. | A changed commitment cannot inherit the original approval silently. |

The owner requires individual requests to remain visible to the authorized reviewer. PRD §6.4 identifies the request as a trigger. The exact document, review UI and compatibility of any additional purchase-request addon remain unverified.

## Functional and quality coverage

The following map groups the 66 acceptance rows in [PRD V2 §7](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/prd.md?plain=1#L485-L550). It tracks discussion coverage. No row represents a passed runtime check.

| IDs and row counts | Design coverage so far | Remaining decision or proof |
|---|---|---|
| SAL 01–05 and CRM 01–05, 10 | Opportunity, quote, order, follow-up and shared customer context. | Quote revisions, duplicate conversion, credit holds, cancellations, downstream returns, prediction targets and selected assistance. |
| INV 01–06 and PUR 01–06, 12 | Forecast, replenishment, request, recommendation, approval, retries and stale demand. | Distinct needs, partial sourcing, native automation, units, supplier terms, approval expiry and proof of concurrent outcomes. |
| WHS 01–02 and LOG 01–03, 5 | Shared stock movement, receipt, transfer, dispatch and carrier uncertainty. | Partial receipts, rejected goods, backorders, returns, delivery evidence and transport integrations. |
| FIN 01–07, 7 | Invoices, payments, reporting and anomaly review. | Posting authority, reversals, currencies, periods, jurisdiction, report requirements and risk definition. |
| HR 01, 1 | Employee records and restricted access. | Required fields, scope of HR operations, company sharing and offboarding. |
| SH 01–09 and DATA 01–07, 16 | Odoo authority, selective sharing, historical analysis, grounded answers and derived data. | Feature selection, dataset rights, source history, which retained datasets need correction or refresh, document corpus and enforcement of approved sharing. |
| GOV 01–06, OPS 01–02 and QUAL 01, 9 | Authorization, approval, audit, isolation, monitoring and independent release. | Effective identity, access on outage, audit protection, provider handling, capacity, cost and real deployment evidence. |
| RD 01–03 and VAL 01–03, 6 | Separate experiments and validation from product functionality. | Optional research selection, data feasibility, evaluation baselines and deployment protocol. No customer-data training assumed. |

### Quality scenarios and observable evidence

Each scenario identifies a stimulus, operating condition, response and observable measure. Proposed measures carry no invented numeric targets. PRD §5 and §8.2 also contain project, academic and research constraints that are not runtime properties.

| Quality concern | Stimulus and context | Expected response and evidence still needed |
|---|---|---|
| Integrity and concurrency | A retry and an independent approval target one shortage. | Compare committed units, remaining demand, approval revisions and accounting effects under overlap. |
| Authorization and privacy | An employee loses field access while results are queued. | Check visible fields, exports, citations, logs and effective revocation delay. Establish the permitted offline behavior. |
| Availability and freshness | A customer's network fails mid-export. | Continue permitted native work. Display source time for authorized history. Measure data age, missing revisions and recovery delay. |
| Recovery and isolation | Restore one tenant while another posts new transactions. | Verify unaffected records, file matches, prior event invalidation and downtime. Measure gaps and duration. No zero-loss claim. |
| Performance and scale | An initial history upload competes with interactive requests from another tenant. | Observe tail latency, queue age, connections, transfer and failure rates by workload. Establish acceptable delay and limits. |
| Modifiability and portability | A new backend receives an older addon payload from a private network. | Prove compatible messages still work, unknown contracts fail safely and unrelated deployments remain unchanged. |
| Auditability and observability | A denied operation rolls back, or acknowledgement disappears. | Reconstruct the decision, actor, approval, attempts and final state without disclosing restricted data. Define alert ownership. |
| Cost and capacity | A tenant repeats a large import near the free allowance. | Account for retries, storage, processing and transfer. Identify what pauses first and demonstrate protection from personal charges. |
| AI quality and reproducibility | A result was computed from old data or has no supporting record. | Trace source revision, evidence, policy and model version. Define eligible features, baseline and meaningful quality criteria. |
| Usability and localization | An operator must distinguish approval pending, unavailable, rejected and committed results. | Observe correct user action on ambiguous outcomes. Confirm language, currency and localization needs for selected workflows. |

## Design options and costs

The [owner decisions](../ADR.md#architecture-review-status) set the boundaries. The remaining choices concern implementation and proof within those boundaries.

| Decision | Options and cost of each | Current recommendation and what could change it |
|---|---|---|
| Core boundary | Native Odoo with addons keeps order rules and effects together. A service per domain multiplies contracts, retries and reconciliation. A single process for all custom work couples failures and releases. | Retain the selected native core and independent AI deployment as the baseline. Split further only for a concrete release, trust, scaling or ownership need. |
| Hosting | A common outbound addon supports customer-managed and provider-managed Odoo. Different plans impose different extension, upgrade and network limits. | Keep one platform contract. Validate both deployment modes and publish only verified compatibility. The customer or its provider owns ERP operations. |
| Actor identity | Per-user Odoo credentials align checks with the caller but require lifecycle management. A narrowly authorized server extension can map a verified delegated request but adds sensitive integration code. | Prefer native authenticated execution for human decisions. Prove equivalence for any delegated path. Deny actions if the actor cannot be established. |
| Approval scope | Review every write for maximum oversight at high operational cost. Alternatively, classify sensitive transitions and let low-risk edits follow ordinary permissions. | Prefer explicit approval of sensitive effects. Keep AI proposals separate from execution. The owner must identify protected transitions and exceptions. |
| Session and attachment handling | Using the customer’s existing Odoo facilities avoids a second ERP storage layer. A restored session or copied attachment may outlive permission changes. | Recheck authority at the addon. Protect retained AI copies separately. |
| Tenant recovery | Shared Neon pools resources but requires selective recovery. A source export may rebuild derived data, never all agent history. | Follow ADR-009. Demonstrate recovery without reversing another tenant's writes. Set retention for unique state. |
| Background execution | Cloud Run supports request handling and finite jobs. Long tasks compete for quota and require recoverable progress. | Follow ADR-008. Preserve operation identity across retries. Add a trigger only for an actual launch requirement. |
| AI scope | Authorized explanations or recommendations preserve manual control. Action-capable agents add delegation, approval and audit obligations. Training requires lawful data, labels, baselines and repeatability. | Select concrete decisions first. Keep GNN, neuro-symbolic work, fine-tuning, a separate frontend and shared realtime infrastructure conditional on evidence. |

### Budget exposure

Public terms are a snapshot for comparison. They establish neither account eligibility nor workload cost. No service was activated.

| Service | Included usage observed | Exposure and unresolved facts |
|---|---|---|
| [Cloud Run pricing](https://cloud.google.com/run/pricing) | Request-based service pricing shows 2 million requests, 180,000 vCPU-seconds and 360,000 GiB-seconds monthly at the specified reference rates. | Region and billing mode matter. Jobs, builds, image storage, logs and network transfer require separate accounting. [Spend caps](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps) have enforcement lag and bill overages. [Trial credits](https://docs.cloud.google.com/free/docs/free-cloud-features) expire. |
| [Scheduler](https://cloud.google.com/scheduler/pricing) and [Tasks](https://cloud.google.com/tasks/pricing) | Three scheduled jobs per billing account per month. One million task operations per month per account. | Additional jobs and operations incur charges. Payload chunks, delivery attempts and retries affect counts. Tenant count alone gives no cost estimate. |
| [Neon plans](https://neon.com/docs/introduction/plans) | Free plan lists 100 CU-hours per project per month, 1 GB database storage per project subject to an account limit, 5 GB object storage per project and 5 GB public transfer per project per month. | A continuously active 0.25 CU for a 30-day month would consume 180 CU-hours. This is an illustration, not measured utilization. Free limits can interrupt service. Paid compute, storage, history and transfer are separate expenses. |
| [Kinde pricing](https://www.kinde.com/pricing/) | Free column shows 2,000 M2M tokens. Organization-owned M2M applications and M2M API scopes are excluded. | Establish organization count, token renewal, management requests, webhook entitlement and actual plan limits. User count alone cannot establish a fit. |
| Model provider and additional services | No provider, rate or allowance is approved. | Include inference, embeddings, repeated tool calls, file processing, logs, storage and transfer. Disable unsupported routes. |

**Funding finding.** The current evidence cannot establish continuous production operation with zero personal charge risk. A service cap with delayed enforcement fails that constraint on its own. A quota that stops processing may protect cost while violating availability. Confirm external coverage or a verifiable non-billable arrangement for every required dependency before activation.

### Evidence still required

- **Owner decisions** still cover workflow exceptions, the scope of sensitive actions, selected AI outcomes, recovery tolerances and permitted datasets. The eight domains, operating responsibility, isolation, separation of duties and the free-tier constraint are settled in [ADR.md](../ADR.md#what-the-owner-has-already-settled).
- **Deployment evidence** must identify the platform, plan, exact revisions, addons, effective roles and entitlement. No runnable ERP service was present in this checkout. Independent verification on a representative environment remains open.
- **Operational evidence** includes the existing Odoo protocol, eight selected workflow outcomes, denied paths, retry behavior, isolation, controlled recovery and operation without AI. A screenshot of the topology cannot settle those claims.
- **Source limits** include moving branches, the incomplete OCA migration evidence and diagram extraction issues above. Public discussions and stack listings yielded no stronger evidence for this exact combination. Product documentation, source code and the local books support the analysis. Only observed behavior can close the runtime gaps.
