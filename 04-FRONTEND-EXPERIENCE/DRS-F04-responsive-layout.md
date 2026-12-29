# DRS-F04 — Responsive layout

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any UI intended for varying viewports.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [F02 — Design system and visual consistency](../04-FRONTEND-EXPERIENCE/DRS-F02-design-system-and-visual-consistency.md)
- [F05 — Accessibility](../04-FRONTEND-EXPERIENCE/DRS-F05-accessibility.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **F04.01** — Use content-driven breakpoints and flexible widths.
- [ ] **F04.02** — Ensure text, controls and tables remain readable and usable.
- [ ] **F04.03** — Handle narrow screens, wide screens and overflow.
- [ ] **F04.04** — Provide responsive navigation and media sizing.
- [ ] **F04.05** — Verify touch targets and interaction without hover.
- [ ] **F04.06** — Respect device safe areas and browser zoom where applicable.

## 04 — Verification and acceptance checklist

- [ ] **F04.V01** — Inspect representative small, medium and large viewports.
- [ ] **F04.V02** — Check horizontal overflow and clipping.
- [ ] **F04.V03** — Exercise navigation, forms and tables with touch/keyboard.
- [ ] **F04.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **F04.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not hide important capabilities solely to fit a smaller viewport.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
