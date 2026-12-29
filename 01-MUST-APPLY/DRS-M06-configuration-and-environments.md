# DRS-M06 — Configuration and environments

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M07 — Secrets management](../01-MUST-APPLY/DRS-M07-secrets-management.md)
- [I02 — Deployment and CD](../08-DEVOPS-INFRASTRUCTURE/DRS-I02-deployment-and-cd.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M06.01** — Inventory settings and classify public versus server-only values.
- [ ] **M06.02** — Validate required runtime configuration at startup or build time.
- [ ] **M06.03** — Provide a placeholder-only environment example where environment settings exist.
- [ ] **M06.04** — Separate development, testing, staging and production values as applicable.
- [ ] **M06.05** — Set safe defaults and make environment-specific behavior explicit.
- [ ] **M06.06** — Ensure frontend bundles do not include server-only configuration.

## 04 — Verification and acceptance checklist

- [ ] **M06.V01** — Run with valid and missing required configuration.
- [ ] **M06.V02** — Inspect build artifact for client exposure.
- [ ] **M06.V03** — Document supported environment setup.
- [ ] **M06.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M06.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not silently point local/test workloads at production services.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
