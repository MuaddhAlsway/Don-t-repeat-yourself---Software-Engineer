# DRS-O05 — Incident response and operational runbooks

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Production systems with owners and operational responsibilities.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [O01 — Observability and monitoring](../09-OPERATIONS-MAINTENANCE/DRS-O01-observability-and-monitoring.md)
- [O02 — Backups and disaster recovery](../09-OPERATIONS-MAINTENANCE/DRS-O02-backups-and-disaster-recovery.md)
- [O06 — Service objectives and availability](../09-OPERATIONS-MAINTENANCE/DRS-O06-service-objectives-and-availability.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **O05.01** — Identify critical failures and responsible contacts.
- [ ] **O05.02** — Define detection, triage, containment and recovery procedure.
- [ ] **O05.03** — Include safe diagnostic commands and evidence preservation.
- [ ] **O05.04** — Define communication and escalation responsibilities.
- [ ] **O05.05** — Document rollback, restore and provider escalation routes.
- [ ] **O05.06** — Capture post-incident review and tracked corrective actions.

## 04 — Verification and acceptance checklist

- [ ] **O05.V01** — Perform a tabletop scenario or authorized isolated failure exercise.
- [ ] **O05.V02** — Verify runbook steps and permissions.
- [ ] **O05.V03** — Record untested recovery paths and ownership gaps.
- [ ] **O05.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **O05.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not execute recovery commands against live systems merely to verify a runbook.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
