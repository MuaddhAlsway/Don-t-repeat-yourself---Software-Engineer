# DRS-B05 — Real-time communication

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

WebSocket, SSE, subscriptions or live updates.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S01 — Authentication](../03-SECURITY-IDENTITY/DRS-S01-authentication.md)
- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)
- [S04 — Rate limiting and abuse prevention](../03-SECURITY-IDENTITY/DRS-S04-rate-limiting-and-abuse-prevention.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **B05.01** — Choose protocol based on direction and latency needs.
- [ ] **B05.02** — Authenticate connection and authorize subscriptions.
- [ ] **B05.03** — Validate message types and bound payload/rate.
- [ ] **B05.04** — Handle heartbeat, reconnect, resume or safe refresh.
- [ ] **B05.05** — Define ordering, fan-out and backpressure expectations.
- [ ] **B05.06** — Clean up disconnected sessions and subscriptions.

## 04 — Verification and acceptance checklist

- [ ] **B05.V01** — Test connect, disconnect and reconnect.
- [ ] **B05.V02** — Verify unauthorized subscriptions and invalid messages fail.
- [ ] **B05.V03** — Check recovery after missed updates.
- [ ] **B05.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **B05.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not send every event to every connected client.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
