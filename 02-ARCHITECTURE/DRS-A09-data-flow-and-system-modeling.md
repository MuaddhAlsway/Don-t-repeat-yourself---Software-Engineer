# DRS-A09 — Data flow and system modeling

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Systems handling persistent, transferred or sensitive data.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A03 — Domain and business logic](../02-ARCHITECTURE/DRS-A03-domain-and-business-logic.md)
- [D01 — Database modeling and persistence](../06-DATA-SEARCH/DRS-D01-database-modeling-and-persistence.md)
- [M14 — Privacy and data protection assessment](../01-MUST-APPLY/DRS-M14-privacy-and-data-protection-assessment.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **A09.01** — Map data origin, transformation, storage, consumers and deletion.
- [ ] **A09.02** — Identify system of record for each key entity.
- [ ] **A09.03** — Document data classifications and ownership.
- [ ] **A09.04** — Model important sequences and transactional boundaries.
- [ ] **A09.05** — Identify synchronization and consistency requirements.
- [ ] **A09.06** — Show external integrations and failure paths in diagrams.

## 04 — Verification and acceptance checklist

- [ ] **A09.V01** — Compare model to actual read/write paths.
- [ ] **A09.V02** — Trace critical entities from creation to deletion.
- [ ] **A09.V03** — Review source-of-truth conflicts.
- [ ] **A09.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **A09.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not duplicate authoritative data without synchronization and ownership decisions.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
