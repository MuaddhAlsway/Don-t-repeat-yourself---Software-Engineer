# DRS-A01 — System topology and architecture selection

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW for all projects

## 01 — Scope and applicability

All projects must document a topology; topology complexity is conditional.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M01 — Project scope and acceptance](../01-MUST-APPLY/DRS-M01-project-scope-and-acceptance.md)
- [A02 — Modularity and layered design](../02-ARCHITECTURE/DRS-A02-modularity-and-layered-design.md)
- [A09 — Data flow and system modeling](../02-ARCHITECTURE/DRS-A09-data-flow-and-system-modeling.md)
- [A05 — Architecture decision records](../02-ARCHITECTURE/DRS-A05-architecture-decision-records.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **A01.01** — Map clients, services, dependencies, storage and trust boundaries.
- [ ] **A01.02** — Choose the simplest architecture satisfying requirements and constraints.
- [ ] **A01.03** — Record architecture style and implications for change, deployment and ownership.
- [ ] **A01.04** — Define boundaries and dependency directions.
- [ ] **A01.05** — Model production and local topology honestly.
- [ ] **A01.06** — Document architectural decisions and alternative tradeoffs.

## 04 — Verification and acceptance checklist

- [ ] **A01.V01** — Produce a topology diagram or text map matching source and runtime.
- [ ] **A01.V02** — Review critical request/data paths.
- [ ] **A01.V03** — Check dependency boundaries against the codebase.
- [ ] **A01.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **A01.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not introduce microservices, Kubernetes or a rewrite solely for perceived sophistication.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
