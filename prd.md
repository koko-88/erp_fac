# AI-Native ERP System — PRD (Extracted Single Source of Truth)

| Item | Value |
|---|---|
| Document | `prd.md` — single source of truth extracted from `all_done/` |
| Extraction date | 2026-12-22 |
| Project title | **AI-Native ERP System** — *An Intelligent Enterprise Resource Planning Platform Integrating Predictive AI, Generative AI, Data Intelligence, and Decision Support* |
| Institution | Alexandria University — Faculty of Computing and Data Science |
| Academic year | 2026–2027 |
| Source corpus | 9 files in `all_done/` (the 7 voice-note `.mp3` files were deleted by the user; their text is in `WhatsApp_messages.txt`) |
| Companion file | `modules.md` — per-module breakdown: Native Odoo Capabilities / AI Solutions / Customization Business Features |
| Rule applied | **No assumptions and no additions.** Every statement is traceable to a source. Conflicts are flagged, not resolved. Missing information is marked *Not stated in corpus*. |

> **CRITICAL STATUS — read before using any requirement in this file.**
> - *"The project is still in its early research and exploration phase. Nothing in the current proposal, architecture, technical design, or implementation plan should be considered final or permanently approved."* The proposal and prior technical decisions are *"preliminary ideas, working assumptions, and an initial conceptual direction — not a finalized project specification."* (MC, *Project Status & Scope Disclaimer*)
> - The 24-page proposal is a **broad conceptual baseline**, not the final approved detailed specification. The supervisor has not approved every model, agent, research method, or architectural detail (MC §10.3; §12).
> - The Industrial Survey is **Proposed / Under Research** — a consolidated draft for team review. The **Scientific Research Survey was not conducted**. **0 of 6 mandatory Odoo practical tests were executed**; there is **no Demonstrated evidence**. No deployment architecture is selected (OI-05, OQ-05/OQ-09 remain open). No novelty claim is made for GNN or Neuro-Symbolic approaches (S header; S §9; S §11.3).
> - The Master Context was written **before** the Industrial Survey. Per the project lead's voice message: treat it as a **proposal**, not a fixed basis; use it to understand the general shape of the project, not as settled requirements (W, voice messages 1 and 3).
> - **No implementation evidence exists** for any model, RAG pipeline, Copilot, agent, integration, or data pipeline (MC §12).

### Where the project stands (as evidenced by the corpus)

| Item | State in corpus |
|---|---|
| Proposal | 24-page Graduation Project Proposal exists and was reviewed (18–19 Nov 2026); conceptual baseline only |
| Master Context | Consolidated 24 Nov 2026; written before the Industrial Survey; explicitly not final |
| Industrial Survey | Consolidated draft dated 8 Dec 2026 (6 platforms, 50 criteria, 25 candidate UCs, 444 evidence entries); status Proposed / Under Research; human review not completed |
| Scientific Research Survey | **Not conducted** |
| Odoo practical validation | **0 / 6 mandatory tests executed; 0 Demonstrated evidence** |
| Implementation | **No evidence** that any model, RAG pipeline, Copilot, agent, integration, data pipeline or Odoo customization is built |
| Supervisor approval | No approval outcome recorded; latest recorded direction (24 Nov 2026) was to conduct the Industrial Survey and Scientific/Research Survey before finalizing/updating the proposal |
| Deployment / architecture decision | Open (OI-05; OQ-05, OQ-09); Odoo 20.0 is only the survey's documentary baseline |
| Scope | Open; survey recommends changes (Proposed) pending team/supervisor review (OQ-15) |
| College requirements | Project I report guide (5 chapters); discussion rules dated 16–20 January 2027; evaluation form (100 marks) |

## Document control

### Source keys and status

| Key | File in `all_done/` | What it is | Status in its own words |
|---|---|---|---|
| **P** | `AI_Native_ERP_Graduation_Project.pdf` | 24-page Graduation Project Proposal (reviewed 18–19 Nov 2026; 24 pages) | Proposal baseline; conceptual baseline, not final (MC §10.3; §11) |
| **MC** | `AI_ERP_Project_Master_Context (2).md` | Master project context consolidated 24 Nov 2026; working source of context | *"Consolidated baseline. Items explicitly marked Open, Proposed, or Needs confirmation must not be treated as final decisions."* Written before the survey (W voice 3) |
| **S** | `Industrial_Survey.md` | OUT-11 Consolidated Industrial Survey Report; 6 ERP platforms; 50 criteria; 25 candidate use cases; 444 evidence entries; consolidation date 2026-12-08 | **Proposed / Under Research**; consolidated draft; not 100% complete; documentary evidence only; no Demonstrated evidence |
| **SL** | `Industrial_Survey_Linked.docx` | Word version of the same survey (215 headings; key terms verified identical). Per W: same file, used for documentation/link checks | Same as S |
| **F** | `Industrial_Survey_FINDINGS_OPPS.docx` | Summary of the Industrial Survey: findings, comparative analysis, opportunities | Draft pending team and supervisor review; provisional, not approved decisions |
| **W** | `WhatsApp_messages.txt` | File-role explanations + text of 7 voice messages (voice notes deleted) | Project-lead context; not a specification |
| **RG** | `Project_1_Report_Guide.pdf` | College guide for the first-semester graduation project report (5-chapter structure) | College requirement |
| **DI** | `تعليمات مناقشه المشاريع للطلاب.pdf` | College instructions and rules for project discussion (16–20 January 2027) | College requirement |
| **EF** | `استماره تقييم مشروع.docx` | College project evaluation form (8 criteria, 100 marks) | College requirement |

### Status labels used in this PRD

| Label | Meaning (as defined by MC §1.1 and S) |
|---|---|
| **[Proposal baseline]** | Explicitly stated in the reviewed 24-page proposal. Not supervisor-approved as final. |
| **[Discussed direction]** | Repeatedly discussed in project conversations, not necessarily finalized in the proposal. |
| **[Confirmed by user]** | Explicitly stated by the user in conversation. |
| **[Proposed]** | An option or recommendation, not an approved decision. |
| **[Open question]** | Requires confirmation or a decision. |
| **[Not implemented / unverified]** | No evidence that this has been built or tested. |
| **[Survey: Documented]** | Stated in vendor documentation reviewed by the Industrial Survey (all sources checked 2026-12-08). Documentary, not practically demonstrated. |
| **[Survey: Inferred]** | Inferred by the survey, not directly documented. |
| **[Survey: Proposed]** | Recommendation/opportunity from the draft survey for team and supervisor review. |

### Requested-section coverage

Status reflects **how much information the `all_done/` corpus contains** for the requested section — not approval or certainty. "Complete" means a dedicated, populated treatment exists in the corpus; "Partial" means related material exists but the section is not fully specified; "Absent" means no source content (not written in this PRD).

| # | Requested label (as listed by user) | PRD section | Coverage | Basis |
|---:|---|---|---|---|
| 1 | Idea | §1 Project Idea & Vision | **Complete** | P §1–§4; MC §2; S/F framing |
| 2 | Problem | §2 Problem Statement | **Complete** | P §2, §20; MC §2.3; F §16 |
| 3 | Features | §3 Business Features | **Partial** | AI/platform features fully enumerated; business-module features are one-line scope only |
| 4 | AI Solutions | §4 AI Solutions | **Complete** | P §5–§15; S §3.4, §7, §8, §11.2 |
| 5 | Scope | §5 Scope | **Partial** | In/out scope stated; final scope not settled in the corpus (OQ-15) |
| 6 | Deliverables | §6 Deliverables | **Complete** | P §33; S outputs; RG/DI/EF college deliverables |
| 7 | Benefits | §7 Business Benefits | **Partial** | P §30–§32, §38 lists qualitative benefit areas and contributions; no quantified targets or baselines |
| 8 | Architecture | §8 Architecture | **Partial** | Conceptual layers/flows/data architecture documented; deployment architecture, service boundaries and API contracts undecided |
| 9 | Project Idea & Vision | §1 (same as #1) | **Complete** | — |
| 10 | Problem Statement | §2 (same as #2) | **Complete** | — |
| 11 | Business Benefits | §7 (same as #7) | **Partial** | — |
| 12 | Business Features | §3 (same as #3) | **Partial** | — |
| 13 | Native Odoo Capabilities | §9 Native Odoo Capabilities | **Partial** | Documented-level assessment of Odoo 20.0 only; 0 practical tests; business features per module not inventoried |
| 14 | AI Solutions | §4 (same as #4) | **Complete** | — |
| 15 | Functional Requirements | §10 Functional Requirements | **Partial** | No numbered FR specification in corpus; capability/use-case/scope statements extracted |
| 16 | Non-Functional Requirements | §11 Non-Functional Requirements | **Partial** | Security, governance, explainability, evaluation, MLOps/LLMOps, constraints exist; no consolidated measurable NFR targets |
| 17 | User Stories | — | **Absent** | No user stories, personas, or story maps anywhere in the corpus |
| 18 | Acceptance Criteria | §12 Acceptance Criteria | **Partial** | Success criteria by domain, evaluation metrics, gates/test plan, college rubric; no per-feature acceptance criteria/thresholds |
| 19 | Requirements | §10–§11 | **Partial** | Same as #15–#16 |
| 20 | Workflows | §13 Workflows | **Partial** | AI/data/decision/agent/alert/RAG/validation flows documented; module-level business process workflows are not present in the extracted corpus |
| 21 | NFRs | §11 (same as #16) | **Partial** | — |
| 22 | KPIs | §14 KPIs | **Partial** | AI evaluation metrics and KPI-reporting purpose exist; no business KPI catalogue, definitions, baselines or targets |
| 23 | Data Requirements | §15 Data Requirements | **Complete** | P §20–§27; MC §5; S §3.4 (per-UC data), §6A (channels/protection) |

**Sections with no source information (not written in this PRD): User Stories.** See §16 for the full gap/open-question list.

---

## 1. Project Idea & Vision

### 1.1 Identity

- **Working title:** AI-Native ERP System. Subtitle: *An Intelligent Enterprise Resource Planning Platform Integrating Predictive AI, Generative AI, Data Intelligence, and Decision Support.* (MC §2.1)
- **Architectural description used in earlier discussions:** *AI Decision Intelligence Layer for Odoo ERP.* Both names describe the same broad direction; the formal proposal title is **AI-Native ERP System**. (MC §2.1) **[Discussed direction]**
- **Academic context:** Alexandria University, Faculty of Computing and Data Science; Graduation Project Proposal; academic year 2026–2027; team size 9 members; project duration approximately 8 months (P p1). *Duration conflict flagged in §16.3.*
- **Primary focus:** Artificial Intelligence and intelligent decision support in ERP systems. **Secondary focus:** Enterprise Data Management lifecycle for AI and analytical workloads. (P p1; MC §2.4)

### 1.2 Core idea

Build an AI-enabled ERP platform using **Odoo as the transactional ERP core and system of record**, then add an intelligent layer that can:

1. Predict business outcomes from structured enterprise data.
2. Detect risks and anomalies.
3. Explain ML predictions in business language.
4. Retrieve relevant information from internal, unstructured company documents.
5. Answer natural-language questions about authorized ERP data.
6. Recommend actions and support business decisions.
7. Prepare and execute controlled ERP workflows through authorized tools, with human approval for sensitive actions.

The project is **not** an attempt to build a new ERP from scratch, and it is **not merely a chatbot or a generic CRUD application**. (MC §2.2; P §1)

The proposal states that *"rather than developing an ERP system from scratch, Odoo will serve as the transactional ERP core and system of record. The primary contribution focuses on the intelligent layer surrounding the ERP, supported by a shared enterprise data foundation."* (P §1) **[Proposal baseline]**

### 1.3 Vision

- *"The vision is to create an ERP environment in which users can move from: 'What happened?' to: 'What is likely to happen, why is it happening, and what should we do?'"* (P §3)
- The complete intelligence progression: **What happened? → What is likely to happen? → Why? → What should we do?** (MC §2.3; P §3)
- *"The AI layer will therefore augment human decision-making rather than replace it."* (P §3; MC §2.3)

### 1.4 AI architecture — four major capabilities

| Capability | Description | Key technology |
|---|---|---|
| Predictive AI | Eight Core ML models analyzing structured enterprise data | Gradient Boosting, Random Forest, Time Series |
| Generative AI | Natural-language interaction and reasoning | External LLM API |
| Enterprise Knowledge | Retrieval from company-created unstructured documents | Unified RAG + pgvector |
| Decision Support | Convert intelligence into actionable recommendations | Agents, Optimization, Business Rules |

*(P §4)* **[Proposal baseline]**

### 1.5 System layers

| Formulation | Layers |
|---|---|
| Proposal §1 (3 layers) | 1. AI & Intelligent Decision Support — **Primary Focus**; 2. ERP Core and Business Operations; 3. Data Management Foundation for (ERP-ML-LLMs) |
| Master Context §3.1 (4 layers) | 1. ERP Core and Business Operations: Odoo; 2. Enterprise Data Management Foundation: ingestion, data quality, standardization, canonical model, curated data, warehouse, versioned feature datasets; 3. AI and Intelligent Decision Support: ML models, explainability, smart alerts, optimization, LLM Copilot, RAG, agents; 4. Governance and Evaluation: authorization, RBAC, audit logs, human approval, AI evaluation, essential MLOps, lightweight LLMOps |

### 1.6 AI layer components (proposal summary)

| Component | Description |
|---|---|
| 8 Core ML Models | Structured prediction across all ERP domains |
| Explainable AI (SHAP) | Business-facing explanations for every prediction |
| Smart Alerts | Proactive risk and anomaly notifications |
| LLM-based ERP Copilot | Full natural-language interface to the ERP |
| Unified RAG System | Single retrieval-augmented knowledge base |
| 4–5 AI Agents | Controlled, human-approved workflow agents |
| Optimization | Decision support for inventory, logistics, and resources |
| GNN R&D | Graph Neural Networks for supplier risk prediction |
| Neuro-Symbolic R&D | Combined ML + rules for anomaly detection |
| Essential MLOps | Model versioning, monitoring, drift detection |
| Lightweight LLMOps | Prompt tracking, cost, quality monitoring |
| Evaluation Framework | Comprehensive evaluation across all AI components |

*(P p2)* **[Proposal baseline]**

**Human-in-the-Loop Principle:** *"AI can analyze, predict, recommend, and prepare ERP actions — but sensitive or high-impact operations require explicit human approval before execution."* (P p2) **[Proposal baseline]**

### 1.7 Positioning after the Industrial Survey

The survey asked *"what AI, analytics and automation capabilities six ERP platforms already provide, and what remaining gaps an independent AI intelligence layer could address"* (S §1). Its conclusion:

- *"The evidence does not support positioning the project as 'adding AI chat, agents or MCP to ERP'. Vendors already cover these, subject to licensing and GA conditions."* (S §1)
- Evidence-backed residual opportunities are narrower: (a) per-prediction explainability for custom predictive use cases; (b) a permission-preserving, data-minimizing and redacting mediation layer for external LLM use; (c) customer-specific predictive models where vendors provide only fixed-purpose models; (d) possibly exploratory relational/graph analytics, where evidence is thin. (S §1)
- Overall direction proposed by the survey: *"Investigate and develop an independent, governed AI intelligence layer that provides measurable capabilities beyond those already available in existing ERP platforms."* (F §17) **[Survey: Proposed — not approved]**
- *"Odoo remains the Proposed initial practical integration target, subject to validation."* (S §2) **[Proposed, not Confirmed]**

---

## 2. Problem Statement

### 2.1 Problem stated in the proposal

*"Traditional ERP systems are primarily designed to record, manage, and report business transactions. Although they provide large amounts of structured operational data, users often need to manually analyze this information to identify risks, predict future events, understand business situations, and determine appropriate actions."* (P §2)

**Core limitations:**

- ERP data is available but is not sufficiently predictive.
- Business risks may only become visible after they occur.
- Decision-making depends heavily on manual analysis.
- Users must navigate multiple ERP screens and reports to obtain information.
- Unstructured company knowledge is difficult to search and use during daily operations.
- Conventional dashboards provide information but do not recommend actions.
- Traditional automation follows predefined workflows with limited cross-source reasoning.

The proposed system addresses these limitations *"by introducing an AI intelligence layer on top of the ERP, transforming ERP data from a passive record of business activity into a source of predictive, explanatory, and decision-support intelligence."* (P §2) **[Proposal baseline]**

### 2.2 Problem stated in the Master Context

- Conventional ERP platforms record transactions and provide operational workflows and reports, but users still need to manually analyze information to understand emerging risks, predict future outcomes, combine information across modules, and decide what action to take. (MC §2.3)
- Internal policies and procedures may also be difficult to retrieve during daily work. (MC §2.3)
- The intended progression: **What happened? → What is likely to happen? → Why? → What should we do?** The AI layer augments human decision-making; it does not replace human responsibility. (MC §2.3)

### 2.3 Data management problem

*"AI systems are highly dependent on data quality and consistency. ERP environments can contain heterogeneous schemas, naming conventions, units, identifiers, and business definitions. Directly connecting each AI model to raw transactional data leads to duplication, inconsistent preprocessing, and maintenance problems."* (P §20)

The data foundation exists to avoid *"connecting every model independently to raw ERP tables with duplicated preprocessing and inconsistent business definitions"* and to create a shared, governed data foundation for analytics and AI. (MC §5.1) **[Proposal baseline]**

### 2.4 Problem framing added by the Industrial Survey

The project initially considered developing an AI-enabled ERP solution based on Odoo and extending it with ML models, AI agents, RAG, an ERP Copilot, Explainable AI, Neuro-Symbolic AI, GNNs, and Enterprise Data Engineering. Before implementation, the survey asked whether comparable capabilities already exist (for example: if SAP already provides AI agents, adding generic AI agents may not be a strong contribution; if Odoo provides an MCP server, basic MCP connectivity may offer limited novelty). The survey is *"not intended to prove that every initially proposed project feature is necessary. If a proposed feature is already available in commercial ERP platforms, it may need to be excluded, narrowed, or redefined."* (F §1)

**Primary research question (S §2):** *"What AI, Analytics, and Automation capabilities do existing ERP platforms already provide, and what remaining gaps could an independent AI intelligence layer address?"*

**Key finding (S §1):** All six assessed platforms document official programmatic APIs with user-context authentication, workflow and approval engines, vendor generative AI assistants and in most cases agents, and a standard agent interface (MCP or equivalent). Vendor predictive ML exists but is mostly fixed-purpose; SAP alone documents a native ML platform. Generic copilot, agent, or MCP functionality is therefore *"not, by itself, a strong standalone project contribution."* (S §1; F §5)

### 2.5 Six issues requiring further assessment before scope is finalized

*(F §16)*

1. **Redefining the project contribution** — AI layer added to Odoo vs. an independent intelligence layer providing specific capabilities not adequately covered by existing ERP solutions.
2. **Secure AI mediation** — whether AI services can interact with ERP data while preserving RBAC, permission propagation, and data masking.
3. **Custom predictive models and explainability** — select predictive use cases based on measurable business value and avoid duplicating models already available in the target ERP.
4. **Research feasibility** — feasibility of GNN and Neuro-Symbolic AI depends on sufficient data and a clearly defined research problem.
5. **Cross-ERP integration** — decide whether to implement multiple ERP integrations or focus initially on Odoo while keeping the architecture extensible.
6. **Scope and time feasibility** — evaluate 8 ML models, 4–5 agents, and multiple R&D tracks against team size, skills, and graduation timeline.

### 2.6 Not stated in the corpus

- Who is affected (stakeholders/personas) is not explicitly identified. The college report guide asks for stakeholders (RG Ch. 2.3), but the corpus does not name them.
- No quantified baseline or quantified cost of the problem (e.g., time lost, error rates, revenue impact) is stated.

---

## 3. Business Features

> The corpus contains **no standalone business-features specification**. The features below are extracted from (a) the proposal's ERP functional scope, (b) the proposal's derived business capabilities, (c) the platform/governance/data features of the proposal and Master Context, and (d) the survey's capability-area register. Detailed module-by-module breakdown is in `modules.md`.

### 3.1 ERP functional modules in scope

*(P §17; MC §3.2)* **[Proposal baseline]**

| Module | Intended scope |
|---|---|
| Sales | Quotations, customer orders, sales workflows, sales performance information |
| CRM | Customer management, opportunities, activities, interaction history |
| Inventory | Products, stock levels, stock movements, inventory operations |
| Procurement | Suppliers, purchase orders, procurement workflows, supplier information |
| Finance | Invoices, payments, financial transactions, financial KPIs |
| HR | Employees, relevant HR operations |
| Warehouse | Warehouse organization, stock movement, warehouse operations |
| Logistics | Shipping, delivery, routes, logistics operations |

> *"These are the proposal's functional areas. The exact depth of customization and which workflows will be demonstrated must be prioritized during implementation."* (MC §3.2)

### 3.2 Derived business capabilities (from the eight core models)

*"The eight core models support a larger set of business capabilities without requiring a separate model for every downstream use case."* (P §6)

| Core model | Derived capabilities |
|---|---|
| Demand Forecasting | Future Inventory Requirement → Replenishment Recommendation → Stockout Prevention |
| Customer Churn | Customer Risk Score → Retention Priority → Recommended Action |
| Supplier Risk | Supplier Ranking → Procurement Risk → Supplier Recommendation |
| Stockout Prediction | Inventory Risk → Replenishment Priority → Purchase Recommendation |
| Financial Risk | Customer / Transaction Risk → Collection Priority → Financial Decision Support |

*(P §6)* **[Proposal baseline]**

### 3.3 Business automation and decision features

| Feature | What the corpus states | Source |
|---|---|---|
| Smart Alerts | Combine ML predictions + business rules to proactively identify important business situations: high customer churn probability; increasing supplier risk score; high inventory stockout probability; unusual or anomalous transactions; procurement process anomalies; financial credit or payment risk; operational performance degradation. Alerts should be actionable, traceable, and tied to a responsible business workflow; avoid alerts with no defined owner or response. | P §8; MC §4.4 |
| Optimization-based decision support | Inventory replenishment; order allocation; logistics planning; resource allocation. Cycle: ML Prediction → Optimization / Recommendation → Human Approval → ERP Execution. | P §10; MC §4.7 |
| LLM ERP Copilot | Natural-language interface to ask about ERP data and business state, request summaries/trends, analyze situations, explain ML predictions, query policies/procedures, request recommendations, initiate/monitor controlled workflows, prepare ERP actions for human approval. | P §11; MC §4.8 |
| Unified RAG knowledge access | One unified RAG system for unstructured enterprise knowledge: policies and standards, SOPs, internal manuals, procurement/supplier guidelines, HR policies, operational procedures, product/service documentation. | P §12; MC §4.9 |
| Controlled AI agents | 4–5 agents acting as human-approved execution agents for Procurement, Inventory, Sales/CRM, Finance/Operations, Logistics. | P §13; MC §4.10 |
| Human approval & audit | Human-in-the-loop; explicit approval for sensitive/high-impact operations; audit logging of significant AI/agent actions. | P §19; MC §6.4 |
| Prediction write-back & explanations | Predictions/explanations surfaced to users; survey documents that Odoo has no dedicated prediction/explanation UI component, so custom fields/views are needed. | S §5.1.4 (AI-08); S §8 OPP-01 |

### 3.4 Platform, data and governance features

- **ERP–AI integration:** controlled API and tool layer; *"the LLM does not have direct database access and cannot invent answers about ERP state."* (P §18)
- **Enterprise Data Foundation:** ingestion pipeline; Raw/Bronze layer; Data Quality pipeline; Standardization layer; Canonical Data Model; curated enterprise datasets; Data Warehouse; versioned ML feature datasets. (P §22–§24, §33; MC §5)
- **Feature management:** documented feature definitions; versioned feature sets; historical point-in-time snapshots; training/serving parity; reproducibility; model lineage. (P §23)
- **MLOps:** dataset/version tracking; experiment tracking; model versioning; automated validation gates; controlled deployment; prediction logging; data-drift monitoring; model-drift monitoring. (P §25)
- **LLMOps:** prompt version tracking; response latency; token usage and cost; retrieval quality; response quality and hallucination patterns; agent/tool execution logs. (P §26)
- **Security and governance:** RBAC; API authorization; agent permissions; data restrictions by role; audit logs; human approval; data protection. (P §19)
- **Evaluation:** continuous evaluation across ML, GNN R&D, Neuro-Symbolic R&D, RAG, Copilot, agents. (P §15)
- **Native Odoo platform features** that the project builds on are listed in §9.

### 3.5 Survey capability areas (candidate — may change)

*(S §3.4; S §7.1)*

| ID | Capability Area | Purpose | Project relevance | Status (survey) |
|---|---|---|---|---|
| CA-01 | Predictive Machine Learning | Predict business outcomes and risks using structured ERP data. | Supports predictive decision-making across ERP operations. | Broad research direction |
| CA-02 | Explainability and Prediction Interpretation | Explain model predictions and communicate their business implications. | Helps users understand and evaluate AI-supported decisions. | Research direction; SHAP is a proposed approach |
| CA-03 | AI Agents and Controlled Automation | Allow AI agents to retrieve information, prepare actions, and interact with ERP workflows through controlled tools. | Supports intelligent assistance while preserving permissions and human oversight. | Broad research direction |
| CA-04 | Enterprise Knowledge and RAG | Retrieve relevant information from unstructured enterprise documents. | Makes company knowledge accessible through grounded AI responses. | Broad research direction |
| CA-05 | Graph-Based Relational Intelligence | Investigate whether relationships among ERP entities can support advanced risk analysis. | Potentially supports supplier and supply-chain relationship analysis. | R&D direction; implementation details open |
| CA-06 | Neuro-Symbolic and Rule-Augmented Intelligence | Investigate the combination of ML detection with explicit business rules. | Potentially supports anomaly detection and business-rule validation. | R&D direction; implementation details open |
| CA-07 | Enterprise Data Foundation | Ingest, standardize, govern, and prepare enterprise data for AI and analytics. | Provides consistent, traceable data for multiple AI capabilities. | Broad research direction |
| CA-08 | Copilot and Decision Support | Investigate natural-language assistance, alerts, recommendations, and optimization. | May improve access to business information and decision workflows. | Lower-confidence Candidate Capability Area |

**Odoo coverage of capability areas (S §7.1):** CA-01 Partially Covered; CA-02 No Evidence of Coverage; CA-03 Partially Covered; CA-04 Partially Covered; CA-05 No Evidence of Coverage; CA-06 Partially Covered; CA-07 Partially Covered; CA-08 Partially Covered.

### 3.6 Feature status after the survey (proposed, not decided)

The survey recommends against presenting these as primary contributions (S §8; F §11):

| Item | Survey recommendation |
|---|---|
| Generic ERP Copilot / AI Chat | Do not present as the main innovation; at most a governance wrapper (NOT-01) |
| Generic Cross-Module Data Preparation | Treat as supporting functionality rather than a research contribution (NOT-02) |
| Building MCP Connectivity | Do not present basic MCP connectivity as a contribution; reuse vendor MCP where suitable (NOT-03) |

These recommendations and the full scope-implication table are in §4.15. **They are [Survey: Proposed] inputs for team and supervisor review, not decisions.** (S §11.2; F §14)

### 3.7 Not stated in the corpus

- No detailed business feature list per ERP module (e.g., pricing, discounts, commissions, payroll, recruitment, putaway strategies, route planning rules).
- No role/permission matrix for business users.
- No business process descriptions for the eight modules beyond the one-line scope in §3.1.

---

## 4. AI Solutions

> **Status:** Everything in §4.1–§4.11 is **[Proposal baseline]** — a conceptual baseline, not supervisor-approved final commitments (MC §10.3). §4.13–§4.15 are the draft survey's candidate use cases, opportunities and proposed recommendations. **Nothing here is implemented or verified.**

### 4.1 Eight Core ML Models (proposal baseline)

*"The project will implement 8 Core ML models selected according to meaningful ERP business problems rather than maximizing the count of models."* (P §5)

| # | Model / use case | Type | Main output |
|---:|---|---|---|
| 1 | Sales Demand Forecasting | Time series / regression | Future product demand |
| 2 | Customer Churn Prediction | Classification | Churn probability |
| 3 | Customer Value / Sales Prediction | Regression | Expected customer value or sales |
| 4 | Inventory Stockout Risk | Classification | Stockout probability |
| 5 | Supplier Risk Prediction | Classification | Supplier risk score / category |
| 6 | Payment / Financial Risk Prediction | Classification | Payment-risk probability |
| 7 | Transaction Anomaly Detection | Unsupervised / semi-supervised | Anomaly score |
| 8 | Product / Customer Recommendation | Recommendation / ranking | Ranked recommendations |

**Model-list discrepancy (flagged, not resolved):** An October 2026 discussion used a different list: Demand Forecasting, Customer Churn, Supplier Risk, Stockout, Payment Delay, Revenue Forecasting, Anomaly Detection, and Recommendation. The proposal's final list instead says **Customer Value / Sales Prediction** and **Payment / Financial Risk Prediction**. *"Do not silently merge these lists. The proposal list is the current documentary baseline; confirm the final model definitions, labels, datasets, and business owners with the team/supervisor."* (MC §4.1; OQ-02, OQ-03, OQ-04)

**Model development pipeline (P p5 diagram):** Business Problem → Data → Feature Engineering → Model → Prediction → Explanation → ERP Integration → Business Action → Evaluation.

### 4.2 Primary ML approaches (proposal)

- Gradient Boosting (XGBoost / LightGBM)
- Random Forest
- Logistic Regression
- Time-series methods (ARIMA, Prophet, or similar)
- Recommendation / ranking approaches (collaborative filtering, learning-to-rank)

*"Advanced architectures will only be introduced where they are justified by the problem and experimental evidence."* (P §5; MC §4.2)

### 4.3 Derived AI capabilities

See the derived-capabilities table in §3.2 (P §6).

### 4.4 Explainable AI — SHAP

- *"All eight Core ML models will use SHAP-based explainability where technically appropriate, transforming opaque model outputs into business-facing narratives."* (P §7)
- Example: without XAI — customer churn probability = 82%; with XAI — *"The customer has a high churn risk primarily due to declining purchase frequency, reduced order value, and an extended period since the last transaction."* (P §7)
- **SHAP support levels:** global feature importance across the model; local prediction explanations for individual records; feature contribution charts; business-facing narrative explanations; evidence for Smart Alerts and recommendations. (P §7; MC §4.3)
- **Boundary:** *"SHAP explains ML predictions only. It is not presented as an explanation of the LLM's internal reasoning."* (P §7; MC §4.3)
- **Survey status:** Odoo has No Evidence of Coverage for per-prediction explainability (AI-04 scored 1; SF-14); per-prediction explanation was found only in SAP Analytics Cloud Smart Predict (Vendor Ecosystem) and ISLM key influencers (low confidence); D365 shows only global "most influential data". (S §1; S §5.1.4; S §7.3)

### 4.5 Smart Alert System

**Alert types:** high customer churn probability; increasing supplier risk score; high inventory stockout probability; unusual or anomalous transactions; procurement process anomalies; financial credit or payment risk; operational performance degradation. (P §8; MC §4.4)

**Alert processing pipeline (P p7 diagram):** Detection → Severity Classification → Explanation Generation → Evidence Assembly → Recommended Action → Notification → Audit Trail.

**Design rule:** *"Alerts should be actionable, traceable, and tied to a responsible business workflow. Avoid generating alerts with no defined owner or response."* (MC §4.4)

### 4.6 Optimization-based decision support

*"Optimization is included as a practical decision-support capability, not as a major research focus."* (P §10)

| Domain | Optimization problem |
|---|---|
| Inventory Replenishment | Determine optimal order quantities subject to cost and capacity constraints |
| Order Allocation | Allocate orders across suppliers to minimize risk and cost |
| Logistics Planning | Route and schedule deliveries efficiently |
| Resource Allocation | Assign resources across competing operational needs |

**Cycle:** ML Prediction → Optimization / Recommendation → Human Approval → ERP Execution. (P §10; MC §4.7)

### 4.7 LLM-based ERP Copilot

*"The system includes a full LLM-based ERP Copilot providing a natural-language interface through which users interact with all ERP and AI capabilities."* (P §11)

**Copilot capabilities:**

- Ask questions about ERP data and business state.
- Request summaries and trend analysis.
- Analyze specific business situations.
- Request explanations of ML predictions.
- Query company policies and procedures.
- Request AI-generated recommendations.
- Initiate and monitor controlled workflows.
- Prepare and submit ERP actions for human approval.

**Grounding architecture — the LLM is not a source of truth (P §11; MC §4.8):**

- Structured ERP data: LLM → Authorized API / Tool → ERP / Data → Result.
- Unstructured knowledge: LLM → RAG → Retrieved Documents → Answer.
- The LLM must not fabricate ERP state or rely on unsupported assumptions.

**Technology:** external LLM API (P §4; MC §4.8). **Survey note:** Odoo's native Ask AI/agents route through Odoo IAP to OpenAI or Gemini with "global" inference residency; provider is auto-selected in v20+ (S §5.7.2 AI-N01/AI-N02; S §6A.7.1).

### 4.8 Unified RAG System

- *"One unified Retrieval-Augmented Generation (RAG) system serves all unstructured enterprise knowledge retrieval."* (P §12)
- **Document corpus:** company policies and standards; Standard Operating Procedures (SOPs); internal manuals and guidelines; procurement and supplier guidelines; HR policies; operational procedures; product and service documentation. (P §12)
- **RAG pipeline (P p9 diagram):** Documents → Parsing → Chunking → Embeddings → PostgreSQL + pgvector → Retrieval → Context → External LLM.
- **Proposal technology:** PostgreSQL + pgvector for the vector store; embedding-model selection should be evaluated systematically. (MC §4.9)
- **Boundary:** RAG is for unstructured documents; it is not a replacement for querying structured ERP records through authorized APIs/tools. (MC §4.9)
- **Survey note:** Odoo agent Sources provide native RAG (files, links, Documents, Knowledge articles; optional "Restrict answers to Sources"); permission-awareness of Sources is undocumented (AMB-11/A-09). (S §5.7.2 AI-N02; S §5.1.4 DOC-03)

### 4.9 Controlled AI Agents

*"The project implements 4–5 controlled AI Agents that act as human-approved execution agents for specific ERP domains."* (P §13)

| Agent | Primary responsibilities |
|---|---|
| Procurement Agent | Supplier selection, purchase order preparation, procurement risk management |
| Inventory Agent | Stock monitoring, replenishment recommendations, warehouse coordination |
| Sales / CRM Agent | Customer opportunity management, churn intervention, sales analysis |
| Finance / Operations Agent | Invoice processing, payment risk monitoring, financial reporting |
| Logistics Agent | Delivery scheduling, route optimization, shipment tracking |

**Agent execution architecture (P p9 diagram):** User Request → Agent → Reasoning / Planning → Authorized Tool / API → Proposed Action → Human Approval → Controlled Execution → Audit Log.

**Agent governance (P §13; MC §4.10):**

- Defined responsibilities with no scope creep.
- Authorized tools only — no unrestricted database access.
- Business rules and operational guardrails.
- Permission boundaries per agent.
- Full audit logging for all actions.
- Human approval required for all sensitive operations.

**Count note:** *"The proposal does not require five agents if four are sufficient; it states 4–5. Avoid creating agents merely to increase the count."* (MC §4.10)

### 4.10 Advanced AI Research & Development

*"The project deliberately limits major R&D to two focused areas so that advanced research remains achievable within the eight-month project duration."* (P §9)

#### 4.10.1 Graph Neural Networks (GNN) for Supplier Risk Prediction

**Research question:** *"Can relational information between ERP entities improve supplier-risk prediction compared with conventional tabular ML?"* (P §9.1)

| Graph entity | Relationships modeled |
|---|---|
| Suppliers | Connected to products, purchase orders, transactions |
| Products | Linked to suppliers, warehouses, categories |
| Purchase Orders | Join suppliers to products and transactions |
| Transactions | Financial events tied to suppliers and orders |
| Warehouses | Receiving points linked to products and suppliers |

The GNN will be experimentally compared against non-graph baselines. *"The project does not presuppose GNN superiority — conclusions will be evidence-based."* (P §9.1) **No novelty claim is made.** (S §8 OPP-04)

#### 4.10.2 Neuro-Symbolic AI for Anomaly Detection

| Component | Role |
|---|---|
| ML-based Detection | Identifies statistically unusual transactions from historical patterns |
| Symbolic Business Rules | Determines whether a flagged transaction violates known constraints |
| Neuro-Symbolic Fusion | Combines both signals for higher precision with fewer false positives |

**Comparative evaluation:** ML-only detection vs. rule-only detection vs. combined Neuro-Symbolic detection; metrics: detection quality, false-positive rate, robustness, explainability, business-rule compliance. (P §9.2)

**Survey caveat:** Odoo coverage for CA-06 is Partially Covered via rule-based duplicate detection and audit trail; the ML anomaly component is No Evidence of Coverage. No novelty claim. (S §7.3; S §8 OPP-05)

### 4.11 Fine-tuning

- *"Fine-tuning is not a core implementation requirement. The primary system relies on external LLM APIs, prompt engineering, tool calling, RAG, and structured evaluation."* (P §14)
- *"If sufficient time and suitable data are available, fine-tuning may be conducted as an optional R&D experiment and compared against the baseline RAG / prompt-based approach."* (P §14; MC §4.11)

### 4.12 Evaluation framework (summary)

Evaluation is continuous, not postponed until the final demonstration. Metrics: classification (precision, recall, F1, ROC-AUC, PR-AUC, calibration); regression/forecasting (MAE, RMSE, MAPE, time-aware validation); ranking/recommendation; GNN vs non-graph baselines; Neuro-Symbolic ML-only vs rule-only vs combined; RAG (retrieval relevance, context precision/recall, answer correctness, faithfulness, latency); Copilot (groundedness, hallucination rate, task success, latency, cost, safety); agents (task completion, tool-selection accuracy, execution correctness, approval compliance). (P §15; MC §7) Full table in §12.1.

### 4.13 Survey candidate use case register (25 UCs) and Odoo coverage

*All UCs are **Candidate – may change** (S §3.4). Odoo coverage is the survey's documented-level status (S §7.2): PC = Partially Covered; NEoC = No Evidence of Coverage; FC = Fully Covered.*

| UC | Candidate use case | Description | Data requirements | Odoo coverage |
|---|---|---|---|---|
| UC-01 | Sales Demand Forecasting | Estimate future product demand to support planning. | Historical sales, order lines, product data, dates, stock context, data export. | PC |
| UC-02 | Customer Churn Prediction | Identify customers who may stop purchasing or disengage. | Customer records, CRM history, activities, sales history, historical features. | NEoC |
| UC-03 | Customer Value / Sales Prediction | Estimate future customer value or expected sales. | Customer and sales relationships, transaction history, historical targets. | NEoC |
| UC-04 | Inventory Stockout Risk | Identify products at risk of running out of stock. | Stock levels, movements, sales demand, procurement, replenishment history. | PC |
| UC-05 | Supplier Risk Prediction | Estimate supplier risk using operational and relational information. | Supplier records, products, purchase orders, transactions, delivery and quality history. | NEoC |
| UC-06 | Payment / Financial Risk Prediction | Identify payment or financial risk patterns. | Invoices, payment records, transaction history, customer/supplier relationships. | NEoC |
| UC-07 | Product / Customer Recommendation | Generate relevant product or customer recommendations. | Product, customer, sales, order, and interaction history. | NEoC |
| UC-08 | Prediction Explanation Surfacing | Make model predictions understandable to ERP users. | Prediction write-back, associated record access, explanation fields, UI or workflow integration. | NEoC |
| UC-09 | Business-Facing Prediction Explanation | Present relevant prediction factors in understandable business language. | Prediction metadata, feature contribution access, user-facing display or Copilot integration. | NEoC |
| UC-10 | Controlled Procurement Assistance | Assist with supplier evaluation and procurement preparation. | Supplier and purchase-order access, business rules, approved procurement actions, permissions. | PC |
| UC-11 | Inventory Operations Assistance | Assist with stock monitoring and replenishment preparation. | Stock and movement access, replenishment operations, approved workflow execution. | PC |
| UC-12 | Sales / CRM Assistance | Assist with customer and opportunity analysis and approved CRM actions. | Customer, opportunity, activity, and sales access; approved CRM actions. | PC |
| UC-13 | Finance / Operations Assistance | Assist with financial and operational information and controlled workflows. | Invoice and payment access, transaction history, business rules, restricted financial actions. | PC |
| UC-14 | Logistics Assistance | Assist with shipment and delivery information and selected logistics workflows. | Shipment, delivery, route, and warehouse data; approved logistics actions. | PC |
| UC-15 | Policy and SOP Question Answering | Help users retrieve relevant internal policies and procedures. | Document access, metadata, search, permission-aware retrieval. | PC |
| UC-16 | Document-Grounded Business Assistance | Provide answers grounded in internal manuals, procurement guidelines, and operational documents. | Document retrieval, entity context, permissions, external LLM integration. | PC |
| UC-17 | Relational Supplier Risk Analysis | Investigate whether relationships among suppliers, products, purchase orders, transactions, and warehouses improve supplier-risk analysis. | Access to entities, relationships, historical records, and graph-extractable data. | NEoC |
| UC-18 | Transaction Anomaly Detection with Business Rules | Identify unusual transactions and investigate whether explicit business rules can improve detection and interpretation. | Transaction history, change history, business rules, validation logic, relevant transaction context. | PC |
| UC-19 | Cross-Module Enterprise Data Preparation | Prepare consistent data from different ERP modules for analytics and AI. | Authorized data extraction, entity relationships, metadata, incremental updates, historical access. | PC |
| UC-20 | Versioned AI Dataset Preparation | Produce reproducible datasets and features for model training and inference. | Historical exports, data change tracking, transaction history, metadata and data-quality information. | NEoC |
| UC-21 | Natural-Language ERP Copilot | Allow users to ask questions about authorized ERP information and business operations. | Structured data access, external LLM integration, permission propagation, tool execution. | PC |
| UC-22 | Smart Business Alerts | Surface important risks or operational situations that require attention. | Relevant ERP events, historical data, prediction outputs, business rules, alert workflows. | PC |
| UC-23 | Optimization-Based Decision Support | Investigate recommendations for replenishment, allocation, logistics, or resource planning. | Operational constraints, inventory, procurement, logistics, business rules, controlled action workflows. | PC |
| UC-24 | Governed and Secure Data Delivery for AI | External AI services and analytics components require ERP data, but extraction must respect authorization, data protection, and deployment-specific restrictions. | Authorized data access, supported extraction channels, field-level controls, encryption, and deployment-specific data connectivity. | PC |
| UC-25 | Sensitive Data Handling for LLM and Agent Calls | LLM and agent workflows may receive sensitive ERP data that is unnecessary for answering a question or executing a task. | Sensitive-field permissions, API access controls, documented AI data handling policies, and secure network connectivity. | PC |

### 4.14 Survey opportunities and items not recommended as contributions

#### Opportunities (OPP-01 … OPP-06)

| ID | Title | Capability area / UCs | Relevance | Complexity | Potential contribution of an independent AI layer |
|---|---|---|---|---|---|
| OPP-01 | Explainability for Custom ML Models | CA-02 / UC-08, UC-09 | High | Medium | Per-prediction explanations (e.g., SHAP — a *Proposed* technique only) for the project's own models, written back to the ERP through documented APIs. Not Implemented / Unverified. |
| OPP-02 | Customer-Specific Predictive Models | CA-01 / UC-02, UC-03, UC-05, UC-06 | High | Medium–High | Customer-specific predictive models fed by documented extraction channels. Must be checked against the target ERP; absence elsewhere is mostly Insufficient Evidence, not a Confirmed Gap. Not Implemented / Unverified. |
| OPP-03 | Secure AI Mediation Layer | CA-07, CA-03 / UC-24, UC-25 | High | Medium | Intermediary layer: preserve the user's ERP permissions; retrieve only authorized data; minimize data sent to the LLM; redact sensitive fields; log tool calls and AI-initiated actions; support customer-selected LLM providers; require human approval for sensitive operations. Relevant to MENA data-governance and residency requirements. Not Implemented / Unverified. |
| OPP-04 | Graph-Based Supplier Risk | CA-05 / UC-17 | Medium | High | Exploratory graph-based relational analytics (GNN is a *Proposed* research direction). **No novelty claim.** Evidence thin; feasibility depends on relational data volume/quality. Status: Exploratory. |
| OPP-05 | Neuro-Symbolic Anomaly Detection | CA-06 / UC-18 | Medium | Medium–High | Rule-augmented anomaly scoring (neuro-symbolic is a *Proposed* direction; **no novelty claim**). Evaluate ML-only vs rule-only vs combined on detection quality, false-positive rate, robustness, explainability, business-rule compliance. Status: Proposed research direction. |
| OPP-06 | Versioned AI Dataset Preparation | CA-07 / UC-20 | Low–Medium | Low–Medium | Dataset snapshotting and versioning outside the ERP. *"Generic MLOps, not ERP-specific"*; supporting infrastructure rather than a strong standalone research contribution. |

*(S §8; F §10)* **[Survey: Proposed]**

#### Not recommended as primary contributions

| ID | Item | Survey recommendation |
|---|---|---|
| NOT-01 | Generic ERP Copilot / AI Chat and generic assistance UCs (UC-21, UC-13, UC-10–UC-14) | **Not recommended as a primary contribution.** At most a governance wrapper (see OPP-03). Vendor copilots/agents exist on all six platforms; MCP on all six. |
| NOT-02 | Generic cross-module data preparation (UC-19) | Adapter-level extraction only; not a research contribution. Supporting functionality. |
| NOT-03 | Building MCP connectivity (INT-06) | **Remove "build MCP connectivity" as a contribution.** Reuse the vendor MCP where suitable. MCP is documented by all six vendors. |

*(S §8; F §11)* **[Survey: Proposed]**

### 4.15 Survey implications for project scope (proposed — for team and supervisor review)

*(S §11.2; F §14)* **[Survey: Proposed — not decisions]**

| Recommendation | Scope element | Rationale (evidence) |
|---|---|---|
| **Remove** | "Connecting LLMs/agents to the ERP via MCP or tool calling" as a claimed contribution | Vendor MCP documented on all six (NOT-03) |
| **Remove or demote** | Generic natural-language ERP copilot / chat (UC-21) and generic assistance UCs (UC-10–UC-14) as primary features | Fully Covered on Oracle Fusion and D365; Partially Covered elsewhere with vendor agents (NOT-01) |
| **Narrow** | CA-03 agents → governance of agent actions (approval, permission fidelity, audit) rather than agent capability itself | Vendor agents exist; guardrail weaknesses documented (Odoo AI server actions; Flow default auto-approval) |
| **Narrow** | CA-01 → use cases without vendor models on the target ERP (UC-02, UC-03, UC-05); drop UC-01/UC-06 where a vendor covers them on the chosen platform | D365 UC-01/UC-06 Fully Covered; Odoo has only lead scoring |
| **Keep (strongest evidence)** | CA-02 explainability (UC-08, UC-09) for the project's own models | Per-prediction explanation found only in SAP ecosystem / low-confidence native sources |
| **Keep / add emphasis** | UC-24 / UC-25 governed and sensitive data handling (SQ-01) | Cross-region AI processing; restricted-field behaviour Insufficient Evidence; masking rare |
| **Replace or defer** | CA-05 graph (UC-17) and CA-06 neuro-symbolic (UC-18) → exploratory or optional unless data feasibility is shown; no novelty claim | NEoC / IE evidence only; vendor narrative anomaly features exist |
| **Defer** | UC-20 dataset versioning and UC-23 optimization as research contributions | Generic MLOps / Insufficient Evidence |
| **Keep as Proposed** | Odoo as initial practical target | Odoo DS-1–DS-3 Available; gates Passed with Constraints; 0 tests executed; Custom-plan dependency |

### 4.16 Open questions specific to AI solutions

- Final model names and prediction targets (OQ-02); whether Customer Value / Sales Prediction is distinct from Revenue Forecasting (OQ-03); definition of Payment / Financial Risk vs Payment Delay (OQ-04). (MC §13)
- Historical data and labels available per ML use case (OQ-08).
- Exact Copilot tools and permissions (OQ-10); which 4–5 agents are actually needed (OQ-11); which actions require mandatory human approval (OQ-12); RAG corpus documents and owners (OQ-13); evaluation datasets, baselines, acceptance thresholds (OQ-14); supervisor-approved priority if scope exceeds capacity (OQ-15). (MC §13)
- Whether the 8-model list, 4–5 agents, GNN, Neuro-Symbolic component, exact architecture and 28 deliverables are retained after the surveys and supervisor review — **not yet approved** (MC §10.3).

---

## 5. Scope

### 5.1 In scope (proposal baseline)

- **ERP core:** Odoo customized and integrated with the AI and data layers; 8 functional modules (§3.1). (P §16–§17)
- **AI layer:** 8 core ML models; SHAP; Smart Alerts; GNN R&D; Neuro-Symbolic R&D; optimization; LLM Copilot; unified RAG; 4–5 controlled agents; optional fine-tuning experiment. (P §5–§14)
- **Enterprise data foundation:** ingestion, Raw/Bronze, Data Quality, Standardization, Canonical Data Model, curated datasets, Data Warehouse, versioned ML feature datasets. (P §22–§27)
- **Governance and evaluation:** RBAC, API authorization, agent permissions, data restrictions, audit logs, human approval, data protection; MLOps; LLMOps; continuous evaluation. (P §15, §19, §25–§26)
- **Implementation phases (8):** 1 Requirements & Architecture; 2 ERP Foundation; 3 Data Foundation; 4 Core ML; 5 GenAI; 6 Agents; 7 R&D; 8 Integration & Evaluation. (P §35)

### 5.2 Out of scope (proposal §39)

| Out of scope | Reason |
|---|---|
| Training a foundation LLM from scratch | Not feasible within timeline or budget; external API used |
| Fully autonomous ERP operation | Human-in-the-Loop is a core architectural principle |
| Unrestricted AI database access | Security and governance require controlled tool access |
| Enterprise-scale cloud infrastructure | Student-scale deployment is sufficient for demonstration |
| Complex enterprise Feature Store | Versioned feature tables provide necessary governance |
| Full enterprise-scale MLOps | Essential MLOps pipeline is implemented instead |
| GNN / Neuro-Symbolic across all ERP | Focused R&D in two specific problem areas only |
| Multiple independent RAG systems | One unified RAG serves all knowledge retrieval needs |

> *"The system is designed as a research and engineering prototype with production-oriented architectural principles, not a replacement for a large commercial ERP platform."* (P §39)

### 5.3 Scope boundaries and non-claims

The Master Context lists the following as **not established / do not claim** (MC §12):

- That the supervisor approved the 24-page proposal as a final detailed scope.
- That every model, agent, R&D component, and deliverable in the proposal is a final commitment.
- That the two surveys have been completed (the **Scientific Research Survey is not done**; the Industrial Survey is a draft).
- That cross-ERP integration with SAP, Oracle, and Microsoft Dynamics is committed for implementation.
- That the Odoo version, edition, deployment, or API choice is finalized.
- That the architecture has been implemented or validated with a working API proof of concept.
- That datasets, labels, and training/validation splits are ready.
- That any ML model, RAG pipeline, Copilot, agent, or integration is implemented.
- That the eight-month schedule has actual dated milestones or that any milestone is complete.

### 5.4 Proposed scope adjustments (not decided)

The survey's recommendations to remove, demote, narrow, keep, replace/defer scope elements are listed in §4.15. They remain **Proposed** pending team and supervisor review; the survey explicitly says the 8-model list, 4–5 agents, GNN, Neuro-Symbolic component, exact architecture and 28 deliverables are **not** supervisor-approved final commitments (MC §10.3; S §11.2).

### 5.5 Deployment scope — open

- No deployment architecture is selected (OI-05; OQ-05/OQ-09 open). (S header; S §11.3)
- Odoo 20.0 is the survey's **documentary baseline**, not the team's selected validation environment. (S §4.1; AMB-01)
- Available Odoo deployment scenarios: DS-1 Odoo Online (SaaS), DS-2 Odoo.sh (private/managed cloud), DS-3 on-premise/self-hosted; DS-4 Hybrid is Insufficient Evidence. (S §4.1.3; S §6A.1)
- Cross-ERP integration with SAP, Oracle, Microsoft Dynamics: direction to investigate; **not committed**. (MC §10.3; S §10)

### 5.6 Project constraints

| Constraint | Value | Source |
|---|---|---|
| Team size | 9 members | P p1; MC §9.1; S §39 |
| Duration | Approximately 8 months (P p1, §39) — **conflict:** MC §9.3 says "approximately 6 months" and also shows an 8-month earlier schedule; see §16.3 | P; MC |
| Workstreams (proposal) | ERP/Odoo Engineering (2), Backend/API Integration (1), Data Engineering (2), Core ML (2), GenAI/RAG/Agents (1), R&D/MLOps/Evaluation (1) = 9 | P §36; MC §9.2 |
| Budget (proposal) | $80–$550 estimated total (open-source $0; LLM API $60–$150; embeddings/RAG $0–$50; cloud/hosting $0–$150; GPU R&D $10–$150; domain/misc $10–$50) | P §37 |
| Feasibility principle | Build a coherent end-to-end vertical slice early, then expand; prioritize working Odoo workflow, authorized integration path, usable data pipeline and canonical model, a small number of complete model-to-decision workflows, grounded Copilot/RAG, one or more agents with strict tool boundaries and approval, demonstrable evaluation and auditability. | MC §9.4 |

---

## 6. Deliverables

### 6.1 Proposal deliverables — 28 artifacts

*"The final project will deliver 28 concrete artifacts."* (P §33; MC §8) **[Proposal baseline — not verified completed work]**

1. Customized Odoo-based ERP system
2. ERP–AI integration / API layer
3. Shared Enterprise Data Foundation
4. Data ingestion pipeline
5. Raw / Bronze data layer
6. Data Quality pipeline
7. Data Standardization layer
8. Canonical Data Model
9. Curated enterprise datasets
10. Data Warehouse
11. Versioned ML feature datasets
12. Eight Core ML models
13. SHAP-based ML explanations
14. Smart Alert system
15. GNN Supplier Risk R&D prototype
16. Neuro-Symbolic Anomaly Detection R&D prototype
17. Optimization-based decision-support component
18. Unified RAG system
19. PostgreSQL + pgvector vector store
20. Evaluated embedding model selection report
21. External LLM-based ERP Copilot
22. Four to five controlled AI Agents
23. Human-approval mechanism
24. Audit logging system
25. Essential MLOps pipeline
26. Lightweight LLMOps monitoring
27. Comprehensive evaluation framework and results
28. Final integrated system demonstration

### 6.2 Survey outputs (Industrial Survey)

The survey report defines outputs OUT-01 … OUT-13 (S header):

| OUT | Title | Status / location |
|---|---|---|
| OUT-01 | Industrial Survey Research Framework (v1.3) | **Draft – Pending Team and Supervisor Review**; referenced, not reproduced |
| OUT-02 | ERP Platform Profiles | §4 |
| OUT-03 | Capability Area and Use Case Register | §3.4 (Candidate – may change) |
| OUT-04 | ERP Capability Matrix (50 criteria × 6 platforms) | §6.1 and §5.x.4 |
| OUT-05 | Native AI Capability Inventory (AI-01, not scored) | §5.7 |
| OUT-06 | Evidence Register (444 entries, 21 fields) | §12.2 |
| OUT-07 | Vendor Coverage Analysis (CA and UC levels) | §7 |
| OUT-08 | Remaining Gaps Analysis | §8 |
| OUT-09 | Odoo Technical Validation Report | §9 — **plan only; all tests Not Executed** |
| OUT-10 | Cross-ERP Architectural Observations | §10 (limited) |
| OUT-11 | `Industrial_Survey.md` — consolidated report | this document |
| OUT-12 | Deployment-Scenario Matrix | §6.3 |
| OUT-13 | SQ-01 Research Findings (data delivery, deployment, data protection) | §6A |

**Not produced:** the separate **Scientific Research Survey** (`Scientific_Research_Survey.md`) was not conducted (S header; MC §10.4; F §15).

### 6.3 Odoo practical validation deliverables (planned; none executed)

Test status register (S §9.1): **Executed 0 of 6 mandatory, 0 of 3 optional, 0 of 3 future.**

| Test | Title | Category | Gate / criteria mapping | Status |
|---|---|---|---|---|
| T-01 | API Authentication | Mandatory | G-01, G-03, G-06 | Not Executed |
| T-02 | Read Business Records | Mandatory | G-02 | Not Executed |
| T-03 | Pagination and Filtering | Mandatory | G-02 | Not Executed |
| T-04 | Create / Update Business Record | Mandatory | G-04 (supporting; not sufficient alone) | Not Executed |
| T-05 | Restricted User Access | Mandatory | G-03, G-05 | Not Executed |
| T-06 | Controlled Custom Business Action | Mandatory | G-04 | Not Executed |
| T-10 | Bulk & Incremental Extraction | Optional | DAT-03, DAT-05, DAT-10 | Not Executed |
| T-11 | Restricted-Field API Behaviour | Optional | SEC-10, G-05 supporting | Not Executed |
| T-12 | Transport Encryption Enforcement | Optional | SEC-09 | Not Executed |
| T-07 | Retrieve Business Documents | Possible future | DOC-01 | Not Executed |
| T-08 | Trigger ERP Workflow | Possible future | INT-03, AUT-01 | Not Executed |
| T-09 | Audit AI-Initiated Action | Possible future | SEC-07, DAT-08 | Not Executed |

**Execution order:** pre-validation → T-01 → T-02/T-03 → T-04 → T-05 (+T-11) → T-06, then optional T-10, T-12 and future T-07..T-09; run separately per chosen DS. (S §9.2)

### 6.4 College submission requirements and deliverables

**From the project discussion instructions (DI):**

- Discussions are held **16–20 January 2027** inside the faculty, per the approved schedule; students must attend at least 15 minutes early; **all team members must attend and participate**; no parents/guardians allowed. (DI §1)
- **Printed copies:** Project I students submit **four copies** of the project report, **spiral wire-bound** (three for committee members + one for control). Project II students submit **four copies**, **black hard cover with gold printing** (three for committee + one for control). (DI §2)
- **Electronic copy:** each team submits a **flash drive** to control containing: final report as PDF named **Documentation**; project code in a folder named **Code**; presentation in a folder named **Presentation**; a **README** file with run instructions if any. Files must be verified to open/run. (DI §3)
- **Evaluation forms:** each team prints approved evaluation forms **one per student**; all identification data at the top must be completed **electronically before printing**; handwritten or incomplete forms are rejected; printed forms are handed to the academic supervisor inside the committee. (DI §4)
- **Presentation readiness:** presentation and practical application must be ready before the discussion; observe the allotted time; every student must be ready to answer questions about the project and their individual contribution; keep a backup copy of project files and presentation. (DI §5)

**From the Project I report guide (RG):**

- Report structure: **five chapters** — (1) Introduction and Background (introduction/background, problem statement, motivation and significance, aim and objectives, project plan and scope); (2) Literature Survey (related work/existing solutions and gap, proposed solution, stakeholders); (3) Analysis and Design (requirements, tools/methodology/team/timeline, architecture and diagrams); (4) Implementation and Evaluation (overview/components, data and preparation, tests, metrics, results, limitations; label planned tests clearly); (5) Future Work and Conclusion. (RG)
- First page: title page with university, faculty names, programme, project title, academic year and semester, supervisor; list all team members and student IDs. (RG)
- Table of contents with page numbers; list of figures, list of tables, list of abbreviations where applicable. (RG)
- Abstract **150–250 words**, **3–5 keywords**, covering problem, objectives, proposed approach, work completed in Project I, expected outcomes of Project II. (RG)
- Clearly distinguish completed work from ongoing and planned work; list every cited source using one citation style. (RG)

**From the evaluation form (EF):**

| # | Evaluation criterion | Max marks |
|---:|---|---:|
| 1 | Potential to employ the project idea in industrial and other important applications; student's awareness of fields that can benefit from the project | 15 |
| 2 | Clarity of the working method, sequence of steps, and clarity of its scientific basis | 15 |
| 3 | Clarity of results, their link to project objectives, quality of presentation and discussion | 15 |
| 4 | Consistency of results with the project's stated objectives | 15 |
| 5 | Recommendations and future ideas for project development | 10 |
| 6 | Accuracy and recency of scientific sources used | 10 |
| 7 | Technical output: writing language, report clarity, font, numbering, image accuracy, heading formatting, etc. | 10 |
| 8 | Student's ability to scientifically defend the project and the logic of answers to questions | 10 |
| | **Total** | **100** |

Three score columns: supervisor, first examiner, second examiner; intermediate grade out of 100. (EF)

### 6.5 Recommended working documents (not yet produced)

MC §14 recommends keeping these as separate, focused documents: (1) Industrial Survey report and ERP vendor capability matrix; (2) Scientific/Research Survey report and literature matrix; (3) Revised supervisor-reviewed Project Proposal / scope; (4) Project Charter; (5) System Architecture and ADRs; (6) Business Requirements / use cases; (7) ERP module and workflow specifications; (8) API contracts and integration documentation; (9) Data dictionary and Canonical Data Model; (10) Per-model ML specifications and dataset cards if retained; (11) Research experiment plans; (12) RAG/Copilot/Agent specifications and tool permissions; (13) Security, RBAC, approval, and audit design; (14) Evaluation plan and experiment results; (15) Team roster, ownership, and dated project plan; (16) Progress log and issue/risk register.

---

## 7. Business Benefits

### 7.1 Business benefits (proposal)

*(P §30)* **[Proposal baseline]**

| Benefit area | Expected outcome |
|---|---|
| Decision Speed | Faster, evidence-based decisions supported by AI predictions and explanations |
| Risk Management | Early identification of supplier, inventory, financial, and customer risks |
| Inventory | Better inventory management with AI-driven replenishment |
| Customer Retention | Proactive churn intervention based on prediction scores |
| Supplier Management | Data-driven supplier selection and risk monitoring |
| Procurement | More efficient procurement with AI-assisted workflows |
| Visibility | Better operational visibility through smart alerts and dashboards |
| Knowledge Access | Easier access to company knowledge through natural language |
| Efficiency | Reduced manual analysis time through automation and summarization |

### 7.2 Technical benefits (proposal)

*(P §31)*

- Modular AI architecture that allows independent development and testing
- Reusable enterprise data foundation shared across all AI components
- Controlled AI-to-ERP integration with well-defined tool boundaries
- Explainable ML with SHAP for every prediction
- Governed AI Agents with audit trails and human approval
- Centralized RAG system avoiding fragmented knowledge silos
- Versioned ML features ensuring reproducibility
- MLOps and LLMOps monitoring for production observability
- Security and authorization controls enforced at every layer

### 7.3 Academic contributions (proposal)

*(P §32)*

| Domain | Contribution |
|---|---|
| ERP Engineering | Customization and integration of Odoo with an advanced AI layer |
| Machine Learning | 8 ML models with evaluation, baselines, and SHAP explainability |
| Generative AI | LLM Copilot with grounded tool-calling and RAG architecture |
| Retrieval-Augmented Generation | Unified RAG with evaluated embedding model selection |
| Graph Neural Networks | GNN R&D for supplier risk vs. tabular baselines |
| Neuro-Symbolic AI | Hybrid ML + rule-based anomaly detection with comparative study |
| MLOps / LLMOps | Production-grade monitoring and governance pipeline |
| AI Evaluation | Formal evaluation framework across all AI dimensions |
| Data Engineering | End-to-end data pipeline with canonical model and feature management |

### 7.4 Research and engineering contributions

**Research contribution (P §38):**

- GNN-based Supplier Risk Prediction — graph vs. tabular ML comparison
- Neuro-Symbolic Anomaly Detection — ML + rules vs. each approach alone
- Embedding Model Evaluation — systematic retrieval quality comparison
- Comparative AI Evaluation — multi-metric, multi-component evaluation framework
- Optional LLM Fine-Tuning Experiment — fine-tuned vs. RAG/prompt baseline

**Engineering contribution (P p22 diagram):** ERP → Enterprise Data Foundation → ML / LLM / RAG / Agents → Optimization → Explainability → Monitoring → Controlled Security & Human Approval.

### 7.5 Final success definition

*"The project succeeds if it demonstrates that a conventional ERP can evolve from a primarily transactional platform into an intelligent decision-support environment while maintaining data governance, explainability, security, human control, evaluation, and auditability."* (P §40)

**Not stated in corpus:** no quantified benefit targets (e.g., % reduction in stockouts, forecast accuracy targets, time saved) and no benefit baseline measurements.

---

## 8. Architecture

> **Status:** The architecture is a **[Discussed direction]** / **[Proposal baseline]**, not an implemented or validated design. No deployment architecture is selected (OI-05; OQ-05/OQ-09). No working API proof of concept exists. (MC §6.1; MC §12; S §11.3)

### 8.1 AI architecture and high-level data flow

**Four AI capabilities:** Predictive AI, Generative AI, Enterprise Knowledge, Decision Support (see §1.4).

**High-level data flow (P p4 diagram):**

`Odoo ERP → Enterprise Data Foundation → ML Models / LLM / RAG / Business Rules → Prediction & Reasoning → Explanation - SHAP → Recommendation / Optimization → Human Approval → Controlled ERP Action`

### 8.2 Overall system architecture (proposal §28, p16 diagram)

- **AI-NATIVE ERP** splits into two branches:
  - **Odoo ERP Core**, comprising **Sales / CRM / Inventory**, **Procurement / Finance**, **HR / Warehouse / Logistics**, and **AI / ML**.
  - **Data Foundation:** Ingestion → Bronze → Data Quality → Standardization → Canonical Model → Curated Data → Analytics / Data Warehouse.
- **AI / ML** branch: **8 ML Models → SHAP**; **GNN → R&D**; **Neuro-Symbolic → R&D**; these feed **Smart Alerts** → **GenAI Layer** (**LLM**, **RAG**, **Tools / APIs**) → **Copilot** → **4–5 Agents** → **Recommendations** → **Human Approval** → **Controlled Execution**.
- The Data Foundation connects into the AI / ML branch.

### 8.3 End-to-end intelligence cycle

**Proposal §29 (p17 diagram):**

`ERP Transaction → Enterprise Data Foundation → Data Quality & Standardization → Canonical Enterprise Representation → ML Prediction / LLM Retrieval / Rule Evaluation → Explanation SHAP / RAG Grounding → Recommendation / Optimization → Human Approval → Controlled ERP Action → Audit & Monitoring`

**Complete intelligence cycle (P p23 diagram):**

`Record → Understand → Predict → Explain → Recommend → Approve → Execute → Monitor`

### 8.4 Data architecture and lifecycle

**Data architecture (P §21, p13 diagram):**

`Odoo → Ingestion → Raw / Bronze → Data Quality → Standardization → Canonical Data Model → Curated Enterprise Data → { Data Warehouse / Analytics | Versioned ML Feature Datasets | AI / LLM Consumers }`

**Data management lifecycle (P §22; MC §5.2):**

| Layer | Purpose | Key operations |
|---|---|---|
| Raw / Bronze | Preserve source data with minimal transformation and full traceability | Ingest, store, timestamp, source-tag |
| Data Quality | Validate and assess incoming data before downstream use | Schema validation, null checks, duplicate detection, consistency checks |
| Standardization | Normalize heterogeneous representations into a consistent form | Name normalization, unit conversion, format alignment, category mapping |
| Canonical Data Model | Stable enterprise-wide semantic contract independent of source schemas | Entity resolution, semantic mapping, cross-system alignment |
| Curated Data | Clean, versioned, consumption-ready datasets for AI and analytics | Feature generation, dataset versioning, historical snapshots |
| Data Warehouse | Historical analytics, KPI reporting, business intelligence, trend analysis; conceptually separated from Odoo's transactional database | Odoo answers "What is the current operational state?"; DW answers "How has the business performed over time?" |
| Versioned ML feature datasets | Documented, reproducible feature tables; training/serving parity; lineage | Feature definitions, versions, point-in-time snapshots, reproducibility |

**Feature management (P §23):** feature definitions (documented specifications per model); feature versions; historical snapshots; training/serving parity; reproducibility; model lineage.

**Odoo database vs warehouse (MC §5.4):** Odoo transactional DB = current operational state; Data Warehouse = historical performance; AI layer should consume curated historical data where appropriate rather than coupling every model directly to raw OLTP structures.

**Feature-store boundary (P §23; MC §5.3):** versioned feature datasets / database tables, **not** a large enterprise Feature Store platform.

**Dataset strategy (P §27):**

| Source type | Primary use |
|---|---|
| Public datasets | Benchmarking, model baselines, and domain-specific training data |
| Odoo-generated transactional data | Real operational records from the configured Odoo instance |
| Synthetic ERP data | Simulation of historical scenarios, rare events, and class imbalance |
| Unstructured documents | RAG corpus for company knowledge retrieval |
| Controlled simulations | Edge cases, anomalies, and stress-testing scenarios |

### 8.5 ERP–AI integration

- **Controlled API and tool layer:** *"The AI system communicates with Odoo through a controlled API and tool layer. The LLM does not have direct database access and cannot invent answers about ERP state."* (P §18)
- **Architectural direction (MC §6.1):** `Odoo ERP → controlled APIs / tools → integration and data foundation → AI services → decision support → approved ERP actions`.
- **Discussed backend:** a Python/FastAPI AI backend that can host or orchestrate ML inference services, Copilot and external LLM integration, RAG retrieval, agent orchestration and tools, decision engine and business rules, and API integration with Odoo. *"This is a discussed architecture direction, not proof that a specific deployment topology has been implemented or finalized. A modular backend may be a practical starting point; split into separate services only when there is a clear need."* (MC §6.1)
- **Data paths (MC §6.2):**
  - Structured ERP data: LLM/agent → authorized API or tool → Odoo / approved data service → returned result → grounded response.
  - Unstructured knowledge: user question → RAG retrieval → relevant documents → grounded response.
  - Prediction: curated/versioned features → model inference → prediction + applicable explanation → decision support.
  - Execution: recommendation or prepared action → policy/permission checks → human approval when required → authorized ERP API/tool → audit record.
- **Example — stockout query (P p11 diagram):** User: "Which products are at high risk of stockout?" → Copilot → Authorized ERP Tool → Inventory Data → Stockout ML Model → SHAP Explanation.
- **Example — supplier decision (P p12 diagram):** Supplier ERP Data + Supplier Risk Model + GNN Output + Business Rules → Recommendation → Human Decision.
- **Odoo integration notes (MC §6.3; S):** prior discussions mentioned Odoo 19 and its JSON-2 API; a September 2026 discussion used Odoo 20; the survey uses Odoo 20.0 as documentary baseline. Exact edition/version/hosting/API/auth must be confirmed (OQ-05). Direct access to Odoo's internal PostgreSQL database is **not** assumed as the approved integration path for AI actions; the proposal requires controlled API/tool access. (MC §6.3)

### 8.6 Security and governance architecture

*(P §19; MC §6.4)* **[Proposal baseline]**

| Control | Description |
|---|---|
| RBAC | Role-Based Access Control across ERP and AI layers |
| API Authorization | All AI-to-ERP access mediated through authorized API tools |
| Agent Permissions | Each agent has scoped, limited tool access |
| Data Restrictions | Sensitive data access governed by user role |
| Audit Logs | All significant agent and AI actions produce an immutable audit trail |
| Human Approval | High-impact ERP actions require explicit human confirmation |
| Data Protection | Appropriate handling of sensitive enterprise and personal data |

Human-in-the-Loop is *"a core architectural principle, not an optional enhancement."* (MC §6.4)

### 8.7 MLOps and LLMOps

**MLOps (P §25):** dataset/version tracking; experiment tracking; model versioning (with rollback metadata); automated validation gates; controlled deployment; prediction logging; data-drift monitoring; model-drift/performance monitoring. *"The project intentionally avoids building a large enterprise-scale MLOps platform."*

**Lightweight LLMOps (P §26):** prompt version tracking; LLM response latency monitoring; token usage and cost tracking; retrieval quality metrics; response quality and hallucination pattern monitoring; agent and tool execution logging.

### 8.8 Odoo deployment and integration architecture — survey findings

> Survey documentary evidence (2026-12-08); **0 practical tests executed**. Scores are 0–4 documented-level maturity scores.

**Baseline:** Odoo 20.0 (released September 2026; standard support planned to September 2029); evaluated as Odoo 20.0 Enterprise, Custom plan, per DS. (S §4.1)

**Deployment scenarios (S §4.1.3; S §6A.1):**

| DS | Scenario | Odoo offering | Availability | Key constraints |
|---|---|---|---|---|
| DS-1 | SaaS / Public Cloud | Odoo Online | Available (High) | No custom modules or Apps Store modules; JSON-2/MCP require Custom plan; AUP throttle ~1 call/s, no parallel calls; dedicated DB per customer; backups fixed to Europe/Canada |
| DS-2 | Private / Managed Cloud | Odoo.sh (Shared or Dedicated) | Available (Medium for mapping) | Custom modules, shell/SSH, psql inside shell, region chosen at project creation; MCP availability not explicitly stated; encryption at rest Insufficient Evidence |
| DS-3 | On-premises / Self-hosted | Community (LGPLv3) or Enterprise self-hosted | Available (High) | Customer operates TLS, network, backups, upgrades, DB; full PostgreSQL access; AI app not found in Community (Low confidence) |
| DS-4 | Hybrid | — | Insufficient Evidence | No vendor-defined hybrid model found |

**P0 architectural feasibility gates (documented level; S §5.1.3):** Odoo DS-1, DS-2, DS-3: all six gates **Passed with Constraints** (G-01 supported programmatic integration access; G-02 structured data read; G-03 authn/authz; G-04 controlled business operation execution; G-05 data isolation/permission enforcement; G-06 viable integration/deployment path). DS-4: Insufficient Evidence. **No gate is practically confirmed.**

**Documented Odoo integration mechanisms (S §5.1.4; S §6A.7.1):**

- **JSON-2 API:** `POST /json/2/<model>/<method>`, bearer API key, named JSON args; generic Models API exposing public model methods across installed modules; per-database `/doc`; Custom plan on Odoo subscriptions; present in Community source; custom `@route` controllers on DS-2/DS-3. Legacy XML-RPC/JSON-RPC deprecated (removal planned Odoo 22).
- **MCP server:** `<db_url>/mcp`; OAuth (CIMD-approved clients, optional DCR) or MCP-scoped API key; tools are server actions flagged "Available in MCP" (defaults include Search, Read group, Get Models/Fields; Create/Update Records exist); "Readonly" flag is advisory; documented on DS-1, Insufficient Evidence for DS-2/DS-3.
- **Webhooks:** outbound "Send Webhook Notification" server action from automation rules; inbound `on_webhook` at `/web/hook/<uuid>`; optional call logging; no documented retry, ordering, signing/HMAC or delivery guarantee.
- **Automation rules:** triggers (field change, create/update, timed, UI change, webhook) and actions (update record, update with AI, activity, email/SMS, Execute Code, webhook, multi-action, AI agent); scheduled actions.
- **Approvals:** Studio approval rules on buttons (multi-step, conditional, exclusive); Approvals app; server-side HITL enforcement for externally initiated actions is undocumented; auto-triggered agents bypass approval by design.
- **Data channels:** JSON-2; UI export; backup download; outbound webhooks; direct PostgreSQL on DS-3 (psql in shell on DS-2); **no native CDC/replication feed (DS-1/DS-2 NEoC), no native DW/lake connector, no read replicas**; direct DB reads bypass Odoo permissions (DS-3).
- **Security:** group-based access rights with domains (20.0), field `groups` (explicit API read/write raises an access error; restricted fields removed from `fields_get`), company rules, multi-company; scoped expiring API keys (≤3 months), 2FA, Azure/Google OAuth/LDAP; MCP OAuth; audit via `create_uid`/`write_uid`, chatter tracking, Accounting Audit Trail, Online admin activity logs, Odoo.sh audit logs; **no unified audit log of API reads or all writes**; shared bot key attributes actions to the bot.
- **AI data handling:** Ask AI/agents send prompts, conversation history, record/screen context, RAG excerpts and tool results to OpenAI or Gemini via Odoo IAP; inference residency "global"; providers do not store/train (business/API terms); conversations stored in Odoo up to 30 days; provider auto-selected in v20+; v19 allowed own OpenAI/Gemini keys (required on Odoo.sh/on-prem). Document Digitization sends files to Google Vision (EU-restricted); files/extracted data kept 6 months then anonymized. MCP data goes to the customer-chosen external client.
- **Licensing:** Community LGPLv3; Enterprise per-user subscription; External API, Studio, Agentic AI, multi-company → **Custom plan**; IAP credits for AI and OCR; Odoo.sh hosting separate. (S §5.1.4 OPS-03)
- **Localization:** Egyptian localization `l10n_eg` and ETA e-invoicing `l10n_eg_edi_eta`; Arabic UI/AI support **Insufficient Evidence** (SF-22). (S §5.1.4 OPS-05)

**Survey's deployment/data-protection implications (S §11.3):**

- Real-time APIs feasible on every platform; bulk/incremental extraction depends on add-ons, plans or ecosystem products; customer CDC documented only for SAP and D365.
- SaaS restricts custom code, direct DB access, private networking (Odoo Online: no custom modules/DB access); on-premises widens access but moves every control to the customer; hybrid mostly unavailable or Insufficient Evidence.
- API behaviour for restricted fields is largely undocumented → field-level protection must be validated (T-05, T-11), not assumed.
- Vendor AI processing may leave the region (Odoo global); no-training commitments documented but retention varies; a customer-controlled model path exists everywhere except native NetSuite AI.
- Private connectivity: Odoo Online and Odoo.sh NEoC (no VPN/PrivateLink/IP allow-listing documented).

### 8.9 Cross-ERP architectural observations (limited)

*(S §10; F §13)*

- Conceptual model: **Shared AI Intelligence Layer → Common Integration Interface → ERP-Specific Adapters → ERP Platforms**. The survey says the evidence supports this separation as a **[Proposed]** principle; it does not show that the common interface must be custom-built, because vendor MCP servers could serve as adapters where conditions fit. **Open / Undecided.**
- Shared AI capabilities that can be ERP-independent once data is delivered: prediction, explainability, redaction, dataset preparation.
- ERP-specific components: API adapter, authentication, data model mapping, business rules, workflow execution, permission enforcement.
- **No SAP, Oracle or Dynamics connector implementation is committed**; MCP is an optional approach, not a prerequisite. (S §10)
- Cross-ERP scope and implementation are **not confirmed**. (MC §10.3)

### 8.10 Architecture open questions

- Odoo version, edition, hosting mode, API, authentication (OQ-05); validate a minimal Odoo-to-backend API proof of concept (OQ-06, not verified); final backend/service boundaries (OQ-09); exact Copilot tools and permissions (OQ-10). (MC §13)
- Deployment decision OI-05 open (OQ-05/OQ-09); Odoo.sh-as-DS-2 mapping (AMB-01); record rules in 20.0 (AMB-10); agent Sources permission-awareness (AMB-11); Studio approval rules vs JSON-2 calls (AMB-12); v20 provider keys on Odoo.sh/on-prem (SF-25, A-05); MCP availability outside Odoo Online (SF-24, A-07); Odoo.sh encryption (SF-23, A-10). (S §3.6; S §12.5.1)

### 8.11 Not stated in the corpus

- Final API contracts, data dictionary, database schema, sequence diagrams, component/service deployment diagram, capacity/load estimates, and technology versions beyond the discussed stack.
- Architecture Decision Records (ADRs) and a Project Charter (recommended only; MC §14).

---

## 9. Native Odoo Capabilities

> **Source and status:** S §4.1 (Odoo profile), §5.1 (Odoo assessment), §5.7.2 (native AI inventory), §6.3.2–6.3.4 (DS scenarios), §6A.7.1 (SQ-01 findings), §7 (coverage), §12.3 (sub-findings), §12.5.1 (ambiguities). All evidence is **Documented** (plus a few **Inferred** entries); **0 practical Odoo tests executed**; Odoo 20.0 is the documentary baseline, **not a selected validation environment**. Exact depth of customization and which workflows will be demonstrated must be prioritized during implementation (MC §3.2).
>
> **Module-level native base:** In `modules.md`, Native Odoo capabilities are the base bucket for every module. The extracted corpus documents module-specific native capabilities for Sales, CRM, Inventory, Procurement and Finance; for **HR, Warehouse and Logistics** the extracted corpus does not contain the module-specific native feature base — recorded there as missing source material to be filled, not as a finding that Odoo lacks these features. AI Solutions and Customization Business Features are listed there as additional buckets only where the corpus states them; their absence is not recorded as a gap.

### 9.1 Evaluated baseline

- **Product:** Odoo, a modular ERP suite (Odoo SA). Odoo IAP services (AI, OCR), Odoo.sh and the Odoo Apps Store are listed separately. (S §4.1.1)
- **Version:** Odoo 20.0 (released September 2026; standard support planned to September 2029); 19.0 and 18.0 also supported. (S §4.1.1)
- **Editions:** Community (LGPLv3) vs Enterprise (Enterprise Edition License; valid subscription). External JSON-2 API exists in Community source; on Odoo subscriptions it requires the **Custom** plan. CRM, Sales, Purchase, Inventory, MRP, Invoicing, Discuss, Live Chat, Website are in both editions; Accounting (full), Documents, Spreadsheet, Sign, Studio, Approvals, Knowledge, IoT, Helpdesk are Enterprise-only per the editions grid; the AI app (agents, AI server actions, MCP server) is Enterprise-only (inferred; A-06). (S §4.1.2)
- **Evaluated configuration:** Odoo 20.0 Enterprise, Custom plan, per DS. (S §4.1.5)
- **Product boundaries:** native (ORM/JSON-2, security model, multi-company, automation rules, webhooks, reporting, CRM lead scoring, Accounting audit trail, Enterprise apps incl. AI app); vendor ecosystem (IAP AI routing to OpenAI/Gemini, OCR, Odoo.sh tooling — data leaves the ERP DB boundary); third-party (Apps Store, external LLMs, MCP clients); custom (custom modules, controllers, server-action code — possible on DS-2/DS-3, not DS-1). (S §4.1.4)

### 9.2 Native AI capability inventory (16 features)

*Inventory, not scored (AI-01). "GA" = described in 20.0 release documentation with no preview/beta label; no explicit GA designation was found (Medium confidence on the label).* (S §5.7.2)

| # | Feature | Description | Use cases | Edition / plan | Limitations / confidence |
|---|---|---|---|---|---|
| AI-N01 | Odoo AI ("Ask AI") assistant | Natural-language assistant from the AI icon or Ctrl+K; conversations can open in Discuss. | UC-21 (copilot), UC-10..UC-14 | Enterprise; AI app requires the Custom plan (an install on Standard triggers an upsell) | High (feature) / Medium (edition, inferred from the editions grid and pricing, EVD-ODOO-048) |
| AI-N02 | AI agents (skills, tools, sources, triggers, subagents) | Configurable agents with a system prompt, Skills (instructions + tools), Sources (RAG), triggering from automated/scheduled actions. Auto-triggered agents act without approval. Permission requests and a tool-call limit confirmation exist. Conversations stored ≤30 days. | UC-10..UC-14, UC-15/16, UC-21, UC-22 | Enterprise, Custom plan | High. Permission-awareness of agent Sources (vs. user access) is not documented (A-09). |
| AI-N03 | AI server actions | Server action that lets AI evaluate the situation and select a tool to execute inside automation. Documentation warns that business rules are not enforced by the AI step itself. | UC-22, UC-13 | Enterprise (Studio/automation UI) | High |
| AI-N04 | AI MCP server | `/mcp` endpoint exposing tools marked "Available in MCP" (Search, Read group, Create Records, Update Records, …) to external AI clients via OAuth (CIMD/DCR) or MCP-scoped API key. "Readonly" flag is advisory. | UC-21, UC-24, UC-10..UC-14 (external-AI path) | Enterprise, Custom plan | High (mechanism) |
| AI-N05 | AI fields | Studio/property fields whose values are generated from record context (e.g. descriptions, summaries, structured content). | UC-19 (enrichment), UC-13 | Enterprise (Studio) | High |
| AI-N06 | AI document sort / Document automation | Folder-level AI auto-sort in Documents: classifies, routes, extracts key information and triggers business actions (e.g. create invoice). Human intervention possible. The AI app is not required. | UC-16, UC-19 | Enterprise (Documents) | High |
| AI-N07 | Document digitization (OCR + AI) | Reads vendor bills (optionally customer invoices/credit notes) and creates/fills drafts. Auto-post possible for selected vendors. | UC-13, UC-18 (pre-step) | Enterprise Accounting | High. Files retained 6 months for service improvement. |
| AI-N08 | Bill line prediction & improved duplicate detection (20.0 release notes) | When a bill is encoded, Odoo suggests product, account, tax, analytic distribution and vehicle from bill history and label (best matches). Duplicate detection gives red warnings (highly likely duplicates) and yellow warnings (potential duplicates). | UC-13, UC-18 | Enterprise Accounting | Medium. Algorithm, explainability and accuracy are not documented. Not described as AI/ML. "Best matches" suggests history matching (Inferred). |
| AI-N09 | AI-powered financial insights (20.0 release notes) | Ask the AI assistant for insights into company finances "based solely on the accounting data in your database". | UC-13, UC-22 | Enterprise | Medium. Only release-note level detail. |
| AI-N10 | Predictive lead scoring | Naive Bayes probability of lead success from configurable variables. Drives lead assignment. | UC-12 (overlap); related to but distinct from UC-02 | **Community & Enterprise** | High. No per-prediction factor explanation (AI-04 NEoC). Framework CH-51 overlap check done. |
| AI-N11 | AI live chat agent | AI agent answers website visitors, qualifies, escalates and creates leads. | UC-12 | Enterprise, Custom plan | High (feature) |
| AI-N12 | AI in Helpdesk (support workflows) | Agents grounded in knowledge sources. AI automations categorise/prioritise tickets. AI summary fields. | UC-13, UC-15, UC-22 | Enterprise | High |
| AI-N13 | AI voice transcription & summary | Transcribes meetings/dictation into records and Knowledge articles and summarises. Audio discarded after processing. | UC-15 (knowledge capture) | Enterprise | Medium (provider unknown) |
| AI-N14 | AI in email templates, text writing/improvement, image generation | Generative text in templates and editors. Image generation from prompts. | Marginal (UC-21 adjacent) | Enterprise (by inference) | Medium. Listed on the AI overview only; sub-pages were not reviewed in depth. |
| AI-N15 | Website content generation | Generates website text by industry and language at website creation. | Not relevant to ERP UCs | All (Website app) | High. Marginal. |
| AI-N16 | Replenishment "Suggest" / forecasted quantities (non-ML context) | Suggested purchase quantities from historical average consumption. Forecasted stock report. | UC-01, UC-04, UC-23 | Community & Enterprise | High. Heuristic, **not** ML. Listed to prevent duplication only. |

**Not found (No Evidence of Coverage, not proof of absence; S §5.7.2):** native ML demand forecasting model, churn prediction, supplier-risk scoring, payment-risk prediction, ML anomaly detection, custom-model hosting/deployment inside Odoo, model-registry features.

### 9.3 Odoo capability scorecard — 50 criteria

*Scores are documented-level 0–4 maturity scores from S §5.1.4 (some DS-dependent). Mechanisms and limitations are condensed from the survey table; see the original survey for full evidence IDs and confidence.*

| ID | Criterion | Pri | Odoo status / score | Documented mechanism | Key limitation / unresolved |
|---|---|---|---|---|---|
| ID | Criterion | Pri | Assessment status; Score | Mechanism (documented) | Limitations / unresolved |
| INT-02 | API Coverage Across ERP Modules | P1 | Assessed (Documented); 4 | JSON-2 exposes the Models API generically: "all of its data" and any **public** model method across installed modules (e.g. `res.partner`, `sale.order`). The per-database `/doc` lists models, fields and methods. | Coverage is generic ORM exposure, not curated business endpoints. Private (`_`) methods are not callable. Modules differ by edition (EVD-ODOO-002). |
| INT-03 | Webhooks and Event-Driven Integration | P1 | Assessed (Documented); 2 | **Outbound:** the "Send Webhook Notification" server action POSTs selected field values when an automation-rule trigger fires (create, update, timed conditions, etc.). **Inbound:** an `on_webhook` trigger at `/web/hook/<uuid>`. Webhook calls can optionally be logged. | No documented retry, ordering, signing/HMAC or delivery guarantee. No event-stream/bus subscription API documented for external consumers. The incoming URL secret is the only documented protection. |
| INT-04 | External Connector and Integration Ecosystem | P1 | Assessed (Documented); 3 | Odoo Apps Store marketplace (third-party). Native MCP server for external AI clients. Odoo.sh GitHub/CI integration. Native connectors appear across release notes (e.g. payment providers, Amazon connector in Enterprise). | Third-party modules are unusable on DS-1. Quality and maintenance of Apps Store modules not assessed. |
| INT-05 | API Versioning, Stability, Rate Limits, and Throttling | P1 | Assessed (Documented); 2 | **Versioning:** a published deprecation timeline (RPC `db` service removed in 20, `common`/`object` services planned for removal in 22). Annual majors with 3-year standard support. The API surface equals model internals, so it changes with versions, and custom code must be upgraded. **Rate limits:** no technical quota published. Cloud AUP: about 1 call/s, no parallel calls; Odoo.sh Dedicated can lift this. Online audit-log API limited to once per 5 min. | No rate-limit headers or HTTP 429 semantics documented. The JSON-2 path is not versioned (no `/v1`). DS-3 limits are customer-defined. |
| INT-01 | Programmatic API Availability | P0 | Assessed (Documented); DS-1: 3; DS-2: 3; DS-3: 3 | **JSON-2 API:** `POST /json/2/<model>/<method>`, bearer API key, named JSON args. Each database publishes its own `/doc`. The legacy XML-RPC/JSON-RPC APIs are deprecated, with removal scheduled for Odoo 22. Custom `@route` controllers are possible (DS-2/DS-3). An MCP endpoint `/mcp` exists (AI app). | Not available on One App Free or Standard plans. RPC-style API, not REST resources. Custom endpoints are not possible on DS-1. |
| INT-06 | Standardized Agent Interoperability (MCP or Equivalent) | P2 | Assessed (Documented); 3 | **Native Odoo MCP server** at `<db_url>/mcp`. Authentication by OAuth (CIMD-approved clients, optional DCR) or MCP-scoped API key. Tools are server actions flagged "Available in MCP". Defaults are read tools; Create/Update Records tools exist. Connections are revocable. | Edition and hosting availability are not stated on the MCP page; examples use `*.odoo.com`. "Readonly" is advisory to the client only. Enabling DCR lets any client register. |
| DAT-02 | Data Filtering, Pagination, and Query Capabilities | P1 | Assessed (Documented); 3 | Domain filters (operators such as `=`, `ilike`, logical combinators), field selection, `offset`/`limit`/`order`, `search_count`. Aggregation via read_group (MCP "Read group"). | Offset pagination only, with no cursor/keyset documented. A large offset scan with an AUP throttle (DS-1) limits bulk use. Exact `search_read` parameter list is inferred from the ORM `search` signature. |
| DAT-03 | Data Export and Analytical Access | P1 | Assessed (Documented); DS-1: 2; DS-2: 3; DS-3: 3 | UI export of any field to file. Paginated JSON-2 extraction. DS-1: downloadable ZIP backup (dump + filestore) from the database manager. DS-2: backups plus psql in web shell. DS-3: full customer control of PostgreSQL. | No native data-warehouse/lake connector found (see S §12.4 search log). DS-1 bulk use is constrained by the AUP. |
| DAT-04 | Data Model and Entity Relationship Transparency | P1 | Assessed (Documented); 3 | Per-database `/doc` (models, fields, methods, playground). `fields_get` returns field types and relations. MCP tools Get Models and Get Fields. Developer ORM reference. | Business semantics (which method enforces which rule) need code reading. JSON-2 docs list "Dynamic Documentation" as under construction. |
| DAT-05 | Data Change Tracking and Incremental Synchronization | P1 | Assessed (Documented + Inferred); DS-1: 2; DS-2: 2; DS-3: 2 | Every model records `write_date`/`create_date`, so incremental pulls by domain on `write_date` are possible (Inferred). Outbound webhooks fire on changes. The chatter tracks configured fields. | No native CDC, change feed or deletion log found. Hard deletes are not visible to `write_date` polling (Inferred). DS-3 PostgreSQL logical replication would be customer-built and is not Odoo-documented. |
| DAT-07 | Graph and Relational Data Accessibility | P1 | Assessed (Documented + Inferred); 3 | Relational fields (many2one/one2many/many2many) are readable via JSON-2. Relations are discoverable via `fields_get` / `/doc`. Supplier ↔ product ↔ PO ↔ receipt links can be extracted and assembled into a graph externally. | No native graph export or graph analytics. Graph construction is custom (Inferred). |
| DAT-08 | Transaction History and Audit Trail Access | P1 | Assessed (Documented); 2 | Log-access fields (`create_uid`, `write_uid`, dates). `mail.thread` field tracking in the chatter. Accounting Audit Trail report (old/new values, user, time) with Restrictive mode. Hash-secured posted entries are referenced in search results only and are not used as evidence. | Tracking covers only fields declared as tracked. No generic audit log of all writes or of reads. Programmatic access to the tracking values is not separately documented (Inferred via models). |
| DAT-09 | Business Rules and Validation Accessibility | P1 | Assessed (Documented); 2 | Rules mostly live in Python methods and constraints. They can be **invoked** via public business methods (e.g. `action_confirm` validates before confirming) but not **inspected** declaratively. Declarative artefacts that are readable as records include access rights with domains, automation rules and approval rules (Inferred readable via ORM). | No rule-introspection API documented. External services cannot ask "would this be valid?" without calling the method (no dry-run documented). |
| DAT-10 | Data Delivery Channels and Modes | P1 | Assessed (Documented); DS-1: 2; DS-2: 2; DS-3: 3 | **Real-time API:** JSON-2 (all DS); RPC deprecated. **Bulk/scheduled:** UI export; backup download (DS-1 via database manager, DS-2 Odoo.sh backups); direct PostgreSQL (DS-3; DS-2 psql only inside the Odoo.sh shell). **Events:** outbound webhooks. **Replication/CDC:** No Evidence of Coverage. **DW/lake connectors:** No Evidence of Coverage. **Read replicas:** No Evidence of Coverage (DS-1/DS-2). | Detail per DS in S §6.3. |
| DAT-01 | Structured Enterprise Data Read Access | P0 | Assessed (Documented); DS-1: 3; DS-2: 3; DS-3: 3 | `search_read`, `read`, `search` via JSON-2, validated against the key owner's access rights and field access. MCP Search and Read group tools exist. | Reads run as the API-key user. Field restrictions raise errors on explicit reads instead of silently omitting values (EVD-ODOO-014). Not demonstrated (T-02 Not Executed). |
| DAT-06 | Data Quality and Metadata Support | P2 | Assessed (Documented); 2 | Data Cleaning: deduplication, recycle rules, text formatting rules. Field metadata (types, required, relations) via `fields_get`. | No data-quality scoring, lineage or catalogue documented. |
| AI-01 | Native AI Capability Inventory | P1 | Not Scored – AI-01 Inventory Rule; Not Scored (inventory; see OUT-05) | 16 native/vendor-ecosystem AI features inventoried in S §5.7.2 (AI-N01..AI-N16) | — |
| AI-02 | Native Predictive Analytics and ML | P1 | Assessed (Documented); 2 | **ML:** predictive lead scoring (naive Bayes on won/lost history; probability on the opportunity). **Prediction-like suggestions:** bill line prediction from bill history; duplicate invoice detection (red/yellow); purchase "Suggest" quantities from average historical demand; deterministic forecasted stock report. **LLM generation:** AI fields. | No general-purpose ML (churn, demand-forecast models, supplier/payment risk, recommendations) found (S §8). Algorithms other than lead scoring are not described. |
| AI-03 | External ML Model Integration | P1 | Assessed (Documented + Inferred); 3 | External models can read features via JSON-2 and write predictions back via `write` to (custom/Studio) fields. Webhooks can push events to scoring services. Custom modules (DS-2/DS-3) can call external services. AI server actions are limited to Odoo AI (IAP). | No model registry or "bring your own model" feature. On DS-1, write-back targets need Studio custom fields (Custom plan) and no custom Python modules. |
| AI-06 | External LLM and Generative AI Integration | P1 | Assessed (Documented); 3 | **Native GenAI** (agents, AI fields, email, voice, images, live chat) routed through Odoo IAP to OpenAI or Google Gemini. In v20+ the provider is selected automatically by Odoo; in v19 an admin could configure own ChatGPT/Gemini keys (keys were required on Odoo.sh/on-prem). **External LLMs** can use the Odoo MCP server. | **Arabic support for AI features: Insufficient Evidence.** v20 behaviour of customer-supplied provider keys and on-prem/Odoo.sh is unresolved (20.0 page under construction). No customer-hosted model endpoint documented for native AI. |
| AI-07 | AI Extensibility and Custom Model Deployment | P1 | Assessed (Documented + Inferred); 2 | No native model-hosting or deployment service. Extensibility comes through custom modules/controllers (DS-2/DS-3), server actions with Execute Code, AI tools (server actions with an AI schema), and MCP-exposed tools. | DS-1 forbids custom modules, which limits embedding custom inference. |
| AI-08 | Prediction Write-Back and Explanation Surfacing | P1 | Assessed (Documented + Inferred); 3 | JSON-2 `write`/`create` to records (custom or Studio fields; AI fields). Native lead-scoring probability is shown on the form. Chatter/activities can surface results. Automation rules can react to written values. | No dedicated "prediction/explanation" UI component. Explanation display needs custom fields/views. |
| AI-04 | AI Explainability and Prediction Transparency | P1 | Assessed (Documented); 1 | Lead scoring documents the model type (naive Bayes) and the configurable input variables. It shows the AI probability and allows manual override with revert. No per-prediction contributing factors are documented. Agent "automation chats" show how agents handled triggered tasks (release notes). | Search log in S §12.4. Do not equate this with SHAP. |
| AI-05 | Native Analytics and Reporting | P1 | Assessed (Documented); 3 | Graph and pivot views on reporting menus across apps. Module reports (Purchase Analysis: days to receive; Subscription reports: churned state; Forecasted stock). "AI-powered financial insights" (20.0). | Descriptive analytics. No embedded predictive BI documented. |
| AUT-01 | Native Workflow Automation | P1 | Assessed (Documented); 3 | Automation rules (field change, create/update, timed, UI change, webhook) with actions (update, activity, email/SMS, Execute Code, webhook, multi-action, AI agent). Scheduled actions. AI agent triggers. | Execute Code maintenance is not covered by plans. |
| AUT-02 | External Workflow Triggering | P1 | Assessed (Documented); 3 | Incoming webhooks (`/web/hook/<uuid>`) run predefined actions. JSON-2 calls to public business methods (`action_*`). MCP tools wrap server actions. | Generic external invocation of `ir.actions.server` via JSON-2 is not documented (custom wrapper method or webhook needed). |
| AUT-05 | Approval and Human-in-the-Loop Workflows | P1 | Assessed (Documented); 2 | Studio approval rules (multi-step, conditional, exclusive). Approvals app (requests by type). Agents can ask permission and require confirmation at the tool-call limit (20.0 release notes). MCP clients may ask for approval on non-readonly tools (client-side). | Server-side HITL enforcement for externally initiated actions is undocumented. Automatic agent triggers bypass approval by design (EVD-ODOO-037). |
| AUT-06 | AI Agent and Tool Integration | P1 | Assessed (Documented); 3 | Native agents (skills = instructions + tools; tools = server actions with AI schema; subagents; sources; triggers). AI server actions (manager/worker pattern). MCP server for external agents with tool allow-listing. | Tool safety relies on customer-written tool logic. Edition is Enterprise (inferred). |
| AUT-03 | Custom Business Action Execution | P0 | Assessed (Documented); DS-1: 3; DS-2: 3; DS-3: 3 | Supported business operations are public model methods callable via JSON-2. Odoo recommends wrapping related operations in **one** method (one transaction per call). New atomic methods require a custom module (DS-2/DS-3). On DS-1 the only options are existing methods, Studio server actions and webhooks. | DS-1 cannot add custom Python methods. No cross-call transactions. |
| AUT-04 | Controlled Business Operation Execution | P0 | Assessed (Documented); DS-1: 2; DS-2: 2; DS-3: 2 | **Controls:** ACL (per-user access rights with domains, field groups), method-level validation in standard business methods, approval rules on buttons (Studio), scoped/expiring API keys, MCP tool exposure allow-list and OAuth client approval. **Weaknesses (documented):** ACL is checked only on CRUD, so public methods must self-validate. Auto-triggered agents act **without user approval**. AI server actions **do not enforce business rules**. MCP "Readonly" is only advisory. | Whether Studio approval rules gate API/MCP calls is unknown (T-06 plan). No API-level policy engine or dry-run found. |
| DOC-01 | Programmatic Access to Business Documents | P1 | Assessed (Documented + Inferred); 3 | Files live in `ir_attachment` (Binary fields default to attachment storage). RPC accepts and returns base64. Attachment serving is checked against the user's access. Documents app records (Enterprise). Bulk attachment download (20.0 release notes). | Exact attachment/document model API not documented on the fetched pages (Inferred from ORM generic access). Not demonstrated (T-07 not executed). |
| DOC-02 | Document Metadata and Relationship Access | P1 | Assessed (Documented + Inferred); 2 | Documents app: folders, tags, chatter, per-app file centralization. AI auto-sort can link documents and create records. Record linkage fields for attachments are not documented on the fetched pages. | Relationship fields (`res_model`/`res_id`) are not evidenced. Treat as Inferred until checked. |
| DOC-03 | Document Search and Retrieval Capabilities | P1 | Assessed (Documented); 2 | Documents search bar, tags and filters. AI agent **Sources** (files, links, Documents, Knowledge articles) are indexed for retrieval, with an optional "Restrict answers to Sources" (native RAG). Domain search on document models via JSON-2 (Inferred). | No full-text content search API documented. Whether agent Source retrieval honours the asking user's document permissions is undocumented (only agent *tools* are documented as user-permission-bound, EVD-ODOO-033). |
| SEC-03 | Role-Based Access Control (RBAC) | P1 | Assessed (Documented); 3 | Roles (User, Administrator, Light, portal). Groups with implied groups and app privileges. Odoo.sh project roles (Admin/Tester/Developer) at platform level. | Fine-grained roles for AI service accounts must be built from groups. |
| SEC-05 | User Identity Propagation | P1 | Assessed (Documented); DS-1: 2; DS-2: 2; DS-3: 2 | Each user can hold their own API key, and every JSON-2 request runs with that user's permissions. MCP OAuth grants per-user, expiring access. With a shared bot account, "no user is impersonalized". No documented on-behalf-of / token-exchange mechanism lets a shared AI backend act as an arbitrary end user. | An external AI layer must hold per-user credentials (keys/OAuth) to propagate identity. Supporting evidence for G-05 only. |
| SEC-06 | API Credential and Secret Management | P1 | Assessed (Documented); 3 | Scoped, expiring (≤3 months UI; role-bounded max), show-once, revocable API keys. Programmatic generation/revocation (admin-gated system parameter). Per-integration keys recommended. MCP connections appear as revocable keys. | Server-side key storage method not documented. No native vault for outbound secrets (e.g. third-party credentials stored in settings). On-prem master password/config secrets are customer-managed (EVD-ODOO-028). |
| SEC-07 | Audit Logs and Action Traceability | P1 | Assessed (Documented); 2 | `create_uid`/`write_uid` on records. Chatter field tracking. Accounting audit trail. Odoo Online admin activity logs (+ JSON-2 retrieval). Odoo.sh audit logs (admins) and webshell/editor logs. Webhook call logging. Agent conversations stored up to 30 days. | No unified audit log of API reads or of all writes. With a shared bot key, actions are attributed to the bot, not the human (EVD-ODOO-007). |
| SEC-08 | Multi-Company and Multi-Tenant Support | P1 | Assessed (Documented); 3 | Multi-company in one database (company selector, shared vs company-restricted records, company-dependent fields, inter-company flows, company security rules). Multi-tenancy at hosting level means a separate database per customer (DS-1). | ERP multi-company ≠ AI-backend multi-tenant isolation (Framework §4). Cross-company isolation not demonstrated. |
| SEC-09 | Encryption in Transit and at Rest | P1 | Assessed (Documented); DS-1: 3; DS-2: Unknown; DS-3: 2 | DS-1: HTTPS/TLS and AES-256 at rest (production and backups), vendor-managed. DS-2: not explicitly documented for Odoo.sh. DS-3: customer must deploy HTTPS (reverse proxy) and optional PostgreSQL SSL; at-rest encryption is customer-provided. **Customer-managed keys/BYOK: No Evidence of Coverage.** | See S §6.3 and S §6A.3. |
| SEC-10 | Sensitive Data Protection and Field-Level Controls | P1 | Assessed (Documented); DS-1: 2; DS-2: 2; DS-3: 2 | Field `groups`: restricted fields are removed from views and `fields_get`, and an **explicit API read/write raises an access error** (not masked or omitted). UI password widget (display masking only). Payment tokenization is delegated to providers. **General masking/tokenization of ERP fields: No Evidence of Coverage.** | Error-vs-omit behaviour for `search_read` with restricted fields in the `fields` list is not demonstrated (T-11 Not Executed). |
| SEC-11 | Sensitive Data Handling with External and Vendor AI Services | P1 | Assessed (Documented); DS-1: 2; DS-2: 2; DS-3: 2 | **Odoo AI (Ask AI/agents):** prompts, history, record context, RAG excerpts and tool results go to OpenAI or Gemini. Inference residency "global". Provider data is not stored and not used for training (business/API terms). IAP keeps temporary data only during the session. Provider auto-selected in v20+. Conversations are stored in Odoo for 30 days. **Document Digitization:** files go to Google Vision (EU restriction). Files and extracted data are kept 6 months "for continual improvement" and then anonymized. **MCP:** data goes to the customer-chosen external client. | No customer-controlled endpoint or private model for native AI in v20. No regional inference choice. Details in S §6A.7.1. |
| SEC-01 | Authentication Mechanisms | P0 | Assessed (Documented); DS-1: 3; DS-2: 3; DS-3: 3 | API: bearer **API keys** (160-bit, at most 3 months via UI, scoped, revocable, programmatic rotation). Interactive: password + TOTP 2FA, Azure/Google OAuth sign-in, LDAP. MCP: OAuth (internal users) or MCP-scoped key. | No OAuth client-credentials or service-principal flow for JSON-2. Invalid keys return 401 per the doc example (EVD-ODOO-005). |
| SEC-02 | Authorization Mechanisms | P0 | Assessed (Documented); DS-1: 3; DS-2: 3; DS-3: 3 | Group-based access rights (`ir.access`, CRUD + domain). In 20.0, record rules are merged into access-right domains. Global rules intersect and group rules unify. Field `groups`. All JSON-2 operations are checked against the key owner's rights. | Documentation inconsistency about record rules in 20.0. Superuser mode bypasses checks. `sudo()` in module code can bypass. |
| SEC-04 | Data Isolation and Permission Enforcement | P0 | Assessed (Documented); DS-1: 3; DS-2: 3; DS-3: 3 | Record-level domains on access rights. Company rules via `company_ids`. `allowed_company_ids` context validated with AccessError. Field-level groups. DS-1: a dedicated database per customer. Attachment access is checked by Odoo before serving. | **Not demonstrated** (T-05 Not Executed). Correctness depends on each module defining rules. `sudo` risks. |
| OPS-02 | Cloud, On-Premises, Hybrid Deployment, and Data Residency | P1 | Assessed (Documented); DS-1: 3; DS-2: 3; DS-3: 3 | DS-1/DS-2 regions: Americas (USA, Canada), Europe (FR, BE), Asia & Pacific (Singapore, Taiwan), Middle East & Southern Asia (India, Saudi Arabia), Oceania (Australia). Backup locations are fixed (Europe, plus Canada for some) and cannot be chosen. Odoo.sh region is chosen at project creation. DS-3: location under customer control. DS-4: Insufficient Evidence. | No Egypt region. Cross-border backup copies exist for non-EU regions (Europe/Canada). AI inference residency "global" (EVD-ODOO-033). |
| OPS-03 | Licensing, API Costs, and Subscription Dependencies | P1 | Assessed (Documented); 3 | Community: LGPL, free. Enterprise: per-user subscription. **External API, Studio, Agentic AI, multi-company → Custom plan.** IAP credits for AI and OCR. Odoo.sh hosting billed separately from the licence. No per-call API fee found. | Prices are geo-dependent and commercial. Contract terms beyond the reviewed sections not analysed. |
| OPS-04 | Developer Ecosystem and Customization Support | P1 | Assessed (Documented); 3 | Open-source Community code. Extensive developer reference (ORM, security, controllers, tutorials). Odoo.sh CI/staging/editor. Apps Store. Annual upgrades require custom-module porting. | Size and quality of the partner/community ecosystem not measured. |
| OPS-01 | Viable Integration and Deployment Path | P0 | Assessed (Documented); DS-1: 3; DS-2: 3; DS-3: 3 | HTTPS JSON-2 (+ MCP) to an external AI backend in all three available DS. DS-2/DS-3 add custom modules and endpoints. DS-3 adds full network/database control. | DS-1: no custom code, AUP throttle. JSON-2 needs the Custom plan. |
| OPS-05 | Localization and Regional Business Support | P2 | Assessed (Documented); 3 (Egypt e-invoicing) | Egyptian localization `l10n_eg` and ETA e-invoicing `l10n_eg_edi_eta` (since 15.0). Release notes mention an Arabic description for the ETA activity type. | **Arabic UI language and Arabic in AI features: Insufficient Evidence** (the fetched language page did not list languages). EGP handling not separately evidenced. |
| OPS-06 | Network Connectivity and Private Integration Options | P2 | Assessed (Documented); DS-1: Unknown; DS-2: Unknown; DS-3: 3 | DS-1: public HTTPS endpoints only. **VPN / Private Link / IP allow-listing: No Evidence of Coverage.** DS-2: production IP can change, with an `/ip-change` hook for updating allow-lists. Dedicated hosting exists, but no VPN/private-link offer was found. DS-3: customer controls the network; the deploy guide recommends VPN/trusted-IP firewalls and outbound default-deny. | OI-02 (deferral) still open, so assessed. |

### 9.4 Odoo coverage of capability areas and candidate use cases

**Capability areas (S §7.1):** CA-01 PC; CA-02 NEoC; CA-03 PC; CA-04 PC; CA-05 NEoC; CA-06 PC; CA-07 PC; CA-08 PC.

**Candidate use cases (S §7.2):** of 25 UCs, **16 Partially Covered** (UC-01, UC-04, UC-10, UC-11, UC-12, UC-13, UC-14, UC-15, UC-16, UC-18, UC-19, UC-21, UC-22, UC-23, UC-24, UC-25) and **9 No Evidence of Coverage** (UC-02, UC-03, UC-05, UC-06, UC-07, UC-08, UC-09, UC-17, UC-20). **No Fully Covered UCs and no Confirmed Gap at CA/UC level for Odoo.**

### 9.5 Odoo gaps, limitations and ambiguities

**Scoped sub-findings for Odoo (S §12.3):**

| SF | Status | Area | Finding |
|---|---|---|---|
| SF-08 | No Evidence of Coverage | DAT-05, DAT-10 | No customer-consumable CDC/replication feed (DS-1/DS-2) |
| SF-09 | No Evidence of Coverage | DAT-03, DAT-10 | No native data-warehouse/lake connector |
| SF-10 | No Evidence of Coverage | DAT-10 | No customer read replicas (DS-1/DS-2) |
| SF-11 | No Evidence of Coverage | SEC-09 | No customer-managed keys / BYOK |
| SF-12 | No Evidence of Coverage | SEC-10; UC-24, UC-25 | No general field masking/tokenization/redaction (only payment tokenization, UI password masking) |
| SF-13 | No Evidence of Coverage | OPS-06 (DS-1, DS-2) | No VPN/PrivateLink/IP allow-listing for Odoo Online / Odoo.sh |
| SF-14 | No Evidence of Coverage | AI-04; CA-02; UC-08, UC-09 | No per-prediction explainability |
| SF-15 | No Evidence of Coverage | AI-02; UC-02, 03, 05, 06, 07 | Only naive-Bayes lead scoring is ML; forecasting/churn/risk/recommendation/anomaly/optimization ML not found |
| SF-16 | No Evidence of Coverage | DAT-07; CA-05; UC-17 | No graph/relational risk analytics |
| SF-17 | No Evidence of Coverage | UC-20 | No dataset versioning |
| SF-22 | Insufficient Evidence | OPS-05, AI-06 | Arabic UI / AI language support not determinable |
| SF-23 | Insufficient Evidence | SEC-09 (DS-2) | Odoo.sh encryption at rest / in transit not stated |
| SF-24 | Insufficient Evidence | INT-06, DAT-10 (DS-2, DS-3) | MCP server availability on Odoo.sh / on-premise not stated |
| SF-25 | Insufficient Evidence | AI-06, SEC-11 (DS-2, DS-3) | v20 behaviour of customer-supplied provider keys (20.0 page under construction) |
| SF-26 | Insufficient Evidence | SEC-11 | AI voice transcription provider and region not stated |
| SF-27 | Insufficient Evidence | DAT-03 | Third-party (Apps Store) DW connectors not searched exhaustively |

**Odoo ambiguities (S §12.5.1):**

| ID | Ambiguity | Suggested resolution |
|---|---|---|
| A-01 | Version baseline: Odoo 20.0 documentary baseline; 19.0 still supported; framework does not fix validation version | Fix validation version in pre-validation; re-check 19.0 docs if chosen |
| A-02 | Odoo.sh → DS-2 mapping (vendor-operated PaaS; only Dedicated clearly fits "private/dedicated"); Medium confidence | Confirm mapping (could be DS-1 variant + DS-2 Dedicated) |
| A-03 | Record rules in 20.0: release notes say merged into access-right domains (`ir.access`); JSON-2 page still mentions record rules | Verify in test DB (`ir.access` vs `ir.rule`) |
| A-04 | Licences page labelled "Odoo 19" inside 20.0 docs | Low impact; re-check when updated |
| A-05 | AI API keys page (20.0) under construction; 19.0 required own OpenAI/Gemini keys on Odoo.sh/on-prem; 20.0 IAP says provider auto-selected | Re-check page or ask Odoo; observe in test DB |
| A-06 | AI app edition: editions grid lists "AI" under Finance/Invoicing, does not clearly cover whole AI app; no `ai` addon found in Community repo (Low) | Confirm on Community install or with Odoo |
| A-07 | MCP server availability outside Odoo Online not stated | Verify on Odoo.sh / on-prem during validation |
| A-08 | Studio approval rules vs API calls: not documented whether approval rules on buttons are enforced when method called via JSON-2 | T-06 step 4 |
| A-09 | Permission-awareness of agent Sources (RAG): IAP policy says tool access follows user permissions; for Sources only admin configuration described | Read docs or test with restricted user |
| A-10 | DS-2 encryption: security page claims refer to "Odoo Cloud" without naming Odoo.sh | Ask Odoo or find Odoo.sh security statement |
| A-11 | Pricing geo-dependence: USD prices served; Egyptian pricing/currency not checked | Check from Egypt locale or with Odoo partner |

**Open questions for the project team (S §12.5.1 §10.2):**

1. Which DS (or combination) will be validated practically? (deployment decision; OQ-05/OQ-09)
2. Will native Odoo AI (IAP → OpenAI/Gemini, global inference) be acceptable for ERP data, or only externally controlled models via JSON-2/MCP? (governance decision linked to SEC-11/UC-25)
3. OPS-06 deferral (OI-02) is still open.
4. Framework open items OI-04/OI-05 remain open and were not resolved.

**Odoo research limitations (S §12.5.1 §10.3):** no practical tests executed; documentation only; some sources 404 at check time; Arabic not evidenced; edition attribution partly inferred; evaluation date 2026-12-08 (Odoo SaaS changes quickly).

### 9.6 Gate and practical-validation status

- Odoo gates G-01..G-06: **Passed with Constraints** on DS-1, DS-2, DS-3 at documented level; DS-4 Insufficient Evidence. (S §5.1.3; S §1)
- **Practical status: Not Demonstrated for every gate.** *"No Odoo environment was provisioned and no request was sent to any Odoo instance. Every test below is Not Executed."* (S §9)
- Gate re-assessment rule: practical gate status = **Passed** only if every mapped test passes; failed/blocked tests → Failed or Not Demonstrated with reason. (S §9.5)

---

## 10. Functional Requirements

> **Important:** The corpus contains **no numbered functional-requirements specification**. The statements below are extracted from proposal/Master Context requirements-like statements, capability descriptions, use cases and scope. **IDs FR-01… are assigned by this extraction for traceability only**; wording is condensed from sources, not new requirements. Where the source is a proposal baseline, it is **not** an approved final requirement.

| ID | Functional requirement (as stated in source) | Source | Status / notes |
|---|---|---|---|
| FR-01 | Odoo shall serve as the transactional ERP core and system of record; the team customizes and integrates Odoo with the AI and data layers. | P §16; MC §2.2 | Proposal baseline; Odoo as initial target is "Proposed" in S §11.2 |
| FR-02 | Provide ERP functional scope across Sales, CRM, Inventory, Procurement, Finance, HR, Warehouse, Logistics as defined in §3.1. | P §17 | Proposal baseline; depth to be prioritized |
| FR-03 | AI system communicates with Odoo through a controlled API and tool layer; the LLM has no direct database access and cannot invent answers about ERP state. | P §18; MC §6.2 | Proposal baseline |
| FR-04 | Sales Demand Forecasting: predict future product demand (time series / regression). | P §5 | Proposal baseline; model definition open (OQ-02) |
| FR-05 | Customer Churn Prediction: output churn probability (classification). | P §5 | Proposal baseline |
| FR-06 | Customer Value / Sales Prediction: output expected customer value or sales (regression). | P §5 | Proposal baseline; may differ from Revenue Forecasting (OQ-03) |
| FR-07 | Inventory Stockout Risk: output stockout probability (classification). | P §5 | Proposal baseline |
| FR-08 | Supplier Risk Prediction: output supplier risk score / category (classification). | P §5 | Proposal baseline |
| FR-09 | Payment / Financial Risk Prediction: output payment-risk probability (classification). | P §5 | Proposal baseline; label definition open (OQ-04) |
| FR-10 | Transaction Anomaly Detection: output anomaly score (unsupervised / semi-supervised). | P §5 | Proposal baseline |
| FR-11 | Product / Customer Recommendation: output ranked recommendations. | P §5 | Proposal baseline |
| FR-12 | SHAP-based explainability for all eight models where technically appropriate: global feature importance, local explanations, feature contribution charts, business-facing narratives, evidence for alerts/recommendations. SHAP explains ML predictions only, not LLM reasoning. | P §7; MC §4.3 | Proposal baseline |
| FR-13 | Smart Alerts combine ML predictions + business rules for the seven alert types in §4.5; alerts are actionable, traceable, tied to a responsible business workflow; pipeline: Detection → Severity Classification → Explanation Generation → Evidence Assembly → Recommended Action → Notification → Audit Trail. | P §8; MC §4.4 | Proposal baseline |
| FR-14 | GNN R&D for supplier risk over entities Suppliers, Products, Purchase Orders, Transactions, Warehouses; compare against non-graph baselines; conclusions evidence-based. | P §9.1 | Proposal baseline / R&D; no novelty claim |
| FR-15 | Neuro-Symbolic R&D for anomaly detection combining ML detection, symbolic business rules and fusion; compare ML-only vs rule-only vs combined on detection quality, false-positive rate, robustness, explainability, business-rule compliance. | P §9.2 | Proposal baseline / R&D |
| FR-16 | Optimization-based decision support for Inventory Replenishment, Order Allocation, Logistics Planning, Resource Allocation; cycle: ML Prediction → Optimization / Recommendation → Human Approval → ERP Execution. | P §10 | Proposal baseline |
| FR-17 | LLM ERP Copilot: natural-language interface supporting the eight capabilities in §4.7; grounded via authorized APIs/tools for structured data and RAG for unstructured knowledge; LLM is not a source of truth. | P §11; MC §4.8 | Proposal baseline |
| FR-18 | Unified RAG: one system serving all unstructured knowledge retrieval; corpus as in §4.8; PostgreSQL + pgvector; evaluated embedding-model selection. | P §12; MC §4.9 | Proposal baseline |
| FR-19 | 4–5 controlled AI agents (Procurement, Inventory, Sales/CRM, Finance/Operations, Logistics) with defined responsibilities, authorized tools only, business rules/guardrails, permission boundaries, audit logging, human approval for sensitive operations. | P §13; MC §4.10 | Proposal baseline; count 4–5; survey recommends narrowing agents toward governance (S §11.2) |
| FR-20 | Fine-tuning is optional (not core): only as an R&D experiment if data/time available, compared against RAG/prompt baseline. | P §14; MC §4.11 | Proposal baseline |
| FR-21 | Data ingestion pipeline and Raw/Bronze layer: ingest, store, timestamp, source-tag with minimal transformation and full traceability. | P §22; MC §5.2 | Proposal baseline |
| FR-22 | Data Quality pipeline: schema validation, null checks, duplicate detection, consistency checks. | P §22 | Proposal baseline |
| FR-23 | Standardization layer: name normalization, unit conversion, format alignment, category mapping. | P §22 | Proposal baseline |
| FR-24 | Canonical Data Model: entity resolution, semantic mapping, cross-system alignment; stable enterprise-wide semantic contract independent of source schemas. | P §22 | Proposal baseline |
| FR-25 | Curated data: clean, versioned, consumption-ready datasets; feature generation, dataset versioning, historical snapshots. | P §22 | Proposal baseline |
| FR-26 | Data Warehouse: historical analytics, KPI reporting, business intelligence, trend analysis; conceptually separated from Odoo's transactional database. | P §24 | Proposal baseline |
| FR-27 | Versioned ML feature datasets / tables (not an enterprise Feature Store): documented feature definitions per model; versions; point-in-time snapshots; training/serving parity; reproducibility; model lineage. | P §23; MC §5.3 | Proposal baseline |
| FR-28 | Hybrid dataset strategy: public datasets, Odoo-generated transactional data, synthetic ERP data, unstructured documents, controlled simulations. | P §27 | Proposal baseline |
| FR-29 | Security controls: RBAC across ERP and AI layers; API authorization; scoped agent permissions; data restrictions based on user role. | P §19; MC §6.4 | Proposal baseline |
| FR-30 | Audit logs: all significant agent and AI actions produce an immutable audit trail. | P §19 | Proposal baseline; Odoo native audit has limits (§9) |
| FR-31 | Human approval: high-impact/sensitive ERP actions require explicit human confirmation; Copilot/agents prepare and submit actions for approval. | P §11, §13, §19; MC §6.4 | Proposal baseline; core principle |
| FR-32 | Data protection: appropriate handling of sensitive enterprise and personal data. | P §19 | Proposal baseline |
| FR-33 | Essential MLOps: dataset/version tracking, experiment tracking, model versioning/rollback metadata, automated validation gates, controlled deployment, prediction logging, data-drift monitoring, model-drift monitoring. | P §25 | Proposal baseline |
| FR-34 | Lightweight LLMOps: prompt version tracking, latency, token usage/cost, retrieval quality, response quality/hallucination patterns, agent/tool execution logs. | P §26 | Proposal baseline |
| FR-35 | Continuous AI evaluation across all components using the metrics in §12.1; for each use case define prediction target, unit of analysis, decision point, label window, data split, baseline, metric, and business owner before claiming success. | P §15; MC §7 | Proposal baseline |
| FR-36 | Prediction/explanation surfacing: write predictions/explanations back to ERP records and surface them to users (Odoo needs custom/Studio fields and custom fields/views; no dedicated UI component). | S §5.1.4 AI-08; S §8 OPP-01 | Survey documented capability/gap; proposed opportunity |
| FR-37 | Secure AI mediation (survey opportunity): preserve user permissions, retrieve only authorized data, minimize data sent to LLM, redact sensitive fields, log tool calls and AI-initiated actions, support customer-selected LLM providers, require human approval for sensitive operations. | S §8 OPP-03 | **Survey: Proposed**; not in proposal baseline |
| FR-38 | Governed/secure data delivery for AI and sensitive data handling for LLM/agent calls (UC-24, UC-25): authorized access, supported extraction channels, field-level controls, encryption, deployment-specific connectivity, sensitive-field permissions, API controls, AI data-handling policies, secure network. | S §3.4 UC-24/25; S §7.2 | Survey candidate use cases; Odoo PC |
| FR-39 | Odoo practical validation: execute T-01…T-06, T-10…T-12 per §6.3 and re-assess gates on demonstrated evidence. | S §9; S §11.4 | Planned; **0 executed** |

**Not stated in corpus:** no formal use-case specifications with actors/preconditions/postconditions; no validation rules; no error-handling requirements; no per-module functional requirements beyond the scope lines and the AI/use-case mapping in `modules.md`.

---

## 11. Non-Functional Requirements

> Same caveat as §10: the corpus has **no consolidated NFR specification with measurable targets**. The items below are NFR-like statements extracted from the proposal, Master Context and survey. IDs NFR-01… are assigned by this extraction for traceability only.

| ID | Category | Requirement / constraint (as stated in source) | Source | Status / evidence note |
|---|---|---|---|---|
| NFR-01 | Security | RBAC across ERP and AI layers; API authorization; scoped agent permissions; data restrictions based on user role; protection of sensitive enterprise and personal data. | P §19; MC §6.4 | Proposal baseline; Odoo documented RBAC/field groups; no practical test |
| NFR-02 | Human oversight | Human-in-the-Loop is a core architectural principle; sensitive/high-impact operations require explicit human approval before execution; AI does not replace human responsibility. | P p2, §19; MC §2.3, §6.4 | Proposal baseline; Odoo auto-triggered agents bypass approval by design; server-side HITL for external actions undocumented (S AUT-05) |
| NFR-03 | Auditability | All significant agent and AI actions produce an immutable audit trail. | P §19 | Proposal baseline; Odoo has audit fields/chatter/Accounting audit trail but no unified audit log of reads/all writes; shared bot key attributes actions to bot (S SEC-07) |
| NFR-04 | Explainability | SHAP-based global/local explanations, feature contribution charts, business-facing narratives for all 8 models where technically appropriate; SHAP is not an explanation of LLM reasoning. | P §7; MC §4.3 | Proposal baseline; Odoo AI-04 scored 1 / NEoC (SF-14) |
| NFR-05 | Grounding / truthfulness | LLM is not a source of truth: structured ERP facts must come from authorized APIs/tools; unstructured knowledge must come from RAG-retrieved documents; the LLM must not fabricate ERP state or rely on unsupported assumptions. | P §11; MC §4.8 | Proposal baseline; evaluation metrics include groundedness/hallucination rate |
| NFR-06 | Privacy & data protection | Appropriate protection of sensitive enterprise and personal data; data restrictions by role. Survey adds: data minimization, sensitive-field redaction, permission-aware retrieval, controlled LLM endpoints, audit logging. | P §19; MC §6.4; F §8.3 | Proposal baseline; Odoo gaps: no general masking (SF-12), no BYOK (SF-11), global AI inference, restricted-field behaviour partly undocumented |
| NFR-07 | Evaluation quality | Continuous evaluation; classification metrics (precision, recall, F1, ROC-AUC, PR-AUC, calibration); regression/forecasting (MAE, RMSE, MAPE, time-aware validation); ranking; GNN vs baselines; neuro-symbolic 3-way comparison; RAG retrieval relevance, context precision/recall, answer correctness, faithfulness, latency; Copilot groundedness, hallucination rate, task success, latency, cost, safety; agents task completion, tool-selection accuracy, execution correctness, approval compliance. | P §15; MC §7 | Proposal baseline; **no acceptance thresholds stated** (OQ-14) |
| NFR-08 | Observability / MLOps | Dataset/version tracking; experiment tracking; model versioning and rollback metadata; automated validation gates; controlled deployment; prediction logging; data-drift monitoring; model-drift/performance monitoring. | P §25; MC §7.1 | Proposal baseline; "essential, not enterprise-scale" |
| NFR-09 | Observability / LLMOps | Prompt version tracking; response latency; token usage and cost; retrieval quality; response quality and hallucination patterns; agent/tool execution logs. | P §26; MC §7.2 | Proposal baseline; lightweight |
| NFR-10 | Data quality & reproducibility | Data Quality checks; standardization; canonical semantic model; versioned curated datasets; feature versions, point-in-time snapshots, training/serving parity, reproducibility, model lineage. | P §22–§23; MC §5 | Proposal baseline; Odoo has no native dataset versioning (SF-17); no data-quality scoring/lineage/catalogue documented (S DAT-06) |
| NFR-11 | Performance | Latency is tracked for RAG/Copilot (evaluation); no numeric latency target stated. | P §15; MC §7 | **No measurable target in corpus** |
| NFR-12 | Cost | Token usage and cost tracking (LLMOps); estimated project budget $80–$550. | P §26, §37 | No per-user/per-call cost target stated |
| NFR-13 | Scalability | Enterprise-scale cloud infrastructure, complex enterprise Feature Store, and full enterprise-scale MLOps are out of scope; student-scale deployment sufficient for demonstration; target is a research and engineering prototype with production-oriented architectural principles. | P §39 | Proposal baseline |
| NFR-14 | Modularity / maintainability | Modular AI architecture allowing independent development and testing; reusable enterprise data foundation; controlled AI-to-ERP integration; centralized RAG; versioned features; MLOps/LLMOps monitoring; security controls at every layer. | P §31 | Proposal baseline |
| NFR-15 | Extensibility / portability | Shared AI intelligence layer + ERP-specific adapters concept; cross-ERP integration investigated but not committed; common interface open/undecided. | S §10; F §13 | **Survey: Proposed**; open |
| NFR-16 | Deployment constraints | Odoo 20.0 documented baseline; DS-1/DS-2/DS-3 available, DS-4 Insufficient Evidence; JSON-2/MCP on Odoo Online require Custom plan; AUP ~1 call/s, no parallel calls; DS-1 no custom modules; MCP availability on DS-2/DS-3 unstated; no native CDC/DW connector/read replicas; direct DB only DS-3. | S §4.1; S §5.1.4; S §6A.7.1 | Survey documented; deployment decision open (OI-05) |
| NFR-17 | Platform security constraints | Odoo DS-1: HTTPS/TLS + AES-256 at rest (vendor-managed), no BYOK; DS-2 encryption Insufficient Evidence; DS-3 customer-provided; no general masking/tokenization; restricted field explicit read raises access error; shared bot account has no impersonation/on-behalf-of mechanism. | S §5.1.4 SEC-09/10/11; S §6A.7.1 | Survey documented; validate T-05/T-11 |
| NFR-18 | AI data handling & residency | Odoo AI via IAP sends prompts/context/RAG/tool results to OpenAI or Gemini; inference residency "global"; providers not storing/training; IAP temporary; conversations stored 30 days; OCR files retained 6 months (Google Vision EU); no customer-controlled endpoint in v20; no inference-region choice; MCP path leaves provider choice to customer. | S §5.1.4 SEC-11; S §6A.7.1 | Survey documented; governance decision open (S §12.5.1 Q2) |
| NFR-19 | Localization / language | Egyptian localization and ETA e-invoicing documented; Arabic UI language and Arabic in AI features **Insufficient Evidence**. | S §5.1.4 OPS-05; SF-22 | Survey documented; **no Arabic requirement stated by project, but unresolved** |
| NFR-20 | Reliability of integration | Webhooks: no documented retry, ordering, signing/HMAC or delivery guarantee; JSON-2: no technical rate-limit headers/HTTP 429 semantics documented; Odoo.sh production IP can change; no VPN/PrivateLink/IP allow-listing on DS-1/DS-2. | S §5.1.4 INT-03/INT-05; S §6A.7.1 | Survey documented |
| NFR-21 | Team, timeline, budget constraints | 9-member team; approximately 8 months (conflict with MC "6 months"); budget $80–$550; 6 workstreams in proposal. | P p1, §36–§37; MC §9 | Constraints; duration conflict flagged in §16.3 |
| NFR-22 | Academic compliance | Report guide: five-chapter Project I report, abstract 150–250 words + 3–5 keywords, title page, TOC, lists, consistent citation style, distinguish completed vs planned work. Discussion instructions: attendance, printed copies, electronic submission, evaluation forms. Evaluation rubric 8 criteria / 100 marks. | RG; DI; EF | College requirements |
| NFR-23 | Research integrity | Do not turn proposed technology/architecture/feature into confirmed implementation; do not claim implementation without evidence; do not claim vendor gap without evidence; no novelty claim for GNN/Neuro-Symbolic. | MC §1.1; S §8 | Project rule |

**Not stated in corpus:** measurable availability/SLA targets for the project system, throughput, response-time targets, load expectations, backup/recovery targets for the AI layer, accessibility requirements, browser/device support, maintainability metrics, and formal security certification requirements.

---

## 12. Acceptance Criteria

> The corpus contains **success criteria by domain, a final success definition, evaluation metrics, survey gates, and a college rubric** — but **no per-feature acceptance criteria** (no Given/When/Then, no numeric thresholds). (OQ-14 remains open.)

### 12.1 Success criteria by domain (proposal §34)

| Domain | Success criterion |
|---|---|
| ERP | Core workflows operational across all defined modules; AI components access ERP through authorized interfaces only |
| ML | All 8 models implemented, evaluated against baselines, with SHAP explanations where applicable |
| R&D | GNN compared against non-graph baselines; Neuro-Symbolic compared against ML-only and rule-only; conclusions evidence-based |
| GenAI | RAG retrieves relevant company information; LLM responses grounded in retrieved documents or authorized tools |
| Agents | 4–5 agents complete defined tasks; authorized tools only; sensitive actions require human approval; all actions auditable |
| Data | ERP data passes quality and standardization stages; Canonical Model implemented; features versioned; DW supports analytics |
| System | All components operate as one integrated platform; security enforced; end-to-end business scenarios demonstrable |

**[Proposal baseline]** — these are proposal success criteria, not verified results.

### 12.2 Final success definition

*"The project succeeds if it demonstrates that a conventional ERP can evolve from a primarily transactional platform into an intelligent decision-support environment while maintaining data governance, explainability, security, human control, evaluation, and auditability."* (P §40)

### 12.3 Evaluation metrics as acceptance measures

The proposal's evaluation framework (P §15; MC §7) defines the metrics per component — see the table in §14.2. For each use case, define **prediction target, unit of analysis, decision point, label window, data split, baseline, metric, and business owner** before claiming model success (MC §7). **No acceptance thresholds are stated in the corpus.**

### 12.4 Survey architectural gates and practical-validation rule

| Gate | Requirement | Odoo documented status (DS-1/DS-2/DS-3) |
|---|---|---|
| G-01 | Supported Programmatic Integration Access | Passed with Constraints |
| G-02 | Structured Business Data Read Access | Passed with Constraints |
| G-03 | Authentication and Authorization Enforcement | Passed with Constraints |
| G-04 | Controlled Business Operation Execution | Passed with Constraints |
| G-05 | Data Isolation and Permission Enforcement | Passed with Constraints |
| G-06 | Viable Integration and Deployment Path | Passed with Constraints |

*(S §3.3; S §5.1.3)* **Practical status: Not Demonstrated; 0 of 6 mandatory tests executed.** Gate re-assessment rule: practical gate status = **Passed** only if every mapped test passes; failed or blocked tests → Failed or Not Demonstrated with reason recorded. (S §9.5)

### 12.5 College evaluation rubric

The college evaluation form (EF; see §6.4) scores 8 criteria out of 100: applicability to industrial/other applications (15); clarity of method and scientific basis (15); clarity of results, link to objectives, presentation and discussion (15); consistency of results with objectives (15); recommendations and future ideas (10); accuracy and recency of sources (10); technical output/formatting (10); scientific defence and logic of answers (10).

### 12.6 Not stated in corpus

- No per-feature acceptance criteria or definition of done for individual modules/models/agents.
- No numeric thresholds for model metrics, RAG quality, Copilot groundedness, latency, cost, or agent task completion (OQ-14).
- No acceptance criteria for the final demonstration scenario.

---

## 13. Workflows

> All workflows below are **proposal/conceptual** or **survey validation plans**; none is implemented or verified. Diagrams from the proposal PDF were read as images to capture their labels. No module-level business process workflows (order-to-cash, procure-to-pay, hire-to-retire, warehouse putaway/picking, route planning, etc.) exist in the corpus.

### 13.1 Intelligence progression

`What happened? → What is likely to happen? → Why? → What should we do?` (MC §2.3; P §3)

### 13.2 High-level data flow (P p4)

`Odoo ERP → Enterprise Data Foundation → ML Models / LLM / RAG / Business Rules → Prediction & Reasoning → Explanation - SHAP → Recommendation / Optimization → Human Approval → Controlled ERP Action`

### 13.3 End-to-end intelligence cycle (P §29, p17)

`ERP Transaction → Enterprise Data Foundation → Data Quality & Standardization → Canonical Enterprise Representation → ML Prediction / LLM Retrieval / Rule Evaluation → Explanation SHAP / RAG Grounding → Recommendation / Optimization → Human Approval → Controlled ERP Action → Audit & Monitoring`

### 13.4 Complete intelligence cycle (P p23)

`Record → Understand → Predict → Explain → Recommend → Approve → Execute → Monitor`

### 13.5 Decision/execution cycle (P §10; MC §4.7)

`ML Prediction → Optimization / Recommendation → Human Approval → ERP Execution`

### 13.6 Model development pipeline (P p5)

`Business Problem → Data → Feature Engineering → Model → Prediction → Explanation → ERP Integration → Business Action → Evaluation`

### 13.7 Alert processing pipeline (P p7)

`Detection → Severity Classification → Explanation Generation → Evidence Assembly → Recommended Action → Notification → Audit Trail`

### 13.8 RAG pipeline (P p9)

`Documents → Parsing → Chunking → Embeddings → PostgreSQL + pgvector → Retrieval → Context → External LLM`

### 13.9 Agent execution architecture (P p9)

`User Request → Agent → Reasoning / Planning → Authorized Tool / API → Proposed Action → Human Approval → Controlled Execution → Audit Log`

### 13.10 Stockout query example (P p11)

`User: "Which products are at high risk of stockout?" → Copilot → Authorized ERP Tool → Inventory Data → Stockout ML Model → SHAP Explanation`

### 13.11 Supplier decision example (P p12)

`Supplier ERP Data + Supplier Risk Model + GNN Output + Business Rules → Recommendation → Human Decision`

### 13.12 Data architecture pipeline (P p13)

`Odoo → Ingestion → Raw / Bronze → Data Quality → Standardization → Canonical Data Model → Curated Enterprise Data → { Data Warehouse / Analytics | Versioned ML Feature Datasets | AI / LLM Consumers }`

### 13.13 Grounding and execution paths (MC §6.2)

| Path | Flow |
|---|---|
| Structured ERP data | LLM/agent → authorized API or tool → Odoo / approved data service → returned result → grounded response |
| Unstructured knowledge | user question → RAG retrieval → relevant documents → grounded response |
| Prediction | curated/versioned features → model inference → prediction + applicable explanation → decision support |
| Execution | recommendation or prepared action → policy/permission checks → human approval when required → authorized ERP API/tool → audit record |

### 13.14 Odoo practical validation workflow (S §9.2)

Pre-validation record → T-01 → T-02/T-03 → T-04 → T-05 (+T-11) → T-06 → optional T-10, T-12 → future T-07..T-09; run separately per chosen DS. **Status: 0 executed.**

### 13.15 Not present in the extracted corpus

- The extracted corpus does not contain business process workflows for the 8 ERP modules (actors, steps, decisions, exception paths, SLAs).
- No user-journey or onboarding workflows.
- No incident/approval escalation procedures beyond the high-level human-approval principle.

---

## 14. KPIs

### 14.1 Business KPIs

**No business KPI catalogue, definitions, baselines, targets, owners or reporting cadence exist in the corpus.** What exists:

- **Finance scope** includes *"financial KPIs"* as an intended scope item (P §17) — no KPI list is given.
- **Data Warehouse purpose** includes *"KPI reporting"* (P §24).
- **Business benefit areas** are qualitative expected outcomes (P §30; see §7.1) with no measures or targets.
- Odoo native reporting (documented): graph/pivot views on reporting menus; module reports such as Purchase Analysis (Days to Confirm, Days to Receive), Subscription churn report (descriptive), Forecasted stock report, and AI-powered financial insights. No embedded predictive BI documented. (S §5.1.4 AI-05; S §5.7.2)

### 14.2 AI evaluation metrics (the only metrics defined)

*(P §15; MC §7)*

| Component | Metrics / evaluation direction |
|---|---|
| Classification ML | Precision, Recall, F1, ROC-AUC, PR-AUC, calibration |
| Regression / forecasting | MAE, RMSE, MAPE, suitable time-aware validation |
| Ranking / recommendation | Appropriate ranking metrics and business relevance |
| GNN supplier risk | Compare graph model with non-graph baselines |
| Neuro-Symbolic anomaly detection | ML-only vs rule-only vs combined; false positives and robustness |
| RAG | Retrieval relevance, context precision/recall, answer correctness, faithfulness, latency |
| Copilot | Groundedness, hallucination rate, task success, latency, cost, safety |
| Agents | Task completion, tool-selection accuracy, execution correctness, approval compliance |

**Also required per use case before claiming success:** prediction target, unit of analysis, decision point, label window, data split, baseline, metric, and business owner (MC §7).

### 14.3 Not stated in corpus

- Business KPI definitions/formulas (e.g., forecast accuracy target, stockout reduction, churn reduction, DSO, supplier risk thresholds).
- Current baseline values for any KPI.
- Target values or acceptance thresholds.
- KPI ownership and review cadence.

---

## 15. Data Requirements

### 15.1 Data lifecycle and foundation requirements

See §8.4 for the lifecycle layers (Raw/Bronze, Data Quality, Standardization, Canonical Data Model, Curated Data, Data Warehouse, Versioned ML feature datasets), feature management and dataset strategy (P §20–§27; MC §5).

### 15.2 Data required per candidate use case

The survey register defines data requirements per UC (S §3.4; full table in §4.13, *Data requirements* column). Summary of data domains required across UCs:

| Data domain | Used by (UC) |
|---|---|
| Sales history, order lines, products, dates, stock context, data export | UC-01, UC-03, UC-04, UC-07, UC-19 |
| Customer records, CRM history, activities, sales history, interaction history, historical features/targets | UC-02, UC-03, UC-07, UC-12 |
| Stock levels, stock movements, sales demand, procurement, replenishment history, warehouse data | UC-04, UC-11, UC-14 |
| Supplier records, products, purchase orders, transactions, delivery and quality history, graph-extractable relationships | UC-05, UC-10, UC-17 |
| Invoices, payment records, transaction history, change history, customer/supplier relationships, business rules | UC-06, UC-13, UC-18 |
| Prediction write-back, explanation fields, prediction metadata, feature contributions, associated record access | UC-08, UC-09 |
| Documents, metadata, document relationships, search/retrieval, permission-aware retrieval | UC-15, UC-16 |
| Authorized extraction channels, entity relationships, incremental updates, historical access, metadata, data-quality information | UC-19, UC-20, UC-24 |
| Sensitive-field permissions, API access controls, AI data-handling policies, secure connectivity | UC-24, UC-25 |
| Business rules, validation logic, operational constraints, approved action workflows, audit history | UC-10–UC-14, UC-18, UC-23 |

### 15.3 Odoo data-access requirements and constraints (survey documented)

| Topic | Documented Odoo capability / constraint | Source |
|---|---|---|
| Structured read | JSON-2 `search_read`, `read`, `search` under the key owner's rights; MCP Search / Read group; offset pagination, domain filters, field selection, `order`, `search_count`, `read_group`; field restrictions raise errors on explicit reads | S §5.1.4 DAT-01/02; S §6A.7.1 |
| Metadata | Per-database `/doc` (models, fields, methods, playground); `fields_get`; MCP Get Models/Get Fields; business semantics need code reading | S §5.1.4 DAT-04 |
| Change tracking | `write_date`/`create_date` on records → incremental polling (Inferred); outbound webhooks; chatter tracking of configured fields; **no native CDC, change feed or deletion log**; hard deletes not visible to `write_date` polling (Inferred); DS-3 PostgreSQL logical replication is customer-built | S §5.1.4 DAT-05 |
| Bulk/export | UI export of any field; paginated JSON-2 extraction; backup download (DS-1 database manager, DS-2 Odoo.sh backups, DS-3 customer); psql in Odoo.sh shell; direct PostgreSQL on DS-3 (bypasses ORM security); **no native DW/lake connector; no read replicas** | S §5.1.4 DAT-03/DAT-10; SF-09/SF-10 |
| Graph/relational data | Relational fields (many2one/one2many/many2many) readable via JSON-2; relations discoverable via `fields_get`/`/doc`; graph construction custom (Inferred); no native graph export/analytics | S §5.1.4 DAT-07 |
| Business rules | Rules mostly in Python methods/constraints; callable via public business methods (e.g., `action_confirm` validates before confirming) but not inspectable declaratively; no rule-introspection API or documented dry-run | S §5.1.4 DAT-09 |
| History/audit | `create_uid`/`write_uid`/dates; `mail.thread` chatter tracking; Accounting Audit Trail (old/new values, user, time; Restrictive mode); no generic audit log of all writes/reads | S §5.1.4 DAT-08 |
| Data quality | Data Cleaning app (deduplication, recycle rules, text formatting); field metadata via `fields_get`; **no data-quality scoring, lineage or catalogue documented** | S §5.1.4 DAT-06 |
| Rate/volume limits | Odoo Cloud AUP: ~1 call/s, no parallel calls (Odoo.sh Dedicated can lift); Online audit-log API once per 5 min; offset pagination limits bulk scans; no rate-limit headers/429 semantics documented | S §5.1.4 INT-05; S §6A.7.1 |

### 15.4 Data protection and AI data-handling requirements/constraints

- Odoo field `groups`: restricted fields removed from views and `fields_get`; explicit API read/write raises an access error (not masked/omitted); behaviour for `search_read` with restricted fields in `fields` list not demonstrated (T-11). (S §5.1.4 SEC-10)
- No general field masking/tokenization/redaction documented (SF-12); payment tokenization delegated to providers; UI password widget is display masking only. (S §5.1.4 SEC-10)
- Encryption: DS-1 HTTPS/TLS + AES-256 at rest (vendor-managed); DS-2 Insufficient Evidence; DS-3 customer-provided; no customer-managed keys/BYOK documented. (S §5.1.4 SEC-09; SF-11/SF-23)
- Native AI: prompts, conversation history, record/screen context, RAG excerpts, tool results → Odoo IAP → OpenAI/Gemini; inference residency "global"; provider not storing/training (business/API terms); IAP temporary; conversations stored ≤30 days; provider auto-selected v20+; no customer-controlled endpoint/region in v20. (S §5.1.4 SEC-11; S §6A.7.1)
- OCR: files + extracted data stored 6 months for service improvement, then anonymized; Google Vision EU-restricted. (S §6A.7.1)
- MCP: data goes to the customer-chosen external AI client under the customer's provider terms; "Readonly" flag advisory; tool allow-list and OAuth client approval. (S §6A.7.1)
- Survey's governance recommendations (proposed, not decisions): data minimization, sensitive-field redaction, permission-aware retrieval, controlled LLM endpoints, audit logging; and OPP-03 secure AI mediation layer. (F §8.3; S §8 OPP-03)

### 15.5 Data availability status

- **Not established:** datasets, labels, and training/validation splits are ready. (MC §12)
- Data availability, label quality, historical depth, and leakage risks must be assessed separately for each model; **do not assume Odoo demo data alone is sufficient** to train all models credibly. (MC §5.5)
- Hybrid data strategy: public datasets, Odoo-generated transactional data, synthetic ERP data, unstructured documents, controlled simulations. (P §27; MC §5.5)
- Survey data-requirement coverage: all six platforms provide extraction methods, but mechanisms and limits differ; customer-consumable CDC documented only for SAP and D365; Odoo has no customer CDC/DW connector. (F §6.2)

### 15.6 Not stated in corpus

- Data dictionary, entity schemas, field mappings, canonical model definition, data volumes, growth estimates.
- PII inventory/classification, retention schedule for project data, data ownership/stewardship matrix (RAG corpus owners = OQ-13).
- Data residency requirement for Egypt (Odoo has no Egypt region; Saudi Arabia/India region available; backups Europe/Canada; AI inference global). (S §5.1.4 OPS-02)
- Label definitions and label windows for each model (OQ-02–OQ-04, OQ-08).
- Data quality acceptance thresholds and data-quality KPIs.

---

## 16. Open Questions & Decision Register

> Per AGENTS.md and MC §13: **open questions are listed, not decided.** No assumption has been made to close any of them.

### 16.1 Master Context open questions (OQ-01 … OQ-15)

*(MC §13)*

| ID | Question / decision needed | Why it matters | Status |
|---|---|---|---|
| OQ-01 | Is the current team 9 or 10 members? | Workstream allocation and proposal consistency | Open *(note: MC §9.1 says 9 is confirmed and supersedes the old 9-vs-10 uncertainty; the register entry appears stale — flagged in §16.3)* |
| OQ-02 | Confirm the final eight model names and exact prediction targets. | Avoid overlap and ambiguous deliverables | Open |
| OQ-03 | Is Customer Value / Sales Prediction distinct from Revenue Forecasting? | Dataset, target, evaluation, and business ownership | Open |
| OQ-04 | Define Payment / Financial Risk versus Payment Delay. | Label definition and model scope | Open |
| OQ-05 | Which Odoo version, edition, hosting mode, and API will be used? | Integration feasibility and security | Open |
| OQ-06 | Validate a minimal Odoo-to-backend API proof of concept. | Early architecture risk reduction | Not verified |
| OQ-07 | Which workflows are mandatory for the first end-to-end vertical slice? | Scope and integration sequencing | Open |
| OQ-08 | What historical data and labels are available for each ML use case? | Model feasibility and evaluation validity | Open |
| OQ-09 | What are the final backend/service boundaries? | Avoid premature microservices and duplicated logic | Open |
| OQ-10 | What are the exact Copilot tools and permissions? | Grounding, RBAC, and safe execution | Open |
| OQ-11 | Which 4–5 agents are actually needed for the demonstrable scope? | Prevent unnecessary agent complexity | Open |
| OQ-12 | Which business actions require mandatory human approval? | Governance and safety | Open |
| OQ-13 | What documents will form the RAG corpus, and who owns them? | Retrieval quality and access control | Open |
| OQ-14 | What are the evaluation datasets, baselines, and acceptance thresholds? | Credible academic results | Open |
| OQ-15 | What is the supervisor-approved priority if the full scope exceeds capacity? | Scope control | Open |

### 16.2 Survey ambiguities and open items

**Ambiguity register (S §3.6) — condensed; not resolved by assumption:**

| ID | Platform | Topic | Ambiguity | Resolution path |
|---|---|---|---|---|
| AMB-01 | Odoo | Baseline version and DS-2 mapping | Odoo 20.0 is a documentary baseline, not selected validation env; Odoo.sh as DS-2 Medium confidence (only Dedicated clearly fits) | Fix version in pre-validation; confirm/re-map Odoo.sh |
| AMB-02 | SAP S/4HANA | DS-2 vs DS-4 | RISE service on hardware in customer data centre fits DS-2 and DS-4 | Team decision; obtain dedicated R&R document |
| AMB-03 | D365 F&SCM | DS-2 status | No Microsoft-operated private/dedicated F&SCM cloud found; partner-data-centre hosting classified by Microsoft as on-premises | Confirm partner-hosted reading |
| AMB-04 | D365 F&SCM | XDS vs ERP MCP record-level security | "Data entities don't support XDS" vs MCP security page says record-level security applies | Practical test (analogue of T-05/T-11) |
| AMB-05 | Oracle Fusion | OCI-hosted vs vendor-hosted model statements | GenAI "secure OCI environment" vs "vendor-hosted (OpenAI and/or Google)"; Middle East maps to EEA+CH | Clarify with Oracle; matters for SEC-11/UC-25 |
| AMB-06 | Oracle NetSuite | DS-2/DS-3 status; N/llm region | Not Available rests on marketing text; N/llm "Everywhere" vs "certain regions" | Check Service Descriptions/account region |
| AMB-07 | ERPNext / Frappe Cloud | Documentation contradictions | Encryption at rest marketing vs FAQ; V2 vs Classic; compute provider; server price | Re-check with Frappe |
| AMB-08 | ERPNext | DS-4 availability basis | Hybrid Hosting marketing + On-Prem Failover beta → DS-4 Available (Medium) | Reviewers may downgrade |
| AMB-09 | ERPNext | Private bench on shared server | Classed DS-1 vs DS-2 | Team decision |
| AMB-10 | Odoo | Record rules in 20.0 | Release notes say record rules merged into access-right domains; JSON-2 page still mentions record rules | Verify in test DB |
| AMB-11 | Odoo | Permission-awareness of agent Sources (RAG) | IAP policy says tool access follows user permissions; Sources only admin configuration described | Test with restricted user |
| AMB-12 | Odoo | Studio approval rules vs JSON-2 calls | Not documented whether button approval rules are enforced on JSON-2 method call | T-06 step 4 |
| AMB-13 | Oracle Fusion | GA status of Agent Studio features; Fully Covered labels | GA per feature not stated; documented, not validated | Retained; confidence Medium; re-check |
| AMB-14 | D365 F&SCM | ERP MCP GA and attachments status | GA from archived release plan only; attachments preview vs GA conflict | Re-check Learn status |
| AMB-15 | D365 F&SCM | Demand planning product boundary | SCM-branded but separately licensed Power Platform app | Boundary decision for reviewers |
| AMB-16 | D365 F&SCM | On-premises API scope and AI | "Only supported API is DMF package REST API" cites platform update 12 (may be dated) | Confirm with current docs |
| AMB-17 | Cross-platform | INT-06 outside depth for 5 platforms | MCP evidence exists but unscored/supplementary | Framework owner may assess later |
| AMB-18 | Cross-platform | "Not supported" constraints vs Confirmed Gap | Some explicit non-support statements recorded as constraints (e.g., Odoo Online custom modules) | Reviewers may reclassify |
| AMB-19 | SAP S/4HANA | Dangling reference in source profile table | No SAP entry numbered 060 exists | Corrected in consolidation |
| AMB-20 | SAP S/4HANA | Joule native vs ecosystem | Joule classed Vendor Ecosystem (separate entitlement, BTP); embedded gen-AI UI features classed Native | Reviewers to confirm |

**Survey open items:** deployment architecture decision **OI-05** open (OQ-05/OQ-09); OI-02 (OPS-06 deferral) open; OI-04/OI-05 open; **Scientific Research Survey not conducted**; **human domain/platform review (§10.5) not completed**; scope changes in S §11.2 await team and supervisor decision; Odoo pre-validation and T-01–T-06, T-11, T-12 not executed. (S §9; S §11.3; S §11.4; S §12.5.1)

### 16.3 Discrepancies and conflicts found in the corpus (flagged, not resolved)

| # | Topic | What source A says | What source B says | Status |
|---:|---|---|---|---|
| 1 | Team size | MC §9.1: current team has **9 members**; roster supersedes old 9-vs-10 uncertainty; P p1: 9; S §39: nine-member team | MC OQ-01 still asks "9 or 10?" | Apparent stale register entry; not decided here |
| 2 | Duration | P p1: **approximately 8 months**; P §39: "over eight months"; MC §11 Oct 2026: "approximately 8-month timeline"; MC §9.3 lists 8 phases and an earlier schedule spanning months 1–8 | MC §9.3 first sentence: *"The proposal and discussions use approximately **6 months**."* | **Unresolved conflict** |
| 3 | Model list | P §5: Sales Demand Forecasting; Customer Churn; **Customer Value / Sales Prediction**; Inventory Stockout Risk; Supplier Risk; **Payment / Financial Risk Prediction**; Transaction Anomaly Detection; Product / Customer Recommendation | MC §4.1: October discussion list had **Revenue Forecasting** and **Payment Delay** instead of Customer Value/Sales and Payment/Financial Risk | MC says proposal list is current documentary baseline; confirm final (OQ-02–04) |
| 4 | Layer count | P §1: **3 system layers** (AI & Intelligent Decision Support; ERP Core and Business Operations; Data Management Foundation) | MC §3.1: **4 layers** (adds Governance and Evaluation) | Both retained; not a contradiction in substance |
| 5 | Odoo version | MC §6.3: earlier discussions mentioned Odoo 19 / JSON-2, then Odoo 20 anticipated; S §4.1: evaluates **Odoo 20.0** as documentary baseline | MC §6.3/OQ-05: exact version/edition/hosting/API not confirmed; S AMB-01/A-01: not a selected validation env | Open |
| 6 | Odoo as target | P §16: "Odoo will serve as the ERP foundation"; MC §10.3: "most likely Odoo initially" | S §2/§11.2: Odoo remains **Proposed** initial practical target, subject to validation | Proposed, not confirmed |
| 7 | Feature scope | P §5–§14, §33: 8 models, 4–5 agents, GNN, Neuro-Symbolic, generic Copilot, unified RAG, 28 deliverables | S §8 NOT-01–03, §11.2: remove MCP-connectivity claim; remove/demote generic Copilot and generic assistance; narrow agents to governance; narrow predictive ML; keep explainability and secure mediation; replace/defer GNN & neuro-symbolic; defer dataset versioning & optimization | **Survey: Proposed**, not decisions |
| 8 | Survey completion | MC §10 (24 Nov 2026): surveys not yet completed | S header (8 Dec 2026): Industrial Survey consolidated draft exists; Scientific Research Survey **not conducted** | Industrial Survey draft done; Scientific Survey not done |
| 9 | Team roster names | MC §9.1: "Omar " (no surname) and "Abdullah" (full name/ownership unclear); "Abdullah odoo" distinct | MC §11 history: "Omar Wadoud" | Open to confirm |
| 10 | Proposal/paper status | P title "Graduation Project Proposal" with 28 deliverables | MC disclaimer: nothing final or permanently approved; supervisor has not approved every model/agent/method/architecture detail | Proposal is conceptual baseline only |

### 16.4 Information not present in the extracted corpus

Listed so nothing is invented; these entries are not decisions.

1. **User Stories** — not present (no personas, roles, stories, story maps).
2. **Business KPIs and targets** — no KPI catalogue, definitions, baselines, targets, owners, cadence.
3. **Module-level business features** — no detailed non-AI feature list per ERP module in the extracted corpus; only one-line scope and AI mapping.
4. **Module-level business workflows** — the extracted corpus does not contain order-to-cash, procure-to-pay, warehouse, logistics, or HR workflows.
5. **Per-feature acceptance criteria and numeric thresholds** — no thresholds for ML, RAG, Copilot, agents, latency, cost.
6. **Measurable NFR targets** — no availability, throughput, response-time, load, recovery targets.
7. **Scientific Research Survey** — not conducted (planned output `Scientific_Research_Survey.md`).
8. **Odoo practical validation** — T-01–T-06, T-10–T-12 not executed; validation environment not selected.
9. **Deployment selection** — DS, Odoo edition/plan/version, provider/governance choice (native IAP AI vs customer-controlled model path) not in corpus.
10. **Final model definitions/labels/datasets/owners** — OQ-02–OQ-04, OQ-08.
11. **Agent count and scope** — OQ-11; Copilot tools/permissions OQ-10; human-approval list OQ-12.
12. **RAG corpus documents and owners** — OQ-13.
13. **Supervisor-approved scope/priority** — OQ-15.
14. **Cross-ERP scope** — whether to build any non-Odoo adapters (not committed).
15. **Team ownership mapping** — proposal workstreams vs named people not assigned; several members' detailed ownership TBD (MC §9.1–§9.2).
16. **Arabic language support requirement** — not stated in corpus.
17. **Data availability** — datasets, labels, splits, PII inventory, data owners.

### 16.5 Decision log template

*(MC §13)* For each future decision record: **Date; Decision ID; Topic; Decision (Confirmed / Rejected / Deferred); Chosen option; Alternatives considered; Reasoning and trade-offs; Impact on architecture/scope/team/timeline; Evidence or reference; Owner / approver.**

---

## 17. Source Register & Evidence Status

### 17.1 What each source contributes

| Source | Contribution to this PRD | Evidence status |
|---|---|---|
| **P** — Proposal PDF (24 pages) | Idea, vision, problem, AI architecture, 8 models, SHAP, alerts, R&D, optimization, Copilot, RAG, agents, fine-tuning, evaluation, ERP scope, integration, security, data foundation, MLOps/LLMOps, dataset strategy, overall architecture diagrams, benefits, academic contributions, 28 deliverables, success criteria, phases, team workstreams, budget, scope boundaries, success definition | Proposal baseline; not approved as final |
| **MC** — Master Context | Identity, core idea, problem, layers, scope boundaries, AI capability details, data foundation, integration/architecture direction, security/governance, evaluation, MLOps/LLMOps, deliverables list, team roster, duration/phases, feasibility principle, supervisor direction (two surveys), project history, known/not-established status, 15 open questions, recommended documents, update protocol, critical status disclaimer | Consolidated baseline; Open/Proposed/Needs-confirmation items not final; written before survey |
| **S** — Industrial Survey | 6-platform profiles, 50-criteria capability matrix, 16 Odoo native AI features, deployment scenarios, SQ-01 data delivery/protection findings, vendor coverage (8 CAs, 25 UCs), gaps/opportunities OPP/NOT, Odoo validation plan, cross-ERP observations, conclusions, ambiguity register, evidence register (444 entries), sub-findings, audit | Proposed / Under Research; Documented + Inferred only; 0 Demonstrated; 0/6 Odoo tests; human review and scientific survey not done |
| **SL** — Survey Word | Same content as S (215 headings; key terms verified); intended for documentation/link checks per W | Same as S |
| **F** — Findings & Opportunities | Summary of S: purpose, platforms, methodology, native AI summary, comparative findings, deployment, data protection, coverage, 6 opportunities, NOT items, Odoo validation plan, cross-ERP, recommendations, evidence audit, six key issues, overall findings | Draft pending review; provisional |
| **W** — WhatsApp messages | File roles and caveats (master is pre-survey proposal, not fixed; survey findings will change parts; college requirements govern); voice-note text | Context only |
| **RG** — Report Guide | Project I report structure, title page, abstract/keywords, TOC/lists, five chapters, references | College requirement |
| **DI** — Discussion Instructions | Discussion dates 16–20 Jan 2027, attendance, printed copies (4, binding per Project I/II), flash drive contents (Documentation/Code/Presentation/README), evaluation forms, presentation readiness | College requirement |
| **EF** — Evaluation Form | 8 evaluation criteria with marks (total 100), three examiners, intermediate grade | College requirement |

### 17.2 Survey evidence volume and audit

*(S §1; S header; S §12; S Research Completeness and Evidence Audit)*

| Metric | Result |
|---|---|
| Platforms assessed | 6 (Odoo, ERPNext, Oracle NetSuite, SAP S/4HANA, Oracle Fusion Cloud ERP, Microsoft Dynamics 365 F&SCM) |
| Research depth | Odoo Deep (50 criteria); ERPNext Medium (44); NetSuite Medium (44); SAP, Oracle Fusion, D365 Medium–Deep (46) |
| Evidence entries | 444 (Odoo 80, ERPNext 87, NetSuite 85, SAP 57, Oracle Fusion 72, D365 63) |
| Confidence | High 374, Medium 60, Low 10 |
| Evidence type | Documented 436, Inferred 8, **Demonstrated 0** |
| Research artifacts | 397 unique platform/URL pairs; 300 capability matrix cells; 255 deployment matrix rows; 48 CA cells; 150 UC cells |
| Scoped sub-findings | Insufficient Evidence 46; No Evidence of Coverage 15; Confirmed Gap 7 |
| Mandatory Odoo tests | **0 / 6 executed** |
| Human review | Not completed |
| Scientific Research Survey | Not completed |
| Audit checklist (25 items) | Pass 21, Partial 4, Fail 0 |

**Survey limitations (F §15):** Odoo not practically tested; lower research depth for some other platforms; some findings rely on marketing pages; retention/residency details incomplete for some services; some deployment classifications unresolved; prices/licensing not contractually verified; Arabic AI support insufficiently documented; human domain review not completed; Scientific Research Survey not conducted.

**Platform baselines (F §2):** Odoo 20.0; ERPNext Frappe Framework v16; Oracle NetSuite 2026.2; SAP S/4HANA Public Cloud 2608 / Private Cloud and On-premises 2025; Oracle Fusion Cloud ERP 26D; Microsoft Dynamics 365 10.0.48–10.0.49 (10.0.50 Preview).

### 17.3 WhatsApp provenance notes

*(W — file-role explanations and voice-message text; paraphrased from Arabic)*

- `Industrial_Survey.md` and `Industrial_Survey_Linked.docx` are the same thing (one Markdown, one Word). The survey is the full research with links/references; give it to the AI; open the Word only if a link needs checking.
- `Industrial_Survey_FINDINGS_OPPS.docx` is the summary of the ~170-page survey: what was found, opportunities, and what the team will focus on; it is the basis for changing parts of the Master Context.
- `AI_ERP_Project_Master_Context (2).md` was the first thing made; it was the project proposal with all details including names and roles; it was made **before the Industrial Survey**, so the opportunities found in the survey will change parts of it; it had not yet been updated. **Treat it as a proposal, not a fixed thing to build on; understand the general shape of the project, but do not use it as fixed.**
- College requirements govern the work; the team planned to meet to align on requirements; the user emphasized the college requirements and the need to deliver. (Voice 4–6)
- User note: voice messages were deleted and their text was placed in `WhatsApp_messages.txt`.

### 17.4 What is NOT in the corpus (consolidated)

- Scientific Research Survey / literature matrix.
- Odoo practical test results; any demonstrated evidence; working API proof of concept.
- Any implemented model, RAG pipeline, Copilot, agent, data pipeline, or integration.
- User stories/personas, detailed module business features, module business workflows.
- Business KPI catalogue/targets; acceptance thresholds; measurable NFR targets.
- Final model definitions/labels/datasets; data availability confirmation; data dictionary/schema.
- Final deployment architecture; Odoo version/edition/plan decision; backend/service boundaries; API contracts.
- Team ownership mapping; dated milestones; issue/risk register; progress log.
- Supervisor approval of proposal scope, survey findings, or proposed scope changes.
- Final Arabic-language requirement.

---

## 18. Appendix A — Additional Corpus Context

### 18.1 Team roster (MC §9.1 — user-confirmed)

| Member | Current role / strengths |
|---|---|
| **Saif El-Din** | Project Team Lead. Owns project management, coordination, task assignment, administrative follow-up, and progress tracking. Also has substantial technical responsibility, especially Data Engineering and Machine Learning. |
| **Omar** | Main deputy/support to the team lead. Proposed working title: **Deputy Team Lead – Research & Technical Coordination**. Primary emphasis on scientific research, literature review, and research papers; also contributes across ML and data work and supports other project areas. *(History names "Omar Wadoud".)* |
| **Hazem** | Broad AI / Data / ML contributor; detailed ownership to be assigned. |
| **Abdullah Nagah** | Broad AI / Data / ML contributor; detailed ownership to be assigned. |
| **Abdullah odoo** | Primarily responsible for Odoo ERP work. Keep distinct from the other Abdullah. |
| **Abdullah** | Separate team member from Abdullah Nagah and Abdullah odoo; full name and specific ownership still need clarification. |
| **Kiro** | Broad AI / Data / ML contributor; detailed ownership to be assigned. |
| **Zidan** | Broad AI / Data / ML contributor; detailed ownership to be assigned. |
| **Marwan** | Primarily responsible for UI/UX. |

*"Most members, apart from the more specialized Odoo ERP and UI/UX roles noted above, contribute broadly to AI, data, and machine learning. Do not assign detailed individual ownership without confirmation."* (MC §9.1)

### 18.2 Workstream allocation in the original proposal (planning template, not mapped to named people)

*(MC §9.2; P §36)*

| Workstream | Members | Responsibilities |
|---|---:|---|
| ERP / Odoo Engineering | 2 | Odoo setup, module customization, ERP workflows, ERP API layer |
| Backend / API Integration | 1 | Middleware, service integration, API gateway, security controls |
| Data Engineering | 2 | Ingestion, Bronze, Data Quality, Standardization, Canonical Model, DW, Features |
| Core ML | 2 | All 8 ML models, SHAP, Smart Alerts, MLOps, Evaluation |
| GenAI / RAG / Agents | 1 | LLM Copilot, RAG, Agents, LLMOps, Prompt Engineering |
| R&D / MLOps / Evaluation | 1 | GNN, Neuro-Symbolic, Optimization, Evaluation Framework |
| **Total** | **9** | |

### 18.3 Project history (MC §11; S header)

| Date | Event |
|---|---|
| September 2026 | Initial framing: AI augmentation/intelligence layer over Odoo, not an ERP replacement; phrase "AI Decision Intelligence Layer for Odoo ERP"; architecture direction (Odoo APIs, data/integration foundation, ML, RAG, decision engine, agents, RBAC, audit, human approval); comparison with native ERP AI; Odoo 20 / Odoo 19 JSON-2 references; native CRM predictive lead scoring overlap noted. |
| October 2026 | Team described in conversation as 10 people with ~8-month timeline; 8 core models, SHAP, GNN, Neuro-Symbolic, Copilot, RAG, agents, APIs, data foundation, security, evaluation discussed; October model list differed from proposal; broad team-role map and phased plan discussed. |
| 17 November 2026 | Supervisor meeting preparation; topics included API, Neuro-Symbolic AI, SHAP; no approval outcome recorded. |
| 18–19 November 2026 | 24-page proposal reviewed; Project Charter direction: medium-length, academic, English, preserve proposal scope, distinguish core deliverables from R&D, avoid adding features. |
| 24 November 2026 | Team confirmed 9 members and leadership/broad roles; supervisor's latest instruction: conduct Industrial Survey and Scientific/Research Survey before finalizing/updating the proposal; proposal remains broad conceptual baseline; Odoo likely initial platform; cross-ERP integration a direction to investigate. |
| 8 December 2026 | Industrial Survey consolidated report (OUT-11) dated; draft Proposed/Under Research. Scientific Research Survey not conducted. |
| 22 December 2026 | `all_done/` corpus assembled for extraction; voice notes deleted and text placed in `WhatsApp_messages.txt` (W). |

### 18.4 Update protocol (MC §16)

After a meaningful project discussion, ask the assistant to produce: (1) new confirmed decisions; (2) new proposals and rejected alternatives; (3) changes to scope or architecture; (4) open questions; (5) progress actually completed and evidence for it; (6) risks and dependencies; (7) next concrete actions; (8) exact sections of this file or other project documents that need updating. Only update the master context after separating confirmed facts from suggestions; keep dated history rather than silently overwriting important decisions.

### 18.5 Standard prompt for a new project conversation (MC §15)

> Read the current project files, especially `AI_ERP_Project_Master_Context.md`, before answering. Treat the master context and the latest supervisor-approved documents as the sources of truth. Distinguish confirmed decisions from proposals and open questions. Do not invent implementation progress. Challenge assumptions, identify risks and trade-offs, and avoid overengineering. Explain in Arabic with English technical terminology unless I request otherwise. If the discussion changes a project decision, provide an updated decision-log entry and identify which project documents must be updated.

---

*End of `prd.md`. Companion: `modules.md` (per-module breakdown).*

