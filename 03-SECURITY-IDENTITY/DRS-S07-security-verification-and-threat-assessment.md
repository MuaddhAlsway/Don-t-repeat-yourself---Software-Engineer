# DRS-S07 — Security verification and threat assessment

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

All internet-exposed or sensitive applications; static projects assess exposure proportionally.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M08 — Security baseline](../01-MUST-APPLY/DRS-M08-security-baseline.md)
- [M09 — Input validation](../01-MUST-APPLY/DRS-M09-input-validation.md)
- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)
- [M12 — Testing and quality assurance](../01-MUST-APPLY/DRS-M12-testing-and-quality-assurance.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **S07.01** — Map attack surfaces and threat scenarios to controls.
- [ ] **S07.02** — Prioritize findings by exploitability and real project impact.
- [ ] **S07.03** — Run permitted passive/static scans and local dynamic checks.
- [ ] **S07.04** — Verify injection, XSS, access control, SSRF and upload risks when applicable.
- [ ] **S07.05** — Document excluded surfaces and required independent testing.
- [ ] **S07.06** — Retest remediation and retain sanitized evidence.

## 04 — Verification and acceptance checklist

- [ ] **S07.V01** — Run available security analysis commands with scope recorded.
- [ ] **S07.V02** — Exercise representative negative tests locally.
- [ ] **S07.V03** — Record residual risks and fix evidence.
- [ ] **S07.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **S07.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not exploit external targets, perform unauthorized scans or claim an independent penetration test.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
