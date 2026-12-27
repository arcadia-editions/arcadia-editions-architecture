# arcadia-editions-architecture

> [!IMPORTANT]
> **The application was not built from the new specs.** `main` is the current architecture, and `website-docs/2026-12` the original one, with the flow and the use cases that are now in the domain repositories.
>
> Which code corresponds to which tag of the specs is in the README of each service.

The architecture world model for Arcadia Editions: the master manifest, and the documentation of the whole platform.

This repository holds `zenwave-architecture.yml`, the single index of every domain, subdomain, service, and contract in the platform, plus the content that doesn't belong to any one service repository because it spans multiple bounded contexts or describes the architecture itself.

## Contents

- `zenwave-architecture.yml`: the architecture manifest — the index of the whole system, and the source `EventCatalog` generation reads from
- `business-flows/`: only drafts and the event storming pictures. Each flow, use case and event model is in the repository of the domain that runs its first command:
  - [orders-domain](https://github.com/arcadia-editions/orders-domain), [catalog-domain](https://github.com/arcadia-editions/catalog-domain), [fulfillment-domain](https://github.com/arcadia-editions/fulfillment-domain): the microservices
  - [arcadia-editions-modulith-api](https://github.com/arcadia-editions/arcadia-editions-modulith-api): the modular monolith, with its own copy
- [docs/analyze-with-agents.md](docs/analyze-with-agents.md): prompts to analyze the original models and code with your agents
- `skills/`: moved to https://github.com/ZenWave360/zenwave-sdd

## Purpose

Use this repository to keep the architecture manifest separate from the executable API and pipeline repositories, each of which owns its own domain model and contracts.
