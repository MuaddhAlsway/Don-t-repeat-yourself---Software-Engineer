# DRS-S03 — Session and browser request protections

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Browser-based authenticated sessions or cross-origin APIs.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S01 — Authentication](../03-SECURITY-IDENTITY/DRS-S01-authentication.md)
- [M08 — Security baseline](../01-MUST-APPLY/DRS-M08-security-baseline.md)
- [D05 — Caching and invalidation](../06-DATA-SEARCH/DRS-D05-caching-and-invalidation.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **S03.01** — Set session cookie scope and attributes according to transport and flow.
- [ ] **S03.02** — Protect cookie-authenticated state-changing requests against CSRF.
- [ ] **S03.03** — Constrain CORS origins, methods, headers and credentials.
- [ ] **S03.04** — Validate redirect destinations and callback state.
- [ ] **S03.05** — Prevent sensitive responses from entering shared caches.
- [ ] **S03.06** — Handle session expiry and rotation without exposing credentials.

## 04 — Verification and acceptance checklist

- [ ] **S03.V01** — Test cross-origin and forged requests in an authorized test environment.
- [ ] **S03.V02** — Inspect cookie flags and CORS headers.
- [ ] **S03.V03** — Test logout and expired-session behavior across tabs.
- [ ] **S03.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **S03.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not use wildcard origins with credentialed access or disable CSRF blindly.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
