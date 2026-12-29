# DRS-B04 — Background jobs and scheduling

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Work that needs asynchronous execution, recurring tasks or delayed processing.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A07 — Event-driven architecture](../02-ARCHITECTURE/DRS-A07-event-driven-architecture.md)
- [M11 — Reliability baseline](../01-MUST-APPLY/DRS-M11-reliability-baseline.md)
- [O01 — Observability and monitoring](../09-OPERATIONS-MAINTENANCE/DRS-O01-observability-and-monitoring.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **B04.01** — Classify jobs by lifetime, priority and retry semantics.
- [ ] **B04.02** — Define job payload schema and ownership.
- [ ] **B04.03** — Use durable queue or scheduler when requirements justify.
- [ ] **B04.04** — Make task execution idempotent and manage retries/backoff.
- [ ] **B04.05** — Define timeout, cancellation, dead-letter and replay behavior.
- [ ] **B04.06** — Track status and worker health without exposing secrets.

## 04 — Verification and acceptance checklist

- [ ] **B04.V01** — Run a representative job to completion.
- [ ] **B04.V02** — Test failure/retry and duplicate delivery.
- [ ] **B04.V03** — Verify status/recovery and scheduled execution boundaries.
- [ ] **B04.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **B04.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not run durable critical jobs in an unreliable request-local timer.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
