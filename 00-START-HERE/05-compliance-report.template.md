# DRS compliance report — PROJECT_NAME

> Copy into project `docs/drs/REPORT.md`. This is a template, not proof of compliance. Retain revision-specific reports when helpful. Use one row per required control or verification item; compress only if every control ID remains traceable to evidence.

## Run metadata

- DRS version: 1.0
- Project / repository / branch:
- Mode: DELTA / FULL / DESIGN
- Revision / diff identifier:
- Scope and changed surfaces:
- Environment and tools:
- Date and verifier:
- Baseline failures and constraints:

## Applicability and rollup

| Standard | Applicability | Status | Justification / reference |
|---|---|---|---|
| M01 | REQUIRED | PENDING | Mandatory review |
| A01 | REQUIRED | PENDING | Mandatory topology review |
| S01 | REQUIRED / N/A | PENDING / N/A | Record identity trigger |

In FULL mode list all 87 IDs. In DELTA list baseline, A01, affected standards, unchanged prior evidence if reused, and newly triggered standards. Never leave an affected standard unclassified.

## Control evidence (expand per applicable standard)

| Control | Applicability | Status | Changed/inspected file and line | Command / observation | Actual result | Risk or N/A reason |
|---|---|---|---|---|---|---|
| M01.01 | REQUIRED | PENDING | | | | |
| M01.V01 | REQUIRED | PENDING | | | | |
| M01.G01 | REQUIRED | PENDING | | | | |

A checkbox is not evidence. Record an appropriate manual observation, inspection or test outcome. Redact secrets and personal data. Distinguish mocks/stubs from live verified behavior.

## Verification runs

| Command / manual check | Environment | Exit/observed result | Passed | Failed | Skipped | Evidence location |
|---|---|---|---|---|---|---|
| | | | | | | |

Record exact commands and timestamps, including checks that could not run. Do not treat skipped tests as passed; link sanitized logs or artifacts if available. State if no test-count tool reports a count.

## Deliverables and changes

- Files changed:
- Functional changes:
- Tests added or updated:
- Docs/config updated:
- Existing behavior preserved / changed:
- Migration or compatibility notes:

## Blockers, known limitations and follow-up

| Control | Status | Risk/impact | Missing prerequisite or owner decision | Next step |
|---|---|---|---|---|
| | | | | |

## Release decision

- Decision: CHANGE VERIFIED / READY FOR VERIFIED SCOPE / NOT READY — FAILED / NOT READY — BLOCKED / NOT READY — INCOMPLETE.
- Scope and evidence supporting decision:
- Required unresolved controls:
- Deployment performed: NO unless explicitly authorized; if YES provide verified environment and result.
- Rollback/restore readiness and owner approval if applicable:
