# DRS-M03 — Code quality

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M05 — Dependencies and supply chain](../01-MUST-APPLY/DRS-M05-dependencies-and-supply-chain.md)
- [M12 — Testing and quality assurance](../01-MUST-APPLY/DRS-M12-testing-and-quality-assurance.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M03.01** — Identify applicable lint, format, static analysis and type-check commands.
- [ ] **M03.02** — Fix relevant warnings and errors without blanket disable comments.
- [ ] **M03.03** — Prefer clear naming, cohesive functions and meaningful abstractions.
- [ ] **M03.04** — Eliminate real dead code and avoid duplicated business rules.
- [ ] **M03.05** — Use typed contracts or runtime validation where boundary types are unavailable.
- [ ] **M03.06** — Keep changes reviewable and avoid unrelated refactors.

## 04 — Verification and acceptance checklist

- [ ] **M03.V01** — Run lint, format check and type check where supported.
- [ ] **M03.V02** — Review changed code for dead paths and duplication.
- [ ] **M03.V03** — Document tooling unavailable in this repository.
- [ ] **M03.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M03.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not silence checks to make the pipeline green.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
