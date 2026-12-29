# Project profiles and selection rules

Choose the closest profile then add features independently. Every profile always reviews M01–M15 and A01. Trigger text in each individual standard is authoritative; profiles are shortcuts, not waivers or forced-stack prescriptions.

| Profile | Typical system | Strong default candidates (evaluate triggers) |
|---|---|---|
| P01 | Static landing page, portfolio, marketing website | F01–F05, F07, F09, P01, I02–I04; F06 when multilingual; F08 when forms; M09 only controls that actually apply |
| P02 | Dynamic business website or CMS | P01 plus B01–B03, D01–D04, S01–S04/S08 when admin exists, X06 when content management, B07/B08 when applicable, O01/O02 |
| P03 | Full-stack application, marketplace, LMS or booking | P02 plus A02–A05/A09, S05–S07, B04–B09 as triggered, D05–D08 when justified, I01, O03–O05, matching X module(s) |
| P04 | SaaS, enterprise, multi-tenant, high-volume system | P03 plus A06–A08 when topology requires, P02–P05 with evidence, I05/I06 if deployment needs, O06/S05/S06, X02/X10 when feature flags/subscriptions |
| P05 | Backend-only API, service, CLI or worker | A02–A05/A09, B and D according to actual interface/storage, S according to exposure/identity, P02/P03 if capacity needs, I/O according to deployment; F and public SEO typically N/A |

## Feature-trigger overlays

| Feature or requirement | Relevant standards |
|---|---|
| Users, sessions, protected pages | S01, S02, S03, S04, F03, F09 |
| Admin, approvals or privileged actions | S02, S05, S08, X12 |
| Multiple organizations or tenants | A08, S02, S05, D01, D05, D06 when used |
| REST endpoints | B01, B02, B03, M09, S02 when protected |
| Persistent records | D01, D02, D03, D04, A09, D07 and O02 if business data |
| File/media attachments | B08, D08, S02 if private; P05 only if suitable |
| Contact/notification forms | F08, M09, B06/B07, S04 when abuse-sensitive |
| Search and filtering | D06, D04; F03 for UI state |
| Scheduled/queued work | B04, M11, O01; A07 if domain events |
| Realtime or chat | B05, S01/S02, X11 if user messaging |
| External APIs and webhooks | B06, B02, M07, M11 |
| Payments/subscriptions | X01, X10, S05, B06, D02 |
| E-commerce and orders | X03, X01 if payment, A03, D02 |
| Booking/calendar | X04, A03, D02, B07 if reminders |
| LMS and assessments | X05, A03, S02, F05; X08 if reporting |
| Public multilingual pages | F06, F07, F05, F04 |
| Analytics | X08, M14, D07, D06 when search necessary |
| AI model integration | X07, B06, M14, S02 when protected |
| Offline/installable experience | X09, F09, D05; never require a service worker for an ordinary site |
| High traffic / multiple instances | P02, P03, P04, O01, O06, I03; D05 when cache is useful |
| Containers and cluster runtime | I05, I06 only if required by actual deployment |
| Business continuity | O02, O05, O06; set targets with owners |

A different datastore, framework or cloud platform does not change domain ownership. Example: a React/Vite + Express + MongoDB app and a React/Vite + Express + PostgreSQL app both use D01/D02/D03, implementing their controls with stack-appropriate mechanisms. Managed service controls may be satisfied by verified configuration or contract evidence, not necessarily application code.
