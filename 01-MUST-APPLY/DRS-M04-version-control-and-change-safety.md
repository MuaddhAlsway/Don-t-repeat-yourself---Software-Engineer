# DRS-M04 — Version control and change safety

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository; if Git is absent, record change provenance locally.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M15 — Build and release acceptance](../01-MUST-APPLY/DRS-M15-build-and-release-acceptance.md)
- [I01 — CI quality gates](../08-DEVOPS-INFRASTRUCTURE/DRS-I01-ci-quality-gates.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M04.01** — Inspect current changes and distinguish user work.
- [ ] **M04.02** — Preserve uncommitted changes and project history.
- [ ] **M04.03** — Use focused changes with a coherent rationale.
- [ ] **M04.04** — Check ignore rules for secrets, caches and generated outputs.
- [ ] **M04.05** — Document migration and breaking change steps.
- [ ] **M04.06** — Capture a final diff summary and known risks.

## 04 — Verification and acceptance checklist

- [ ] **M04.V01** — Inspect status and diff before and after.
- [ ] **M04.V02** — Check generated and secret files are excluded.
- [ ] **M04.V03** — Verify intended files changed and no unrelated edits.
- [ ] **M04.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M04.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Never reset, force-push, commit or publish without authorization.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
