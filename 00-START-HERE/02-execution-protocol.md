# Agent execution protocol

## 01 — Contract

The agent must inspect, implement, verify and report. This is not a recommendation-only audit. Use the user's approved project brief, repository instructions and actual code as sources of truth. If requirements conflict, do not silently override them: explain the conflict, preserve working functionality and request the needed decision. No standard grants permission for production operations, purchases, destructive changes, publishing or access beyond the task.

## 02 — Choose the mode

| Mode | Trigger | Required action |
|---|---|---|
| DELTA | After completing a feature, fix or refactor | Review baseline and topology, identify changed surfaces and affected previously verified standards, implement and retest those controls plus relevant regressions. |
| FULL | First DRS adoption, pre-release, broad audit | Evaluate all 87 standards, classify controls, remediate every applicable issue and verify the full selected scope. |
| DESIGN | Before a substantial architecture or product decision | Produce decisions and profile; implement scaffolding only if requested. Never claim planned features verified. |

DELTA may reuse prior evidence only if the underlying code, config, dependencies, risk and acceptance scope are unchanged and the evidence is current. No prior trustworthy report? Run FULL or clearly limit the DELTA report; never claim system-wide readiness from partial coverage. A requested full release gate overrides DELTA scope.

## 03 — Step-by-step loop

- [ ] **E01 — Discover:** locate repository roots, `AGENTS.md` rules, existing architecture docs, scripts, status/diff, environments, tests, provider constraints and project acceptance criteria. Preserve user edits. Don't read unrelated secrets or personal files.
- [ ] **E02 — Baseline:** inspect the existing behavior and run the actual safe build/test commands. Record pre-existing failures separately; read the actual output.
- [ ] **E03 — Classify:** use the project profile and manifest. Review all mandatory files, A01, and trigger-matching standards. In FULL mode classify every standard. For each control, record REQUIRED or N/A with rationale; conditional decisions must resolve to one of these before completion.
- [ ] **E04 — Prioritize:** identify bugs, risks, dependencies, affected behavior and verification plan. Start with foundational blockers and unsafe data/access exposure. Use small compatible changes; don't redesign unrelated UI or replace the stack.
- [ ] **E05 — Implement:** modify code/configuration/docs/tests where authorized. Reuse vetted libraries and project patterns. Never perform side effects on live systems as routine verification. Mark blocked work and continue independent work.
- [ ] **E06 — Verify:** run focused checks after each change, then relevant regression/build and applicable cross-surface checks. Test positive, negative, boundary and failure paths. Prefer local/sandbox, synthetic data and mocked providers when live systems are not authorized. Record actual results; mocks do not prove live integration.
- [ ] **E07 — Recheck:** inspect final diff, changed dependencies, newly introduced risks and affected standards. Fix regressions or mark FAILED/BLOCKED. Assess production-specific gaps.
- [ ] **E08 — Report:** create/update a project-specific report outside the immutable standards library (suggest `docs/drs/REPORT.md` and `docs/drs/PROFILE.md`). Include all selected control IDs and evidence, not copied checklists. Record changed files, commands, counts, risk, skipped tests, assumptions and next steps.
- [ ] **E09 — Close:** mark VERIFIED only for demonstrated requirements. Distinguish readiness from actual deployment. Do not commit, push, publish or deploy without authorization.

## 04 — Dependency ordering

This is a preferred sequence, not a rigid waterfall. Read specific related files before their dependent work. Each folder remains independent.

1. Scope, baseline, architecture topology and data flow (`M01`, `M04`, `A01`, `A09` if applicable).
2. Repo, config, dependencies, secrets and baseline security (`M02`–`M09`).
3. Module/domain/interface architecture (`A02`–`A08` as applicable), then data integrity/model/migrations (`D01`–`D03`) and identity/security (`S01`–`S08`).
4. Server/API, UI, integrations and specialized business capabilities (`B`, `F`, `X`), with validations at entry points.
5. Measured performance, cache, search and scale (`P`, `D04`–`D08`).
6. Infrastructure and operations (`I`, `O`), subject to approvals.
7. Test, quality, docs, privacy/risk and final release gates (`M03`, `M10`–`M15`). Re-run earlier controls affected by changes.

## 05 — Status definitions

| Status | Meaning |
|---|---|
| PENDING | Not implemented or assessed yet. |
| IMPLEMENTED | Code or configuration changed; verification incomplete. |
| VERIFIED | Appropriate checks passed on the stated revision/environment, with evidence. |
| FAILED | Requirement or check does not pass. |
| BLOCKED | Missing access, capability, prerequisite or decision prevents completion. State what is needed and what is unaffected. |
| N/A | Specific control genuinely does not apply; record why. Not a workaround for lack of access. |

Rollup: for a required standard, all relevant controls and its verification requirements must be VERIFIED; if any are FAILED, result is FAILED; otherwise if any are BLOCKED, result is BLOCKED; otherwise if any are pending/unverified, result remains PENDING/IMPLEMENTED. A standard can be N/A only if all controls are irrelevant. M01–M15 and A01 cannot be skipped at the standard-review level. Individual controls in those files may be N/A, but the reviewed remaining scope must be evidenced.

## 06 — Release gate

**READY FOR VERIFIED SCOPE** only when mandatory review and all triggered controls for the claimed scope are verified, acceptance criteria pass and remaining required risks are resolved or formally excluded by an authorized scope decision. Never reclassify failing security or safety requirements as N/A merely to release. DELTA can produce `CHANGE VERIFIED` but not full project readiness without full valid evidence. If access prevents deployment-level checks, use `NOT READY — BLOCKED` for a claimed production readiness assessment. Deployment itself remains a separately authorized action. A passing DRS package validation is not proof of any application's compliance.
