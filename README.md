# DRS — Development Requirements Standard

**Version 1.0 | MU.LAB reusable engineering standards | 29 December 2026**

DRS is a modular, stack-independent engineering checklist library for AI coding agents. It applies to greenfield projects, existing repositories, and changes completed by another agent. Its goal is to make actual implementation and verification repeatable—not to force a technology stack or certify a system automatically.

## Start immediately

1. Extract the `DRS/` directory into the repository root, next to its existing README and AGENTS.md.
2. Give the coding agent the [ready-to-use execution prompt](00-START-HERE/04-agent-prompts.md). Choose DELTA after a normal change or FULL for a complete repository audit/release.
3. The agent reads the [execution protocol](00-START-HERE/02-execution-protocol.md), evaluates the [master index](00-START-HERE/01-master-index.md), fills the [project profile](00-START-HERE/06-project-profile.template.md), and implements all applicable missing controls. Architecture topology is always reviewed.
4. Require the [compliance report](00-START-HERE/05-compliance-report.template.md) with evidence. A failed or not-run test is never treated as passed.

Optional: append the short [repository instruction snippet](00-START-HERE/07-AGENTS-snippet.md) to the existing root `AGENTS.md` without replacing project-specific instructions. Do not copy the DRS contents into one enormous prompt; read relevant independent files from disk.

## Folder map

| Folder | Purpose | Selection |
|---|---|---|
| [00-START-HERE](00-START-HERE/01-master-index.md) | Execution protocol, profiles, prompts, reports and notes | Read first |
| [01-MUST-APPLY](01-MUST-APPLY/README.md) | Project, repository, code, safety, testing, release | Always review all 15 |
| [02-ARCHITECTURE](02-ARCHITECTURE/README.md) | Topology, modules, data, boundaries, design decisions, services | A01 always; others if triggered |
| [03-SECURITY-IDENTITY](03-SECURITY-IDENTITY/README.md) | Identity, authorization, security testing, privileged actions | Conditional |
| [04-FRONTEND-EXPERIENCE](04-FRONTEND-EXPERIENCE/README.md) | Frontend, UI/UX, responsiveness, accessibility, localization, SEO | Conditional |
| [05-BACKEND-API](05-BACKEND-API/README.md) | REST, contracts, runtime, jobs, files, webhooks, notifications | Conditional |
| [06-DATA-SEARCH](06-DATA-SEARCH/README.md) | Database, integrity, migrations, queries, cache, storage, search | Conditional |
| [07-PERFORMANCE-SCALABILITY](07-PERFORMANCE-SCALABILITY/README.md) | Web/backend profiling, capacity, load balancing, edge | Conditional |
| [08-DEVOPS-INFRASTRUCTURE](08-DEVOPS-INFRASTRUCTURE/README.md) | CI, CD, deployment, DNS, containers, infrastructure | Conditional |
| [09-OPERATIONS-MAINTENANCE](09-OPERATIONS-MAINTENANCE/README.md) | Observability, backups, maintenance, budgets, incidents, SLOs | Conditional |
| [10-SPECIALIZED-MODULES](10-SPECIALIZED-MODULES/README.md) | Payments, LMS, booking, e-commerce, subscriptions, AI and more | Feature-based |

**87 independent standards · 522 implementation controls · 437 verification and acceptance controls.** All standards have stable IDs, scope, triggers, related files, implementation checkboxes, verification checkboxes, prohibited practice and evidence rules. Folder indexes are navigation, not duplicated standards.

## Important constraints

- A static portfolio does not need authentication, Redis, a database, queues, Docker, or load balancing unless actual requirements justify them.
- DRS complements approved project requirements, existing architecture, and security/regulatory obligations. It is not a substitute for project-specific threat assessment, legal review, production access, or independent QA.
- Use existing stack conventions. React/Vite, Node/Express, MongoDB, PostgreSQL and other stacks can all follow DRS; none is compulsory.
- Implement immediately within the authorized repository, but stop before external spending, live deployment, destructive changes, secret rotation, or unauthorized production access.
- For a full audit, do not call the repository ready while required checks are unverified, blocked, failed, or unresolved.

See [notes and limitations](00-START-HERE/08-notes-and-boundaries.md) and [legacy crosswalk](00-START-HERE/09-legacy-crosswalk.md).

Package validation: [verification report](00-START-HERE/10-package-verification.md).
