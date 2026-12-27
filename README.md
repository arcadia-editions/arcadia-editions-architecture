# arcadia-editions-architecture

> [!IMPORTANT]
> **The application was not built from the new specs.** The original version of this repository, with the flow and the use cases, is the tag `website-docs/2026-12`.
>
> The implementations were built from the flow at [`baseline/place-order-flow-5`](https://github.com/arcadia-editions/arcadia-editions-architecture/tree/baseline/place-order-flow-5). The new specs are in [orders-domain](https://github.com/arcadia-editions/orders-domain), [catalog-domain](https://github.com/arcadia-editions/catalog-domain) and [fulfillment-domain](https://github.com/arcadia-editions/fulfillment-domain), tag `spec/2026-12`, and in `arcadia-editions-modulith-api` for the modulith. The specs keep evolving, and the code is not rebuilt from them.

The architecture world model for Arcadia Editions: the master manifest and architecture decision records.

This repository holds `zenwave-architecture.yml`, the single index of every domain, subdomain, service, and contract in the platform, plus the content that doesn't belong to any one service repository because it spans multiple bounded contexts or describes the architecture itself.

## Contents

- `zenwave-architecture.yml`: the architecture manifest — the index of the whole system, and the source `EventCatalog` generation reads from
- `business-flows/`: only drafts and the event storming pictures. Each flow, use case and event model is in the repository of the domain that runs its first command:
  - `orders-domain`, `catalog-domain`, `fulfillment-domain`: the microservices
  - `arcadia-editions-modulith-api`: the modular monolith, with its own copy
- `adrs/`: architecture decision records
- `skills/`: moved to https://github.com/ZenWave360/zenwave-sdd

## Purpose

Use this repository to keep the architecture manifest and architecture decisions separate from the executable API and pipeline repositories, each of which owns its own domain model and contracts.
