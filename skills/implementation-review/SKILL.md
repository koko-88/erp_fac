---
name: implementation-review
description: Review a proposed or implemented Graduation Project change against its requirements, architecture, security, and observable behavior. Use for code review, design review, or a claim that a feature is complete.
---

# Implementation Review

## Review sequence

1. Read the current requirement/spec and identify the exact change boundary.
2. Inspect the real diff and relevant callers, data models, permissions, integrations, and deployment configuration.
3. Check functional behavior against acceptance criteria and review failure paths, duplicate/retry behavior, tenant isolation, audit trail, and authorization.
4. Check whether the change preserves separation between Odoo core, custom Odoo addons, AI services, data jobs, and presentation.
5. Verify only what can be observed in the available artifact. Distinguish code inspection from tests actually run and from production validation.
6. Report findings by severity with file/line references and concrete impact. Then list verified behavior, checks run, and remaining uncertainty.

## Guardrails

- Do not claim a feature is implemented or tested without direct evidence.
- Do not expand the task into broad refactoring without a requirement.
- Do not run tests unless the user asks to test or verify, except when the user explicitly requests an implementation workflow that requires checks.
- Do not modify files or submit changes unless the user authorized the change.
- Treat AI-generated explanations and recommendations as derived outputs, not authoritative ERP facts.
