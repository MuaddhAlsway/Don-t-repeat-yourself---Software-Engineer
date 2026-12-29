# DRS-D01 — Database modeling and persistence

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any persistent application data store.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A09 — Data flow and system modeling](../02-ARCHITECTURE/DRS-A09-data-flow-and-system-modeling.md)
- [D02 — Data integrity and concurrency](../06-DATA-SEARCH/DRS-D02-data-integrity-and-concurrency.md)
- [D03 — Migrations and schema evolution](../06-DATA-SEARCH/DRS-D03-migrations-and-schema-evolution.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **D01.01** — Choose datastore based on querying, consistency and operational needs.
- [ ] **D01.02** — Define entities, identifiers, relationships, constraints and ownership.
- [ ] **D01.03** — Specify required fields, defaults and uniqueness.
- [ ] **D01.04** — Design read/write access paths with data minimization.
- [ ] **D01.05** — Document schema or collections and relationship semantics.
- [ ] **D01.06** — Use deterministic seed fixtures separate from real data.

## 04 — Verification and acceptance checklist

- [ ] **D01.V01** — Test CRUD and constraint violations.
- [ ] **D01.V02** — Review model against use cases and access patterns.
- [ ] **D01.V03** — Confirm seed data is isolated and repeatable.
- [ ] **D01.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **D01.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not select a database solely because it is a preferred technology.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
