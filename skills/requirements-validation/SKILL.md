---
name: requirements-validation
description: Clarify and trace Graduation Project business needs into testable requirements, domain language, acceptance criteria, and open questions. Use for PRD/module changes, workflow discovery, or validating a proposed feature.
---

# Requirements Validation

## Grounding

1. Read the latest AGENTS.md, prd.md, and relevant sections of modules.md.
2. Separate confirmed owner decisions, proposed requirements, research findings, open questions, and implemented or verified behavior.
3. Cite exact document sections and IDs when available. Treat archived material as historical evidence, not current authority.
4. Do not fill missing business rules with assumptions. Record who can answer each open question.

## Workflow

1. State the business problem, actors, trigger, inputs, outcomes, and failure paths in plain language.
2. Clarify domain terms and distinguish Odoo-native behavior from custom business functionality and AI assistance.
3. Trace each need to a requirement and module. Identify overlaps, conflicts, data ownership, authorization, tenant boundaries, and human approvals.
4. Write acceptance criteria that can be observed and tested. Avoid inventing numerical targets or claiming tests have passed.
5. Record alternatives and trade-offs where the decision is still open.
6. Present unresolved scope and decisions clearly before treating the requirement as approved.

## Guardrails

- Do not modify prd.md or modules.md unless the user explicitly asks.
- Do not turn a candidate model, agent, provider, or workflow into a commitment.
- Keep Odoo authoritative for ERP transactions unless current approved documentation says otherwise.
- Preserve tenant isolation, least privilege, auditability, and human review for consequential actions.
