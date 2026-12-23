# AI-Native ERP System — Product Requirements Document V2

**Working subtitle:** An Intelligent Enterprise Resource Planning Platform Integrating Predictive AI, Generative AI, Data Intelligence, and Decision Support  
**Institution:** Alexandria University — Faculty of Computing and Data Science, 2026–2027  
**Revision:** 2.0 — 23 December 2026  
**Status** — The owner requires production operation across all eight modules at first release. Detailed workflows and AI selections remain open.
**Repository baseline:** `koko-88/erp_fac`, main snapshot `0d26eaa60d8ea2a204657995d44df7203983c542` downloaded 23 December 2026. No remote change or later commit verified.  
**Companion** — [modules.md](modules.md) describes native capabilities and candidate extensions.
**Working authority** — The current owner decisions in §§1–2 and [AGENTS.md](AGENTS.md) govern production scope. The university context governs academic deliverables. Earlier proposals and survey findings inform feature selection.

> **Release boundary.** Production readiness requires evidence from the chosen deployment. The proposed use cases and acceptance criteria describe intended checks. This document records no completed Odoo integration tests. Odoo 20.0 is a documentation baseline. The owner requires managed cloud hosting. Edition, version, provider and plan remain open.

## Reading/navigation

| Need | Location |
|---|---|
| What product and what is in/out | §1–2 |
| What each module should do | §3 and companion §1–8 |
| Shared behaviors, data and governance | §3.9; §4–5 |
| Eight principal use cases | §6 |
| Testable acceptance criteria and evaluation | §7 |
| Original IDs, revised IDs and bidirectional traceability | §8 |
| Open questions, sources, other prior sections | §9–10 |
| Definition of Done, QA findings and handoff | §11 |

## 1. System overview and business purpose

The project delivers a production ERP built on Odoo. Odoo is the transactional system of record. Conventional ERP records and reports current/past operations; the proposed intelligence layer uses authorized enterprise data and knowledge to identify patterns, explain outcomes, support decisions and help prepare controlled actions. The problem is fragmented decision evidence, disconnected historical and operational data, manually interpreted reports and insufficiently actionable insights. The aim is to provide end-to-end decision support while preserving authoritative transactions, human oversight and traceability (P §§1–4,16,18–20,30–31,39–40; MC §§2–3,6; V1 §§1–2,7–8).

**Conceptual system boundary (not final architecture):**

```text
Authorized business user
   ↕ Native Odoo workflows / proposed intelligence interface
Odoo transactions → controlled integration → governed data/knowledge
    → prediction, explanation, recommendation / permitted assistance
    → human review when required → controlled ERP action → audit/evaluation
```

- Odoo remains authoritative for operational entities and state; analytics/AI results are derived data, not an independent truth or permission to write.
- Structured ERP answers are grounded in authorized tools/records; unstructured knowledge is retrieved from authorized documents. A model score is not a verified event, an explanation is not causal proof, and a recommendation is not approval.
- Target users are authorized employees/business users handling the eight domains and relevant decision owners. Sources specify generic users and responsibilities, not an approved role catalogue. Proposed role descriptions in §6 do not grant access or mandate eight roles.
- Qualitative outcomes from the proposal: earlier risk recognition, better planning, more understandable recommendations, reduced repetitive information retrieval, controlled decision execution and reproducible evaluation. No business benefit percentages or numeric KPI targets are accepted.

## 2. Scope and boundaries

The first production release must support Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse and Logistics. Each module needs working operational workflows. A shared Odoo application may support multiple domains. Later releases can expand functionality and capacity. Model counts, agents and experimental techniques remain candidates.

**Operating constraints** — Use provider-managed cloud services for Odoo and the extensions. The team will not operate servers. Initial use is expected to be up to ten people. This is a planning estimate, not a capacity ceiling. The owner has authorized no personal spending. A service that may bill overages needs a verified spending stop or confirmed external funding before activation. See the [stack comparison](techstacks.md) for candidates and evidence.

### 2.1 Proposal baseline and fit-gap disposition

| Domain | Native operational scope (P §17) | Candidate AI/decision scope (P §§5–13; M §1–8) | Boundary / unresolved |
|---|---|---|---|
| Sales | Quotations, customer orders, sales workflows and performance | Demand forecast; shared CRM churn/value/recommendation; Sales/CRM agent; alerts and explanations | Do not recreate Sales app; forecasting supports Inventory but is one capability. |
| CRM | Customers, opportunities, activities and interaction history | Churn, value/sales, recommendations, retention priority and shared agent | Native lead conversion differs from churn; customer value vs revenue target open. |
| Inventory | Products, stock balances, movements, replenishment operations | Stockout, demand, replenishment optimization, inventory agent and alerts | Native projected stock/reorder is not probabilistic ML; share records with Warehouse. |
| Procurement | Suppliers, PO and purchase workflow/data | Supplier risk/ranking, allocation, anomaly/risk alerts, agent; graph research | GNN research not mandatory live dependency; supplier risk target open. |
| Finance | Invoices, payments, transactions and financial KPI scope | Payment/financial risk, anomaly, collection priority, finance agent; hybrid research | Accounting/AI edition caveat; risk vs delay and KPI definitions open. |
| HR | Employees and relevant HR operations | Shared policy/doc retrieval only | No dedicated ML, agent, alert, optimizer or additional customization sourced; HR depth open. |
| Warehouse | Organization, locations, movement and warehouse operations | Inventory agent coordination; graph entity in supplier research | Native Inventory/WMS overlap; exact business boundary open, no separate warehouse ML. |
| Logistics | Shipping, delivery, routes and operations | Logistics Agent; route/schedule recommendations | Native dispatch baseline; no dedicated prediction model stated. |
| Shared | Controlled integration, data and knowledge/decision interfaces, governance | Explanation, alerts, optimizers, Copilot/RAG, agents, data foundation, evaluation | One canonical shared behavior, not duplicated per module. |

All eight domains are required. Models, optimizations and agents in the table are candidates. Native app features constitute reuse/configuration candidates, not new custom implementation commitments. External documentation (O) fills previously missing native base information; commercial/open-source alternatives (G/X) are evidence of precedent and potential reuse only. Do not infer verified absence of a feature from a search or survey coverage label.

### 2.2 Included supporting capabilities / non-goals

Proposal P §§5–15,20–27,33 includes eight predictive/ranking models, SHAP where appropriate, seven alert types, four optimization domains, one RAG system and 4–5 controlled agents, two focused R&D directions and optional fine-tuning; shared ingestion, raw, data quality, standardization, canonical, curated, warehouse, feature dataset, MLOps/LLMOps and evaluation. These counts/technologies are historical proposal baseline; the selections are **open** (OQ-02/07/11/15). P §33's 28 deliverables remain an original proposal checklist (V1 §6.1), not V2-approved commitments. See V1 §6 for survey/college deliverables, §8 for historical conceptual architecture and §16 for open decisions.

**Out of scope / defer per P §39 and assignment T:**

- Training a foundation LLM from scratch; fully autonomous ERP operation; unrestricted AI database access.
- Replacing commercial ERP; enterprise-scale cloud infrastructure, feature store or MLOps; multiple independent RAG systems; generalizing GNN/neuro-symbolic experiments across all domains.
- Implementing integrations with all six surveyed ERPs is not committed. Odoo edition/version, managed provider, service boundaries, technologies, APIs and database/framework selections remain open; source suggestions (e.g., pgvector, SHAP, candidate models, MCP) are retained as evidence, not technology selections here.
- No detailed permissions matrix, detailed approval matrix, every failure/exception path, endpoint or method per step, final architecture canvas, numerical performance/KPI targets or full native catalog in this handoff.
- Practical integration checks, data inventory, licensing and detailed workflow selection remain open. Scientific review applies to optional research claims.

### 2.3 Fit-gap decision principles and constraints

G recommends reuse of native base, integration where feasible, customizing selected predictive behaviors, extending decision workflows and governance, and designing a domain-specific canonical representation. External alternatives Intuendi/frePPLe/C3 AI show existing planning/recommendation patterns; Dynamics has churn/value/recommendations; Odoo/SAP/Oracle have native or ecosystem AI/agent functionality. No novelty claim is made. S §8 and §11.2 recommend demoting generic Copilot/MCP as research contributions, focusing on explanation and secure mediation, and leaving graph/hybrid work exploratory; recommendations remain unapproved. G §4.2 suggests starting implementation with Inventory and Procurement. Build order remains open and all eight modules must operate at first release. Odoo native ML, custom add-ons and externally connected products must remain distinguished. Full compatibility, licensing, environment and practical behavior remain to be checked.

Team of 9 is confirmed in MC §9.1; OQ-01 stale issue is preserved. P's approximate 8-month plan conflicts with MC's approximate 6 months; do not resolve. P §37 estimated budget $80–$550 (historical estimate, not approval or cost target). College report/evaluation requirements (RG/DI/EF; V1 §6.4) are separate from product requirements. No named implementation or process owner is assigned by this document.


## 3. Revised requirements catalog

Each row has a stable ID. The owner decisions in §§1–2 and §5 apply across all modules. The status column distinguishes confirmed constraints from candidate features. Native rows describe behavior to reuse or configure. Consumers identify the domains that use that behavior. See §7 for proposed acceptance criteria, §8 for original source dispositions and §9 for unresolved choices.

### 3.1 Sales

| Revised ID | Original parents | Classification | Primary domain → consumers | Candidate behavior | Status | Source / fit | Open OQ | Acceptance |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V2-SAL-01 | FR-02 | Native function | Sales → — | Allow authorized users to create/view customer quotations with product lines and terms using native Sales. | Proposal baseline; selection open | P §17; M §1.1; O1; G N01 / Reuse | OQ-05, OQ-07 | AC-SAL-01 |
| V2-SAL-02 | FR-02 | Native function | Sales → Inventory, Finance, Logistics | Convert an accepted quotation to a sales order through the native confirmation workflow, preserving its identity and links. | Proposal baseline; selection open | P §17; M §1.1; O1; G N01 / Reuse | OQ-05, OQ-07, OQ-12 | AC-SAL-02 |
| V2-SAL-03 | FR-02 | Native function | Sales → — | Expose authorized sales performance information from recorded orders or supported native reports. | Proposal baseline; selection open | P §17; M §1.1; S AI-05; G N01 / Reuse | OQ-05, OQ-07 | AC-SAL-03 |
| V2-SAL-04 | FR-04 | AI prediction | Sales → Inventory | Provide a future product-demand estimate for a selected product and future period, usable as input to inventory planning. | Proposal baseline; selection open | P §§5–6; M §§1.2,3.2; S UC-01; G A01 / Customize | OQ-02, OQ-08, OQ-14 | AC-SAL-04 |
| V2-SAL-05 | FR-19 | AI agent | Sales → CRM | If the Sales/CRM agent is selected, assist with authorized opportunity management, churn intervention and sales analysis; prepare controlled actions only. | Proposal baseline; selection open | P §13; MC §4.10; M §§1–2; S UC-12; G A26 / Customize | OQ-07, OQ-10, OQ-11, OQ-12 | AC-SAL-05 |

### 3.2 CRM

| Revised ID | Original parents | Classification | Primary domain → consumers | Candidate behavior | Status | Source / fit | Open OQ | Acceptance |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V2-CRM-01 | FR-02 | Native function | CRM → Sales | Maintain and retrieve customer-related opportunity records and interactions within the native CRM workflow. | Proposal baseline; selection open | P §17; M §2.1; O2; G N02 / Reuse | OQ-05, OQ-07 | AC-CRM-01 |
| V2-CRM-02 | FR-02 | Native function | CRM → Sales | Support the native opportunity pipeline and follow-up activities for selected CRM workflows. | Proposal baseline; selection open | P §17; M §2.1; O2; G N02 / Reuse | OQ-05, OQ-07 | AC-CRM-02 |
| V2-CRM-03 | FR-05 | AI prediction | CRM → Sales | Return the estimated probability that an existing customer meets the agreed churn definition within its selected window. | Proposal baseline; selection open | P §§5–6; M §§1.2,2.2; S UC-02; G A02 / Customize | OQ-02, OQ-08, OQ-14 | AC-CRM-03 |
| V2-CRM-04 | FR-05 | AI decision support | CRM → Sales | Present customer risk, retention priority and a recommended retention action derived from the churn result, subject to agreed rules. | Proposal baseline; selection open | P §6; M §2.3; G A02 / Customize | OQ-02, OQ-07, OQ-08, OQ-14 | AC-CRM-04 |
| V2-CRM-05 | FR-06 | AI prediction | CRM → Sales | Return the estimated customer value or sales quantity/value for the approved target and future horizon; no implicit merger with revenue forecasting. | Proposal baseline; selection open | P §5; MC §4.1; M §§1.2,2.2; S UC-03; G A03 / TBD | OQ-02, OQ-03, OQ-08, OQ-14 | AC-CRM-05 |
| V2-CRM-06 | FR-11 | AI recommendation | CRM → Sales | Return ranked product or customer recommendations for the agreed recommendation context and consumer. | Proposal baseline; selection open | P §5; M §§1.2,2.2; S UC-07; G A08 / Customize | OQ-02, OQ-08, OQ-14 | AC-CRM-06 |

### 3.3 Inventory

| Revised ID | Original parents | Classification | Primary domain → consumers | Candidate behavior | Status | Source / fit | Open OQ | Acceptance |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V2-INV-01 | FR-02 | Native function | Inventory → Sales, Procurement, Warehouse, Logistics | Expose authorized products, stock quantities and movement history from native Inventory records. | Proposal baseline; selection open | P §17; M §3.1; O3; G N03 / Reuse | OQ-05, OQ-07 | AC-INV-01 |
| V2-INV-02 | FR-02 | Native function | Inventory → Procurement, Warehouse | Use configured native forecasted-stock and replenishment behavior for selected products without presenting deterministic values as ML probabilities. | Proposal baseline; selection open | P §17; M §3.1; S AI-N16; G N03 / Reuse | OQ-05, OQ-07 | AC-INV-02 |
| V2-INV-03 | FR-07 | AI prediction | Inventory → Sales, Procurement, Warehouse | Estimate stockout probability for a selected product and defined stock scope and prediction window. | Proposal baseline; selection open | P §§5–6; M §3.2; S UC-04; G A04 / Customize | OQ-02, OQ-08, OQ-14 | AC-INV-03 |
| V2-INV-04 | FR-07, FR-04 | AI decision support | Inventory → Procurement, Sales | Present future inventory requirement, risk/priority and purchase or replenishment recommendation derived from selected demand and stockout outputs. | Proposal baseline; selection open | P §6; M §3.3; G A01,A04 / Extend | OQ-02, OQ-07, OQ-08, OQ-14 | AC-INV-04 |
| V2-INV-05 | FR-16 | AI optimization | Inventory → Procurement | Recommend replenishment quantities consistent with the agreed cost and capacity constraints and selected inputs. | Proposal baseline; selection open | P §10; MC §4.7; M §3.2; S UC-23; G A20 / Extend | OQ-07, OQ-08, OQ-12, OQ-14 | AC-INV-05 |
| V2-INV-06 | FR-19 | AI agent | Inventory → Warehouse | If selected, assist stock monitoring, replenishment recommendation and warehouse coordination through authorized Inventory actions. | Proposal baseline; selection open | P §13; MC §4.10; M §§3,7; S UC-11; G A27 / Customize | OQ-07, OQ-10, OQ-11, OQ-12 | AC-INV-06 |

### 3.4 Procurement

| Revised ID | Original parents | Classification | Primary domain → consumers | Candidate behavior | Status | Source / fit | Open OQ | Acceptance |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V2-PUR-01 | FR-02 | Native function | Procurement → Inventory, Finance | Maintain supplier and purchase-order information and retrieve authorized supplier/purchase performance records. | Proposal baseline; selection open | P §17; M §4.1; O4; G N04 / Reuse | OQ-05, OQ-07 | AC-PUR-01 |
| V2-PUR-02 | FR-02 | Native function | Procurement → Inventory, Warehouse, Finance | Prepare and confirm a valid purchase order via the selected native procurement workflow (RFQ where configured). | Proposal baseline; selection open | P §17; M §4.1; O4; G N04 / Reuse | OQ-05, OQ-07, OQ-12 | AC-PUR-02 |
| V2-PUR-03 | FR-08 | AI prediction | Procurement → Inventory, Warehouse | Provide a supplier risk score or category according to the agreed operational risk target and decision date. | Proposal baseline; selection open | P §§5–6; M §4.2; S UC-05; G A05 / Customize | OQ-02, OQ-08, OQ-14 | AC-PUR-03 |
| V2-PUR-04 | FR-08 | AI decision support | Procurement → Inventory | Derive supplier ranking, procurement risk and supplier recommendation from selected supplier scores under agreed business rules. | Proposal baseline; selection open | P §6; M §4.3; G A05 / Customize | OQ-02, OQ-07, OQ-08, OQ-14 | AC-PUR-04 |
| V2-PUR-05 | FR-16 | AI optimization | Procurement → Inventory | Recommend allocation of order quantities among eligible suppliers under agreed cost and risk objectives and constraints. | Proposal baseline; selection open | P §10; M §4.2; S UC-23; G A21 / Extend | OQ-07, OQ-08, OQ-12, OQ-14 | AC-PUR-05 |
| V2-PUR-06 | FR-19 | AI agent | Procurement → — | If selected, assist supplier selection, risk management and purchase-order preparation using authorized tools and business rules. | Proposal baseline; selection open | P §13; MC §4.10; M §4; S UC-10; G A28 / Customize | OQ-07, OQ-10, OQ-11, OQ-12 | AC-PUR-06 |

### 3.5 Finance

| Revised ID | Original parents | Classification | Primary domain → consumers | Candidate behavior | Status | Source / fit | Open OQ | Acceptance |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V2-FIN-01 | FR-02 | Native function | Finance → Sales, Procurement | Create or review invoices and vendor bills from authorized source transactions using selected native Finance/Invoicing capabilities. | Proposal baseline; selection open | P §17; M §5.1; O5; G N05 / Reuse | OQ-05, OQ-07, OQ-12 | AC-FIN-01 |
| V2-FIN-02 | FR-02 | Native function | Finance → — | Record and review payments and financial transactions through the selected native workflow, including payment status/follow-up where enabled. | Proposal baseline; selection open | P §17; M §5.1; O5; G N05 / Reuse | OQ-05, OQ-07, OQ-12 | AC-FIN-02 |
| V2-FIN-03 | FR-02 | Native function | Finance → — | Provide authorized financial reporting information including the financial KPI scope once definitions are agreed. | Proposal baseline; selection open | P §17; M §5.3; O5; G N05 / Reuse | OQ-05, OQ-07, OQ-14 | AC-FIN-03 |
| V2-FIN-04 | FR-09 | AI prediction | Finance → — | Return a payment/financial risk probability under the approved target definition, without equating payment delay and broader risk. | Proposal baseline; selection open | P §§5–6; MC §4.1; M §5.2; S UC-06; G A06 / TBD | OQ-02, OQ-04, OQ-08, OQ-14 | AC-FIN-04 |
| V2-FIN-05 | FR-09 | AI decision support | Finance → — | Derive customer/transaction risk, collection priority and decision-support information from the chosen payment risk output and policy. | Proposal baseline; selection open | P §6; M §5.3; G A06 / TBD | OQ-04, OQ-07, OQ-08, OQ-14 | AC-FIN-05 |
| V2-FIN-06 | FR-10 | AI detection | Finance → Procurement | Return a transaction anomaly score for the agreed transaction scope and context, distinct from native duplicate-only warnings. | Proposal baseline; selection open | P §5; M §§4.2,5.2; S UC-18; G A07 / Customize | OQ-02, OQ-08, OQ-14 | AC-FIN-06 |
| V2-FIN-07 | FR-19 | AI agent | Finance → — | If selected, assist invoice processing, financial reporting and payment-risk monitoring using permitted Finance operations. | Proposal baseline; selection open | P §13; MC §4.10; M §5; S UC-13; G A29 / Customize | OQ-05, OQ-07, OQ-10, OQ-11, OQ-12 | AC-FIN-07 |

### 3.6 HR

| Revised ID | Original parents | Classification | Primary domain → consumers | Candidate behavior | Status | Source / fit | Open OQ | Acceptance |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V2-HR-01 | FR-02 | Native function | HR → — | Support authorized viewing and maintenance of employee records for the selected HR operations. | Proposal baseline; selection open | P §17; M §6; O6; G N06 / Reuse | OQ-05, OQ-07 | AC-HR-01 |

### 3.7 Warehouse

| Revised ID | Original parents | Classification | Primary domain → consumers | Candidate behavior | Status | Source / fit | Open OQ | Acceptance |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V2-WHS-01 | FR-02 | Native function | Warehouse → Inventory | Support the organization of warehouse/location records and authorized visibility of stock situated there through the native Inventory/WMS baseline. | Proposal baseline; selection open | P §17; M §7; O3,O7; G N07 / Reuse | OQ-05, OQ-07 | AC-WHS-01 |
| V2-WHS-02 | FR-02 | Native function | Warehouse → Inventory, Procurement, Logistics | Record selected receipt, internal movement or delivery-related warehouse operations through the native stock-move workflow. | Proposal baseline; selection open | P §17; M §7; O7; G N07 / Reuse | OQ-05, OQ-07, OQ-12 | AC-WHS-02 |

### 3.8 Logistics

| Revised ID | Original parents | Classification | Primary domain → consumers | Candidate behavior | Status | Source / fit | Open OQ | Acceptance |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V2-LOG-01 | FR-02 | Native function | Logistics → Sales, Warehouse, Inventory | Review and process selected delivery/shipping records using native Inventory shipping/dispatch capabilities. | Proposal baseline; selection open | P §17; M §8; O7,O8; G N08 / Reuse | OQ-05, OQ-07 | AC-LOG-01 |
| V2-LOG-02 | FR-16 | AI optimization | Logistics → Warehouse | Recommend delivery routes and schedules consistent with agreed operational constraints. | Proposal baseline; selection open | P §10; MC §4.7; M §8.2; S UC-23; G A22 / Extend | OQ-05, OQ-07, OQ-08, OQ-12, OQ-14 | AC-LOG-02 |
| V2-LOG-03 | FR-19 | AI agent | Logistics → Warehouse | If selected, assist with shipment tracking, delivery scheduling and route recommendations using authorized logistics data and actions. | Proposal baseline; selection open | P §13; MC §4.10; M §8; S UC-14; G A30 / Customize | OQ-05, OQ-07, OQ-10, OQ-11, OQ-12 | AC-LOG-03 |

### 3.9 Shared behaviors, data, security and quality

| Revised ID | Original parents | Classification | Primary domain → consumers | Candidate behavior | Status | Source / fit | Open OQ | Acceptance |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V2-SH-01 | FR-01 | Integration constraint | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Treat Odoo as the authoritative transaction system for all eight domains. AI and analytics outputs cannot change transactional state on their own. | Owner confirmed the ERP core | P §16; MC §2.2; S §11.2; G C01 / Reuse | OQ-05, OQ-06, OQ-09 | AC-SH-01 |
| V2-SH-02 | FR-03, NFR-01, NFR-05, NFR-16, NFR-20 | Integration/security | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Access ERP data and operations only through authorized controlled interfaces/tools; the LLM has no direct DB access. | Required control. Interface selection open | P §18; MC §6.2; G C01 / Reuse/Extend | OQ-05, OQ-06, OQ-09, OQ-10 | AC-SH-02 |
| V2-SH-03 | FR-12, NFR-04 | AI explanation | Shared → Sales, CRM, Inventory, Procurement, Finance | Expose global feature importance, applicable local contribution evidence/charts and business-facing explanation of selected model outputs; distinguish ML attribution from LLM reasoning. SHAP-based local/global explanations and feature contributions are proposal candidates where technically appropriate, not LLM reasoning. | Proposal baseline; selection open | P §7; MC §4.3; S UC-08/09; G A09 / Extend | OQ-02, OQ-08, OQ-14 | AC-SH-03 |
| V2-SH-04 | FR-13 | AI alert | Shared → Sales, CRM, Inventory, Procurement, Finance | Generate actionable alerts from selected ML predictions and agreed business rules, with severity, evidence, explanation, recommended action, notification to responsible workflow and traceable audit. | Proposal baseline; selection open | P §8; MC §4.4; S UC-22; G A10–A17 / Extend | OQ-07, OQ-08, OQ-12, OQ-14 | AC-SH-04 |
| V2-SH-05 | FR-16 | AI optimization | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Recommend resource allocation across competing needs only once the resource, objective, constraints and business owner are defined. | Proposal baseline; selection open | P §10; MC §4.7; G A23 / TBD | OQ-07, OQ-08, OQ-12, OQ-14 | AC-SH-05 |
| V2-SH-06 | FR-17, NFR-05 | AI copilot | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Answer authorized natural-language ERP questions, including summaries, trends, situation analysis, prediction explanations, policy questions and recommendations, grounded in actual tool or document/model outputs. | Proposal baseline; selection open | P §11; MC §4.8; S UC-21; G A24 / Customize | OQ-05, OQ-10, OQ-13, OQ-14 | AC-SH-06 |
| V2-SH-07 | FR-17 | AI copilot | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Assist users to initiate/monitor permitted workflows and prepare ERP actions for approval without equating preparation with execution. | Proposal baseline; selection open | P §11; MC §4.8; G A24 / Customize | OQ-07, OQ-10, OQ-11, OQ-12 | AC-SH-07 |
| V2-SH-08 | FR-18, NFR-05 | AI retrieval | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Provide one unified retrieval capability for authorized policies, SOPs, manuals, supplier/HR/operational guidelines and product/service documentation; keep structured ERP facts sourced from controlled tools. | Proposal baseline; selection open | P §12; MC §4.9; S UC-15/16; G A25 / Extend | OQ-05, OQ-10, OQ-13, OQ-14 | AC-SH-08 |
| V2-SH-09 | FR-36 | Customization function | Shared → Sales, CRM, Inventory, Procurement, Finance | Surface selected predictions and explanations on their associated ERP records using an approved display/write-back mechanism. | Survey candidate; selection open | S §5.1.4 AI-08; S §8 OPP-01; M §0.3; G C15 / Extend | OQ-05, OQ-09, OQ-10, OQ-14 | AC-SH-09 |
| V2-DATA-01 | FR-21 | Data | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Ingest authorized selected source records into a raw layer with source identity and timestamps and minimal transformation. | Proposal baseline; selection open | P §22; MC §5.2; S UC-19; G C02 / Extend | OQ-05, OQ-06, OQ-08, OQ-09 | AC-DATA-01 |
| V2-DATA-02 | FR-22, NFR-10 | Data | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Apply schema, null, duplicate and consistency checks to incoming data used by selected pipelines. | Proposal baseline; selection open | P §22; MC §5.2; G C03 / Customize | OQ-08, OQ-09, OQ-14 | AC-DATA-02 |
| V2-DATA-03 | FR-23, NFR-10 | Data | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Standardize names, units, formats and categories according to documented mappings. | Proposal baseline; selection open | P §22; MC §5.2; G C03 / Customize | OQ-08, OQ-09 | AC-DATA-03 |
| V2-DATA-04 | FR-24, NFR-10 | Data | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Represent approved business entities and relationships with a stable canonical semantic contract and traceable entity resolution/mapping. | Proposal baseline; selection open | P §22; MC §5.2; G C04 / Build | OQ-05, OQ-08, OQ-09 | AC-DATA-04 |
| V2-DATA-05 | FR-25, NFR-10 | Data | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Provide clean versioned curated datasets and historical snapshots for selected analytics/AI consumers. | Proposal baseline; selection open | P §22; MC §5.2; G C05 / Customize | OQ-08, OQ-09, OQ-14 | AC-DATA-05 |
| V2-DATA-06 | FR-26 | Data | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Provide historical analytics and approved KPI reporting through an analytical representation conceptually separated from current operational state. | Proposal baseline; selection open | P §24; MC §5.4; G C06 / Customize | OQ-05, OQ-08, OQ-09, OQ-14 | AC-DATA-06 |
| V2-DATA-07 | FR-27, NFR-10 | Data | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Provide documented versioned model features, point-in-time snapshots, training/serving parity, lineage and reproducibility for each selected model. | Proposal baseline; selection open | P §23; MC §5.3; S UC-20; G C05 / Customize | OQ-08, OQ-09, OQ-14 | AC-DATA-07 |
| V2-GOV-01 | FR-29, NFR-01, NFR-17 | Security/governance | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Enforce tenant, company, user and field permissions for ERP access, custom APIs and AI tools. Keep independent customers isolated. Allow companies within a customer to share only authorized data. | Isolation required. Role details open | P §19; MC §6.4; S SEC-01–11; G C08 / Extend | OQ-05, OQ-06, OQ-10, OQ-11, OQ-12 | AC-GOV-01 |
| V2-GOV-02 | FR-30, NFR-03 | Security/governance | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Produce an immutable attributable audit trail of significant AI/agent actions and their outcomes. | Proposal baseline; selection open | P §19; S SEC-07; G C09 / Extend | OQ-09, OQ-10, OQ-12 | AC-GOV-02 |
| V2-GOV-03 | FR-31, NFR-02 | Security/governance | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Require explicit human approval before sensitive or high-impact ERP actions; execution must use controlled tools and agreed business rules. | Proposal baseline; selection open | P §§11,13,19; MC §6.4; G C10 / Extend | OQ-05, OQ-06, OQ-10, OQ-12 | AC-GOV-03 |
| V2-GOV-04 | FR-32, NFR-01, NFR-06, NFR-17, NFR-18 | Security/governance | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Protect sensitive enterprise/personnel data under agreed authorization and data handling policies. | Proposal baseline; selection open | P §19; MC §6.4; G C11 / Extend | OQ-05, OQ-09, OQ-10, OQ-13 | AC-GOV-04 |
| V2-GOV-05 | FR-37, NFR-06, NFR-18 | Security/governance | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Mediate AI requests with permission fidelity, authorized retrieval, data minimization/redaction, selectable approved LLM providers and action/tool audit including approval controls. | Survey candidate; selection open | S §8 OPP-03; F §8.3; G C11 / Extend | OQ-05, OQ-06, OQ-09, OQ-10, OQ-12, OQ-13 | AC-GOV-05 |
| V2-GOV-06 | FR-38, NFR-06, NFR-17, NFR-18 | Security/governance | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Deliver authorized data to selected AI services via supported protected channels enforcing field restrictions and deployment-specific connectivity/security policies. | Survey candidate; selection open | S §3.4 UC-24/25; S §7.2; G C11 / Extend | OQ-05, OQ-06, OQ-09, OQ-10, OQ-13 | AC-GOV-06 |
| V2-OPS-01 | FR-33, NFR-08 | Operational quality | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Track model/dataset/experiment versions and rollback metadata, gate model deployment, log predictions and monitor data/model drift for selected models. | Proposal baseline; selection open | P §25; MC §7.1; G C12 / Customize | OQ-08, OQ-09, OQ-14 | AC-OPS-01 |
| V2-OPS-02 | FR-34, NFR-09, NFR-11, NFR-12 | Operational quality | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Track prompt versions, latency, token usage/cost, retrieval/response quality, hallucination patterns and agent/tool execution logs for selected GenAI workflows. | Proposal baseline; selection open | P §26; MC §7.2; G C13 / Customize | OQ-09, OQ-10, OQ-13, OQ-14 | AC-OPS-02 |
| V2-QUAL-01 | NFR-14 | Non-functional quality | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Allow independent development, testing, deployment and scaling of custom interfaces, services and AI workloads through compatible APIs. Preserve native Odoo workflows. Support custom retrieval and an external model gateway independently. | Owner confirmed. Technology choices open | P §31; V1 NFR-14; MC §6.1 / Design later | OQ-09, OQ-14 | AC-QUAL-01 |

### 3.10 Research, dataset strategy and validation activities (not product FRs)

| Revised ID | Original parents | Classification | Primary domain → consumers | Candidate behavior | Status | Source / fit | Open OQ | Acceptance |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V2-RD-01 | FR-14, NFR-07 | Research objective | Procurement → Warehouse | Investigate whether supplier/product/order/transaction/warehouse relationships improve supplier-risk prediction against non-graph baselines. | Research candidate; selection open | P §9.1; MC §4.5; S UC-17; G A18 / Research | OQ-02, OQ-08, OQ-14, OQ-15 | AC-RD-01 |
| V2-RD-02 | FR-15, NFR-07 | Research objective | Procurement → Finance | Investigate combination of anomaly detection and business rules through ML-only, rules-only and combined comparisons. | Research candidate; selection open | P §9.2; MC §4.6; S UC-18; G A19 / Research | OQ-08, OQ-14, OQ-15 | AC-RD-02 |
| V2-RD-03 | FR-20 | Optional research | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Consider fine-tuning only if suitable data, time and scope are available, compared against RAG/prompt baseline. | Research candidate; selection open | P §14; MC §4.11; G A31 / Research | OQ-13, OQ-14, OQ-15 | AC-RD-03 |
| V2-VAL-01 | FR-28 | Dataset strategy/activity | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Assess permitted public, Odoo-generated, synthetic, document and controlled-simulation datasets for selected use cases and document limitations. | Proposal baseline; selection open | P §27; MC §5.5; G C07 / TBD | OQ-08, OQ-13, OQ-14 | AC-VAL-01 |
| V2-VAL-02 | FR-35, NFR-07 | Evaluation activity | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Define and evaluate each selected AI use case against an appropriate baseline with target, unit, decision point, label window, split, metrics and business owner. | Proposal baseline; selection open | P §15; MC §7; G C14 / Customize | OQ-02, OQ-07, OQ-08, OQ-14 | AC-VAL-02 |
| V2-VAL-03 | FR-39, NFR-16, NFR-17, NFR-20 | Validation activity | Shared → Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | Perform the source-defined Odoo validation protocol (T-01–06 mandatory; T-10, T-11 and T-12 optional, with T-11 scheduled alongside T-05) on the selected test environment and reassess mapped gates. | Survey candidate; selection open | S §§9,11.4; V1 §6.3; G C16 / TBD | OQ-05, OQ-06, OQ-14 | AC-VAL-03 |



## 4. AI functional contracts, business rules and data expectations

### 4.1 Predictive model contracts (proposal list, not approved models)

Each contract below is a candidate input/output definition, using P §§5–7, MC §§4.1–4.3,5.5,7, V1 §§4.1–4.4,14–15, S UC-01–09/18 and G A01–A09. **The specific unit/horizon/decision timing, data/label availability, feature definitions, split, owner and numeric acceptance threshold are not confirmed.** Suggested units, baselines and safeguards below are verification proposals, not additional committed features. A test fixture can check output shape/linkage, not prove model quality. All selected models require an approved evaluation protocol (V2-VAL-02), applicable explanation (V2-SH-03), and proposed write-back where approved (V2-SH-09). Actual training data is not evidenced.

| Candidate / canonical ID | Inputs and suggested unit/time | Output and consumer/decision | Quality evaluation proposal & unresolved gate |
|---|---|---|---|
| Demand forecasting / V2-SAL-04 | Historical dated order lines/products, selling units, stock context; product/time forecast before planning | Future product demand in agreed quantity unit/period; Sales planning/Inventory replenish input | Time-aware holdout, compare seasonal naive/native suggestion; MAE/RMSE/MAPE as applicable; aggregation/horizon and treatment of censored stockout demand TBD (OQ-02/08/14). |
| Customer churn / V2-CRM-03 | Customer/transaction/CRM activity history; customer at decision date | Probability of defined future churn; Sales/CRM retention | Define behavior/window and observation time; temporal split, recency/simple baseline; precision/recall/F1, ROC-AUC/PR-AUC and calibration as applicable (OQ-02/08/14). |
| Customer value or sales / V2-CRM-05 | Customer and sales records; entity, target/date/horizon pending | Expected value or expected sales as defined; sales/customer review | Do not collapse CLV, revenue and sales quantity; approved time-aware regression split, historical baseline and MAE/RMSE/MAPE as applicable (OQ-02/03/08/14). |
| Stockout risk / V2-INV-03 | Stock balances/moves, demand, replenishment/PO and lead-time history; product and agreed location/scope at decision date | Probability of stockout by agreed future window; Inventory risk/replenishment | Define actual stockout/window; compare native projected-stock rule and simple model; classification metrics/calibration, avoid future information (OQ-02/08/14). |
| Supplier risk / V2-PUR-03 | Supplier/product/order, actual receipts, transactions/quality history; supplier at decision date | Risk score/category for agreed target (e.g. risk definition pending); procurement ranking | Define label/scale and unit; temporal split, vendor-performance rule/tabular baseline; classification metrics/calibration as applicable. Graph experiment V2-RD-01 separate (OQ-02/08/14). |
| Payment/financial risk / V2-FIN-04 | Invoices, due/settlement dates, payment/transaction/party history; unit (invoice/customer/etc.) pending | Probability of defined risk; Finance collection review, not credit decision | Payment delay vs broader risk unresolved; define label/horizon, compare native overdue rule/simple baseline, classification metrics if target is classification; distinct timing regression only if approved (OQ-02/04/08/14). |
| Transaction anomaly / V2-FIN-06 | Transaction and change history, relevant business context/rules; transaction at review/decision date | Anomaly score; Finance/Procurement review | Approved anomaly scope, reviewed outcomes/controlled simulations; compare rules-only/unsupervised baseline, appropriate detection/false-positive metrics; do not infer fraud. Hybrid R&D separate (OQ-02/08/14). |
| Product/customer recommendation / V2-CRM-06 | Product/customer orders and interaction history; recommendation context and timestamp | Ranked eligible items/customers; Sales/CRM recommendation | Define target/entity/eligibility and decision; chronological/relevant split, popularity/rule baseline, ranking metrics/business relevance TBD (OQ-02/08/14). |

All eight model contracts respect source provenance, access and current model/version where needed for reproducibility. Proposed common boundary: stale, missing, invalid or unsupported inputs/outputs are indicated as unavailable or qualified; do not synthesize a score, action or evidence to fill a missing ERP record. Return to authorized native/manual review. Exact freshness/out-of-distribution thresholds and escalation policies are unresolved. Do not assume synthetic/demo history is sufficient for real-world model performance. Quality evaluation must disclose data provenance, leakage control, actual labels and limitations.

### 4.2 Alert types and decisions

V2-SH-04 is the shared alert behavior; the seven entries are **variants, not seven new models** (P §8; MC §4.4; G A11–A17). A selected variant is usable only when threshold/severity/owner/recommended response are defined. No arbitrary severity or numeric thresholds introduced.

| Variant | Consuming domain | Source signal | Expected observable evidence in proposed AC-SH-04 fixture |
|---|---|---|---|
| High churn probability | CRM/Sales | V2-CRM-03, V2-CRM-04 | Customer, score and agreed retention response. |
| Increasing supplier risk | Procurement | V2-PUR-03, V2-PUR-04 | Previous/current comparable risk and supplier recommendation. |
| High stockout probability | Inventory | V2-INV-03, V2-INV-04 | Product/scope, score, risk window and recommended replenishment review. |
| Unusual transactions | Finance | V2-FIN-06 | Transaction ID, score/evidence and review action, not fraud accusation. |
| Procurement process anomalies | Procurement | V2-FIN-06 or agreed business rules (exact process definition TBD) | Purchase/process reference and rule/score evidence. |
| Financial credit/payment risk | Finance | V2-FIN-04, V2-FIN-05 | Chosen risk target, payment/customer context and collection review; blocked on OQ-04. |
| Operational performance degradation | Shared; Sales/Inventory mapped in M | Agreed business measure not specified | Blocked until measure, comparison rule and owner decided; no extra model or KPI invented. |

### 4.3 Decision/knowledge/agent behavioral boundaries

| Rule or boundary | Canonical requirement | Source / status |
|---|---|---|
| Predictions can inform optimization but do not authorize execution. Four domains: inventory replenishment, supplier allocation, logistics scheduling, generic resource allocation (resource/owner TBD). Feasible constraints/objective and baseline must be specified. | V2-INV-05, V2-PUR-05, V2-LOG-02, V2-SH-05, V2-GOV-03 | P §10; MC §4.7; G A20–23; proposal baseline |
| Copilot structured facts come from controlled ERP tools; policy answers come from authorized unstructured knowledge; if evidence is inadequate, report limitation. | V2-SH-02, V2-SH-06, V2-SH-08 | P §§11–12,18; MC §§4.8–4.9,6.2; fallback is proposed derived check |
| Unified RAG services the policies/SOPs/manuals/guidelines/HR/operations/product corpus; actual corpus owners, access restrictions and document selection are unresolved. Embedding method evaluation retained as original proposal consideration, not a system-design decision. | V2-SH-08, V2-VAL-02 | P §12; MC §4.9; OQ-13/14 |
| Candidate agents: shared Sales/CRM, Inventory incl. Warehouse, Procurement, Finance/Ops, Logistics. Agent selection/count (4–5 in proposal), tool boundaries, precise actionable operations and rules are open. | V2-SAL-05, V2-INV-06, V2-PUR-06, V2-FIN-07, V2-LOG-03; V2-SH-07; V2-GOV-01, V2-GOV-03 | P §13; MC §4.10; S §11.2; proposal baseline |
| Project-level approval for sensitive/high-impact AI action must be effective at execution boundary, not only prompting or UI advisory. Reject/deny/changed state must not lead to a write. Native Odoo auto-trigger/approval issues require demonstration. | V2-GOV-01, V2-GOV-02, V2-GOV-03, V2-GOV-05, V2-GOV-06, V2-VAL-03 | P §19; S AUT-05, AMB-12; G C08–11; exact cases TBD |
| Proposed fallback for unsupported instructions, missing records, repeated/stale operations or untrusted retrieved content: don't execute an uncontrolled action; ask for review or continue approved native workflow. | V2-SH-02, V2-SH-06, V2-SH-07, V2-GOV-01, V2-GOV-03, V2-GOV-04, V2-GOV-05, V2-GOV-06 | Derived verification check for P §§11,13,18–19, not final detailed exception policy |

### 4.4 Data domain contract (requirements detailed in §3.9)

| Domain | Business objects and authoritative inputs | Related use |
|---|---|---|
| Sales/CRM | Customers, quotations/orders and lines, products, opportunity/activities/history, dates; Odoo records | Demand, churn, value, recommendations and Sales/CRM |
| Inventory/Warehouse | Products, balance, location/warehouse, planned/actual stock movements and replenishment | Stockout, replenishment, warehouse coordination |
| Procurement | Supplier, products, PO/receipt, delivery and quality history where available, transactions | Supplier risk, allocation, graph research, procurement |
| Finance | Invoices/bills, actual payments/due dates, transaction/change history and parties | Payment risk, anomaly, follow-up |
| HR | Employee records and approved HR policy docs; field access restricted | Employee review/policy Q&A |
| Logistics | Shipment/delivery, destination/route, vehicle/constraints if available; warehouse stock/readiness | Native dispatch, route/schedule, agent |
| Shared | Authorized metadata/relations, timestamps, data quality, versioned features, docs and policies; events/actions/approvals | Data foundation, retrieval, evaluation, governance |

Inputs are from P §22–27 and S §3.4/6A (V1 §15.2). Proposed contract preserves the difference between current transactional state and historical data. Raw preservation, quality, normalization, canonical representation, curated snapshots, analytical history and feature versions are separate data behaviors. Details of schema, data lineage implementation, volume, field maps, ownership, retention, historical depth, deletion tracking, and access path are unresolved. DS constraints, version/edition and source access must be verified. V2-VAL-01 requires data feasibility evidence before model approval; no actual dataset or labels have been demonstrated.

## 5. Non-functional requirements and constraints

The existing V1 extracted 23 NFR-like statements, but not all are quality goals. This section retains their classification and link to canonical behaviors; §8.2 captures exact original status and disposition. Broad controls are stated in §3.9 and tested via §7; avoid creating duplicate FRs. All numerical targets are TBD unless the source provides an actual approved target (none for product performance). No promise of SLA, throughput, backup recovery, availability, accessibility, browser/device coverage or formal certification; source does not specify them.

| Quality/control area | Candidate requirement or verification focus | Canonical link / source |
|---|---|---|
| Security and permission fidelity | Role-based authorization and scoped tools; denied users/fields cannot leak or mutate state; actual Odoo restriction tests. | V2-GOV-01, V2-GOV-04, V2-GOV-05, V2-GOV-06, V2-SH-02, V2-VAL-03; NFR-01/06/17/18; P §19; S SEC-01–11 |
| Human oversight and auditability | Explicit approval before sensitive actions; immutable attributable significant-action audit, with integrity and approval-linked checks. | V2-GOV-02, V2-GOV-03; NFR-02/03; P §19 |
| Explainability and groundedness | Applicable ML explanations, actual returned ERP facts or context documents; do not hallucinate or claim causal explanation. | V2-SH-03, V2-SH-06, V2-SH-08; NFR-04/05; P §§7,11–12 |
| Data quality and reproducibility | Validation/normalization and versioned feature lineage; demonstrate reproducible point-in-time data. | V2-DATA-01, V2-DATA-02, V2-DATA-03, V2-DATA-04, V2-DATA-05, V2-DATA-06, V2-DATA-07, V2-OPS-01; NFR-10; P §§22–23 |
| AI evaluation and model quality | Baseline comparisons, suitable metrics, data/label verification and continuous evaluation. Thresholds and owners TBD. | V2-VAL-01, V2-VAL-02, V2-RD-01, V2-RD-02, V2-RD-03; NFR-07; P §15; MC §7 |
| Observability and performance/cost | Track model operations, prompt versions, latency and token/cost and quality. No numeric per-call/response or drift target defined. | V2-OPS-01, V2-OPS-02; NFR-08/09/11/12; P §§25–26 |
| Maintainability/modularity | A custom UI may use existing ERP operations. A separate service may use another language. Changing an AI provider or worker should leave unrelated clients and the ERP core deployable as they are. | V2-QUAL-01, owner direction, NFR-14 |
| Scalability and tenant isolation | Support multiple isolated tenants across ERP records, documents, AI context, background work and audit data. Allow custom components to evolve and scale independently as usage grows. Capacity targets and deployment topology remain open. | Owner decision, [AGENTS.md](AGENTS.md), §§1–2, NFR-13/15 |
| Integration reliability and platform limits | No documented guarantee for survey webhook delivery/order/retries; validate rate/transport/access in chosen deployment rather than promise SLA. | V2-SH-02, V2-GOV-06, V2-VAL-03; NFR-16/17/20; S INT-03/05, SEC-09–11 |
| Localization | Egypt localization exists in survey; Arabic UI/AI support insufficient evidence and no project-specific Arabic requirement. | §9; NFR-19; S OPS-05 |
| Team/academic/research integrity | Team, schedule conflict and budget historical, college deliverables separate; no novelty/implementation claims without evidence. | §2/9; NFR-21–23; MC §1.1/9; RG/DI/EF |


## 6. Eight principal module use cases

These are **proposed handoff scenarios**, derived from proposal scope, module mappings, documented native capabilities and the assignment. They are not validated current company processes. The primary actor in each is a suggested business responsibility (role names/permissions TBD, OQ-10/12); no new formal roles or separate agents are established. All actions are subject to GOV-01–04 and SH-01–02; a selected AI feature is conditional, not required to run the native base. The scenario does not settle OQ-07/15. In each case the native ERP record remains authoritative. For missing/stale/conflicting AI evidence, the proposed safe fallback is to show the limitation and continue the permitted native/manual path without an AI action. This fallback and the acceptance scenarios are analyst-derived verification proposals, not newly approved scope.

<a id="muc-sal"></a>

### 6.1 MUC-SAL — Review demand and process a sales order

- **Goal:** process a customer quotation/order with access to relevant sales performance and, if selected, demand insight to support planning.
- **Primary actor:** authorized user performing sales work (proposed Sales representative responsibility); customer acceptance is an external business event, inventory/finance users are downstream, not separate roles created here.
- **Trigger:** customer request/quotation or review of a sales opportunity leading to a quotation.
- **Native Odoo features:** Sales quotations, confirmation, orders and reporting (O1; M §1.1).
- **AI solutions:** demand forecast (SAL-04); optional shared Sales/CRM agent and related CRM recommendations, not required for order confirmation.
- **Preconditions/data:** customer, product, terms, authorized access, configured Sales flow; if AI selected, approved history/target and valid model evidence (OQ-02/08).
- **Sources:** P §§5–6,11,13,17,19; M §§1,2; S UC-01/12; G N01,A01,A26; O1.

| Step | Actor/system behavior and observable state | Requirement | Fit |
|---|---|---|---|
| 1 | User opens customer/product and reviews relevant sales history/performance. | V2-SAL-03 | Native |
| 2 | If selected, AI returns demand estimate for the relevant product/period and applicable explanation; user uses it as planning context, not guaranteed availability. | V2-SAL-04, V2-SH-03 | AI |
| 3 | User prepares a quotation with agreed lines/terms; if using the selected Sales/CRM agent, it prepares permitted information/actions only. | V2-SAL-01, V2-SAL-05 | Native/optional AI |
| 4 | Following acceptance, permitted confirmation is performed via native workflow. If AI initiates a sensitive action, explicit approval precedes execution. | V2-SAL-02, V2-GOV-03 | Native/shared |
| 5 | ERP shows linked confirmed order and configured downstream handoff; authorized user checks status. | V2-SAL-02, V2-SH-01, V2-GOV-02 | Native/shared |

- **Expected outcome:** confirmed order linked to quotation, with configured downstream delivery/invoice implications; AI insight is distinct from transactional confirmation.
- **Alternative:** quote not accepted/invalid or actor denied → no confirmed order; if forecast unavailable, user may continue native sales workflow. Do not promise stock allocation without checking Inventory.
- **Handoffs:** CRM opportunity/customer context; Inventory/Warehouse/Logistics delivery records and Finance invoicing according to native configuration. Owner and exact policies TBD.

<a id="muc-crm"></a>

### 6.2 MUC-CRM — Review customer relationship and plan retention

- **Goal:** review customer history/opportunities, identify retention priority where the churn capability is selected, and plan a follow-up.
- **Primary actor:** authorized user responsible for customer relationships (proposed CRM/sales responsibility; may be same user as Sales).
- **Trigger:** customer/opportunity review or a selected churn alert.
- **Native Odoo features:** customer/opportunity records, pipeline, activities, native lead scoring where appropriate (O2; S AI-N10).
- **AI solutions:** customer churn/retention priority; optional CLV/value and ranked recommendations; Sales/CRM agent; explanations and alerts.
- **Preconditions/data:** authorized customer/interactions/order history; defined churn label/window (OQ-02/08); CLV/sales distinction unresolved (OQ-03).
- **Sources:** P §§5–8,13,17; MC §4; M §2; S UC-02/03/07/12; G N02,A02–03,A08,A26; O2.

| Step | Actor/system behavior and observable state | Requirement | Fit |
|---|---|---|---|
| 1 | User opens the customer, interactions and relevant opportunity/activity records. | V2-CRM-01, V2-CRM-02 | Native |
| 2 | If selected, AI returns existing customer churn probability with applicable explanation; native lead conversion probability is a distinct output. | V2-CRM-03, V2-SH-03 | AI |
| 3 | AI presents retention priority and recommended action; optional alert directs the user to the same customer. | V2-CRM-04, V2-SH-04 | AI/custom |
| 4 | User reviews recommendation and may prepare or schedule an appropriate native follow-up, optionally assisted by the shared Sales/CRM agent; sensitive AI action requires approval. | V2-CRM-02, V2-SAL-05, V2-GOV-03 | Native/optional AI |
| 5 | User confirms allowed activity/action or leaves it unchanged; activity and significant AI action outcomes are visible/auditable. | V2-CRM-02, V2-GOV-02 | Native/shared |

- **Expected outcome:** customer review and permitted follow-up recorded (or explicitly not taken); churn score/recommendation traceable to evidence if selected.
- **Alternative:** no usable customer history or no alert → native follow-up still available; model-derived action is not executed. Value/recommendation outputs V2-CRM-05/06 may supplement step 3 only after targets selected; not required by this scenario.
- **Handoffs:** Sales consumes shared customer insight rather than training duplicate models.

<a id="muc-inv"></a>

### 6.3 MUC-INV — Review stock and prepare replenishment

- **Goal:** detect replenishment need and decide whether to prepare a purchase/replenishment recommendation.
- **Primary actor:** authorized user responsible for stock planning (proposed Inventory responsibility).
- **Trigger:** periodic stock review or a selected high-stockout-risk alert.
- **Native Odoo features:** product quantities/movements, projected stock and reordering rules, MTO/MPS as configured (M §3.1; O3).
- **AI solutions:** stockout risk, shared demand forecast, explanations, stockout alert, replenishment optimization and Inventory agent if selected.
- **Preconditions/data:** product and stock scope, authorized movement history, replenishment rules; approved target/horizon, demand/lead-time history, constraints for optimizer.
- **Sources:** P §§5–8,10,13,17,19; M §3; S UC-01/04/11/22/23; G N03,A01,A04,A13,A20,A27.

| Step | Actor/system behavior and observable state | Requirement | Fit |
|---|---|---|---|
| 1 | User reviews product balances, planned movements and configured native reorder suggestion. | V2-INV-01, V2-INV-02 | Native |
| 2 | If selected and data fit, AI returns future demand and stockout probability with evidence; alert may surface priority. | V2-SAL-04, V2-INV-03, V2-SH-03, V2-SH-04 | AI |
| 3 | AI presents inventory requirement, risk/priority and replenishment recommendation; if optimizer selected, proposed order quantity obeys agreed constraints. | V2-INV-04, V2-INV-05 | AI/custom |
| 4 | User reviews recommendation against native stock facts and decides to prepare/forward it (optional Inventory agent assistance). | V2-INV-06, V2-SH-07, V2-GOV-03 | Native/AI/shared |
| 5 | ERP action occurs only if authorized and required approval received; otherwise no purchase/stock mutation. The recommendation or approved handoff is traceable. | V2-SH-01, V2-GOV-02, V2-GOV-03 | Shared |

- **Expected outcome:** evidence-based replenishment decision and, if chosen/authorized, handoff to Procurement; no artificial stock increase or unapproved PO. Procurement owns purchase confirmation; Warehouse records actual receiving.
- **Alternative:** insufficient data or infeasible plan → show limitation, rely on native replenishment review; rejection/denial leaves protected ERP state unchanged.
- **Handoffs:** forecast from Sales; PO preparation in Procurement; actual moves in Warehouse/Inventory.

<a id="muc-pur"></a>

### 6.4 MUC-PUR — Evaluate suppliers and prepare a purchase order

- **Goal:** evaluate suppliers for a purchase requirement and prepare an appropriate PO using authorized records.
- **Primary actor:** authorized user responsible for purchasing (proposed procurement responsibility).
- **Trigger:** a replenishment/purchase request or planned supplier/order review.
- **Native Odoo features:** supplier information, RFQ/PO workflow and Purchase Analysis (M §4.1; O4).
- **AI solutions:** supplier risk score and ranking; optional supplier allocation, procurement anomaly alert, Procurement agent; GNN experiment is not a required live dependency.
- **Preconditions/data:** authorized purchase need, product quantities and eligible suppliers; supplier/PO receipt and quality history if available; risk label, cost/capacity and approval rules TBD.
- **Sources:** P §§5–10,13,17,19; M §4; S UC-05/10/17/18/23; G N04,A05,A18,A19,A21,A28; O4.

| Step | Actor/system behavior and observable state | Requirement | Fit |
|---|---|---|---|
| 1 | User reviews purchase need, suppliers and native purchase performance/records. | V2-PUR-01 | Native |
| 2 | If selected, AI scores supplier risk and shows ranking/recommendation with applicable evidence. | V2-PUR-03, V2-PUR-04, V2-SH-03 | AI |
| 3 | If selected, allocation recommendation compares eligible suppliers under agreed constraints; anomaly/risk alert is displayed when rules trigger. | V2-PUR-05, V2-FIN-06, V2-SH-04 | AI |
| 4 | User prepares RFQ/PO with selected supplier, product and amount/quantity; optional agent prepares the authorized draft. | V2-PUR-02, V2-PUR-06 | Native/AI |
| 5 | When valid business conditions and required approvals are satisfied, authorized native confirmation occurs and its outcome is audited. | V2-PUR-02, V2-GOV-03, V2-GOV-02 | Native/shared |

- **Expected outcome:** valid confirmed PO, or retained non-confirmed proposal/RFQ if review pending; receipt and billing follow selected configuration.
- **Alternative:** insufficient history or infeasible allocation → user compares native supplier info, no invented risk; denied/rejected action cannot confirm PO. Research outputs only if demonstrated and separately selected.
- **Handoffs:** Inventory purchase need, Warehouse receipt, Finance bill/payment workflow.

<a id="muc-fin"></a>

### 6.5 MUC-FIN — Review an invoice and payment risk/anomaly

- **Goal:** review recorded invoice and payment status, surface risk/anomaly information if selected, and decide an allowed follow-up.
- **Primary actor:** authorized user responsible for finance operations (proposed; no invented authority to post/pay).
- **Trigger:** invoice/bill review, payment follow-up or selected anomaly/risk alert.
- **Native Odoo features:** invoicing, payments, reporting, duplicate warnings/OCR and audit/follow-up subject to edition/configuration (M §5; O5).
- **AI solutions:** payment/financial risk and anomaly detection, applicable explanation, alerts, Finance/Operations agent; neuro-symbolic experiment is separate.
- **Preconditions/data:** invoice/payment history, source transaction, permitted party records; final payment risk vs delay target and labels TBD (OQ-04), approved rules.
- **Sources:** P §§5–9,13,17,19; M §5; S UC-06/13/18; G N05,A06,A07,A19,A29; O5.

| Step | Actor/system behavior and observable state | Requirement | Fit |
|---|---|---|---|
| 1 | User opens relevant invoice/bill and recorded payment information from ERP; optional native OCR/duplicate check if configured. | V2-FIN-01, V2-FIN-02 | Native |
| 2 | User reviews actual due/payment and relevant financial reports; no undefined KPI presented as agreed measure. | V2-FIN-02, V2-FIN-03 | Native |
| 3 | If chosen target/data support it, AI shows risk and derived collection priority and/or anomaly score, applicable evidence and alert. | V2-FIN-04, V2-FIN-05, V2-FIN-06, V2-SH-03, V2-SH-04 | AI |
| 4 | User decides on permitted follow-up or prepares action, optionally with Finance agent; any sensitive AI-initiated operation requires explicit approval. | V2-FIN-07, V2-SH-07, V2-GOV-03 | AI/shared |
| 5 | Authorized native workflow records actual permitted action/status; significant AI actions/outcome logged. | V2-FIN-01, V2-FIN-02, V2-GOV-02 | Native/shared |

- **Expected outcome:** invoice/payment review with verified ERP status and recorded decision/outcome; a risk score is not proof of fraud or payment and cannot trigger unapproved posting.
- **Alternative:** undefined/missing data, suspected anomaly or no approval → show limitation, hold AI action and continue authorized manual review; status remains actual recorded state.
- **Handoffs:** Sales and Procurement supply source orders; actual accounting/payment decisions remain governed.

<a id="muc-hr"></a>

### 6.6 MUC-HR — Review employee information and authorized HR policy

- **Goal:** retrieve/manage an employee record for selected HR work and consult relevant authorized policy if unified RAG is selected.
- **Primary actor:** authorized user handling employee records (proposed HR responsibility).
- **Trigger:** request to review or update employee information and/or related policy.
- **Native Odoo features:** Employees records and configured schedules/attendance only where selected (O6, O6a).
- **AI solutions:** shared Copilot/policy retrieval only; no HR-specific ML, alerts, decision automation or independent HR agent in sources.
- **Preconditions/data:** valid employee or approved new-record details, authorized field access; selected policy docs and corpus permissions if retrieval is enabled.
- **Sources:** P §§11–12,17,19; M §6; S UC-15/16; G N06,A25; O6/O6a.

| Step | Actor/system behavior and observable state | Requirement | Fit |
|---|---|---|---|
| 1 | User opens the permitted employee record or prepares valid employee information. | V2-HR-01, V2-GOV-01 | Native/shared |
| 2 | If selected, user asks a relevant HR policy question; shared retrieval uses permitted documents and provides grounded content or limitation. | V2-SH-06, V2-SH-08 | AI/shared |
| 3 | User reviews the permitted record and policy guidance; if update is needed, performs authorized native operation. | V2-HR-01, V2-GOV-04 | Native/shared |
| 4 | ERP displays the stored employee information or unchanged state if no update; unauthorized details stay protected. | V2-HR-01, V2-SH-01, V2-GOV-01 | Native/shared |

- **Expected outcome:** permitted employee review/update and, optionally, grounded HR policy answer; no person-selection decision delegated to AI.
- **Alternative:** restricted employee field or policy → deny/no unsupported answer; if RAG unavailable, use the native workflow and authorized human policy source.
- **Handoffs:** shared retrieval/data protection; no additional HR customization invented. Exact HR operations remain open.

<a id="muc-whs"></a>

### 6.7 MUC-WHS — Review and validate warehouse stock movement

- **Goal:** review a planned receipt/transfer and record an authorized physical stock movement in the native ERP.
- **Primary actor:** authorized user handling warehouse operations (proposed; may overlap Inventory).
- **Trigger:** planned receipt, internal transfer or warehouse movement requiring processing.
- **Native Odoo features:** Inventory/WMS warehouse/location records, operation types, stock moves, configured receipt/delivery routes (O3,O7).
- **AI solutions:** optional Inventory agent coordination only; warehouse entity for GNN is research data, not a warehouse AI feature.
- **Preconditions/data:** configured warehouse/location, planned move with product and quantities, permissions.
- **Sources:** P §§13,17,19; M §7; S UC-11/14/17; G N07,A27; O3/O7.

| Step | Actor/system behavior and observable state | Requirement | Fit |
|---|---|---|---|
| 1 | User opens warehouse/location and relevant planned move/receipt. | V2-WHS-01, V2-INV-01 | Native |
| 2 | User verifies source/destination, actual quantity and applicable operation; optional selected Inventory agent assists with coordination, not physical confirmation. | V2-WHS-02, V2-INV-06 | Native/AI |
| 3 | Authorized user validates completed movement after actual goods movement and native validation; sensitive AI-initiated action needs approval. | V2-WHS-02, V2-GOV-03 | Native/shared |
| 4 | ERP records movement state and resulting location/balance; user checks stock effect once. | V2-WHS-02, V2-INV-01, V2-SH-01 | Native/shared |

- **Expected outcome:** traceable completed move and resulting inventory state consistent with native ERP; no duplicated Warehouse database or independent inventory write.
- **Alternative:** quantity mismatch or insufficient physical confirmation → follow configured native exception path; no fabricated completed movement. Exact backorder/reversal policy deferred.
- **Handoffs:** Procurement supplies expected receipt; Inventory consumes stock state; Logistics handles shipment scheduling/delivery.

<a id="muc-log"></a>

### 6.8 MUC-LOG — Review and schedule an outbound delivery

- **Goal:** organize and monitor delivery of a selected order, using native dispatch and optional optimized routing.
- **Primary actor:** authorized user handling shipping/delivery (proposed logistics responsibility).
- **Trigger:** ready delivery order or dispatch planning review.
- **Native Odoo features:** delivery orders, configured shipping/dispatch, load/capacity/fleet where enabled (O7,O8).
- **AI solutions:** Logistics Agent and route/scheduling optimization if selected.
- **Preconditions/data:** authorized delivery record, destination, warehouse readiness; if optimizer selected, valid route/stops/time/capacity data and constraints.
- **Sources:** P §§10,13,17,19; M §8; S UC-14/23; G N08,A22,A30; O7/O8.

| Step | Actor/system behavior and observable state | Requirement | Fit |
|---|---|---|---|
| 1 | User opens relevant delivery and reviews actual readiness, destination and current status. | V2-LOG-01, V2-WHS-01 | Native |
| 2 | User reviews dispatch/load information available in configured Odoo; if selected, optimizer proposes feasible route/schedule. | V2-LOG-01, V2-LOG-02 | Native/AI |
| 3 | User reviews proposed schedule; optional Logistics agent prepares only authorized scheduling actions. | V2-LOG-03, V2-SH-07 | AI/shared |
| 4 | Required approvals and native validations applied before any sensitive update; shipment completion is recorded only when actual shipped/delivered event is confirmed according to selected workflow. | V2-LOG-01, V2-GOV-03 | Native/shared |
| 5 | User retrieves actual ERP delivery state; significant AI action outcome audited. | V2-LOG-01, V2-GOV-02 | Native/shared |

- **Expected outcome:** permitted schedule/dispatch or observed delivery outcome, linked to originating order/move; no shipment falsely marked completed.
- **Alternative:** missing travel/capacity inputs or infeasible route → manual native dispatch; rejected/unauthorized action does not update shipment.
- **Handoffs:** Sales order, Warehouse readiness/actual movement and Inventory state; Finance remains configured downstream where relevant.


## 7. Acceptance criteria and verification

**All criteria are proposed, not executed.** A planned criterion is a functional or documentary check with a suitable authorized fixture, conditional on scope selection and configuration. A blocked criterion is not a passed check and cannot be accepted until its gate is resolved. Testable output shape, provenance, state changes and access constraints do not establish model quality. The evaluation gate V2-VAL-02 applies to all selected AI functions; V2-VAL-03 applies to actual Odoo paths. No numeric threshold invented. Tests proposed for rejection/denial check safety, not a complete exception catalog.

| Criterion | Requirement | State | Proposed observable verification | Gate / notes |
| --- | --- | --- | --- | --- |
| AC-SAL-01 | V2-SAL-01 | planned | Valid customer/product fixture: create quotation and retrieve the same stored customer, line quantities and terms; invalid or unauthorized attempt does not create a valid quotation. | Not executed; scope, data and configuration contingent |
| AC-SAL-02 | V2-SAL-02 | planned | Given an accepted valid quote, confirm using native workflow; verify linked sales order with same lines; rejected/unauthorized confirmation creates no confirmed order. Downstream delivery/invoice depends on configuration. | Not executed; scope, data and configuration contingent |
| AC-SAL-03 | V2-SAL-03 | planned | Filter a report for fixture period/customer; compare reported records/aggregates to authorized orders; do not expose inaccessible orders. | Not executed; scope, data and configuration contingent |
| AC-SAL-04 | V2-SAL-04 | planned | Given approved target, granularity, horizon and valid historical inputs, request prediction; result identifies product, period and demand estimate in the defined unit; insufficient input does not become a fabricated forecast. | Not executed; scope, data and configuration contingent |
| AC-CRM-01 | V2-CRM-01 | planned | Given an authorized customer/opportunity, create or retrieve the linked record and interaction; verify records remain linked; deny unauthorized access. | Not executed; scope, data and configuration contingent |
| AC-CRM-02 | V2-CRM-02 | planned | Update a permitted opportunity/activity in a fixture; verify selected stage/activity and interaction history; no unrelated opportunity is altered. | Not executed; scope, data and configuration contingent |
| AC-CRM-03 | V2-CRM-03 | planned | Given target definition/window and permitted customer history, return a customer-linked probability in [0,1]; missing sufficient history produces an unavailable result, not a false probability. | Not executed; scope, data and configuration contingent |
| AC-CRM-04 | V2-CRM-04 | planned | Given fixture churn score and approved ranking/action rules, show customer risk and resulting priority/recommendation with evidence; changes in scores affect ranking according to rules; no action executes from score alone. | Not executed; scope, data and configuration contingent |
| AC-CRM-05 | V2-CRM-05 | blocked | Blocked until target and unit are selected: use fixture for that target; verify returned entity, horizon and value in approved unit against output contract; unsupported target not silently substituted. | OQ-03/08: prediction target, history and labels not settled |
| AC-CRM-06 | V2-CRM-06 | planned | With valid eligible entities and defined context, request ranked results; verify identifiers, order and eligibility against agreed policy; unavailable inputs do not return invented entities. | Not executed; scope, data and configuration contingent |
| AC-INV-01 | V2-INV-01 | planned | Compare retrieved product quantity/location context and moves to fixture ERP records; restrict inaccessible data. | Not executed; scope, data and configuration contingent |
| AC-INV-02 | V2-INV-02 | planned | Given scheduled inbound/outbound movements and applicable rule configuration, compare projected stock and rule-driven suggestion to native result; do not label it a probabilistic forecast. | Not executed; scope, data and configuration contingent |
| AC-INV-03 | V2-INV-03 | planned | Given target/window and valid stock, movement and demand data, return a product/scope-linked probability in [0,1]; insufficient data makes score unavailable, not zero risk. | Not executed; scope, data and configuration contingent |
| AC-INV-04 | V2-INV-04 | planned | Given fixture predictions and agreed rules, present traceable recommendation and priority for the correct product; no purchase order is created solely by displaying it. | Not executed; scope, data and configuration contingent |
| AC-INV-05 | V2-INV-05 | planned | With defined objective/constraints and fixture demand/lead time, verify proposed quantity against constraints and baseline comparison; infeasible input yields no executable plan. | Not executed; scope, data and configuration contingent |
| AC-PUR-01 | V2-PUR-01 | planned | Retrieve fixture supplier, purchase history and available vendor performance information; compare to native records, respect access. | Not executed; scope, data and configuration contingent |
| AC-PUR-02 | V2-PUR-02 | planned | For an accepted valid RFQ/order fixture, confirm only when applicable validations and approvals are satisfied; verify supplier, products, quantities, linked receipt expectation where configured; otherwise no confirmed PO. | Not executed; scope, data and configuration contingent |
| AC-PUR-03 | V2-PUR-03 | planned | Using eligible supplier history and approved risk definition, return supplier-linked risk output in approved scale/category; show unavailable rather than inventing missing data. | Not executed; scope, data and configuration contingent |
| AC-PUR-04 | V2-PUR-04 | planned | Given valid candidate suppliers and approved ranking rules, compare displayed order/recommendation against scores and constraints; no vendor selected automatically from score alone. | Not executed; scope, data and configuration contingent |
| AC-PUR-05 | V2-PUR-05 | planned | Given demand, eligible suppliers and approved constraints/objective, verify allocation meets quantities/capacity/risk rules and compare to baseline; no feasible allocation yields no executable plan. | Not executed; scope, data and configuration contingent |
| AC-FIN-01 | V2-FIN-01 | planned | Given source order or bill fixture, create/retrieve draft with matching source, party and amount; invalid or unauthorized record cannot be posted. | Not executed; scope, data and configuration contingent |
| AC-FIN-02 | V2-FIN-02 | planned | Given invoice and valid approved payment fixture, verify native recorded payment/status and linked transaction; absence of payment cannot be shown as paid. | Not executed; scope, data and configuration contingent |
| AC-FIN-03 | V2-FIN-03 | planned | Compare native report totals to fixture transactions; KPI-specific validation blocked until definitions/owners approved; no invented KPI. | Not executed; scope, data and configuration contingent |
| AC-FIN-04 | V2-FIN-04 | blocked | Blocked on risk target and label/window: request score with valid authorized invoice/payment history; verify target/unit/record and probability [0,1]; no unsupported score. | OQ-04/08: target/horizon and validated data unknown |
| AC-FIN-05 | V2-FIN-05 | blocked | Blocked on risk target and collection policy: compare fixture ordering and recommendations against agreed rules; no automatic financial commitment. | OQ-04/12: priority rule and decision owner unknown |
| AC-FIN-06 | V2-FIN-06 | planned | Given normal and reviewed anomalous transaction fixtures, verify score is associated with correct transaction and scale; unavailable or unsupported input flagged; performance assessed separately. | Not executed; scope, data and configuration contingent |
| AC-HR-01 | V2-HR-01 | planned | Create or update a permitted employee fixture with valid required data; verify stored record and denied access to restricted fields. Attendance/schedules only if selected. | Not executed; scope, data and configuration contingent |
| AC-WHS-01 | V2-WHS-01 | planned | With configured warehouse/location fixture, show correct location and stock information; no separate conflicting quantity is introduced. | Not executed; scope, data and configuration contingent |
| AC-WHS-02 | V2-WHS-02 | planned | Validate a permitted receipt or transfer fixture; verify move state, quantity and source/destination change once; invalid or denied move has no completed state. | Not executed; scope, data and configuration contingent |
| AC-LOG-01 | V2-LOG-01 | planned | Given linked delivery fixture, retrieve correct destination and delivery state; validate actual shipment only through authorized native transition; unsent shipment is not marked shipped. | Not executed; scope, data and configuration contingent |
| AC-LOG-02 | V2-LOG-02 | planned | Given valid stops, time/travel and vehicle/constraint fixtures, verify suggested route satisfies chosen constraints; infeasibility or missing inputs yields no executable route. | Not executed; scope, data and configuration contingent |
| AC-SH-01 | V2-SH-01 | planned | Given a fixture ERP record and AI recommendation, compare authoritative state before and after recommendation; only a valid controlled ERP action changes it. | Not executed; scope, data and configuration contingent |
| AC-SH-02 | V2-SH-02 | planned | Use test users to request record reads and business actions; verify permitted requests use controlled interface, denied requests/attempted direct access cannot access or mutate state. | Not executed; scope, data and configuration contingent |
| AC-SH-03 | V2-SH-03 | planned | On a supported model/fixture, match global/local contributions and narrative to actual prediction and features; unavailable explanation labeled; no causal or LLM-reasoning claim. | Not executed; scope, data and configuration contingent |
| AC-SH-04 | V2-SH-04 | planned | For approved trigger/owner and fixture crossing rule, verify evidence, severity, recommendation and notification/audit; non-triggering fixture produces no triggered alert; no unapproved action. | Not executed; scope, data and configuration contingent |
| AC-SH-05 | V2-SH-05 | blocked | Blocked until resource and constraints defined: compare plan with approved constraints/baseline; infeasible case must not execute. | OQ-07: resource domain, objective and constraints unspecified |
| AC-SH-06 | V2-SH-06 | planned | Ask fixture business question and policy question; reconcile answer with retrieved authorized records/documents; unavailable, conflicting or inaccessible evidence yields a qualified/no answer, not invented ERP state. | Not executed; scope, data and configuration contingent |
| AC-SH-07 | V2-SH-07 | planned | Ask to prepare a fixture sensitive action; verify pending proposal/status and unchanged transaction before approval; follow status to permitted outcome through GOV-03. | Not executed; scope, data and configuration contingent |
| AC-SH-08 | V2-SH-08 | planned | Ask fixture HR/purchase policy question; verify returned answer matches relevant allowed source; restricted/missing doc does not leak or produce unsupported answer; repeat using accessible corpus only. | Not executed; scope, data and configuration contingent |
| AC-SAL-05 | V2-SAL-05 | planned | Given eligible records and approved tool list, complete permitted analysis/preparation; verify selected record and unchanged protected records, reject unauthorized mutation. | Not executed; scope, data and configuration contingent |
| AC-INV-06 | V2-INV-06 | planned | Given fixture stock/move and approved tools, retrieve correct inventory and prepare selected action; no unauthorized stock change; verified outcome after valid approval. | Not executed; scope, data and configuration contingent |
| AC-PUR-06 | V2-PUR-06 | planned | Given selected supplier/product and approved tools, prepare a PO proposal with correct records; no confirmed PO before required approval; unauthorized tool denied. | Not executed; scope, data and configuration contingent |
| AC-FIN-07 | V2-FIN-07 | planned | Given authorized invoice/payment fixture, compare output and draft action to ERP records; deny unauthorized payment/posting; no unapproved write. | Not executed; scope, data and configuration contingent |
| AC-LOG-03 | V2-LOG-03 | planned | Given recorded delivery state and approved route fixture, show actual status and draft schedule; stale/missing status is qualified; no mutation without permission/approval. | Not executed; scope, data and configuration contingent |
| AC-SH-09 | V2-SH-09 | planned | Given authorized model outputs and target record, verify persisted/displayed score and matching explanation with reference to correct model/record; unauthorized user cannot retrieve restricted result. | Not executed; scope, data and configuration contingent |
| AC-DATA-01 | V2-DATA-01 | planned | Compare authorized extraction fixture to raw records, IDs and timestamps; unauthorized records absent; lineage to source visible. | Not executed; scope, data and configuration contingent |
| AC-DATA-02 | V2-DATA-02 | planned | Use valid and invalid fixtures; demonstrate identified schema/null/duplicate/inconsistent records and documented handling, no silent corruption. | Not executed; scope, data and configuration contingent |
| AC-DATA-03 | V2-DATA-03 | planned | Given mapping fixture, check resulting normalized values/units and raw trace; unmapped value identified, not silently misclassified. | Not executed; scope, data and configuration contingent |
| AC-DATA-04 | V2-DATA-04 | planned | Map fixture linked orders, entities and transactions; verify agreed keys/relationships and source trace; unresolved matches flagged instead of duplicated truth. | Not executed; scope, data and configuration contingent |
| AC-DATA-05 | V2-DATA-05 | planned | Given curated input and selected version, reproduce snapshot, verify quality stage and source trace; different versions distinguishable. | Not executed; scope, data and configuration contingent |
| AC-DATA-06 | V2-DATA-06 | planned | Compare period aggregate to fixture transactions/snapshot; report history without modifying Odoo; actual KPI definitions pending. | Not executed; scope, data and configuration contingent |
| AC-DATA-07 | V2-DATA-07 | planned | Given a model/version/time and fixture, reconstruct feature values without future data; verify same feature definition and trace from prediction to source. | Not executed; scope, data and configuration contingent |
| AC-GOV-01 | V2-GOV-01 | planned | Compare authorized vs restricted user with same query/tool request; restricted record/field/action denied and protected state unchanged, including the indirect AI path. Cover independent tenants and permitted versus restricted sharing across companies within one tenant, including documents and background jobs. | Not executed; scope, data and configuration contingent |
| AC-GOV-02 | V2-GOV-02 | planned | Exercise permitted and denied/aborted significant actions; inspect actor, operation, approval reference and outcome trace; attempt ordinary-user alteration/deletion is prevented; stronger immutability verification design pending. | Not executed; scope, data and configuration contingent |
| AC-GOV-03 | V2-GOV-03 | planned | Try same sensitive fixture with no approval, rejection and valid approval; verify first two leave target/protected state unchanged; valid approval allows only permitted action after rechecking business rules. Scope/policy TBD. | Not executed; scope, data and configuration contingent |
| AC-GOV-04 | V2-GOV-04 | planned | Using restricted-field/document fixtures, verify inaccessible content is not returned or sent to unauthorized recipients; physical/transport/storage controls verified after deployment/policy selection. | Not executed; scope, data and configuration contingent |
| AC-GOV-05 | V2-GOV-05 | planned | Given permitted and restricted fields and approved provider/config, inspect AI payload for policy-required minimization/redaction, audit and allowed route; no restricted data forwarded; no bypass of GOV-01/03. | Not executed; scope, data and configuration contingent |
| AC-GOV-06 | V2-GOV-06 | blocked | Given approved transport/config and restricted fixture, verify access/field and connectivity controls plus documented encryption evidence; blocked until chosen deployment/data policy. | OQ-05/10: deployment, controls and applicable policy not selected |
| AC-OPS-01 | V2-OPS-01 | planned | Using two fixture model versions, trace experiment, validation gate, deployment/rollback reference and prediction logs; inject changed data to exercise configured drift reporting; no invented threshold. | Not executed; scope, data and configuration contingent |
| AC-OPS-02 | V2-OPS-02 | planned | Run fixture grounded query/actions; inspect recorded prompt/version, usage/latency/cost and tool log; attach evaluation results for retrieval/response quality, without unapproved content leakage. | Not executed; scope, data and configuration contingent |
| AC-RD-01 | V2-RD-01 | blocked | Blocked on relational data/labels and scientific review: document graph definition, fair temporal split, non-graph baseline and measured comparative results; report negative findings honestly. | OQ-02/08/14: graph and comparison dataset/baseline unavailable |
| AC-RD-02 | V2-RD-02 | blocked | Blocked on transaction labels and agreed rules: run matched experiments; report detection, false positives, robustness, explanation and rule compliance; no pre-claimed improvement. | OQ-08/14: data, rules and comparative baselines unavailable |
| AC-RD-03 | V2-RD-03 | blocked | Conditional on approval/feasibility: compare same task on suitable data against prompt/RAG baseline; document cost, limitations and results or explicitly defer. | Optional selection, experiment corpus and comparison criteria undecided |
| AC-VAL-01 | V2-VAL-01 | planned | Produce inventory with provenance/rights, target, available history, label quality and split suitability; distinguish synthetic vs actual data and unresolved gaps. | Not executed; scope, data and configuration contingent |
| AC-VAL-02 | V2-VAL-02 | blocked | Blocked on approved dataset/targets/thresholds: review per-feature evaluation contract and later compare recorded results with baseline; no quality pass until gates decided. | OQ-14: quality thresholds, data splits and baselines not agreed |
| AC-VAL-03 | V2-VAL-03 | blocked | Blocked on chosen test environment: log test fixtures, observed pass/fail/blocked evidence for each selected test and reassessed gates; none executed by this document. | OQ-05/06: actual Odoo target and test execution outstanding |
| AC-QUAL-01 | V2-QUAL-01 | planned | Review evidence that a compatible client update, a custom service release and a change in AI worker capacity can each proceed without redeploying unrelated components. Verify native workflows remain available when optional AI is unavailable. | Not executed; scope, data and configuration contingent |


## 8. Bidirectional traceability and original dispositions

### 8.1 Original FR-01–39 disposition (V1 §10)

| Original ID | Original description | Original source | Original status (verbatim) | V2 classification | Disposition | Revised ID(s) | Rationale |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-01 | Odoo shall serve as the transactional ERP core and system of record; the team customizes and integrates Odoo with the AI and data layers. | P §16; MC §2.2 | Proposal baseline; Odoo as initial target is "Proposed" in S §11.2 | Integration constraint | mapped | V2-SH-01 | The owner subsequently confirmed Odoo as the ERP core. See §§1–2. |
| FR-02 | Provide ERP functional scope across Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics as defined in §3.1. | P §17 | Proposal baseline; depth to be prioritized | Native function | split | V2-SAL-01, V2-SAL-02, V2-SAL-03, V2-CRM-01, V2-CRM-02, V2-INV-01, V2-INV-02, V2-PUR-01, V2-PUR-02, V2-FIN-01, V2-FIN-02, V2-FIN-03, V2-HR-01, V2-WHS-01, V2-WHS-02, V2-LOG-01 | Source intent retained; separated into behavior records. |
| FR-03 | AI system communicates with Odoo through a controlled API and tool layer; the LLM has no direct database access and cannot invent answers about ERP state. | P §18; MC §6.2 | Proposal baseline | Integration/security | mapped | V2-SH-02 | Source intent retained; normalized into canonical record. |
| FR-04 | Sales Demand Forecasting: predict future product demand (time series / regression). | P §5 | Proposal baseline; model definition open (OQ-02) | AI prediction, AI decision support | split | V2-SAL-04, V2-INV-04 | Source intent retained; separated into behavior records. |
| FR-05 | Customer Churn Prediction: output churn probability (classification). | P §5 | Proposal baseline | AI prediction, AI decision support | split | V2-CRM-03, V2-CRM-04 | Source intent retained; separated into behavior records. |
| FR-06 | Customer Value / Sales Prediction: output expected customer value or sales (regression). | P §5 | Proposal baseline; may differ from Revenue Forecasting (OQ-03) | AI prediction | mapped | V2-CRM-05 | Source intent retained; normalized into canonical record. |
| FR-07 | Inventory Stockout Risk: output stockout probability (classification). | P §5 | Proposal baseline | AI prediction, AI decision support | split | V2-INV-03, V2-INV-04 | Source intent retained; separated into behavior records. |
| FR-08 | Supplier Risk Prediction: output supplier risk score / category (classification). | P §5 | Proposal baseline | AI prediction, AI decision support | split | V2-PUR-03, V2-PUR-04 | Source intent retained; separated into behavior records. |
| FR-09 | Payment / Financial Risk Prediction: output payment-risk probability (classification). | P §5 | Proposal baseline; label definition open (OQ-04) | AI prediction, AI decision support | split | V2-FIN-04, V2-FIN-05 | Source intent retained; separated into behavior records. |
| FR-10 | Transaction Anomaly Detection: output anomaly score (unsupervised / semi-supervised). | P §5 | Proposal baseline | AI detection | mapped | V2-FIN-06 | Source intent retained; normalized into canonical record. |
| FR-11 | Product / Customer Recommendation: output ranked recommendations. | P §5 | Proposal baseline | AI recommendation | mapped | V2-CRM-06 | Source intent retained; normalized into canonical record. |
| FR-12 | SHAP-based explainability for all eight models where technically appropriate: global feature importance, local explanations, feature contribution charts, business-facing narratives, evidence for alerts/recommendations. SHAP explains ML predictions only, not LLM reasoning. | P §7; MC §4.3 | Proposal baseline | AI explanation | mapped | V2-SH-03 | Source intent retained; normalized into canonical record. |
| FR-13 | Smart Alerts combine ML predictions + business rules for the seven alert types in §4.5; alerts are actionable, traceable, tied to a responsible business workflow; pipeline: Detection → Severity Classification → Explanation Generation → Evidence Assembly → Recommended Action → Notification → Audit Trail. | P §8; MC §4.4 | Proposal baseline | AI alert | mapped | V2-SH-04 | Source intent retained; normalized into canonical record. |
| FR-14 | GNN R&D for supplier risk over entities Suppliers, Products, Purchase Orders, Transactions, Warehouses; compare against non-graph baselines; conclusions evidence-based. | P §9.1 | Proposal baseline / R&D; no novelty claim | Research objective | non-product | V2-RD-01 | Research/strategy/validation activity retained, not system functionality. |
| FR-15 | Neuro-Symbolic R&D for anomaly detection combining ML detection, symbolic business rules and fusion; compare ML-only vs rule-only vs combined on detection quality, false-positive rate, robustness, explainability, business-rule compliance. | P §9.2 | Proposal baseline / R&D | Research objective | non-product | V2-RD-02 | Research/strategy/validation activity retained, not system functionality. |
| FR-16 | Optimization-based decision support for Inventory Replenishment, Order Allocation, Logistics Planning, Resource Allocation; cycle: ML Prediction → Optimization / Recommendation → Human Approval → ERP Execution. | P §10 | Proposal baseline | AI optimization | split | V2-INV-05, V2-PUR-05, V2-LOG-02, V2-SH-05 | Source intent retained; separated into behavior records. |
| FR-17 | LLM ERP Copilot: natural-language interface supporting the eight capabilities in §4.7; grounded via authorized APIs/tools for structured data and RAG for unstructured knowledge; LLM is not a source of truth. | P §11; MC §4.8 | Proposal baseline | AI copilot | split | V2-SH-06, V2-SH-07 | Source intent retained; separated into behavior records. |
| FR-18 | Unified RAG: one system serving all unstructured knowledge retrieval; corpus as in §4.8; PostgreSQL + pgvector; evaluated embedding-model selection. | P §12; MC §4.9 | Proposal baseline | AI retrieval | mapped | V2-SH-08 | Source intent retained; normalized into canonical record. |
| FR-19 | 4–5 controlled AI agents (Procurement, Inventory, Sales/CRM, Finance/Operations, Logistics) with defined responsibilities, authorized tools only, business rules/guardrails, permission boundaries, audit logging, human approval for sensitive operations. | P §13; MC §4.10 | Proposal baseline; count 4–5; survey recommends narrowing agents toward governance (S §11.2) | AI agent | split | V2-SAL-05, V2-INV-06, V2-PUR-06, V2-FIN-07, V2-LOG-03 | Source intent retained; separated into behavior records. |
| FR-20 | Fine-tuning is optional (not core): only as an R&D experiment if data/time available, compared against RAG/prompt baseline. | P §14; MC §4.11 | Proposal baseline | Optional research | non-product | V2-RD-03 | Research/strategy/validation activity retained, not system functionality. |
| FR-21 | Data ingestion pipeline and Raw/Bronze layer: ingest, store, timestamp, source-tag with minimal transformation and full traceability. | P §22; MC §5.2 | Proposal baseline | Data | mapped | V2-DATA-01 | Source intent retained; normalized into canonical record. |
| FR-22 | Data Quality pipeline: schema validation, null checks, duplicate detection, consistency checks. | P §22 | Proposal baseline | Data | mapped | V2-DATA-02 | Source intent retained; normalized into canonical record. |
| FR-23 | Standardization layer: name normalization, unit conversion, format alignment, category mapping. | P §22 | Proposal baseline | Data | mapped | V2-DATA-03 | Source intent retained; normalized into canonical record. |
| FR-24 | Canonical Data Model: entity resolution, semantic mapping, cross-system alignment; stable enterprise-wide semantic contract independent of source schemas. | P §22 | Proposal baseline | Data | mapped | V2-DATA-04 | Source intent retained; normalized into canonical record. |
| FR-25 | Curated data: clean, versioned, consumption-ready datasets; feature generation, dataset versioning, historical snapshots. | P §22 | Proposal baseline | Data | mapped | V2-DATA-05 | Source intent retained; normalized into canonical record. |
| FR-26 | Data Warehouse: historical analytics, KPI reporting, business intelligence, trend analysis; conceptually separated from Odoo's transactional database. | P §24 | Proposal baseline | Data | mapped | V2-DATA-06 | Source intent retained; normalized into canonical record. |
| FR-27 | Versioned ML feature datasets / tables (not an enterprise Feature Store): documented feature definitions per model; versions; point-in-time snapshots; training/serving parity; reproducibility; model lineage. | P §23; MC §5.3 | Proposal baseline | Data | mapped | V2-DATA-07 | Source intent retained; normalized into canonical record. |
| FR-28 | Hybrid dataset strategy: public datasets, Odoo-generated transactional data, synthetic ERP data, unstructured documents, controlled simulations. | P §27 | Proposal baseline | Dataset strategy/activity | non-product | V2-VAL-01 | Research/strategy/validation activity retained, not system functionality. |
| FR-29 | Security controls: RBAC across ERP and AI layers; API authorization; scoped agent permissions; data restrictions based on user role. | P §19; MC §6.4 | Proposal baseline | Security/governance | mapped | V2-GOV-01 | Source intent retained; normalized into canonical record. |
| FR-30 | Audit logs: all significant agent and AI actions produce an immutable audit trail. | P §19 | Proposal baseline; Odoo native audit has limits (§9) | Security/governance | mapped | V2-GOV-02 | Source intent retained; normalized into canonical record. |
| FR-31 | Human approval: high-impact/sensitive ERP actions require explicit human confirmation; Copilot/agents prepare and submit actions for approval. | P §11, §13, §19; MC §6.4 | Proposal baseline; core principle | Security/governance | mapped | V2-GOV-03 | Source intent retained; normalized into canonical record. |
| FR-32 | Data protection: appropriate handling of sensitive enterprise and personal data. | P §19 | Proposal baseline | Security/governance | mapped | V2-GOV-04 | Source intent retained; normalized into canonical record. |
| FR-33 | Essential MLOps: dataset/version tracking, experiment tracking, model versioning/rollback metadata, automated validation gates, controlled deployment, prediction logging, data-drift monitoring, model-drift monitoring. | P §25 | Proposal baseline | Operational quality | mapped | V2-OPS-01 | Source intent retained; normalized into canonical record. |
| FR-34 | Lightweight LLMOps: prompt version tracking, latency, token usage/cost, retrieval quality, response quality/hallucination patterns, agent/tool execution logs. | P §26 | Proposal baseline | Operational quality | mapped | V2-OPS-02 | Source intent retained; normalized into canonical record. |
| FR-35 | Continuous AI evaluation across all components using the metrics in §12.1; for each use case define prediction target, unit of analysis, decision point, label window, data split, baseline, metric, and business owner before claiming success. | P §15; MC §7 | Proposal baseline | Evaluation activity | non-product | V2-VAL-02 | Research/strategy/validation activity retained, not system functionality. |
| FR-36 | Prediction/explanation surfacing: write predictions/explanations back to ERP records and surface them to users (Odoo needs custom/Studio fields and custom fields/views; no dedicated UI component). | S §5.1.4 AI-08; S §8 OPP-01 | Survey documented capability/gap; proposed opportunity | Customization function | mapped | V2-SH-09 | Source intent retained; normalized into canonical record. |
| FR-37 | Secure AI mediation (survey opportunity): preserve user permissions, retrieve only authorized data, minimize data sent to LLM, redact sensitive fields, log tool calls and AI-initiated actions, support customer-selected LLM providers, require human approval for sensitive operations. | S §8 OPP-03 | **Survey: Proposed**; not in proposal baseline | Security/governance | mapped | V2-GOV-05 | Source intent retained; normalized into canonical record. |
| FR-38 | Governed/secure data delivery for AI and sensitive data handling for LLM/agent calls (UC-24, UC-25): authorized access, supported extraction channels, field-level controls, encryption, deployment-specific connectivity, sensitive-field permissions, API controls, AI data-handling policies, secure network. | S §3.4 UC-24/25; S §7.2 | Survey candidate use cases; Odoo PC | Security/governance | mapped | V2-GOV-06 | Source intent retained; normalized into canonical record. |
| FR-39 | Odoo practical validation: execute T-01…T-06, T-10…T-12 per §6.3 and re-assess gates on demonstrated evidence. | S §9; S §11.4 | Planned; **0 executed** | Validation activity | non-product | V2-VAL-03 | Research/strategy/validation activity retained, not system functionality. |

### 8.2 Original NFR-01–23 disposition (V1 §11)

| Original ID | Original category | Original source | Original status (verbatim) | V2 classification | Disposition | Revised ID(s) | Rationale |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-01 | Security | P §19; MC §6.4 | Proposal baseline; Odoo documented RBAC/field groups; no practical test | Security/governance | mapped | V2-GOV-01, V2-GOV-04, V2-SH-02 | Security controls canonical; no duplicate FR. |
| NFR-02 | Human oversight | P p2, §19; MC §2.3, §6.4 | Proposal baseline; Odoo auto-triggered agents bypass approval by design; server-side HITL for external actions undocumented (S AUT-05) | Security/governance | mapped | V2-GOV-03 | Approval canonical; source remains proposal. |
| NFR-03 | Auditability | P §19 | Proposal baseline; Odoo has audit fields/chatter/Accounting audit trail but no unified audit log of reads/all writes; shared bot key attributes actions to bot (S SEC-07) | Security/governance | mapped | V2-GOV-02 | Significant actions audit canonical. |
| NFR-04 | Explainability | P §7; MC §4.3 | Proposal baseline; Odoo AI-04 scored 1 / NEoC (SF-14) | AI quality | mapped | V2-SH-03 | Explanation canonical; model choice not final. |
| NFR-05 | Grounding / truthfulness | P §11; MC §4.8 | Proposal baseline; evaluation metrics include groundedness/hallucination rate | AI quality | mapped | V2-SH-02, V2-SH-06, V2-SH-08 | Grounding in structured tools or documents. |
| NFR-06 | Privacy & data protection | P §19; MC §6.4; F §8.3 | Proposal baseline; Odoo gaps: no general masking (SF-12), no BYOK (SF-11), global AI inference, restricted-field behaviour partly undocumented | Security/governance | mapped | V2-GOV-04, V2-GOV-05, V2-GOV-06 | Proposal protection and survey-proposed mediation distinct. |
| NFR-07 | Evaluation quality | P §15; MC §7 | Proposal baseline; **no acceptance thresholds stated** (OQ-14) | Evaluation activity | mapped | V2-VAL-02, V2-RD-01, V2-RD-02 | Metrics and experiments, thresholds open. |
| NFR-08 | Observability / MLOps | P §25; MC §7.1 | Proposal baseline; "essential, not enterprise-scale" | Operational quality | mapped | V2-OPS-01 | Essential model operations. |
| NFR-09 | Observability / LLMOps | P §26; MC §7.2 | Proposal baseline; lightweight | Operational quality | mapped | V2-OPS-02 | Lightweight GenAI operations. |
| NFR-10 | Data quality & reproducibility | P §22–§23; MC §5 | Proposal baseline; Odoo has no native dataset versioning (SF-17); no data-quality scoring/lineage/catalogue documented (S DAT-06) | Data quality | mapped | V2-DATA-02, V2-DATA-03, V2-DATA-04, V2-DATA-05, V2-DATA-07 | Data behaviors canonical, no duplicate. |
| NFR-11 | Performance | P §15; MC §7 | **No measurable target in corpus** | Performance quality | mapped | V2-OPS-02 | Track latency; target TBD. |
| NFR-12 | Cost | P §26, §37 and owner direction | No personal spending authorized | Cost constraint | mapped | V2-OPS-02 | Track usage, fixed charges and overage exposure. The historical estimate in §2.3 grants no budget. |
| NFR-13 | Scalability | P §39, current owner direction | Updated for production | Scope constraint | revised | §5 | Support growth across isolated tenants without assuming enterprise-scale load. |
| NFR-14 | Modularity / maintainability | P §31 | Owner direction | Maintainability quality | mapped | V2-QUAL-01 | Independent change and scaling of custom components. Exact topology remains open. |
| NFR-15 | Extensibility / portability | S §10; F §13 | **Survey: Proposed**; open | Exploratory direction | non-product | See retained reference | §2.2/§9; portability uncommitted, no new cross-ERP FR. |
| NFR-16 | Deployment constraints | S §4.1; S §5.1.4; S §6A.7.1 | Managed cloud required. Provider open (OI-05) | Platform/deployment constraint | mapped | V2-SH-02, V2-VAL-03 | §2/§9; target selection and tests required; preserve full V1 NFR-16 evidence. |
| NFR-17 | Platform security constraints | S §5.1.4 SEC-09/10/11; S §6A.7.1 | Survey documented; validate T-05/T-11 | Platform/security constraint | mapped | V2-GOV-01, V2-GOV-04, V2-GOV-06, V2-VAL-03 | Platform details remain source constraints, not chosen deployment. |
| NFR-18 | AI data handling & residency | S §5.1.4 SEC-11; S §6A.7.1 | Survey documented; governance decision open (S §12.5.1 Q2) | AI data handling constraint | mapped | V2-GOV-04, V2-GOV-05, V2-GOV-06 | Data policy/residency remains open. |
| NFR-19 | Localization / language | S §5.1.4 OPS-05; SF-22 | Survey documented; **no Arabic requirement stated by project, but unresolved** | Localization evidence | unchanged-reference | See retained reference | §5 and §9; no project-specific Arabic requirement. |
| NFR-20 | Reliability of integration | S §5.1.4 INT-03/INT-05; S §6A.7.1 | Survey documented | Integration reliability constraint | mapped | V2-SH-02, V2-VAL-03 | No guarantee invented; test selected path. |
| NFR-21 | Team, timeline, budget constraints | P p1, §36–§37; MC §9 | Constraints; duration conflict flagged in §16.3 | Project constraint | non-product | See retained reference | §2.3/§9; team, budget and conflict, not runtime feature. |
| NFR-22 | Academic compliance | RG; DI; EF | College requirements | Academic compliance | non-product | See retained reference | §2.3/§10.2; college obligations not product NFR. |
| NFR-23 | Research integrity | MC §1.1; S §8 | Project rule | Research/process integrity | non-product | See retained reference | Document control/§11; claim discipline, not system runtime behavior. |

### 8.3 Requirement → use case / acceptance reverse index

Linkings refer to explicit mentions in §6, including conditional alternatives. Shared or supporting records may have no direct step; not every candidate feature is exercised by the eight main flows. No manufactured MUC linkage is introduced.

| Revised ID | Module(s) | Principal use case(s) | Acceptance |
| --- | --- | --- | --- |
| V2-SAL-01 | Sales | [MUC-SAL](#muc-sal) | AC-SAL-01 |
| V2-SAL-02 | Sales, Inventory, Finance, Logistics | [MUC-SAL](#muc-sal) | AC-SAL-02 |
| V2-SAL-03 | Sales | [MUC-SAL](#muc-sal) | AC-SAL-03 |
| V2-SAL-04 | Sales, Inventory | [MUC-SAL](#muc-sal), [MUC-INV](#muc-inv) | AC-SAL-04 |
| V2-CRM-01 | CRM, Sales | [MUC-CRM](#muc-crm) | AC-CRM-01 |
| V2-CRM-02 | CRM, Sales | [MUC-CRM](#muc-crm) | AC-CRM-02 |
| V2-CRM-03 | CRM, Sales | [MUC-CRM](#muc-crm) | AC-CRM-03 |
| V2-CRM-04 | CRM, Sales | [MUC-CRM](#muc-crm) | AC-CRM-04 |
| V2-CRM-05 | CRM, Sales | [MUC-CRM](#muc-crm) | AC-CRM-05 |
| V2-CRM-06 | CRM, Sales | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-CRM-06 |
| V2-INV-01 | Inventory, Sales, Procurement, Warehouse, Logistics | [MUC-INV](#muc-inv), [MUC-WHS](#muc-whs) | AC-INV-01 |
| V2-INV-02 | Inventory, Procurement, Warehouse | [MUC-INV](#muc-inv) | AC-INV-02 |
| V2-INV-03 | Inventory, Sales, Procurement, Warehouse | [MUC-INV](#muc-inv) | AC-INV-03 |
| V2-INV-04 | Inventory, Procurement, Sales | [MUC-INV](#muc-inv) | AC-INV-04 |
| V2-INV-05 | Inventory, Procurement | [MUC-INV](#muc-inv) | AC-INV-05 |
| V2-PUR-01 | Procurement, Inventory, Finance | [MUC-PUR](#muc-pur) | AC-PUR-01 |
| V2-PUR-02 | Procurement, Inventory, Warehouse, Finance | [MUC-PUR](#muc-pur) | AC-PUR-02 |
| V2-PUR-03 | Procurement, Inventory, Warehouse | [MUC-PUR](#muc-pur) | AC-PUR-03 |
| V2-PUR-04 | Procurement, Inventory | [MUC-PUR](#muc-pur) | AC-PUR-04 |
| V2-PUR-05 | Procurement, Inventory | [MUC-PUR](#muc-pur) | AC-PUR-05 |
| V2-FIN-01 | Finance, Sales, Procurement | [MUC-FIN](#muc-fin) | AC-FIN-01 |
| V2-FIN-02 | Finance | [MUC-FIN](#muc-fin) | AC-FIN-02 |
| V2-FIN-03 | Finance | [MUC-FIN](#muc-fin) | AC-FIN-03 |
| V2-FIN-04 | Finance | [MUC-FIN](#muc-fin) | AC-FIN-04 |
| V2-FIN-05 | Finance | [MUC-FIN](#muc-fin) | AC-FIN-05 |
| V2-FIN-06 | Finance, Procurement | [MUC-PUR](#muc-pur), [MUC-FIN](#muc-fin) | AC-FIN-06 |
| V2-HR-01 | HR | [MUC-HR](#muc-hr) | AC-HR-01 |
| V2-WHS-01 | Warehouse, Inventory | [MUC-WHS](#muc-whs), [MUC-LOG](#muc-log) | AC-WHS-01 |
| V2-WHS-02 | Warehouse, Inventory, Procurement, Logistics | [MUC-WHS](#muc-whs) | AC-WHS-02 |
| V2-LOG-01 | Logistics, Sales, Warehouse, Inventory | [MUC-LOG](#muc-log) | AC-LOG-01 |
| V2-LOG-02 | Logistics, Warehouse | [MUC-LOG](#muc-log) | AC-LOG-02 |
| V2-SH-01 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | [MUC-SAL](#muc-sal), [MUC-INV](#muc-inv), [MUC-HR](#muc-hr), [MUC-WHS](#muc-whs) | AC-SH-01 |
| V2-SH-02 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-SH-02 |
| V2-SH-03 | Sales, CRM, Inventory, Procurement, Finance | [MUC-SAL](#muc-sal), [MUC-CRM](#muc-crm), [MUC-INV](#muc-inv), [MUC-PUR](#muc-pur), [MUC-FIN](#muc-fin) | AC-SH-03 |
| V2-SH-04 | Sales, CRM, Inventory, Procurement, Finance | [MUC-CRM](#muc-crm), [MUC-INV](#muc-inv), [MUC-PUR](#muc-pur), [MUC-FIN](#muc-fin) | AC-SH-04 |
| V2-SH-05 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-SH-05 |
| V2-SH-06 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | [MUC-HR](#muc-hr) | AC-SH-06 |
| V2-SH-07 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | [MUC-INV](#muc-inv), [MUC-FIN](#muc-fin), [MUC-LOG](#muc-log) | AC-SH-07 |
| V2-SH-08 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | [MUC-HR](#muc-hr) | AC-SH-08 |
| V2-SAL-05 | Sales, CRM | [MUC-SAL](#muc-sal), [MUC-CRM](#muc-crm) | AC-SAL-05 |
| V2-INV-06 | Inventory, Warehouse | [MUC-INV](#muc-inv), [MUC-WHS](#muc-whs) | AC-INV-06 |
| V2-PUR-06 | Procurement | [MUC-PUR](#muc-pur) | AC-PUR-06 |
| V2-FIN-07 | Finance | [MUC-FIN](#muc-fin) | AC-FIN-07 |
| V2-LOG-03 | Logistics, Warehouse | [MUC-LOG](#muc-log) | AC-LOG-03 |
| V2-SH-09 | Sales, CRM, Inventory, Procurement, Finance | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-SH-09 |
| V2-DATA-01 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-DATA-01 |
| V2-DATA-02 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-DATA-02 |
| V2-DATA-03 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-DATA-03 |
| V2-DATA-04 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-DATA-04 |
| V2-DATA-05 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-DATA-05 |
| V2-DATA-06 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-DATA-06 |
| V2-DATA-07 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-DATA-07 |
| V2-GOV-01 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | [MUC-HR](#muc-hr) | AC-GOV-01 |
| V2-GOV-02 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | [MUC-SAL](#muc-sal), [MUC-CRM](#muc-crm), [MUC-INV](#muc-inv), [MUC-PUR](#muc-pur), [MUC-FIN](#muc-fin), [MUC-LOG](#muc-log) | AC-GOV-02 |
| V2-GOV-03 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | [MUC-SAL](#muc-sal), [MUC-CRM](#muc-crm), [MUC-INV](#muc-inv), [MUC-PUR](#muc-pur), [MUC-FIN](#muc-fin), [MUC-WHS](#muc-whs), [MUC-LOG](#muc-log) | AC-GOV-03 |
| V2-GOV-04 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | [MUC-HR](#muc-hr) | AC-GOV-04 |
| V2-GOV-05 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-GOV-05 |
| V2-GOV-06 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-GOV-06 |
| V2-OPS-01 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-OPS-01 |
| V2-OPS-02 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-OPS-02 |
| V2-RD-01 | Procurement, Warehouse | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-RD-01 |
| V2-RD-02 | Procurement, Finance | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-RD-02 |
| V2-RD-03 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-RD-03 |
| V2-VAL-01 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-VAL-01 |
| V2-VAL-02 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-VAL-02 |
| V2-VAL-03 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-VAL-03 |
| V2-QUAL-01 | Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics | No direct MUC step; supporting/optional, see §4–5 or §9 | AC-QUAL-01 |

### 8.4 Industrial survey candidate use case crosswalk

These 25 S §3.4 use cases are historical survey candidates, not the eight main module entry points and not added obligations. Related records do not imply selection.

| Survey candidate | Related V2 records | Status |
| --- | --- | --- |
| UC-01 | V2-SAL-04, V2-INV-04 | Survey candidate; related, not approved |
| UC-02 | V2-CRM-03, V2-CRM-04 | Survey candidate; related, not approved |
| UC-03 | V2-CRM-05 | Survey candidate; related, not approved |
| UC-04 | V2-INV-03, V2-INV-04 | Survey candidate; related, not approved |
| UC-05 | V2-PUR-03, V2-PUR-04 | Survey candidate; related, not approved |
| UC-06 | V2-FIN-04, V2-FIN-05 | Survey candidate; related, not approved |
| UC-07 | V2-CRM-06 | Survey candidate; related, not approved |
| UC-08 | V2-SH-09, V2-SH-03 | Survey candidate; related, not approved |
| UC-09 | V2-SH-03 | Survey candidate; related, not approved |
| UC-10 | V2-PUR-06 | Survey candidate; related, not approved |
| UC-11 | V2-INV-06 | Survey candidate; related, not approved |
| UC-12 | V2-SAL-05 | Survey candidate; related, not approved |
| UC-13 | V2-FIN-07 | Survey candidate; related, not approved |
| UC-14 | V2-LOG-03 | Survey candidate; related, not approved |
| UC-15 | V2-SH-08, V2-SH-06 | Survey candidate; related, not approved |
| UC-16 | V2-SH-08, V2-SH-06 | Survey candidate; related, not approved |
| UC-17 | V2-RD-01 | Survey candidate; related, not approved |
| UC-18 | V2-FIN-06, V2-RD-02 | Survey candidate; related, not approved |
| UC-19 | V2-DATA-01, V2-DATA-02, V2-DATA-03, V2-DATA-04 | Survey candidate; related, not approved |
| UC-20 | V2-DATA-05, V2-DATA-07 | Survey candidate; related, not approved |
| UC-21 | V2-SH-06, V2-SH-07 | Survey candidate; related, not approved |
| UC-22 | V2-SH-04 | Survey candidate; related, not approved |
| UC-23 | V2-INV-05, V2-PUR-05, V2-LOG-02, V2-SH-05 | Survey candidate; related, not approved |
| UC-24 | V2-GOV-06, V2-GOV-01, V2-SH-02 | Survey candidate; related, not approved |
| UC-25 | V2-GOV-04, V2-GOV-05, V2-GOV-06, V2-SH-08 | Survey candidate; related, not approved |


## 9. Decisions and remaining gates

No question is silently answered. The current master/industrial source register retains OQ-01–15, AMB-01–20 and OI items (V1 §16; MC §13; S §§3.6,12.5). Below is a handoff decision list, with **suggested responsibility area only** (actual owner unassigned except team/user context).

| Decision | Impact / what is needed | Suggested reviewer; status |
|---|---|---|
| OQ-01 Team size | MC §9.1 user-confirmed 9; original register still flags 9 vs 10. Retain stale-entry note; duration 6 vs 8 months conflict unresolved. | Project lead; verify register correction, not scope choice |
| OQ-02 Model definitions | Exact selected targets, scope, unit, window, decision/business owner, avoid overlap. | Team + business/model reviewers; open |
| OQ-03 Customer value/sales vs revenue | Choose target, not merged silently. | Sales/CRM and ML reviewers; open |
| OQ-04 Payment/financial risk vs delay | Define target, label, eligible use and collection policy. | Finance and ML reviewers; open |
| OQ-05 Odoo environment | Confirm the managed Odoo offering, version, edition, all eight domains, API rights, extension support, tenant isolation, restore options and funding. | Managed hosting confirmed. Plan and practical proof open. |
| OQ-06 Practical proof | Odoo integration and gate testing T-01–06; optional T-10–12, with T-11 scheduled alongside T-05; actual environment evidence. | ERP/integration reviewers; not demonstrated |
| OQ-07 Mandatory workflows | All eight modules must operate in production at first release. Define the required workflows, depth and acceptance evidence for each module. | Owner confirmed coverage. Workflow details open. |
| OQ-08 Data feasibility | Real authorized history/labels, units, volume/granularity, split, quality/leakage, source rights. | Data/ML reviewers; open |
| OQ-09 Backend/service boundaries | Preserve independent deployment of custom components. Choose service boundaries, API contracts and providers during system design. | Required capability confirmed. Topology open. |
| OQ-10 Tool and permission scope | User/agent access, fields, records, tool list, approved provider, data handling. | ERP/security reviewers; open |
| OQ-11 Agent selection | Decide which workflows need agents, if any, and define their responsibilities. | Team/AI reviewer; open |
| OQ-12 Sensitive operation approvals | Effective approval policy, decision owners; exact operation list after workflow selection. | Business/security reviewers; open |
| OQ-13 Document corpus | Owners, versions, permissions and relevant approved HR/SOP/guideline content. | Business/data reviewers; open |
| OQ-14 Baselines and acceptance | Evaluation data/split, justified metric/threshold, decision unit, evidence; no numeric targets assumed. | ML/evaluation reviewers; open |
| OQ-15 Final priority/scope | Prioritize workflows and AI capabilities within the eight required modules. Optional experiments require separate selection. | Module coverage confirmed. Feature selection open. |
| D-V2-01 Domain boundary | Warehouse/Inventory share native app; decide logical ownership and chosen warehouse/logistics operations. Exact HR depth and business roles for MUCs also open. | Business/ERP reviewers; proposed clarification |
| D-V2-02 Unspecified business rules | Final alert thresholds and responsibility, risk/category scale, optimization constraints/objectives, KPI definitions; approve fallback/exception details. | Business owners (unassigned); open |
| D-V2-03 Reuse selection | Validate native and external candidate release, edition/config, access, license, dependencies, reliability and total operational feasibility in a disposable environment. | ERP/engineering reviewers; open |
| D-V2-04 Scientific evidence | Scientific Research Survey not done; review novelty/experimental feasibility before committing R&D. | Research/supervisor; open |

Retain V1 §16.2 full ambiguity register (including AMB-10 record-access documentation discrepancy; AMB-11 source permissions; AMB-12 API/Studio approval path) and §16.3 conflicts; no change made to prior survey. Managed provider, data residency and AI handling are unresolved; verify current official documentation and actual environment. Refer to S §9 for test plan: six mandatory, three optional, three future, none executed. G §4.3 gates G1–G7 are recommendations and are distinct from original survey architectural gates G-01–06. This handoff does not choose or conduct those tests.

## 10. Source register and retained V1 content

**Source precedence** — Current owner decisions govern product scope. The documents in the register below record the origin of requirements and academic obligations. Older proposals and surveys explain candidate features only. Use §§1–2, §5 and §9 for active constraints, [modules.md](modules.md) for module coverage and [techstacks.md](techstacks.md) for the current comparison. Vendor documentation describes available capabilities. Verification on a chosen deployment remains outstanding.

| Code | File / reference | Authority and locator |
|---|---|---|
| T | User's colleague handoff task quoted in conversation, subsequent user approval and agreed plan | Requirements for this documentation; §11 checklist. |
| V1 | [prd.md](prd.md), main snapshot 0d26eaa | Extracted proposal/survey truth with explicit statuses; §10 FR-01–39, §11 NFR-01–23, §16 decision register; not final approved PRD. |
| M | [modules.md](modules.md), same snapshot | Original module-specific source mapping (§0 shared, §1–8 module, §9 appendix, §10 open questions); source-only, not final. |
| P | [AI_Native_ERP_Graduation_Project.pdf](all_done/AI_Native_ERP_Graduation_Project.pdf), 24 pages, reviewed Nov 18–19 | Conceptual proposal: §§5–15 AI, §§16–19 ERP scope/integration/governance, §§20–27 data, §§30–40 benefits/deliverables/constraints/evaluation. |
| MC | [AI_ERP_Project_Master_Context (2).md](all_done/AI_ERP_Project_Master_Context%20%282%29.md), Nov 24 2026 | Status rules §1.1; scope §§2–3; AI §4; data §5; controls §6; evaluation §7; team §9; supervisor direction §10; known status §12; OQs §13. |
| S | [Industrial_Survey.md](all_done/Industrial_Survey.md), Dec 8 draft | §§3.4/5.1.4/5.7.2/7/8/9/11.2/12 evidence: 25 candidate UCs, Odoo native/evaluation/limitations, opportunities and practical validation. 6 ERPs/50 criteria/444 evidence entries per V1. No demonstrated validation. |
| SL | [Industrial_Survey_Linked.docx](all_done/Industrial_Survey_Linked.docx) | Word duplicate of S per W; not independent corroboration. |
| F | [Industrial_Survey_FINDINGS_OPPS.docx](all_done/Industrial_Survey_FINDINGS_OPPS.docx), Dec 8 draft | §8.3 governance, §10 opportunities, §11 not recommended, §14 scope recommendations; pending review. |
| W | [WhatsApp_messages.txt](all_done/WhatsApp_messages.txt) | Voice-message text 1/3/5/6: master is preliminary, instructions/course handoff; not settled requirements. |
| RG | [Project_1_Report_Guide.pdf](all_done/Project_1_Report_Guide.pdf) | College report guide, separate from product features. |
| DI | [تعليمات مناقشه المشاريع للطلاب.pdf](all_done/تعليمات%20مناقشه%20المشاريع%20للطلاب.pdf) | College discussion instructions, separate from product features. |
| EF | [استماره تقييم مشروع.docx](all_done/استماره%20تقييم%20مشروع.docx) | College project assessment form, separate from product AC. |
| X | [ERP_AI_External_Research.md](ERP_AI_External_Research.md), Dec 23 | External product/repo research; not code audit or scientific survey. |
| G | [Reuse_and_Gap_Analysis.md](Reuse_and_Gap_Analysis.md), Dec 23, 55 rows | §§3–6: N01–08, A01–31, C01–16, external E/R source IDs, reuse/fit ratings and handoff gates; proposals only. |

### 10.1 External native feature evidence (Odoo 20.0 documentary baseline)

| O key | Official reference | Scope of documentation / limitation |
|---|---|---|
| O1 | [Sales quotations](https://www.odoo.com/documentation/20.0/applications/sales/sales/sales_quotations.html); [create quotations](https://www.odoo.com/documentation/20.0/applications/sales/sales/sales_quotations/create_quotations.html) | Quote-to-confirmed order; downstream delivery/invoicing configured. |
| O2 | [CRM](https://www.odoo.com/documentation/20.0/applications/sales/crm.html); [convert leads](https://www.odoo.com/documentation/20.0/applications/sales/crm/acquire_leads/convert.html) | Opportunities, pipeline and activities; native scoring from S AI-N10. |
| O3 | [Inventory / WMS](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/inventory.html); [reordering rules](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/purchase/products/reordering.html) | Stock, locations/moves/replenishment. Deterministic projected balance and heuristic suggestion vs prediction. |
| O4 | [Purchase](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/purchase.html); [RFQ](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/purchase/manage_deals/rfq.html) | RFQ and order confirmation; selected configuration/permissions. |
| O5 | [Accounting and Invoicing](https://www.odoo.com/documentation/20.0/applications/finance/accounting/getting_started/main_concept.html); [customer invoices](https://www.odoo.com/documentation/20.0/applications/finance/accounting/customer_invoices.html) | Invoice/payment workflow, feature availability depends on edition; S accounting AI/country caveats. |
| O6 | [New employees](https://www.odoo.com/documentation/20.0/applications/hr/employees/new_employee.html) | Employees records, working schedules; other app links conditional. No project promise of payroll, recruitment or attendance use. |
| O6a | [Attendances reference](https://www.odoo.com/documentation/20.0/developer/reference/standard_modules/hr/hr_attendance.html) | Check-in/out attendance records when app installed; candidate native context only. |
| O7 | [Warehouses](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/create_a_second_warehouse.html); [receipt and delivery](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_delivery_one_step.html) | Physical warehouses and native receipt/delivery/movement routes; do not mandate one-step vs multi-step. |
| O8 | [Dispatch management](https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html) | Plan shipments/load building and vehicle capacity; Fleet, Mapbox and product weight/volume configuration prerequisites; not evidence of full chosen route optimization. |
| O9 | [External JSON-2 API](https://www.odoo.com/documentation/20.0/developer/reference/external_api.html); [AI MCP server](https://www.odoo.com/documentation/20.0/applications/productivity/ai/mcp_server.html); [AI server actions](https://www.odoo.com/documentation/20.0/applications/productivity/ai/server-actions.html) | Supported interfaces, configuration/plan and auto-trigger/approval caveats. G E14/E19; no target selection. |

See G §6 and X §2–4 for external comparator/reuse URLs (Intuendi, frePPLe, C3 AI, Celonis, Palantir, Everstream, Dynamics, SAP, Oracle; OCA, MCP adapters, SHAP, StatsForecast, OR-Tools, PyOD/PyG, benchmarks). These support disposition, not new features or adopted dependencies.

### 10.2 Original material retained by reference

V2 is the operative documentation handoff; detailed historical extracts remain unaltered in V1. This crosswalk is intentionally explicit rather than copying 180 KB of draft-survey evidence into a working specification. The repository contains both original files; keep them and G/X with this handoff.

| V1 section | V2 disposition |
|---|---|
| §1 Project Idea & Vision; §2 Problem Statement; §7 Benefits | Condensed §1–2; original qualitative benefits/contributions remain source reference, not omitted from evidence. |
| §3 Business Features; §4 AI Solutions | Classified in §§3–4, module map and baseline dispositions; original 25 survey candidates, OPP/NOT items and 8 model proposal retained §4/§8 crosswalk. |
| §5 Scope | See §2. Eight production modules and managed cloud are confirmed. Detailed workflows and vendors remain open. |
| §6 Deliverables | Retained V1 §6.1 original 28 candidate artifacts, §6.2 survey outputs, §6.3 practical test register, §6.4 college guide/rubric. Not product FRs or approved counts. |
| §8 Architecture; §13 Workflows | Conceptual boundary in §1, decision contracts in §4, principal MUCs in §6; historical diagrams/technology preferences not final system design. |
| §9 Native Odoo Capabilities | Full native scorecard/evidence retained in V1 §9, S; updated initial module-level documentation in companion with O source additions. |
| §10 FR; §11 NFR | Full original IDs/status/extraction locators preserved via §8.1–2; normalized not dropped. |
| §12 Acceptance; §14 KPIs | Proposed per-record AC and evaluation §7, original success definition/metrics V1 §12/14 and P §15/34/40; no numeric metrics added. |
| §15 Data Requirements | Data requirements §3.9, model and data contracts §4. Full deployment/data constraints remain V1 §15 and S §6A. |
| §16 Decisions; §17 Sources; §18 Additional Context | Open decision handoff §9; all original details retained for historical source/tracking. |


## 11. Definition of Done and handoff

These statuses cover the original documentation handoff. Production release still requires operational evidence for all eight modules and the shared controls.

| Task ID | Task coverage | Locator | Documentation status | Evidence / limitation |
| --- | --- | --- | --- | --- |
| T01 | Overview and scope clear | PRD §1–2 | done | Eight modules required. Detailed workflow and technology selection remains open. |
| T02 | Classify all original FR-01–39 | PRD §3,8.1 | done | All IDs preserved; parent/revised mappings and status |
| T03 | Module-based functional requirements | PRD §3.1–3.8; Modules §1–8 | done | Primary/consumer mapping and native/AI/customized behavior |
| T04 | NFRs documented without invented targets | PRD §5,8.2 | done | 23 extracted NFR-like items classified; quality target TBD |
| T05 | One principal use case per module | PRD §6; Modules §1–8 links | done | 8 MUCs including name/goal, actor, trigger, native, AI, flow, expected outcome |
| T06 | Acceptance criteria | PRD §7 | done | One proposed criterion per revised record; explicit blocked quality/selection gates |
| T07 | Traceability | PRD §8; Modules §1–8 | done | Original IDs/status/source ⇄ revised records ⇄ UC/AC; no fabricated direct UC link |
| T08 | All eight modules present | Modules §1–8 | done | Native and additional buckets retained plus V2 maps |
| T09 | Native Odoo base including HR/WHS/LOG | Modules §§6.1,7.1,8.1; PRD §10.1 | done | Official Odoo docs, no environment claim |
| T10 | AI only where sources state | Modules §§0.2,1–8; PRD §4 | done | No invented dedicated HR/warehouse/logistics model/agent; Warehouse coordination only |
| T11 | Customization only where sourced | Modules §§0.3,1–8; PRD §3.9 | done | Derived scope/records linked to source; external alternatives not promised |
| T12 | Each module linked to MUC | Modules §§1.5–8.5; PRD §6 | done | Canonical MUC IDs and links |
| T13 | No native/project scope confusion | PRD §2/3; Modules native vs AI vs customization | done | Fit/disposition documentary, candidate implementation separate |
| T14 | All requirements have source/label | PRD §3/8/10 | done | Cited source, status and unknowns, no silent approvals |
| T15 | No contradictions and unknowns visible | PRD §9/11; Modules open points | done | Semantic review and cross-document ID checks; remaining questions listed |
| T16 | Keep exclusions (no detailed matrices/APIs/tech/KPIs/catalog) | PRD §2.2; Modules §0 | done | Scope guardrails and current milestones not implementation decisions |
| T17 | Handoff and source traceability | PRD §§8–11 | done | Original source dispositions remain in §8. Later owner decisions govern current scope. |

**Readiness** — The first release covers all eight modules in production. This handoff documents requirements. Workflow selection, environment verification and release acceptance remain open under §9.
