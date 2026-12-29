# DRS-A06 — Distributed and service architecture

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Multiple independently deployed services or a justified plan for them.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A04 — System interfaces and dependency contracts](../02-ARCHITECTURE/DRS-A04-system-interfaces-and-dependency-contracts.md)
- [P03 — Capacity planning and horizontal scaling](../07-PERFORMANCE-SCALABILITY/DRS-P03-capacity-planning-and-horizontal-scaling.md)
- [P04 — Load balancing and traffic distribution](../07-PERFORMANCE-SCALABILITY/DRS-P04-load-balancing-and-traffic-distribution.md)
- [O01 — Observability and monitoring](../09-OPERATIONS-MAINTENANCE/DRS-O01-observability-and-monitoring.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **A06.01** — Define service ownership and independent deployability.
- [ ] **A06.02** — Specify service discovery, identity and communication protocols.
- [ ] **A06.03** — Avoid tightly coupled cross-service database writes.
- [ ] **A06.04** — Define consistency and transaction boundaries.
- [ ] **A06.05** — Model partial failures and dependency budgets.
- [ ] **A06.06** — Plan version compatibility and local development strategy.

## 04 — Verification and acceptance checklist

- [ ] **A06.V01** — Exercise representative inter-service flow with a failed dependency.
- [ ] **A06.V02** — Verify contracts and ownership of data.
- [ ] **A06.V03** — Check deployment order and rollback constraints.
- [ ] **A06.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **A06.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not split a monolith without a demonstrated requirement or accepted tradeoff.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
