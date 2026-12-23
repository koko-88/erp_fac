# PRD V2 / Modules V2 — Change Log and Requirements Handoff

**Date:** 23 December 2026  
**Original baseline:** `koko-88/erp_fac`, main snapshot `0d26eaa60d8ea2a204657995d44df7203983c542`.  
**Deliverables:** [prd_v2.md](prd_v2.md), [modules_v2.md](modules_v2.md), this change log.  
**Readiness:** **Ready for requirements review and conditional design handoff.** This is not approved product scope, implementation evidence, executed acceptance testing, or final architecture. No GitHub push, modification of V1, or change to the original source corpus was made.

## 1. What changed

| Area | V1 → V2 |
|---|---|
| System Overview & Scope | Condensed the original detailed extraction into a working scope and clear system boundary; explicitly separate native ERP, AI decision support and shared controls; preserve original scope questions. |
| Functional Requirements | Reclassified all 39 FRs, decomposed broad requirements by the eight primary business domains, moved shared data/security/integration/quality and research or validation into their correct types. V2 has 67 canonical records, **not 67 committed functional features**. No original FR discarded. |
| Non-functional requirements | Dispositioned all 23 NFR-like statements. Preserved actual security/quality requirements, separated platform/academic/project constraints and evaluation. No invented targets. |
| Use Cases | Exactly eight principal module entry-point scenarios with goals, proposed actor responsibilities, triggers, native and AI features, concise 4–5-step main flow and expected outcome. Minor preconditions/fallback/handoff context for clarity; no detailed UI/API/permissions matrix. |
| Acceptance Criteria | 67 linked proposed verifications: 57 planned and 10 explicitly blocked. None executed. Defined observable state/output and negative checks instead of unsupported performance thresholds. |
| Traceability | All original FR and NFR IDs, original status and source, disposition and revised ID(s) retained; V2 catalog links back to original IDs, module relationships, main use case and AC. All 25 survey candidate UCs crosswalked, not mistaken for the eight main UCs. |
| Modules | Preserved source detail in the three original buckets; supplemented initial native capability documentation for all modules including HR, Warehouse and Logistics, with direct official Odoo sources. Added a canonical main UC link and primary / consumer requirement map for every domain. |
| Reuse and gap | Earlier external research and fit-gap analysis inform reuse/customize/extend/research/defer recommendations, not newly approved requirements, novelty claims, libraries or third-party procurement. |
| Open decisions | Consolidated OQ-01–15, environment, data, policies, scope, research and validation gates. Remaining V1 ambiguities and survey evidence remain explicitly referenced. |

The original PRD is a detailed extraction and remains the evidence archive. V2 deliberately uses a smaller working specification with cross-references to the original evidence (PRD §10.2) rather than duplicating its entire historical survey, architecture, college and deliverables sections. Retain `prd.md`, `modules.md`, `all_done/` and the two existing research documents alongside the V2 files. Relative source links assume these documents share the repository root; if the research documents are not there, copy the existing research files into the root separately. Their source authority/status is not changed.

## 2. Review rounds and finding resolution

Four separate review passes were performed by the same author, using distinct review criteria; these are not independent human or supervisor approvals. The original source records and status were rechecked, then the actual final Markdown was parsed for the structural checks. Findings below document problems detected and corrected before handoff, or open gates that must remain visible.

| Finding | Pass / severity | Observed issue | Corrective action / recheck | Final disposition |
|---|---|---|---|---|
| F01 | Source fidelity / High | FR-14/15/20/28/35/39 mix research, strategy and validation with product behavior; NFR list mixes governance, quality and project constraints. | Preserved each original ID and verbatim status in PRD §8; separated nonproduct work in §3.10. Rechecked exact baseline statuses and reverse parents against original. | Resolved |
| F02 | Source fidelity / High | V1 missing native base detail for HR, Warehouse, Logistics; absence could be mistaken for absence in Odoo. | Official Odoo initial features in Modules §§6.1/7.1/8.1; updated summary/open points; distinguished doc evidence from deployment validation. Rechecked no obsolete gap claim. | Resolved; selected environment open |
| F03 | Source fidelity / Medium | Native workflow behavior and fit-gap recommendations could be mistaken for additional approved features. | Added explicit selection-open status, official sources and fit recommendations; retained original AI and customization buckets. No extra standalone HR or Warehouse AI. | Resolved |
| F04 | Workflow / High | Shared Sales/CRM models and Inventory/Warehouse stock could lead to duplicated models or authoritative stock. | One primary canonical ID and consumer relation; MUC-SAL/CRM, INV/WHS use shared results and records, no independent duplicate authority. | Resolved |
| F05 | Workflow / High | Prediction/recommendation or prepared operation might be mistaken for authorized execution. | Explicit sensitive-action approval boundary, native validation and audit relationships in MUCs; no unsupported state when AI unavailable. Exact permissions and approvals left open. | Resolved in spec; operational validation open |
| F06 | Workflow / Medium | Actor roles not confirmed in sources. | Use responsibility descriptions marked proposed, no role catalogue or invented privileges; many roles may overlap. | Resolved |
| F07 | Verification / High | Undefined customer value/payment risk, generic resource allocation, deployment controls, R&D and evaluation cannot have valid success targets yet. | Marked 10 AC records blocked with explicit rationales; financial report fixture separate from undefined KPI validation; planned fixtures do not establish model quality. | Open decision/evidence gates, not omissions |
| F08 | Verification / High | Original validation register includes T-11 with T-05; optional category must not be confused with execution order. | Matched V1 §6.3 and S §9: T-01–06 mandatory, T-10/11/12 optional, T-11 scheduled alongside T-05. No tests claimed. | Resolved; execution open |
| F09 | Traceability / High | Draft generator initially transposed behavior and OQ columns. | Corrected output field mapping; actual-file recheck validates OQ format and behavior content. | Resolved |
| F10 | Traceability / Medium | Compact canonical references and inherited native-gap wording could cause ambiguous linking. | Expanded shorthand references in PRD quality/contracts, corrected source OPS-05 identity, added canonical MUC anchors and updated module summary/open questions. Rechecked IDs/map links and table structure. | Resolved |
| F11 | Traceability / Medium | Need to distinguish source preservation from scope approval and maintain trace across rewritten files. | Verified both original document hashes unchanged, all ID/status dispositions and task coverage on final Markdown; preserved V1 material by explicit section-level crosswalk. | Resolved |
| F12 | Handoff / High | Scientific survey, team/supervisor scope decision, actual configuration, data access/labels and practical tests not completed in evidence. | Preserve OQ and survey open items; communicate conditional readiness only. External reuse dependencies not code/license/compatibility audited. | Open |
 
### Structural and cross-document audit results

The skill's `audit_ledger.py` was executed against two inputs: original baseline extracted from V1 and the ledger parsed from the final V2 Markdown. Results:

- 39 original FRs and 23 original NFRs: all 62 disposition records present; original status checks passed.
- 67 revised canonical records, 67 proposed ACs, reciprocal mappings and references: **0 structural errors**.
- 8 modules, exactly 8 main UCs (one per module); all requested main UC fields verified. All 8 module-to-UC anchors and cross-document requirement-domain lists checked.
- 17 task coverage items (original Definition of Done expanded into checkable rows), 25 earlier survey UCs crosswalked.
- 57 planned ACs, 10 blocked ACs. Structural audit reports 20 open gates (10 blocked requirement records plus their 10 blocked criteria); exit code 2 indicates open gates, **not structural failure**. No acceptance test was executed.
- All original FR/NFR status strings match. Markdown table columns and canonical IDs checked; no dangling V2 requirement references.
- Original hashes: `prd.md` SHA-256 `ca803a7486d7ecec179dd33ec4269f7380dca09600aaa6cd3d62e9b923416aed`; `modules.md` SHA-256 `2f29c6aab0ffd3167112a55a7119764007cb2aa8fd0493416fe2f575299d1814`.

Structural checks establish consistency and coverage, not independent semantic validation or implementation quality. Source-facing workflow/AC review is author review, not business stakeholder sign-off. Official source links were used as documentary evidence, not proof of exact behavior under the team's configuration.

## 3. Next owner handoff

1. Review §§1–3 and the module UC flows with team/supervisor; select actual priorities, first vertical slice and scope/depth before converting candidates to commitments.
2. Confirm Odoo environment and conduct pre-validation and practical T-series tests; clarify shared Inventory/Warehouse/Logistics boundaries and required user permissions.
3. Confirm data access, model target/unit/window, labels, evaluation metrics/thresholds/baselines and policies. Complete industrial/scientific research reviews, and decide if R&D and external reuse are feasible.
4. Confirm precise approval rules, tool rights and document access. Resolve the 10 blocked criteria and remaining OQ/AMB/OI items or explicitly defer them.
5. Proceed to system design, then tech-stack selection and implementation planning. Do not treat the requirements review as product verification or final architecture.

**No remote changes:** the two V2 Markdown files and this change log are new local handoff documents. The team can add them to GitHub after reviewing; preserve original extracts as historical evidence.
