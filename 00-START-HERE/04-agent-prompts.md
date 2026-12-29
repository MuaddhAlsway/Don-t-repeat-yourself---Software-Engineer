# Ready-to-use AI agent prompts

Copy one prompt into a coding agent with authorized access to your repository. Keep DRS as a directory; no need to paste 87 standards into chat.

## Prompt A — After every completed code change (DELTA)

```text
DRS DELTA — APPLY AND VERIFY NOW.

Read DRS/README.md, DRS/00-START-HERE/02-execution-protocol.md, the master index and relevant independent standards. Treat DRS as the engineering quality baseline for the work just completed. Review all files in 01-MUST-APPLY and architecture A01; identify every changed or affected module and applicable security, architecture, frontend, backend, data, scalability, infrastructure, operational or feature standard. Use prior compliance evidence only where scope and implementation are unchanged.

Inspect the repository and current changes first. Classify controls, implement all applicable remediation directly, preserve existing product behavior and stack, and run concrete tests. Don't add technologies without a justified requirement. Don't stop at recommendations, ask for avoidable approvals, fabricate evidence or mark skipped tests passed. Respect repo instructions and external action boundaries; do not deploy, spend, modify production or destroy data without authorization. If a necessary prerequisite cannot be accessed, mark BLOCKED and continue independent tasks.

Return the change, exact test commands/results, affected standard/control IDs and evidence, blocked items and residual risk. Save/update the project DRS report. Do not claim whole-project readiness from a DELTA check.
```

## Prompt B — Full repository remediation / pre-release (FULL)

```text
DRS FULL — IMPLEMENT, TEST, VERIFY.

Read DRS/README.md, all 00-START-HERE execution guidance, and the complete master index. Inspect the entire authorized repository and establish baseline behavior. Fill the project profile. Review the 15 mandatory files and A01, and evaluate all 87 standards for applicability with justification. Read each triggered standards file and create a control-level gap assessment. Remediate every applicable missing control in dependency order, preserving existing conventions, architecture and intended behavior. Complete and run available local/sandbox tests, checks, build and relevant regression suites; record exactly what was tested and what was not.

Do not make unnecessary architectural changes or provision unapproved services. Do not deploy, send real messages, charge accounts, alter production, modify credentials or execute destructive migrations without authorization. Mark missing-access work BLOCKED; continue independent work. Distinguish implemented from verified. Record each standard, relevant controls, changed paths, test evidence, failures/skips, N/A reasons and remaining risks in docs/drs/REPORT.md. Release readiness is NOT READY while required controls are unresolved. Do not stop at an audit-only report unless blocked from implementation.
```

## Prompt C — Apply an individual module

```text
Apply DRS-<ID> to the current repository. Read the corresponding file from DRS/00-START-HERE/01-master-index.md, plus the execution protocol and relevant linked standards. Inspect existing implementation, determine applicability, remediate missing controls, run focused verification and affected regression checks, and update the DRS report with evidence. Do not duplicate unrelated standards or add infrastructure if unjustified. Respect production and spending boundaries. Report VERIFIED, FAILED, BLOCKED or N/A based on actual evidence.
```

## Prompt D — Architecture before building

```text
DRS DESIGN — read the project brief and DRS/02-ARCHITECTURE plus M01 and the profile selector. Produce the simplest suitable topology, module and interface boundaries, data-flow map, key architectural decisions and implementation sequence. Evaluate authentication, authorization, data and deployment implications. State assumptions and decision points. Include technology tradeoffs; use the approved stack or ask only for blocking decisions. Do not implement irreversible or paid infrastructure without approval and do not claim planned capabilities are verified.
```
