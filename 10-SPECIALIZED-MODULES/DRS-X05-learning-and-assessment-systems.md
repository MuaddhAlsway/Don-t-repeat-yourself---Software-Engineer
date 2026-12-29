# DRS-X05 — Learning and assessment systems

**Standard:** DRS v1.0 · **Classification:** CONDITIONAL — required when the trigger matches

## 01 — Scope and applicability

LMS, courses, enrollments, quizzes or grading.

Apply the controls to the actual system. If a control is irrelevant, record a specific reason. A matching trigger makes the applicable controls required. Review this file alongside the [execution protocol](../00-START-HERE/02-execution-protocol.md). Related standards own their own controls; do not copy them into this checklist.

## 02 — Related standards

- [S02 — Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md)
- [A03 — Domain and business logic](../02-ARCHITECTURE/DRS-A03-domain-and-business-logic.md)
- [D02 — Data integrity and concurrency](../06-DATA-SEARCH/DRS-D02-data-integrity-and-concurrency.md)

These are related scopes, not automatic mandates to install technologies. Resolve prerequisites before modifying dependent functionality.

## 03 — Implementation checklist

- [ ] **X05.01** — Model courses, content access, enrollment and progress rules.
- [ ] **X05.02** — Define student/instructor/admin permission boundaries.
- [ ] **X05.03** — Persist attempts, grading logic, time limits and completion state.
- [ ] **X05.04** — Handle interrupted sessions and repeat attempts according to policy.
- [ ] **X05.05** — Expose feedback, results and certificates only to eligible actors.
- [ ] **X05.06** — Protect assessment data and instructor/student isolation.

## 04 — Verification and acceptance checklist

- [ ] **X05.V01** — Test enrollment and learning progression.
- [ ] **X05.V02** — Exercise assessment timer, scoring, grading and feedback.
- [ ] **X05.V03** — Verify unauthorized content/attempt access and cross-instructor isolation.
- [ ] **X05.G01** — Every applicable implementation control has evidence from the current revision; every irrelevant control has a reason.
- [ ] **X05.G02** — Limitations, failures and missing access are explicitly recorded. No production or cross-tenant test without permission.

## 05 — Prohibited practice

Do not fabricate scores or rely on client-only grading where integrity matters.

## 06 — Agent evidence

Use the [compliance report template](../00-START-HERE/05-compliance-report.template.md). Report control IDs, applicability, status, changed file paths, exact verification commands and outcome, and remaining risk. Do not copy secret values or personal data into evidence. A checked box means verified, not merely edited. This standard does not authorize external actions.
