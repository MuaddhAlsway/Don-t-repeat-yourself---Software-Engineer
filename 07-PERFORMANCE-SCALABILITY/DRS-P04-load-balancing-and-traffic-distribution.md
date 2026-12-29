# DRS-P04 — Load balancing and traffic distribution

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Multiple healthy service instances or redundant upstreams serve traffic.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [P03 — Capacity planning and horizontal scaling](../07-PERFORMANCE-SCALABILITY/DRS-P03-capacity-planning-and-horizontal-scaling.md)
- [I04 — Networking and DNS](../08-DEVOPS-INFRASTRUCTURE/DRS-I04-networking-and-dns.md)
- [B03 — Server execution and service lifecycle](../05-BACKEND-API/DRS-B03-server-execution-and-service-lifecycle.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **P04.01** — Determine which service endpoints require balancing.
- [ ] **P04.02** — Select managed or self-hosted balancer appropriate to topology.
- [ ] **P04.03** — Configure health/readiness checks, routing and timeout limits.
- [ ] **P04.04** — Handle graceful connection draining and failing upstreams.
- [ ] **P04.05** — Avoid sticky sessions unless explicitly required and documented.
- [ ] **P04.06** — Preserve trusted proxy headers, TLS and request identity.

## 04 — Verification and acceptance checklist

- [ ] **P04.V01** — Test traffic reaches multiple sandbox/local instances.
- [ ] **P04.V02** — Simulate unhealthy instance/drain and check continuity.
- [ ] **P04.V03** — Review timeouts and forwarded-header trust configuration.
- [ ] **P04.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **P04.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not provision a balancer or change production DNS before approval.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
