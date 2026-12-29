# DRS-P02 — Backend performance and profiling

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Server/API workload with latency or throughput requirements.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [D04 — Query optimization and connection management](../06-DATA-SEARCH/DRS-D04-query-optimization-and-connection-management.md)
- [D05 — Caching and invalidation](../06-DATA-SEARCH/DRS-D05-caching-and-invalidation.md)
- [B03 — Server execution and service lifecycle](../05-BACKEND-API/DRS-B03-server-execution-and-service-lifecycle.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **P02.01** — Measure endpoint latency, throughput and resource use under representative work.
- [ ] **P02.02** — Identify CPU, I/O, database and integration bottlenecks.
- [ ] **P02.03** — Optimize costly work and avoid blocking event loops where relevant.
- [ ] **P02.04** — Bound expensive operations and batch appropriate workloads.
- [ ] **P02.05** — Use profiling before speculative optimization.
- [ ] **P02.06** — Record target latency, path and environment assumptions.

## 04 — Verification and acceptance checklist

- [ ] **P02.V01** — Run representative local/staging benchmarks with explicit limits.
- [ ] **P02.V02** — Compare before/after and inspect resource profiles.
- [ ] **P02.V03** — Validate correctness under optimized execution.
- [ ] **P02.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **P02.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not run unapproved load tests on production or extrapolate small test results as guaranteed capacity.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
