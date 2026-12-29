# Must Apply

Mandatory review on every project and after every code change. Truly irrelevant individual controls need explicit justification; source code or deployment access may be blocked.

| ID | Standard | Applicability trigger |
|---|---|---|
| M01 | [Project scope and acceptance](DRS-M01-project-scope-and-acceptance.md) | Every repository, including static websites. |
| M02 | [Repository structure](DRS-M02-repository-structure.md) | Every repository. |
| M03 | [Code quality](DRS-M03-code-quality.md) | Every repository. |
| M04 | [Version control and change safety](DRS-M04-version-control-and-change-safety.md) | Every repository; if Git is absent, record change provenance locally. |
| M05 | [Dependencies and supply chain](DRS-M05-dependencies-and-supply-chain.md) | Every repository; static zero-dependency projects explicitly document that fact. |
| M06 | [Configuration and environments](DRS-M06-configuration-and-environments.md) | Every repository. |
| M07 | [Secrets management](DRS-M07-secrets-management.md) | Every repository, even if no secrets exist. |
| M08 | [Security baseline](DRS-M08-security-baseline.md) | Every repository; assess attack surfaces even for static sites. |
| M09 | [Input validation](DRS-M09-input-validation.md) | Every project that handles input; otherwise demonstrate no untrusted entry points. |
| M10 | [Error handling](DRS-M10-error-handling.md) | Every repository. |
| M11 | [Reliability baseline](DRS-M11-reliability-baseline.md) | Every repository; controls apply to failure-prone operations. |
| M12 | [Testing and quality assurance](DRS-M12-testing-and-quality-assurance.md) | Every repository. |
| M13 | [Documentation and handover](DRS-M13-documentation-and-handover.md) | Every repository. |
| M14 | [Privacy and data protection assessment](DRS-M14-privacy-and-data-protection-assessment.md) | Every repository; data-handling controls apply when data is collected. |
| M15 | [Build and release acceptance](DRS-M15-build-and-release-acceptance.md) | Every repository and every proposed release. |
