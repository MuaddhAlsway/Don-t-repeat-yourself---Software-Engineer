# DRS-O03 — Maintenance and lifecycle management

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any maintained project.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M05 — Dependencies and supply chain](../01-MUST-APPLY/DRS-M05-dependencies-and-supply-chain.md)
- [M13 — Documentation and handover](../01-MUST-APPLY/DRS-M13-documentation-and-handover.md)
- [O05 — Incident response and operational runbooks](../09-OPERATIONS-MAINTENANCE/DRS-O05-incident-response-and-operational-runbooks.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **O03.01** — Define owner, maintenance cadence and supported versions.
- [ ] **O03.02** — Track technical debt and known operational risks.
- [ ] **O03.03** — Plan patching, compatibility checks and deprecation timelines.
- [ ] **O03.04** — Monitor dependencies and service provider changes.
- [ ] **O03.05** — Document incident and escalation contacts as available.
- [ ] **O03.06** — Review obsolete features/resources for safe retirement.

## 04 — Verification and acceptance checklist

- [ ] **O03.V01** — Verify open risks have status/owner.
- [ ] **O03.V02** — Check documentation and dependency inventory are current.
- [ ] **O03.V03** — Test a representative maintenance/update workflow when feasible.
- [ ] **O03.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **O03.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not delete legacy data or features without confirming support and migration requirements.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
