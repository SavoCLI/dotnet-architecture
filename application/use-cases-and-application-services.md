# Use cases and application services

Load when: application services, use cases, command handlers, application layer, orchestration logic, transaction scripts vs domain model.

## Rule

Application services orchestrate use cases: load aggregates, apply
domain behavior, persist, publish events, return results. They belong
to exactly one context's workflow, and they stay thin enough that the
domain holds the rules being orchestrated.

## Anatomy of a use case

- **Trigger**: a command (intent to change) or query (ask for data)
  object from the boundary (HTTP, message, CLI).
- **Orchestration**: authorize at the use-case level, load the
  aggregate, invoke domain operations, save in one transaction,
  emit integration events (outbox) in the same commit.
- **Result**: a DTO or primitive outcome for the caller, never the
  aggregate graph handed upward.

Handler-per-use-case shape (a small class per command/query) scales
better than a god `OrderService` with forty methods, because each use
case's dependencies, transaction, and tests stay local.

## Transaction scripts vs domain model

A transaction script (procedural steps in the service) is honest for
CRUD-shaped workflows with few invariants. A domain model pays when
rules are rich, reused across use cases, or invariant-heavy. Decide
per context; mixing models where every complex rule hides in services
while entities are data bags is the worst of both.

## Boundaries

Application services do not do input validation belonging to the
boundary (dotnet-http pack), infrastructure retries, or HTTP status
mapping. Those are adapters' jobs. They also do not reach across
contexts: they call other contexts through published contracts
(see `../integration/anti-corruption-layers.md`).

## Check before merging

- Each use case is one handler with local dependencies and one transaction.
- Domain rules live in the domain; services orchestrate, not invent.
- Results are DTOs; aggregates never cross the application boundary.
- Events publish via outbox in the same commit as the state change.
