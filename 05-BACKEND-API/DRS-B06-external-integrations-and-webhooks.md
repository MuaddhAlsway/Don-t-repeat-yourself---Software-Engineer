# DRS-B06 — External integrations and webhooks

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Third-party API, external service or webhook usage.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A04 — System interfaces and dependency contracts](../02-ARCHITECTURE/DRS-A04-system-interfaces-and-dependency-contracts.md)
- [M07 — Secrets management](../01-MUST-APPLY/DRS-M07-secrets-management.md)
- [M11 — Reliability baseline](../01-MUST-APPLY/DRS-M11-reliability-baseline.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **B06.01** — Inventory providers, API versions, ownership and sandbox availability.
- [ ] **B06.02** — Isolate provider-specific adapters and map error behavior.
- [ ] **B06.03** — Set request deadlines and safe fallback handling.
- [ ] **B06.04** — Verify webhook authenticity, replay protection and idempotent handling.
- [ ] **B06.05** — Manage credentials through secrets standard.
- [ ] **B06.06** — Document provider quotas, failure cases and testing constraints.

## 04 — Verification and acceptance checklist

- [ ] **B06.V01** — Run mocked or authorized sandbox success/failure cases.
- [ ] **B06.V02** — Test invalid and duplicate webhook events.
- [ ] **B06.V03** — Check integration status and compatibility with documented provider behavior.
- [ ] **B06.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **B06.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not call live paid services or assume a webhook is authentic solely from its payload.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
