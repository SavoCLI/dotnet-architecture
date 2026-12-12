# Dependency direction, ports and adapters

Load when: dependency direction, ports adapters, hexagonal architecture, clean architecture, layering, DIP, infrastructure dependencies.

## Rule

Dependencies point toward the domain core: use-case code defines ports
(interfaces) for infrastructure it needs, adapters implement them at
the edge, and the domain depends on nothing outside itself. Inverting
dependencies is what makes cores testable and replaceable.

## Shape

- **Core/domain**: entities, value objects, domain services, business
  rules. Depends on the language and durable domain concepts only.
- **Application/use cases**: orchestrate domain logic and declare ports
  (`IOrderRepository`, `IPaymentGateway`, `IClock`) as interfaces the
  core owns.
- **Adapters/infrastructure** (EF Core, HTTP clients, brokers, file
  systems): implement ports, own framework types, and are referenced
  by the composition root, never by core code.

Frameworks (ASP.NET Core, EF) are adapters here: they may host the app
and persist it, but their types do not leak into domain signatures.

## Mechanics that keep it honest

- Ports are small and named for the capability (`reservations:IStockGateway`),
  not general services with 40 methods. Narrow ports fake cleanly in
  tests and mock honestly.
- The composition root (`Program.cs`) is the one place all adapters are
  known; feature code never news up infrastructure.
- Architecture tests assert the direction (see
  `../quality/quality-attributes-and-fitness-functions.md`): no
  infrastructure references from domain assemblies, no EF types in
  domain signatures slipping back in through convenience.

## Boundaries

Ceremony has a cost: a CRUD-only internal tool may not repay ports and
adapters everywhere. The rule scales: keep the domain testable and the
edges swappable where change is expected; pragmatism for throwaway
screens is a decision, recorded as one.

## Check before merging

- Core/application code depends only on owned abstractions.
- Ports are narrow, capability-named, and owned by the consumer side.
- Framework types stop at adapters; composition root wires everything.
- Architecture tests cover the dependency direction.
