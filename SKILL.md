# .NET Architecture

Principal-level architecture for .NET systems, one small guide at a
time. This file is the router: keep it lean, load the detail only when
a topic is in play. The sibling packs own the mechanics (data, http,
messaging, testing, operations); this pack owns how they compose.

## When this skill runs

At **initial design/planning**, before boundaries harden: module and
context boundaries, consistency choices, and deployment topology are
the expensive decisions to reverse, so they get made deliberately and
recorded.

And at **review** (`savo stage review` or `savo stage quality-control`),
even if it was not loaded earlier: re-read the guides for the areas that
changed and audit boundaries against them. Architecture reviewed only
at birth drifts silently; run it at both.

## Stage discipline

- **Research**: route from the task signals below. Event-storm the
  process when language or boundaries are unclear before drawing boxes.
- **Confirm**: name the architecture decisions in the plan (boundaries,
  consistency, deployment shape) and record significant ones as ADRs.
- **Execute**: implement inside stated boundaries; when a boundary
  needs to move, update the ADR/context map in the same change.
- **Quality control / review**: run fitness functions (architecture
  tests, dependency rules, public-surface snapshots) against the diff.

## Routing table

| When the task mentions | Load |
| --- | --- |
| modular monolith, modules, vertical slices, module boundaries | `fundamentals/modular-monoliths-and-modules.md` |
| dependency direction, ports/adapters, hexagonal/clean architecture, layering | `boundaries/dependency-direction-ports-adapters.md` |
| bounded contexts, context mapping, shared kernel, ubiquitous language | `domain/bounded-contexts-and-context-mapping.md` |
| aggregates, consistency boundaries, transaction boundaries, invariants | `domain/aggregates-and-consistency-boundaries.md` |
| application services, use cases, command handlers, orchestration | `application/use-cases-and-application-services.md` |
| CQRS, read/write separation, read models, eventual consistency views | `application/cqrs-lite-read-write-separation.md` |
| domain events vs integration events, publishing events, event contracts | `integration/domain-events-vs-integration-events.md` |
| anti-corruption layer, vendor/legacy integration, model translation | `integration/anti-corruption-layers.md` |
| event storming, domain discovery workshops, process flows | `integration/event-storming-and-flow-design.md` |
| legacy modernization, strangler fig, incremental replacement, cutover | `evolution/strangler-modernization.md` |
| contract versioning strategy, breaking changes, deprecation policy | `evolution/contracts-and-versioning-strategy.md` |
| ADRs, decision records, tradeoff documentation | `decisions/adrs-and-tradeoff-records.md` |
| quality attributes, fitness functions, architecture tradeoffs, evaluation scenarios | `quality/quality-attributes-and-fitness-functions.md` |
| microservices vs monolith, service splitting, deployment units, extraction | `deployment/deployment-topologies-and-service-splitting.md` |
| SaaS tenancy architecture, tenant isolation strategies, control/data plane | `tenancy/saas-tenancy-architecture.md` |
| cells, blast radius, bulkheads, isolation architecture, failure containment | `scaling/cell-architecture-and-isolation.md` |
