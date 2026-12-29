# DRS-A08 — Multi-tenant architecture

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Systems serving distinct customer organizations or isolation domains.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)
- [D01 — Database modeling and persistence](../06-DATA-SEARCH/DRS-D01-database-modeling-and-persistence.md)
- [D05 — Caching and invalidation](../06-DATA-SEARCH/DRS-D05-caching-and-invalidation.md)
- [S05 — Audit trail](../03-SECURITY-IDENTITY/DRS-S05-audit-trail.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **A08.01** — Define tenant identity, membership and lifecycle.
- [ ] **A08.02** — Choose isolation model and document tradeoffs.
- [ ] **A08.03** — Propagate validated tenant context across services, storage and tasks.
- [ ] **A08.04** — Separate tenant-scoped config, quotas, cache/storage keys and admin actions.
- [ ] **A08.05** — Design tenant onboarding, export, offboarding and migrations.
- [ ] **A08.06** — Apply authorization standard to every tenant-owned operation.

## 04 — Verification and acceptance checklist

- [ ] **A08.V01** — Exercise two tenants with matching resource identifiers.
- [ ] **A08.V02** — Verify list, search, cache, jobs and administrative isolation.
- [ ] **A08.V03** — Test lifecycle transitions and export scope.
- [ ] **A08.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **A08.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not trust tenant IDs supplied by clients without authorization.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
