# DRS-M11 — Reliability baseline

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository; controls apply to failure-prone operations.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [B04 — Background jobs and scheduling](../05-BACKEND-API/DRS-B04-background-jobs-and-scheduling.md)
- [B06 — External integrations and webhooks](../05-BACKEND-API/DRS-B06-external-integrations-and-webhooks.md)
- [O01 — Observability and monitoring](../09-OPERATIONS-MAINTENANCE/DRS-O01-observability-and-monitoring.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M11.01** — Identify critical flows and dependency failure modes.
- [ ] **M11.02** — Set bounded timeouts for external operations.
- [ ] **M11.03** — Use bounded retry with backoff only for safe or idempotent work.
- [ ] **M11.04** — Prevent duplicate effects for replayable mutations.
- [ ] **M11.05** — Release resources and stop/cancel work cleanly.
- [ ] **M11.06** — Provide understandable degraded behavior and recovery paths.

## 04 — Verification and acceptance checklist

- [ ] **M11.V01** — Simulate a timeout, dependency failure and repeat submission where applicable.
- [ ] **M11.V02** — Confirm no infinite loading or unbounded retry.
- [ ] **M11.V03** — Verify critical operations recover or fail safely.
- [ ] **M11.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M11.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not claim availability without measurement; do not retry arbitrary writes.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
