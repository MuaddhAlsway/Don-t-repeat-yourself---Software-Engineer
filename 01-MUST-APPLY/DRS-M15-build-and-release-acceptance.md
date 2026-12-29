# DRS-M15 — Build and release acceptance

**Standard:** DRS v1.0 · **Classification:** MANDATORY REVIEW — apply every relevant control

## 01 — Scope and applicability

Every repository and every proposed release.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [M12 — Testing and quality assurance](../01-MUST-APPLY/DRS-M12-testing-and-quality-assurance.md)
- [I02 — Deployment and CD](../08-DEVOPS-INFRASTRUCTURE/DRS-I02-deployment-and-cd.md)
- [O02 — Backups and disaster recovery](../09-OPERATIONS-MAINTENANCE/DRS-O02-backups-and-disaster-recovery.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **M15.01** — Define release gates from applicable profile and project acceptance criteria.
- [ ] **M15.02** — Run install/build/lint/test commands that actually exist.
- [ ] **M15.03** — Confirm critical journeys, security findings and migration compatibility.
- [ ] **M15.04** — Check supported production configuration without publishing secrets.
- [ ] **M15.05** — Record evidence for every selected standard and any unresolved risk.
- [ ] **M15.06** — Require release approval and rollback readiness before any actual production deployment.

## 04 — Verification and acceptance checklist

- [ ] **M15.V01** — Record command results and artifact or build identity.
- [ ] **M15.V02** — Check that required items are VERIFIED or explicitly blocked.
- [ ] **M15.V03** — Mark READY only for the verified scope.
- [ ] **M15.V04** — otherwise NOT READY.
- [ ] **M15.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **M15.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not mark readiness solely because a build succeeds or deploy without authorization.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
