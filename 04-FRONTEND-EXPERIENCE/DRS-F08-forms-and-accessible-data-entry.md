# DRS-F08 — Forms and accessible data entry

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any user input form.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M09 — Input validation](../01-MUST-APPLY/DRS-M09-input-validation.md)
- [F03 — Navigation and interaction states](../04-FRONTEND-EXPERIENCE/DRS-F03-navigation-and-interaction-states.md)
- [F05 — Accessibility](../04-FRONTEND-EXPERIENCE/DRS-F05-accessibility.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **F08.01** — Use meaningful labels, field types and autocomplete hints.
- [ ] **F08.02** — Represent required fields and validation errors clearly.
- [ ] **F08.03** — Make submission, loading and outcome states predictable.
- [ ] **F08.04** — Preserve safe user input after recoverable failure.
- [ ] **F08.05** — Design keyboard and mobile input behavior.
- [ ] **F08.06** — Avoid collecting data beyond the required workflow.

## 04 — Verification and acceptance checklist

- [ ] **F08.V01** — Test valid, invalid, interrupted and repeated submissions.
- [ ] **F08.V02** — Verify focus and field-specific messages.
- [ ] **F08.V03** — Check actual payload matches intended input.
- [ ] **F08.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **F08.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not rely on placeholder text as the only label.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
