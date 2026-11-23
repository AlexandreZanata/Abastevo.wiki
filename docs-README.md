# Documentation

Start with [AGENTS.md](https://github.com/AlexandreZanata/brazil-fuel-prices/blob/9c7752ddd09ff1241fda4007f0e281d1a1dbab43/AGENTS.md) (how to work here) and the
[system overview](docs-architecture-overview.md). Open work is in
[ROADMAP.md](Roadmap.md). Module READMEs (`backend/`, `infra/`, `landing/`,
`admin-web/`, `business-web/`, `contracts/`) cover building and running each
part.

Rules for this folder: English only (user-facing copy that must stay in
Portuguese is marked as such), one topic per file, kebab-case names, no
progress logs, task ledgers or evidence dumps. Update the owning document in
the same change as the code.

| Folder | Contents |
|--------|----------|
| [architecture/](https://github.com/AlexandreZanata/brazil-fuel-prices/blob/9c7752ddd09ff1241fda4007f0e281d1a1dbab43/docs/architecture) | [System overview](docs-architecture-overview.md), [backend](docs-architecture-backend.md), [Android](docs-architecture-android.md) and its [stack](docs-architecture-android-stack.md), [ANP data sources](docs-architecture-data-sources.md), [source admission registers](docs-architecture-sources-register.md). |
| [product/](docs-product-README.md) | Business rules and behavior contracts: stations, community, forum, map, EV, driver suite, Premium, payments, landing. [Glossary](docs-product-glossary.md), [licensing](docs-product-licensing.md). |
| [backend/](https://github.com/AlexandreZanata/brazil-fuel-prices/blob/9c7752ddd09ff1241fda4007f0e281d1a1dbab43/docs/backend) | [API semantics](docs-backend-api.md), [domain model](docs-backend-domain-model.md), [data model](docs-backend-data-model.md), [testing](docs-backend-testing.md), [toolchain](docs-backend-toolchain.md), [ANP ingestion](docs-backend-anp-ingestion.md), [community pricing](docs-backend-community-pricing.md), forum, photos, Premium and payment providers. |
| [android/](https://github.com/AlexandreZanata/brazil-fuel-prices/blob/9c7752ddd09ff1241fda4007f0e281d1a1dbab43/docs/android) | [Local build](docs-android-build.md), [release build](docs-android-release.md), [design system](docs-android-design-system.md), [UI containers](docs-android-ui-containers.md), [navigation](docs-android-navigation.md), [map engine](docs-android-map-engine.md), OCR, forum, Premium, games. |
| [enterprise/](docs-enterprise-README.md) | Abastevo Empresas: [contract](docs-enterprise-contract.md), [architecture](docs-enterprise-architecture.md), [business rules](docs-enterprise-business-rules.md), [permissions](docs-enterprise-permissions.md), [modules](https://github.com/AlexandreZanata/brazil-fuel-prices/blob/9c7752ddd09ff1241fda4007f0e281d1a1dbab43/docs/enterprise/modules), [open backlog](docs-enterprise-backlog-INDEX.md). |
| [operations/](docs-operations-README.md) | Current deployment, deploy agent, backups, recovery, monitoring, registry sync, moderation and activation runbooks. |
| [security/](https://github.com/AlexandreZanata/brazil-fuel-prices/blob/9c7752ddd09ff1241fda4007f0e281d1a1dbab43/docs/security) | [Security and privacy](docs-security-security-privacy.md), [privacy policy pointer](docs-security-privacy-policy.md), [identity profile](docs-security-identity-profile.md), [media and location](docs-security-media-location-policy.md), [retention](docs-security-retention.md), [risks](docs-security-risks.md). |
| [decisions/](docs-decisions-README.md) | Architecture decisions still in force. |
| [store/](docs-store-README.md) | Google Play [readiness](docs-store-play-readiness.md), [listing copy](docs-store-play-store-listing.md), screenshots and cards. |
| [brand/](https://github.com/AlexandreZanata/brazil-fuel-prices/blob/9c7752ddd09ff1241fda4007f0e281d1a1dbab43/docs/brand) and [assets/](https://github.com/AlexandreZanata/brazil-fuel-prices/blob/9c7752ddd09ff1241fda4007f0e281d1a1dbab43/docs/assets) | [Brand identity](docs-brand-identity.md), [app icons](docs-brand-app-icons.md), design masters used by the asset scripts, [asset attribution](docs-assets-attribution.md), [Android tutorial captures](docs-assets-app-tutorial-README.md) and their [capture contract](docs-assets-app-tutorial-CAPTURE_CONTRACT.md). |
