# DRS-F07 — SEO and public discoverability

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Public indexable web pages.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [P01 — Web performance and asset optimization](../07-PERFORMANCE-SCALABILITY/DRS-P01-web-performance-and-asset-optimization.md)
- [I04 — Networking and DNS](../08-DEVOPS-INFRASTRUCTURE/DRS-I04-networking-and-dns.md)
- [X06 — Content management and publishing](../10-SPECIALIZED-MODULES/DRS-X06-content-management-and-publishing.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **F07.01** — Provide unique title, description and meaningful page headings.
- [ ] **F07.02** — Define canonical and index/noindex rules deliberately.
- [ ] **F07.03** — Ensure crawlable content and stable public URLs.
- [ ] **F07.04** — Generate accurate sitemap and robots policy when appropriate.
- [ ] **F07.05** — Add supported structured data and share metadata only for actual content.
- [ ] **F07.06** — Handle redirects, not-found pages and private page exclusion.

## 04 — Verification and acceptance checklist

- [ ] **F07.V01** — Inspect rendered metadata and response status for representative URLs.
- [ ] **F07.V02** — Validate sitemap links and canonical targets.
- [ ] **F07.V03** — Check protected/staging pages are not unintentionally indexed.
- [ ] **F07.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **F07.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not use robots.txt as a security boundary or invent structured data claims.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
