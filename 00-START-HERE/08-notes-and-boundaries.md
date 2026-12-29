# Engineering notes and boundaries

## Design philosophy

- One independent Markdown file owns each engineering domain. Cross-references describe related responsibilities, not duplicated instructions or automatic mandatory dependencies. Common evidence rules are shared because every domain must be auditable.
- `01-MUST-APPLY` is a mandatory *review* and implementation baseline; individual controls can be N/A for a genuine technical reason. `02-ARCHITECTURE/A01` is reviewed for every project. Other architecture files are selected by actual system complexity.
- The standard is deliberately stack-neutral. Use existing conventions unless a justified defect or approved requirement needs a change.
- Apply DELTA after code completion, FULL before release and when adopting DRS for the first time, and DESIGN before significant design decisions.
- No fixed universal performance numbers, infrastructure list, package versions, authentication provider or database. Establish project-specific targets and risk-based controls, verify current platform documentation when implementation depends on it, and record decisions.

## Ownership examples (avoid duplication)

| Topic | Owning standard | Related standards provide context only |
|---|---|---|
| Identity | S01 | S02 authorizes, S03 protects browser requests |
| Server-side permissions | S02 | A08 defines tenant topology, S08 defines admin workflow |
| Baseline security | M08 | S07 runs deeper testing; M07 owns secrets, M09 validation |
| API resource behavior | B01 | B02 owns published schema/compatibility, A04 owns system boundaries |
| Database schema | D01 | D02 owns invariants/concurrency, D03 migration, D04 query/pool optimization |
| Cache strategy | D05 | P05 owns edge delivery, P01/P02 measure performance |
| Horizontal scaling | P03 | P04 owns balancing, I03 provisioning |
| Feature flags | X02 | S02 owns authorization; I02 release workflow |
| Build and release evidence | M15 | I01 runs CI, I02 covers deployment and rollback |
| Recovery | O02 | O05 covers operational response, D03 rollback planning for schema changes |
| Privacy assessment | M14 | D07 owns record lifecycle and deletion; S05 owns audit integrity |
| Error presentation/handling | M10 | M11 owns timeout/retry/degradation; O01 owns observability |

## When to ask rather than act

Ask for an explicit decision before a change that depends on a non-obvious product/business requirement, a new paid dependency, provisioning infrastructure, altering live data/DNS/access, irreversible migration, actual deployment, real notifications/payments, or legal approval. Continue independently on safe applicable tasks. Never request secret values in chat; use approved project-specific secret mechanisms.

## Verification limits

DRS is a starting standard, not a guarantee of absolute security, accessibility conformance, regulatory compliance, performance or production readiness. An agent can evaluate requirements and implement code with available permissions, but provider configuration, infrastructure and production conditions may require a human or authorized environment. Keep NOT TESTED/BLOCKED items explicit. High-risk systems (regulated health/finance, safety-critical, critical infrastructure) need additional domain-specific standards and independent review.

## Evolving the standards

Preserve stable IDs when updating a standard; add new files for distinct domains. Update master index, manifest, profiles, crosswalk and coverage checks. Changes to implementation/control IDs should be versioned to avoid confusing historical evidence. Keep per-project reports outside the standards folder. Record new approved decisions in the project documentation, not global DRS defaults.

## Release notes

v1.0 (2026-12-29): expanded the original 40-domain draft and proposed 55-domain structure to 87 independently actionable standards; added required baseline, architecture, profiles, DELTA/FULL execution, cross-domain ownership, stable control IDs and verification reporting. This is the initial reusable release and has not been validated against every possible project or stack.
