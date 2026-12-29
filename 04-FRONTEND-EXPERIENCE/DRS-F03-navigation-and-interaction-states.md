# DRS-F03 — Navigation and interaction states

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any interactive UI.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [F01 — Frontend architecture](../04-FRONTEND-EXPERIENCE/DRS-F01-frontend-architecture.md)
- [F08 — Forms and accessible data entry](../04-FRONTEND-EXPERIENCE/DRS-F08-forms-and-accessible-data-entry.md)
- [M10 — Error handling](../01-MUST-APPLY/DRS-M10-error-handling.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **F03.01** — Map routes and navigation to user goals.
- [ ] **F03.02** — Ensure links, buttons, forms and menus perform advertised actions.
- [ ] **F03.03** — Cover initial, loading, empty, error, success and disabled states.
- [ ] **F03.04** — Preserve history, deep links, search/filter state and back navigation where relevant.
- [ ] **F03.05** — Prevent accidental duplicate submissions and misleading success messages.
- [ ] **F03.06** — Provide confirmation and recovery for impactful actions.

## 04 — Verification and acceptance checklist

- [ ] **F03.V01** — Test navigation and deep links with refresh.
- [ ] **F03.V02** — Exercise each relevant state and failed submission.
- [ ] **F03.V03** — Verify working controls instead of inert placeholders.
- [ ] **F03.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **F03.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not ship dead buttons or fabricated data as working functionality.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
