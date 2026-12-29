# DRS-D04 — Query optimization and connection management

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Applications querying a data service.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [D01 — Database modeling and persistence](../06-DATA-SEARCH/DRS-D01-database-modeling-and-persistence.md)
- [P02 — Backend performance and profiling](../07-PERFORMANCE-SCALABILITY/DRS-P02-backend-performance-and-profiling.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **D04.01** — Inventory important queries, cardinality and access patterns.
- [ ] **D04.02** — Inspect query plans or available database metrics.
- [ ] **D04.03** — Add justified indexes and avoid unbounded result sets.
- [ ] **D04.04** — Eliminate unnecessary repeated queries and expensive projections.
- [ ] **D04.05** — Configure bounded, deployment-appropriate connection pooling.
- [ ] **D04.06** — Measure improvements and write overhead tradeoffs.

## 04 — Verification and acceptance checklist

- [ ] **D04.V01** — Benchmark representative queries against baseline.
- [ ] **D04.V02** — Inspect plans and resource consumption.
- [ ] **D04.V03** — Test limits, pagination and connection exhaustion behavior.
- [ ] **D04.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **D04.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not add speculative indexes or increase pools without considering database capacity.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
