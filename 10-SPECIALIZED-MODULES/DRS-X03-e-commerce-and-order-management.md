# DRS-X03 — E-commerce and order management

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Catalogs, carts, inventory, orders or fulfillment.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [X01 — Payment engineering](../10-SPECIALIZED-MODULES/DRS-X01-payment-engineering.md)
- [D02 — Data integrity and concurrency](../06-DATA-SEARCH/DRS-D02-data-integrity-and-concurrency.md)
- [A03 — Domain and business logic](../02-ARCHITECTURE/DRS-A03-domain-and-business-logic.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **X03.01** — Model product, variants, inventory and availability rules.
- [ ] **X03.02** — Compute totals and promotions using authoritative rules.
- [ ] **X03.03** — Define cart persistence, checkout and stock reservation.
- [ ] **X03.04** — Handle order lifecycle, cancellation and fulfillment transitions.
- [ ] **X03.05** — Prevent duplicate orders and inventory oversell.
- [ ] **X03.06** — Expose customer/admin history with appropriate permission and privacy.

## 04 — Verification and acceptance checklist

- [ ] **X03.V01** — Test price tampering, concurrent stock reservation and checkout failure.
- [ ] **X03.V02** — Exercise order state transitions and refund/fulfillment integration.
- [ ] **X03.V03** — Verify customer order isolation.
- [ ] **X03.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **X03.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not trust client-calculated totals or claim shipping/tax rules without stakeholder validation.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
