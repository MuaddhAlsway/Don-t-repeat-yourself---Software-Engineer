# DRS-O02 — Backups and disaster recovery

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Persistent business data, critical configuration or service availability requirements.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [D01 — Database modeling and persistence](../06-DATA-SEARCH/DRS-D01-database-modeling-and-persistence.md)
- [D03 — Migrations and schema evolution](../06-DATA-SEARCH/DRS-D03-migrations-and-schema-evolution.md)
- [I02 — Deployment and CD](../08-DEVOPS-INFRASTRUCTURE/DRS-I02-deployment-and-cd.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **O02.01** — Identify backup scope, owner and retention.
- [ ] **O02.02** — Define recovery point and recovery time targets with stakeholders.
- [ ] **O02.03** — Protect backup access and encryption as needed.
- [ ] **O02.04** — Use consistent backup strategy for required data stores.
- [ ] **O02.05** — Document restore and recovery sequence, including dependencies.
- [ ] **O02.06** — Schedule safe restore drills and record readiness gaps.

## 04 — Verification and acceptance checklist

- [ ] **O02.V01** — Restore representative backup into isolated environment.
- [ ] **O02.V02** — Check integrity and measured recovery time.
- [ ] **O02.V03** — Verify coverage for data/configuration required to recover.
- [ ] **O02.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **O02.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not test restores by overwriting production or claim backups are usable without restoration evidence.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
