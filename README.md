<sub>MU.LAB　 /　 ENGINEERING STANDARDS　 /　 V1.0　 ·　 29 DEC 2026</sub>

# 🧭 Development Requirements Standard

**DRS helps AI coding agents decide what to check, fix what’s missing and leave evidence you can review.**

Keep the library in your repository. Your agent reads the Markdown files, follows your project’s conventions and runs the checks your software needs. No installation or specific framework required.

![Version 1.0](https://img.shields.io/badge/version-1.0-57534E?style=flat-square) ![87 standards](https://img.shields.io/badge/standards-87-64748B?style=flat-square) ![522 implementation controls](https://img.shields.io/badge/implementation-522-0F766E?style=flat-square) ![437 verification and acceptance controls](https://img.shields.io/badge/verification-437-56765D?style=flat-square)

[**🤖 Open prompts**](00-START-HERE/04-agent-prompts.md)　 ·　 [Browse standards](00-START-HERE/01-master-index.md)　 ·　 [Report template](00-START-HERE/05-compliance-report.template.md)

---

## 🚀 Start a review

> [!TIP]
> **First time here?** Copy the entire `DRS/` folder into your project root. Then give your coding agent [Prompt B](00-START-HERE/04-agent-prompts.md#prompt-b--full-repository-remediation--pre-release-full) to establish a baseline for future changes.

### Choose the task

| I want to… | Use | What the agent does |
| :--- | :--- | :--- |
| Prepare a release or adopt DRS | **B** · `FULL` | Evaluates all 87 standards, fixes applicable gaps and verifies the selected scope. |
| Check a recent fix or feature | **A** · `DELTA` | Traces the change through affected modules and runs regression checks. |
| Review one area in depth | **C** · Module | Applies a named standard and checks its dependencies. |
| Plan before building | **D** · `DESIGN` | Records decisions and assumptions. Creates scaffolding only on request. |

Copy your selection from the [prompt library](00-START-HERE/04-agent-prompts.md) into an agent with access to your project. Leave the checklists on disk so the agent can read them as needed.

<details>
<summary><strong>📁 Where should the files go?</strong></summary>

```text
your-project/
├── README.md                 Your project overview
├── AGENTS.md                 Your agent instructions, if present
└── DRS/
    ├── README.md             This guide
    ├── 00-START-HERE/        Prompts, templates and index
    ├── 01-MUST-APPLY/        Core requirements
    ├── 02-ARCHITECTURE/      Topology and design decisions
    └── …                     Keep folders 03 through 10 here too
```

For repeat reviews, append the [DRS instructions](00-START-HERE/07-AGENTS-snippet.md) to your existing `AGENTS.md`. Preserve the project’s own rules.

</details>

> [!IMPORTANT]
> **FULL and DELTA can edit project files.** Deployment, spending, destructive changes, secret rotation and production access require separate authorization.

## 🔎 How a review works

**01　·　Establish the baseline**<br>
The agent reads the repository instructions, inspects the current changes and runs available checks. It records existing failures separately so you can see what changed.

**02　·　Decide what applies**<br>
Every review covers the [15 core standards](01-MUST-APPLY/README.md) and [A01 · System topology](02-ARCHITECTURE/DRS-A01-system-topology-and-architecture-selection.md). The agent uses the [project profile](00-START-HERE/06-project-profile.template.md) and [applicability guide](00-START-HERE/03-applicability-profiles.md) to select the rest.

**03　·　Fix and verify**<br>
The agent works through dependencies, makes the authorized changes and reruns affected checks. The [report](00-START-HERE/05-compliance-report.template.md) connects each result to a control ID, a revision and the evidence behind it.

<details>
<summary><strong>💡 Example · What happens when a webhook arrives twice?</strong></summary>

A provider retries a delivery after a timeout. Your application receives the same event twice. The behavior you want is *one event, one update.*

| Step | What to look for |
| :--- | :--- |
| **Select** | A webhook activates [B06 · External integrations and webhooks](05-BACKEND-API/DRS-B06-external-integrations-and-webhooks.md). |
| **Implement** | Under `B06.04`, verify authenticity, guard against replay and make repeat deliveries safe. |
| **Test** | Under `B06.V02`, send an invalid event and deliver a valid event twice in a mock or authorized sandbox. |
| **Prove** | Record the command and observed results. Did the invalid event leave state unchanged? Did the valid event produce exactly one update? |

These are expected outcomes. Only an actual test run can establish what passed.

</details>

## 📚 Standards library

**16 standards always receive a review.** The other **71** depend on your project. A static portfolio can skip database migrations when it has no database. A store that takes payments brings additional requirements into scope.

| Area | Standards | What it covers |
| --- | ---: | --- |
| 📌 [Core requirements](01-MUST-APPLY/README.md) | 15 | Scope, repository practices, testing and release |
| 🏗️ [Architecture](02-ARCHITECTURE/README.md) | 9 | Topology, module boundaries and service contracts |
| 🔐 [Security and identity](03-SECURITY-IDENTITY/README.md) | 8 | Authentication, permissions and privileged actions |
| 🎨 [Frontend experience](04-FRONTEND-EXPERIENCE/README.md) | 9 | Responsive layouts, accessibility, localization and SEO |
| ⚙️ [Backend and API](05-BACKEND-API/README.md) | 9 | APIs, jobs, files, webhooks and notifications |
| 🗄️ [Data and search](06-DATA-SEARCH/README.md) | 8 | Integrity, migrations, queries, caching and storage |
| ⚡ [Performance and scalability](07-PERFORMANCE-SCALABILITY/README.md) | 5 | Profiling, capacity and load balancing |
| ☁️ [DevOps and infrastructure](08-DEVOPS-INFRASTRUCTURE/README.md) | 6 | CI/CD, DNS, containers and deployment |
| 🛠️ [Operations and maintenance](09-OPERATIONS-MAINTENANCE/README.md) | 6 | Monitoring, backups, incidents and service objectives |
| 🧩 [Specialized modules](10-SPECIALIZED-MODULES/README.md) | 12 | Payments, subscriptions, booking, commerce, learning and AI |

[Full index](00-START-HERE/01-master-index.md)　 ·　 [JSON manifest](00-START-HERE/manifest.json)　 ·　 [Legacy crosswalk](00-START-HERE/09-legacy-crosswalk.md)

## 📋 Read the evidence

> [!NOTE]
> **Implemented** means the change exists. **Verified** means the relevant checks passed on a recorded revision and environment.

Before accepting a report, check these three things.

- [ ] **Scope** — Can you tell which behavior changed and why each excluded control was skipped?
- [ ] **Evidence** — Can you find the exact commands, observed results and affected files?
- [ ] **Open work** — Are failures, missing access and remaining risks easy to identify?

<details>
<summary><strong>🏷️ All six report statuses</strong></summary>

| Status | What it means |
| --- | --- |
| ✅ `VERIFIED` | The check passed with evidence for the stated revision and environment. |
| 🔧 `IMPLEMENTED` | The change exists and still needs verification. |
| ⏳ `PENDING` | Work or assessment remains open. |
| ❌ `FAILED` | The requirement or check failed. |
| 🚫 `BLOCKED` | A missing prerequisite, decision or permission prevents verification. |
| ➖ `N/A` | The report explains why the control does not apply. |

</details>

### Make the release decision

- **Change verified** · A `DELTA` review can support `CHANGE VERIFIED` for the tested change. A wider claim needs current evidence for the wider scope.
- **Ready for verified scope** · Use `READY FOR VERIFIED SCOPE` when all required checks and acceptance criteria pass and remaining risks are resolved or formally excluded by an authorized scope decision.
- **Blocked** · Use `NOT READY — BLOCKED` when missing access prevents required production checks. Record the missing prerequisite and continue independent checks.

---

**MU.LAB**　 ·　 [Execution protocol](00-START-HERE/02-execution-protocol.md)　 ·　 [Notes and boundaries](00-START-HERE/08-notes-and-boundaries.md)　 ·　 [Package verification](00-START-HERE/10-package-verification.md)

<sub>Package verification covers the DRS library itself. Each application needs its own evidence.</sub>
