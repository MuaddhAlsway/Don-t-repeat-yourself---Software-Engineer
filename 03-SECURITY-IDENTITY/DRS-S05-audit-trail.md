# DRS-S05 — Audit trail

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Sensitive business actions, privileges, financial records or compliance requirements.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)
- [M14 — Privacy and data protection assessment](../01-MUST-APPLY/DRS-M14-privacy-and-data-protection-assessment.md)
- [O01 — Observability and monitoring](../09-OPERATIONS-MAINTENANCE/DRS-O01-observability-and-monitoring.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **S05.01** — Identify auditable actions and required actor/resource/outcome fields.
- [ ] **S05.02** — Record trusted timestamps and correlation identifiers.
- [ ] **S05.03** — Exclude passwords, full tokens and unnecessary personal data.
- [ ] **S05.04** — Make audit records append-oriented and restrict modification/access.
- [ ] **S05.05** — Define retention and query/export rules.
- [ ] **S05.06** — Document detection and review ownership.

## 04 — Verification and acceptance checklist

- [ ] **S05.V01** — Perform a sample privileged action and inspect the audit event.
- [ ] **S05.V02** — Verify unauthorized users cannot modify/read protected records.
- [ ] **S05.V03** — Test failed actions and redaction.
- [ ] **S05.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **S05.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not use ordinary mutable application logs as the sole audit trail when integrity is required.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
