# Complete standards index

All 87 standards must be *evaluated* for applicability in FULL mode. Apply the mandatory review baseline and A01, and select triggered standards. Never implement irrelevant technology.

## 01-MUST-APPLY (15)

Mandatory review on every project and after every code change. Truly irrelevant individual controls need explicit justification; source code or deployment access may be blocked.

| ID | Independent checklist | When to apply |
|---|---|---|
| M01 | [Project scope and acceptance](../01-MUST-APPLY/DRS-M01-project-scope-and-acceptance.md) | Every repository, including static websites. |
| M02 | [Repository structure](../01-MUST-APPLY/DRS-M02-repository-structure.md) | Every repository. |
| M03 | [Code quality](../01-MUST-APPLY/DRS-M03-code-quality.md) | Every repository. |
| M04 | [Version control and change safety](../01-MUST-APPLY/DRS-M04-version-control-and-change-safety.md) | Every repository; if Git is absent, record change provenance locally. |
| M05 | [Dependencies and supply chain](../01-MUST-APPLY/DRS-M05-dependencies-and-supply-chain.md) | Every repository; static zero-dependency projects explicitly document that fact. |
| M06 | [Configuration and environments](../01-MUST-APPLY/DRS-M06-configuration-and-environments.md) | Every repository. |
| M07 | [Secrets management](../01-MUST-APPLY/DRS-M07-secrets-management.md) | Every repository, even if no secrets exist. |
| M08 | [Security baseline](../01-MUST-APPLY/DRS-M08-security-baseline.md) | Every repository; assess attack surfaces even for static sites. |
| M09 | [Input validation](../01-MUST-APPLY/DRS-M09-input-validation.md) | Every project that handles input; otherwise demonstrate no untrusted entry points. |
| M10 | [Error handling](../01-MUST-APPLY/DRS-M10-error-handling.md) | Every repository. |
| M11 | [Reliability baseline](../01-MUST-APPLY/DRS-M11-reliability-baseline.md) | Every repository; controls apply to failure-prone operations. |
| M12 | [Testing and quality assurance](../01-MUST-APPLY/DRS-M12-testing-and-quality-assurance.md) | Every repository. |
| M13 | [Documentation and handover](../01-MUST-APPLY/DRS-M13-documentation-and-handover.md) | Every repository. |
| M14 | [Privacy and data protection assessment](../01-MUST-APPLY/DRS-M14-privacy-and-data-protection-assessment.md) | Every repository; data-handling controls apply when data is collected. |
| M15 | [Build and release acceptance](../01-MUST-APPLY/DRS-M15-build-and-release-acceptance.md) | Every repository and every proposed release. |

## 02-ARCHITECTURE (9)

Inspect and document architecture first. A01 is mandatory; select remaining standards based on existing topology and complexity.

| ID | Independent checklist | When to apply |
|---|---|---|
| A01 | [System topology and architecture selection](../02-ARCHITECTURE/DRS-A01-system-topology-and-architecture-selection.md) | All projects must document a topology; topology complexity is conditional. |
| A02 | [Modularity and layered design](../02-ARCHITECTURE/DRS-A02-modularity-and-layered-design.md) | Any project with multiple components or modules. |
| A03 | [Domain and business logic](../02-ARCHITECTURE/DRS-A03-domain-and-business-logic.md) | Applications with domain rules or state transitions. |
| A04 | [System interfaces and dependency contracts](../02-ARCHITECTURE/DRS-A04-system-interfaces-and-dependency-contracts.md) | Systems with internal or external module boundaries. |
| A05 | [Architecture decision records](../02-ARCHITECTURE/DRS-A05-architecture-decision-records.md) | Any nontrivial architectural decision or changed boundary. |
| A06 | [Distributed and service architecture](../02-ARCHITECTURE/DRS-A06-distributed-and-service-architecture.md) | Multiple independently deployed services or a justified plan for them. |
| A07 | [Event-driven architecture](../02-ARCHITECTURE/DRS-A07-event-driven-architecture.md) | When domain events or asynchronous messaging improve decoupling. |
| A08 | [Multi-tenant architecture](../02-ARCHITECTURE/DRS-A08-multi-tenant-architecture.md) | Systems serving distinct customer organizations or isolation domains. |
| A09 | [Data flow and system modeling](../02-ARCHITECTURE/DRS-A09-data-flow-and-system-modeling.md) | Systems handling persistent, transferred or sensitive data. |

## 03-SECURITY-IDENTITY (8)

Apply triggered identity and higher-risk controls, in addition to the universal security baseline.

| ID | Independent checklist | When to apply |
|---|---|---|
| S01 | [Authentication](../03-SECURITY-IDENTITY/DRS-S01-authentication.md) | Login, identity or privileged anonymous-to-authenticated transitions. |
| S02 | [Authorization](../03-SECURITY-IDENTITY/DRS-S02-authorization.md) | Any role, privileged action, resource ownership or nonpublic data. |
| S03 | [Session and browser request protections](../03-SECURITY-IDENTITY/DRS-S03-session-and-browser-request-protections.md) | Browser-based authenticated sessions or cross-origin APIs. |
| S04 | [Rate limiting and abuse prevention](../03-SECURITY-IDENTITY/DRS-S04-rate-limiting-and-abuse-prevention.md) | Exposed APIs, forms, auth or abuse-sensitive user actions. |
| S05 | [Audit trail](../03-SECURITY-IDENTITY/DRS-S05-audit-trail.md) | Sensitive business actions, privileges, financial records or compliance requirements. |
| S06 | [Transport cryptography and key custody](../03-SECURITY-IDENTITY/DRS-S06-transport-cryptography-and-key-custody.md) | Networked services, encryption requirements or signed messages. |
| S07 | [Security verification and threat assessment](../03-SECURITY-IDENTITY/DRS-S07-security-verification-and-threat-assessment.md) | All internet-exposed or sensitive applications; static projects assess exposure proportionally. |
| S08 | [Admin and privileged operations](../03-SECURITY-IDENTITY/DRS-S08-admin-and-privileged-operations.md) | Admin dashboards, support tools, management APIs or impersonation features. |

## 04-FRONTEND-EXPERIENCE (9)

Select for any user-facing application or site according to capabilities and audience.

| ID | Independent checklist | When to apply |
|---|---|---|
| F01 | [Frontend architecture](../04-FRONTEND-EXPERIENCE/DRS-F01-frontend-architecture.md) | Any browser or client UI. |
| F02 | [Design system and visual consistency](../04-FRONTEND-EXPERIENCE/DRS-F02-design-system-and-visual-consistency.md) | Any project with multiple UI elements or a supplied design. |
| F03 | [Navigation and interaction states](../04-FRONTEND-EXPERIENCE/DRS-F03-navigation-and-interaction-states.md) | Any interactive UI. |
| F04 | [Responsive layout](../04-FRONTEND-EXPERIENCE/DRS-F04-responsive-layout.md) | Any UI intended for varying viewports. |
| F05 | [Accessibility](../04-FRONTEND-EXPERIENCE/DRS-F05-accessibility.md) | Any user-facing interface; target WCAG AA with applicable criteria. |
| F06 | [Localization and RTL](../04-FRONTEND-EXPERIENCE/DRS-F06-localization-and-rtl.md) | Multilingual, local-market or locale-sensitive interfaces. |
| F07 | [SEO and public discoverability](../04-FRONTEND-EXPERIENCE/DRS-F07-seo-and-public-discoverability.md) | Public indexable web pages. |
| F08 | [Forms and accessible data entry](../04-FRONTEND-EXPERIENCE/DRS-F08-forms-and-accessible-data-entry.md) | Any user input form. |
| F09 | [Browser compatibility and client storage](../04-FRONTEND-EXPERIENCE/DRS-F09-browser-compatibility-and-client-storage.md) | Browser UI using storage, cookies, browser APIs or advanced capabilities. |

## 05-BACKEND-API (9)

Select according to the server interfaces, jobs, files, notifications and integrations actually used.

| ID | Independent checklist | When to apply |
|---|---|---|
| B01 | [REST API design](../05-BACKEND-API/DRS-B01-rest-api-design.md) | HTTP resource APIs. |
| B02 | [API contracts and compatibility](../05-BACKEND-API/DRS-B02-api-contracts-and-compatibility.md) | Public or independently consumed APIs, including non-REST interfaces. |
| B03 | [Server execution and service lifecycle](../05-BACKEND-API/DRS-B03-server-execution-and-service-lifecycle.md) | Any backend server or API runtime. |
| B04 | [Background jobs and scheduling](../05-BACKEND-API/DRS-B04-background-jobs-and-scheduling.md) | Work that needs asynchronous execution, recurring tasks or delayed processing. |
| B05 | [Real-time communication](../05-BACKEND-API/DRS-B05-real-time-communication.md) | WebSocket, SSE, subscriptions or live updates. |
| B06 | [External integrations and webhooks](../05-BACKEND-API/DRS-B06-external-integrations-and-webhooks.md) | Third-party API, external service or webhook usage. |
| B07 | [Notifications](../05-BACKEND-API/DRS-B07-notifications.md) | Email, SMS, push or in-app notifications. |
| B08 | [File upload and download](../05-BACKEND-API/DRS-B08-file-upload-and-download.md) | User files, generated exports or media handling. |
| B09 | [Data import and export workflows](../05-BACKEND-API/DRS-B09-data-import-and-export-workflows.md) | CSV, spreadsheets, bulk migration, downloadable reports or user exports. |

## 06-DATA-SEARCH (8)

Select when the system has persistent records, caching, search, migrations or storage.

| ID | Independent checklist | When to apply |
|---|---|---|
| D01 | [Database modeling and persistence](../06-DATA-SEARCH/DRS-D01-database-modeling-and-persistence.md) | Any persistent application data store. |
| D02 | [Data integrity and concurrency](../06-DATA-SEARCH/DRS-D02-data-integrity-and-concurrency.md) | Mutable persistent data or concurrent operations. |
| D03 | [Migrations and schema evolution](../06-DATA-SEARCH/DRS-D03-migrations-and-schema-evolution.md) | Persistent schema or stored data changes. |
| D04 | [Query optimization and connection management](../06-DATA-SEARCH/DRS-D04-query-optimization-and-connection-management.md) | Applications querying a data service. |
| D05 | [Caching and invalidation](../06-DATA-SEARCH/DRS-D05-caching-and-invalidation.md) | Measured repeat access, expensive reads or edge/browser asset caching. |
| D06 | [Search and indexing](../06-DATA-SEARCH/DRS-D06-search-and-indexing.md) | Search, discovery, faceting or large dataset filtering. |
| D07 | [Data retention and lifecycle](../06-DATA-SEARCH/DRS-D07-data-retention-and-lifecycle.md) | Systems storing business, user, analytics or temporary data. |
| D08 | [Object storage and media delivery](../06-DATA-SEARCH/DRS-D08-object-storage-and-media-delivery.md) | Media, uploaded objects, downloadable artifacts or large static assets. |

## 07-PERFORMANCE-SCALABILITY (5)

Select by workload, measured bottlenecks, latency and availability goals—not technology preference.

| ID | Independent checklist | When to apply |
|---|---|---|
| P01 | [Web performance and asset optimization](../07-PERFORMANCE-SCALABILITY/DRS-P01-web-performance-and-asset-optimization.md) | Browser-delivered websites and web apps. |
| P02 | [Backend performance and profiling](../07-PERFORMANCE-SCALABILITY/DRS-P02-backend-performance-and-profiling.md) | Server/API workload with latency or throughput requirements. |
| P03 | [Capacity planning and horizontal scaling](../07-PERFORMANCE-SCALABILITY/DRS-P03-capacity-planning-and-horizontal-scaling.md) | Expected traffic/growth exceeds simple single-instance capacity or availability requires redundancy. |
| P04 | [Load balancing and traffic distribution](../07-PERFORMANCE-SCALABILITY/DRS-P04-load-balancing-and-traffic-distribution.md) | Multiple healthy service instances or redundant upstreams serve traffic. |
| P05 | [Content delivery and edge strategy](../07-PERFORMANCE-SCALABILITY/DRS-P05-content-delivery-and-edge-strategy.md) | Public static assets, geographically distributed traffic or latency goals. |

## 08-DEVOPS-INFRASTRUCTURE (6)

Select by build/deployment model; require release planning for deployable projects.

| ID | Independent checklist | When to apply |
|---|---|---|
| I01 | [CI quality gates](../08-DEVOPS-INFRASTRUCTURE/DRS-I01-ci-quality-gates.md) | Projects with ongoing versioned changes or automated hosting pipelines. |
| I02 | [Deployment and CD](../08-DEVOPS-INFRASTRUCTURE/DRS-I02-deployment-and-cd.md) | Any deployable project. |
| I03 | [Hosting and infrastructure provisioning](../08-DEVOPS-INFRASTRUCTURE/DRS-I03-hosting-and-infrastructure-provisioning.md) | Any deployed or deployable website or service. |
| I04 | [Networking and DNS](../08-DEVOPS-INFRASTRUCTURE/DRS-I04-networking-and-dns.md) | Hosted services, custom domains or multi-service networks. |
| I05 | [Containerization](../08-DEVOPS-INFRASTRUCTURE/DRS-I05-containerization.md) | When the deployment model or development parity requires containers. |
| I06 | [Orchestration and infrastructure automation](../08-DEVOPS-INFRASTRUCTURE/DRS-I06-orchestration-and-infrastructure-automation.md) | Multiple services/containers requiring coordinated management or approved automation. |

## 09-OPERATIONS-MAINTENANCE (6)

Select according to production ownership, data recovery, service needs and budget.

| ID | Independent checklist | When to apply |
|---|---|---|
| O01 | [Observability and monitoring](../09-OPERATIONS-MAINTENANCE/DRS-O01-observability-and-monitoring.md) | Hosted systems; simple static sites need proportional health/error visibility. |
| O02 | [Backups and disaster recovery](../09-OPERATIONS-MAINTENANCE/DRS-O02-backups-and-disaster-recovery.md) | Persistent business data, critical configuration or service availability requirements. |
| O03 | [Maintenance and lifecycle management](../09-OPERATIONS-MAINTENANCE/DRS-O03-maintenance-and-lifecycle-management.md) | Any maintained project. |
| O04 | [Cost and resource management](../09-OPERATIONS-MAINTENANCE/DRS-O04-cost-and-resource-management.md) | Projects using hosted, metered or finite resources. |
| O05 | [Incident response and operational runbooks](../09-OPERATIONS-MAINTENANCE/DRS-O05-incident-response-and-operational-runbooks.md) | Production systems with owners and operational responsibilities. |
| O06 | [Service objectives and availability](../09-OPERATIONS-MAINTENANCE/DRS-O06-service-objectives-and-availability.md) | Systems with availability, latency or contractual service targets. |

## 10-SPECIALIZED-MODULES (12)

Enable only when the corresponding business or technical feature exists or is approved.

| ID | Independent checklist | When to apply |
|---|---|---|
| X01 | [Payment engineering](../10-SPECIALIZED-MODULES/DRS-X01-payment-engineering.md) | Payment, refunds, invoices or recurring billing. |
| X02 | [Feature flags and controlled rollout](../10-SPECIALIZED-MODULES/DRS-X02-feature-flags-and-controlled-rollout.md) | Progressive release, beta access, operational kill switch or experimentation. |
| X03 | [E-commerce and order management](../10-SPECIALIZED-MODULES/DRS-X03-e-commerce-and-order-management.md) | Catalogs, carts, inventory, orders or fulfillment. |
| X04 | [Booking and scheduling](../10-SPECIALIZED-MODULES/DRS-X04-booking-and-scheduling.md) | Appointments, reservations, seats, booths or time-based capacity. |
| X05 | [Learning and assessment systems](../10-SPECIALIZED-MODULES/DRS-X05-learning-and-assessment-systems.md) | LMS, courses, enrollments, quizzes or grading. |
| X06 | [Content management and publishing](../10-SPECIALIZED-MODULES/DRS-X06-content-management-and-publishing.md) | Editable public content, articles, pages or media managed by users/admins. |
| X07 | [AI and model integrations](../10-SPECIALIZED-MODULES/DRS-X07-ai-and-model-integrations.md) | LLM, agent, model-assisted search or generated responses. |
| X08 | [Analytics and reporting](../10-SPECIALIZED-MODULES/DRS-X08-analytics-and-reporting.md) | Event tracking, product metrics, dashboards or operational reports. |
| X09 | [Progressive web apps and offline sync](../10-SPECIALIZED-MODULES/DRS-X09-progressive-web-apps-and-offline-sync.md) | Installable web apps, service workers or offline workflows. |
| X10 | [Subscription and entitlement lifecycle](../10-SPECIALIZED-MODULES/DRS-X10-subscription-and-entitlement-lifecycle.md) | Subscription access, recurring plans, feature tiers or usage limits. |
| X11 | [Messaging and user-generated content](../10-SPECIALIZED-MODULES/DRS-X11-messaging-and-user-generated-content.md) | Chat, comments, reviews, public uploads or social features. |
| X12 | [Business administration and workflow management](../10-SPECIALIZED-MODULES/DRS-X12-business-administration-and-workflow-management.md) | Internal workflow, approvals, assignments, dashboards or business records. |

