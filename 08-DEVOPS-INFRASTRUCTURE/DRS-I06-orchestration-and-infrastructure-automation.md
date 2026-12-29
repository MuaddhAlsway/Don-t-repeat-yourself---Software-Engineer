# DRS-I06 — Orchestration and infrastructure automation

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Multiple services/containers requiring coordinated management or approved automation.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [I05 — Containerization](../08-DEVOPS-INFRASTRUCTURE/DRS-I05-containerization.md)
- [P03 — Capacity planning and horizontal scaling](../07-PERFORMANCE-SCALABILITY/DRS-P03-capacity-planning-and-horizontal-scaling.md)
- [O01 — Observability and monitoring](../09-OPERATIONS-MAINTENANCE/DRS-O01-observability-and-monitoring.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **I06.01** — Choose managed orchestration or simpler alternative based on scale.
- [ ] **I06.02** — Define service deployment specs, health and resource limits.
- [ ] **I06.03** — Control configuration, secret injection and service discovery.
- [ ] **I06.04** — Plan scaling, rolling updates and rollback.
- [ ] **I06.05** — Document operational ownership and failure/recovery procedures.
- [ ] **I06.06** — Validate security policies and automation scope.

## 04 — Verification and acceptance checklist

- [ ] **I06.V01** — Run dry-run or config validation tools.
- [ ] **I06.V02** — Exercise rollout and restart locally/staging when available.
- [ ] **I06.V03** — Record missing cluster/platform checks as blocked.
- [ ] **I06.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **I06.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not install Kubernetes, provision a cluster or change live infrastructure without authorization.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
