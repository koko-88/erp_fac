# ERP architecture decisions

Original review · 24 December 2026 · `f13e45b`

Project II scope revision · 27 December 2026 · [previous version](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/ADR.md)

This record captures the owner's decisions and their trade-offs. Acceptance of a direction does not establish deployment readiness. The [PRD](prd.md) and [module catalogue](modules.md) govern product coverage. The [stack](tech_stack.md) reflects the current constraints. The [architecture diagram](our_design/ai_erp_architecture.png) separates the customer’s ERP environment from the central AI platform. See the [engineering review](our_design/engineering_principles.md) for the evidence and open failure scenarios.

**Decision status · architecture agreed, deployment unverified.** One add-on contract targets compatible managed cloud and on-premise installations. The customer chooses and operates Odoo directly or through its provider. The team operates the AI platform. The integration direction, component boundaries and recovery ownership are unchanged.

**Project II and first production release.** Project II demonstrates Sales and CRM on at least one compatible installation, with authorized Finance inputs. Production retains all eight domains and separate evidence from both hosting types. The diagram shows the design envelope. Its labels do not certify delivery. This revision qualifies Q1–Q6, Q21, Q33 and Q34 by milestone. [V3 traceability](docs/v3/traceability.md) preserves the prior scope and acceptance references.

```mermaid
flowchart TB
  subgraph customer["Customer or provider owns Odoo, PostgreSQL, filestore, cron and ERP recovery"]
    cloud["Managed cloud Odoo"] --> addon["Same addon installed in either environment<br/>Employee permissions → ORM → authorized DTO"]
    local["On-premise Odoo"] --> addon
  end
  subgraph platform["Platform team owns AI execution and platform recovery"]
    api["Cloud Run · FastAPI"] --> gate["Check installation, tenant and feature"]
    gate <-->|"Service identity and entitlements"| kinde["Kinde"]
    gate -->|Allowed| ai["Cloud Run · ML, agents and RAG"]
    ai <-->|"Authorized data only"| neon["Shared Neon · tenant RLS"]
    trigger["Optional external trigger"] -.-> gate
  end
  addon -->|"Outbound HTTPS"| api
```

The addon displays the structured response in Odoo. For longer work it can request the result over the same outbound path. Neither environment requires a public ERP endpoint.

Only approved retained data enters shared Neon under tenant policies. An AI result confers no permission to change ERP state.

## What the owner has already settled

The interview numbers below refer to the design discussion. The [migration register](docs/v3/traceability.md) maps the separate V2 open questions to V3.

| Discussion | Carry forward | Still needs evidence or a business choice |
|---|---|---|
| Q1–Q6 · operating model and authority | Eight domains at first production release. Project II follows [PRD §2](prd.md#scope). Plan for roughly 10–20 intermittent users with no personal charges. The customer owns the ERP environment. The team owns the add-on and AI platform. | Demonstrate isolation, permissions and separation of duties on each tested environment. See Q34 for the required evidence. |
| Q7 · purchasing | The employee can request, AI can recommend, a manager can review both and Odoo checks authority before execution. The same shortage must not be covered twice. | Identify the same need across channels, including native replenishment. Count quantities already committed and handle partial fulfillment. |
| Q8–Q12 · data and access | Keep operational authority in Odoo. Use approved history with its source time during an outage. See ADR-003 for corrections, retention and the limits on considering a separately authorized source. | A customer grant, an employee's access and a platform operator's access have separate scopes. No automatic grant follows from data possession. |
| Q13–Q20 · delivery | The addon sends approved data outward. The usual AI call returns its result on the same request. Recurring delivery is conditional. | [ADR-004](#adr-004--managed-data-synchronization) identifies which behaviors apply to each feature. |

Review each unresolved issue against a workflow, a failure and an observable outcome. Check the existing stack before proposing a change. An unanswered implementation detail does not reopen an agreed product decision.

## Architecture review status

Q21–Q34 record the owner's answers. The engineering conclusions below are proposals unless identified as accepted. See the [failure analysis](our_design/engineering_principles.md#production-failure-scenarios) for the original scenarios and the [updated technical review](our_design/engineering_principles.md#dependencies-after-q21q34) for service limits and evidence. The [operational capabilities](#operational-capabilities-under-review) have a Project II minimum. Production sizing and service choices remain open.

| Area | Owner direction | Remaining work |
|---|---|---|
| 1. Functional scenarios | Q21 · All eight domains for production. Project II uses the [coverage matrix](modules.md#coverage). Add or extend business modules as addons within the customer’s Odoo runtime. Q22 · Support subscriptions for platform features. | Confirm individual extensions as needed. No blanket commitment to payroll, carrier booking, external invoice submission or payment collection on behalf of ERP customers. |
| 2. Operational consistency | Q23 · Keep individual requests and route them to the authorized reviewer. Preserve distinct needs. Q24 · Human approval is required for sensitive actions. | Use native links where available. Prove overlapping approvals cannot buy the same demand twice. Configure protected transitions as each workflow is specified. |
| 3. Security and identity | Q25 · Odoo owns employee sign-in and ERP permissions. Kinde owns platform service identity and access to subscribed features. Both are required. | Prove a distinct installation identity, authorized organization and feature on Free. Keep platform checks out of ordinary ERP operations. |
| 4. Multi-tenancy | Q26 · One shared Neon database for approved platform data with explicit PostgreSQL row-level security (RLS). | Demonstrate isolation across requests, jobs, retrieval and recovery. |
| 5. AI architecture | Q27 · ML, agents and RAG. Exclude product and customer ranking from release one. Widgets can follow. Q28–Q29 · Exchange only agreed DTOs through the addon. | Use weekly gross billed units and 90-day account inactivity. Activate stockout work only through the gates in PRD §§4–5. No autonomous draft permission or unrestricted onward disclosure follows from the DTO. |
| 6. Deployment | Q30 clarified · Cloud Run hosts FastAPI and AI execution, including heavy workloads. External triggers are optional. | Choose request or job execution per workload. No additional queue or host selected. |
| 7. Reliability | Q31 clarified · The customer or its host recovers Odoo. We recover platform data using Neon and authorized rebuilds where possible. | Define retention and recovery objectives for irreplaceable state. No guarantee of zero loss or downtime. |
| 8. Performance | Q32 · Preserve interactive ERP performance and retain background work under contention. Expect light graduation-project use. | Bound admission and concurrency. Compare ERP behavior with and without background work. No unmeasured performance guarantee. |
| 9. Observability and audit | Q33 · Project II uses a protected event history. No administrator-proof claim. Preserve the separate production assurance requirement. | Verify request, denial, failure and actual effect through [V3-GOV-05](prd.md#v3-gov-05). No new audit service. See the [prior test](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/prd.md?plain=1#L537). |
| 10. Architecture validation | Q34 · One compatible Odoo installation suffices for Project II. Production still requires the same integration on managed cloud and on-premise. | Neither path is verified here. Apply the [validation scope](#validation-in-both-environments) separately. |

[Open implementation gates](prd.md#gates) and [module readiness](modules.md#readiness) replace the earlier managed-hosting discrepancy. Project II evidence covers only the named build and environment. A customer need not run both hosting types.

## ADR-001 · Independent ERP and AI deployments

**Accepted · hosting-agnostic integration.** The customer may use on-premise, cloud or managed Odoo. A compatible installation permits the custom Python addon, ORM access under the right user, persistent PostgreSQL and filestore, scheduled actions and outbound HTTPS. The customer or its provider handles runtime, sessions, workers, upgrades and ERP recovery. The platform team maintains the addon, contract and independent AI deployment. It needs neither inbound ERP access nor credentials for operational PostgreSQL.

**Compatibility boundary.** A managed plan that blocks custom addons cannot use this integration. Verify the selected edition, version, installation rights, dependencies, scheduled work and network policy in each environment. Neither the drawing nor the hosting label proves compatibility. Standard [Odoo Online](https://www.odoo.com/documentation/20.0/administration/odoo_online.html) cannot load the required custom Python add-on. A cloud-hosted offering that meets this contract remains eligible.

**Trade-offs**

| Gain | Cost or constraint |
|---|---|
| AI releases and dependencies can evolve without shipping an ML stack to each customer. | Older addons and queued work require compatible contracts and an upgrade policy. |
| Customers retain their operational environment. | Installability, outbound network access, identity mapping and operational support vary by environment. |
| Native ERP work can continue through an AI outage. | Keep AI calls off mandatory ERP commit paths. Bound waits and show unavailable or pending states. |

**Alternative considered.** Bundling model execution into Odoo removes the network hop but couples resource use and release schedules. Requiring one centrally hosted Odoo installation prevents integration with customer-managed environments.

**Evidence boundary.** [Odoo 19 deployment](https://github.com/odoo/documentation/blob/19.0/content/administration/on_premise/deploy.rst#L166-L208) and [Odoo 20 deployment](https://github.com/odoo/documentation/blob/20.0/content/administration/on_premise/deploy.rst#L166-L208) describe worker modes and routing. [Cloud Run's container contract](https://docs.cloud.google.com/run/docs/container-contract) describes temporary instance storage. Version 19 is a reference here. It has not been added to the support matrix.

## ADR-002 · Odoo mediates operational access

**Accepted direction.** A custom addon uses the Odoo ORM to read permitted records, verifies user and tenant context, maps approved fields to versioned request objects, sends HTTPS requests to the central AI backend, maps structured responses and presents results inside Odoo. Odoo retains business authority and executes permitted changes. The default integration gives the AI backend no customer operational database credentials and requires no public ERP database endpoint.

| Interaction | Responsibility |
|---|---|
| Interactive request | Odoo resolves the effective user, customer, company, records and fields before sending the minimum permitted input. The backend authenticates the calling installation and validates its permitted scope. |
| AI response | The addon validates the response and confirms the current audience before display. An AI suggestion grants no permission to change an ERP record. |
| Sensitive change | Odoo checks current permission, business state, applicable human approval and duplicate effects at execution. A remote acknowledgement does not establish the final ERP state. |

**Trade-offs.** This preserves Odoo's business logic and reduces database exposure. It adds addon maintenance, service authentication, mapping, contract versioning, network failure handling and responsibility for data that leaves the customer's environment. An authenticated installation alone does not establish end-user authority. Human support access is a separate control. The integration grants no human operator access by implication.

**Alternatives considered.** Direct reads of operational tables couple the backend to Odoo internals and [bypass ORM security](https://github.com/odoo/documentation/blob/20.0/content/developer/reference/backend/orm.rst#L706). An inbound JSON-2 client can fit a separately authorized reachable deployment. It cannot be the only path for a customer that permits outbound calls only. The stack's JSON-2 choice for external callers therefore does not define the addon-to-AI protocol.

**Response path · Q19.** Use the addon's existing HTTPS request and structured response for work that completes while the caller is connected. The ORM controls access and the DTO defines the message. Neither preserves a response after a disconnect. For longer work, ADR-008 separates the trigger, execution and result retrieval.

**Project II · C08, agent context.** Start with a small authorized snapshot. A structured response may request one allowlisted context type. The add-on checks the current user, company, record, field and purpose again before initiating at most one additional outbound request, tied to the original operation. Never accept generated queries or a callback into the ERP. Denied, stale or still missing evidence stops the investigation for review. Recheck access before displaying the result. A denial must not reveal the existence of a hidden record.

## ADR-003 · Authorized historical data in Neon

**Accepted conditionally per dataset.** When the customer supplies and authorizes a dataset for storage, store only that subset in tenant-isolated Neon storage. Refresh it only as required by the approved use. Odoo owns current operational state. Neon can hold approved sales and inventory history, derived features, embeddings and AI metadata. A customer without a historical feed can still use eligible request-based capabilities. Q26 selects a shared AI database with isolated customer data. ADR-007 defines the boundary.

Use the last successfully synchronized data for eligible analysis during a source outage. Preserve its observation time and distinguish it from current state. A stale copy cannot substitute for execution checks inside Odoo. The owner does not require a customer-initiated recall feature for data already supplied in this project. That scope decision establishes neither indefinite retention nor permissions for another purpose. Corrections, source deletions, access changes and retention rules are separate concerns.

**Project II · C03 and C04.** Keep business payloads transient by default, including prompts, tool state, logs and checkpoints. The [data lifecycle](prd.md#lifecycle) separates permission to retain evaluation pairs, index documents, send context to an external model and retain audit events. For authorized evaluation, Odoo holds the local subject link and reports the mature result by opaque prediction ID. Require the same verified tenant, company, task and window. Check corrections and expiry. With no permission to store pairs, use historical replay for the demonstration and leave live performance unknown. No general replication feed is required.

Apply document visibility, tenant, company, audience, active version and withdrawal checks before retrieval, provider transmission and display. On withdrawal exclude affected material immediately and remove chunks, embeddings and cached derivatives under the agreed policy. If current permission is uncertain, withhold the result. A retrieval grant never authorizes training.

**ML boundary · Q18.** Tenant isolation is the default. When a customer lacks enough data, the owner permits considering a compatible source only when the schema matches and explicit approval covers the proposed use. A suggestion must not disclose another customer's identity or data or trigger automatic sharing. Matching field names alone cannot establish equivalent units, labels or business meaning. Approval mechanics are deferred to implementation. Training on supplied customer records remains outside the current graduation-project plan. Project II does not exercise the Q18 exception, pool customer histories or train on customer records.

| Gain | Cost or constraint |
|---|---|
| Repeated historical analysis avoids re-reading an entire operational history. | Import, storage and validation consume the free allowance. Continuing updates add transfer and recovery work only if needed. |
| Analytics can continue from the last complete copy during disruption. | Lag, partial batches, corrections and out-of-order events can invalidate recommendations. |
| One central platform can serve several customers. | Enforce isolation in storage, jobs, caches, retrieval, model outputs, audit evidence and recovery. |

**Alternatives considered.** Live-only reads reduce stored copies but couple historical work to source availability. Full database replication moves more data than the authorized subset and adds source-specific dependencies. A view can expose a selected dataset after publication. [A normal view](https://www.postgresql.org/docs/16/sql-createview.html) does not provide transport.

**Access and freshness · Q14.** Select behavior from what the customer authorizes and how the source supplies it. Direct access by the platform to the customer's operational PostgreSQL is unnecessary in all three modes. Shared Neon is the selected store for authorized retained copies. It cannot determine how recently Odoo supplied them.

| Available input | Simplest usable path | Freshness and limitation |
|---|---|---|
| An approved historical file or one-time extract only | Import it once if storage is authorized. Repeat only when the customer supplies an update. | Display the source cutoff separately from import time. If the cutoff is unknown, say so. There is no live feed to synchronize. |
| A request for current data with permission to process it only for that request | Odoo reads via the ORM, sends the allowed request and displays the response using ADR-002. | Current at source read time. Do not create a historical copy from this permission. |
| An authorized recurring feed | Odoo initiates approved updates. Reuse existing capabilities before adding a provider. | Recover in bounded batches. Faster notification depends on the cost of waiting for the next update. |

With no authorized input, report the missing evidence. No default event frequency or latency target was approved. For historical data, importing a file today does not make yesterday's stock current.

## ADR-004 · Managed data synchronization

**Owner direction · Q20.** Odoo initiates publication. Withdraw the proposed synchronization module inside the AI backend. Use an existing capability if it meets the contract. Otherwise evaluate a managed free-tier integration. The AI backend consumes authorized results and has no required role in transporting the feed. Do not build a queue, transactional outbox, replication engine or custom retry scheduler. The current diagram uses the existing addon path. A separate provider remains conditional on a specific recurring feed.

**Scope correction.** No extra synchronization service or zone is justified by the eight principal workflows alone. Keep the request and response in ADR-002. Use ADR-003 when the customer authorizes a retained dataset. A DTO defines what arrives and how to interpret it. It cannot tell a consumer about a later cancellation unless the source supplies new information.

[PRD §3](prd.md#core) requires Odoo authority, controlled access and isolation. [Data contracts](prd.md#contracts) define permitted history and availability times. A model outcome sent on demand by the add-on does not require recurring synchronization. If recurring exports are enabled, apply the checks below to that specific feed.

### Which behavior does the feature need?

| Feature and observable outcome | Smallest path to evaluate | Trade-off |
|---|---|---|
| The manager reviews a recommendation against remaining need in the [production purchasing example](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/prd.md?plain=1#L338-L385). | Read authorized facts in Odoo. Return advice through ADR-002. Check remaining need, permission and approvals again when committing. | The AI can be unavailable. Authorized ERP work must continue. A recommendation on an open screen can age. |
| An analyst uses five years of approved sales through a stated date, a [V2 historical example](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/prd.md?plain=1#L211-L218) under ADR-003. | Use a dated extract. Import once in bounded batches if storage is authorized. Keep the last complete version visible if a replacement fails. | Results cover that date. New sales require a new input only when the analysis needs them. |
| An analysis must include later corrections without a new user request. | If approved, start with replacement extracts when practical. Use incremental changes when the required freshness, history or free allowance rules out full replacement. | A snapshot can miss intervening changes. If every correction matters, the source must supply them. |
| A stored recommendation must be flagged as stale before the next review, Q7. | Only this timing requirement calls for proactive notice in the purchase example. A scoped change notice may suffice without copying order lines. | Earlier warning depends on delivery. Odoo still checks the action if the notice never arrives. |

### Applicability of the eleven proposed specifications

| Specification | When it applies | Minimum observable result |
|---|---|---|
| Selective data synchronization | Every export, including a single request | Only approved companies, records and fields leave Odoo. |
| Initial data load | A consumer needs a historical baseline | The approved scope and cutoff are known or marked unknown. An interrupted import cannot appear complete. |
| Incremental synchronization | A retained copy needs continuing updates and a fresh extract is inadequate | Later changes reach the copy without resending all history. A repeated complete snapshot remains an option for small datasets. |
| DTO and schema mapping | Every exchange | Both sides agree on the meaning of identifiers, units, currency and time. An order and a receipt stay distinct. |
| Idempotent upsert | A repeat can duplicate a stored effect | Reimporting a batch leaves totals unchanged. A versioned snapshot can meet this without row upserts. A read-only answer needs no upsert. ERP command idempotency still applies. |
| Change ordering | Updates or results can overtake one another | An older result cannot replace a newer applicable one. Compare revisions within the affected record or dataset. No global ordering required. |
| Retry and recovery | A failure can interrupt a request or import | A failed read can be requested again. An import can safely restart or resume. For an agreed recurring feed, catch up in bounded batches after disconnection. |
| Delete or archive propagation | A retained copy or index must reflect current eligibility | Exclude cancelled records from active totals and inaccessible content from answers. Preserve authorized history where required. No blanket physical deletion rule. |
| Tenant isolation | Every path | The same record ID at two customers never crosses access boundaries. Apply company, user and field permission checks. |
| Schema evolution | Independently deployed addon and backend versions | Compatible DTOs continue to work. Reject incompatible meanings visibly. An internal Odoo schema change can stay behind the mapping. |
| Reconciliation | Completeness matters across imports or changes | Check the supplied scope and totals. For an incremental feed, detect gaps and repair from approved source evidence. An isolated request needs no recurring comparison. |

**Carry forward Q13–Q20.** Concurrent initial loading only matters if the source changes during a required import. No snapshot protocol was chosen. Q14 depends on available input. Q15–Q17 retain bounded catch-up, duplicate and stale protection, gap repair and corrections for applicable feeds. Q18 governs approved data use in ADR-003. Q19 uses the existing response path. Q20 rules out an AI-side synchronization engine.

**Decision for this review.** Defer provider selection. Reopen it for a named feature only when on-demand access or an approved extract cannot meet its outcome. Record the missing behavior, the effect of waiting and the evidence for the smallest change. The free-tier constraint applies to any such change. The earlier S1–S12 list is a risk reference. It imposes no blanket acceptance gate on ADR-002 or ADR-003.

<details>
<summary>Earlier recurring-feed research, S1–S12 and provider trade-offs. No provider selected.</summary>

### Existing capabilities checked first

The local [stack §§5–9](tech_stack.md) names components and contains no configured synchronization pipeline. The findings below concern their documented capabilities. No customer account or deployed infrastructure was inspected.

| Existing technology | Evidence and reuse decision |
|---|---|
| Odoo ORM, scheduled actions and webhooks | Reuse the addon for authorization, mapping and export. [The 20.0 webhook action](https://github.com/odoo/odoo/blob/20.0/odoo/addons/base/models/ir_actions.py#L973-L1013) sends after commit with a one-second timeout and logs errors. It lacks a durable redelivery loop in that path. [Scheduled actions](https://github.com/odoo/odoo/blob/20.0/odoo/addons/base/models/ir_cron.py#L802-L840) can run batches but need a live source worker. |
| Neon | [Realtime](https://neon.com/docs/realtime/overview) updates queries after data reaches Neon. [Postgres-to-Neon replication](https://neon.com/docs/guides/logical-replication-postgres-to-neon) includes a snapshot and changes but needs source database connectivity from Neon and a replication role. This fails the private outbound-only ORM boundary. [Neon-to-Neon replication](https://neon.com/docs/guides/logical-replication-neon-to-neon) can keep compute active while subscribers connect. An approved export database could change the comparison, at additional operational cost. |
| Cloud Run, Jobs, Scheduler and Tasks | [Jobs and Scheduler](https://docs.cloud.google.com/run/docs/execute/jobs-on-schedule) run workloads. [Cloud Tasks](https://docs.cloud.google.com/tasks/docs/dual-overview) retries work after enqueue and can deliver duplicates. None can see a source change that never left the customer. [Task operations](https://cloud.google.com/tasks/pricing) and [scheduled jobs](https://cloud.google.com/scheduler/pricing) have finite free allowances. [Spend caps](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps) can bill overages. |
| Other Google Cloud options | [Datastream](https://docs.cloud.google.com/datastream/docs/overview) requires source connectivity and lists BigQuery and Cloud Storage as direct targets. [Application Integration](https://cloud.google.com/application-integration/pricing) includes 400 executions and 20 GiB monthly with two nodes for Google services. Third-party nodes are billable. The [connector catalogue](https://docs.cloud.google.com/integration-connectors/docs/all-integration-connectors) did not establish a free Odoo-to-Neon route. |
| Kinde and optional Cloudflare | [Kinde webhooks](https://docs.kinde.com/integrate/webhooks/about-webhooks/) cover identity-platform events. [Cloudflare Queues](https://developers.cloudflare.com/queues/platform/pricing/) offers 10,000 operations per day on Free with [24-hour retention](https://developers.cloudflare.com/queues/platform/limits/). These operations include reads, writes and deletes. [Basin Pipelines sinks](https://developers.cloudflare.com/basin-pipelines/sinks/) list Basin Catalog and R2. Neither handles the entire Odoo export and Neon application path. |

### Earlier risk checklist for recurring feeds

**Conditional on a recurring feed.** Q15 requires buffering changes during disconnection and sending bounded batches after reconnect without starving other customers. Q16 requires protection against stale and duplicate updates plus gap detection and repair. Q17 requires corrected current values and a history for records that need traceability. A corrected invoice of 10,000 replaces 100,000 in current totals. The prior figure remains attributable to its reporting cutoff without double counting. Which datasets need this history remains open.

The earlier review explored failure cases for a continuously updated copy. Use only the rows that apply to the selected feature. The owner has not set a global freshness target, recovery interval or initial load protocol.

| ID | Behavior and success condition | Evidence required for acceptance |
|---|---|---|
| S1 | Both managed cloud and on-premise Odoo can publish over outbound HTTPS. No inbound ERP route, operational database credentials or unrestricted replication. | Supported addon and host versions, connection directions and permissions for both paths. |
| S2 | Odoo exports only approved datasets, records and fields. Bind each installation to its customer server-side. Preserve company scope and prevent cross-customer read, write and replay. | Two customers with overlapping record IDs. A mismatched customer claim fails. Inspect destination, error payloads, credentials and logs for forbidden data. |
| S3 | Reuse managed or maintained synchronization machinery. Project code may map fields, authorize and interpret business changes. | Name the component that owns durable work, delivery, retries, replay and loading. Reject a design that delegates these back to a new custom engine. |
| S4 | Stay within recurring free allowances across all customers without exposure to personal charges. Trial credits do not count. | Plan eligibility, processor terms, billing controls and an account-wide usage estimate covering initial import, replay, steady changes, idle compute, transfer and logs. Document what stops first. |
| S5 | Initial history and concurrent edits converge. An interrupted batch never replaces the last complete dataset. | Compare source and destination identities, quantities and totals at the same cutoff after a restart, a concurrent edit and a cancellation. |
| S6 | Recover after source disconnection, a lost reply, worker replacement and destination downtime. An ERP rollback publishes nothing. | Durable source job or recoverable source history, receipt evidence and final destination state. Show recovery even when no later edit occurs. |
| S7 | Repeated delivery leaves one effective revision. Older revisions cannot overwrite newer ones. Missing changes are detectable and repairable. | Deliver created, cancelled, then older approved events, including a duplicate. Show the cancelled result, the gap record and reconciliation evidence. |
| S8 | Preserve sufficient context for corrections, reversals, deletions and source restores. Distinguish an approved order from a physical receipt. | Reconcile a corrected invoice, cancelled purchase and restored source. A pre-restore job cannot replace the recovered state. Agree history and deletion policies separately. |
| S9 | Enforce compatible schemas and stable units, currency, location and time. Isolate rejected records or batches. | A breaking field or invalid unit yields a visible rejection. Valid work can resume without advancing past missing data silently. |
| S10 | Bound retries and backlog effects across tenants. Keep native work available. | Observe backlog age, oldest failed item, replay controls and impact on a second customer during a catch-up burst. Agree limits by use case. |
| S11 | Distinguish received, applied and complete. Expose source time and lag. A delayed event never authorizes a purchase. | Withhold a batch mid-load. Show the last complete snapshot with its age. Compare interactive freshness against the eventual owner-approved target. |
| S12 | Make failures diagnosable and replay authorized. Restrict destination credentials and third-party retention. | Trace a change from Odoo to Neon, inspect credential rotation, region and retention terms, and recover one tenant without disclosing another's payload. |

### Candidate routes

**A · Reuse the current cloud services with an Odoo extension.** [OCA queue_job 20.0](https://github.com/OCA/queue/blob/20.0/queue_job/__manifest__.py) is an LGPL-3 addon, not a managed sync provider. Its [documentation](https://github.com/OCA/queue/blob/20.0/queue_job/README.rst) describes PostgreSQL-backed jobs, retry patterns, channels and recovery of interrupted jobs. Job identity suppresses certain pending duplicates. It does not establish destination idempotency. The documented production runner needs worker capacity and notification support. Validate the actual host, worker restarts, retry exhaustion, job context and enqueue atomicity. The default retry count is finite. A stopped container cannot drain pending work.

**Source dependency only.** For a recurring feed, verify whether the customer can run a maintained delivery component and whether its retries survive the agreed outage. A remote service cannot recover an event that never reached it unless the source can replay it or provide a fresh extract. A replacement snapshot can repair current state but cannot reconstruct every intervening correction. Prefer existing source history or a maintained component. If neither is available, mark the affected guarantee unsupported.

**B · Estuary HTTP Ingest to PostgreSQL. Candidate for revision-aware loading.** The [HTTP connector](https://docs.estuary.dev/reference/Connectors/capture-connectors/http-ingest/) accepts outbound payloads, validates schema and can require a bearer token. Configure stable tenant-qualified event keys. Default generated identifiers do not deduplicate retries. A bad document can reject the whole request. The sender must retry server errors. The [PostgreSQL destination](https://docs.estuary.dev/reference/Connectors/materialization-connectors/PostgreSQL/) explicitly mentions Neon and TLS `verify-full`. It creates its own tables and supports delete handling when appropriate deletion metadata arrives. Limit it to an isolated landing area. The connector cannot infer missing Odoo changes or safe business ordering.

[Developer pricing](https://docs.estuary.dev/getting-started/pricing/) lists two connector instances and 10 GB per month without a card. One capture and one destination use both slots. For unchanged data, 1 GB of uncompressed JSON captured and delivered once counts as roughly 2 GB before transformations or replay. Confirm whether an HTTP history upload qualifies for the documented initial backfill exemption. Team invitations and service accounts require a card. Exceeding limits starts a trial according to the pricing documentation. [The FAQ](https://estuary.dev/faq/) also describes a warning and pause option. Verify exact over-limit behavior before adoption.

A dedicated pair per customer exceeds the free connector limit at customer two. The [HTTP endpoint configuration](https://docs.estuary.dev/reference/Connectors/capture-connectors/http-ingest/) documents a capture-level bearer token and multiple URL paths. These do not demonstrate independently authenticated tenant bindings in one capture. Do not distribute one shared token across unrelated customers. Block a shared route until the provider can demonstrate this boundary. Verify [retention](https://docs.estuary.dev/concepts/storage-mappings/) and processor approval too.

[Estuary's maximize strategy](https://docs.estuary.dev/reference/reduction-strategies/minimize-and-maximize/) can select the largest source revision per business key when the feed actually supplies a reliable revision. Equal keys can merge. A latest-state reduction alone cannot prove gap repair or preserve all corrections. Require separate evidence of history, deletion handling and replay. A generated arrival timestamp is insufficient.

**C · Fivetran Webhooks to PostgreSQL. Candidate for separate customer connections.** [Webhook capture](https://fivetran.com/docs/connectors/events/webhooks) only receives submitted events. [Authentication options](https://fivetran.com/docs/connectors/events/webhooks/setup-guide) include a shared token or signature. A [PostgreSQL destination](https://fivetran.com/docs/destinations/postgresql) exists. Prove Neon compatibility, initial history submission, replay, resulting table semantics, deletion handling, tenant isolation and cadence. The [Free plan](https://fivetran.com/docs/core-concepts/usage-based-pricing/billing-and-plans) lists 500,000 monthly active connector rows. This unit differs from business records and HTTP requests. Confirm actual metering, account eligibility and over-limit behavior.

Evaluate a distinct authenticated connection and fixed destination schema or table per customer. The [event connector](https://fivetran.com/docs/connectors/events/webhooks) accepts JSON arrays and assigns a received event a random identifier. Duplicate submissions can therefore acquire different receipt IDs. Require proof of provider-managed business-key deduplication, source revision handling, gap repair and effective access isolation. A schema name alone does not enforce permissions.

**D · Fivetran's native Odoo connector. Excluded for the common path.** Its [setup guide](https://fivetran.com/docs/connectors/applications/odoo/setup-guide) marks it Lite Private Preview and requires a reachable Odoo hostname, API key, administrator permissions and a Custom plan. Hybrid Deployment requires a higher Fivetran tier. This does not fit the private outbound-only Community baseline.

### Comparison and selection rule

| Route | Source outage | Managed destination loading | Free-tier risk | Disposition |
|---|---|---|---|---|
| A · OCA queue_job | Source buffering candidate, host proof open | None | Worker uptime and resource use | Optional source component |
| B · Estuary HTTP to PostgreSQL | Needs source replay | Configurable keys and latest revision | Two slots, shared authentication unproven | Blocked for direct multi-tenant use pending S2 |
| C · Fivetran Webhooks | Needs source replay | Separate connections possible, S7–S8 unresolved | Active rows and plan eligibility | Check per-customer separation first |
| D · Native Fivetran Odoo | Service pulls from Odoo | Documented connector | Preview, plan and connectivity conflict | Excluded |

**Earlier comparison.** These routes each address part of a recurring feed. The comparison does not establish a requirement to deploy one. See the [purchase example](our_design/engineering_principles.md#why-the-purchasing-controls-are-complementary) for the local controls that remain necessary in every case.

**Research trail · 24 December 2026.** [OCA's GitHub activity](https://github.com/OCA/queue/pulls) included 20.0 runner work. A [19.0 context report](https://github.com/OCA/queue/issues/922) motivates checking user context without implying a 20.0 defect. In [Estuary's YouTube demonstration](https://www.youtube.com/watch?v=ej2bK1uHiPM&t=32s), the 00:32–01:34 segment shows webhook setup and receipt using Square and Databricks. [Neon's announcement on X](https://x.com/neondatabase/status/2110758792954581464) describes live SQL queries. These demonstrate parts of the flow only. This is a documentation and source review. No accounts were created, services activated, customer data transferred or runtime tests run.

</details>

## ADR-005 · Business extensions and purchase authority

**Accepted boundary · Q21, Q23, Q24.** Install each business extension as an Odoo addon in the customer’s Odoo runtime. The UI of a small AI feature or future widget can live there. Model calls, agent execution and provider credentials stay in the independent AI layer. One ERP transaction can enforce local rules across modules. Addons share deployment, resource and migration risk, so a new dependency must work with the installed Odoo version and other modules.

**Proposed matching rule.** Route by role. Keep the original employee requests and the AI suggestion visible with their provenance. Link them to the same demand only when they reference the same underlying requirement, such as one sale line and its downstream movement. Different originating needs keep their own allocations even if one supplier order fulfills both. A department, product, warehouse, route or recurring replenishment rule alone cannot identify an occurrence. If references are missing, let the reviewer mark the requests as related or independent. An AI summary is optional and cannot make that decision.

At confirmation, check the current actor, approval terms and remaining quantity under a common concurrency control for that need. Count each existing commitment once, including changes to existing PO lines. Recheck after a conflict. For an unchanged need of 40 with 15 already ordered, at most 25 remain to order. Receipt of those 15 must not subtract them a second time. Two independent needs of 40 still total 80. The [Odoo evidence](our_design/engineering_principles.md#why-the-purchasing-controls-are-complementary) shows why request IDs and role checks alone cannot prove this.

**Cost.** The reviewer resolves genuine ambiguity. Explicit allocation adds work where native references are absent. This avoids a separate matching service and keeps authorization in Odoo.

## ADR-006 · Platform access and subscriptions

**Accepted boundary · Q22, Q25.** Keep the drawing's Billing / metering capability for subscriptions to platform features. Odoo authenticates the employee and enforces company, record, field and action rights. Kinde authenticates the calling service and provides the platform entitlement decision. A paid subscription grants no ERP rights. A manager role grants no subscription. FastAPI verifies the calling installation, tenant binding and feature access before AI processing. Keep employee roles in Odoo.

**Free-tier proposal.** Use a distinct general Kinde M2M application per installation if the account supports the required count. Bind its verified client identity to one installation, tenant and billing customer in trusted platform configuration. Check issuer, audience, expiry and authorized client before accepting the DTO. Resolve current feature entitlement separately through Kinde. Reject mismatched claims and unknown bindings. Never share a machine credential across customers. Keep management credentials in the platform. Require rotation and verify [M2M token claims](https://docs.kinde.com/machine-to-machine-applications/about-m2m/token-structure-and-claims-for-m2m-applications/) and current plan limits before relying on organization scope or application counts. A general M2M token must never be treated as an organization grant by itself.

When a non-billable test is available, prefer Kinde Billing with a non-production Stripe test account. Verify checkout, cancellation and a disabled feature using two customers. Treat duplicate or late notifications as a reason to check current entitlement. Do not grant access from a checkout redirect. If current authority cannot be established, refuse the gated feature and keep native ERP usable. Record one usage effect for a retried billable operation. No live charges or billing account changes are approved. This uses the existing billing area. The available Kinde permissions and test environment still require proof.

**Project II · identity proof.** Feature access checks are required even if checkout is omitted. A service credential identifies a calling installation. It does not establish an employee's rights or prove current entitlement. Test a revoked entitlement and an invalid installation separately. With protected Cloud Run invocation, verify the [Google invocation credential](https://docs.cloud.google.com/run/docs/authenticating/service-to-service) independently of the application token. The provider documents a separate header for invocation when the application uses its own authorization. Do not assume that a Kinde token satisfies Google IAM. Test the actual request path from the host. If the account, secure ingress or cost conditions are unavailable, mark the live proof blocked. A stub is a contract test only.

## ADR-007 · Shared AI data and model boundary

**Accepted · Q26–Q29.** The customer controls the operational schema. The addon reads through the ORM under current permissions. The platform owns its distinct DTO contract and shared Neon AI schema. Map approved retained data into that schema. Request-only processing stays request-only. The central backend never needs credentials to the customer's operational database. Apply the prior Q18 exception only with matching semantics and explicit approval.

**Accepted isolation control.** FastAPI resolves the tenant from the verified installation. Reject missing or conflicting context. Bind that scope to each database transaction, including retries and workers. Enable PostgreSQL RLS on tenant tables with explicit read and write policies (`USING` and `WITH CHECK` as applicable). Use a restricted runtime role without ownership or RLS bypass. Test connection reuse. A DTO tenant field cannot grant authority. Preserve company and audience restrictions inside each tenant. A Q18 exception requires an explicitly authorized dataset, never unrestricted access to another tenant.

Scope lookups, uniqueness, vector retrieval, caches, job references, objects and logs to the same authority. RLS covers database rows only. Choose indexes such as tenant-prefixed keys from measured queries. Sharing pools resources and complicates selective recovery.

ML, agents and RAG remain in scope. The excluded recommender was the independent Sales and CRM ranking model. Stock replenishment, supplier evaluation and retention advice remain distinct. AI may return structured suggestions. Only Odoo can turn an authorized intent into an ERP change. Q28 did not grant the agent an independent write path. Processing in Neon does not authorize every model provider to receive the same data.

**Project II · C09, C15 and C16.** Data owns the [feature specification](prd.md#parity) with ML and Integration. Filter and normalize authorized invoices locally where practical. The model pipeline owns fitted transforms. Record one computation owner per feature and reject version or semantic mismatches. Verify the same fixture in both contexts before using a model in Odoo. No platform database account grants access to Odoo.

The core agent investigates inactivity. Optional stock and purchase-status questions require only permitted reads. Stockout investigation additionally requires a usable prediction and reliable operational context. Purchasing advice remains a production option subject to ADR-005. A predicted shortage never authorizes a purchase.

## ADR-008 · Cloud Run execution and optional triggers

**Accepted · Q30 clarified.** Cloud Run hosts FastAPI, ML inference, agents, RAG and AI business services. Heavy AI work can execute there. A trigger starts work and does not determine where the work runs. No additional AI host, queue or synchronization service is selected.

| Work | Execution | Failure boundary |
|---|---|---|
| Interactive AI | Cloud Run service handles the authorized request and returns a structured result. | Bound waiting. A timeout can leave an ambiguous outcome. Retry with the same operation identity. |
| Longer AI work | A finite [Cloud Run Job](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run) is an option if request execution is unsuitable. Reuse the AI code. | Before returning an accepted receipt, persist the operation and recoverable inputs or references. Recover a failed launch and make completion idempotent. Let the addon fetch the result over outbound HTTPS after renewed authorization. |
| Scheduled work | Odoo cron owns ERP actions and approved exports. An external [scheduler](https://docs.cloud.google.com/run/docs/execute/jobs-on-schedule) can start platform work if required. | A repeated trigger must not duplicate effects. No dependency on an idle HTTP instance after responding. |

**Trade-off.** Reusing Cloud Run simplifies releases. Long executions still consume quota and can compete for database connections. Bound concurrency per tenant and expose deferred or rejected work. Add managed delivery only if a measured backlog or delivery requirement cannot be met with the chosen execution mode and recoverable state. Prove cost controls before enabling billable resources.

## ADR-009 · Tenant recovery and practical evidence

**Accepted · Q31–Q34 clarified.** The platform recovers its own data. Use [Neon managed recovery](https://neon.com/docs/postgres/backup-restore/branch-restore) within the available history and rebuild reproducible data when authorized. No additional backup provider is selected.

| Data | Recovery owner and method | Limit |
|---|---|---|
| Operational PostgreSQL and Odoo filestore | Customer or its host restores both. Coordinate a fresh export after a source rollback. | Platform backups cannot restore the ERP. Old jobs must not overwrite the new baseline. |
| Approved Neon projections and embeddings | Platform restores or rebuilds from customer-authorized DTOs exported by the addon. Track source revision and embedding model. | Missing history, changed permissions or unavailable model versions may prevent reproduction. Mark gaps explicitly. |
| Agent state, unique AI metadata, audit and metering records | Platform needs a retention policy and a tested recovery path for everything that cannot be derived. Reconcile subscriptions with their authority. | Re-exporting Odoo records cannot recreate this state. Recovery window, tolerable loss and restoration time remain open. |

**Proposed selective restore.** Recover into an isolated copy with outbound effects disabled. Reconcile only the affected tenant, current permissions, file references, billing and pending work. Preserve other tenants’ later changes. Database recovery does not recover object bytes. Never rewind the shared live branch for a single tenant. Limit irreplaceable state to what can be protected under the agreed policy.

### Validation in both environments

**Project II.** On at least one compatible installation, execute [AC-HOST-01 through AC-HOST-09](prd.md#hosting) and the applicable [inherited checks](prd.md#protocol). Record edition, build, add-on, actual host and role fixtures, including restricted access, retry after a lost response and native work during an AI outage. Prove the two core workflows with permitted invoice evidence. Test tenant isolation with two distinct tenant fixtures, not just two companies of one tenant. Test platform recovery independently. Other hosting types remain unverified.

**First production release.** Use the same add-on and evidence protocol on compatible managed cloud and on-premise Odoo. Verify all eight native workflows and their access boundaries on both. No public ERP endpoint or operational database credential goes to the AI platform. Retain the [earlier validation text](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/ADR.md?plain=1#L281-L285) for comparison.

The [failure review](our_design/engineering_principles.md#dependencies-after-q21q34) identifies the additional evidence needed for isolation, contention and recovery. These are design criteria. No live host, charge, service activation or runtime result is recorded.

## Operational capabilities under review

The Project II minimum below uses existing components. Production policies and exact limits still need measurement. No additional service, provider or queue is selected.

| Project II proof | Required result |
|---|---|
| [Service observability](prd.md#v3-nfr-02) | Trace a request through completion or timeout with a correlation ID, status, duration and safe error code. Separate this from model drift and outcome accuracy. |
| [Resource isolation](prd.md#v3-nfr-03) | Bound tenant work, waits and connections. A burst from one test tenant must not starve the other. Record limits and observed behavior. RLS controls data visibility only. |
| [Durable work](prd.md#v3-nfr-05) | Prefer bounded synchronous tasks. Refuse work that cannot finish or resume safely. If asynchronous acceptance is enabled, persist authorized state before acknowledgement, resume safely after interruption and recheck permission on outbound result retrieval. |
| [Recovery](prd.md#v3-nfr-04) | Restore or rebuild a disposable tenant in isolation. Check another tenant remains unchanged and previous permissions are not restored over newer revocations. Identify any state that cannot be reconstructed. |

**Project II · C14.** Keep Odoo business-record permissions unchanged. Store minimal significant AI events separately in the approved platform store under tenant scope. Permit the application writer to append events, without routine update or deletion. Restrict reading and retention cleanup to authorized roles. Keep an opaque event reference independent of business-record deletion. Do not store invoice bodies, prompts or direct personal identifiers for this purpose.

Record intent before a sensitive AI-assisted change. If this fails, decline that change and leave unrelated Odoo work available. Log denial independently of a rolled-back business transaction. Confirm the actual ERP effect after commit. A missing confirmation remains unresolved until checked against Odoo using the operation reference. Never repeat a write blindly. Correct by a new event. This control protects review history against routine changes. It does not restore deleted records or demonstrate resistance to a privileged administrator. Production audit strength and retention still require separate proof.

**Remaining production questions**

| Capability | Status | Decision still open | Failure to address |
|---|---|---|---|
| Observability | Under review | Decide how to trace an operation from the addon through FastAPI and any job, which metrics to collect and when to alert. Keep sensitive payloads out of logs. | A manager gets no result and the team cannot tell whether the request failed, timed out or completed. |
| Resource isolation | Under review | Choose per-tenant concurrency, database connection and usage limits. Decide how to handle excess work. RLS already covers row access. | One tenant’s indexing run consumes shared capacity and delays another tenant’s interactive requests. |
| Durable job management | Under review | Define how to record acceptance, resume interrupted work, handle exhausted retries and retrieve results. Decide whether the existing execution path needs a queue. | A job stops after acceptance or after committing its result. The user loses the operation or incurs a duplicate effect on retry. |
| Recovery policy | Under review | Set retention, tolerable data loss and recovery time for non-reproducible platform state, including agent checkpoints, unique metadata and usage records. ERP recovery stays with the customer. | A fresh DTO export rebuilds projections but cannot recreate an interrupted agent session or its usage history. |

## Cross-cutting owner decisions

| Decision | Trade-off and outstanding boundary |
|---|---|
| Preserve all eight operational domains for the first production release. Use [PRD §8](prd.md#workflows) and [Modules V3](modules.md#coverage) for Project II. | Verify complete core decisions before activating optional work. Production workflow depth and exceptions require their own evidence. |
| Use free tiers with no personal charge exposure. Expect intermittent use by roughly 10–20 people. | Quotas and cold starts may interrupt availability. The estimate sets no concurrency target. Funding or a verified non-billable arrangement is required before activating billable dependencies. |
| Recover one tenant’s platform data without rolling back another. | A selective restore must reconcile permissions, jobs, files and external effects within available history. |
| Let customers configure role-based permissions, approval policies and separation of duties within mandatory safeguards. | Flexibility increases the number of policy combinations. Exact protected operations and mandatory independent approvals remain open. |
| Require idempotency, concurrency control, revalidation and transactional integrity. | Repeated delivery of one command and separate commands for one need require different controls. Conflict handling can delay execution or require another review. |

This review changes design and scope records only. It deploys no services and reports no runtime checks as passed.
