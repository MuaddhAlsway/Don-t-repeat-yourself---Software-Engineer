# DRS-M09 — Input validation

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every project that handles input; otherwise demonstrate no untrusted entry points.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)
- [B01 — REST API design](../05-BACKEND-API/DRS-B01-rest-api-design.md)
- [F08 — Forms and accessible data entry](../04-FRONTEND-EXPERIENCE/DRS-F08-forms-and-accessible-data-entry.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M09.01** — Enumerate browser, API, file, webhook and configuration input boundaries.
- [ ] **M09.02** — Validate type, shape, size, allowed values and required fields before side effects.
- [ ] **M09.03** — Enforce trusted-side validation for protected operations.
- [ ] **M09.04** — Normalize only where domain semantics permit it.
- [ ] **M09.05** — Use context-appropriate escaping rather than universal string stripping.
- [ ] **M09.06** — Return actionable validation feedback without disclosing internals.

## 04 — Verification and acceptance checklist

- [ ] **M09.V01** — Test valid, absent, malformed, oversized and boundary inputs.
- [ ] **M09.V02** — Confirm invalid requests cannot alter state.
- [ ] **M09.V03** — Verify user-visible field errors in relevant flows.
- [ ] **M09.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M09.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not rely only on client-side validation or use regex as a universal sanitizer.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
