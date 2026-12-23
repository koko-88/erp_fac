# AI-Native ERP — Requirements Engineering & Handoff Report

**Project:** AI Decision Intelligence Layer for Odoo ERP — Graduation Project  
**Institution:** Faculty of Computing and Data Science, Alexandria University (2026–2027)  
**Date:** 23 December 2026  
**Baseline:** `koko-88/erp_fac`, main snapshot `0d26eaa60d8ea2a204657995d44df7203983c542`  
**Deliverable status:** Documentation complete for team requirements review and conditional system-design handoff; product scope and implementation are not yet approved.

## 1. Purpose and assignment

The project proposes an AI and decision-intelligence layer on top of an existing ERP, with Odoo as the initial transactional system of record. The assignment was to turn the original research and extracted requirements into an organized, traceable working specification, without prematurely selecting architecture or implementation technologies.

The agreed deliverables were an updated PRD, an updated module breakdown, and a change log. Before writing them, additional market/open-source research and a reuse and gap analysis were conducted to avoid rebuilding capabilities that already exist.

The task covered system overview and scope, classified requirements, essential non-functional requirements, one principal use case per module, acceptance criteria, source traceability, and native Odoo documentation for all eight module domains. It did not require a complete feature catalog, detailed permission/approval matrices, endpoint-by-endpoint design, a final architecture, numerical KPIs, or a selected tech stack.

## 2. Work completed

| Stage | Work performed | Result / evidence |
|---|---|---|
| 1. Source analysis | Reviewed the downloaded GitHub snapshot, the original PRD, module breakdown, and the `all_done/` source corpus. Distinguished proposal content, survey findings, research objectives, academic constraints, and unresolved issues. | Baseline established; original source IDs and statuses preserved. |
| 2. External research | Compared existing AI-enabled ERP capabilities, independent decision-intelligence products, and publicly documented repositories. | [ERP_AI_External_Research.md](ERP_AI_External_Research.md) |
| 3. Reuse and gap analysis | Mapped existing solutions to project requirements; assessed reuse, customization, extensions, proposed research, and remaining gaps. | [Reuse_and_Gap_Analysis.md](Reuse_and_Gap_Analysis.md), 55 grouped capability rows. |
| 4. Requirements classification | Classified 39 original FRs and 23 NFR-like statements; decomposed compound items, separated business behavior from supporting controls and non-product activities, and mapped each original record to its disposition. | [prd_v2.md](prd_v2.md), §§3, 5, 8. |
| 5. Module documentation | Updated all eight modules; separated native Odoo, AI solutions, and project customization; supplemented HR, Warehouse, and Logistics using official sources. | [modules_v2.md](modules_v2.md), §§1–8. |
| 6. Use case development | Defined one principal workflow per module with goal, actor, trigger, native and AI capabilities, main flow and expected outcome. | PRD §6; module links in §§1.5–8.5. |
| 7. Acceptance and traceability | Added source-linked verification proposals, preserved original statuses and established bidirectional mappings. | PRD §§7–8. |
| 8. Quality assurance | Performed four author review passes, corrected findings, and ran a structural audit using the original baseline and records extracted from the final Markdown. | [CHANGELOG.md](CHANGELOG.md), §2. |
| 9. Handoff | Recorded task coverage, unresolved gates and recommended actions for the next owner. | PRD §§9–11 and CHANGELOG §3. |

## 3. Reuse and gap analysis — findings that informed the PRD

The additional research supplemented, rather than replaced, the original Industrial Survey (six ERP platforms, 50 criteria and 25 candidate use cases). It examined examples such as Intuendi and frePPLe for Odoo-linked planning, C3 AI for inventory optimization, Celonis and Palantir for process and business-object context, and Odoo, SAP, Oracle and Dynamics for native or ecosystem AI and governance patterns. The research documents contain the actual source URLs, vendor limitations, and repository candidates.

The 55 grouped fit-gap rows comprise eight native module groups, 31 AI/decision/research groups, and 16 shared engineering/governance/evaluation groups.

| Primary recommendation | Groups |
|---|---:|
| Reuse | 9 |
| Customize | 18 |
| Extend | 17 |
| Build | 1 |
| Research | 3 |
| TBD (decision pending) | 7 |
| **Total** | **55** |

These are recommendations for triage, not approved implementation commitments. The key conclusions were:

- Reuse the ERP transactional base wherever feasible rather than recreating it.
- Evaluate the selected AI additions against actual native and external baselines. Forecasting, general ERP agents, explainability, and governed execution already have industrial precedents; their existence alone does not establish novelty.
- Keep one canonical shared behavior where several modules consume the same model or data. Eight module domains do not imply eight dedicated agents or ML models.
- Treat GNN, neuro-symbolic AI and optional fine-tuning as experimental directions, pending data and scientific evidence.
- Consider Inventory–Procurement replenishment as a possible first vertical slice. Sales–CRM retention and Procurement/Finance anomaly review are alternatives. The team has not selected a slice.
- Verify licensing, compatibility, supported interfaces, data protections and actual operation before adopting any third-party code. No external repository was installed or tested during this work.

Reference: Reuse and Gap Analysis §§3–6 and External Research §§2–7.

## 4. Revised requirements and module specification

### 4.1 Requirements classification

V2 contains **67 canonical records** derived from the baseline. The count is not 67 approved functional features. Records include native workflow behavior, AI functions, shared security and governance, data/integration, operational quality, and non-product research, evaluation and validation activities.

Examples of the classification correction:

| Original concept | Correct treatment |
|---|---|
| Demand forecast / churn prediction | Candidate functional behavior |
| RBAC / human approval | Security and governance controls |
| Model versioning / monitoring | Operational requirements |
| GNN and neuro-symbolic research | Research objectives rather than product functionality |
| Odoo practical validation | Validation activity rather than a product feature |

Each revised record has a canonical ID, parent requirement(s), classification, primary domain and consumers, candidate behavior, status, source and fit recommendation, open decision reference, and acceptance criterion. Source status is preserved; a source-derived refinement is not silent approval.

### 4.2 Module requirements and workflows

Each module document section contains the native Odoo basis, sourced AI solutions, sourced customization features, open points, and its canonical requirements and main-use-case mapping. The eight scenarios are the principal module entry points; they do not replace the historical survey's 25 candidate UCs.

| Module | Principal use case | PRD requirements / workflow | Modules section |
|---|---|---|---|
| Sales | Review demand and process a sales order | §3.1 / §6.1 MUC-SAL | §1 |
| CRM | Review customer relationship and plan retention | §3.2 / §6.2 MUC-CRM | §2 |
| Inventory | Review stock and prepare replenishment | §3.3 / §6.3 MUC-INV | §3 |
| Procurement | Evaluate suppliers and prepare a purchase order | §3.4 / §6.4 MUC-PUR | §4 |
| Finance | Review an invoice and payment risk/anomaly | §3.5 / §6.5 MUC-FIN | §5 |
| HR | Review employee information and authorized HR policy | §3.6 / §6.6 MUC-HR | §6 |
| Warehouse | Review and validate warehouse stock movement | §3.7 / §6.7 MUC-WHS | §7 |
| Logistics | Review and schedule an outbound delivery | §3.8 / §6.8 MUC-LOG | §8 |

Native documentation was supplemented for HR, Warehouse and Logistics in Modules §§6.1, 7.1, 8.1; official evidence is also indexed in PRD §10.1. This is documentation of the initial native base, not a promise to implement every native feature or evidence that the chosen deployment supports it. HR and Warehouse were not assigned invented standalone prediction models. Logistics retains sourced planning/agent candidates; the exact module boundaries, installed applications and roles remain open.

### 4.3 Example of end-to-end traceability

The original **FR-07 (Inventory Stockout Risk)** was refined into V2-INV-03 (prediction) and V2-INV-04 (derived decision support). V2-INV-03 is linked to Inventory, its related consuming domains, MUC-INV and AC-INV-03. The proposed criterion checks that a valid fixture produces a product/scope-linked probability between 0 and 1, and that insufficient data produces an unavailable result rather than an invented zero-risk score. Statistical quality and business thresholds remain subject to evaluation decisions.

See PRD §§3.3, 6.3, 7, 8.1 and 8.3; Modules §3.5.

## 5. Delivery checklist — original colleague request

All 17 checklist items are covered at the documentation level.

| # | Original task item | File and section | Result |
|---:|---|---|---|
| 1 | Project overview and scope clear | PRD §§1–2 | Covered |
| 2 | FRs classified and linked to sources | PRD §§3, 8.1 | Covered |
| 3 | Essential NFRs without invented targets | PRD §§5, 8.2 | Covered; targets open |
| 4 | One main use case per module | PRD §6.1–6.8 | 8/8 |
| 5 | Acceptance criteria for verifiable requirements | PRD §7 | Covered; 10 blocked |
| 6 | Requirement–module–use case traceability | PRD §8 | Covered |
| 7 | All eight modules present | Modules §§1–8 | 8/8 |
| 8 | Native Odoo base for all modules | Modules §§1.1–8.1 | Covered |
| 9 | HR, Warehouse, Logistics externally documented | Modules §§6.1, 7.1, 8.1; PRD §10.1 | Covered |
| 10 | AI solutions only where sourced | Modules §0.2 and §§1.2–8.2 | Covered |
| 11 | Customization features only where sourced | Modules §0.3 and §§1.3–8.3 | Covered |
| 12 | Each module linked to its main UC | Modules §§1.5–8.5; PRD §6 | Covered |
| 13 | No native/project-scope confusion | PRD §§2–3; Modules §§1–8 | Distinctions documented |
| 14 | Each requirement has a source or label | PRD §§3, 8, 10 | Covered |
| 15 | No silently invented requirements | PRD §§3, 8; CHANGELOG §2 | Source status and proposals labeled |
| 16 | Cross-document consistency | PRD §11; CHANGELOG §2 | Reviewed; structural checks passed |
| 17 | Unknowns explicitly identified | PRD §9; Modules §§1.4–8.4 and §10; CHANGELOG §3 | Open points documented |

The use cases use concise 4–5-step main flows. Proposed responsibility labels are not an approved role or permission matrix. Detailed exceptions, API methods for each step, complete architecture, tech-stack selection, numeric KPIs and exhaustive Odoo catalogs remain outside this task.

## 6. Quality assurance and results

Four separate author review passes checked source fidelity, workflow/ownership, acceptance and decision gates, and cross-document traceability/handoff. Examples of issues addressed include research misclassified as functional behavior; missing native documentation in three modules; duplicate ownership of shared models or stock; AI recommendation confused with execution; unconfirmed actors; and ambiguous cross-references.

The final-document parser and the ERP Requirements & PRD skill's structural audit were run on the original baseline and the actual final Markdown, not only on an intermediate draft.

| Metric | Result |
|---|---:|
| Original FR dispositions preserved | 39/39 |
| Original NFR dispositions preserved | 23/23 |
| Total original disposition records | 62/62 |
| Revised canonical records | 67 |
| Proposed acceptance criteria | 67 |
| Planned / blocked acceptance criteria | 57 / 10 |
| Main module use cases | 8/8 |
| Historical survey UC crosswalk | 25/25 |
| Documentation checklist coverage | 17/17 |
| Structural audit errors | 0 |
| Acceptance tests executed | 0 |

The audit reported 20 open gates (the ten blocked requirement records and their ten linked criteria), not 20 separate missing requirements. All original requirement/status mappings, canonical IDs, module-to-UC anchors and required main-use-case fields were checked. Original PRD and Modules hashes were unchanged.

**Interpretation:** the documentation passed structural checks, and source-facing content was reviewed by the author. This is not independent stakeholder or supervisor approval, verification of the actual Odoo installation, a passed acceptance test, or proof of model performance. See CHANGELOG §2 for the detailed finding ledger and original-file hashes.

## 7. What remains before implementation

| Decision / evidence required | Suggested next action | PRD reference |
|---|---|---|
| Scope and first vertical slice | Team/supervisor confirm required workflows, selected AI functions and module depth. | OQ-07, OQ-11, OQ-15 |
| Odoo target and practical evidence | Choose version, edition, hosting and API path; conduct the required practical checks. | OQ-05, OQ-06 |
| Data and model definitions | Verify authorized records, history, labels, target, unit, prediction window and baseline. | OQ-02–04, OQ-08, OQ-13–14 |
| Governance | Define effective user/tool permissions, protected fields, approval policy and document access. | OQ-10, OQ-12–13 |
| Reuse and research | Assess pinned versions, licenses, security, compatibility and scientific feasibility. | D-V2-03–04 |
| System design | Decide service boundaries and architecture after scope/feasibility review; then select technologies. | OQ-09 |

Resolve or explicitly defer the ten blocked acceptance criteria; no numeric thresholds should be assumed without evidence. The industrial and scientific review, real data validation, integration tests and final priorities are not completed by this document.

## 8. Deliverables and reading order

| File | Role | Suggested reader action |
|---|---|---|
| [ERP_AI_External_Research.md](ERP_AI_External_Research.md) | Targeted external comparator and repository research | Read to understand existing solutions and evidence limits. |
| [Reuse_and_Gap_Analysis.md](Reuse_and_Gap_Analysis.md) | Fit-gap and candidate dispositions | Review proposed reuse and first-slice recommendations. |
| [prd_v2.md](prd_v2.md) | Canonical working product specification | Start with §§1–3, then §§6–9; use §11 for task coverage. |
| [modules_v2.md](modules_v2.md) | Domain-specific capability and requirement map | Read the relevant module, starting with native scope and UC mapping. |
| [CHANGELOG.md](CHANGELOG.md) | Changes, audit findings and next-owner handoff | Review limitations and follow-up actions. |
| [HANDOFF_SUMMARY.md](HANDOFF_SUMMARY.md) | Brief summary of completed work | Start here for a quick team handoff. |

Keep the original `prd.md`, `modules.md`, and `all_done/` alongside the new documents; V2 intentionally references detailed historical evidence instead of reproducing it in full. Relative links assume the reports are placed together at the repository root. The original repository files were not modified or pushed. This report summarizes the completed requirements task; it does not introduce new requirements or select a technology.

**Final verdict:** Ready for teammate requirements review and conditional system-design handoff. Final scope, data feasibility, technology decisions and execution evidence remain open.
