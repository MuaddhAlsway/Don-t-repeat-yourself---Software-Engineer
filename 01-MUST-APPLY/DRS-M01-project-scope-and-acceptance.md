# DRS-M01 — Project scope and acceptance

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository, including static websites.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A01 — System topology and architecture selection](../02-ARCHITECTURE/DRS-A01-system-topology-and-architecture-selection.md)
- [M12 — Testing and quality assurance](../01-MUST-APPLY/DRS-M12-testing-and-quality-assurance.md)
- [M15 — Build and release acceptance](../01-MUST-APPLY/DRS-M15-build-and-release-acceptance.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M01.01** — Identify project purpose, actors, supported devices, features and explicit exclusions.
- [ ] **M01.02** — Inventory runtime, stack, deployment model, data sources and existing instructions.
- [ ] **M01.03** — Map critical user journeys and expected results to acceptance criteria.
- [ ] **M01.04** — Record known constraints, ownership, risks and assumptions.
- [ ] **M01.05** — Confirm current behavior through a baseline build/test before modifying it.
- [ ] **M01.06** — Identify missing decisions and isolate work that depends on them.

## 04 — Verification and acceptance checklist

- [ ] **M01.V01** — Trace each accepted journey to an observable outcome.
- [ ] **M01.V02** — Record reproducible baseline commands and actual results.
- [ ] **M01.V03** — Show unresolved assumptions and their impact.
- [ ] **M01.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M01.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not invent product requirements or overwrite existing intentions.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
