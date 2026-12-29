# DRS-S06 — Transport cryptography and key custody

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Networked services, encryption requirements or signed messages.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M07 — Secrets management](../01-MUST-APPLY/DRS-M07-secrets-management.md)
- [I04 — Networking and DNS](../08-DEVOPS-INFRASTRUCTURE/DRS-I04-networking-and-dns.md)
- [M08 — Security baseline](../01-MUST-APPLY/DRS-M08-security-baseline.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **S06.01** — Require HTTPS for deployed sensitive traffic and verify certificates.
- [ ] **S06.02** — Use established libraries and provider-managed cryptography as appropriate.
- [ ] **S06.03** — Classify data needing encryption in storage and backups.
- [ ] **S06.04** — Document key custody, scope, rotation and recovery.
- [ ] **S06.05** — Validate signatures with correct algorithm and key selection.
- [ ] **S06.06** — Avoid leaking decrypted data through logs or caches.

## 04 — Verification and acceptance checklist

- [ ] **S06.V01** — Inspect TLS/deployment configuration available to the agent.
- [ ] **S06.V02** — Test expected verification failure for invalid signatures.
- [ ] **S06.V03** — Review approved key storage and backup handling.
- [ ] **S06.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **S06.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not roll custom cryptography, bypass certificate validation or rotate production keys unapproved.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
