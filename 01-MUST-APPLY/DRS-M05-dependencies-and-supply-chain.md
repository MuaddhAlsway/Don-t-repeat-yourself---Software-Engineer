# DRS-M05 — Dependencies and supply chain

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository; static zero-dependency projects explicitly document that fact.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M07 — Secrets management](../01-MUST-APPLY/DRS-M07-secrets-management.md)
- [S07 — Security verification and threat assessment](../03-SECURITY-IDENTITY/DRS-S07-security-verification-and-threat-assessment.md)
- [I01 — CI quality gates](../08-DEVOPS-INFRASTRUCTURE/DRS-I01-ci-quality-gates.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M05.01** — Inventory runtime and development dependencies.
- [ ] **M05.02** — Use the existing lockfile and package manager.
- [ ] **M05.03** — Check supported versions and known advisories with available tooling.
- [ ] **M05.04** — Evaluate provenance, licensing and necessity of new packages.
- [ ] **M05.05** — Keep updates compatible and remove unnecessary packages safely.
- [ ] **M05.06** — Document unresolved vulnerabilities, compensating controls and upgrade paths.

## 04 — Verification and acceptance checklist

- [ ] **M05.V01** — Perform reproducible install if permitted.
- [ ] **M05.V02** — Run dependency audit and review findings.
- [ ] **M05.V03** — Build and test after dependency changes.
- [ ] **M05.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M05.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not introduce a dependency or upgrade major versions simply to satisfy a checklist.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
