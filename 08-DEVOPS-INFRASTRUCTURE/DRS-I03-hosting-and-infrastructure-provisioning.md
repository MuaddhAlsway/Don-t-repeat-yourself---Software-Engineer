# DRS-I03 — Hosting and infrastructure provisioning

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any deployed or deployable website or service.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A01 — System topology and architecture selection](../02-ARCHITECTURE/DRS-A01-system-topology-and-architecture-selection.md)
- [M06 — Configuration and environments](../01-MUST-APPLY/DRS-M06-configuration-and-environments.md)
- [O04 — Cost and resource management](../09-OPERATIONS-MAINTENANCE/DRS-O04-cost-and-resource-management.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **I03.01** — Map hosting runtime, storage, managed services and ownership.
- [ ] **I03.02** — Choose infrastructure suited to workload, region and budget.
- [ ] **I03.03** — Define reproducible configuration or infrastructure-as-code where supported.
- [ ] **I03.04** — Apply least-privilege service identities, restricted public exposure and sensible quotas.
- [ ] **I03.05** — Document platform limitations, environment setup and drift.
- [ ] **I03.06** — Plan resource creation changes for owner approval.

## 04 — Verification and acceptance checklist

- [ ] **I03.V01** — Validate infrastructure config without applying destructive changes.
- [ ] **I03.V02** — Inspect available local/staging deployment settings.
- [ ] **I03.V03** — Record resources requiring external approval or account access.
- [ ] **I03.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **I03.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not create paid infrastructure, delete resources or claim deployment without evidence.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
