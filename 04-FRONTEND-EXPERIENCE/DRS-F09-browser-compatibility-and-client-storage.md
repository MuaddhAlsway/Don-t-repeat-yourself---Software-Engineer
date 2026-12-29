# DRS-F09 — Browser compatibility and client storage

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Browser UI using storage, cookies, browser APIs or advanced capabilities.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S03 — Session and browser request protections](../03-SECURITY-IDENTITY/DRS-S03-session-and-browser-request-protections.md)
- [F01 — Frontend architecture](../04-FRONTEND-EXPERIENCE/DRS-F01-frontend-architecture.md)
- [X09 — Progressive web apps and offline sync](../10-SPECIALIZED-MODULES/DRS-X09-progressive-web-apps-and-offline-sync.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **F09.01** — Define supported browser/device baseline.
- [ ] **F09.02** — Use feature detection and fallbacks where needed.
- [ ] **F09.03** — Classify data allowed in local/session storage.
- [ ] **F09.04** — Keep storage keys versioned where schema changes matter.
- [ ] **F09.05** — Handle storage failures, offline states and refresh recovery safely.
- [ ] **F09.06** — Verify no persistent client secrets or data leak across account changes.

## 04 — Verification and acceptance checklist

- [ ] **F09.V01** — Test supported browsers available to agent.
- [ ] **F09.V02** — Exercise refresh, storage denial and account change where relevant.
- [ ] **F09.V03** — Inspect client storage and document browser coverage.
- [ ] **F09.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **F09.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not assume localStorage is secure or promise compatibility with untested browsers.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
