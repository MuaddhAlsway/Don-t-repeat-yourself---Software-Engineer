# DRS-D06 — Search and indexing

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Search, discovery, faceting or large dataset filtering.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [D01 — Database modeling and persistence](../06-DATA-SEARCH/DRS-D01-database-modeling-and-persistence.md)
- [D04 — Query optimization and connection management](../06-DATA-SEARCH/DRS-D04-query-optimization-and-connection-management.md)
- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **D06.01** — Define supported search fields, filters, sorting and relevance.
- [ ] **D06.02** — Choose datastore query, search index or service according to requirements.
- [ ] **D06.03** — Design indexing and refresh/deletion behavior.
- [ ] **D06.04** — Protect tenant/private records and permissions in search results.
- [ ] **D06.05** — Handle query length, pagination and empty/error states.
- [ ] **D06.06** — Measure relevance and representative latency.

## 04 — Verification and acceptance checklist

- [ ] **D06.V01** — Test expected hits, no results and filter combinations.
- [ ] **D06.V02** — Test update/delete propagation and unauthorized record exclusion.
- [ ] **D06.V03** — Measure representative search query performance.
- [ ] **D06.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **D06.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not introduce a dedicated search cluster for a small dataset without evidence.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
