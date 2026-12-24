---
name: erp-architecture
description: Design or review Graduation Project architecture across Odoo, custom services, AI, data, identity, integration, and managed cloud. Use before committing to a non-trivial design or technology choice.
---

# ERP Architecture

## Grounding

Read current AGENTS.md, prd.md, modules.md, and tech_stack.md. Inspect relevant code and deployment files if they exist. Mark each input as confirmed, proposed, research evidence, or unresolved.

## Workflow

1. Define the business capability, quality needs, data sensitivity, actors, and operational constraints.
2. Map the end-to-end flow: user → identity/authorization → Odoo or custom service → data/AI → response or controlled action → audit.
3. Give each state and responsibility one clear owner. Keep Odoo as the transactional system of record unless an approved decision supersedes it.
4. Compare at least two viable shapes for consequential choices. Show boundaries, contracts, failure handling, and deployment units.
5. Evaluate security, tenant isolation, data governance, reliability, cost exposure, scalability, maintainability, and operational burden.
6. Prefer provider-managed cloud options when consistent with current owner constraints. Verify current compatibility and billing terms before recommending a service.
7. State the recommendation, rationale, trade-offs, assumptions, unresolved decisions, and how the design would be verified.

## Guardrails

- Do not present conceptual diagrams or proposed components as implemented architecture.
- Do not add distributed services, agents, databases, or model techniques without a requirement and evidence that simpler options are insufficient.
- Keep authorization and business rules at trusted service boundaries; an AI suggestion cannot grant permission or silently commit an ERP transaction.
- Do not edit canonical scope documents or make an owner decision on the user's behalf.
