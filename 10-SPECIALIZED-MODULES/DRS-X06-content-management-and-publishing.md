# DRS-X06 — Content management and publishing

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Editable public content, articles, pages or media managed by users/admins.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [F07 — SEO and public discoverability](../04-FRONTEND-EXPERIENCE/DRS-F07-seo-and-public-discoverability.md)
- [B08 — File upload and download](../05-BACKEND-API/DRS-B08-file-upload-and-download.md)
- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **X06.01** — Model content types, slugs, metadata and authorship.
- [ ] **X06.02** — Define draft, review, publish, schedule, unpublish and archive states.
- [ ] **X06.03** — Separate preview permissions from public visibility.
- [ ] **X06.04** — Safely render rich text and embedded links/media.
- [ ] **X06.05** — Handle revisions, rollback and canonical redirects.
- [ ] **X06.06** — Ensure publication invalidates relevant caches and discovery metadata.

## 04 — Verification and acceptance checklist

- [ ] **X06.V01** — Exercise draft-to-publish, rollback and preview access.
- [ ] **X06.V02** — Test unsafe rich-text input.
- [ ] **X06.V03** — Confirm published route, metadata and unpublish behavior.
- [ ] **X06.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **X06.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not publicly expose drafts or execute uncontrolled editor HTML.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
