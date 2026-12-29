# DRS-F06 — Localization and RTL

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Multilingual, local-market or locale-sensitive interfaces.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [F04 — Responsive layout](../04-FRONTEND-EXPERIENCE/DRS-F04-responsive-layout.md)
- [F05 — Accessibility](../04-FRONTEND-EXPERIENCE/DRS-F05-accessibility.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **F06.01** — Separate user-facing strings from business logic.
- [ ] **F06.02** — Support locale selection, persistence and fallback.
- [ ] **F06.03** — Format dates, numbers, times, currencies and pluralization using locale-aware APIs.
- [ ] **F06.04** — Set language and direction metadata appropriately.
- [ ] **F06.05** — Use logical layout properties and review direction-sensitive icons.
- [ ] **F06.06** — Test text expansion and language-dependent content.

## 04 — Verification and acceptance checklist

- [ ] **F06.V01** — Exercise every supported locale on critical journeys.
- [ ] **F06.V02** — Inspect RTL layouts and formatting edge cases.
- [ ] **F06.V03** — Detect missing keys and unintended hard-coded strings.
- [ ] **F06.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **F06.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not machine-translate legal or domain-sensitive wording without review.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
