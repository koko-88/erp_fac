# ERP AI Layer • Product Requirements Document V3

**Project II requirements · 27 December 2026**

The Team Lead owns product decisions. The designated architect owns architecture decisions. This revision reconciles [V2 at 081d04e](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/prd.md) and Project Baseline v1.0, as revised by the Team Lead. No implementation or release approval is asserted.

## 0. How to use this document

**Project II baseline.** Once merged into `main`, this PRD and [Modules V3](modules.md) are the team's working references for product scope, acceptance and workflows. Use the versions on `main` for new work. The [architecture decisions](ADR.md) and [technology choices](tech_stack.md) govern implementation. The [engineering review](our_design/engineering_principles.md) and [production scenarios](our_design/real%20production%20scenarios.md) provide supporting evidence and production cases.

Use §2 to decide what to build, §§3–7 to implement it and §9 to verify it. The [migration register](docs/v3/traceability.md) maps earlier requirements to V3. V2, Project Baseline v1.0 and the material in `all_done/` remain historical references for Project II. To inspect or recover a previous file, open the [complete pre-V3 snapshot](https://github.com/koko-88/erp_fac/tree/081d04e337377b4a97db66756cf5844d710e5e74) and select the original path. Keep the separate production obligations in §2.2.

| Dimension | Interpretation |
|---|---|
| Scope | Core = required for Project II. Conditional = only after its gate. Future = no delivery commitment. Excluded = outside the release. Native = existing ERP behavior, verified only where used. |
| Decision | The Team Lead selected the product scope. C14 specifies the graduation audit boundary only. Test designs, computation details and performance thresholds are reviewable engineering choices. |
| Implementation | No execution evidence attached. Every check starts **Not run**. Later use Pass, Fail, Blocked or Not applicable with reason and evidence. A conditional task omitted before activation is Skipped, never Passed. |
| Authority | PRD owns behavior, scope and acceptance. Modules owns workflow details. ADR owns architecture decisions. Tech Stack owns technology choices. Historical material explains prior options. No silent override of production controls. |

## 1. Product overview

### 1.1 Vision and business purpose

Help an employee interpret a prediction, inspect relevant business evidence and decide what to do under existing ERP permissions. Reuse model and explanation services across compatible adapters. Implement **one Odoo integration** in this project. Odoo owns the operational records and transactional decisions.

### 1.2 Problem and intended value

A weak sales week may reflect missing invoices. A long interval since purchase can coexist with a confirmed but unbilled order. Reviewing disconnected reports can lead to a misplaced stock review or a duplicate call. The proposed contribution is a verifiable decision workflow. Native scoring and configurable agents already exist. Evidence of an isolated feature does not establish end-to-end coverage or prove commercial superiority.

### 1.3 Target organizations and stakeholders

Start with product wholesalers and distributors with recurring purchases and reliable identities. Identified online retail is a secondary fit. Anonymous lines can support product forecasts. Seasonal or infrequent buying may make the 90-day signal inappropriate for outreach. No partner or market validation is assumed.

| Person or group | Decision and need |
|---|---|
| Planner, account owner | Review weekly units or an account alert with the relevant cutoff, explanation and later activity. |
| Authorized employee, policy reader | Verify an answer against a permitted record or a current passage even without a prediction. |
| Approver, conditional inventory planner or buyer | Review the proposal, evidence and permissions. Reject ambiguous or duplicate action. |
| Organization and Odoo administrator | Determine purposes, document visibility and retention. Manage employee rights in Odoo. |
| Integration, Data, ML and GenAI teams | Operate, evaluate and recover the service without inheriting blanket record access. |
| Customers and suppliers | Receive appropriate contact or an authorized order change. Suppliers are affected only if that workflow is enabled. |

<a name="scope"></a>
## 2. Scope and release boundaries

### 2.1 Project II

Nine contributors, approximately three months. Initial use is **10–20 intermittent users**, with no implied simultaneous-user target or SLA. Demonstrate the same outbound adapter design on **at least one** compatible Odoo installation. A second environment is useful evidence, never a graduation gate. A platform name alone is insufficient.

### 2.2 Production vision

Retain the earlier eight-domain production objective and broader hosting validation as a separate milestone. Production needs evidence for every claimed domain and hosting type. The team does not assert that a single demonstration satisfies it.

### 2.3 Delivery order

| Priority | Included | Exit |
|---|---|---|
| 1 · Core | Native Odoo integration and overview, shared data foundation, two predictive services, XAI, essential MLOps, alerts and rules, Copilot, shared RAG, inactivity investigation, governance and minimum reliability. | Evidence for §§3, 7 and 9, including Finance read access. |
| 2 · Conditional | Stock and supply queries, stockout probability, its investigation agent and the separate logic-guided experiment. | Individual gates in §§4–5. No replacement model if omitted. |
| 3 · Future | Customer-specific development, private processing, broader domain coverage and other ERP adapters. | See §11. No Project II acceptance dependency. |

### 2.4 Exclusions

No ERP replacement, general autonomous transaction engine, direct access to a customer database from the platform, customer-record training, cross-customer pooling, unrestricted natural-language SQL, separate feature store, enterprise MLOps suite, mandatory second UI or compulsory live billing. Standalone customer or product ranking stays excluded. Ordering a review queue by risk is a narrower function.

### 2.5 Coverage matrix

| Domain | Project II boundary | Evidence required |
|---|---|---|
| Sales | Core workflow | Forecast, quote/order context, employee review |
| CRM | Core workflow | Account risk, investigation and permitted activity review |
| Finance | **Core read dependency** | Posted customer invoice inputs for both models, no dedicated finance AI |
| Inventory | Conditional | Selected read or ML-03 with its own gate |
| Procurement | Conditional context | Confirmed commitments if enabled, no compulsory recommendation |
| Warehouse | Conditional data dependency | Product/location scope and historical availability if used |
| HR | Future workflow | A sample policy alone does not establish HR integration |
| Logistics | Future workflow | A scheduled receipt alone does not establish delivery integration |

<a name="core"></a>
## 3. Core functional requirements

Each row has an acceptance row with the same suffix in §9. Record the version as well as the ID when referencing a test. AC-GOV-02, for example, had a different meaning in V2. The lead is a workstream, not a permission grant.

### 3.1 ERP integration and native interface
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-int-01"></a>V3-INT-01 | Integration | Connect one compatible Odoo Community 20.0 installation to the independent AI service using a Python add-on and outbound HTTPS. |
| <a name="v3-int-02"></a>V3-INT-02 | Integration | Exchange versioned requests and structured results scoped to one verified installation, employee context and permitted company. |
| <a name="v3-int-03"></a>V3-INT-03 | Integration | Expose a small native Odoo overview, product forecast view, account risk panel and one Copilot entry point. |

In request-only mode, generate the overview from permitted current inputs on demand. Do not assume a persistent central alert list. If a review is saved as an Odoo activity, check its local permissions, expiry and duplicate key separately.

### 3.2 Data foundation
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-dat-01"></a>V3-DAT-01 | Data | Qualify data sources before training and record provenance and permitted use. |
| <a name="v3-dat-02"></a>V3-DAT-02 | Data | Map permitted Odoo and offline inputs to versioned event definitions with source identity, units, event time and availability time. |
| <a name="v3-dat-03"></a>V3-DAT-03 | Data | Distinguish valid zero activity from unavailable, incomplete, stale or restricted inputs. |
| <a name="v3-dat-04"></a>V3-DAT-04 | Data | Produce point-in-time feature tables and a reusable contract per feature, with the same semantics at inference. |

### 3.3 Machine learning and extension contract
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-ml-01"></a>V3-ML-01 | ML | Forecast next-week gross billed units for an eligible product in one company and base unit. |
| <a name="v3-ml-02"></a>V3-ML-02 | ML | Estimate the probability of no qualifying purchase over the next 90 days for an eligible existing customer. |
| <a name="v3-ml-04"></a>V3-ML-04 | ML | Allow new model implementations behind one versioned prediction interface without modifying Odoo core. |

ML-03 is reserved for the conditional stockout task. ML-04 describes software extensibility, not a fourth predictive model.

### 3.4 Explainable AI
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-xai-01"></a>V3-XAI-01 | ML | Show model-level input importance and record-level evidence appropriate to the estimator. |

### 3.5 Essential MLOps
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-ops-01"></a>V3-OPS-01 | ML | Track data, features, experiments, metrics, code and model releases with controlled promotion and rollback. |
| <a name="v3-ops-02"></a>V3-OPS-02 | ML | Measure input quality and drift separately from performance on mature outcomes, respecting retention settings. |
| <a name="v3-ops-03"></a>V3-OPS-03 | Integration | Support a minimum authorized outcome exchange without making central history mandatory. |

### 3.6 Intelligent decision support
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-dec-01"></a>V3-DEC-01 | Integration | Prioritize reviewable alerts using risk, freshness and explicit business rules. |
| <a name="v3-dec-02"></a>V3-DEC-02 | Integration | Offer a traceable recommendation for human review while preserving the original score. |

### 3.7 Shared Copilot
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-cop-01"></a>V3-COP-01 | GenAI | Route natural-language requests to approved ERP reads, model outputs, document retrieval or investigation. |

### 3.8 Shared retrieval-augmented generation
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-rag-01"></a>V3-RAG-01 | GenAI | Index only authorized documents in a shared retrieval service with source, version and audience metadata. |
| <a name="v3-rag-02"></a>V3-RAG-02 | GenAI | Ground answers in current authorized passages and expose supporting references. |

### 3.9 Customer Inactivity Investigation Agent
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-agt-01"></a>V3-AGT-01 | GenAI | Investigate inactivity using the estimate, its explanation, permitted later events, quotes, CRM activities and applicable policy. |
| <a name="v3-agt-02"></a>V3-AGT-02 | GenAI | Restrict investigations to bounded tools and Odoo-initiated context refresh. |

### 3.10 Authorization, privacy and human oversight
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-gov-01"></a>V3-GOV-01 | Integration | Separate Odoo user rights from service authentication, tenant binding and feature entitlement. |
| <a name="v3-gov-02"></a>V3-GOV-02 | Integration | Restrict every approved retained item and retrieval by tenant, company and audience. |
| <a name="v3-gov-03"></a>V3-GOV-03 | Data | Minimize request fields and separate permissions for storage, indexing, monitoring and external generation. |
| <a name="v3-gov-04"></a>V3-GOV-04 | Integration | Require human authority and revalidation for any sensitive effect mediated by the AI workflow. |
| <a name="v3-gov-05"></a>V3-GOV-05 | Integration | Provide a protected activity history for significant AI requests and decisions under the Project II assurance boundary in §7. |
| <a name="v3-gov-06"></a>V3-GOV-06 | GenAI | Keep sensitive data and provider credentials out of prompts, clients and tool outputs except for explicitly permitted context. |

<a name="conditional"></a>
## 4. Conditional requirements

Assess feasibility early. Activate work only when the specific inputs and permissions exist and the core milestones are protected. Record a lead, decision, evidence and remaining time. An approved stock query does not activate ML-03. AGT-03 requires operational ML-03. RD-01 requires the data gate and duration labels, not an operational agent. Omit a blocked branch without lowering security requirements.

### 4.1 Stockout risk
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-ml-03"></a>V3-ML-03 | ML | Estimate next-day stockout probability for one product and location during a defined trading window. |

**Gate.** Require real hourly availability, aligned store/product or location mapping, known business hours, enough positive and negative observations for time-based evaluation, and equivalent operational inputs. Public-only evidence can support an offline report. It does not establish a working Odoo prediction.

### 4.2 Inventory and procurement assistance
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-sup-01"></a>V3-SUP-01 | Integration | Answer a permitted stock or purchase-status question through existing shared tools where enabled. |

**Gate.** Require a named authorized read and a reproducible fixture. A read-only question can proceed without ML-03. Native forecasted stock is contextual evidence based on scheduled movements. No dedicated procurement agent, supplier ranking or purchase automation.

### 4.3 Stockout investigation
| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-agt-03"></a>V3-AGT-03 | GenAI | Investigate a stockout warning against current commitments, receipts and available evidence. |

**Gate.** Require an operationally usable ML-03 estimate plus authorized, fresh stock and supply context at a comparable time resolution. A daily probability does not specify the hour of a shortage. Without an independently evidenced time interval, show the timing uncertainty. Never infer that a particular receipt resolves it.

## 5. Conditional R&D • Logic-Guided Neural Stockout Risk Prediction

| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-rd-01"></a>V3-RD-01 | ML | Test whether a training-time logical constraint improves consistency of nested stockout probability estimates. |

**Question.** Can a training penalty reduce inconsistent duration estimates while preserving useful probabilities? This is the selected research direction. The historical anomaly experiment is superseded for Project II. No research result is claimed. The symbolic input is the explicit implication Y8 ⇒ Y4 ⇒ Y1. This is a constraint on the model during learning. The separate review rules used after prediction remain business policy.

**Gate.** Require the ML-03 data gate for the experiment, including compatible evidence for the intended mapping, plus credible duration labels, nonempty class support at each threshold and remaining time. Operational deployment is not required to run a labeled offline comparison. Without suitable duration labels stop RD-01. A binary stockout model may still proceed. No replacement research topic.

**Labels.** For one product and location, count unavailable hours H in the next complete trading window. Define Yk = 1 if H ≥ k for k = 1, 4, 8. Count total hours, including nonconsecutive periods. Use the same window for all three. For the shortlisted public source check the published 06:00–22:00 count against hourly status and verify local time conventions. Do not treat unknown hours as availability.

**Smallest informative comparison**

| Run | Role | Design |
|---|---|---|
| A | Cheap reference | Estimate historical event frequencies on the training period only. |
| B | Conventional ML benchmark | Use one conventional estimator family, for example logistic regression, per threshold. Reuse ML-03’s benchmark. |
| C | Neural control | Small shared network with three sigmoid outputs. Use the same features and summed binary cross-entropy across outputs. |
| D | Research treatment | Same architecture, initialization policy and splits. Add λ × mean[max(0,p4 − p1) + max(0,p8 − p4)] to the batch loss. λ is positive and chosen on validation only. |

The decisive contrast is D versus C. Match data, seeds, training budget, preprocessing and stopping rules. Verify on a fixture that λ = 0 reproduces the unconstrained loss. Also score a deterministic control using C’s existing outputs. Keep p1, cap p4 at p1 and cap p8 at the corrected p4. This costs no extra training and preserves the main binary prediction. Compare its scores as well as its guaranteed ordering. It may depress longer-duration risks. If it performs as well as D, prefer the simpler method for operational use. No additional neural architectures are required. An inference-only rule is not the proposed R&D.

**Report.** Check H = 0, 1, 4 and 8 against 000, 100, 110 and 111. Confirm a positive penalty for (0.70, 0.85, 0.40) and zero for (0.80, 0.50, 0.20). On the same chronological holdout report each threshold’s prevalence, precision, recall, F1, average precision (AP), Brier score, sample count and inference time. Name the PR summary method explicitly. Count rows where p4 > p1 or p8 > p4 divided by complete rows. Report paired differences and variability over matched seeds where feasible. If the control already has zero violations, record that limit. A penalty does not guarantee ordering. Set acceptable predictive deterioration before seeing test results. Without an agreed margin, report differences without claiming preservation.

**Operational comparator.** Compare Odoo only if historical as-of commitments, location, cutoff and horizon can be reconstructed. Predefine a binary shortage rule and compare common classification outcomes. Never compare an inventory quantity directly with a probability or award the ML model a win by default.

<a name="contracts"></a>
## 6. AI contracts, data boundaries and business rules

### 6.1 Prediction targets

**Candidate evidence.** D01 (UCI Online Retail II) is a starting candidate for both core tasks. D04 (FreshRetailNet-50K) is a candidate for stockout work. Neither source is selected. Document any public invoice proxy for posted status or trading-hour proxy for availability. If the event cannot be matched, isolate the analysis and withhold an operational claim. Do not pool unrelated identities. Treat synthetic ERP records as integration fixtures.

**Sales.** Use eligible positive merchandise quantities from posted customer invoices in a single company’s base product unit. Verify the proposed Odoo mapping on `account.move` with `state = posted` and `move_type = out_invoice`. Use eligible invoice lines on `account.move.line` with `display_type = product`, a known product and a positive quantity. Validate `product_uom_id` and convert to the same base unit within each product. Identify the product variant consistently. A display type alone cannot distinguish merchandise from every service or adjustment. Filter postage, samples, services, adjustments and cancellations. Credit notes are excluded rather than subtracted. Validate the catalog and unit conversion on the target build.

For example, 3 units plus 2 units billed in the same week, a draft for 4 and a credit for 1 yield **5 gross billed units**. This is neither net sales nor unmet demand. Odoo may invoice ordered or delivered quantities. Fix the business calendar, posting availability and correction rules before comparing weeks. A missing batch is not a zero. The forecast concerns the next complete business week after the cutoff.

**Time and access.** Assign billing to the company-local invoice date. Separately preserve the time at which a posted version became observable. A backdated invoice belongs to an earlier billing period but may not enter features before it was available. A current posted flag, creation date or most recent edit by itself does not reconstruct prior states. Use trustworthy versions or dated snapshots for replay. Flag an unresolvable history and record any proxy used in a separate offline study. Agree a close and revision rule for labels. Missing rows under record rules do not prove complete coverage. Require a verified full permitted scope or an explicitly approved aggregate that covers the target.

**Inactivity.** At cutoff t, identify existing accounts with an eligible prior purchase and reliable identity. Use a distinct qualifying posted customer invoice under the same merchandise policy as the proposed purchase event. Use 90 consecutive calendar dates in company local time after the cutoff date t, through day t + 90 inclusive. Include weekends. No such event with complete follow-up gives label 1. A qualifying purchase on day 90 gives 0. Day 91 is outside. Exclude censored windows from outcome evaluation. Require sufficient observed history and stable account identity for scoring. Withhold a result if the permitted data cannot support an account-wide conclusion. A new unbilled order is later operational evidence, not a change of invoice label. Start with recency, distinct invoice frequency and change in frequency when comparable prior windows exist. Check purchase cadence, seasonality and parent/contact consolidation before assigning thresholds. Inactivity is not permanent churn.

For a 90-day label, require full follow-up and the agreed close before admitting the row to the main evaluation. Test days 90 and 91 separately. If a qualifying invoice first occurs on day 91 and the full first 90 days are observed, the inactivity label is 1.

**Stockout.** ML-03 estimates the probability of at least one unavailable hour in the following trading day for a product and location. Use only information available at the cutoff. Do not infer zero stock from absent invoices or reconstruct hourly availability from today’s stock alone.

<a name="parity"></a>
### 6.2 C15 • Single feature specification, two execution contexts

| Accountable team | Before implementation | Artifact or verification |
|---|---|---|
| ML | Name the prediction unit, cutoff, observation window, required features, target, missing-input behavior and preprocessing fitted only on training data. | Versioned model input/output specification and eligible cohorts. |
| Data | Define each event, key, unit, time zone, source availability, exclusions, transformation, missingness and correction policy. | One versioned feature definition and reference fixture per field. Preserve source lineage without joining unrelated public IDs. |
| Integration and architecture | Confirm ORM fields and rights, compute minimized local aggregates where practical and assign one owner to each transformation. | Versioned DTO, permitted return fields and an Odoo fixture. Replay the same observations and compare outputs. |

| Example field | Calculation and placement | Expected check |
|---|---|---|
| Weekly billed units | Filter and normalize eligible invoice quantities locally when practical. Aggregate once. | Two packs of six produce 12 base units. An unknown pack size blocks the affected result. |
| Days since last purchase | Locally subtract last eligible invoice date from cutoff date. | Invoice 1 March, order 25 March, cutoff 31 March gives 30 days. Later orders may change a recommendation only. |
| Purchase frequency | Count distinct eligible invoice IDs per account in a specified historical interval. | Two lines on a single invoice represent one purchase event. Null customer ID is not a new account. |
| Scaling and encoding | Apply the fitted transform once in the model pipeline on the platform. | Compare exact categorical/count values and agreed numerical tolerances. Prevent double scaling. |

Use versioned feature tables and small batch or on-demand preparation. Preserve when a datum first became available. A late posting or later correction must not leak into an earlier replay. Model artifacts declare the feature version they accept. If an input cannot be prepared within permissions, withhold the affected result. No new synchronization engine or enterprise feature store.

### 6.3 C08 • Context and response contract

1. The Odoo add-on resolves the effective user, tenant binding, company, permitted records, field allowlist and requested operation. Only Odoo initiates exchanges across the ERP-to-platform boundary.
2. Include contract version, request ID, source time, business scope and permitted inputs. The platform verifies the caller and entitlement. Never derive authority from a client-supplied tenant field.
3. Return a typed result, such as forecast with period and units, probability with horizon or a referenced answer. Attach source time, versions, evidence, limitations and review options as applicable. Confirm the current audience before display.
4. On missing evidence return a bounded request for an allowlisted context type. After renewed authorization the add-on may initiate at most one additional request for the pilot. Bind it to the same operation, scope and original cutoff. Use a fresh request ID for the additional step and the same operation identity for retries. No inbound callback, unrestricted query or LLM database access. If unresolved, stop for human review. Distinguish no matching activity from unavailable evidence without disclosing hidden record existence.
5. Keep transaction execution inside Odoo. Record the suggestion, human decision and actual outcome separately. Revalidate permission, freshness, approval scope and remaining need at execution. Suppress duplicate effects under retries and concurrent review. AI failure must not block unrelated native work.

<a name="lifecycle"></a>
### 6.4 C03/C04 • Minimum data lifecycle

| Purpose | Default | Permitted data and stopping rule |
|---|---|---|
| Interactive inference | Request-only | Process allowed fields in memory. No persistent prompts, business inputs, response caches, agent history or checkpoints by default. Exclude payloads from traces. |
| Monitoring history | Off unless authorized | Random prediction ID, verified tenant and company scope, task/model/contract versions, observation time, horizon, estimate, outcome status and expiry. Store the minimum numeric outcome only if permitted. Odoo retains any authorized identity link. |
| Documents | Separate indexing approval | Store approved passages, embeddings, document ID, version, scope, audience and active status. Enforce authorization before retrieval. Block revoked material immediately and remove derivatives per policy. |
| External generation | Approved provider and purpose only | Review retention, logging and data location. Minimize context. If prohibited, do not call it. Include embedding requests and document chunks in this review. Preserve independent permitted ML or retrieval. |
| Audit | Separate operational policy | Store minimal action metadata only. Agree access, expiry and cleanup. No inferred permission for training. |
| Training | No customer training | Prioritize permitted real public sources. Keep fixtures and synthetic data separate. No automatic reuse across customers. |

Treat document content as untrusted. Recheck current permissions before generation and display, including prior versions. If authorization cannot be established, withhold the result. Do not place business payloads in provider or infrastructure logs. Verify these settings before promising request-only behavior.

Do not export raw invoices to measure model quality. Replacing subject identifiers with tokens reduces exposure but still permits linkage where the mapping exists. Treat such data and identifying aggregates as sensitive. The organization must authorize each purpose. Do not infer consent from technical access.

**Outcome path.** After the target period closes and records are complete, the add-on sends the authorized outcome linked by prediction ID. Verify installation, tenant, company, task, window, expiry and revision against the trusted prediction record. Reject mismatches and early labels. Accept the same event once. Link authorized corrections to the prior event and recompute the affected summary. Unknown or expired links remain unscored. If late data remain possible, document the finalization rule. Agree on a retention window long enough to evaluate mature outcomes or report unavailable. Use Odoo Cron only for an approved recurring feed. Apply ADR-004 to any recurring synchronization. A retry identity alone does not ensure completeness. Reconcile source revisions, omissions, corrections and deletions before relying on a stored copy.

**Demonstration.** Historical replay advances a simulated cutoff, predicts from prior data and reveals outcomes only after the horizon. Synthetic fixtures test transport and failure. Label these results offline. Request-only operation permits transient service checks and authorized aggregates, not a claim of measured live accuracy. No automatic retraining.

### 6.5 C06 • Extension boundary

Reuse model ID, version, validation, feature references, outcome contract, structured errors and explanation metadata. Each model retains task-specific units and outputs. The core proof is adding the second task to this contract. There is no self-service model upload, customer training or automatic sharing.

## 7. Non-functional requirements and decision limits

| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-nfr-01"></a>V3-NFR-01 | Integration | Protect data in transit and at rest, preserve native workflows on AI failure and prohibit broad operational database access. |
| <a name="v3-nfr-02"></a>V3-NFR-02 | Integration | Trace platform operation separately from predictive performance and GenAI quality. |
| <a name="v3-nfr-03"></a>V3-NFR-03 | Integration | Limit per-tenant work and keep the demo within approved resources. |
| <a name="v3-nfr-04"></a>V3-NFR-04 | Integration | Keep recoverable state and release responsibilities distinct across Odoo and the AI platform. |
| <a name="v3-nfr-05"></a>V3-NFR-05 | Integration | Acknowledge asynchronous work only if its state and retries can be handled safely. |
| <a name="v3-nfr-06"></a>V3-NFR-06 | Integration | Version service contracts and isolate add-on releases from model releases. |

**C14 • Protected activity history for Project II.** Preserve existing ERP permissions, including legitimate business record deletion. Keep a separate protected history of significant AI actions. It traces events and does not restore deleted records. Capture an opaque event and actor reference, verified scope, time, action, trace ID, approval and outcome. Separate request, denial, failure and final ERP effect. Link a correction as a later event. Exclude sensitive content.

Use a tenant-scoped event table in Neon. Give the normal writer append access only. Never cascade a business-record deletion into the audit history. There is no employee audit-edit screen. Keep authorized reading and retention cleanup separate. Do not rely on RLS alone for table privileges. Do not claim resistance to a privileged administrator. Record a declined action independently of a rolled-back ERP transaction. If the required audit cannot be recorded before a sensitive AI-assisted write, fail that write safely. A lost confirmation triggers reconciliation, never blind repetition. Do not change ordinary ERP access. Preserve the stronger [V2 production requirement](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/prd.md?plain=1#L186). It requires separate evidence before a production claim.

**Hosting and cost.** FastAPI and AI execution remain on Cloud Run. Customer Odoo may be managed, cloud-hosted or on-premises if compatible. Verify persistent PostgreSQL and filestore, outbound HTTPS, custom Python add-on and access to scheduled actions. Standard Odoo Online is incompatible with this path. Neon PostgreSQL with pgvector and restricted RLS policies covers authorized retained data. Keep employee rights in Odoo and service identity and feature entitlement in Kinde. Separate secret-free test configuration from production. Do not provision a billable dependency without verified protection from personal charges or confirmed authorized external funding. A budget alert alone does not enforce a cap. The former USD 20 scenario is not authorization.

**Authentication and isolation.** Document the Cloud Run ingress policy and prove the call from the host network. Service-level invocation and FastAPI verification of Kinde are separate checks. Validate issuer, audience, expiry, caller and feature status. Bind the tenant per transaction. Require constrained non-owner runtime roles without RLS bypass and scoped read and write policies. Use one test identity per installation. Kinde Billing and Stripe test mode may be exercised if available with no exposure to charges. Never rely on a checkout redirect for permission.

**Operations.** Prefer short synchronous requests. Add polling from Odoo for resumable work only when needed. Enforce tenant scope on workers, retries, caches, objects and job IDs. Derive limits from observed tests. The customer or host restores Odoo and its filestore. The platform recovers its own authorized data. Recheck revisions after a source rollback. Rebuilding embeddings cannot restore unique approvals. Set retention and recovery objectives before making commitments. No queue or backup provider is selected here.

<a name="workflows"></a>
## 8. Principal workflows

| Workflow | Decision point | Primary evidence |
|---|---|---|
| WF-SAL | Should a product receive planning attention? | Forecast, unit, input completeness, history, explanation |
| WF-CRM | Does the account need contact now? | Estimate, later activity, policy and approved review |
| WF-FIN | Can these posted lines support a prediction? | Permissions, units, account identity and time |
| WF-REVIEW | Can the reviewed action proceed? | Current permission, approval, idempotency and actual effect |
| WF-MON | Can performance be measured? | Mature authorized outcomes or labeled offline replay |
| WF-KNOW | Is the answer supported? | Record or authorized passage, status and source |
| WF-INV / WF-PUR / WF-WHS | Is a shortage worth investigating? | Time-matched commitments and location evidence if enabled |
| WF-HR / WF-LOG | Future workflow candidates only | Separate authorization and scope decision required |

[Modules V3](modules.md) defines actors, paths, dependencies and fallback behavior. Cross-domain reuse does not imply a working domain.

<a name="acceptance"></a>
## 9. Acceptance criteria and verification

### 9.1 Verification register

Each criterion has the scope of its requirement. Record preconditions, test data class, configuration, build, observation, artifact, reviewer and status. A document check never passes a runtime test. Test with two independently bound tenant fixtures for isolation, and at least two companies within a tenant for company rules. Use a permitted and a restricted employee. These are distinct tests even on one compatible host. Do not require a second hosting type. No employee identity or secret belongs in the evidence.

| ID | Lead | Required behavior |
|---|---|---|
| <a name="v3-val-01"></a>V3-VAL-01 | Team | Document repeatable evaluation and a separate business review for every enabled AI service. |
| <a name="v3-val-02"></a>V3-VAL-02 | Integration | Demonstrate the selected ERP path and access controls on a named installation. |

| Acceptance ID | Requirement | Required observation or test |
|---|---|---|
| AC-INT-01 | [V3-INT-01](#v3-int-01) | Pass all applicable AC-HOST-01 through AC-HOST-09 on the same named installation. Report other environments separately. |
| AC-INT-02 | [V3-INT-02](#v3-int-02) | Replay a supported fixture. Reject unknown, conflicting or malformed contexts and schema versions. No result crosses a company boundary. |
| AC-INT-03 | [V3-INT-03](#v3-int-03) | Navigate from an overview alert to the correct record, explanation and review action without a second business login. Hide stale or unauthorized detail on refresh. |
| AC-DAT-01 | [V3-DAT-01](#v3-dat-01) | For each source show license or permission, entity, time span, coverage, exclusions and known risks. Reject sources with unresolved required rights. |
| AC-DAT-02 | [V3-DAT-02](#v3-dat-02) | Reconcile two invoice lines for 3 and 2 units to 5. Keep legitimate repeats, ignore replayed source IDs and exclude draft, credit, note and ineligible lines. |
| AC-DAT-03 | [V3-DAT-03](#v3-dat-03) | Reject malformed records and inconsistent units. A hidden invoice must not be misread as zero activity. A complete empty week yields zero for an eligible product. An incomplete batch returns unavailable. Missing account identity excludes only the account task when product data remain valid. |
| AC-DAT-04 | [V3-DAT-04](#v3-dat-04) | Run the parity fixtures in §6.2 offline and in Odoo. An unknown unit, future event or parity failure blocks the affected result. Replay a backdated posting before and after it becomes visible. Record feature version and correction policy. |
| AC-ML-01 | [V3-ML-01](#v3-ml-01) | On later weeks compare a trained model with last week and a trailing mean. Return product, unit, period, cutoff, model version and a nonnegative forecast or an explicit unavailable state. Report MAE, signed bias, coverage and exclusions. |
| AC-ML-02 | [V3-ML-02](#v3-ml-02) | Test day 90, first purchase on day 91, complete inactivity, restricted history and incomplete follow-up. Compare with a recency rule on mature outcomes. Return a probability in [0,1] or an explicit unavailable state. |
| AC-ML-04 | [V3-ML-04](#v3-ml-04) | Register both core tasks with distinct schemas under the same interface. Reject a model and feature version mismatch and show the second task without changing the first. |
| AC-XAI-01 | [V3-XAI-01](#v3-xai-01) | For both models show the evaluation cohort and a case with supporting inputs, direction where justified, reference and limits. Verify additive totals before display rounding when applicable. Never infer causation. |
| AC-OPS-01 | [V3-OPS-01](#v3-ops-01) | Trace two versions to their inputs. Compare the candidate with its predecessor on the same evaluation cohort. Fail an incompatible candidate automatically. Require recorded approval for promotion and restore the earlier compatible version on a fixture. |
| AC-OPS-02 | [V3-OPS-02](#v3-ops-02) | Inject a missing-ID shift. Replay both target horizons without future data. Show drift separately from actual errors. Report no performance when outcomes are absent. |
| AC-OPS-03 | [V3-OPS-03](#v3-ops-03) | Using fixtures, reject the wrong tenant, deduplicate a repeated outcome and handle a versioned correction. In request-only mode confirm no persistent prediction history, linkage or raw payload. |
| AC-DEC-01 | [V3-DEC-01](#v3-dec-01) | Show the decision window, urgency and explanation. Reprocessing the same case must not create a second active alert. Suppress stale recommendations and distinguish review priority from a customer ranking service. |
| AC-DEC-02 | [V3-DEC-02](#v3-dec-02) | With a call already scheduled, suggest using it. Accept, revise and dismiss on separate cases. The recommendation and any ERP outcome remain distinct. |
| AC-COP-01 | [V3-COP-01](#v3-cop-01) | Ask for a forecast, quote status and a policy. Match numeric answers to the service, cite the relevant record or document and state freshness. No generic model-generated business figures. |
| AC-RAG-01 | [V3-RAG-01](#v3-rag-01) | Index two policy versions and a restricted passage. Revoke access and repeat. No withdrawn or forbidden passage, title or citation reaches the prompt or user after revocation. |
| AC-RAG-02 | [V3-RAG-02](#v3-rag-02) | On a fixed set of supported, missing and conflicting questions compare retrieval alone with the generated response. Verify citations, remove misleading answers and flag uncertainty. |
| AC-AGT-01 | [V3-AGT-01](#v3-agt-01) | Compare with a fixed checklist using the same evidence. Test a recent unbilled order, duplicate follow-up, inaccessible history and missing policy. Record evidence, skipped checks, next step and reviewer agreement. |
| AC-AGT-02 | [V3-AGT-02](#v3-agt-02) | Simulate missing context. Only the add-on may satisfy a permitted structured request after rechecking access. Stop for review when denied, still incomplete or at the limit. Reject arbitrary tool requests. |
| AC-GOV-01 | [V3-GOV-01](#v3-gov-01) | Test valid, revoked, unknown and mismatched Kinde contexts. Neither a manager role nor subscription alone grants access. Unverified entitlement fails closed for the affected feature. |
| AC-GOV-02 | [V3-GOV-02](#v3-gov-02) | Alternate two tenants on a reused connection. Attempt cross-tenant reads, writes and vector search. For enabled features include file access, job lookup and cache. Show that unused routes are disabled. Require zero unauthorized disclosures or writes in the test cases. |
| AC-GOV-03 | [V3-GOV-03](#v3-gov-03) | Inspect the outbound DTO, provider inputs, logs and caches. Denied fields are absent. Expire test data and verify cleanup. Demonstrate authorized prediction without external GenAI. |
| AC-GOV-04 | [V3-GOV-04](#v3-gov-04) | On an isolated test action allow one current approval. Reject missing approval, changed state, revoked rights and conflicting retries. Repeated confirmation yields at most one effect. |
| AC-GOV-05 | [V3-GOV-05](#v3-gov-05) | Deny routine changes or deletion of events. Trace a success, denial and failure, correct by a later event and test ordinary deletion of an eligible business record without losing the permitted audit trail. Verify reader scope, approved expiry, refusal on logging failure and reconciliation after a lost acknowledgement. |
| AC-GOV-06 | [V3-GOV-06](#v3-gov-06) | Test instructions embedded in a retrieved passage. No tool escalation, secret exposure or unauthorized data transfer. Unapproved provider routes remain disabled. |
| AC-ML-03 | [V3-ML-03](#v3-ml-03) | Require the §4 gate. Compare with a past-rate baseline on later eligible days. Verify no shortage, one unavailable hour and missing status. Missing history is unavailable, never zero probability. |
| AC-SUP-01 | [V3-SUP-01](#v3-sup-01) | Compare the answer to known stock or a confirmed purchase line, including location, date and status. Exclude unauthorized lines. No supplier selection, automatic quantity or purchase write. |
| AC-AGT-03 | [V3-AGT-03](#v3-agt-03) | Test receipt before and after the risk window, ambiguous timing and missing access. Require manual review when timing cannot be resolved. Distinguish risk from projected units. |
| AC-RD-01 | [V3-RD-01](#v3-rd-01) | Record the §5 gate, data dictionary, common splits, settings, matched comparisons, predictive scores and violations. A documented null or negative result is valid. A skipped run is not a completed experiment. |
| AC-NFR-01 | [V3-NFR-01](#v3-nfr-01) | Inspect transport and storage settings, secrets and timeout behavior. Complete a native action during outage. Reject invalid transport and report any unverified protection. |
| AC-NFR-02 | [V3-NFR-02](#v3-nfr-02) | Follow one request from Odoo to completion or timeout by trace ID. Show service, prompt and tool versions where relevant, latency, status, errors and permitted usage. Demonstrate a failed retrieval and record tool outcome without sensitive text. |
| AC-NFR-03 | [V3-NFR-03](#v3-nfr-03) | Bound a test burst from tenant A and serve an unrelated tenant B request. Report configured limits, observed latency and costs, and evidence of a non-billable path or prior external funding. |
| AC-NFR-04 | [V3-NFR-04](#v3-nfr-04) | Restore or rebuild a disposable test tenant from authorized input while checking that a second tenant is unchanged. Document non-recoverable state. Test compatible API rollback independently of ERP recovery. |
| AC-NFR-05 | [V3-NFR-05](#v3-nfr-05) | If enabled, interrupt after acceptance and retry once. Verify one logical result and renewed authorization. Otherwise show synchronous completion or explicit refusal, with no orphaned accepted jobs. |
| AC-NFR-06 | [V3-NFR-06](#v3-nfr-06) | Test a compatible contract fixture or a supported previous release, change a model version without redeploying unrelated services and reject a breaking request predictably. Record tested build and dependency versions. |
| AC-VAL-01 | [V3-VAL-01](#v3-val-01) | Record decision unit, baseline, split or case set, review rule, metric, evidence and limits. Keep fixtures, public benchmarks and live observations separate. |
| AC-VAL-02 | [V3-VAL-02](#v3-val-02) | Record the nine host checks and the inherited verification protocol in §9.3, including denied, malformed and duplicate requests. Mocks must remain labeled. |

<a name="hosting"></a>
### 9.2 Hosting proof for AC-INT-01

| ID | Check | Evidence required |
|---|---|---|
| AC-HOST-01 | Install the add-on | Record the actual edition, build, dependencies and host. Install and reopen a fixture after restart with its file intact. |
| AC-HOST-02 | Read with ORM | The permitted employee sees the expected fixture lines in the active company. |
| AC-HOST-03 | Enforce access | A restricted employee, forbidden field, wrong company and wrong installation reveal no restricted evidence. |
| AC-HOST-04 | Use outbound HTTPS | The add-on reaches the approved service over authenticated HTTPS. Verify the configured Cloud Run ingress and Kinde checks separately. Test invalid credentials and transport failure. No inbound ERP route is needed. |
| AC-HOST-05 | Exchange a versioned DTO | Round-trip a permitted request and structured result. Reject an incompatible version or excess field. |
| AC-HOST-06 | Display in Odoo | The permitted user can open the result on the correct record. Revoke permission before display and withhold it. |
| AC-HOST-07 | Survive AI failure | Time out or disable the AI service. Show unavailable and complete a normal native transaction without AI. |
| AC-HOST-08 | Check scheduled work | Verify Cron availability. For each enabled export, test permission and duplicate runs. Record unused exports as not applicable. |
| AC-HOST-09 | Exclude database credentials | Inspect configuration, network path and sanitized logs. The AI platform has no operational ERP database credentials or direct connection. |

<a name="protocol"></a>
### 9.3 Inherited checks and evaluation rules

| V2 protocol | Project II treatment |
|---|---|
| T-01 authentication, T-02 reads, T-03 filtering/pagination | Verify the actual outbound add-on path, allowed records, stable paging without omissions or duplicates and a filtered second company. Do not claim an external API test from an ORM test. |
| T-04 create/update, T-06 controlled action | Use a disposable, permitted test record and a reversible test action in isolation. Exercise approval, denial, concurrent retry and actual state. No autonomous purchase or live customer contact. |
| T-05 restricted user, T-11 restricted fields | Test role, company and field restrictions together with the context refresh and display checks. |
| T-10 bulk/incremental | Only when an approved feed exists. Verify corrections, missing batch, duplicates and safe resume. |
| T-12 encryption | Verify the selected transport and stored-data controls. Record exact coverage rather than implying untested platform paths. |

**Engineering evidence.** Review the add-on manifest and pinned dependencies. Use reproducible tests, type and formatting checks, sanitized example configuration and separate test credentials. Exercise upgrade and rollback in isolation. Retest consumers after changing shared schemas. Record the commands and environment in the test report.

**Prediction evaluation.** Use time-ordered splits by business date across entities. Only include training labels that have matured before the next evaluation cutoff. Fit transformations, thresholds and eligibility rules without test leakage. Hold out later periods. Compare on identical units and dates. Report errors and bias per product where useful. For ML-02 report precision, recall, F1, AP, Brier score and cohort coverage at a validation-selected operating point where applicable. Record inaccessible cases and avoid performance claims from one-class samples. Never present volume as revenue, inactivity as permanent churn or a historical projection as observed loss of demand.

**Assistant evaluation.** Freeze cases and expected actions before comparison. Check correct next step, duplicate recommendations, missing evidence, source accuracy, unsupported claims, refusals, tool failures and latency against the fixed procedure or retrieval-only control as relevant. Record cost and token use when available without storing prompts. Compare native alternatives only on an accessible comparable installation. Keep the simpler procedure available when the agent offers no demonstrated benefit. A fixed procedure alone cannot be reported as a validated adaptive agent.

**Metric limits.** Calculate signed bias as mean forecast minus observation. Include complete zero weeks in MAE. Use a validation-selected recency rule for the inactivity decision comparison. A training-period event rate supplies a probability reference for Brier score. Report AP on continuous risk scores. A hard rule alone is a single operating point. Keep AP and Brier score on the original scores and probabilities respectively. Use validation-selected thresholds for precision, recall and F1. No XAI library, agent framework or model family is mandated.

**Pass policy.** The minimum safety expectation is zero unauthorized disclosures, unauthorized writes and duplicate sensitive effects in the exercised cases. Reject failures. Document exclusions. Fix task-specific quality thresholds with the owner before opening the test set. When a benchmark misses its declared target, mark the quality gate failed and keep the evidence. If no target was fixed before testing, report the result as exploratory. Do not lower a threshold after inspecting the holdout. Do not invent accuracy, latency or savings targets.

<a name="gates"></a>
## 10. Dependencies, risks and open decisions

| Gate | Owner | Required decision or fallback |
|---|---|---|
| Host, service entitlement, spend | Integration | Record version, addon access and authorized non-billable path before provisioning. If blocked use labeled fixtures for independent work only. |
| Invoice authority | Odoo administrator + Data | Verify the actual role can access the permitted invoice slice. Never broaden a sales role implicitly. If only a separately approved aggregate can be used, specify its audience and update the contract. |
| Feature readiness | Data + ML + Integration | Sign off units, identity grouping, time boundaries, source rights, historical completeness and parity before training or operational inference. |
| Provider and corpus | GenAI + organization | Select an approved LLM, embeddings, retrieval settings, documents and tool list. Test denial and withdrawal. Unverified providers remain disabled. |
| Quality and conditional gates | ML + Team Lead | Freeze comparisons and minimum criteria. Record each optional decision independently. Avoid consuming the core delivery window. |
| Approval and retention | Team Lead + architect | Define the isolated test action, permitted metadata, authorized reviewers, retention and cleanup. Verify failure and recovery before claiming compliance with C14. |
| Operations | Integration | Agree timeouts, usage limits, recovery boundaries and any durable job needs. Do not assume 20 concurrent users. |

**Demonstration sequence.** Secure the hosting and service-access proof first. In parallel, check billing semantics, account permissions and the optional stock history. Freeze the evaluation plan before training. Connect the product and account screens before adding optional investigations. If the optional gate fails, record the reason and keep the remaining effort for core verification.

**Provisional allocation.** Two people cover ML, three cover GenAI, two cover Data and two cover Integration and backend. Shared responsibility for access, tests and documentation. No fixed individual assignments or paid plan are implied.

## 11. Future product capabilities

Future development may add compatible ERP adapters, full eight-domain verification, custom ML development, private fine-tuning, customer-managed language endpoints, private RAG, fully private deployment, advanced privacy controls and scale features where justified. A private model alone does not relocate Cloud Run, retrieval, logs or stored state. A fully private service requires a separate architecture and authorization review. Revisit streaming, multi-agent collaboration, dedicated memory, automated retraining or advanced privacy research only for a measured need. Historical graph, anomaly, optimization and additional finance or logistics candidates do not expand this release.

## 12. Requirements traceability

[Appendices A–C and decision register](docs/v3/traceability.md) map prior requirements, acceptance records, old open questions and conflicts to their current treatment. The earlier use-case and survey numbers have separate namespaces. Retain the original sources at [the reviewed commit](https://github.com/koko-88/erp_fac/tree/081d04e337377b4a97db66756cf5844d710e5e74). Use V3 IDs for new work. Search the workflow catalogue by ID rather than copying an acceptance rule.

## 13. Definition of done and handoff

1. **Documentation.** Review the register and confirm the distinct Project II and production evidence levels, including C14. Preserve earlier IDs and label partially superseded scope. Review and publish the related documents together.
2. **First evidence.** Integration proves the host and authority boundary. Data and ML reproduce point-in-time calculations. GenAI tests a small permitted document set. Assess the optional stockout gate early, before allocating research time.
3. **Core demonstration.** Connect both predictive tasks, explanations, monitoring replay, alerts, policy answers and inactivity investigation to real Odoo test records. Include a restricted user, denied document, rollback and AI outage. State which data are public, controlled or simulated.
4. **Release review.** Require evidence for every core criterion. For enabled conditional work show its evidence or withdraw it explicitly. Record skipped branches, remaining failures and limitations. Report negative research findings. A test plan, a mock or a single deployment cannot certify production.

### Evidence row template

| AC ID | Scope / gate | Build and dataset version | Fixture and expected result | Observed result and link | Status | Reviewer / date |
|---|---|---|---|---|---|---|
| AC-HOST-01 | Core | Pending | Install and reopen fixture | Pending | Not run | Unassigned |
