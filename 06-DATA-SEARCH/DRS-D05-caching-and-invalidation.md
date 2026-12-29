# DRS-D05 — Caching and invalidation

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Measured repeat access, expensive reads or edge/browser asset caching.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [P01 — Web performance and asset optimization](../07-PERFORMANCE-SCALABILITY/DRS-P01-web-performance-and-asset-optimization.md)
- [P02 — Backend performance and profiling](../07-PERFORMANCE-SCALABILITY/DRS-P02-backend-performance-and-profiling.md)
- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **D05.01** — Identify cacheable data, source of truth and freshness requirements.
- [ ] **D05.02** — Choose browser, CDN, application or distributed cache according to need.
- [ ] **D05.03** — Define key, namespace, TTL and invalidation behavior.
- [ ] **D05.04** — Prevent cross-user/tenant data leakage and stale authorization.
- [ ] **D05.05** — Handle cache misses, failures and stampedes appropriately.
- [ ] **D05.06** — Measure hit rate, latency and resource cost.

## 04 — Verification and acceptance checklist

- [ ] **D05.V01** — Test hit, miss, expiry and invalidation after update.
- [ ] **D05.V02** — Verify private data isolation and cache failure behavior.
- [ ] **D05.V03** — Compare actual performance to baseline.
- [ ] **D05.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **D05.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not add Redis by default or cache permission-sensitive responses indiscriminately.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
