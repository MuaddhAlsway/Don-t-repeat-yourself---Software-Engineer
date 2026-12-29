# DRS-P05 — Content delivery and edge strategy

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Public static assets, geographically distributed traffic or latency goals.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [D05 — Caching and invalidation](../06-DATA-SEARCH/DRS-D05-caching-and-invalidation.md)
- [D08 — Object storage and media delivery](../06-DATA-SEARCH/DRS-D08-object-storage-and-media-delivery.md)
- [I04 — Networking and DNS](../08-DEVOPS-INFRASTRUCTURE/DRS-I04-networking-and-dns.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **P05.01** — Classify content eligible for edge delivery.
- [ ] **P05.02** — Set appropriate freshness and invalidation policy.
- [ ] **P05.03** — Preserve origin authorization on private content.
- [ ] **P05.04** — Choose edge location/caching only where beneficial.
- [ ] **P05.05** — Define origin fallback and routing behavior.
- [ ] **P05.06** — Measure hit rate, transfer size and relevant geographic latency.

## 04 — Verification and acceptance checklist

- [ ] **P05.V01** — Inspect headers on public and private resource classes.
- [ ] **P05.V02** — Test invalidation and origin failures in safe environment.
- [ ] **P05.V03** — Compare performance of representative requests.
- [ ] **P05.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **P05.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not cache personalized pages publicly or assume all traffic needs a CDN.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
