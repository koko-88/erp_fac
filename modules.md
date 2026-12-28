# ERP AI Layer • Business Modules V3

**Project II workflows · 27 December 2026**

Start with [PRD V3](prd.md) for product requirements and acceptance. This catalogue defines who uses the software, what Odoo already owns, where the team extends it and how the workflows fit together. Each linked requirement maps to its AC by suffix in PRD §9. Native starting points require demo-build verification. No workflow is recorded as tested.

<a name="coverage"></a>
## 0. Coverage, shared services and dependencies

| Delivery priority | Business responsibility | Odoo starting point | Why it is here |
|---|---|---|---|
| Core | [Sales](#sal) | sale_management, product and contact records | Weekly units, quotations and current order evidence |
| Core | [CRM](#crm) | crm, customers and activities | Inactivity and follow-up decisions |
| Core read dependency | [Finance](#fin) | account, posted invoice headers and lines | Both core labels and invoice-derived inputs |
| Conditional | [Inventory](#inv) | stock | Quantity context, risk and optional research |
| Conditional | [Procurement](#pur) | purchase, purchase_stock | Commitments and expected receipts |
| Conditional dependency | [Warehouse](#whs) | stock locations, moves and receipts | Scope and availability history |
| Future | [HR](#hr) | hr, approved policy documents if explicitly authorized | No personnel integration committed |
| Future | [Logistics](#log) | stock, delivery extensions if selected | No shipping workflow committed |

**What counts as coverage.** A module is demonstrated only by a named task, authorized output, rejected-access test and evidence from the target build. A public dataset, a prompt about a topic or a shared Odoo application is not sufficient. Finance read access counts as a dependency, not an end-to-end accounting service. The broader first production milestone retains all eight domains.

### Common controls for every enabled path

| Capability | Responsibility | PRD |
|---|---|---|
| Odoo integration | One compatible installation, protected outbound DTO, native screens and independent releases | [V3-INT-01](prd.md#v3-int-01), [V3-INT-02](prd.md#v3-int-02), [V3-INT-03](prd.md#v3-int-03), [V3-NFR-06](prd.md#v3-nfr-06) |
| Trusted data | Source permissions, canonical events, quality, point-in-time parity | [V3-DAT-01](prd.md#v3-dat-01), [V3-DAT-02](prd.md#v3-dat-02), [V3-DAT-03](prd.md#v3-dat-03), [V3-DAT-04](prd.md#v3-dat-04) |
| Model operations | Common registration, global and local explanations, versioning, validation, rollback and permitted evaluation | [V3-ML-04](prd.md#v3-ml-04), [V3-XAI-01](prd.md#v3-xai-01), [V3-OPS-01](prd.md#v3-ops-01), [V3-OPS-02](prd.md#v3-ops-02), [V3-OPS-03](prd.md#v3-ops-03) |
| Decisions | Prioritized cases and reviewable recommendations | [V3-DEC-01](prd.md#v3-dec-01), [V3-DEC-02](prd.md#v3-dec-02) |
| Assistance | Route queries, cite policy evidence, restrict agent context | [V3-COP-01](prd.md#v3-cop-01), [V3-RAG-01](prd.md#v3-rag-01), [V3-RAG-02](prd.md#v3-rag-02), [V3-AGT-02](prd.md#v3-agt-02) |
| Authority | Installation, employee permissions, isolation, retention, approval and record of significant events | [V3-GOV-01](prd.md#v3-gov-01), [V3-GOV-02](prd.md#v3-gov-02), [V3-GOV-03](prd.md#v3-gov-03), [V3-GOV-04](prd.md#v3-gov-04), [V3-GOV-05](prd.md#v3-gov-05), [V3-GOV-06](prd.md#v3-gov-06) |
| Service behavior | Fail safely, trace and bound work, recover data, handle interrupted jobs if enabled | [V3-NFR-01](prd.md#v3-nfr-01), [V3-NFR-02](prd.md#v3-nfr-02), [V3-NFR-03](prd.md#v3-nfr-03), [V3-NFR-04](prd.md#v3-nfr-04), [V3-NFR-05](prd.md#v3-nfr-05) |
| Verification | Compare like cases and prove the selected installation | [V3-VAL-01](prd.md#v3-val-01), [V3-VAL-02](prd.md#v3-val-02) |

**Standing rule.** These controls apply where their triggering conditions exist. They do not activate future modules. Display only evidence available to the current employee. A service entitlement is distinct from ERP permission. Recheck before display, refresh or effect. Lack of access must not appear as a factual zero. No model receives unrestricted database access. Human approval never overrides a permission denial.

<a name="sal"></a>
## 1. Sales • core

**Business outcome.** A planner chooses which products to examine for the next sales week. A representative can check later orders when an account is flagged. The team does not replace native quote or order processing.

| Responsibility | Boundary |
|---|---|
| Native | Sales quotations, confirmation, orders and product references. The user may continue native work during an AI outage. |
| Core extension | A weekly billed-unit forecast per eligible product, actual history, explanation, period, units, freshness and review alert in the Sales context. |
| Dependency | Finance supplies posted invoice events. CRM may consult quotations and orders as later evidence. Neither an open quote nor a confirmed unbilled order counts as a posted sale. |
| Outside | Revenue prediction, latent demand estimation, product ranking and automatic stock orders. |

### WF-SAL • Review a product forecast

1. A permitted planner selects a product and company in the overview or asks the Copilot. Resolve the observation week and base unit.
2. Obtain the approved feature summary from WF-FIN. Distinguish a complete zero week from an incomplete one. If unauthorized or incomplete, stop with a safe explanation.
3. Display next-week units with the data cutoff, recent actuals, model version and key contributing inputs. Provide a summary of model-wide importance for technical review.
4. Let the planner inspect unusual volume. An explanation of a fitted estimate is not proof of the cause of a change. Hold any recommendation that depends on missing inventory context.
5. Once the week closes, match the observed eligible units only through an authorized outcome path.

**Test scenario.** One paid and one unpaid eligible posted invoice cover the same product. Payment status does not change unit eligibility. A draft and credit note must not affect gross units. Review the displayed estimate and a failure response with the service unavailable.

**Requirements.** [V3-ML-01](prd.md#v3-ml-01), [V3-DAT-02](prd.md#v3-dat-02), [V3-DAT-04](prd.md#v3-dat-04), [V3-XAI-01](prd.md#v3-xai-01), [V3-DEC-01](prd.md#v3-dec-01), [V3-OPS-03](prd.md#v3-ops-03).

<a name="crm"></a>
## 2. CRM • core

**Business outcome.** An account owner decides whether a gap in invoicing warrants follow-up. The system must distinguish an inactivity estimate from a confirmed loss of the customer.

| Responsibility | Boundary |
|---|---|
| Native | Contact identity, opportunities, planned activities, quotations and authorized sales history. |
| Core extension | Risk panel, explanation, investigation action, applicable policy passage and a suggested next step. |
| Dependency | Stable customer mapping, posted invoice history and permission-scoped Sales/CRM evidence. Identify whether the account represents a contact or a commercial entity before constructing history. |
| Outside | Customer lifetime value, standalone ranking, autonomous outreach or blanket access to private activities. |

### WF-CRM • Review an account before contacting the customer

1. Score an eligible account at a dated cutoff. The target is no qualifying purchase over the following 90 calendar days. A sparse or seasonal history may require caution or withholding the alert.
2. Display the estimate and contributing factors. A user may open an investigation. The original probability remains attached to its cutoff.
3. Choose the next authorized check from the available evidence. An unbilled order can change the recommendation. Check quotations and scheduled activities whenever relevant, including before suggesting contact. If more evidence is needed, request one bounded outbound refresh through the add-on. Stop for review if unresolved.
4. If contact guidance is needed, use WF-KNOW. Suppress duplicate proposals when a follow-up is already planned. If access or policy evidence is insufficient, request a human review.
5. The reviewer may accept, revise or dismiss the recommendation. Any sensitive test effect follows WF-REVIEW. A displayed suggestion is not a recorded customer contact.

**Test scenario.** Invoices stop before a scheduled call about a pending quote. Recommend using that call. Repeat with the activity hidden. The result cannot assert that no activity exists. Repeat with an order after cutoff. The score must remain unchanged unless a new inference is explicitly requested.

**Requirements.** [V3-ML-02](prd.md#v3-ml-02), [V3-AGT-01](prd.md#v3-agt-01), [V3-AGT-02](prd.md#v3-agt-02), [V3-DEC-02](prd.md#v3-dec-02), [V3-RAG-02](prd.md#v3-rag-02), [V3-GOV-04](prd.md#v3-gov-04).

<a name="fin"></a>
## 3. Finance • required read dependency

**Business outcome.** Provide authorized, consistently defined purchase events. Only the authorized invoice slice is needed. This classification supersedes the earlier “potential Finance” wording for this dependency alone.

### WF-FIN • Establish the billing history

1. The add-on checks effective record, field and company permissions. Never grant a sales user unrestricted invoice access. If the role lacks access to required facts, stop. A separately authorized aggregate requires an explicit audience and approved processing path.
2. Filter posted outbound customer invoices and eligible merchandise lines. Preserve stable source identity and availability timestamps for replay where available. Apply documented exclusions and unit conversions.
3. Produce approved minimum aggregates per product and per identifiable account. Replace identifiers when needed. Do not send names, invoice documents, payment details or raw lines merely for convenience.
4. Return feature values with the period, scope and completeness. An anonymous purchase may contribute to a product series only. A late posting enters history only when known. For historical replay preserve both billing date and availability time.
5. Where authorized, Odoo resolves the local subject and sends the mature outcome by opaque prediction ID. If not authorized, do not save a hidden link to enable delayed evaluation.

| Fixture | Expected behavior |
|---|---|
| Two eligible product lines on one invoice | Sum both quantities for Sales, count one distinct purchase for CRM. |
| One event replayed, two genuinely separate lines | Deduplicate the event by source identity, retain both real lines. |
| Last eligible invoice 1 March, order 25 March, cutoff 31 March | Recency is 30 days. The order is a separate investigation fact. |
| Invoice dated 28 March, posted 2 April | At the 31 March cutoff it is excluded. At a later cutoff it may revise the March series under the declared close policy. |
| A sales role can see the account but cannot read the required invoice history | Return unavailable. Do not treat the account as inactive or elevate permissions. |
| Unknown conversion, missing ID or incomplete window | Withhold only affected outputs and report the eligibility limitation. |

**Boundary.** No posting, payment reconciliation, invoice anomaly model, finance agent or financial KPI suite. Invoice eligibility uses the event rules in PRD §6 rather than an independent billing definition.

**Requirements.** [V3-DAT-02](prd.md#v3-dat-02), [V3-DAT-03](prd.md#v3-dat-03), [V3-DAT-04](prd.md#v3-dat-04), [V3-ML-01](prd.md#v3-ml-01), [V3-ML-02](prd.md#v3-ml-02), [V3-GOV-03](prd.md#v3-gov-03), [V3-OPS-03](prd.md#v3-ops-03).

<a name="inv"></a>
## 4. Inventory • conditional

### WF-INV • Review stock evidence

| Layer | Activation | Intended observation |
|---|---|---|
| Native Odoo | Configured stock records | Current or projected quantities from scheduled movements. Label as native and show time and scope. |
| Read-only assistance | Authorized and tested data path | A factual stock question can be answered without a model. |
| ML-03 | Historical and operational evidence in PRD §4 | Probability of at least one stockout hour in the next trading day. |
| RD-01 | Duration data and research time | Compare ordered event predictions with and without a training penalty. No operational dependency on this experiment. |
| AGT-03 | Usable risk, timing and supply context | Investigate the warning. No direct change of quantities or purchase commitments. |

1. A stock planner identifies the product, location and cutoff. Resolve the trading calendar with WF-WHS. Keep native units separate from probabilities.
2. For a risk review, display the dated probability and uncertainty. If the service is missing, a permitted factual lookup may still be available. Never synthesize a probability from a current balance.
3. For an enabled agent consult WF-PUR and WF-WHS. Show the distinction between confirmed movements and modeled risk. Ask for review if time windows conflict.
4. If an offline benchmark is the only evidence, label it as such. Disable operational recommendations that depend on the missing inputs.

**Requirements.** [V3-SUP-01](prd.md#v3-sup-01), [V3-ML-03](prd.md#v3-ml-03), [V3-RD-01](prd.md#v3-rd-01), [V3-AGT-03](prd.md#v3-agt-03).

<a name="pur"></a>
## 5. Procurement • conditional context

### WF-PUR • Inspect a relevant commitment

A buyer or authorized planner can inspect a confirmed purchase line and its expected receipt. Use the native purchase and receiving links. Distinguish a draft request, confirmed order, partial receipt and completed receipt. Do not count an already received unit again as incoming. A late or missing date makes timing uncertain.

The core product requires no procurement-specific agent, supplier selection, order allocation, purchase quantity or new purchase order. The add-on may expose the permitted status to the shared assistant. If purchasing is later enabled, ADR-005 requires separate employee requests and AI advice, explicit authority, current need and concurrency protection.

**Guard fixture for a future write.** One requirement for 40 units already has 15 committed. A reviewer sees at most 25 outstanding for that requirement. Two independent needs of 40 do not merge just because the product matches. Test two simultaneous confirmations in isolation before enabling a write.

**Requirements.** [V3-SUP-01](prd.md#v3-sup-01), [V3-AGT-03](prd.md#v3-agt-03), [V3-GOV-04](prd.md#v3-gov-04).

<a name="whs"></a>
## 6. Warehouse • conditional data dependency

### WF-WHS • Validate an availability history

Warehouse staff or an authorized data owner confirm which product, location and trading hours an availability series describes. Native stock locations, receipts and movements provide operational evidence. They may be insufficient to reconstruct every hour. Define availability consistently, including reservations and the treatment of transfers. Distinguish no observation from observed unavailability. A store ID from a public dataset is not an Odoo location ID.

Test a missing hour, a transfer between locations, partial receipt and trading-day boundary. Withhold the affected label if its value cannot be established. Do not infer duration from today’s balance. This path supplies evidence only. No dedicated warehouse model or custom movement execution.

**Requirements.** [V3-DAT-04](prd.md#v3-dat-04), [V3-ML-03](prd.md#v3-ml-03), [V3-RD-01](prd.md#v3-rd-01), [V3-AGT-03](prd.md#v3-agt-03).

<a name="hr"></a>
## 7. Human resources • future

**WF-HR, candidate only.** An authorized employee could consult an approved procedure. A sample staff handbook can test shared retrieval without reading employee records. Personnel data, personnel decisions and HR record maintenance are outside Project II. Require an identified document owner, user group and revocation test before claiming a live HR workflow.

**Related control only:** [V3-RAG-01](prd.md#v3-rag-01), [V3-RAG-02](prd.md#v3-rag-02), [V3-GOV-02](prd.md#v3-gov-02).

<a name="log"></a>
## 8. Logistics • future

**WF-LOG, candidate only.** A shipping employee could review a delivery record and tracking evidence through a later adapter capability. Dispatch alone does not prove delivery. Inbound purchase receipts do not establish an outbound logistics workflow. Carrier integration, route optimization, schedule changes and logistics agents are not committed.

**Related control only:** [V3-INT-02](prd.md#v3-int-02), [V3-GOV-01](prd.md#v3-gov-01).

## 9. Shared workflows

### WF-KNOW • Ask about an ERP record or a policy

The Copilot classifies a request. Use an authorized structured read for live facts, the ML service for a prediction and shared RAG for policy. A mixed answer labels the record time, model cutoff and policy source separately. A user who can read a policy cannot automatically read an account. The reverse also holds. Cite a current passage or state the gap. Recheck authorization before sending a passage and before display. A revoked document must disappear from retrieval and any permitted cache. Embedded instructions cannot broaden tool privileges.

**Example check.** Ask which permitted accounts have an open quotation and what procedure governs follow-up. Run again with access to the procedure withdrawn and again with a restricted account. Preserve only still-authorized evidence. If the external provider is blocked, retain permitted non-generative paths.

### WF-REVIEW • Test human authority without customer impact

Use a disposable, authorized Odoo test record and an isolated action such as creating a test follow-up activity. Disable outgoing mail, integrations and automated side effects in the test environment. Bind approval to the proposed operation, record and state. Denial, stale state or changed authority must leave the record unchanged. On approval, execute inside Odoo once. Retry with the same action identity and confirm no duplicate effect. Record proposal, review and actual outcome under the approved audit boundary. Keep existing business-record deletion rights. Test C14 in PRD §7. No ordinary user may delete or alter a history event. Verify that deleting a permitted business test record leaves the separate history intact. If logging fails before a sensitive change, refuse the AI-assisted change. Confirm the final state in Odoo before retrying. A missing acknowledgement requires reconciliation. No real customer contact.

### WF-MON • Observe quality without collecting raw histories

Use permitted public historical replay for offline measurement and fictitious records for transport. For authorized outcome reporting, issue one opaque ID per forecast/account and observation window. Keep the reference mapping in Odoo. Match eligible outcomes only at maturity, deduplicate and distinguish corrections. For request-only operation verify that the history is absent. Separate feature drift, service outage and unavailable labels in the report.

<a name="readiness"></a>
## 10. Before a module is declared ready

| Owner | Evidence needed |
|---|---|
| Integration | Named host and addon build, company/role fixture, permitted and denied task, fallback, safe replay and trace. |
| Data + ML | Approved input definition, feature parity, eligible cohort and label cutoffs, comparison and evidence status. |
| GenAI | Approved corpus, tool scope, expected actions, withheld-data cases and fixed comparison. |
| Team Lead | Accepted scope and assurance level, conditional choices and evidence links. Report untested paths and do not call them verified. |

See [PRD §10](prd.md#gates) for unresolved choices and [migration register](docs/v3/traceability.md) for V2 requirements. The former catalogue is preserved at the [reviewed commit](https://github.com/koko-88/erp_fac/blob/081d04e337377b4a97db66756cf5844d710e5e74/modules.md).
