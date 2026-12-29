# DRS-O01 — Observability and monitoring

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Hosted systems; simple static sites need proportional health/error visibility.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M10 — Error handling](../01-MUST-APPLY/DRS-M10-error-handling.md)
- [M11 — Reliability baseline](../01-MUST-APPLY/DRS-M11-reliability-baseline.md)
- [O06 — Service objectives and availability](../09-OPERATIONS-MAINTENANCE/DRS-O06-service-objectives-and-availability.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **O01.01** — Identify meaningful availability, latency, error and saturation signals.
- [ ] **O01.02** — Use structured diagnostics with request or correlation IDs where applicable.
- [ ] **O01.03** — Redact sensitive fields and control log volume/retention.
- [ ] **O01.04** — Define dashboards and actionable alert thresholds from service goals.
- [ ] **O01.05** — Assign alert ownership and escalation.
- [ ] **O01.06** — Instrument critical journeys/dependencies rather than every trivial event.

## 04 — Verification and acceptance checklist

- [ ] **O01.V01** — Trigger representative success and failure locally or staging.
- [ ] **O01.V02** — Verify redaction and correlation.
- [ ] **O01.V03** — Validate alert/config behavior where authorized and distinguish not-tested live alerting.
- [ ] **O01.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **O01.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not log secrets or create noisy alerts without actionable ownership.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
