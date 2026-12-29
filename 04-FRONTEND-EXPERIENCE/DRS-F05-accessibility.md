# DRS-F05 — Accessibility

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any user-facing interface; target WCAG AA with applicable criteria.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [F02 — Design system and visual consistency](../04-FRONTEND-EXPERIENCE/DRS-F02-design-system-and-visual-consistency.md)
- [F03 — Navigation and interaction states](../04-FRONTEND-EXPERIENCE/DRS-F03-navigation-and-interaction-states.md)
- [F08 — Forms and accessible data entry](../04-FRONTEND-EXPERIENCE/DRS-F08-forms-and-accessible-data-entry.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **F05.01** — Use semantic structure, meaningful labels and accessible names.
- [ ] **F05.02** — Ensure keyboard access, logical focus order and visible focus.
- [ ] **F05.03** — Provide appropriate contrast and non-color status cues.
- [ ] **F05.04** — Handle modal focus, escape and restoration.
- [ ] **F05.05** — Provide text alternatives, error announcements and reduced motion support.
- [ ] **F05.06** — Avoid inaccessible custom controls unless fully implemented.

## 04 — Verification and acceptance checklist

- [ ] **F05.V01** — Run automated accessibility checks on representative screens.
- [ ] **F05.V02** — Perform keyboard-only smoke tests including dialogs/forms.
- [ ] **F05.V03** — Review screen-reader semantics, contrast and zoom.
- [ ] **F05.V04** — distinguish manual gaps.
- [ ] **F05.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **F05.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not claim accessibility conformance solely from an automated score.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
