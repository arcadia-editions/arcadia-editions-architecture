# Analyze Arcadia Editions with your agents

Arcadia Editions makes one claim: the models (~1k lines of ZDL + ZFL) were the only functional specification the agents got, and from them came three modular monoliths and five microservices, implemented unattended. Don't take our word for it. Check it yourself.

Each section below covers one aspect. It has a clone block that fetches only the repositories that aspect needs, and a prompt you paste into your coding agent. The agent writes a report you can read, compare and share.

The prompts work with any coding agent (Claude Code, Codex, Copilot, Cursor...) and need no extra skills installed. They are read-only: the agent only reads files and git history; it builds, runs and installs nothing. Run each prompt in a fresh session, from the folder its clone block creates.

The clone blocks check out the tag `website-docs/2026-12`: the original specs, and the code that was built from them. `main` has newer specs, which no code was built from.

Clone blocks are written for bash (Git Bash on Windows). `MSYS_NO_PATHCONV=1` stops Git Bash from rewriting `/paths`; it does nothing elsewhere.

## Contents

1. [Models as specs](#1-models-as-specs)
   - [1a. Modulith models](#1a-modulith-models)
   - [1b. Microservice models](#1b-microservice-models)
2. [Modulith implementations](#2-modulith-implementations)
   - [2a. Code and architecture quality](#2a-code-and-architecture-quality)
   - [2b. How it was built: the agentic loop](#2b-how-it-was-built-the-agentic-loop)
3. [Microservice implementations](#3-microservice-implementations)
   - [3a. Code and architecture quality](#3a-code-and-architecture-quality)
   - [3b. How it was built: the agentic loop](#3b-how-it-was-built-the-agentic-loop)
4. [Platform provisioning from contracts](#4-platform-provisioning-from-contracts)
5. [Going further](#5-going-further)

## How the prompts work

Every prompt ends with the same rules block, so reports from different agents and runs can be compared:

- **Read-only.** No builds, no installs, no network beyond URLs named in the prompt.
- **Fixed measurement.** LOC is all lines. NCLOC is non-blank, non-comment lines. Tokens are estimated as characters / 4. The agent counts with its own file tools or `wc`/`grep`.
- **Evidence.** Each finding cites `file:line` and is marked *Observed* or *Inferred*.
- **Skeptical stance.** The agent looks for counter-evidence and reports what does not hold as prominently as what does.
- **Rubric.** Each criterion is scored 1–5 with a justification.

---

## 1. Models as specs

Could an agent build the backend from the models alone? The agent gets the models, the base archetype and the technical decisions. The implemented code is kept out of reach so the verdict does not lean on work already done.

Each subsection has two prompts:

- **Models only.** The agent writes every line itself from the models. This is the verdict that matters.
- **With deterministic generation.** The ZenWave SDK generates code from the models first, as it did in the real implementations, and the agent completes the rest.

Run them in separate sessions so one verdict does not color the other.

### 1a. Modulith models

All six bounded contexts live in one repository, which makes this the easiest place to start. The business flow (ZFL) is shared with the microservices and lives in the architecture repository. The technical baseline (archetype, stack, conventions, generator script) comes from the Java modulith, fetched without its code.

```bash
mkdir arcadia-models-modulith && cd arcadia-models-modulith
for r in arcadia-editions-architecture arcadia-editions-modulith-api; do
  git clone --branch website-docs/2026-12 https://github.com/arcadia-editions/$r.git
done
# technical baseline only, no code
git clone --branch website-docs/2026-12 --filter=blob:none --no-checkout https://github.com/arcadia-editions/arcadia-editions-modulith-service-java.git
(cd arcadia-editions-modulith-service-java \
  && MSYS_NO_PATHCONV=1 git sparse-checkout set --no-cone /AGENTS.md /docs/zenwave-sdd-overlay.md /zenwave-scripts.zw \
  && git checkout)
```

**Prompt 1: models only (primary verdict)**

```text
You are assessing whether a set of domain models is a sufficient functional specification for a backend.
Arcadia Editions is a fictional retailer. Its authors claim these models were the ONLY functional specification
used to build a modular monolith. Your job is to test that claim, not to confirm it.

Repositories in ./:
- arcadia-editions-modulith-api: ZDL domain models (one per bounded context) and OpenAPI.
- arcadia-editions-architecture: business-flows/place-order-flow.zfl (the business flow) and zenwave-architecture.yml.
- arcadia-editions-modulith-service-java: ONLY AGENTS.md and docs/zenwave-sdd-overlay.md = the technical baseline
  (archetype, stack, conventions). Treat them as technical ADRs. Ignore zenwave-scripts.zw for this prompt.
  The code is intentionally absent.

Assume NO code generator: every line would be written by you.

Analyze:
- Size: LOC, NCLOC and tokens per file and in total.
- Context fit: share of a 200k and a 1M token context window; can it be loaded at once or does it need chunking?
- Domain model: aggregates, entities, value objects, invariants, commands, events, naming, bounded-context boundaries.
- State machines: each aggregate's lifecycle (states, transitions, triggers) as a Mermaid diagram; unreachable states, missing transitions.
- Flow coverage: happy path and every alternative path (stock unavailable, payment declined, retries, fulfillment failure,
  reservation expiry), with compensation.
- ZFL <-> ZDL consistency: every command, event and policy in the flow exists in a domain model, and vice versa.
- Implementability: list every piece of functional behavior you would have to invent because the models do not state it.
  Separate functional gaps (business rules, data, states) from technical choices (covered or not by the baseline).

Rubric (score 1-5 each): completeness, internal consistency, precision (no ambiguity), state machine coverage,
failure and compensation coverage, implementability without generation.

Verdict: could you implement the full backend from these models and the technical baseline alone? Answer yes, partially or no;
give estimated functional coverage %, the gaps, the questions you would need to ask, and the decisions you would take on your own.

Rules:
- Read-only: do not modify, build, run or install anything. No network.
- Measure with your own file tools or wc/grep. LOC = all lines; NCLOC = non-blank, non-comment lines (//, /* */, #); tokens ~= characters / 4.
- Cite file:line for every finding and mark it Observed or Inferred.
- Be skeptical: look for counter-evidence; report what does not hold as prominently as what does.
- Score each rubric criterion 1-5 (1 absent or broken, 2 major gaps, 3 adequate with notable gaps, 4 solid with minor gaps,
  5 complete, no gaps found) and justify each score.
- Write the report in English to report-models-modulith.md: metrics and scores in tables, verdict at the end.
```

**Prompt 2: with deterministic generation**

```text
Same repositories as before (Arcadia Editions modulith models). This time assume the real toolchain: the ZenWave SDK first
generates code deterministically from the models, driven by arcadia-editions-modulith-service-java/zenwave-scripts.zw,
and you complete what the generator does not produce. ZenWave SDK docs: https://www.zenwave360.io/docs/zenwave-sdk/

Analyze:
- What the generator produces from these models, per zenwave-scripts.zw (layers, entities, APIs, events, tests...).
- What is left for you to write, and whether the models specify that remaining behavior.
- Where generation removes ambiguity, and where it adds constraints.

Rubric (score 1-5 each): share of the work covered by generation, specification of the remaining behavior,
implementability with generation.

Verdict: yes, partially or no; estimated functional coverage %, gaps and questions, compared with a models-only implementation.

Rules:
- Read-only: do not modify, build, run or install anything. No network except the ZenWave SDK docs above.
- Cite file:line for every finding and mark it Observed or Inferred.
- Be skeptical: look for counter-evidence; report what does not hold as prominently as what does.
- Score each rubric criterion 1-5 (1 absent or broken, 2 major gaps, 3 adequate with notable gaps, 4 solid with minor gaps,
  5 complete, no gaps found) and justify each score.
- Write the report in English to report-models-modulith-generation.md.
```

### 1b. Microservice models

Each microservice has its own `*-api` repository with its ZDL, AsyncAPI, AsyncAPI client, Avro schemas and OpenAPI. The technical baseline and ADRs (transactional outbox, Avro wire format, Kafka listeners and DLQ...) are fetched from each service without its code.

```bash
mkdir arcadia-models-microservices && cd arcadia-models-microservices
for r in arcadia-editions-architecture api-contract-commons \
         orders-checkout-api catalog-inventory-api catalog-products-api \
         payments-processing-api fulfillment-shipping-api notifications-consumer-api; do
  git clone --branch website-docs/2026-12 https://github.com/arcadia-editions/$r.git
done
# technical baseline and ADRs only, no code
for r in orders-checkout catalog-inventory payments-processing fulfillment-shipping notifications-consumer; do
  git clone --branch website-docs/2026-12 --filter=blob:none --no-checkout https://github.com/arcadia-editions/$r-service-java.git
  (cd $r-service-java \
    && MSYS_NO_PATHCONV=1 git sparse-checkout set --no-cone /AGENTS.md /docs/zenwave-sdd-overlay.md /docs/adr/ /zenwave-scripts.zw \
    && git checkout)
done
```

**Prompt 1: models only (primary verdict)**

```text
You are assessing whether a set of domain models and API contracts is a sufficient functional specification for a backend.
Arcadia Editions is a fictional retailer. Its authors claim these models were the ONLY functional specification
used to build five Spring Boot microservices talking through Kafka. Your job is to test that claim, not to confirm it.

Repositories in ./:
- *-api: per service, domain-model.zdl, asyncapi.yml, asyncapi-client.yml, avro/*.avsc, openapi.yml.
- api-contract-commons: shared OpenAPI/AsyncAPI sections (servers, headers, security, bindings, traits).
- arcadia-editions-architecture: business-flows/place-order-flow.zfl and zenwave-architecture.yml.
- *-service-java: ONLY AGENTS.md, docs/zenwave-sdd-overlay.md (technical baseline) and docs/adr/ (technical ADRs).
  Ignore zenwave-scripts.zw for this prompt. The code is intentionally absent.
Note: catalog-products-api has no microservice; it is implemented only in the modulith.

Assume NO code generator: every line would be written by you.

Analyze:
- Size: LOC, NCLOC and tokens per service and in total.
- Context fit: share of a 200k and a 1M token context window, per service and for the whole flow.
- Domain model per bounded context, and boundaries between them.
- State machines per aggregate as Mermaid diagrams.
- Contracts: do AsyncAPI, AsyncAPI client and Avro match the ZDL events and the ZFL? Does every consumed message have a producer?
- Flow coverage across services, including compensations.
- Implementability per service: list every piece of functional behavior you would have to invent. Separate functional gaps
  from technical choices (covered or not by the baseline and ADRs).

Rubric (score 1-5 each, per service): completeness, internal consistency, contract consistency, precision,
failure and compensation coverage, implementability without generation.

Verdict per service: yes, partially or no; estimated functional coverage %, gaps, questions, decisions you would take on your own.

Rules:
- Read-only: do not modify, build, run or install anything. No network.
- Measure with your own file tools or wc/grep. LOC = all lines; NCLOC = non-blank, non-comment lines (//, /* */, #); tokens ~= characters / 4.
- Cite file:line for every finding and mark it Observed or Inferred.
- Be skeptical: look for counter-evidence; report what does not hold as prominently as what does.
- Score each rubric criterion 1-5 (1 absent or broken, 2 major gaps, 3 adequate with notable gaps, 4 solid with minor gaps,
  5 complete, no gaps found) and justify each score.
- Write the report in English to report-models-microservices.md: metrics and scores in tables, verdicts at the end.
```

**Prompt 2: with deterministic generation**

```text
Same repositories as before (Arcadia Editions microservice models and contracts). This time assume the real toolchain:
the ZenWave SDK first generates code deterministically from the models and contracts, driven by each *-service-java/zenwave-scripts.zw,
and you complete what the generator does not produce. ZenWave SDK docs: https://www.zenwave360.io/docs/zenwave-sdk/

Analyze, per service:
- What the generator produces (layers, entities, REST and Kafka adapters, Avro classes, tests...).
- What is left for you to write, and whether the models, contracts and ADRs specify that remaining behavior.
- Where generation removes ambiguity, and where it adds constraints.

Rubric (score 1-5 each, per service): share of the work covered by generation, specification of the remaining behavior,
implementability with generation.

Verdict per service: yes, partially or no; estimated functional coverage %, gaps and questions, compared with models only.

Rules:
- Read-only: do not modify, build, run or install anything. No network except the ZenWave SDK docs above.
- Cite file:line for every finding and mark it Observed or Inferred.
- Be skeptical: look for counter-evidence; report what does not hold as prominently as what does.
- Score each rubric criterion 1-5 (1 absent or broken, 2 major gaps, 3 adequate with notable gaps, 4 solid with minor gaps,
  5 complete, no gaps found) and justify each score.
- Write the report in English to report-models-microservices-generation.md.
```

---

## 2. Modulith implementations

The same domain, implemented three times as event-driven modular monoliths:

| Implementation | Stack |
|---|---|
| [arcadia-editions-modulith-service-java](https://github.com/arcadia-editions/arcadia-editions-modulith-service-java) | Spring Boot, Spring Modulith, Java |
| [arcadia-editions-modulith-service-kotlin](https://github.com/arcadia-editions/arcadia-editions-modulith-service-kotlin) | Spring Boot, Spring Modulith, Kotlin |
| [arcadia-editions-modulith-service-quarkus](https://github.com/arcadia-editions/arcadia-editions-modulith-service-quarkus) | Quarkus, CDI events, Java |

Both subsections use the same clone.

```bash
mkdir arcadia-modulith && cd arcadia-modulith
for r in arcadia-editions-architecture arcadia-editions-modulith-api \
         arcadia-editions-modulith-service-java \
         arcadia-editions-modulith-service-kotlin \
         arcadia-editions-modulith-service-quarkus; do
  git clone --branch website-docs/2026-12 https://github.com/arcadia-editions/$r.git
done
```

### 2a. Code and architecture quality

```text
Repositories in ./ hold three implementations of the same domain (Arcadia Editions) as event-driven modular monoliths:
arcadia-editions-modulith-service-{java,kotlin,quarkus}. Their functional specification is the models in
arcadia-editions-modulith-api (ZDL) and arcadia-editions-architecture (ZFL). Part of the code was generated deterministically
by the ZenWave SDK (driven by each zenwave-scripts.zw; OpenAPI/AsyncAPI code is generated at build time and is not in src/);
the rest was written by agents.

Analyze each implementation, then compare them:
- Size: LOC and NCLOC per module, main vs test.
- Code origin: estimate what came from the generator and what agents wrote. Use zenwave-scripts.zw, the git history
  (generation commits vs task commits listed in .zenwave/handoff/place-order-flow/log.md) and file headers. State your method.
- Architecture: module boundaries, dependencies between modules, ports-and-adapters layering, event publication and consumption, transactions.
- Idiomatic use of each framework (Spring Boot/Spring Modulith in Java and Kotlin, Quarkus/CDI); Kotlin-specific idioms.
- Code quality: readability, duplication, error handling, null-safety, logging.
- Tests: what is tested, test types, which business flow paths and compensations have a test.
- Spec traceability: map code back to ZDL and ZFL elements; list code with no spec counterpart and spec elements with no code.
- Divergences between the three: what differs and why.

Rubric (score 1-5 each, per implementation): architecture and modularity, framework idiom, code quality,
test coverage of the flow, spec traceability.

Rules:
- Read-only: do not modify, build, run or install anything. No network. Read-only git commands (git log, git show) are fine.
- Measure with your own file tools or wc/grep. LOC = all lines; NCLOC = non-blank, non-comment lines (//, /* */, #).
- Cite file:line for every finding and mark it Observed or Inferred.
- Be skeptical: look for counter-evidence; report what does not hold as prominently as what does.
- Score each rubric criterion 1-5 (1 absent or broken, 2 major gaps, 3 adequate with notable gaps, 4 solid with minor gaps,
  5 complete, no gaps found) and justify each score.
- Write the report in English to report-modulith-implementations.md: comparison table, scores, verdict per implementation.
```

<details>
<summary>Build and test it yourself (optional, not part of the prompt)</summary>

Needs Java 25, Maven and Docker (integration tests use Testcontainers). Dependencies come from GitHub Packages, which needs a GitHub token in `~/.m2/settings.xml` under server id `github`.

```bash
for r in arcadia-editions-modulith-service-*; do (cd $r && mvn verify); done
```

</details>

### 2b. How it was built: the agentic loop

> [!NOTE]
> The orchestrator recorded in `.zenwave/` is a **draft**, not a proposal. It exists to prove one thing: from the models alone, agents can implement the whole service unattended (AFK). It is not a production workflow to adopt.

<details>
<summary>What is in <code>.zenwave/</code></summary>

An orchestrator agent split the work into tasks and sent each one to a worker model. Each implementation keeps the record:

- `.zenwave/routing.md`: how tasks are routed to models.
- `.zenwave/handoff/place-order-flow/log.md`: dated orchestrator log; which task went to which model, review result (PASS/FAIL), commit SHA.
- `.zenwave/handoff/place-order-flow/prompts/`: the prompt sent for each task (`T-NN.md`) and for each review (`review-*.md`).
- `.zenwave/handoff/place-order-flow/reports/`: the worker's report per task.
- `.zenwave/handoff/place-order-flow/logs/`: verification and check logs per task.
- `.zenwave/handoff/place-order-flow/quota.md`: model quota tracking.

Related: `docs/tasks/`, `docs/proposals/` and `docs/zenwave-sdd-overlay.md` in each repository, and the git history.

</details>

```text
Repositories in ./ hold three implementations of the same domain (Arcadia Editions), built by an orchestrator agent that
delegated tasks to worker models. The functional specification is the ZDL in arcadia-editions-modulith-api and the ZFL in
arcadia-editions-architecture/business-flows/place-order-flow.zfl.

The authors claim two things. Test both:
1. Spec sufficiency: task prompts gave workers only the models plus technical context; no functional knowledge outside the models.
2. Unattended: the implementation ran orchestrated by agents, without a human writing code or steering between tasks.

Where to look, in each implementation:
- Start with .zenwave/routing.md and .zenwave/handoff/place-order-flow/log.md for the task list, models, reviews and commits.
- Read the task prompts in .zenwave/handoff/place-order-flow/prompts/ (T-NN.md, review-*.md) and compare them with the ZDL/ZFL.
- Sample reports/ and logs/ to confirm what each worker did; you do not need to read every file.
- Use git log and git show to check commit authors, timestamps and diffs against log.md.

Analyze, per implementation and compared:
- Prompt content: classify every piece of information in the task prompts as (a) from the models, (b) technical context
  (stack, conventions, file paths, ADRs, tooling), or (c) functional knowledge NOT in the models (business rules, fields,
  states, algorithms). List every (c) with file:line in the prompt and why it is not in the models.
- Autonomy: evidence for and against unattended execution: timestamps and gaps, commit authors, commits not in log.md,
  manual fixes, re-runs, review loops resolved by agents.
- Timeline: tasks, dates, duration, commits per task; totals (task count, wall-clock time, review rejections).
- Models: which model got which task, and how routing relates to task difficulty.
- Reviews: PASS/FAIL rate, causes of failure, fix iterations.

Rubric (score 1-5 each, per implementation): spec sufficiency (no functional leaks), autonomy, completeness and
traceability of the record, review effectiveness.

Rules:
- Read-only: do not modify, build, run or install anything. No network. Read-only git commands (git log, git show) are fine.
- Cite file:line or commit SHA for every finding and mark it Observed or Inferred.
- Be skeptical: look for counter-evidence; report what does not hold as prominently as what does.
- Score each rubric criterion 1-5 (1 absent or broken, 2 major gaps, 3 adequate with notable gaps, 4 solid with minor gaps,
  5 complete, no gaps found) and justify each score.
- Write the report in English to report-modulith-agentic-loop.md: task timeline table, list of functional leaks, scores, verdict on both claims.
```

---

## 3. Microservice implementations

The Place Order flow as five Spring Boot microservices talking through Kafka with Avro and Schema Registry. `catalog-products` has no microservice; it lives only in the moduliths. Both subsections use the same clone.

```bash
mkdir arcadia-microservices && cd arcadia-microservices
git clone --branch website-docs/2026-12 https://github.com/arcadia-editions/arcadia-editions-architecture.git
for r in orders-checkout catalog-inventory payments-processing fulfillment-shipping notifications-consumer; do
  git clone --branch website-docs/2026-12 https://github.com/arcadia-editions/$r-api.git
  git clone --branch website-docs/2026-12 https://github.com/arcadia-editions/$r-service-java.git
done
```

### 3a. Code and architecture quality

```text
Repositories in ./ hold five Spring Boot microservices (*-service-java) of Arcadia Editions. Each one's functional specification
is its *-api repository (ZDL, AsyncAPI, AsyncAPI client, Avro, OpenAPI) and the ZFL in arcadia-editions-architecture.
Technical decisions are in each service's docs/adr/. Part of the code was generated deterministically by the ZenWave SDK
(driven by each zenwave-scripts.zw; OpenAPI/AsyncAPI/Avro code is generated at build time and is not in src/); the rest was written by agents.

Analyze each service, then the system:
- Size: LOC and NCLOC, main vs test.
- Code origin: estimate what came from the generator and what agents wrote. Use zenwave-scripts.zw, the git history
  (generation commits vs task commits listed in .zenwave/handoff/place-order-flow/log.md) and file headers. State your method.
- Architecture: layering, aggregates, transactional outbox, Kafka producers/consumers, retries and DLQ, idempotency.
- ADR compliance: does the code follow each service's ADRs?
- Idiomatic Spring Boot and Spring Kafka usage.
- Code quality: readability, duplication, error handling, logging.
- Tests: unit, integration, contract; which flow paths and compensations have a test.
- Cross-service: consistency of conventions, producer/consumer contract adherence.

Rubric (score 1-5 each, per service): architecture, ADR compliance, framework idiom, code quality,
test coverage of the flow, contract adherence.

Rules:
- Read-only: do not modify, build, run or install anything. No network. Read-only git commands (git log, git show) are fine.
- Measure with your own file tools or wc/grep. LOC = all lines; NCLOC = non-blank, non-comment lines (//, /* */, #).
- Cite file:line for every finding and mark it Observed or Inferred.
- Be skeptical: look for counter-evidence; report what does not hold as prominently as what does.
- Score each rubric criterion 1-5 (1 absent or broken, 2 major gaps, 3 adequate with notable gaps, 4 solid with minor gaps,
  5 complete, no gaps found) and justify each score.
- Write the report in English to report-microservice-implementations.md: a table per service, scores, system-level verdict.
```

<details>
<summary>Build and test it yourself (optional, not part of the prompt)</summary>

Needs Java 25, Maven and Docker (integration tests use Testcontainers). Dependencies come from GitHub Packages, which needs a GitHub token in `~/.m2/settings.xml` under server id `github`. To run the whole flow, see [arcadia-editions-microservices-compose](https://github.com/arcadia-editions/arcadia-editions-microservices-compose).

```bash
for r in *-service-java; do (cd $r && mvn verify); done
```

</details>

### 3b. How it was built: the agentic loop

> [!NOTE]
> Same caveat as [2b](#2b-how-it-was-built-the-agentic-loop): the orchestrator is a draft that proves unattended implementation from the models, not a production workflow to adopt.

```text
Repositories in ./ hold five microservices of Arcadia Editions, each built by an orchestrator agent that delegated tasks to
worker models. Each service's functional specification is its *-api repository (ZDL, AsyncAPI, Avro, OpenAPI) and the ZFL in
arcadia-editions-architecture/business-flows/place-order-flow.zfl. Technical decisions are in each service's docs/adr/.

The authors claim two things. Test both:
1. Spec sufficiency: task prompts gave workers only the models and contracts plus technical context; no functional knowledge outside them.
2. Unattended: the implementation ran orchestrated by agents, without a human writing code or steering between tasks.

Where to look, in each *-service-java:
- Start with .zenwave/routing.md and .zenwave/handoff/place-order-flow/log.md (and docs/afk-runs/ where present)
  for the task list, models, reviews and commits.
- Read the task prompts in .zenwave/handoff/place-order-flow/prompts/ and compare them with the *-api models and the ZFL.
- Sample reports/ and logs/ to confirm what each worker did; you do not need to read every file.
- Use git log and git show to check commit authors, timestamps and diffs against log.md.

Analyze, per service and compared:
- Prompt content: classify every piece of information in the task prompts as (a) from the models and contracts,
  (b) technical context (stack, conventions, file paths, ADRs, tooling), or (c) functional knowledge NOT in the models.
  List every (c) with file:line in the prompt and why it is not in the models.
- Autonomy: evidence for and against unattended execution: timestamps and gaps, commit authors, commits not in log.md,
  manual fixes, re-runs, review loops resolved by agents.
- Timeline: tasks, dates, duration, commits per task; totals (task count, wall-clock time, review rejections).
- Models: which model got which task, and how routing relates to task difficulty.
- Reviews: PASS/FAIL rate, causes of failure, fix iterations.
- If report-modulith-agentic-loop.md is available, compare with the modulith runs.

Rubric (score 1-5 each, per service): spec sufficiency (no functional leaks), autonomy, completeness and
traceability of the record, review effectiveness.

Rules:
- Read-only: do not modify, build, run or install anything. No network. Read-only git commands (git log, git show) are fine.
- Cite file:line or commit SHA for every finding and mark it Observed or Inferred.
- Be skeptical: look for counter-evidence; report what does not hold as prominently as what does.
- Score each rubric criterion 1-5 (1 absent or broken, 2 major gaps, 3 adequate with notable gaps, 4 solid with minor gaps,
  5 complete, no gaps found) and justify each score.
- Write the report in English to report-microservices-agentic-loop.md: task timeline table, list of functional leaks, scores, verdict on both claims.
```

---

## 4. Platform provisioning from contracts

Kafka topics, Schema Registry schemas and ACLs are generated from each service's AsyncAPI, AsyncAPI client and Avro files, and applied with Terraform through reusable GitHub Actions workflows. No credentials are needed to analyze it.

```bash
mkdir arcadia-provisioning && cd arcadia-provisioning
for r in arcadia-editions-architecture api-product-workflows api-contract-commons \
         orders-checkout-api catalog-inventory-api catalog-products-api \
         payments-processing-api fulfillment-shipping-api notifications-consumer-api; do
  git clone --branch website-docs/2026-12 https://github.com/arcadia-editions/$r.git
done
```

```text
Repositories in ./ (Arcadia Editions, a fictional retailer):
- *-api: asyncapi.yml, asyncapi-client.yml, avro/*.avsc and .github/workflows/ calling the reusable workflows.
- api-product-workflows: reusable workflows (.github/workflows/provision-kafka-*.yml, artifact-*, spectral-*, openlint-*),
  scripts/terraform/, terraform/common/, docs/.
- api-contract-commons: shared AsyncAPI sections (servers, bindings, traits).
- arcadia-editions-architecture: zenwave-architecture.yml, the inventory of services and contracts.

The authors claim Kafka topics, schemas and ACLs are provisioned from the API contracts, never written by hand. Test that claim.

Analyze:
- End to end: from a contract change in a *-api repo to topics, schemas and ACLs in Kafka, as a Mermaid diagram.
- What is derived from AsyncAPI vs AsyncAPI client vs Avro: topics, partitions, schemas, compatibility, ACLs, service accounts.
- Anything hand-written or configured outside the contracts, and why.
- Ownership: who owns each topic and schema; how consumers get read access.
- Environments and lifecycle: plan, develop, release, promote, destroy.
- Validation and governance: linting, artifact releases, use of the architecture manifest.
- Gaps and risks: manual steps, drift, secrets handling, what is not provisioned.

Rubric (score 1-5 each): automation (no manual steps), derivation from contracts, ownership and access control,
lifecycle and environments, governance and validation, safety.

Rules:
- Read-only: do not modify, build, run or install anything. No network.
- Cite file:line for every finding and mark it Observed or Inferred.
- Be skeptical: look for counter-evidence; report what does not hold as prominently as what does.
- Score each rubric criterion 1-5 (1 absent or broken, 2 major gaps, 3 adequate with notable gaps, 4 solid with minor gaps,
  5 complete, no gaps found) and justify each score.
- Write the report in English to report-platform-provisioning.md.
```

---

## 5. Going further

<details>
<summary>Extra analyses</summary>

Reuse the clone from the section named in each item. Append the Rules block from any main prompt.

**Spec ↔ code conformance** (clone from section 2 or 3)

```text
- For each path in business-flows/place-order-flow.zfl (happy path, stock unavailable, payment declined, retries,
  fulfillment failure, reservation expiry), find the code that implements it and the test that covers it.
- Check every compensation (void authorization, release stock, cancel order).
- Output: report-conformance.md with a path -> code -> test matrix.
```

**Governance and traceability** (clone from section 4, plus [arcadia-event-catalog](https://github.com/arcadia-editions/arcadia-event-catalog))

```text
- Is zenwave-architecture.yml consistent with the *-api contracts and with the generated EventCatalog?
- Missing, stale or orphan services, messages and flows.
- Output: report-governance.md.
```

**Contract evolution** (clone from section 4)

```text
- Pick a change to a contract (add a field, rename a message, add a consumer).
- Describe what changes in the generated Terraform plan and whether the Avro change is compatible.
- Output: report-contract-evolution.md.
```

**Implement it yourself** (clone from section 1b; this one writes code, so the read-only rule does not apply)

```text
- Pick one service. Using ONLY its *-api repository, the ZFL and its docs/adr/, implement it in an empty Spring Boot project.
- Record every question you could not answer from the specs.
- Compare your result with the real *-service-java afterwards.
```

</details>
