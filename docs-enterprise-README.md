# Abastevo Empresas

Private fleet, fueling, expense, document and trip management for companies,
built on the same backend and Android app as the public product. Organization
data is isolated by the boundary in
[decision 025](docs-decisions-025-private-abastevo-empresas-organization-boundary.md):
row-level security, explicit permissions and an active organization context.
The suite is disabled in staging until the activation runbook is applied
([operations](docs-operations-enterprise-activation.md)). Open work is listed in
the [backlog](docs-enterprise-backlog-INDEX.md) and summarized in [ROADMAP.md](Roadmap.md).

## Reading order

Business rules first, then design and interfaces.

| Document | What it answers |
|---|---|
| [Conventions](docs-enterprise-conventions.md) | Identifier formats, the module and task templates, validation profiles |
| [Product vision](docs-enterprise-product-vision.md) | The four fronts, audiences, problems, scope by module and phase, what the suite is not, commercial hypotheses |
| [Glossary](docs-enterprise-glossary.md) | One meaning per term; status words with a fixed meaning |
| [Shared business rules](docs-enterprise-business-rules.md) | Tenancy, source separation, honest status, exact values, time, audit, review lifecycle, amendments; generated rule index |
| [Journeys](docs-enterprise-journeys.md) | Thirteen end-to-end journeys with rules and exceptions |
| [Domain model](docs-enterprise-domain-model.md) | Contexts, aggregates and owners, relations, constraints |
| [Permissions](docs-enterprise-permissions.md) | Roles, scopes, permission registry, the action × role × scope matrix, active context |
| [State model](docs-enterprise-state-model.md) | Operational, sync and review states kept apart; catalog of every state machine |
| [Architecture](docs-enterprise-architecture.md) | Modules, request pipeline, API conventions, persistence, events, panel refresh, storage, capacity hypotheses, activation and rollback |
| [Offline and sync](docs-enterprise-offline-sync.md) | Operation queue, acknowledgements, intake decisions, review queue, the offline matrix |
| [Privacy and security](docs-enterprise-privacy-security.md) | Isolation, minimisation, retention schedule, devices, points that need legal validation |
| [App experience](docs-enterprise-ux-app.md) | Enterprise mode: information architecture, shared states, flows, screen index |
| [Web experience](docs-enterprise-ux-web.md) | Company panel, station portal, internal administration |
| [Validation](docs-enterprise-testing.md) | Risks and how each is proven, fixtures, scenarios with exact numbers, exit criteria |
| [Decisions](docs-enterprise-decisions.md) | Decisions proposed, conflicts with existing rules, assumptions, open questions, what is actually blocking |

## Module specifications

Each follows the same twelve sections ([00-conventions](docs-enterprise-conventions.md) §4).

| Front | Module | Codes | Backlog |
|---|---|---|---|
| Empresas | [Organizations](docs-enterprise-modules-organizations.md) | ORG | [EP02](docs-enterprise-backlog-ep02-organizations.md) |
| Empresas | [Identity and employee accounts](docs-enterprise-modules-identity.md) | IDN | [EP03](docs-enterprise-backlog-ep03-identity-access.md) |
| Empresas | [Permissions](docs-enterprise-permissions.md) | AUTH | [EP03](docs-enterprise-backlog-ep03-identity-access.md) |
| Empresas | [Offline and sync](docs-enterprise-offline-sync.md) | OFFL | [EP04](docs-enterprise-backlog-ep04-sync.md) |
| Empresas | [Fleet and meters](docs-enterprise-modules-fleet.md) | FLEET, METER | [EP05](docs-enterprise-backlog-ep05-fleet-meters.md) |
| Empresas | [Trips and logbook](docs-enterprise-modules-trips.md) | TRIP | [EP06](docs-enterprise-backlog-ep06-trips.md) |
| Empresas | [Tracking, routes and navigation](docs-enterprise-modules-gps-navigation.md) | GPS, ROUTE | [EP07](docs-enterprise-backlog-ep07-gps-navigation.md) |
| Empresas | [Fuelings and consumption](docs-enterprise-modules-fuelings.md) | FUEL | [EP08](docs-enterprise-backlog-ep08-fuelings.md) |
| Empresas | [Documents](docs-enterprise-modules-documents.md) | DOC | [EP09](docs-enterprise-backlog-ep09-documents.md) |
| Empresas | [Expenses, approvals, budgets, finance](docs-enterprise-modules-expenses-finance.md) | EXP, APPR, BUDG, FIN | [EP10](docs-enterprise-backlog-ep10-expenses-finance.md) |
| Empresas | [Maintenance and checklists](docs-enterprise-modules-maintenance.md) | MAINT, CHECK | [EP11](docs-enterprise-backlog-ep11-maintenance.md) |
| Empresas | [Internal fuel stock](docs-enterprise-modules-fuel-stock.md) | STOCK | [EP12](docs-enterprise-backlog-ep12-fuel-stock.md) |
| Empresas | [Intelligence, findings, reports](docs-enterprise-modules-intelligence.md) | KPI, FIND, RPT | [EP13](docs-enterprise-backlog-ep13-intelligence.md) |
| Empresas | [Imports, notifications, integrations](docs-enterprise-modules-imports-notifications-integrations.md) | IMPORT, NOTIF, INTEG | [EP18](docs-enterprise-backlog-ep18-imports-notifications-integrations.md) |
| Postos | [Station claims and representation](docs-enterprise-modules-station-claims.md) | CLAIM | [EP14](docs-enterprise-backlog-ep14-station-claims.md) |
| Postos | [Station commerce and agreements](docs-enterprise-modules-station-commerce.md) | STN, AGREE | [EP15](docs-enterprise-backlog-ep15-station-commerce.md) |
| Data, Motoristas | [Subscriptions and public products](docs-enterprise-modules-subscriptions.md) | SUBS, PUB | [EP16](docs-enterprise-backlog-ep16-subscriptions.md) |
| Data | [Abastevo Data](docs-enterprise-modules-data.md) | DATA | [EP17](docs-enterprise-backlog-ep17-data.md) |
| Platform | [Back office](docs-enterprise-modules-back-office.md) | BACK | [EP19](docs-enterprise-backlog-ep19-back-office.md) |
| Platform | [Architecture](docs-enterprise-architecture.md), [privacy and security](docs-enterprise-privacy-security.md) | PLAT, PRIV | [EP01](docs-enterprise-backlog-ep01-platform.md) |
| Programme | Governance and discovery; release gates | GOV, REL | [EP00](docs-enterprise-backlog-ep00-governance.md), [EP20](docs-enterprise-backlog-ep20-release.md) |

The full task list with phase, cut, type, size and dependencies is [backlog/INDEX](docs-enterprise-backlog-INDEX.md) (generated).
