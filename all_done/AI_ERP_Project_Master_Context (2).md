# AI-Native ERP System — Master Project Context

> **Document purpose:** Persistent context for AI assistants working with the graduation project.  
> **Institution:** Alexandria University — Faculty of Computing and Data Science  
> **Academic year:** 2026–2027  
> **Last consolidated:** 24 November 2026 (updated after supervisor-direction and team-structure clarification)  
> **Primary reference reviewed:** *AI-Native ERP System — Graduation Project Proposal* (24 pages; retrieved from the project files/library).  
> **Status:** Consolidated baseline. Items explicitly marked *Open*, *Proposed*, or *Needs confirmation* must not be treated as final decisions.

---

## 1. How an AI assistant must use this document

This file is the working source of context for the project. Read it before giving project-specific advice.

### 1.1 Evidence and decision labels

Use these labels consistently:

- **[Proposal baseline]** Explicitly stated in the reviewed 24-page proposal.
- **[Discussed direction]** Repeatedly discussed in project conversations, but not necessarily finalized in the proposal.
- **[Confirmed by user]** Explicitly stated by the user in conversation.
- **[Proposed]** An option or recommendation, not an approved decision.
- **[Open question]** Requires confirmation or a decision.
- **[Not implemented / unverified]** No evidence in the reviewed context that this has been built or tested.

Do not turn a proposed technology, architecture, feature, model, or task into a confirmed implementation. Do not claim something has been implemented merely because it appears in the proposal.

### 1.2 How to advise the team

Act as a critical technical advisor, solution architect, and project thinking partner.

- Challenge weak assumptions; do not automatically agree with the user.
- Explain trade-offs, feasibility, dependencies, risks, and implementation effort.
- Prefer a working end-to-end vertical slice over many disconnected features.
- Avoid overengineering and unnecessary tools, services, agents, and abstractions.
- Distinguish academic research contribution from engineering deliverables.
- Consider the student-team context, limited time, data availability, cost, and integration burden.
- Explain in Arabic while preserving English technical terms, unless English is requested.
- When a question depends on current Odoo/API/library behavior, check current official documentation rather than relying on stale assumptions.
- Ask only for information that is genuinely missing and materially affects the answer.

---

## 2. Project identity and vision

### 2.1 Working title

**AI-Native ERP System**  
*An Intelligent Enterprise Resource Planning Platform Integrating Predictive AI, Generative AI, Data Intelligence, and Decision Support.*

A useful architectural description used in earlier discussions is:

**AI Decision Intelligence Layer for Odoo ERP.**

These names describe the same broad direction. The formal proposal title is AI-Native ERP System.

### 2.2 Core idea

Build an AI-enabled ERP platform using **Odoo as the transactional ERP core and system of record**, then add an intelligent layer that can:

1. Predict business outcomes from structured enterprise data.
2. Detect risks and anomalies.
3. Explain ML predictions in business language.
4. Retrieve relevant information from internal, unstructured company documents.
5. Answer natural-language questions about authorized ERP data.
6. Recommend actions and support business decisions.
7. Prepare and execute controlled ERP workflows through authorized tools, with human approval for sensitive actions.

The project is **not** an attempt to build a new ERP from scratch, and it is not merely a chatbot or a generic CRUD application.

### 2.3 Problem being addressed

Conventional ERP platforms record transactions and provide operational workflows and reports, but users still need to manually analyze information to understand emerging risks, predict future outcomes, combine information across modules, and decide what action to take. Internal policies and procedures may also be difficult to retrieve during daily work.

The intended progression is:

**What happened? → What is likely to happen? → Why? → What should we do?**

The AI layer augments human decision-making; it does not replace human responsibility.

### 2.4 Primary and secondary focus

- **Primary focus:** Artificial Intelligence and intelligent decision support in ERP systems.
- **Secondary focus:** Enterprise Data Management lifecycle for AI and analytical workloads.

---

## 3. Scope and system boundaries

### 3.1 Main system layers

1. **ERP Core and Business Operations:** Odoo.
2. **Enterprise Data Management Foundation:** ingestion, data quality, standardization, canonical model, curated data, warehouse, and versioned feature datasets.
3. **AI and Intelligent Decision Support:** ML models, explainability, smart alerts, optimization, LLM Copilot, RAG, and agents.
4. **Governance and Evaluation:** authorization, RBAC, audit logs, human approval, AI evaluation, essential MLOps, and lightweight LLMOps.

### 3.2 Odoo functional modules in proposal

| Module | Intended scope |
|---|---|
| Sales | Quotations, customer orders, sales workflows, sales performance |
| CRM | Customers, opportunities, activities, interaction history |
| Inventory | Products, stock levels, stock movements, inventory operations |
| Procurement | Suppliers, purchase orders, procurement workflows, supplier information |
| Finance | Invoices, payments, financial transactions, financial KPIs |
| HR | Employees and relevant HR operations |
| Warehouse | Warehouse organization, stock movement, warehouse operations |
| Logistics | Shipping, delivery, routes, logistics operations |

These are the proposal's functional areas. The exact depth of customization and which workflows will be demonstrated must be prioritized during implementation.

### 3.3 Explicit scope boundaries from proposal

The following are intentionally outside the core scope:

- Training a foundation LLM from scratch.
- Fully autonomous ERP operation.
- Unrestricted AI access to the database.
- Enterprise-scale cloud infrastructure.
- A complex enterprise Feature Store platform.
- Full enterprise-scale MLOps.
- Applying GNN and Neuro-Symbolic AI across every ERP domain.
- Multiple independent RAG systems; use one unified RAG system.

The target is a research and engineering prototype with production-oriented architectural principles, not a commercial ERP replacement.

---

## 4. AI capabilities

### 4.1 Eight core ML models — proposal baseline

The 24-page proposal specifies the following eight models:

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

**Important model-list discrepancy:** An October discussion used a slightly different list: Demand Forecasting, Customer Churn, Supplier Risk, Stockout, Payment Delay, Revenue Forecasting, Anomaly Detection, and Recommendation. The proposal's final list instead says Customer Value / Sales Prediction and Payment / Financial Risk Prediction. Do not silently merge these lists. The proposal list is the current documentary baseline; confirm the final model definitions, labels, datasets, and business owners with the team/supervisor.

### 4.2 Candidate ML approaches in proposal

- Gradient Boosting: XGBoost / LightGBM.
- Random Forest.
- Logistic Regression.
- Time-series methods such as ARIMA, Prophet, or alternatives.
- Recommendation / ranking methods such as collaborative filtering or learning-to-rank.

Use the simplest model that provides a credible baseline and meets the use case. Advanced architectures should only be introduced when justified by evidence.

### 4.3 Explainability — SHAP

The proposal includes SHAP explanations for all eight core models **where technically appropriate**.

Expected explanation forms:
- Global feature importance.
- Local explanations for individual predictions.
- Feature contribution charts.
- Business-facing narrative explanations.
- Evidence supporting smart alerts and recommendations.

**Boundary:** SHAP explains ML model predictions. It is not an explanation of the internal reasoning of an LLM.

### 4.4 Smart Alerts

Smart Alerts combine **ML predictions + business rules** to identify important business situations early.

Examples in proposal:
- High customer churn probability.
- Increasing supplier risk score.
- High inventory stockout probability.
- Unusual or anomalous transactions.
- Procurement process anomalies.
- Financial credit or payment risk.
- Operational performance degradation.

Alerts should be actionable, traceable, and tied to a responsible business workflow. Avoid generating alerts with no defined owner or response.

### 4.5 Advanced R&D track 1 — GNN for Supplier Risk

**Research question:** Can relational information between ERP entities improve supplier-risk prediction compared with conventional tabular ML?

Potential graph entities and relationships from proposal:
- Suppliers connected to products, purchase orders, and transactions.
- Products linked to suppliers, warehouses, and categories.
- Purchase orders connect suppliers, products, and transactions.
- Transactions represent financial events tied to suppliers and orders.
- Warehouses are receiving points linked to products and suppliers.

Compare the GNN against non-graph/tabular baselines. Do not assume that a GNN will perform better; conclusions must be evidence-based.

### 4.6 Advanced R&D track 2 — Neuro-Symbolic AI for Anomaly Detection

Combine:
- **ML-based detection:** identifies statistically unusual transactions from historical patterns.
- **Symbolic business rules:** checks whether a flagged transaction violates known business constraints.
- **Neuro-symbolic fusion:** combines both signals.

Required comparative direction:
1. ML-only.
2. Rule-only.
3. Combined Neuro-Symbolic approach.

Evaluate detection quality, false-positive rate, robustness, explainability, and business-rule compliance.

These two R&D directions are intentionally focused; do not expand them across all ERP modules without a compelling reason and explicit scope approval.

### 4.7 Optimization-based decision support

Optimization is a practical decision-support capability, **not a major research track**.

Proposal examples:
- Inventory replenishment: order quantities under cost and capacity constraints.
- Order allocation: distribute orders across suppliers to reduce risk and cost.
- Logistics planning: delivery routes and schedules.
- Resource allocation: allocate resources across competing needs.

Conceptual cycle:

**ML Prediction → Optimization / Recommendation → Human Approval → ERP Execution**

### 4.8 LLM-based ERP Copilot

Use an external LLM API. The Copilot is a natural-language interface to ERP and AI capabilities.

Proposal capabilities:
- Ask questions about ERP data and business state.
- Request summaries and trend analysis.
- Analyze business situations.
- Ask for explanations of ML predictions.
- Query policies and procedures.
- Request recommendations.
- Initiate and monitor controlled workflows.
- Prepare ERP actions for human approval.

The LLM is not a source of truth:
- Structured ERP facts must come from authorized APIs/tools and their returned data.
- Unstructured company knowledge must come from retrieved documents through RAG.
- The LLM must not fabricate ERP state or rely on unsupported assumptions.

### 4.9 Unified RAG

One unified RAG system serves unstructured enterprise knowledge.

Proposal corpus examples:
- Company policies and standards.
- Standard Operating Procedures (SOPs).
- Internal manuals and guidelines.
- Procurement and supplier guidelines.
- HR policies.
- Operational procedures.
- Product and service documentation.

**Proposal technology:** PostgreSQL + pgvector for the vector store. Embedding-model selection should be evaluated systematically.

RAG is for unstructured documents; it is not a replacement for querying structured ERP records through authorized APIs/tools.

### 4.10 Controlled AI Agents

The proposal specifies **4–5 agents**:

| Agent | Main responsibilities |
|---|---|
| Procurement Agent | Supplier selection, purchase-order preparation, procurement risk |
| Inventory Agent | Stock monitoring, replenishment recommendations, warehouse coordination |
| Sales / CRM Agent | Customer opportunities, churn intervention, sales analysis |
| Finance / Operations Agent | Invoice processing, payment-risk monitoring, financial reporting |
| Logistics Agent | Delivery scheduling, route optimization, shipment tracking |

Governance requirements:
- Clearly defined agent responsibilities.
- Authorized tools only.
- No unrestricted database access.
- Business rules and operational guardrails.
- Permission boundaries per agent.
- Audit logging for actions.
- Human approval for sensitive operations.

The proposal does not require five agents if four are sufficient; it states 4–5. Avoid creating agents merely to increase the count.

### 4.11 Fine-tuning

Fine-tuning is **not a core requirement**. The baseline is external LLM APIs, prompt engineering, tool calling, RAG, and structured evaluation.

Fine-tuning may be an optional R&D experiment only if suitable data and time are available, and should be compared against a RAG/prompt baseline.

---

## 5. Enterprise data foundation

### 5.1 Why it exists

Avoid connecting every model independently to raw ERP tables with duplicated preprocessing and inconsistent business definitions. Create a shared, governed data foundation for analytics and AI.

### 5.2 Proposal lifecycle

1. **Raw / Bronze:** preserve source data with minimal transformation, timestamps, and source traceability.
2. **Data Quality:** schema checks, null checks, duplicate detection, consistency checks.
3. **Standardization:** normalize names, units, formats, and category mappings.
4. **Canonical Data Model:** stable enterprise-wide semantic contract independent of source schemas; entity resolution and semantic mapping.
5. **Curated Data:** clean, versioned datasets ready for AI and analytics.
6. **Data Warehouse:** historical analytics, KPI reporting, and trends.
7. **Versioned ML Feature Datasets:** documented and reproducible feature tables.

### 5.3 Feature management

The proposal explicitly chooses versioned feature datasets/database tables rather than a large enterprise Feature Store.

Expected capabilities:
- Documented feature definitions per model.
- Versioned feature sets.
- Historical point-in-time snapshots.
- Training/serving parity.
- Reproducibility of historical model runs.
- Traceability from predictions to source features.

### 5.4 Odoo database versus warehouse

Keep the conceptual separation clear:

- Odoo transactional database: current operational state — “What is happening now?”
- Data Warehouse: historical business performance — “How has the business performed over time?”

The AI layer should consume curated historical data where appropriate, rather than coupling every model directly to raw OLTP structures.

### 5.5 Dataset strategy

The proposal uses a hybrid data strategy:

| Source | Intended use |
|---|---|
| Public datasets | Benchmarking, baselines, domain-specific training data |
| Odoo-generated transactions | Operational records from configured Odoo instance |
| Synthetic ERP data | Historical scenarios, rare events, class imbalance |
| Unstructured documents | RAG corpus |
| Controlled simulations | Edge cases, anomalies, stress testing |

Data availability, label quality, historical depth, and leakage risks must be assessed separately for each model. Do not assume Odoo demo data alone is sufficient to train all models credibly.

---

## 6. Integration and architecture

### 6.1 Architectural direction

The recurring architecture discussed is:

**Odoo ERP → controlled APIs / tools → integration and data foundation → AI services → decision support → approved ERP actions**

Earlier discussions also described a Python/FastAPI AI backend that can host or orchestrate:
- ML inference services.
- Copilot and external LLM integration.
- RAG retrieval.
- Agent orchestration and tools.
- Decision engine and business rules.
- API integration with Odoo.

This is a **discussed architecture direction**, not proof that a specific deployment topology has been implemented or finalized. A modular backend may be a practical starting point; split into separate services only when there is a clear need.

### 6.2 Structured and unstructured data paths

- **Structured ERP data:** LLM/agent → authorized API or tool → Odoo / approved data service → returned result → grounded response.
- **Unstructured knowledge:** user question → RAG retrieval → relevant documents → grounded response.
- **Prediction:** curated/versioned features → model inference → prediction + applicable explanation → decision support.
- **Execution:** recommendation or prepared action → policy/permission checks → human approval when required → authorized ERP API/tool → audit record.

### 6.3 API and Odoo version notes

A prior architecture discussion mentioned Odoo 19 and its JSON-2 API; a September 2026 discussion used Odoo 20 as the anticipated/current baseline. These references are not enough to establish the team's actual selected version or API availability.

**Open:** Confirm the exact Odoo edition/version, hosting mode, API availability, authentication method, and integration constraints from current official Odoo documentation and the team's environment before designing around a particular API.

Do not assume direct access to Odoo's internal PostgreSQL database is the approved integration path for AI actions. The proposal requires controlled API/tool access.

### 6.4 Security and governance

Proposal controls:
- RBAC across ERP and AI layers.
- API authorization.
- Scoped permissions per agent.
- Data restrictions based on user role.
- Audit logs for significant AI/agent actions.
- Explicit human approval for high-impact operations.
- Appropriate protection of sensitive enterprise and personal data.

Human-in-the-Loop is a core architectural principle, not an optional enhancement.

---

## 7. Evaluation

Evaluation is continuous, not postponed until the final demonstration.

| Component | Proposal evaluation direction |
|---|---|
| Classification ML | Precision, Recall, F1, ROC-AUC, PR-AUC, calibration |
| Regression / forecasting | MAE, RMSE, MAPE, suitable time-aware validation |
| Ranking / recommendation | Appropriate ranking metrics and business relevance |
| GNN supplier risk | Compare graph model with non-graph baselines |
| Neuro-Symbolic anomaly detection | ML-only vs rule-only vs combined; false positives and robustness |
| RAG | Retrieval relevance, context precision/recall, answer correctness, faithfulness, latency |
| Copilot | Groundedness, hallucination rate, task success, latency, cost, safety |
| Agents | Task completion, tool-selection accuracy, execution correctness, approval compliance |

For each use case, define the prediction target, unit of analysis, decision point, label window, data split, baseline, metric, and business owner before claiming model success.

### 7.1 MLOps — essential, not enterprise-scale

Proposal capabilities:
- Dataset/version tracking.
- Experiment tracking.
- Model versioning and rollback metadata.
- Automated validation gates.
- Controlled deployment.
- Prediction logging.
- Data-drift monitoring.
- Model-drift/performance monitoring.

### 7.2 Lightweight LLMOps

- Prompt version tracking.
- Response latency.
- Token usage and cost.
- Retrieval quality.
- Response quality and hallucination patterns.
- Agent and tool execution logs.

---

## 8. Deliverables from the proposal

The proposal lists 28 deliverables:

1. Customized Odoo-based ERP system.
2. ERP–AI integration/API layer.
3. Shared Enterprise Data Foundation.
4. Data ingestion pipeline.
5. Raw/Bronze layer.
6. Data Quality pipeline.
7. Data Standardization layer.
8. Canonical Data Model.
9. Curated enterprise datasets.
10. Data Warehouse.
11. Versioned ML feature datasets.
12. Eight core ML models.
13. SHAP-based ML explanations.
14. Smart Alert system.
15. GNN Supplier Risk R&D prototype.
16. Neuro-Symbolic Anomaly Detection R&D prototype.
17. Optimization-based decision-support component.
18. Unified RAG system.
19. PostgreSQL + pgvector vector store.
20. Evaluated embedding-model selection report.
21. External LLM-based ERP Copilot.
22. Four to five controlled AI Agents.
23. Human-approval mechanism.
24. Audit logging system.
25. Essential MLOps pipeline.
26. Lightweight LLMOps monitoring.
27. Comprehensive evaluation framework and results.
28. Final integrated system demonstration.

These are proposal deliverables, not verified completed work. Track implementation status separately.

---

## 9. Team, duration, and planning

### 9.1 Current team roster — user-confirmed

The current team has **9 members**. This roster supersedes the old uncertainty about 9 versus 10 members.

| Member             | Current role / strengths                                                                                                                                                                                                                                                            |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Saif El-Din**    | Project Team Lead. Owns project management, coordination, task assignment, administrative follow-up, and progress tracking. Also has substantial technical responsibility, especially Data Engineering and Machine Learning.                                                        |
| **Omar **          | Main deputy/support to the team lead. Proposed working title: **Deputy Team Lead – Research & Technical Coordination**. Primary emphasis on scientific research, literature review, and research papers; also contributes across ML and data work and supports other project areas. |
| **Hazem**          | Broad AI / Data / ML contributor; detailed ownership to be assigned.                                                                                                                                                                                                                |
| **Abdullah Nagah** | Broad AI / Data / ML contributor; detailed ownership to be assigned.                                                                                                                                                                                                                |
| **Abdullah odoo**  | Primarily responsible for Odoo ERP work. Keep this identity distinct from the other Abdullah.                                                                                                                                                                                       |
| **Abdullah**       | Separate team member from Abdullah Nagah and Abdullah odoo; full name and specific ownership still need clarification.                                                                                                                                                              |
| **Kiro**           | Broad AI / Data / ML contributor; detailed ownership to be assigned.                                                                                                                                                                                                                |
| **Zidan**          | Broad AI / Data / ML contributor; detailed ownership to be assigned.                                                                                                                                                                                                                |
| **Marwan**         | Primarily responsible for UI/UX.                                                                                                                                                                                                                                                    |

Most members, apart from the more specialized Odoo ERP and UI/UX roles noted above, contribute broadly to AI, data, and machine learning. Do not assign detailed individual ownership without confirmation.

### 9.2 Workstream allocation in the original proposal (not yet mapped to named people)

The original proposal's 9-person allocation is a planning template, not a confirmed named assignment:

| Workstream | Members in proposal | Responsibilities |
|---|---:|---|
| ERP / Odoo Engineering | 2 | Odoo setup, customization, workflows, ERP API layer |
| Backend / API Integration | 1 | Middleware, service integration, API gateway, security controls |
| Data Engineering | 2 | Ingestion, Bronze, quality, standardization, canonical model, DW, features |
| Core ML | 2 | ML models, SHAP, Smart Alerts, MLOps, evaluation |
| GenAI / RAG / Agents | 1 | Copilot, RAG, agents, LLMOps, prompt engineering |
| R&D / MLOps / Evaluation | 1 | GNN, Neuro-Symbolic, optimization, evaluation framework |
| **Total** | **9** | |

Map these responsibilities to actual people only after the team agrees on ownership, availability, and skill fit. Several workstreams may be shared by the same members.

### 9.3 Duration

The proposal and discussions use approximately **6 months**.

Proposal implementation phases:
1. Requirements & Architecture.
2. ERP Foundation.
3. Data Foundation.
4. Core ML Development.
5. GenAI / Copilot / RAG.
6. Agents.
7. R&D.
8. Integration & Evaluation.

An earlier high-level schedule grouped work as:
- Months 1–2: requirements and foundation.
- Months 3–4: ERP/data integration.
- Months 5–6: AI/R&D/Copilot/RAG/agents.
- Months 7–8: integration, testing, deployment, and demonstration.

Treat this as a planning outline, not a confirmed calendar with dates or completed milestones.

### 9.4 Feasibility principle

The scope is ambitious for a student team. Build a coherent end-to-end vertical slice early, then expand. Prioritize:
- A working Odoo workflow.
- A reliable authorized integration path.
- A usable data pipeline and canonical model.
- A small number of complete model-to-decision workflows.
- Grounded Copilot/RAG behavior.
- One or more agents with strict tool boundaries and approval.
- Demonstrable evaluation and auditability.

The proposal still lists eight models and 4–5 agents as deliverables; if implementation capacity becomes a concern, surface the trade-off explicitly with the supervisor rather than quietly reducing or pretending completion.

---

## 10. Latest supervisor direction: two surveys before scope finalization

**[User-confirmed latest direction, 24 November 2026]** At the latest supervisor meeting, the supervisor asked the team to conduct two surveys first. The team has not yet completed these surveys, and the detailed proposal scope has not been finalized or approved.

### 10.1 Industrial Survey

This is an industry and product/market capability investigation, not necessarily a questionnaire or a survey form sent to people.

Investigate major ERP platforms and vendors, including:
- SAP.
- Oracle.
- Odoo.
- Microsoft Dynamics.

The goal is to understand:
- What capabilities each platform already provides, especially AI, analytics, automation, agents, integration, and extensibility.
- What gaps or limitations remain.
- Which capabilities are native, third-party, custom-built, or dependent on particular editions/services.
- How external AI/data services can integrate with each ERP.
- What interoperability or reusable integration approach could allow the project platform to connect to different ERP systems.
- Where a student project could add meaningful value without duplicating existing vendor functionality.

Do not assume all ERP products expose equivalent APIs or integration mechanisms. Verify capabilities against current official product documentation and credible implementation sources. Record vendor, product/version/edition, evidence, date checked, and limitations.

### 10.2 Scientific / Research Survey

This is a scientific literature and state-of-the-art review, not simply a public questionnaire.

Investigate recent and foundational scientific papers relevant to the project's broad areas, such as:
- ML for ERP and enterprise operations.
- Predictive analytics and decision support.
- AI agents and tool-using systems in enterprise workflows.
- RAG for enterprise knowledge.
- Data engineering, data quality, canonical/semantic data models for AI.
- Explainability for business/enterprise ML.
- Graph learning for supplier or supply-chain risk.
- Neuro-symbolic or rule-augmented anomaly detection.
- ERP integration and AI interoperability.

The goal is to:
- Identify what has already been done and the strongest current methods.
- Avoid proposing a research component that has already been adequately solved without a clear extension.
- Identify limitations, open problems, reproducibility issues, and realistic research gaps.
- Understand the latest credible starting point before selecting methods.
- Compare candidate directions and justify the eventual academic contribution.

For each relevant paper, record the citation, year, venue, problem, data, method, baseline, metrics, findings, limitations, reproducibility/material availability, and relevance to this project. Distinguish peer-reviewed research from preprints and vendor marketing.

### 10.3 How the surveys affect the proposal

The 24-page proposal remains a **broad conceptual baseline**, not the final approved detailed specification. The supervisor has not yet approved every model, agent, research method, or architectural detail in that document.

The broad direction currently retained is:
- Machine Learning models.
- AI Agents.
- RAG.
- Data Engineering / data foundation.
- Integration with an ERP platform, most likely Odoo initially.

The team will use the Industrial Survey and Scientific Research Survey to validate, revise, narrow, or replace details before updating the proposal. Odoo is the likely first ERP integration target, but the longer-term idea is to understand how the platform could connect to other ERP systems such as SAP, Oracle, and Microsoft Dynamics. Cross-ERP integration scope and implementation are **not yet confirmed**.

Do not describe the 8-model list, 4–5 agents, GNN, Neuro-Symbolic component, exact architecture, or all 28 deliverables as supervisor-approved final commitments. They remain proposal-level candidates pending survey results and proposal revision.

### 10.4 Immediate research outputs to maintain

Create two separate survey reports:
1. `Industrial_Survey.md` — vendor/platform capability matrix, evidence, integration mechanisms, gaps, and implications.
2. `Scientific_Research_Survey.md` — structured literature matrix, state of the art, limitations, research gaps, and recommended starting points.

Then prepare a revised proposal and a decision log showing what was retained, changed, removed, or newly introduced, with evidence and supervisor feedback.

---

## 11. Project history and conversation-derived context

This section records the evolution of the concept. It is context, not a substitute for the latest supervisor-approved specification.

### September 2026 — initial framing and Odoo AI comparison

- The concept was framed as an AI augmentation/intelligence layer over Odoo, not an ERP replacement.
- The phrase **AI Decision Intelligence Layer for Odoo ERP** was proposed.
- The architecture direction included Odoo APIs, data/integration foundation, ML, RAG, decision engine, agents, RBAC, audit, and human approval.
- Discussions compared native ERP AI capabilities with the project's potential contribution.
- A prior discussion referenced Odoo 20 capabilities and another mentioned Odoo 19 JSON-2 API. Exact version/API selection remains to be verified.
- Native CRM predictive lead scoring was discussed as an area of overlap; avoid claiming that every proposed model is novel without a current feature-by-feature comparison.

### October 2026 — scope and team planning

- The team was described in conversation as 10 people with an approximately 8-month timeline.
- Eight core models, SHAP, GNN Supplier Risk, Neuro-Symbolic Anomaly Detection, Copilot, RAG, agents, APIs, data foundation, security, and evaluation were discussed.
- The October model list differed in naming/definition from the later 24-page proposal; see Section 4.1.
- A broad team-role map and phased implementation plan were discussed.

### November 17, 2026 — supervisor meeting preparation and technical explanations

- The user prepared for the first meeting with the project supervisor and wanted a concise explanation of the idea and the most useful points for an initial meeting.
- Topics explicitly asked about included API, Neuro-Symbolic AI, and SHAP.
- Do not assume the supervisor approved the full proposal or architecture merely because meeting preparation occurred. No approval outcome is recorded in the available context.

### November 18–19, 2026 — proposal review and charter preparation

- A 24-page project proposal was reviewed.
- The direction for a Project Charter was to be medium-length, academic, in English, preserve proposal scope, distinguish core deliverables from R&D, and avoid adding features.
- The proposal reviewed is the primary detailed baseline summarized in this file.

### November 24, 2026 — team and supervisor-direction clarification

- The user confirmed the current team has nine members and clarified the leadership and broad role distribution; see Section 9.1.
- Saif is the project team lead, with management/coordination responsibilities and substantial technical involvement in Data Engineering and ML.
- Omar Wadoud is the main deputy/support person, with a primary research-paper and scientific-survey focus plus contributions to AI/data/ML.
- The supervisor's latest instruction is to conduct an Industrial Survey and a Scientific/Research Survey before finalizing and updating the proposal.
- The proposal is a broad conceptual baseline; detailed scope and technical choices remain provisional.
- Odoo is the likely initial ERP platform, while cross-ERP integration is a direction to investigate, not a finalized implementation commitment.

---

## 12. Current known status

Based on the conversations and project file reviewed for this consolidation:

### Known
- A detailed 24-page proposal exists and has been reviewed as a conceptual baseline.
- The current team has nine members; named roster and broad responsibilities are recorded in Section 9.1.
- Saif is team lead; Omar  is the main deputy/support person with a research focus.
- The supervisor's latest direction is to conduct two surveys: Industrial Survey and Scientific/Research Survey.
- The broad project direction remains AI (ML, agents, RAG, Data Engineering) integrated with an ERP, most likely Odoo initially.
- Detailed scope, final model list, agent count, research components, and architecture are still subject to survey findings and proposal revision.

### Not established / do not claim
- That the supervisor approved the 24-page proposal as a final detailed scope.
- That every model, agent, R&D component, and deliverable in the proposal is a final commitment.
- That the two surveys have been completed.
- That cross-ERP integration with SAP, Oracle, and Microsoft Dynamics is committed for implementation.
- That the Odoo version, edition, deployment, or API choice is finalized.
- That the architecture has been implemented or validated with a working API proof of concept.
- That datasets, labels, and training/validation splits are ready.
- That any ML model, RAG pipeline, Copilot, agent, or integration is implemented.
- That the eight-month schedule has actual dated milestones or that any milestone is complete.

---

## 13. Open questions and decision register

Keep this register current. Add dates, owners, evidence, and decision rationale when answers are obtained.

| ID | Question / decision needed | Why it matters | Status |
|---|---|---|---|
| OQ-01 | Is the current team 9 or 10 members? | Workstream allocation and proposal consistency | Open |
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

### Decision log template

For each future decision, record:

- **Date:**
- **Decision ID:**
- **Topic:**
- **Decision:** Confirmed / Rejected / Deferred.
- **Chosen option:**
- **Alternatives considered:**
- **Reasoning and trade-offs:**
- **Impact on architecture/scope/team/timeline:**
- **Evidence or reference:**
- **Owner / approver:**

---

## 14. Recommended working documents

Keep the following as separate, focused documents when they become available; do not overload this master context with every implementation detail.

1. Industrial Survey report and ERP vendor capability matrix.
2. Scientific/Research Survey report and literature matrix.
3. Revised supervisor-reviewed Project Proposal / scope.
4. Project Charter.
5. System Architecture and Architecture Decision Records (ADRs).
6. Business Requirements / use cases.
7. ERP module and workflow specifications.
8. API contracts and integration documentation.
9. Data dictionary and Canonical Data Model.
10. Per-model ML specifications and dataset cards, if retained.
11. Research experiment plans for selected research gaps.
12. RAG/Copilot/Agent specifications and tool permissions.
13. Security, RBAC, approval, and audit design.
14. Evaluation plan and experiment results.
15. Team roster, ownership, and dated project plan.
16. Progress log and issue/risk register.

---

## 15. Standard prompt for starting a new project conversation

Paste this when starting a new chat inside the project if context is incomplete:

> Read the current project files, especially `AI_ERP_Project_Master_Context.md`, before answering. Treat the master context and the latest supervisor-approved documents as the sources of truth. Distinguish confirmed decisions from proposals and open questions. Do not invent implementation progress. Challenge assumptions, identify risks and trade-offs, and avoid overengineering. Explain in Arabic with English technical terminology unless I request otherwise. If the discussion changes a project decision, provide an updated decision-log entry and identify which project documents must be updated.

## 16. Update protocol

After a meaningful project discussion, ask the assistant to produce:

1. New confirmed decisions.
2. New proposals and rejected alternatives.
3. Changes to scope or architecture.
4. Open questions.
5. Progress actually completed and evidence for it.
6. Risks and dependencies.
7. Next concrete actions.
8. Exact sections of this file or other project documents that need updating.

Only update the master context after separating confirmed facts from suggestions. Keep dated history rather than silently overwriting important decisions.


## Project Status & Scope Disclaimer — Critical

**The project is still in its early research and exploration phase. Nothing in the current proposal, architecture, technical design, or implementation plan should be considered final or permanently approved.**

We are still at the beginning of our work with the academic supervisor. The current proposal and all previously discussed technical decisions represent preliminary ideas, working assumptions, and an initial conceptual direction — not a finalized project specification.

The supervisor may request changes at any time, and substantial parts of the project may be modified, replaced, reduced, expanded, or completely removed as the research progresses.

Our current priority is to conduct two surveys:

1. **Industrial Survey:** Investigate existing ERP platforms, their native AI capabilities, limitations, integration mechanisms, and potential opportunities for our project.
    
2. **Scientific Research Survey:** Review relevant scientific literature, identify the current state of the art, understand existing solutions, and discover meaningful research gaps.
    

Only after these surveys and further discussions with the supervisor should we begin treating the project's scope, architecture, research contributions, and technical choices as more stable decisions.

### Mandatory Guidelines for the AI Assistant

- Never assume that a previously discussed idea or technical decision is final or supervisor-approved.
    
- Never treat the current proposal as an immutable specification.
    
- Do not present provisional components — such as the number of ML models, AI agents, RAG architecture, GNN, Neuro-Symbolic AI, or specific ERP modules — as confirmed requirements.
    
- Always distinguish between:
    
    - **Confirmed:** Explicitly approved or established.
        
    - **Proposed:** Suggested ideas that are still under consideration.
        
    - **Under Research:** Topics currently being investigated.
        
    - **Open / Undecided:** Decisions that have not yet been made.
        
- Be willing to challenge, revise, or discard previous architectural and technical decisions when new research or supervisor feedback justifies doing so.
    
- Do not force new findings to fit the existing proposal. The proposal itself must evolve according to the research findings.
    
- Prioritize academic validity, practical feasibility, meaningful research contributions, and alignment with the supervisor's direction over preserving previously discussed ideas.
    

**Core principle: We are researching and defining the project, not merely implementing an already finalized design. The current project structure is a starting point, not a commitment.**