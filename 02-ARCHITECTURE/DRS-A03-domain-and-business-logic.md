# DRS-A03 — Domain and business logic

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Applications with domain rules or state transitions.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A02 — Modularity and layered design](../02-ARCHITECTURE/DRS-A02-modularity-and-layered-design.md)
- [D02 — Data integrity and concurrency](../06-DATA-SEARCH/DRS-D02-data-integrity-and-concurrency.md)
- [M09 — Input validation](../01-MUST-APPLY/DRS-M09-input-validation.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **A03.01** — Identify domain entities, invariants, calculations and lifecycle states.
- [ ] **A03.02** — Centralize authoritative policy in domain/service code.
- [ ] **A03.03** — Model valid transitions and prohibited state changes.
- [ ] **A03.04** — Separate business errors from infrastructure faults.
- [ ] **A03.05** — Handle concurrency-sensitive business actions with appropriate persistence guarantees.
- [ ] **A03.06** — Keep business rules traceable to acceptance criteria.

## 04 — Verification and acceptance checklist

- [ ] **A03.V01** — Test legal and illegal transitions.
- [ ] **A03.V02** — Test edge cases for calculations and invariants.
- [ ] **A03.V03** — Verify alternate entry points enforce the same policy.
- [ ] **A03.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **A03.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not let UI-only rules become the source of truth.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
