# DRS-I05 — Containerization

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

When the deployment model or development parity requires containers.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [B03 — Server execution and service lifecycle](../05-BACKEND-API/DRS-B03-server-execution-and-service-lifecycle.md)
- [M07 — Secrets management](../01-MUST-APPLY/DRS-M07-secrets-management.md)
- [I02 — Deployment and CD](../08-DEVOPS-INFRASTRUCTURE/DRS-I02-deployment-and-cd.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **I05.01** — Use trusted, compatible base images and reproducible builds.
- [ ] **I05.02** — Separate build and runtime stages where useful.
- [ ] **I05.03** — Run with least privilege and avoid embedding secrets.
- [ ] **I05.04** — Set resource and health configuration appropriate to runtime.
- [ ] **I05.05** — Keep container context small and persistent data outside ephemeral containers.
- [ ] **I05.06** — Define build, run and cleanup commands.

## 04 — Verification and acceptance checklist

- [ ] **I05.V01** — Build and run image locally if runtime available.
- [ ] **I05.V02** — Inspect image configuration and secret exposure.
- [ ] **I05.V03** — Verify health and graceful shutdown.
- [ ] **I05.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **I05.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not introduce Docker merely because a checklist exists.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
