# DRS-F02 — Design system and visual consistency

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any project with multiple UI elements or a supplied design.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [F04 — Responsive layout](../04-FRONTEND-EXPERIENCE/DRS-F04-responsive-layout.md)
- [F05 — Accessibility](../04-FRONTEND-EXPERIENCE/DRS-F05-accessibility.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **F02.01** — Identify visual reference and existing typography, colors and spacing.
- [ ] **F02.02** — Define coherent tokens and reusable component variants.
- [ ] **F02.03** — Preserve client branding and approved layouts.
- [ ] **F02.04** — Specify interaction, focus, disabled and destructive states.
- [ ] **F02.05** — Keep layout and component styling maintainable.
- [ ] **F02.06** — Verify visual consistency without imposing generic design patterns.

## 04 — Verification and acceptance checklist

- [ ] **F02.V01** — Inspect representative screens at actual viewport sizes.
- [ ] **F02.V02** — Check component variants and token usage.
- [ ] **F02.V03** — Compare to supplied design/reference and note differences.
- [ ] **F02.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **F02.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not redesign an approved experience without permission or replace distinctive branding with generic templates.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
