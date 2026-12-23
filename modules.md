# AI-Native ERP System — Module-by-Module Breakdown V2

| Item | Value |
|---|---|
| Document | `modules.md` — module entry points and initial native base, AI solutions, customization business features |
| Companion | [prd.md](prd.md) — canonical requirements, main use cases, acceptance, decisions and traceability |
| Revision | 2.0 — 23 December 2026; baseline snapshot 0d26eaa60d8ea2a204657995d44df7203983c542 |
| Sources | Original `all_done/` P, MC, S, F, W; original `modules.md` and `prd.md` (V1 evidence); PRD V2 §10 official Odoo references O1–O9 and fit-gap G/X |
| Rule | Preserve the three independent buckets. Native documentation indicates available/configurable capability; not a custom project commitment. Proposed V2 behavior and use case links do not settle selection. |

> **Release scope** — All eight modules must operate in production on managed cloud services at first release. The owner has confirmed module coverage and tenant isolation. The Odoo 20.0 references describe vendor capabilities. Version, managed plan, feature depth and practical validation remain open. [PRD §§1–2](prd.md) governs current scope.

## How to read this file

The user's entry point is **each ERP module as an application**. Each module is presented in this order:

1. **Native Odoo capabilities / features — the base.** Every module is expected to have its Native Odoo feature base. This is the primary bucket.
2. **AI Solutions — additional.** The AI capabilities the corpus proposes or evaluates for the module (models, derived capabilities, alerts, agents, optimization, Copilot/RAG). Listed only where the corpus states them.
3. **Custom business features.** A module names the business responsibility. A feature may use a separate UI or service that calls authorized ERP operations. Its language and deployment can differ from Odoo’s.

**Reading rules:**

- Where the extracted corpus does not state an AI solution or a customization business feature for a module, this is **not a gap, not a missing requirement, and not a negative finding**. Those two buckets are additional layers; they may not be needed for a given module.
- Keep native workflows available alongside independently deployable custom interfaces, backend services and AI jobs. Custom retrieval and an external AI gateway can coexist. The [stack comparison](techstacks.md) gives candidate services.
- Isolate independent customers across all eight domains, including documents, jobs and AI outputs. Companies within one customer may share authorized records. An external login alone grants no Odoo permissions. Apply PRD V2-GOV-01 and V2-QUAL-01 across modules.
- Native base documentation gaps for HR, Warehouse and Logistics are supplemented in §§6.1–8.1 with official Odoo documentation. This is initial evidence, not a commitment to every capability or a practical test.
- Draft-survey coverage labels (PC / NEoC) and scope recommendations are not used in this file to define gaps. Survey material is kept in `prd.md` (§4, §9) with its own status labels.

## Module coverage summary

| Module | Proposal scope (P §17) | Native Odoo base (from extracted corpus) | AI Solutions (additional; listed if stated) | Customization Business Features (additional; listed if stated) | Source depth |
|---|---|---|---|---|---|
| **Sales** | Quotations, customer orders, sales workflows, sales performance information | Yes (O1 supplement): Sales quotations/orders; Sales app in both editions; generic JSON-2/`sale.order`/`action_confirm`; generic automation/approval/agents; Sales-specific native AI not stated in corpus | 4 models (demand, churn, customer value, recommendation), Sales/CRM Agent, alerts, Copilot | AI-derived items only; no additional non-AI features stated in corpus | Platform + proposal |
| **CRM** | Customer management, opportunities, activities, interaction history | Yes: predictive lead scoring (native ML), AI live chat agent, generic agents | 3 models (churn, customer value, recommendation), Sales/CRM Agent, alerts, SHAP | AI-derived items only (churn score/retention priority/action, write-back fields/views) | Native AI inventory |
| **Inventory** | Products, stock levels, stock movements, inventory operations | Yes: reordering rules, MTO, MPS, "Suggest quantities" (heuristic), forecasted stock report | Stockout risk, demand forecasting, replenishment optimization, Inventory Agent, alerts | AI-derived items only (risk score, replenishment priority, purchase recommendation) | Platform + proposal |
| **Procurement** | Suppliers, purchase orders, procurement workflows, supplier information | Yes: Purchase "Suggest quantities" (heuristic), Purchase Analysis (days to confirm/receive) | Supplier risk, GNN R&D, order allocation, Procurement Agent, anomaly alerts | AI-derived items only (risk score, ranking, supplier recommendation, PO prep, allocation) | Platform + proposal |
| **Finance** | Invoices, payments, financial transactions, financial KPIs | Yes: AI financial insights, bill line prediction, duplicate detection, OCR digitization, audit trail, payment follow-up, Egypt localization | Payment/financial risk, transaction anomaly + Neuro-Symbolic R&D, Finance/Ops Agent, alerts | AI-derived items only (risk score, collection priority, anomaly rules, invoice agent, financial KPIs mention) | Platform + proposal |
| **HR** | Employees, relevant HR operations | Employee records and schedules; attendance context if installed (O6/O6a) | Only HR policies in RAG corpus (additional) | Not stated (not a gap) | Official native supplement; project depth open |
| **Warehouse** | Warehouse organization, stock movement, warehouse operations | Inventory/WMS warehouses, locations, receipts, transfers and deliveries (O3/O7) | Inventory Agent "warehouse coordination"; GNN graph entity "Warehouses" (additional) | Not stated (not a gap) | Official native supplement; project boundary open |
| **Logistics** | Shipping, delivery, routes, logistics operations | Delivery orders, routes and dispatch planning subject to configuration (O7/O8) | Logistics Agent (delivery scheduling, route optimization, shipment tracking); Logistics Planning optimization (additional) | AI-derived items only (agent/optimization workflows); no additional features stated | Official native supplement; project depth open |

---

## 0. Platform-wide capabilities (common to all modules)

These are documented for Odoo generally; the survey did **not** break them down by business module.

### 0.1 Native Odoo platform capabilities (survey documented, Odoo 20.0)

| Capability | What the corpus documents | Key limitation | Source |
|---|---|---|---|
| JSON-2 API | `POST /json/2/<model>/<method>`, bearer API key, named JSON args; exposes public model methods across installed modules; per-database `/doc`; present in Community source; custom controllers on DS-2/DS-3 | Custom plan on Odoo subscriptions (not One App Free/Standard); RPC-style not REST; no custom endpoints on DS-1; AUP ~1 call/s, no parallel calls | S §5.1.4 INT-01/02; S §6A.7.1 |
| MCP server | `/mcp`; OAuth (CIMD/DCR) or MCP-scoped API key; tools = server actions flagged "Available in MCP"; defaults read tools; Create/Update Records exist | AI app Enterprise/Custom plan (inferred); DS-1 documented, DS-2/DS-3 Insufficient Evidence; "Readonly" advisory; tool safety relies on customer-written tool logic | S §5.1.4 INT-06/AUT-06; AI-N04 |
| Automation rules | Triggers: field change, create/update, timed, UI change, webhook; actions: update record, update with AI, activity, email/SMS, Execute Code, webhook, multi-action, AI agent; scheduled actions | Execute Code maintenance not covered by plans; auto-triggered agents act without approval | S §5.1.4 AUT-01; EVD-ODOO-045; AI-N02 |
| Webhooks | Outbound "Send Webhook Notification" server action; inbound `/web/hook/<uuid>` with predefined action | No documented retry, ordering, signing/HMAC or delivery guarantee | S §5.1.4 INT-03/AUT-02 |
| Approvals | Studio approval rules on buttons (multi-step, conditional, exclusive); Approvals app requests by type; agents can request permission and confirm at tool-call limit | Server-side HITL enforcement for externally initiated actions undocumented; auto-triggered agents bypass approval by design; Studio approval vs JSON-2 unknown (AMB-12) | S §5.1.4 AUT-05; EVD-ODOO-049/050 |
| AI app — Ask AI | Natural-language assistant from AI icon or Ctrl+K; conversations can open in Discuss | Enterprise; Custom plan; IAP credits; global inference | AI-N01 |
| AI app — agents | Instructions/system prompt, Skills (instructions + tools), Sources (RAG), subagents, triggers; permission requests; tool-call limit confirmation; conversations ≤30 days | Auto-triggered agents act without approval; permission-awareness of Sources undocumented (A-09); Enterprise Custom plan | AI-N02 |
| AI app — server actions | "Manager" reads record, interprets prompt, selects tool + arguments; tools are server actions flagged "Use in AI" with AI schema | Business rules not enforced by AI step itself; auto-triggered agents bypass approval | AI-N03; EVD-ODOO-037 |
| AI fields | Studio/property fields generated from record context (text, numbers, dates, many2one, tags) | Enterprise Studio; IAP credits | AI-N05 |
| AI document sort | Folder-level auto-sort in Documents: classify, route, extract, trigger actions, create records (e.g., invoices) | Enterprise Documents; AI app not required; regional availability not stated | AI-N06 |
| Document digitization (OCR + AI) | Reads vendor bills (optionally customer invoices/credit notes), creates/fills drafts; auto-post for selected vendors | Enterprise Accounting; IAP credits; Google Vision EU; files/extracted data kept 6 months then anonymized | AI-N07; S §6A.7.1 |
| AI in support workflows | Helpdesk agents grounded in knowledge sources; AI automations categorise/prioritise tickets; AI summary fields | Enterprise; global inference by inference | AI-N12 |
| AI live chat | Agent answers website visitors, qualifies, escalates, creates leads | Enterprise Custom plan; global inference | AI-N11 |
| AI voice transcription & summary | Transcribes meetings/dictation into records and Knowledge articles; summarizes; audio discarded | Provider/region not stated (SF-26); Enterprise | AI-N13 |
| AI email/text/image | Generative text in templates/editors; image generation from prompts | Enterprise by inference; sub-pages not reviewed in depth | AI-N14 |
| Website content generation | Generates website text by industry and language | Marginal to ERP UCs; Belgium/France processing; Arabic not verified | AI-N15 |
| Security & access | Groups/access rights with domains (20.0), field `groups`, company rules, multi-company; scoped expiring API keys; 2FA; OAuth/LDAP; MCP OAuth | Restricted-field explicit read raises access error; no general masking; no BYOK; no on-behalf-of for shared backend; superuser/`sudo()` bypass; record-rule doc inconsistency (AMB-10) | S §5.1.4 SEC-01–11 |
| Audit & history | `create_uid`/`write_uid`/dates; chatter field tracking; Accounting Audit Trail; Online admin activity logs; Odoo.sh audit logs; webhook call logging; agent conversations 30 days | No unified audit log of API reads or all writes; shared bot key attributes actions to bot | S §5.1.4 SEC-07/DAT-08 |
| Data access | `search_read`, `read`, `search`, `search_count`, `read_group`; domain filters; offset/limit/order; `fields_get`; `/doc`; UI export; backups; direct PostgreSQL on DS-3 | Offset pagination only; no native CDC/change feed/delete log; no DW/lake connector; no read replicas; direct DB bypasses ORM permissions | S §5.1.4 DAT-01–10 |
| Reporting | Graph/pivot views on reporting menus across apps; module reports | Descriptive only; no embedded predictive BI | S §5.1.4 AI-05 |
| Data Cleaning | Deduplication, recycle rules, text formatting | No data-quality scoring, lineage or catalogue | S §5.1.4 DAT-06; EVD-ODOO-060 |
| Localization | Egyptian localization `l10n_eg` and ETA e-invoicing `l10n_eg_edi_eta` | Arabic UI/AI support Insufficient Evidence (SF-22); EGP handling not separately evidenced | S §5.1.4 OPS-05 |
| Editions / plans / hosting | The survey compared Odoo Online, Odoo.sh and customer-operated deployments. The target requires managed hosting. | Verify API rights and extension support for the exact plan. Odoo Online restricts external API access to Custom and disallows custom modules. Historical DS-3 capabilities do not establish hosted access. | S §4.1, S §6A.1, [Odoo API](https://www.odoo.com/documentation/20.0/developer/reference/external_api.html), [hosting](https://www.odoo.com/documentation/20.0/administration/hosting.html) |
| Data protection | DS-1 HTTPS/TLS + AES-256 at rest (vendor keys); DS-3 customer-provided; field groups; payment tokenization delegated | DS-2 encryption IE; no BYOK; no masking/redaction; restricted-field API behaviour partly undocumented (T-11 not executed) | S §5.1.4 SEC-09/10; S §6A.3 |
| AI data handling | Ask AI/agents → Odoo IAP → OpenAI/Gemini; inference "global"; provider not storing/training; IAP temporary; conversations 30 days; OCR Google Vision EU (6 months retention); MCP to customer-chosen client | No customer-controlled endpoint/region for native AI in v20; v20 own-provider-key behaviour on Odoo.sh/on-prem unresolved (SF-25/A-05) | S §6A.7.1; S §6A.5 |

### 0.2 AI solutions common across modules

| Solution | Scope across modules | Status | Source |
|---|---|---|---|
| LLM ERP Copilot | Natural-language interface to ERP data/business state, summaries/trends, situation analysis, ML explanations, policies/procedures, recommendations, controlled workflows, prepare actions for approval | Proposal baseline (additional) | P §11; MC §4.8 |
| Unified RAG | One system for policies, SOPs, manuals, procurement/supplier guidelines, HR policies, operational procedures, product/service docs; PostgreSQL + pgvector | Proposal baseline (additional); Odoo native agent Sources RAG exists; permission-awareness of Sources is an open item in the survey (AMB-11) | P §12; MC §4.9; S AI-N02 |
| SHAP explainability | Per-prediction explanation framework for the 8 models; global/local/feature contributions/business narrative/evidence | Proposal baseline (additional) | P §7 |
| Smart Alerts | ML predictions + business rules; alert types mapped per module; pipeline Detection → Severity → Explanation → Evidence → Recommended Action → Notification → Audit Trail | Proposal baseline (additional); Odoo has rule/time automation and scheduled agents; no predictive alerting documented | P §8; S §5.1.4 AUT-01 |
| Human approval & audit | All sensitive/high-impact actions require human confirmation; immutable audit trail for significant AI/agent actions | Proposal baseline; Odoo native limits noted in `prd.md` §9 | P §19; S AUT-04/05/SEC-07 |
| Data foundation | Ingestion, Bronze, DQ, Standardization, Canonical Model, Curated, DW, versioned features | Proposal baseline (additional); Odoo has no native CDC/DW connector documented | P §20–§27; S SF-08/09 |
| Evaluation, MLOps, LLMOps | Metrics per component; dataset/experiment/model tracking; drift; prompt/latency/cost/retrieval/agent logs | Proposal baseline | P §15, §25–§26 |

### 0.3 Customization mechanisms common to modules

| Mechanism | What the corpus states | Constraint | Source |
|---|---|---|---|
| Customized Odoo ERP | *"Customized Odoo-based ERP system"* deliverable; Phase 2: Odoo configuration and customization, business workflow setup, required modules, ERP APIs, initial transactional data | Generic statement; no module feature list | P §33, §35 |
| Controlled API/tool layer | AI communicates with Odoo through controlled APIs/tools; LLM has no direct DB access; authorized tools only; scoped permissions | Required architectural principle | P §18, §13, §19 |
| Prediction/explanation write-back | External models read via JSON-2, write predictions to custom/Studio fields; chatter/activities/automation rules surface/reaction; no dedicated prediction/explanation UI component | DS-1: write-back targets need Studio custom fields (Custom plan), no custom Python modules; DS-2/DS-3 custom modules possible | S §5.1.4 AI-03/07/08; S §8 |
| Custom modules / controllers | `@route` controllers with auth types user/bearer/public/none; custom business methods (`action_*`) | DS-2/DS-3 only; DS-1 cannot add custom Python; custom code must be ported on upgrades | S §5.1.4 INT-01/AUT-03/OPS-04 |
| Approval rules | Studio approval rules on buttons (multi-step/conditional/exclusive); Approvals app | Enforcement on API/MCP calls unknown (T-06 step 4); auto-triggered agents bypass | S §5.1.4 AUT-05 |
| Audit logging | Audit fields/chatter/Accounting Audit Trail/platform logs + project audit logging system | No unified Odoo audit log of reads/all writes; shared bot attribution | S §5.1.4 SEC-07; P §19 |
| RBAC / data restrictions | Odoo groups, access-right domains, field groups, company rules; project RBAC across ERP and AI layers | Fine-grained AI service roles must be built from groups; shared backend needs per-user keys/OAuth for identity propagation | S §5.1.4 SEC-03/05; P §19 |

---

## 1. Sales

**Proposal scope (P §17; MC §3.2):** *Quotations, customer orders, sales workflows, sales performance information.*

### 1.1 Native Odoo capabilities / features

**Initial native workflow supplement (O1):** [Sales quotations and orders](https://www.odoo.com/documentation/20.0/applications/sales/sales/sales_quotations.html) — quote, accepted order confirmation, sales performance/status via permitted records; configured downstream invoicing/delivery. V2-SAL-01–03. Documentary reuse candidates only.

| Capability | What the corpus documents | Status / limitation | Source |
|---|---|---|---|
| Sales app | Odoo Sales is available in **Community and Enterprise** | Edition grid; no Sales-specific feature inventory in survey | S §4.1.2 (EVD-ODOO-002) |
| Generic ORM/JSON-2 access to sales | JSON-2 exposes public model methods across installed modules, e.g. `sale.order`; per-database `/doc`; `fields_get` | Custom plan on Odoo Online; RPC-style; AUP ~1 call/s; no custom endpoints on DS-1 | S §5.1.4 INT-01/02; EVD-ODOO-005/010/011/014 |
| Sales order business method | `sale.order/action_confirm` validates the order before confirming; one JSON-2 call = one SQL transaction; used in T-06 validation plan | **Not executed**; whether Studio approval rules gate API calls is unknown (AMB-12) | S §5.1.4 AUT-03; EVD-ODOO-008; S §9.2 T-06 |
| Automation, webhooks, approvals, AI agents | Generic Odoo automation rules, webhooks, Studio approval rules, AI agents with skills/tools/sources | Generic platform only; **no Sales-specific prebuilt agent or workflow** is documented; auto-triggered agents act without approval | S §5.1.4 AUT-01/02/05/06; AI-N02 |
| "Suggest quantities" from past sales | Purchase/Inventory "Suggest" computes average daily demand from validated deliveries (vendor-specific); MPS uses inputted sales forecasts | **Heuristic, not ML**; listed by survey to prevent duplication (AI-N16) | S §5.7.2 AI-N16; EVD-ODOO-065 |
| Reporting | Generic graph/pivot views on reporting menus; no Sales-specific report is described in the corpus | Descriptive only | S §5.1.4 AI-05 |


### 1.2 AI Solutions mapped to Sales

| Solution | Type / what it does for Sales | Status | Source |
|---|---|---|---|
| **Sales Demand Forecasting** (#1) | ML model (time series / regression) → future product demand | Proposal baseline; model definition/target open (OQ-02) | P §5 |
| **Customer Value / Sales Prediction** (#3) | ML model (regression) → expected customer value or sales | Proposal baseline; may differ from Revenue Forecasting (OQ-03) | P §5; MC §4.1 |
| **Customer Churn Prediction** (#2) | Classification → churn probability; derived: Customer Risk Score → Retention Priority → Recommended Action | Proposal baseline; shared with CRM | P §5–§6 |
| **Product / Customer Recommendation** (#8) | Recommendation/ranking → ranked recommendations | Proposal baseline | P §5 |
| **Sales / CRM Agent** | Customer opportunity management, churn intervention, sales analysis | Proposal baseline; 4–5 agents; which agents needed open (OQ-11) | P §13 |
| **Smart Alerts** | High customer churn probability; operational performance degradation | Proposal baseline | P §8 |
| **SHAP explanations** | Global/local/feature-contribution/business narrative for predictions; evidence for alerts/recommendations | Proposal baseline (additional) | P §7; S §8 |
| **Copilot + Unified RAG** | Ask about sales data/business state; summaries/trends; analyze situations; explain predictions; query policies/procedures and product/service documentation; recommendations; prepare actions for approval | Proposal baseline (additional); Odoo Ask AI/agents exist natively (Enterprise Custom plan) | P §11–§12; S §8; AI-N01/N02 |
| **Derived capability chain** | Demand Forecasting → Future Inventory Requirement → Replenishment Recommendation → Stockout Prevention | Proposal baseline | P §6 |


### 1.3 Customization business features (what the folder says to add/customize in Sales)

| Feature | What the folder states | Status | Source |
|---|---|---|---|
| Customized Odoo ERP (generic) | *"Customized Odoo-based ERP system"*; Phase 2: Odoo configuration and customization, business workflow setup, required modules, ERP APIs, initial transactional data | Generic statement; **no Sales-specific feature list** | P §33, §35 |
| Churn risk score / retention priority / recommended action | Derived capabilities of Customer Churn model | AI-derived; proposal baseline | P §6 |
| Prediction & explanation write-back / UI | External predictions written to custom/Studio fields; no dedicated prediction/explanation UI component; explanation display needs custom fields/views | AI-derived; DS-1 needs Studio fields (Custom plan); DS-2/DS-3 can use custom modules | S §5.1.4 AI-03/07/08; S §8 |
| Sales/CRM agent actions | Opportunity management, churn intervention, sales analysis; authorized tools only; human approval for sensitive operations; audit log | AI-derived; proposal baseline | P §13, §19 |
| Smart alerts | High churn probability alerts; actionable/traceable/owner | AI-derived; proposal baseline | P §8; MC §4.4 |

**Additional bucket — not stated in the extracted corpus (not a gap):** no additional non-AI Sales customization feature is listed.

### 1.4 Open points (from the corpus open-question register)

- Final model definitions/targets for demand forecasting and customer value (OQ-02, OQ-03); data/labels availability (OQ-08).
- Which sales workflows are mandatory for the first production release (OQ-07); Copilot tools/permissions (OQ-10); agent scope (OQ-11); actions requiring approval (OQ-12).
- Native Odoo Sales feature detail in the extracted corpus is limited to generic platform evidence (Sales app edition + `sale.order` API/business method); Sales-specific native features are not documented.

### 1.5 V2 requirement map and principal use case

**Main use case:** [MUC-SAL](prd.md#muc-sal) — canonical flow and expected outcome in PRD §6.1. The following domain mappings point to canonical behaviors and AC in PRD §§3,7–8; they do not create a second requirements specification.

| V2 ID | Relationship | Classification | Status | Source |
| --- | --- | --- | --- | --- |
| V2-SAL-01 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §1.1; O1; G N01 |
| V2-SAL-02 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §1.1; O1; G N01 |
| V2-SAL-03 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §1.1; S AI-05; G N01 |
| V2-SAL-04 | Primary domain | AI prediction | Proposal baseline; selection open | P §§5–6; M §§1.2,3.2; S UC-01; G A01 |
| V2-CRM-01 | Shared with CRM | Native function | Proposal baseline; selection open | P §17; M §2.1; O2; G N02 |
| V2-CRM-02 | Shared with CRM | Native function | Proposal baseline; selection open | P §17; M §2.1; O2; G N02 |
| V2-CRM-03 | Shared with CRM | AI prediction | Proposal baseline; selection open | P §§5–6; M §§1.2,2.2; S UC-02; G A02 |
| V2-CRM-04 | Shared with CRM | AI decision support | Proposal baseline; selection open | P §6; M §2.3; G A02 |
| V2-CRM-05 | Shared with CRM | AI prediction | Proposal baseline; selection open | P §5; MC §4.1; M §§1.2,2.2; S UC-03; G A03 |
| V2-CRM-06 | Shared with CRM | AI recommendation | Proposal baseline; selection open | P §5; M §§1.2,2.2; S UC-07; G A08 |
| V2-INV-01 | Shared with Inventory | Native function | Proposal baseline; selection open | P §17; M §3.1; O3; G N03 |
| V2-INV-03 | Shared with Inventory | AI prediction | Proposal baseline; selection open | P §§5–6; M §3.2; S UC-04; G A04 |
| V2-INV-04 | Shared with Inventory | AI decision support | Proposal baseline; selection open | P §6; M §3.3; G A01,A04 |
| V2-FIN-01 | Shared with Finance | Native function | Proposal baseline; selection open | P §17; M §5.1; O5; G N05 |
| V2-LOG-01 | Shared with Logistics | Native function | Proposal baseline; selection open | P §17; M §8; O7,O8; G N08 |
| V2-SAL-05 | Primary domain | AI agent | Proposal baseline; selection open | P §13; MC §4.10; M §§1–2; S UC-12; G A26 |

**Related shared records (conditional on selection):** V2-SH-01, V2-SH-02, V2-SH-03, V2-SH-04, V2-SH-05, V2-SH-06, V2-SH-07, V2-SH-08, V2-SH-09, V2-DATA-01, V2-DATA-02, V2-DATA-03, V2-DATA-04, V2-DATA-05, V2-DATA-06, V2-DATA-07, V2-GOV-01, V2-GOV-02, V2-GOV-03, V2-GOV-04, V2-GOV-05, V2-GOV-06, V2-OPS-01, V2-OPS-02, V2-RD-03, V2-VAL-01, V2-VAL-02, V2-VAL-03, V2-QUAL-01. Shared governance, data and validation are not dedicated Sales features. Research/validation records are not live product requirements.


---

## 2. CRM

**Proposal scope (P §17; MC §3.2):** *Customer management, opportunities, activities, interaction history.*

### 2.1 Native Odoo capabilities / features

**Initial native workflow supplement (O2):** [CRM](https://www.odoo.com/documentation/20.0/applications/sales/crm.html) — customer/opportunity pipeline and activity/history; the documented native lead scoring concerns conversion, not churn. V2-CRM-01–02.

| Capability | What the corpus documents | Status / limitation | Source |
|---|---|---|---|
| CRM app | Available in **Community and Enterprise** | Edition grid | S §4.1.2 (EVD-ODOO-002) |
| **Predictive lead scoring** (native ML) | Naive Bayes ML model on historical won/lost CRM data; always active; configurable variables (state, country, phone/email quality, source, language, tags; stage and team always used; start date); probability shown on the opportunity and auto-updated; manual override with revert; rule-based lead assignment can use probability; runs in-database (no external AI service) | **Community & Enterprise**; High confidence; **no per-prediction factor explanation** documented; predicts lead conversion, **not** churn | S §5.7.2 AI-N10; EVD-ODOO-043/044; S §5.1.4 AI-02/AI-04 |
| **AI live chat agent** | Answers website visitors, qualifies, escalates, creates leads; agent takes priority over chatbot on the same channel | Enterprise AI app + Live Chat; Custom plan; IAP global inference | S §5.7.2 AI-N11; EVD-ODOO-076 |
| Generic AI agents / AI fields | Configurable agents with instructions/skills/tools/sources/triggers; AI fields generated from record context | Enterprise Custom plan; no CRM-specific prebuilt agent documented | S §5.7.2 AI-N02/N05 |
| Generic automation/approvals/webhooks | Automation rules, Studio approval rules, webhooks, JSON-2 | Generic platform | S §5.1.4 AUT-01/02/05; INT-01/02 |
| Descriptive churn reporting | Subscription reports filter/group by state incl. "Churned" | **Descriptive, not predictive**; not CRM churn prediction | EVD-ODOO-069; S §7.4 UC-02 |
| Reporting | Generic graph/pivot views | Descriptive | S §5.1.4 AI-05 |


### 2.2 AI Solutions mapped to CRM

| Solution | Type / what it does for CRM | Status | Source |
|---|---|---|---|
| **Customer Churn Prediction** (#2) | Classification → churn probability; derived: Customer Risk Score → Retention Priority → Recommended Action | Proposal baseline (additional) | P §5–§6 |
| **Customer Value / Sales Prediction** (#3) | Regression → expected customer value or sales | Proposal baseline | P §5 |
| **Product / Customer Recommendation** (#8) | Ranking → ranked recommendations | Proposal baseline | P §5 |
| **Sales / CRM Agent** | Customer opportunity management, churn intervention, sales analysis | Proposal baseline | P §13 |
| **Smart Alerts** | High customer churn probability | Proposal baseline | P §8 |
| **SHAP explanations** | Explain churn/value predictions in business language; global/local/feature contributions | Proposal baseline (additional) | P §7; S §8 |
| **Copilot + RAG** | Customer/opportunity analysis, policy and procedure Q&A, recommendations, prepare CRM actions | Proposal baseline (additional) | P §11–§12; S §8 |


### 2.3 Customization business features (what the folder says to add/customize in CRM)

| Feature | What the folder states | Status | Source |
|---|---|---|---|
| Churn risk score / retention priority / recommended action | Derived capabilities of Customer Churn model | AI-derived; proposal baseline | P §6 |
| Prediction & explanation write-back / UI | Write predictions/explanations to custom/Studio fields; custom fields/views for explanation display | AI-derived; DS-1 Studio fields; DS-2/DS-3 custom modules | S §5.1.4 AI-08; S §8 |
| Sales/CRM agent actions | Churn intervention, opportunity management, sales analysis; approval + audit for sensitive actions | AI-derived; proposal baseline | P §13, §19 |
| Churn alerts | High churn probability alert with explanation/evidence/recommended action | AI-derived; proposal baseline | P §8; MC §4.4 |

**Additional bucket — not stated in the extracted corpus (not a gap):** no additional non-AI CRM customization feature is listed.

### 2.4 Open points (from the corpus open-question register)

- Churn vs lead-scoring overlap/definition (OQ-02); customer value vs revenue forecasting (OQ-03); data/labels (OQ-08).
- Copilot tools/permissions (OQ-10); agent scope (OQ-11); actions requiring approval (OQ-12).
- Permission-awareness of agent Sources is an open item in the survey (AMB-11).

### 2.5 V2 requirement map and principal use case

**Main use case:** [MUC-CRM](prd.md#muc-crm) — canonical flow and expected outcome in PRD §6.2. The following domain mappings point to canonical behaviors and AC in PRD §§3,7–8; they do not create a second requirements specification.

| V2 ID | Relationship | Classification | Status | Source |
| --- | --- | --- | --- | --- |
| V2-CRM-01 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §2.1; O2; G N02 |
| V2-CRM-02 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §2.1; O2; G N02 |
| V2-CRM-03 | Primary domain | AI prediction | Proposal baseline; selection open | P §§5–6; M §§1.2,2.2; S UC-02; G A02 |
| V2-CRM-04 | Primary domain | AI decision support | Proposal baseline; selection open | P §6; M §2.3; G A02 |
| V2-CRM-05 | Primary domain | AI prediction | Proposal baseline; selection open | P §5; MC §4.1; M §§1.2,2.2; S UC-03; G A03 |
| V2-CRM-06 | Primary domain | AI recommendation | Proposal baseline; selection open | P §5; M §§1.2,2.2; S UC-07; G A08 |
| V2-SAL-05 | Shared with Sales | AI agent | Proposal baseline; selection open | P §13; MC §4.10; M §§1–2; S UC-12; G A26 |

**Related shared records (conditional on selection):** V2-SH-01, V2-SH-02, V2-SH-03, V2-SH-04, V2-SH-05, V2-SH-06, V2-SH-07, V2-SH-08, V2-SH-09, V2-DATA-01, V2-DATA-02, V2-DATA-03, V2-DATA-04, V2-DATA-05, V2-DATA-06, V2-DATA-07, V2-GOV-01, V2-GOV-02, V2-GOV-03, V2-GOV-04, V2-GOV-05, V2-GOV-06, V2-OPS-01, V2-OPS-02, V2-RD-03, V2-VAL-01, V2-VAL-02, V2-VAL-03, V2-QUAL-01. Shared governance, data and validation are not dedicated CRM features. Research/validation records are not live product requirements.


---

## 3. Inventory

**Proposal scope (P §17; MC §3.2):** *Products, stock levels, stock movements, inventory operations.*

### 3.1 Native Odoo capabilities / features

**Initial native workflow supplement (O3):** [Inventory/WMS](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/inventory.html) and native reordering — product stock, movements and replenishment review. V2-INV-01–02; projected stock is not stockout probability.

| Capability | What the corpus documents | Status / limitation | Source |
|---|---|---|---|
| Inventory app | Available in **Community and Enterprise** | Edition grid | S §4.1.2 (EVD-ODOO-002) |
| Replenishment rules | Reordering rules (auto/manual), MTO, MPS based on inputted sales forecasts, and "Suggest quantities" based on past sales; Suggest computes average daily demand from validated deliveries (vendor-specific) | **Heuristic, not ML** (AI-N16); Community & Enterprise | S §5.7.2 AI-N16; EVD-ODOO-065 |
| Forecasted stock report | Real-time projected stock levels for storable products from planned moves (sales, manufacturing, replenishment) | Deterministic; **not ML** (AI-N16) | EVD-ODOO-066 |
| Generic automation / approvals / agents | Automation rules, approvals, AI agents, MCP tools | Generic platform; no Inventory-specific prebuilt agent documented | S §5.1.4 AUT-01/05/06; AI-N02 |
| Reporting | Generic graph/pivot views; forecasted stock report | Descriptive | S §5.1.4 AI-05 |


### 3.2 AI Solutions mapped to Inventory

| Solution | Type / what it does for Inventory | Status | Source |
|---|---|---|---|
| **Inventory Stockout Risk** (#4) | Classification → stockout probability; derived: Inventory Risk → Replenishment Priority → Purchase Recommendation | Proposal baseline (additional) | P §5–§6 |
| **Sales Demand Forecasting** (#1) | Time series/regression → future product demand; derived: Future Inventory Requirement → Replenishment Recommendation → Stockout Prevention | Proposal baseline | P §5–§6 |
| **Optimization — Inventory Replenishment** | Determine optimal order quantities subject to cost and capacity constraints; cycle: prediction → optimization/recommendation → human approval → ERP execution | Proposal baseline; not a major research focus | P §10; MC §4.7 |
| **Inventory Agent** | Stock monitoring, replenishment recommendations, warehouse coordination | Proposal baseline; agent count/scope open (OQ-11) | P §13 |
| **Smart Alerts** | High inventory stockout probability; operational performance degradation | Proposal baseline | P §8 |
| **SHAP explanations** | Explain stockout-risk predictions (survey uses stockout as an example) | Proposal baseline (additional) | P §7; S §8 |
| **Copilot + RAG** | Stock/business-state questions (survey stockout example: Copilot → authorized ERP tool → inventory data → stockout model → SHAP explanation); operational procedures | Proposal baseline | P §11; P p11; S §8 |


### 3.3 Customization business features (what the folder says to add/customize in Inventory)

| Feature | What the folder states | Status | Source |
|---|---|---|---|
| Stockout risk score / inventory risk / replenishment priority / purchase recommendation | Derived capabilities of Stockout model and Demand Forecasting | AI-derived; proposal baseline | P §6 |
| Replenishment optimization | Optimal order quantities under cost and capacity constraints; human approval before execution | AI-derived; proposal baseline | P §10 |
| Inventory agent actions | Stock monitoring, replenishment recommendations, warehouse coordination; authorized tools, approval, audit | AI-derived; proposal baseline | P §13, §19 |
| Prediction & explanation write-back / UI | Custom/Studio fields + custom views for risk score/explanations | AI-derived; DS constraints as §0.3 | S §5.1.4 AI-08; S §8 |

**Additional bucket — not stated in the extracted corpus (not a gap):** no additional non-AI Inventory customization feature is listed.

### 3.4 Open points (from the corpus open-question register)

- Model target/label definitions (OQ-02); data availability: stock levels, movements, sales demand, procurement, replenishment history (S §3.4 UC-04); OQ-08.
- Which workflows are mandatory for the first production release (OQ-07); agent scope (OQ-11); approval list (OQ-12).

### 3.5 V2 requirement map and principal use case

**Main use case:** [MUC-INV](prd.md#muc-inv) — canonical flow and expected outcome in PRD §6.3. The following domain mappings point to canonical behaviors and AC in PRD §§3,7–8; they do not create a second requirements specification.

| V2 ID | Relationship | Classification | Status | Source |
| --- | --- | --- | --- | --- |
| V2-SAL-02 | Shared with Sales | Native function | Proposal baseline; selection open | P §17; M §1.1; O1; G N01 |
| V2-SAL-04 | Shared with Sales | AI prediction | Proposal baseline; selection open | P §§5–6; M §§1.2,3.2; S UC-01; G A01 |
| V2-INV-01 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §3.1; O3; G N03 |
| V2-INV-02 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §3.1; S AI-N16; G N03 |
| V2-INV-03 | Primary domain | AI prediction | Proposal baseline; selection open | P §§5–6; M §3.2; S UC-04; G A04 |
| V2-INV-04 | Primary domain | AI decision support | Proposal baseline; selection open | P §6; M §3.3; G A01,A04 |
| V2-INV-05 | Primary domain | AI optimization | Proposal baseline; selection open | P §10; MC §4.7; M §3.2; S UC-23; G A20 |
| V2-PUR-01 | Shared with Procurement | Native function | Proposal baseline; selection open | P §17; M §4.1; O4; G N04 |
| V2-PUR-02 | Shared with Procurement | Native function | Proposal baseline; selection open | P §17; M §4.1; O4; G N04 |
| V2-PUR-03 | Shared with Procurement | AI prediction | Proposal baseline; selection open | P §§5–6; M §4.2; S UC-05; G A05 |
| V2-PUR-04 | Shared with Procurement | AI decision support | Proposal baseline; selection open | P §6; M §4.3; G A05 |
| V2-PUR-05 | Shared with Procurement | AI optimization | Proposal baseline; selection open | P §10; M §4.2; S UC-23; G A21 |
| V2-WHS-01 | Shared with Warehouse | Native function | Proposal baseline; selection open | P §17; M §7; O3,O7; G N07 |
| V2-WHS-02 | Shared with Warehouse | Native function | Proposal baseline; selection open | P §17; M §7; O7; G N07 |
| V2-LOG-01 | Shared with Logistics | Native function | Proposal baseline; selection open | P §17; M §8; O7,O8; G N08 |
| V2-INV-06 | Primary domain | AI agent | Proposal baseline; selection open | P §13; MC §4.10; M §§3,7; S UC-11; G A27 |

**Related shared records (conditional on selection):** V2-SH-01, V2-SH-02, V2-SH-03, V2-SH-04, V2-SH-05, V2-SH-06, V2-SH-07, V2-SH-08, V2-SH-09, V2-DATA-01, V2-DATA-02, V2-DATA-03, V2-DATA-04, V2-DATA-05, V2-DATA-06, V2-DATA-07, V2-GOV-01, V2-GOV-02, V2-GOV-03, V2-GOV-04, V2-GOV-05, V2-GOV-06, V2-OPS-01, V2-OPS-02, V2-RD-03, V2-VAL-01, V2-VAL-02, V2-VAL-03, V2-QUAL-01. Shared governance, data and validation are not dedicated Inventory features. Research/validation records are not live product requirements.


---

## 4. Procurement

**Proposal scope (P §17; MC §3.2):** *Suppliers, purchase orders, procurement workflows, supplier information.*

### 4.1 Native Odoo capabilities / features

**Initial native workflow supplement (O4):** [Purchase](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/purchase.html) — supplier information, RFQs/POs, purchase workflow and reports. V2-PUR-01–02.

| Capability | What the corpus documents | Status / limitation | Source |
|---|---|---|---|
| Purchase app | Available in **Community and Enterprise** | Edition grid | S §4.1.2 (EVD-ODOO-002) |
| Purchase "Suggest quantities" | Suggests purchase quantities from historical average demand (vendor-specific); heuristic | **Heuristic, not ML** (AI-N16) | S §5.7.2 AI-N16; EVD-ODOO-065 |
| Purchase Analysis report | Measures Days to Confirm and Days to Receive; documented use case comparing vendor delivery times | Descriptive analytics | S §5.1.4 AI-05; EVD-ODOO-068 |
| Generic automation / approvals / agents / webhooks | Automation rules, Studio approvals, webhooks, AI agents, MCP Create/Update tools | Generic; **no Procurement-specific prebuilt agent** documented; ACL checked on CRUD only; AI server actions do not enforce business rules | S §5.1.4 AUT-01/02/05/06; AUT-04 |
| Rule-based duplicate detection & audit trail (Accounting) | Accounting duplicate detection (red/yellow warnings) and audit trail are documented rule-based mechanisms | Rule-based only; ML anomaly component not documented; **not a Procurement-specific native feature** | S §5.7.2 AI-N08; EVD-ODOO-054 |


### 4.2 AI Solutions mapped to Procurement

| Solution | Type / what it does for Procurement | Status | Source |
|---|---|---|---|
| **Supplier Risk Prediction** (#5) | Classification → supplier risk score/category; derived: Supplier Ranking → Procurement Risk → Supplier Recommendation | Proposal baseline (additional) | P §5–§6 |
| **GNN Supplier Risk R&D** | Graph over Suppliers, Products, Purchase Orders, Transactions, Warehouses; compare against non-graph baselines; no presupposed superiority | Proposal baseline / R&D; **no novelty claim** (additional) | P §9.1; S §8 |
| **Transaction Anomaly Detection** (#7) + **Neuro-Symbolic R&D** | ML anomaly score + symbolic business rules; procurement process anomalies alert; ML-only vs rule-only vs combined comparison | Proposal baseline / R&D (additional) | P §5, §8, §9.2; S §8 |
| **Optimization — Order Allocation** | Allocate orders across suppliers to minimize risk and cost | Proposal baseline | P §10 |
| **Procurement Agent** | Supplier selection, purchase order preparation, procurement risk management | Proposal baseline; human approval for sensitive operations | P §13 |
| **Smart Alerts** | Increasing supplier risk score; procurement process anomalies | Proposal baseline | P §8 |
| **Unified RAG** | Procurement and supplier guidelines are in the RAG corpus | Proposal baseline | P §12 |
| **SHAP explanations** | Explain supplier-risk and anomaly outputs; evidence for alerts/recommendations | Proposal baseline (additional) | P §7 |


### 4.3 Customization business features (what the folder says to add/customize in Procurement)

| Feature | What the folder states | Status | Source |
|---|---|---|---|
| Supplier risk score/category, supplier ranking, procurement risk, supplier recommendation | Derived capabilities of Supplier Risk model | AI-derived; proposal baseline | P §6 |
| Supplier risk & procurement anomaly alerts | Increasing supplier risk score; procurement process anomalies; actionable/traceable/owner | AI-derived; proposal baseline | P §8; MC §4.4 |
| Purchase order preparation for approval | Procurement Agent prepares POs; human approval required for sensitive operations; audit log | AI-derived; proposal baseline | P §13, §19 |
| Order allocation optimization | Allocate orders across suppliers to minimize risk and cost; human approval | AI-derived; proposal baseline | P §10 |
| Prediction & explanation write-back / UI | Custom/Studio fields + views; agent tools exposed via server actions/MCP | AI-derived; DS constraints as §0.3 | S §5.1.4 AI-08; S §8 |

**Additional bucket — not stated in the extracted corpus (not a gap):** no additional non-AI Procurement customization feature is listed.

### 4.4 Open points (from the corpus open-question register)

- Supplier-risk target/label definition and data availability: supplier records, products, purchase orders, transactions, delivery/quality history, graph-extractable relationships (OQ-02, OQ-08; S §3.4 UC-05/17).
- GNN feasibility depends on relational data volume/quality; **no novelty claim**; exploratory (S §8).
- Agent scope/tools (OQ-10, OQ-11); approval list (OQ-12).

### 4.5 V2 requirement map and principal use case

**Main use case:** [MUC-PUR](prd.md#muc-pur) — canonical flow and expected outcome in PRD §6.4. The following domain mappings point to canonical behaviors and AC in PRD §§3,7–8; they do not create a second requirements specification.

| V2 ID | Relationship | Classification | Status | Source |
| --- | --- | --- | --- | --- |
| V2-INV-01 | Shared with Inventory | Native function | Proposal baseline; selection open | P §17; M §3.1; O3; G N03 |
| V2-INV-02 | Shared with Inventory | Native function | Proposal baseline; selection open | P §17; M §3.1; S AI-N16; G N03 |
| V2-INV-03 | Shared with Inventory | AI prediction | Proposal baseline; selection open | P §§5–6; M §3.2; S UC-04; G A04 |
| V2-INV-04 | Shared with Inventory | AI decision support | Proposal baseline; selection open | P §6; M §3.3; G A01,A04 |
| V2-INV-05 | Shared with Inventory | AI optimization | Proposal baseline; selection open | P §10; MC §4.7; M §3.2; S UC-23; G A20 |
| V2-PUR-01 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §4.1; O4; G N04 |
| V2-PUR-02 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §4.1; O4; G N04 |
| V2-PUR-03 | Primary domain | AI prediction | Proposal baseline; selection open | P §§5–6; M §4.2; S UC-05; G A05 |
| V2-PUR-04 | Primary domain | AI decision support | Proposal baseline; selection open | P §6; M §4.3; G A05 |
| V2-PUR-05 | Primary domain | AI optimization | Proposal baseline; selection open | P §10; M §4.2; S UC-23; G A21 |
| V2-FIN-01 | Shared with Finance | Native function | Proposal baseline; selection open | P §17; M §5.1; O5; G N05 |
| V2-FIN-06 | Shared with Finance | AI detection | Proposal baseline; selection open | P §5; M §§4.2,5.2; S UC-18; G A07 |
| V2-WHS-02 | Shared with Warehouse | Native function | Proposal baseline; selection open | P §17; M §7; O7; G N07 |
| V2-PUR-06 | Primary domain | AI agent | Proposal baseline; selection open | P §13; MC §4.10; M §4; S UC-10; G A28 |
| V2-RD-01 | Primary domain | Research objective | Research candidate; selection open | P §9.1; MC §4.5; S UC-17; G A18 |
| V2-RD-02 | Primary domain | Research objective | Research candidate; selection open | P §9.2; MC §4.6; S UC-18; G A19 |

**Related shared records (conditional on selection):** V2-SH-01, V2-SH-02, V2-SH-03, V2-SH-04, V2-SH-05, V2-SH-06, V2-SH-07, V2-SH-08, V2-SH-09, V2-DATA-01, V2-DATA-02, V2-DATA-03, V2-DATA-04, V2-DATA-05, V2-DATA-06, V2-DATA-07, V2-GOV-01, V2-GOV-02, V2-GOV-03, V2-GOV-04, V2-GOV-05, V2-GOV-06, V2-OPS-01, V2-OPS-02, V2-RD-03, V2-VAL-01, V2-VAL-02, V2-VAL-03, V2-QUAL-01. Shared governance, data and validation are not dedicated Procurement features. Research/validation records are not live product requirements.


---

## 5. Finance

**Proposal scope (P §17; MC §3.2):** *Invoices, payments, financial transactions, financial KPIs.*

> **Edition note:** Odoo **Accounting (full) is Enterprise-only** per the editions grid; **Invoicing** is in both Community and Enterprise (S §4.1.2). The survey's evaluated configuration is Odoo 20.0 Enterprise, Custom plan.

### 5.1 Native Odoo capabilities / features

**Initial native workflow supplement (O5):** [Accounting and Invoicing](https://www.odoo.com/documentation/20.0/applications/finance/accounting/getting_started/main_concept.html) — invoice/bill, payment and reporting workflow subject to edition/configuration. V2-FIN-01–03; KPI definitions open.

| Capability | What the corpus documents | Status / limitation | Source |
|---|---|---|---|
| **AI-powered financial insights** (20.0) | Ask the AI assistant for insights into company finances *"based solely on the accounting data in your database"* | Enterprise; global inference (by inference); IAP; **release-note level detail only**, Medium confidence | S §5.7.2 AI-N09; EVD-ODOO-016 |
| **Bill line prediction & improved duplicate detection** (20.0 release notes) | When encoding a bill, Odoo suggests product, account, tax, analytic distribution and vehicle from bill history and label; duplicate detection shows red warnings (highly likely duplicates) and yellow warnings (potential duplicates) | Enterprise Accounting; **algorithm, explainability and accuracy not documented; not described as AI/ML**; "best matches" suggests history matching (Inferred); Medium confidence | S §5.7.2 AI-N08; EVD-ODOO-017 |
| **Document digitization (OCR + AI)** | Reads vendor bills (optionally customer invoices/credit notes if configured) uploaded manually or via journal email alias; creates/fills draft records automatically or on demand; vendor bills can be auto-posted for selected vendors | Enterprise Accounting + IAP credits; Google Vision EU-restricted; files and extracted data kept **6 months** for service improvement then anonymized | S §5.7.2 AI-N07; EVD-ODOO-079/034; S §6A.7.1 |
| **Accounting Audit Trail** | Tracks changes to accounting-relevant fields (date/time, user, change type, old and new values); optional **Restrictive Audit Trail** prevents deletion of tracked records (cancel/archive only) | Enterprise Accounting; High confidence | S §5.1.4 DAT-08/SEC-07; EVD-ODOO-054 |
| **Payment follow-up** | Identifies late payments and schedules reminders by overdue days via email/WhatsApp/SMS/post | Rule-based automation; Community/Enterprise Accounting | EVD-ODOO-070; S §5.1.4 AUT-01 |
| **Egypt localization / ETA e-invoicing** | `l10n_eg` and `l10n_eg_edi_eta` (Egyptian Tax Authority e-invoicing; ETA portal API credentials configured in Accounting settings) | Enterprise Accounting; since 15.0 | EVD-ODOO-061; S §5.1.4 OPS-05 |
| Generic AI agents / server actions / AI fields | Agents, AI server actions, AI fields, approvals, automation rules | Generic; AI server actions **do not enforce business rules** (tool must contain checks); auto-triggered agents act without approval | S §5.1.4 AUT-04/06; AI-N02/N03/N05 |
| Reporting | Generic graph/pivot views; financial insights; no predictive BI documented | Descriptive | S §5.1.4 AI-05 |


### 5.2 AI Solutions mapped to Finance

| Solution | Type / what it does for Finance | Status | Source |
|---|---|---|---|
| **Payment / Financial Risk Prediction** (#6) | Classification → payment-risk probability; derived: Customer / Transaction Risk → Collection Priority → Financial Decision Support | Proposal baseline (additional); label definition open (OQ-04) | P §5–§6; MC §4.1 |
| **Transaction Anomaly Detection** (#7) + **Neuro-Symbolic R&D** | Anomaly score; ML detection + symbolic business rules + fusion; compare ML-only vs rule-only vs combined (detection quality, false-positive rate, robustness, explainability, business-rule compliance) | Proposal baseline / R&D (additional) | P §5, §9.2; S §8 |
| **Finance / Operations Agent** | Invoice processing, payment-risk monitoring, financial reporting | Proposal baseline; human approval for sensitive operations; audit | P §13, §19 |
| **Smart Alerts** | Unusual or anomalous transactions; financial credit or payment risk | Proposal baseline | P §8 |
| **Optimization — Resource Allocation** | Assign resources across competing operational needs | Proposal baseline; generic, not finance-specific | P §10 |
| **SHAP explanations** | Explain payment-risk/anomaly predictions; evidence for alerts | Proposal baseline (additional) | P §7 |
| **Copilot + Unified RAG** | Financial Q&A, summaries/trends, explain predictions, policies/procedures, prepare finance actions for approval; RAG corpus includes policies/SOPs | Proposal baseline (additional) | P §11–§12; S §8 |


### 5.3 Customization business features (what the folder says to add/customize in Finance)

| Feature | What the folder states | Status | Source |
|---|---|---|---|
| Payment risk score / collection priority / financial decision support | Derived capabilities of Financial Risk model | AI-derived; proposal baseline | P §6 |
| Anomaly alerts with business-rule validation | Unusual/anomalous transactions; financial credit or payment risk; rules + ML | AI-derived; proposal baseline | P §8; P §9.2 |
| Invoice processing agent | Finance/Operations Agent handles invoice processing, payment-risk monitoring, financial reporting; human approval; audit | AI-derived; proposal baseline | P §13, §19 |
| Financial KPIs | Listed as part of Finance scope (*"financial KPIs"*) | **Mention only — no KPI definitions/targets** | P §17 |
| Prediction & explanation write-back / UI | Custom/Studio fields + views; approval rules; audit trail | AI-derived; DS constraints as §0.3 | S §5.1.4 AI-08; S §8 |

**Additional bucket — not stated in the extracted corpus (not a gap):** no additional non-AI Finance customization feature is listed.

### 5.4 Open points (from the corpus open-question register)

- Define Payment / Financial Risk vs Payment Delay (OQ-04); final model targets (OQ-02); data availability: invoices, payment records, transaction history, customer/supplier relationships (OQ-08; S §3.4 UC-06).
- Edition constraint: Accounting (full) Enterprise-only; Invoicing in both editions (S §4.1.2).
- Which finance actions require mandatory human approval (OQ-12); agent tools/permissions (OQ-10).

### 5.5 V2 requirement map and principal use case

**Main use case:** [MUC-FIN](prd.md#muc-fin) — canonical flow and expected outcome in PRD §6.5. The following domain mappings point to canonical behaviors and AC in PRD §§3,7–8; they do not create a second requirements specification.

| V2 ID | Relationship | Classification | Status | Source |
| --- | --- | --- | --- | --- |
| V2-SAL-02 | Shared with Sales | Native function | Proposal baseline; selection open | P §17; M §1.1; O1; G N01 |
| V2-PUR-01 | Shared with Procurement | Native function | Proposal baseline; selection open | P §17; M §4.1; O4; G N04 |
| V2-PUR-02 | Shared with Procurement | Native function | Proposal baseline; selection open | P §17; M §4.1; O4; G N04 |
| V2-FIN-01 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §5.1; O5; G N05 |
| V2-FIN-02 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §5.1; O5; G N05 |
| V2-FIN-03 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §5.3; O5; G N05 |
| V2-FIN-04 | Primary domain | AI prediction | Proposal baseline; selection open | P §§5–6; MC §4.1; M §5.2; S UC-06; G A06 |
| V2-FIN-05 | Primary domain | AI decision support | Proposal baseline; selection open | P §6; M §5.3; G A06 |
| V2-FIN-06 | Primary domain | AI detection | Proposal baseline; selection open | P §5; M §§4.2,5.2; S UC-18; G A07 |
| V2-FIN-07 | Primary domain | AI agent | Proposal baseline; selection open | P §13; MC §4.10; M §5; S UC-13; G A29 |
| V2-RD-02 | Shared with Procurement | Research objective | Research candidate; selection open | P §9.2; MC §4.6; S UC-18; G A19 |

**Related shared records (conditional on selection):** V2-SH-01, V2-SH-02, V2-SH-03, V2-SH-04, V2-SH-05, V2-SH-06, V2-SH-07, V2-SH-08, V2-SH-09, V2-DATA-01, V2-DATA-02, V2-DATA-03, V2-DATA-04, V2-DATA-05, V2-DATA-06, V2-DATA-07, V2-GOV-01, V2-GOV-02, V2-GOV-03, V2-GOV-04, V2-GOV-05, V2-GOV-06, V2-OPS-01, V2-OPS-02, V2-RD-03, V2-VAL-01, V2-VAL-02, V2-VAL-03, V2-QUAL-01. Shared governance, data and validation are not dedicated Finance features. Research/validation records are not live product requirements.


---

## 6. HR

**Proposal scope (P §17; MC §3.2):** *Employees, relevant HR operations.*

### 6.1 Native Odoo capabilities / features

The original corpus lacked HR-specific native feature detail. The following initial native base is documented externally (O6/O6a); installed apps, permission settings and HR depth are unverified.

| Native capability | Behavior / fit | Official source |
|---|---|---|
| Employees records | View, create and maintain authorized employee details and work information; aligns with P §17. Reuse candidate V2-HR-01. | [New employees](https://www.odoo.com/documentation/20.0/applications/hr/employees/new_employee.html) |
| Working schedules | Configure working hours/calendar where relevant; contextual native feature, not an approved separate project requirement. | O6 |
| Attendance | Record attendance if the app and configuration are selected; no attendance/payroll/recruitment commitment or HR-specific AI. | [Attendances](https://www.odoo.com/documentation/20.0/developer/reference/standard_modules/hr/hr_attendance.html) |

### 6.2 AI Solutions mapped to HR

| Solution | What the corpus states for HR | Status | Source |
|---|---|---|---|
| **Unified RAG — HR policies** | HR policies are listed among the RAG document corpus categories | Proposal baseline; corpus documents/owners open (OQ-13) | P §12; MC §4.9 |
| **Copilot / document-grounded Q&A** | Query company policies and procedures; survey UC-15 Policy and SOP Question Answering and UC-16 Document-Grounded Business Assistance (context) | Proposal baseline (additional); Odoo agent Sources RAG exists; permission-awareness of Sources is an open item (AMB-11) | P §11; S §7.4 UC-15/16 |
| ML models | Not stated for HR in the proposal's eight models or derived capabilities | Not stated in corpus | P §5–§6 |
| Agents | Not stated for HR among the 4–5 agents (Procurement, Inventory, Sales/CRM, Finance/Operations, Logistics) | Not stated in corpus | P §13 |
| Alerts / optimization | Not stated for HR in the alert types or optimization domains (Resource Allocation is generic, not HR-specific) | Not stated in corpus | P §8, §10 |


### 6.3 Customization business features (what the folder says to add/customize in HR)

**Additional bucket — not stated in the extracted corpus (not a gap).** Only the scope line *"Employees, relevant HR operations"* (P §17) and the presence of HR policies in the RAG corpus (P §12) are stated.

### 6.4 Open points

- Initial HR native base documented externally above; target edition/configuration, practical validation and exact project workflow depth remain open (OQ-05/06/07).
- RAG corpus: which HR policy documents, owners, access restrictions (OQ-13).
- Which HR workflows and permissions are required in the first production release (OQ-07).

### 6.5 V2 requirement map and principal use case

**Main use case:** [MUC-HR](prd.md#muc-hr) — canonical flow and expected outcome in PRD §6.6. The following domain mappings point to canonical behaviors and AC in PRD §§3,7–8; they do not create a second requirements specification.

| V2 ID | Relationship | Classification | Status | Source |
| --- | --- | --- | --- | --- |
| V2-HR-01 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §6; O6; G N06 |

**Related shared records (conditional on selection):** V2-SH-01, V2-SH-02, V2-SH-05, V2-SH-06, V2-SH-07, V2-SH-08, V2-DATA-01, V2-DATA-02, V2-DATA-03, V2-DATA-04, V2-DATA-05, V2-DATA-06, V2-DATA-07, V2-GOV-01, V2-GOV-02, V2-GOV-03, V2-GOV-04, V2-GOV-05, V2-GOV-06, V2-OPS-01, V2-OPS-02, V2-RD-03, V2-VAL-01, V2-VAL-02, V2-VAL-03, V2-QUAL-01. Shared governance, data and validation are not dedicated HR features. Research/validation records are not live product requirements.


---

## 7. Warehouse

**Proposal scope (P §17; MC §3.2):** *Warehouse organization, stock movement, warehouse operations.*

### 7.1 Native Odoo capabilities / features

The original corpus lacked warehouse-specific native feature detail. Odoo Inventory/WMS documents these capabilities; Warehouse remains a business domain, not necessarily a separate application or duplicate stock database. Target workflow boundaries are open.

| Native capability | Behavior / fit | Official source |
|---|---|---|
| Warehouses and stock locations | Configure warehouses/locations and identify where stock is held; reuse candidate V2-WHS-01. | [Warehouses](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/create_a_second_warehouse.html) |
| Receipts, internal transfers, delivery-related movements | Selected native stock movement workflow records from/to location, quantity and state; reuse candidate V2-WHS-02. Do not prescribe number of steps. | [Inventory/WMS](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/inventory.html); [receipt/delivery](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_delivery_one_step.html) |

### 7.2 AI Solutions mapped to Warehouse

| Solution | What the corpus states for Warehouse | Status | Source |
|---|---|---|---|
| **Inventory Agent — warehouse coordination** | Inventory Agent responsibilities include *"stock monitoring, replenishment recommendations, warehouse coordination"* | Proposal baseline | P §13 |
| **GNN Supplier Risk R&D — graph entity "Warehouses"** | Warehouses are modeled as *"receiving points linked to products and suppliers"* in the supplier-risk graph | Proposal baseline / R&D; no novelty claim (additional) | P §9.1; S §8 |
| **UC-11 Inventory Operations Assistance** (context) | Stock monitoring and replenishment preparation (data: stock and movement access, replenishment operations, approved workflow execution) | Survey candidate use case (additional context) | S §3.4 UC-11 |
| **UC-14 Logistics Assistance** (context) | Data requirements include *"Shipment, delivery, route, and warehouse data; approved logistics actions"* | Survey candidate use case (additional context) | S §3.4 UC-14 |
| Dedicated warehouse model/alert/optimization | Not stated in the proposal's eight models, seven alert types or four optimization domains | Not stated in corpus | P §5, §8, §10 |

### 7.3 Customization business features (what the folder says to add/customize in Warehouse)

**Additional bucket — not stated in the extracted corpus (not a gap).** Only the scope line *"Warehouse organization, stock movement, warehouse operations"* (P §17) and the Inventory Agent's *"warehouse coordination"* responsibility (P §13) are stated.

### 7.4 Open points

- Initial Warehouse native base documented externally above; target edition/configuration, practical validation and exact project workflow depth remain open (OQ-05/06/07).
- Official Odoo documentation places warehouse capabilities in Inventory/WMS; whether the team represents these as a distinct module entry point or shared app is open.
- Agent tool permissions for warehouse coordination (OQ-10, OQ-11); approval list (OQ-12).

### 7.5 V2 requirement map and principal use case

**Main use case:** [MUC-WHS](prd.md#muc-whs) — canonical flow and expected outcome in PRD §6.7. The following domain mappings point to canonical behaviors and AC in PRD §§3,7–8; they do not create a second requirements specification.

| V2 ID | Relationship | Classification | Status | Source |
| --- | --- | --- | --- | --- |
| V2-INV-01 | Shared with Inventory | Native function | Proposal baseline; selection open | P §17; M §3.1; O3; G N03 |
| V2-INV-02 | Shared with Inventory | Native function | Proposal baseline; selection open | P §17; M §3.1; S AI-N16; G N03 |
| V2-INV-03 | Shared with Inventory | AI prediction | Proposal baseline; selection open | P §§5–6; M §3.2; S UC-04; G A04 |
| V2-PUR-02 | Shared with Procurement | Native function | Proposal baseline; selection open | P §17; M §4.1; O4; G N04 |
| V2-PUR-03 | Shared with Procurement | AI prediction | Proposal baseline; selection open | P §§5–6; M §4.2; S UC-05; G A05 |
| V2-WHS-01 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §7; O3,O7; G N07 |
| V2-WHS-02 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §7; O7; G N07 |
| V2-LOG-01 | Shared with Logistics | Native function | Proposal baseline; selection open | P §17; M §8; O7,O8; G N08 |
| V2-LOG-02 | Shared with Logistics | AI optimization | Proposal baseline; selection open | P §10; MC §4.7; M §8.2; S UC-23; G A22 |
| V2-INV-06 | Shared with Inventory | AI agent | Proposal baseline; selection open | P §13; MC §4.10; M §§3,7; S UC-11; G A27 |
| V2-LOG-03 | Shared with Logistics | AI agent | Proposal baseline; selection open | P §13; MC §4.10; M §8; S UC-14; G A30 |
| V2-RD-01 | Shared with Procurement | Research objective | Research candidate; selection open | P §9.1; MC §4.5; S UC-17; G A18 |

**Related shared records (conditional on selection):** V2-SH-01, V2-SH-02, V2-SH-05, V2-SH-06, V2-SH-07, V2-SH-08, V2-DATA-01, V2-DATA-02, V2-DATA-03, V2-DATA-04, V2-DATA-05, V2-DATA-06, V2-DATA-07, V2-GOV-01, V2-GOV-02, V2-GOV-03, V2-GOV-04, V2-GOV-05, V2-GOV-06, V2-OPS-01, V2-OPS-02, V2-RD-03, V2-VAL-01, V2-VAL-02, V2-VAL-03, V2-QUAL-01. Shared governance, data and validation are not dedicated Warehouse features. Research/validation records are not live product requirements.


---

## 8. Logistics

**Proposal scope (P §17; MC §3.2):** *Shipping, delivery, routes, logistics operations.*

### 8.1 Native Odoo capabilities / features

The original corpus lacked Logistics-specific native detail. Odoo documents shipping/dispatch functions in Inventory; the project domain may share the installed app. Selected delivery and route configuration remains open.

| Native capability | Behavior / fit | Official source |
|---|---|---|
| Delivery orders, routes and shipment status | Manage outbound fulfillment through configured native delivery/stock records; reuse candidate V2-LOG-01. | [Receipt/delivery](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_delivery_one_step.html) |
| Dispatch planning | Native load/dispatch planning contextual option, dependent on Fleet, Mapbox and product weight/volume setup as applicable; not proof of chosen automated route optimization. | [Dispatch management](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html) |

### 8.2 AI Solutions mapped to Logistics

| Solution | What the corpus states for Logistics | Status | Source |
|---|---|---|---|
| **Logistics Agent** | Delivery scheduling, route optimization, shipment tracking | Proposal baseline; one of 4–5 agents; human approval + audit for sensitive operations | P §13, §19 |
| **Optimization — Logistics Planning** | Route and schedule deliveries efficiently; cycle: ML prediction → optimization/recommendation → human approval → ERP execution | Proposal baseline; practical decision support, not a major research focus | P §10; MC §4.7 |
| **UC-14 Logistics Assistance** (context) | Assist with shipment and delivery information and selected logistics workflows; data: shipment, delivery, route, and warehouse data; approved logistics actions | Survey candidate use case (additional context) | S §3.4 UC-14 |
| **Copilot / RAG** | Operational procedures are in the RAG corpus; generic Copilot can query and prepare controlled workflows | Proposal baseline (additional) | P §11–§12; S §8 |
| Dedicated logistics ML model / alert | Not stated in the eight models or seven alert types (operational performance degradation is generic) | Not stated in corpus | P §5, §8 |

### 8.3 Customization business features (what the folder says to add/customize in Logistics)

| Feature | What the folder states | Status | Source |
|---|---|---|---|
| Logistics agent workflows | Delivery scheduling, route optimization, shipment tracking; authorized tools; human approval; audit log | AI-derived; proposal baseline | P §13, §19 |
| Logistics planning optimization | Route and schedule deliveries efficiently with human approval before ERP execution | AI-derived; proposal baseline | P §10 |

**Additional bucket — not stated in the extracted corpus (not a gap):** no additional non-AI Logistics customization feature is listed.

### 8.4 Open points

- Initial Logistics native base documented externally above; target edition/configuration, practical validation and exact project workflow depth remain open (OQ-05/06/07).
- Data requirements stated for UC-14: shipment, delivery, route, and warehouse data; approved logistics actions (S §3.4).
- Agent tools/permissions (OQ-10, OQ-11); approval list (OQ-12); required Logistics workflows at first release (OQ-07).

### 8.5 V2 requirement map and principal use case

**Main use case:** [MUC-LOG](prd.md#muc-log) — canonical flow and expected outcome in PRD §6.8. The following domain mappings point to canonical behaviors and AC in PRD §§3,7–8; they do not create a second requirements specification.

| V2 ID | Relationship | Classification | Status | Source |
| --- | --- | --- | --- | --- |
| V2-SAL-02 | Shared with Sales | Native function | Proposal baseline; selection open | P §17; M §1.1; O1; G N01 |
| V2-INV-01 | Shared with Inventory | Native function | Proposal baseline; selection open | P §17; M §3.1; O3; G N03 |
| V2-WHS-02 | Shared with Warehouse | Native function | Proposal baseline; selection open | P §17; M §7; O7; G N07 |
| V2-LOG-01 | Primary domain | Native function | Proposal baseline; selection open | P §17; M §8; O7,O8; G N08 |
| V2-LOG-02 | Primary domain | AI optimization | Proposal baseline; selection open | P §10; MC §4.7; M §8.2; S UC-23; G A22 |
| V2-LOG-03 | Primary domain | AI agent | Proposal baseline; selection open | P §13; MC §4.10; M §8; S UC-14; G A30 |

**Related shared records (conditional on selection):** V2-SH-01, V2-SH-02, V2-SH-05, V2-SH-06, V2-SH-07, V2-SH-08, V2-DATA-01, V2-DATA-02, V2-DATA-03, V2-DATA-04, V2-DATA-05, V2-DATA-06, V2-DATA-07, V2-GOV-01, V2-GOV-02, V2-GOV-03, V2-GOV-04, V2-GOV-05, V2-GOV-06, V2-OPS-01, V2-OPS-02, V2-RD-03, V2-VAL-01, V2-VAL-02, V2-VAL-03, V2-QUAL-01. Shared governance, data and validation are not dedicated Logistics features. Research/validation records are not live product requirements.


---

## 9. Appendix — Other Odoo apps/features referenced in survey evidence (outside the 8-module project scope)

These are mentioned in the corpus (mainly survey evidence) but are **not** among the proposal's 8 modules. Listed so no corpus information is lost.

| Odoo app / feature | What the corpus documents | Source |
|---|---|---|
| **Documents** (Enterprise) | Folders/sections, access by folder/file rights, search bar, tags, chatter, ZIP download, per-app file centralization, "Actions on Select" server actions; AI auto-sort (classify/route/extract/trigger/create records); AI agent Sources include Documents | S §5.7.2 AI-N06; S §5.1.4 DOC-01–03; EVD-ODOO-051 |
| **Approvals** (Enterprise) | Requests by approval type (Business Trip, Borrow Items, General Approval, Contract Approval, Payment Application, …) for managers to approve/refuse | EVD-ODOO-050 |
| **Studio** (Enterprise) | Approval rules on buttons; AI fields; webhooks UI; automation UI; Custom plan | EVD-ODOO-049/041/046; S §4.1.2 |
| **Knowledge** (Enterprise) | AI voice transcription into Knowledge articles; AI agent Sources include Knowledge articles | AI-N13; AI-N02 |
| **Helpdesk** (Enterprise) | AI agents grounded in knowledge sources; AI automations categorise/prioritise/update tickets; AI summary fields | AI-N12; EVD-ODOO-078 |
| **Live Chat** | AI live chat agent answers visitors, qualifies, escalates, creates leads | AI-N11; EVD-ODOO-076 |
| **Website** | Website content generation (IAP → OpenAI/Gemini; Belgium/France; language parameter; Arabic not verified) | AI-N15 |
| **Subscriptions** (Enterprise) | Subscription reports include "Churned" filter/grouping (descriptive churn reporting) | EVD-ODOO-069 |
| **eCommerce** | Manually configured "Alternative products" (suggest similar products) — not ML recommendation | EVD-ODOO-071 |
| **Data Cleaning** | Deduplication, recycle rules, text formatting; `data_recycle` in Community | EVD-ODOO-060 |
| **MRP** | Listed in editions grid as available in both Community and Enterprise; no MRP capability assessed | EVD-ODOO-002 |
| **Discuss** | Ask AI conversations can open in Discuss; available in both editions | AI-N01; EVD-ODOO-002 |
| **Spreadsheet, Sign, IoT, Marketing Automation, mobile apps** | Mentioned only in the editions grid (Enterprise-only per grid) | EVD-ODOO-002 |
| **Invoicing** | In both editions; Accounting (full) Enterprise-only (Finance module) | EVD-ODOO-002 |
| **Odoo IAP / Odoo.sh / Apps Store** | Vendor ecosystem: IAP AI routing to OpenAI/Gemini, OCR (Google Vision), Odoo.sh PaaS, Apps Store third-party modules (not usable on DS-1) | S §4.1.4; S §6A.7.1 |

---

## 10. Module-level open questions (consolidated)

| # | Question | Applies to | Source |
|---|---|---|---|
| 1 | Which operational workflows and acceptance evidence are required in each of the eight modules at first release? | All modules | OQ-07 |
| 2 | What are the final model names and exact prediction targets? | Sales, CRM, Inventory, Procurement, Finance | OQ-02 |
| 3 | Is Customer Value / Sales Prediction distinct from Revenue Forecasting? | Sales, CRM | OQ-03 |
| 4 | Define Payment / Financial Risk vs Payment Delay. | Finance | OQ-04 |
| 5 | What historical data and labels are available for each ML use case? | Sales, CRM, Inventory, Procurement, Finance | OQ-08 |
| 6 | Which Odoo version, edition, managed hosting plan, and API will be used? | All modules | OQ-05 |
| 7 | What are the exact Copilot tools and permissions? | All modules | OQ-10 |
| 8 | Which workflows benefit from an agent, and what permissions would each require? | Procurement, Inventory, Sales/CRM, Finance, Logistics | OQ-11 |
| 9 | Which business actions require mandatory human approval? | All modules | OQ-12 |
| 10 | What documents form the RAG corpus and who owns them? | HR (HR policies), Procurement (supplier guidelines), cross-module | OQ-13 |
| 11 | What are the evaluation datasets, baselines, and acceptance thresholds? | All AI modules | OQ-14 |
| 12 | How should work be prioritized within the eight required modules, including optional AI features? | All modules | OQ-15 |
| 13 | What exact native configuration and workflow depth will be selected for HR, Warehouse and Logistics? (initial base now documented externally) | HR, Warehouse, Logistics | OQ-05/06/07; O6–O8 |

---

*Companion document — [Product requirements and acceptance criteria](prd.md).*

