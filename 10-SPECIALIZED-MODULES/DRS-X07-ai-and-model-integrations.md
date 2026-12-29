# DRS-X07 — AI and model integrations

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

LLM, agent, model-assisted search or generated responses.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [B06 — External integrations and webhooks](../05-BACKEND-API/DRS-B06-external-integrations-and-webhooks.md)
- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)
- [M14 — Privacy and data protection assessment](../01-MUST-APPLY/DRS-M14-privacy-and-data-protection-assessment.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **X07.01** — Define intended tasks, limitations and human review requirements.
- [ ] **X07.02** — Treat model inputs and retrieved content as untrusted.
- [ ] **X07.03** — Restrict tools, permissions and external actions by policy.
- [ ] **X07.04** — Protect secrets, private data and prompt context.
- [ ] **X07.05** — Set usage limits, timeouts, fallback and evaluation datasets.
- [ ] **X07.06** — Record output provenance and guard against unsafe or misleading automated actions.

## 04 — Verification and acceptance checklist

- [ ] **X07.V01** — Evaluate representative and adversarial prompts with synthetic data.
- [ ] **X07.V02** — Test permission boundaries, failures and sensitive-data handling.
- [ ] **X07.V03** — Document quality limits and cost estimates.
- [ ] **X07.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **X07.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not grant models unrestricted production access or treat model output as verified fact.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
