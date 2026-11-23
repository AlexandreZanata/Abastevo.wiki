# Product rules

Behavior contracts the code implements. Rules use stable identifiers
(`B-BR-*` business rules, `BUC-*` use cases) that tests and commits reference.
When code and a contract disagree, fix one of them in the same change; the
code and its tests are the final word on what ships today.

## Core

- [Product overview](docs-product-overview.md): what the product is and its invariants.
- [Open source and business boundaries](docs-product-open-source-business.md).
- [Admin suite, tiers, contributors and staff roles](docs-product-admin-tiers.md).
- [Notification content](docs-product-notification-content.md).

## Stations and official data

- [National station catalog](docs-product-stations-catalog.md), [registry sources](docs-product-stations-registry-sources.md).
- [Station and fuel feedback](docs-product-stations-fuel-feedback.md), [fuel quality and reliability](docs-product-stations-fuel-quality.md).
- [Station profiles](docs-product-stations-profile-representation.md) and the [frozen profile contract](docs-product-stations-profile-contract.md).

## Community and forum

- [Community experience](docs-product-community-experience.md), [community-first validation](docs-product-community-community-first.md), [metrics](docs-product-community-metrics.md).
- [Moderation](docs-product-community-moderation.md), [safety: report and block](docs-product-community-safety.md).
- [Terms text shown to users (pt-BR)](docs-product-community-terms-pt-br.md): user-facing copy, intentionally in Portuguese.
- [Forum contract](docs-product-forum-contract.md) and [forum policies](docs-product-forum-policies.md).

## Map, vehicles and EV

- [Map discovery](docs-product-map-discovery.md), [reports, routing and guidance](docs-product-map-reports-routing-guidance.md), [favorites and trips](docs-product-map-favorites-and-trips.md).
- [Vehicles and official occurrences](docs-product-vehicles-and-occurrences.md), [vehicle registration](docs-product-vehicle-registration.md), [exploration journeys](docs-product-exploration.md).
- EV: [support contract](docs-product-ev-README.md), [typed data](docs-product-ev-typed-data.md), [preparation](docs-product-ev-preparation.md), [energy model](docs-product-ev-energy-model.md), [charging-stop planner](docs-product-ev-charging-stop-planner.md), [journey UI](docs-product-ev-journey-ui.md), [cost method](docs-product-ev-financial-method.md).

## Driver suite, Premium and payments

- [Individual driver suite](docs-product-driver-suite-README.md) and its slices in [driver-suite/](https://github.com/AlexandreZanata/brazil-fuel-prices/blob/9c7752ddd09ff1241fda4007f0e281d1a1dbab43/docs/product/driver-suite).
- [Premium](docs-product-premium-README.md), [financial method](docs-product-premium-financial-method.md), [source policy](docs-product-premium-source-policy.md).
- [Payments (Stripe/Asaas)](docs-product-payments-README.md) and [offer policy](docs-product-payments-offer-policy.md). Sales are disabled.

## Website

- [Landing content](docs-product-landing-content.md), [educational guides](docs-product-landing-guides.md), the [organic growth and multilingual contract](docs-product-landing-organic-growth-i18n-plan.md) and the proposed [organic traffic expansion plan](docs-product-landing-organic-traffic-expansion-plan.md).

Enterprise (Abastevo Empresas) rules live in [docs/enterprise/](docs-enterprise-README.md).
