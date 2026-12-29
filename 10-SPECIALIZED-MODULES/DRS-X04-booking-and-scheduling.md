# DRS-X04 — Booking and scheduling

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Appointments, reservations, seats, booths or time-based capacity.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [D02 — Data integrity and concurrency](../06-DATA-SEARCH/DRS-D02-data-integrity-and-concurrency.md)
- [A03 — Domain and business logic](../02-ARCHITECTURE/DRS-A03-domain-and-business-logic.md)
- [B07 — Notifications](../05-BACKEND-API/DRS-B07-notifications.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **X04.01** — Model resources, capacity, availability and time-zone policy.
- [ ] **X04.02** — Define holds, expiration, confirmation and cancellation.
- [ ] **X04.03** — Make conflicts and double-booking impossible under expected concurrency.
- [ ] **X04.04** — Handle local time and daylight-saving transitions where relevant.
- [ ] **X04.05** — Define reminders, no-show and rescheduling rules.
- [ ] **X04.06** — Expose authorized calendars and admin recovery operations.

## 04 — Verification and acceptance checklist

- [ ] **X04.V01** — Test overlapping/concurrent bookings and hold expiry.
- [ ] **X04.V02** — Test timezone boundaries and reschedule/cancel flows.
- [ ] **X04.V03** — Verify customer/resource visibility and notifications.
- [ ] **X04.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **X04.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not rely only on frontend availability checks to prevent double booking.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
