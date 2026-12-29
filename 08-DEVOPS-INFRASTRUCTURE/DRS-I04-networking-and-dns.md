# DRS-I04 — Networking and DNS

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Hosted services, custom domains or multi-service networks.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [I03 — Hosting and infrastructure provisioning](../08-DEVOPS-INFRASTRUCTURE/DRS-I03-hosting-and-infrastructure-provisioning.md)
- [S06 — Transport cryptography and key custody](../03-SECURITY-IDENTITY/DRS-S06-transport-cryptography-and-key-custody.md)
- [P04 — Load balancing and traffic distribution](../07-PERFORMANCE-SCALABILITY/DRS-P04-load-balancing-and-traffic-distribution.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **I04.01** — Map public/private endpoints, ports and network trust boundaries.
- [ ] **I04.02** — Configure DNS records, domain routing and certificate ownership.
- [ ] **I04.03** — Limit exposed services and administrative access.
- [ ] **I04.04** — Set proxy and forwarding behavior with trusted origins.
- [ ] **I04.05** — Document internal connectivity and provider/firewall dependencies.
- [ ] **I04.06** — Plan DNS change and rollback with expected propagation uncertainty.

## 04 — Verification and acceptance checklist

- [ ] **I04.V01** — Validate relevant config and resolve permitted test/domain records.
- [ ] **I04.V02** — Verify expected HTTPS route and private boundary where access exists.
- [ ] **I04.V03** — Document DNS changes awaiting owner action.
- [ ] **I04.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **I04.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not change live DNS, firewall or network access without approval.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
