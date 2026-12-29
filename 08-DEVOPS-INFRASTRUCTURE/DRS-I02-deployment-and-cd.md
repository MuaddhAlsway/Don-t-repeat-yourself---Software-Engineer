# DRS-I02 — Deployment and CD

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

Any deployable project.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [I01 — CI quality gates](../08-DEVOPS-INFRASTRUCTURE/DRS-I01-ci-quality-gates.md)
- [I03 — Hosting and infrastructure provisioning](../08-DEVOPS-INFRASTRUCTURE/DRS-I03-hosting-and-infrastructure-provisioning.md)
- [O02 — Backups and disaster recovery](../09-OPERATIONS-MAINTENANCE/DRS-O02-backups-and-disaster-recovery.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **I02.01** — Document target hosting, build output and runtime command.
- [ ] **I02.02** — Separate staging/prod variables and service credentials.
- [ ] **I02.03** — Define safe rollout, readiness check and smoke-test procedure.
- [ ] **I02.04** — Plan rollback or forward recovery and migration sequencing.
- [ ] **I02.05** — Build immutable or traceable deploy artifacts where supported.
- [ ] **I02.06** — Require human approval for production release unless preauthorized.

## 04 — Verification and acceptance checklist

- [ ] **I02.V01** — Verify build artifact and local/staging start.
- [ ] **I02.V02** — Execute authorized smoke test or mark unavailable deployment checks blocked.
- [ ] **I02.V03** — Review rollback steps against topology.
- [ ] **I02.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **I02.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not deploy, alter live DNS or expose credentials as part of routine remediation without permission.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
