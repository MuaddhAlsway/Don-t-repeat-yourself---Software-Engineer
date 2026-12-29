# Security Identity

Apply triggered identity and higher-risk controls, in addition to the universal security baseline.

| ID | Standard | Applicability trigger |
|---|---|---|
| S01 | [Authentication](DRS-S01-authentication.md) | Login, identity or privileged anonymous-to-authenticated transitions. |
| S02 | [Authorization](DRS-S02-authorization.md) | Any role, privileged action, resource ownership or nonpublic data. |
| S03 | [Session and browser request protections](DRS-S03-session-and-browser-request-protections.md) | Browser-based authenticated sessions or cross-origin APIs. |
| S04 | [Rate limiting and abuse prevention](DRS-S04-rate-limiting-and-abuse-prevention.md) | Exposed APIs, forms, auth or abuse-sensitive user actions. |
| S05 | [Audit trail](DRS-S05-audit-trail.md) | Sensitive business actions, privileges, financial records or compliance requirements. |
| S06 | [Transport cryptography and key custody](DRS-S06-transport-cryptography-and-key-custody.md) | Networked services, encryption requirements or signed messages. |
| S07 | [Security verification and threat assessment](DRS-S07-security-verification-and-threat-assessment.md) | All internet-exposed or sensitive applications; static projects assess exposure proportionally. |
| S08 | [Admin and privileged operations](DRS-S08-admin-and-privileged-operations.md) | Admin dashboards, support tools, management APIs or impersonation features. |
