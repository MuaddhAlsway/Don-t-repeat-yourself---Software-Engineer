# DRS-O06 — Service objectives and availability

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Systems with availability, latency or contractual service targets.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [O01 — Observability and monitoring](../09-OPERATIONS-MAINTENANCE/DRS-O01-observability-and-monitoring.md)
- [P03 — Capacity planning and horizontal scaling](../07-PERFORMANCE-SCALABILITY/DRS-P03-capacity-planning-and-horizontal-scaling.md)
- [O05 — Incident response and operational runbooks](../09-OPERATIONS-MAINTENANCE/DRS-O05-incident-response-and-operational-runbooks.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **O06.01** — Specify user-centric indicators, measurement windows and exclusions.
- [ ] **O06.02** — Agree service objectives and critical journeys with owners.
- [ ] **O06.03** — Map dependency reliability to service expectations.
- [ ] **O06.04** — Define error budget or equivalent prioritization model.
- [ ] **O06.05** — Review alerting, capacity and incident response alignment.
- [ ] **O06.06** — Record tradeoffs and gaps between objectives and measurement.

## 04 — Verification and acceptance checklist

- [ ] **O06.V01** — Check indicators are measurable from actual instrumentation.
- [ ] **O06.V02** — Evaluate representative measurement and outage scenario if available.
- [ ] **O06.V03** — Record unapproved targets as proposed not guaranteed.
- [ ] **O06.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **O06.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not invent SLAs or claim uptime without observed evidence.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
