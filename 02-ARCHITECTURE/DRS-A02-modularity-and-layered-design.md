# DRS-A02 — Modularity and layered design

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any project with multiple components or modules.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A01 — System topology and architecture selection](../02-ARCHITECTURE/DRS-A01-system-topology-and-architecture-selection.md)
- [A03 — Domain and business logic](../02-ARCHITECTURE/DRS-A03-domain-and-business-logic.md)
- [F01 — Frontend architecture](../04-FRONTEND-EXPERIENCE/DRS-F01-frontend-architecture.md)
- [B03 — Server execution and service lifecycle](../05-BACKEND-API/DRS-B03-server-execution-and-service-lifecycle.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **A02.01** — Assign clear responsibilities and public interfaces to modules.
- [ ] **A02.02** — Keep domain rules separate from transport, rendering and persistence details where useful.
- [ ] **A02.03** — Prevent inappropriate circular dependencies and upward imports.
- [ ] **A02.04** — Use dependency injection or adapters only where they improve seams.
- [ ] **A02.05** — Keep shared code small and genuinely cross-cutting.
- [ ] **A02.06** — Define module ownership, test seams and stable interfaces.

## 04 — Verification and acceptance checklist

- [ ] **A02.V01** — Inspect dependency/import graph for violations.
- [ ] **A02.V02** — Test a core module in isolation.
- [ ] **A02.V03** — Confirm a change in transport or storage need not rewrite unrelated domain code.
- [ ] **A02.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **A02.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Avoid artificial layering or one giant shared utility module.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
