# DRS-D03 — Migrations and schema evolution

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Persistent schema or stored data changes.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [D01 — Database modeling and persistence](../06-DATA-SEARCH/DRS-D01-database-modeling-and-persistence.md)
- [I02 — Deployment and CD](../08-DEVOPS-INFRASTRUCTURE/DRS-I02-deployment-and-cd.md)
- [O02 — Backups and disaster recovery](../09-OPERATIONS-MAINTENANCE/DRS-O02-backups-and-disaster-recovery.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **D03.01** — Use version-controlled, ordered migration steps.
- [ ] **D03.02** — Plan compatibility between old/new application versions.
- [ ] **D03.03** — Separate safe forward changes from destructive cleanup.
- [ ] **D03.04** — Assess locks, volume, downtime and rollback/restore strategy.
- [ ] **D03.05** — Run migration against isolated representative data.
- [ ] **D03.06** — Document backup and operator approval prerequisites.

## 04 — Verification and acceptance checklist

- [ ] **D03.V01** — Test upgrade from supported prior schema.
- [ ] **D03.V02** — Verify data preservation and rollback/forward recovery.
- [ ] **D03.V03** — Record run command and results from a nonproduction database.
- [ ] **D03.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **D03.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not execute destructive or production migrations without explicit authorization.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
