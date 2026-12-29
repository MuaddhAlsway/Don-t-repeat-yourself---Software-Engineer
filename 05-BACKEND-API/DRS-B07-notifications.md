# DRS-B07 — Notifications

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Email, SMS, push or in-app notifications.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [B06 — External integrations and webhooks](../05-BACKEND-API/DRS-B06-external-integrations-and-webhooks.md)
- [M14 — Privacy and data protection assessment](../01-MUST-APPLY/DRS-M14-privacy-and-data-protection-assessment.md)
- [F06 — Localization and RTL](../04-FRONTEND-EXPERIENCE/DRS-F06-localization-and-rtl.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **B07.01** — Define transaction versus marketing categories and recipients.
- [ ] **B07.02** — Use localized templates with validated dynamic fields.
- [ ] **B07.03** — Respect user preferences and applicable consent.
- [ ] **B07.04** — Deduplicate delivery and handle bounce/failure status.
- [ ] **B07.05** — Keep sensitive content and recipient scope controlled.
- [ ] **B07.06** — Make provider delivery, retries and audit status inspectable.

## 04 — Verification and acceptance checklist

- [ ] **B07.V01** — Test rendering, recipient selection and preference rules.
- [ ] **B07.V02** — Use mock or authorized sandbox to test success/failure.
- [ ] **B07.V03** — Verify retries cannot produce unintended duplicate messages.
- [ ] **B07.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **B07.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not send real customer messages during automated tests.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
