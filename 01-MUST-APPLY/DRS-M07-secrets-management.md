# DRS-M07 — Secrets management

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository, even if no secrets exist.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S06 — Transport cryptography and key custody](../03-SECURITY-IDENTITY/DRS-S06-transport-cryptography-and-key-custody.md)
- [M08 — Security baseline](../01-MUST-APPLY/DRS-M08-security-baseline.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M07.01** — Scan tracked files and changed artifacts for secrets.
- [ ] **M07.02** — Keep credentials outside source, logs, browser bundles and samples.
- [ ] **M07.03** — Limit credential access and scopes.
- [ ] **M07.04** — Use environment injection or approved secret store according to deployment.
- [ ] **M07.05** — Document owner and rotation/revocation process without secret values.
- [ ] **M07.06** — If an actual leak is found, block unsafe publication and request authorized remediation.

## 04 — Verification and acceptance checklist

- [ ] **M07.V01** — Run available secret scanning on working tree and relevant history.
- [ ] **M07.V02** — Inspect client bundle and logs for sensitive tokens.
- [ ] **M07.V03** — Verify placeholders, not actual credentials, in docs.
- [ ] **M07.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M07.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not print, test with, rotate or commit real secrets without authorization.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
