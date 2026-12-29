# 🧭 DRS · Development Requirements Standard

**MU.LAB** · 29 December 2026

![Version 1.0](https://img.shields.io/badge/version-1.0-6366F1?style=flat-square) ![87 standards](https://img.shields.io/badge/standards-87-2563EB?style=flat-square) ![522 implementation controls](https://img.shields.io/badge/implementation-522-0F766E?style=flat-square) ![437 verification and acceptance controls](https://img.shields.io/badge/verification-437-15803D?style=flat-square)

DRS gives AI coding agents a repeatable way to review a repository, fix gaps and show what passed. It works with your existing stack. The agent reads Markdown checklists directly from the repository, so there’s no package to install.

[🤖 Agent prompts](00-START-HERE/04-agent-prompts.md) · [📖 Standards index](00-START-HERE/01-master-index.md) · [⚙️ Execution protocol](00-START-HERE/02-execution-protocol.md) · [📝 Report template](00-START-HERE/05-compliance-report.template.md)

## 🚀 Quick start

1. Copy the entire `DRS/` folder into your project root. Keep this README inside `DRS/` alongside the numbered folders.
2. Open the project in your coding agent and paste the [prompt](00-START-HERE/04-agent-prompts.md) that fits your task.
3. Review the completed [project profile](00-START-HERE/06-project-profile.template.md) and [compliance report](00-START-HERE/05-compliance-report.template.md). Check which files changed, which tests ran and what remains unresolved.

| Your task | Prompt | Expected result |
| --- | --- | --- |
| Adopt DRS or prepare a release | **B · FULL** | Classify all 87 standards, fix applicable gaps and verify the selected scope. |
| Check a feature, fix or refactor | **A · DELTA** | Retest affected controls and relevant regressions. |
| Focus on one standard | **C · Individual module** | Apply the named checklist and review its dependencies. |
| Plan a major design decision | **D · DESIGN** | Record decisions and assumptions. Create scaffolding only if requested. |

> [!IMPORTANT]
> **FULL and DELTA can change project files.**

For ongoing use, append the [optional instructions](00-START-HERE/07-AGENTS-snippet.md) to your project’s existing `AGENTS.md`. Keep project-specific rules intact.

## 🔍 How the agent selects checks

Every review covers **M01–M15** and **A01**. The agent then uses the [applicability profiles](00-START-HERE/03-applicability-profiles.md) and each standard’s trigger to select additional checks. Individual controls can be marked `N/A` with a specific reason.

For example, a static portfolio can skip database checks if it stores no data. Adding a webhook activates [B06 · External integrations and webhooks](05-BACKEND-API/DRS-B06-external-integrations-and-webhooks.md). The agent must then verify how the handler deals with invalid and duplicate events. A useful report links the test and shows that delivering the same event twice produced only one side effect.

## 📚 Standards library

**87 standards** · **522 implementation controls** · **437 verification and acceptance controls**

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

The [machine-readable manifest](00-START-HERE/manifest.json) lists IDs, paths, triggers and controls. Use the [legacy crosswalk](00-START-HERE/09-legacy-crosswalk.md) to locate older requirements.

## 📋 Reading the report

| Status | What it means |
| --- | --- |
| ✅ `VERIFIED` | The check passed with evidence for the stated revision and environment. |
| 🔧 `IMPLEMENTED` | The change exists and still needs verification. |
| ⏳ `PENDING` | Work or assessment remains open. |
| ❌ `FAILED` | The requirement or check failed. |
| 🚫 `BLOCKED` | A missing prerequisite, decision or permission prevents verification. |
| ➖ `N/A` | The report explains why the control does not apply. |

A DELTA review can establish **CHANGE VERIFIED**. Claim **READY FOR VERIFIED SCOPE** only when all required checks and acceptance criteria pass and required risks are resolved or formally excluded by an authorized decision. If missing access prevents production checks, report **NOT READY — BLOCKED** for production.

DRS grants no permission to deploy, spend money, rotate secrets, make destructive changes or access production. The [package verification report](00-START-HERE/10-package-verification.md) covers the library itself. Application readiness requires separate evidence. See [notes and boundaries](00-START-HERE/08-notes-and-boundaries.md) for limitations.
