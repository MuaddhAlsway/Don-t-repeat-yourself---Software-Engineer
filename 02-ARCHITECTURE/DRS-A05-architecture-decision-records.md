# DRS-A05 — Architecture decision records

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any nontrivial architectural decision or changed boundary.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [A01 — System topology and architecture selection](../02-ARCHITECTURE/DRS-A01-system-topology-and-architecture-selection.md)
- [M13 — Documentation and handover](../01-MUST-APPLY/DRS-M13-documentation-and-handover.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **A05.01** — Record context, constraints and decision owner.
- [ ] **A05.02** — Compare feasible alternatives including doing nothing.
- [ ] **A05.03** — Document the chosen solution and consequences.
- [ ] **A05.04** — Capture assumptions, scalability and security implications.
- [ ] **A05.05** — Record reversibility and triggers for reconsideration.
- [ ] **A05.06** — Keep decisions consistent with current implementation.

## 04 — Verification and acceptance checklist

- [ ] **A05.V01** — Check decision references against actual files/configuration.
- [ ] **A05.V02** — Review tradeoffs and rejected options.
- [ ] **A05.V03** — Verify obsolete decisions are marked superseded.
- [ ] **A05.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **A05.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not write fictional ADRs implying decisions already approved by stakeholders.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
