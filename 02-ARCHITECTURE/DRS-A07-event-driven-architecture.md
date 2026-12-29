# DRS-A07 — Event-driven architecture

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

When domain events or asynchronous messaging improve decoupling.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [B04 — Background jobs and scheduling](../05-BACKEND-API/DRS-B04-background-jobs-and-scheduling.md)
- [D02 — Data integrity and concurrency](../06-DATA-SEARCH/DRS-D02-data-integrity-and-concurrency.md)
- [A04 — System interfaces and dependency contracts](../02-ARCHITECTURE/DRS-A04-system-interfaces-and-dependency-contracts.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **A07.01** — Define event names, schemas, versions, producers and consumers.
- [ ] **A07.02** — Choose delivery semantics based on business needs.
- [ ] **A07.03** — Provide outbox or equivalent consistency strategy when dual writes matter.
- [ ] **A07.04** — Design consumers to handle duplicates, out-of-order events and retries where possible.
- [ ] **A07.05** — Document replay, dead-letter and retention strategy.
- [ ] **A07.06** — Protect event data and partition/routing choices.

## 04 — Verification and acceptance checklist

- [ ] **A07.V01** — Publish and consume a representative event.
- [ ] **A07.V02** — Test duplicate, out-of-order and failed consumption.
- [ ] **A07.V03** — Check schema compatibility and replay behavior.
- [ ] **A07.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **A07.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not assume exactly-once processing simply because a broker advertises delivery guarantees.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
