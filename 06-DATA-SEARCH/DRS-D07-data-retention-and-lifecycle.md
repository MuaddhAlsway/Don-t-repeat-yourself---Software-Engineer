# DRS-D07 — Data retention and lifecycle

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Systems storing business, user, analytics or temporary data.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M14 — Privacy and data protection assessment](../01-MUST-APPLY/DRS-M14-privacy-and-data-protection-assessment.md)
- [D01 — Database modeling and persistence](../06-DATA-SEARCH/DRS-D01-database-modeling-and-persistence.md)
- [O02 — Backups and disaster recovery](../09-OPERATIONS-MAINTENANCE/DRS-O02-backups-and-disaster-recovery.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **D07.01** — Classify record categories, owners and retention periods.
- [ ] **D07.02** — Define archive, deletion, anonymization and restore semantics.
- [ ] **D07.03** — Apply retention to derived stores, indexes, caches and backups as relevant.
- [ ] **D07.04** — Handle legal holds or owner-approved exceptions.
- [ ] **D07.05** — Provide scoped user/admin deletion and export where required.
- [ ] **D07.06** — Verify lifecycle jobs and deletion reporting without retaining unnecessary identifiers.

## 04 — Verification and acceptance checklist

- [ ] **D07.V01** — Test representative retention expiry and deletion on isolated data.
- [ ] **D07.V02** — Verify related records and derived stores are handled.
- [ ] **D07.V03** — Check authorization and audit of lifecycle operations.
- [ ] **D07.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **D07.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not delete production records or declare irreversible deletion without an approved policy.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
