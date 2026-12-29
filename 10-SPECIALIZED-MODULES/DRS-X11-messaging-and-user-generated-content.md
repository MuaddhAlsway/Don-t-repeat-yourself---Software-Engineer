# DRS-X11 — Messaging and user-generated content

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Chat, comments, reviews, public uploads or social features.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)
- [B05 — Real-time communication](../05-BACKEND-API/DRS-B05-real-time-communication.md)
- [S04 — Rate limiting and abuse prevention](../03-SECURITY-IDENTITY/DRS-S04-rate-limiting-and-abuse-prevention.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **X11.01** — Define visibility, membership, moderation and content policies.
- [ ] **X11.02** — Authorize read/write/edit/delete on each conversation or content object.
- [ ] **X11.03** — Provide reporting, blocking and moderation workflows where appropriate.
- [ ] **X11.04** — Sanitize rendered user content and control file attachments.
- [ ] **X11.05** — Apply abuse prevention and reasonable limits.
- [ ] **X11.06** — Define retention, redaction and moderation audit rules.

## 04 — Verification and acceptance checklist

- [ ] **X11.V01** — Test unauthorized conversation access and moderation roles.
- [ ] **X11.V02** — Exercise report/block and invalid content flows.
- [ ] **X11.V03** — Verify deletion, visibility and abuse limits.
- [ ] **X11.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **X11.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not expose private conversations or promise moderation accuracy without verification.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
