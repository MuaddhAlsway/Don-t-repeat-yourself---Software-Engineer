# DRS-I01 — CI quality gates

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Projects with ongoing versioned changes or automated hosting pipelines.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M03 — Code quality](../01-MUST-APPLY/DRS-M03-code-quality.md)
- [M05 — Dependencies and supply chain](../01-MUST-APPLY/DRS-M05-dependencies-and-supply-chain.md)
- [M12 — Testing and quality assurance](../01-MUST-APPLY/DRS-M12-testing-and-quality-assurance.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **I01.01** — Discover existing CI and build scripts.
- [ ] **I01.02** — Run deterministic install and required static checks.
- [ ] **I01.03** — Run relevant tests, build and security checks.
- [ ] **I01.04** — Keep credentials scoped and prevent untrusted builds accessing production secrets.
- [ ] **I01.05** — Report failures and keep build artifacts traceable to commits.
- [ ] **I01.06** — Define merge/release gate ownership.

## 04 — Verification and acceptance checklist

- [ ] **I01.V01** — Validate CI config syntax and run equivalent local commands.
- [ ] **I01.V02** — Verify pipeline result when authorized platform access exists.
- [ ] **I01.V03** — Check failure blocks intended gate or record configuration requiring review.
- [ ] **I01.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **I01.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not mark an unexecuted CI pipeline as passing.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
