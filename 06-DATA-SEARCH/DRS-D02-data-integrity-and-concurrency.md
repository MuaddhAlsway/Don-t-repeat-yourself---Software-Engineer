# DRS-D02 — Data integrity and concurrency

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Mutable persistent data or concurrent operations.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A03 — Domain and business logic](../02-ARCHITECTURE/DRS-A03-domain-and-business-logic.md)
- [D01 — Database modeling and persistence](../06-DATA-SEARCH/DRS-D01-database-modeling-and-persistence.md)
- [M11 — Reliability baseline](../01-MUST-APPLY/DRS-M11-reliability-baseline.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **D02.01** — Identify invariants requiring atomic updates.
- [ ] **D02.02** — Apply appropriate transactions, constraints and optimistic/pessimistic concurrency.
- [ ] **D02.03** — Define behavior for simultaneous updates, duplicate operations and conflicts.
- [ ] **D02.04** — Avoid inconsistent multi-step writes.
- [ ] **D02.05** — Handle rollback and transactional error paths.
- [ ] **D02.06** — Document consistency assumptions and cross-store boundaries.

## 04 — Verification and acceptance checklist

- [ ] **D02.V01** — Test concurrent writes and uniqueness conflicts.
- [ ] **D02.V02** — Inject a failure mid-operation and verify integrity.
- [ ] **D02.V03** — Test idempotent retry where required.
- [ ] **D02.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **D02.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not use read-then-write checks alone when concurrent updates can violate invariants.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
