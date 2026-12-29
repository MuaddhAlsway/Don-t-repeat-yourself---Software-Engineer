# DRS-M08 — Security baseline

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository; assess attack surfaces even for static sites.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S03 — Session and browser request protections](../03-SECURITY-IDENTITY/DRS-S03-session-and-browser-request-protections.md)
- [S07 — Security verification and threat assessment](../03-SECURITY-IDENTITY/DRS-S07-security-verification-and-threat-assessment.md)
- [M09 — Input validation](../01-MUST-APPLY/DRS-M09-input-validation.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M08.01** — Identify trust boundaries, exposed routes and sensitive assets.
- [ ] **M08.02** — Use safe framework defaults and HTTPS for deployed traffic.
- [ ] **M08.03** — Configure relevant security headers with application-compatible policies.
- [ ] **M08.04** — Reject unsafe HTML/script sinks and unsafe URL schemes.
- [ ] **M08.05** — Use parameterized access for data queries and controlled command execution when present.
- [ ] **M08.06** — Prevent detailed production error disclosure and make security findings actionable.

## 04 — Verification and acceptance checklist

- [ ] **M08.V01** — Inspect headers on an authorized local/staging response if available.
- [ ] **M08.V02** — Test representative malicious input at reachable boundaries.
- [ ] **M08.V03** — Record threat assessment, fixes and unverified hosting settings.
- [ ] **M08.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M08.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not actively probe production or third-party systems without authorization.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
