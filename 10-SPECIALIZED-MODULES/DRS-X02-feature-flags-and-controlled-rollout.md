# DRS-X02 — Feature flags and controlled rollout

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Progressive release, beta access, operational kill switch or experimentation.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)
- [I02 — Deployment and CD](../08-DEVOPS-INFRASTRUCTURE/DRS-I02-deployment-and-cd.md)
- [M06 — Configuration and environments](../01-MUST-APPLY/DRS-M06-configuration-and-environments.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **X02.01** — Define flag name, owner, scope, safe default and expiry.
- [ ] **X02.02** — Keep protected capability authorization separate.
- [ ] **X02.03** — Control targeting and environment-specific configuration.
- [ ] **X02.04** — Support rollback without inconsistent data or state.
- [ ] **X02.05** — Make changes auditable where sensitive.
- [ ] **X02.06** — Remove obsolete flags after rollout.

## 04 — Verification and acceptance checklist

- [ ] **X02.V01** — Test flag on, off and missing configuration.
- [ ] **X02.V02** — Verify access cannot be granted solely by a flag.
- [ ] **X02.V03** — Check rollback and expiry behavior.
- [ ] **X02.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **X02.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not use feature flags as access control or maintain permanent undocumented flags.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
