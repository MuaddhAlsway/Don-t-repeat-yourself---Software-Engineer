# DRS-O04 — Cost and resource management

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Projects using hosted, metered or finite resources.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [I03 — Hosting and infrastructure provisioning](../08-DEVOPS-INFRASTRUCTURE/DRS-I03-hosting-and-infrastructure-provisioning.md)
- [P03 — Capacity planning and horizontal scaling](../07-PERFORMANCE-SCALABILITY/DRS-P03-capacity-planning-and-horizontal-scaling.md)
- [O01 — Observability and monitoring](../09-OPERATIONS-MAINTENANCE/DRS-O01-observability-and-monitoring.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **O04.01** — Inventory billable services and resource drivers.
- [ ] **O04.02** — Set approved spend limits and alerts where tools allow.
- [ ] **O04.03** — Estimate traffic/storage/compute costs with stated assumptions.
- [ ] **O04.04** — Use limits, retention and autoscaling caps appropriate to budget.
- [ ] **O04.05** — Identify idle or redundant resource candidates.
- [ ] **O04.06** — Document owner approval and cost impact of changes.

## 04 — Verification and acceptance checklist

- [ ] **O04.V01** — Validate config or estimation assumptions.
- [ ] **O04.V02** — Check quota/budget settings where available.
- [ ] **O04.V03** — Compare measured usage with budget or mark unavailable.
- [ ] **O04.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **O04.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not create paid resources, modify billing or claim guaranteed costs without authorization.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
