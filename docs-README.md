# abastevo documentation

[Full EV/hybrid extension](docs-planning-EV_FULL_SUPPORT_EXECUTION_PLAN.md),
[25-source research register](docs-planning-EV_SOURCE_RESEARCH.md),
[EV product rules](docs-product-EV_SUPPORT_CONTRACT.md),
[energy/cost method](docs-product-EV_FINANCIAL_METHOD.md) and
[combined MEX/EV agent prompt](docs-planning-EV_SUPPORT_EXECUTION_PROMPT.md) extend
mobile expansion with Rust preparation, source/licensing boundaries, community
charging prices, Android local data and private energy costs/sync. Planning only;
complete declared journeys are distinct from national/live-provider coverage.

[Mobile expansion plan](docs-planning-MOBILE_EXPANSION_EXECUTION_PLAN.md),
[product amendment](docs-product-MOBILE_EXPANSION_CONTRACT.md) and
[implementation-agent prompt](docs-planning-MOBILE_EXPANSION_EXECUTION_PROMPT.md)
coordinate one-free-vehicle/Premium rules, professional Android tools, fast place
search, national price exploration and safely attributed ANP occurrence filters.
Planning only; PRM/FQ/OPT ownership and external activation gates remain intact.

[Notification content/OneSignal plan](docs-product-NOTIFICATION_CONTENT_CONTRACT.md) defines proposed bodies and PRM11–PRM14; implementation and live sends remain deferred.

[Premium execution plan](docs-planning-PREMIUM_BACKEND_APP_PLAN.md), [product contract](docs-product-PREMIUM_PRODUCT_CONTRACT.md) and [first-ten evidence](docs-backend-evidence-premium-PRM_FIRST_TEN.md) track the isolated backend batch and deferred real payments.

Current commercial direction: [community delivery plan](docs-planning-COMMERCIAL_COMMUNITY_PLAN.md), [experience contract](docs-product-COMMUNITY_EXPERIENCE.md), [Android/iOS scope ADR](docs-adr-016-android-commercial-community-ios-deferred.md), [parked iOS backlog](docs-planning-archive-IOS_DEFERRED.md) and [native icon guide](docs-brand-APP_ICONS.md).

This repository contains the preserved Android app, integrated backend phase history and the next functional multiplatform plan. Current status is in [PROGRESS](docs-planning-PROGRESS.md); prior command outcomes are preserved as evidence, not rerun claims. Next implementation: [P12-T01](Roadmap.md#p12-t01) after G09-LOCAL correction integration; real-production G09 waits until G18.

## Canonical planning documents

- [Stripe/Asaas payment plan](docs-planning-STRIPE_ASAAS_PAYMENT_PLAN.md) — parallel PAY-00–23, [phase checklist](https://github.com/AlexandreZanata/brazil-fuel-prices/blob/5bf9d08a70dff6deaddbcdf4972bca387217caf5/docs/planning/STRIPE_ASAAS_PAYMENT_PHASES.json), [provider register](docs-planning-STRIPE_ASAAS_PROVIDER_REGISTER.md), [rules/use cases](docs-product-STRIPE_ASAAS_PAYMENT_CONTRACT.md) and [agent prompt](docs-planning-STRIPE_ASAAS_PAYMENT_PROMPT.md); Stripe cards, conventional/automatic Asaas Pix, Premium/defined Enterprise, isolated construction and real sandbox gates.
- [Enterprise data and static public portal](docs-planning-ENTERPRISE_DATA_STATIC_PORTAL_PLAN.md) — two-front ESP-00–18 plan, [product rules](docs-product-ENTERPRISE_DATA_STATIC_PORTAL_CONTRACT.md) and [continuation prompt](docs-planning-ENTERPRISE_DATA_STATIC_PORTAL_PROMPT.md); local planning only, existing source owners reused, no source/VPS activation or private business implementation.

Next construction: [Android/VPS P34–P38](docs-planning-ANDROID_VPS_PLAN.md) and [continuation prompt](docs-planning-CONTINUE_ANDROID_VPS_PROMPT.md); subsequent [national catalog](docs-planning-STATION_CATALOG_PLAN.md) and [station representation](docs-planning-STATION_PROFILE_PLAN.md). Plans are not runtime proof.

- [CURRENT_STATE_AUDIT](docs-CURRENT_STATE_AUDIT.md) — source provenance, real implementation, reuse and inconsistencies.
- [PRODUCT_CONTRACT](docs-product-PRODUCT_CONTRACT.md) — free/community scope and revised local-backend → functional-app → real-production ordering.
- [TARGET_ARCHITECTURE](docs-backend-TARGET_ARCHITECTURE.md) — C4 views, modules, ownership, flows, jobs and scale.
- [DOMAIN_MODEL](docs-backend-DOMAIN_MODEL.md) — vocabulary, B-BR invariants, aggregates/events/states.
- [COMMUNITY_PRICING_SPEC](docs-backend-COMMUNITY_PRICING_SPEC.md) — admissibility, conditions, consensus, trust and freshness.
- [API_PLAN](docs-backend-API_PLAN.md) — contracts, proof, errors, idempotency and caching; OpenAPI introduced in P01.
- [DATA_MODEL](docs-backend-DATA_MODEL.md) — proposed ownership, tables, constraints, indexes, transactions and volumes.
- [ANP_INGESTION](docs-backend-ANP_INGESTION.md) — source discovery, parser validation, revisions, geo and shared fixtures.
- [SECURITY_PRIVACY](docs-security-SECURITY_PRIVACY.md) — STRIDE, identity/media security, inventory and rights.
- [TEST_STRATEGY](docs-backend-TEST_STRATEGY.md) — unit/integration/contracts/golden/migration/E2E/load and risk-based gates.
- [INFRASTRUCTURE_PLAN](docs-backend-INFRASTRUCTURE_PLAN.md) — environments, deployment, recovery, observability and cost assumptions.
- [DELIVERY_WORKFLOW](docs-planning-DELIVERY_WORKFLOW.md), [FAST_EXECUTION](docs-planning-FAST_EXECUTION.md) and [CI_PLAN](docs-planning-CI_PLAN.md) — isolated phase branches/checkpoints, task issues/commits, immediate targeted tests, final project batch CI/PR merge/wiki and separate full release.
- [Phase record](docs-planning-templates-PHASE_RECORD.md), [task issue](docs-planning-templates-TASK_ISSUE.md) and [phase PR](docs-planning-templates-PHASE_PR.md) — templates for G01-FLOW helpers; no remote records are implied.
- [AI_ENGINEERING_CONTRACT](docs-AI_ENGINEERING_CONTRACT.md) and [AGENTS](https://github.com/AlexandreZanata/brazil-fuel-prices/blob/5bf9d08a70dff6deaddbcdf4972bca387217caf5/AGENTS.md) — bounded task workflow and DOD-1.
- [MIGRATION_PLAN](docs-MIGRATION_PLAN.md) — each existing feature, offline/conflict behavior and P10 integration.
- [Backend BUC-001…008](docs-use-cases-backend-use-cases.md) — actor/preconditions/flows/rules/events/acceptance.
- [ADR_INDEX](docs-ADR_INDEX.md) — existing decisions plus backend and delivery policy decisions.
- [OPEN_SOURCE_BUSINESS](docs-product-OPEN_SOURCE_BUSINESS.md) and [TRADEMARKS](Trademarks.md) — MIT preservation, brand and hosted value.
- [DECISIONS](docs-planning-DECISIONS.md), [RISKS](docs-planning-RISKS.md), [REQUIREMENTS_TRACEABILITY](docs-planning-REQUIREMENTS_TRACEABILITY.md) — unresolved choices, failure risks and brief coverage.
- [BASELINE_VALIDATION](docs-planning-BASELINE_VALIDATION.md), [original plan validation](docs-planning-DOCUMENT_VALIDATION.md), [P01 evidence archive](docs-planning-history-P01_FOUNDATION_EVIDENCE.md) and [workflow revision validation](docs-planning-WORKFLOW_PLAN_VALIDATION.md) — dated evidence and limitations.

## Read only what the task needs

Every task: AGENTS → PROGRESS → selected roadmap task → relevant product/rule/BUC → ADR → specific API/schema → relevant tests/code. Import work adds ANP_INGESTION; security/media adds SECURITY_PRIVACY; deployment adds INFRASTRUCTURE_PLAN. No need to reload every plan per task.

Legacy Android references: [user-business-logic](docs-user-business-logic.md), [architecture](docs-architecture.md), [tech-stack](docs-tech-stack.md), [glossary/BR-001…028](docs-glossary.md), [data-sources](docs-data-sources.md), [local build](docs-local-build.md), [privacy policy](docs-privacy-policy.md), [use cases](https://github.com/AlexandreZanata/brazil-fuel-prices/blob/5bf9d08a70dff6deaddbcdf4972bca387217caf5/docs/use-cases). These remain historical/current-app context; audit conflicts are explicitly tracked.

## References checked for this plan

Technical/legal/provider facts were checked on 2026-09-28; recheck at implementation/procurement where relevant.

- [Android Keystore](https://developer.android.com/privacy-and-security/keystore) — key protection/support considerations.
- [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421.html) — message-signature profile basis.
- [PostgreSQL SELECT](https://www.postgresql.org/docs/current/sql-select.html), [PostGIS ST_DWithin](https://postgis.net/docs/ST_DWithin.html) — queue lock and spatial-query semantics.
- [R2 presigned URLs](https://developers.cloudflare.com/r2/api/s3/presigned-urls/) and [pricing](https://developers.cloudflare.com/r2/pricing/) — direct-upload capability and cost categories.
- [Nominatim usage policy](https://operations.osmfoundation.org/policies/nominatim/) — provider restrictions; no national bulk assumption.
- [Receita Federal CNPJ program](https://www.gov.br/receitafederal/pt-br/acesso-a-informacao/acoes-e-programas/programas-e-atividades/cnpj-alfanumerico) — alphanumeric identifier compatibility.
- [LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) and [MIT license text](https://opensource.org/license/mit) — review references, not a claim that the project is legally certified.

## Functional multiplatform extension

- [MOBILE_DELIVERY_PLAN](docs-planning-MOBILE_DELIVERY_PLAN.md) — explicit phase sequence and functionality-first acceptance.
- [KOTLIN_MULTIPLATFORM_AUDIT](docs-mobile-KOTLIN_MULTIPLATFORM_AUDIT.md) — actual versions, portability gaps and official compatibility sources.
- [STATION_FUEL_FEEDBACK](docs-product-STATION_FUEL_FEEDBACK.md) — stars, 280-character text, votes and moderation.
- [FREE_ACCOUNT_ACCESS](docs-security-FREE_ACCOUNT_ACCESS.md) — free email-code/Google/Apple signup and secure recovery.
- [LOCAL_MEDIA_LOCATION_POLICY](docs-security-LOCAL_MEDIA_LOCATION_POLICY.md) — low-memory encoding, all-copy 24-hour expiry and simulated-location controls.
- [ADR-014](docs-adr-014-functional-app-before-production-release.md), [ADR-015](docs-adr-015-kotlin-multiplatform-shared-domain.md) — release order and Kotlin/Swift boundaries.

- [Brand identity](docs-brand-IDENTITY.md) — selected name/logo and local README artwork awaiting approval.
