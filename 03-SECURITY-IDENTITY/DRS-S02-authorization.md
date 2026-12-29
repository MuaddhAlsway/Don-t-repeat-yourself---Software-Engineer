# DRS-S02 — Authorization

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any role, privileged action, resource ownership or nonpublic data.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S01 — Authentication](../03-SECURITY-IDENTITY/DRS-S01-authentication.md)
- [A08 — Multi-tenant architecture](../02-ARCHITECTURE/DRS-A08-multi-tenant-architecture.md)
- [S08 — Admin and privileged operations](../03-SECURITY-IDENTITY/DRS-S08-admin-and-privileged-operations.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **S02.01** — Enumerate roles, permissions, resources and policy decisions.
- [ ] **S02.02** — Enforce server-side authorization for every protected operation.
- [ ] **S02.03** — Deny by default and apply least privilege.
- [ ] **S02.04** — Check object ownership for direct resource identifiers.
- [ ] **S02.05** — Enforce checks on list, search, export, mutation and administrative routes.
- [ ] **S02.06** — Prevent role escalation and audit privileged policy changes.

## 04 — Verification and acceptance checklist

- [ ] **S02.V01** — Test permitted and denied roles for each sensitive endpoint.
- [ ] **S02.V02** — Test cross-user object access and ID manipulation.
- [ ] **S02.V03** — Verify UI gating is not the only check.
- [ ] **S02.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **S02.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not trust role, ownership or permission values in unverified client input.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
