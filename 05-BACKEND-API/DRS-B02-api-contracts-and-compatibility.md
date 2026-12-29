# DRS-B02 — API contracts and compatibility

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Public or independently consumed APIs, including non-REST interfaces.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A04 — System interfaces and dependency contracts](../02-ARCHITECTURE/DRS-A04-system-interfaces-and-dependency-contracts.md)
- [B01 — REST API design](../05-BACKEND-API/DRS-B01-rest-api-design.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **B02.01** — Maintain an API schema or equivalent machine-readable contract when suitable.
- [ ] **B02.02** — Specify required/optional fields, types and errors.
- [ ] **B02.03** — Document authentication and permission requirements per operation.
- [ ] **B02.04** — Validate contract against actual implementation.
- [ ] **B02.05** — Identify breaking changes and version/deprecation strategy.
- [ ] **B02.06** — Provide realistic sanitized examples and integration notes.

## 04 — Verification and acceptance checklist

- [ ] **B02.V01** — Validate representative responses against contract.
- [ ] **B02.V02** — Run contract or consumer tests where available.
- [ ] **B02.V03** — Review compatibility diff for changed endpoints.
- [ ] **B02.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **B02.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not silently remove or change published fields used by consumers.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
