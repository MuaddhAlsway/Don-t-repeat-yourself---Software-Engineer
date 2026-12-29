# DRS-M13 — Documentation and handover

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A05 — Architecture decision records](../02-ARCHITECTURE/DRS-A05-architecture-decision-records.md)
- [O05 — Incident response and operational runbooks](../09-OPERATIONS-MAINTENANCE/DRS-O05-incident-response-and-operational-runbooks.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M13.01** — Keep README setup, commands and prerequisites accurate.
- [ ] **M13.02** — Explain environment variables without secrets.
- [ ] **M13.03** — Document core architecture and ownership of major modules.
- [ ] **M13.04** — Document public interfaces, supported workflows and non-obvious decisions.
- [ ] **M13.05** — Include operational troubleshooting and known limitations where applicable.
- [ ] **M13.06** — Update docs when behavior or configuration changes.

## 04 — Verification and acceptance checklist

- [ ] **M13.V01** — Follow setup instructions in a clean or isolated environment if possible.
- [ ] **M13.V02** — Check paths, commands and references.
- [ ] **M13.V03** — Compare docs with implemented behavior.
- [ ] **M13.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M13.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not describe planned behavior as delivered functionality.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
