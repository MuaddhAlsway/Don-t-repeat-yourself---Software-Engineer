# DRS-M02 — Repository structure

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A02 — Modularity and layered design](../02-ARCHITECTURE/DRS-A02-modularity-and-layered-design.md)
- [M03 — Code quality](../01-MUST-APPLY/DRS-M03-code-quality.md)
- [M13 — Documentation and handover](../01-MUST-APPLY/DRS-M13-documentation-and-handover.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M02.01** — Respect the existing language and framework conventions.
- [ ] **M02.02** — Make source, test, public assets, configuration and documentation boundaries discoverable.
- [ ] **M02.03** — Use consistent file and symbol naming and stable import boundaries.
- [ ] **M02.04** — Separate generated assets and build artifacts from maintained sources.
- [ ] **M02.05** — Remove only demonstrably unused files with dependency evidence.
- [ ] **M02.06** — Keep entry points and local setup discoverable.

## 04 — Verification and acceptance checklist

- [ ] **M02.V01** — Run the existing build and import resolution.
- [ ] **M02.V02** — Check structure against documented conventions.
- [ ] **M02.V03** — Confirm deleted files have no references and regressions.
- [ ] **M02.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M02.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not reorganize a functioning codebase solely to impose a preferred folder tree.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
