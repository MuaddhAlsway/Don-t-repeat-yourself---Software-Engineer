# DRS-M14 — Privacy and data protection assessment

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository; data-handling controls apply when data is collected.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [D07 — Data retention and lifecycle](../06-DATA-SEARCH/DRS-D07-data-retention-and-lifecycle.md)
- [S05 — Audit trail](../03-SECURITY-IDENTITY/DRS-S05-audit-trail.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M14.01** — Inventory personal and sensitive data including analytics, logs and third-party transfers.
- [ ] **M14.02** — Minimize collected fields and access.
- [ ] **M14.03** — Record processing purpose, retention and deletion responsibility.
- [ ] **M14.04** — Provide transparency and consent controls where applicable.
- [ ] **M14.05** — Identify applicable jurisdictional and contractual review needs.
- [ ] **M14.06** — Escalate unresolved legal questions to the responsible owner rather than assert compliance.

## 04 — Verification and acceptance checklist

- [ ] **M14.V01** — Review data paths and storage destinations.
- [ ] **M14.V02** — Test configured privacy controls and deletion paths where applicable.
- [ ] **M14.V03** — Record gaps requiring stakeholder/legal review.
- [ ] **M14.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M14.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not claim legal certification or copy unnecessary personal data into test fixtures.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
