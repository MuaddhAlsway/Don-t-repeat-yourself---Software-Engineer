# DRS-M12 — Testing and quality assurance

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M01 — Project scope and acceptance](../01-MUST-APPLY/DRS-M01-project-scope-and-acceptance.md)
- [M15 — Build and release acceptance](../01-MUST-APPLY/DRS-M15-build-and-release-acceptance.md)
- [S07 — Security verification and threat assessment](../03-SECURITY-IDENTITY/DRS-S07-security-verification-and-threat-assessment.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M12.01** — Create or identify the test commands and stable test data.
- [ ] **M12.02** — Add focused unit tests for important rules and regressions.
- [ ] **M12.03** — Add integration tests for critical dependency boundaries where present.
- [ ] **M12.04** — Verify critical user journeys end-to-end where a browser or runtime is available.
- [ ] **M12.05** — Test relevant negative, edge and permission cases.
- [ ] **M12.06** — Keep tests independent, repeatable and isolated from real production data.

## 04 — Verification and acceptance checklist

- [ ] **M12.V01** — Run relevant tests and the broader available regression suite.
- [ ] **M12.V02** — Record exact commands, totals, failures and skipped tests.
- [ ] **M12.V03** — Reproduce a regression test that fails before and passes after when practical.
- [ ] **M12.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M12.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Never mark not-run or skipped tests as passed.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
