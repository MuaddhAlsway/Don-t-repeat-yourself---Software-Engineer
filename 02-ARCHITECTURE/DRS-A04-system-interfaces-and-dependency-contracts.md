# DRS-A04 — System interfaces and dependency contracts

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Systems with internal or external module boundaries.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [B02 — API contracts and compatibility](../05-BACKEND-API/DRS-B02-api-contracts-and-compatibility.md)
- [A06 — Distributed and service architecture](../02-ARCHITECTURE/DRS-A06-distributed-and-service-architecture.md)
- [A07 — Event-driven architecture](../02-ARCHITECTURE/DRS-A07-event-driven-architecture.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **A04.01** — Identify interface owners, consumers and expected inputs/outputs.
- [ ] **A04.02** — Specify versioning and compatibility expectations.
- [ ] **A04.03** — Separate internal representations from published contracts.
- [ ] **A04.04** — Define sync versus async interaction and failure semantics.
- [ ] **A04.05** — Model request/event sequencing for important flows.
- [ ] **A04.06** — Document contract evolution and consumer impact.

## 04 — Verification and acceptance checklist

- [ ] **A04.V01** — Validate representative interface exchanges.
- [ ] **A04.V02** — Test backward compatibility when changing published contracts.
- [ ] **A04.V03** — Inspect boundaries for accidental implementation coupling.
- [ ] **A04.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **A04.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not expose database models as stable public contracts by default.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
