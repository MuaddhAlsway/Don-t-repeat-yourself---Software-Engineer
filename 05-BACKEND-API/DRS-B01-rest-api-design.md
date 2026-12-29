# DRS-B01 — REST API design

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

HTTP resource APIs.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [B02 — API contracts and compatibility](../05-BACKEND-API/DRS-B02-api-contracts-and-compatibility.md)
- [M09 — Input validation](../01-MUST-APPLY/DRS-M09-input-validation.md)
- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **B01.01** — Model resource routes and supported operations coherently.
- [ ] **B01.02** — Use appropriate methods, status codes and consistent error contracts.
- [ ] **B01.03** — Implement pagination, filtering and sorting for growing collections.
- [ ] **B01.04** — Document request/response semantics and versioning strategy.
- [ ] **B01.05** — Use stable identifiers and protect sensitive fields in serialization.
- [ ] **B01.06** — Define behavior for missing resources, conflicts and invalid state.

## 04 — Verification and acceptance checklist

- [ ] **B01.V01** — Test successful and failing operations including empty and paginated collections.
- [ ] **B01.V02** — Check methods/status codes and error schema.
- [ ] **B01.V03** — Verify consumers can use documented behavior.
- [ ] **B01.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **B01.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not return entire internal database objects unintentionally.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
