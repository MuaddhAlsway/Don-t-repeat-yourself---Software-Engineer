# DRS-S01 — Authentication

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Login, identity or privileged anonymous-to-authenticated transitions.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)
- [S03 — Session and browser request protections](../03-SECURITY-IDENTITY/DRS-S03-session-and-browser-request-protections.md)
- [S04 — Rate limiting and abuse prevention](../03-SECURITY-IDENTITY/DRS-S04-rate-limiting-and-abuse-prevention.md)
- [M07 — Secrets management](../01-MUST-APPLY/DRS-M07-secrets-management.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **S01.01** — Use a vetted identity mechanism or approved provider.
- [ ] **S01.02** — Validate credentials and identity tokens server-side as applicable.
- [ ] **S01.03** — Implement safe session lifecycle, logout, expiration and revocation.
- [ ] **S01.04** — Protect credential recovery and verification from account enumeration.
- [ ] **S01.05** — Use secure cookie attributes or appropriate token storage.
- [ ] **S01.06** — Implement risk-appropriate MFA and abuse protection where needed.

## 04 — Verification and acceptance checklist

- [ ] **S01.V01** — Test login/logout, invalid credentials and expiration.
- [ ] **S01.V02** — Test token/session revocation and unauthenticated access.
- [ ] **S01.V03** — Exercise reset/verification flows in a test environment.
- [ ] **S01.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **S01.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not invent cryptography or store plaintext passwords.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
