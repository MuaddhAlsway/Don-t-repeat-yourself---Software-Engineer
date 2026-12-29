# DRS-F01 — Frontend architecture

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any browser or client UI.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A02 — Modularity and layered design](../02-ARCHITECTURE/DRS-A02-modularity-and-layered-design.md)
- [F03 — Navigation and interaction states](../04-FRONTEND-EXPERIENCE/DRS-F03-navigation-and-interaction-states.md)
- [M10 — Error handling](../01-MUST-APPLY/DRS-M10-error-handling.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **F01.01** — Organize routes, features, reusable components and services using existing stack conventions.
- [ ] **F01.02** — Define component and application state ownership.
- [ ] **F01.03** — Separate network access and view composition where beneficial.
- [ ] **F01.04** — Handle protected routing and render lifecycle predictably.
- [ ] **F01.05** — Use stable keys, clean effect lifecycles and avoid unnecessary global state.
- [ ] **F01.06** — Keep UI behavior testable without real external services.

## 04 — Verification and acceptance checklist

- [ ] **F01.V01** — Trace a user journey through route, state and service boundaries.
- [ ] **F01.V02** — Run frontend build and component tests.
- [ ] **F01.V03** — Inspect for stale state, effect leaks and route failures.
- [ ] **F01.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **F01.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not force a new framework or state library on an established project.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
