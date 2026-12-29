# DRS-S04 — Rate limiting and abuse prevention

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Exposed APIs, forms, auth or abuse-sensitive user actions.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [B03 — Server execution and service lifecycle](../05-BACKEND-API/DRS-B03-server-execution-and-service-lifecycle.md)
- [P03 — Capacity planning and horizontal scaling](../07-PERFORMANCE-SCALABILITY/DRS-P03-capacity-planning-and-horizontal-scaling.md)
- [S01 — Authentication](../03-SECURITY-IDENTITY/DRS-S01-authentication.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **S04.01** — Identify operations vulnerable to brute force, scraping or resource abuse.
- [ ] **S04.02** — Choose limit keys that reflect user, tenant or trusted network context.
- [ ] **S04.03** — Apply limits and quotas at appropriate server/edge boundaries.
- [ ] **S04.04** — Use consistent overload response and Retry-After when useful.
- [ ] **S04.05** — Make limits distributed only if deployment requires it.
- [ ] **S04.06** — Avoid leaking identities or creating easy denial-of-service against legitimate users.

## 04 — Verification and acceptance checklist

- [ ] **S04.V01** — Test requests below and above limits in a local/staging environment.
- [ ] **S04.V02** — Check reset windows and actor isolation.
- [ ] **S04.V03** — Verify normal users are not unintentionally blocked.
- [ ] **S04.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **S04.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not test abuse against production or trust arbitrary forwarded IP headers.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
