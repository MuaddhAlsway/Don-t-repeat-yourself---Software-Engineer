# DRS-M10 — Error handling

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M11 — Reliability baseline](../01-MUST-APPLY/DRS-M11-reliability-baseline.md)
- [O01 — Observability and monitoring](../09-OPERATIONS-MAINTENANCE/DRS-O01-observability-and-monitoring.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M10.01** — Identify process, route, integration and rendering failure boundaries.
- [ ] **M10.02** — Use predictable error types and appropriate status/exit codes.
- [ ] **M10.03** — Keep user messages actionable and diagnostics separate.
- [ ] **M10.04** — Ensure failed writes and interrupted flows leave a recoverable state.
- [ ] **M10.05** — Provide fallback or retry guidance where user action can recover.
- [ ] **M10.06** — Capture actionable errors without sensitive payloads.

## 04 — Verification and acceptance checklist

- [ ] **M10.V01** — Exercise an expected validation failure and an unexpected failure.
- [ ] **M10.V02** — Confirm safe output and no false success.
- [ ] **M10.V03** — Verify cleanup or rollback behavior for affected side effects.
- [ ] **M10.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M10.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not swallow exceptions or return successful status for failed operations.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
