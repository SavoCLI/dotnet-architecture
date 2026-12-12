# Deployment topologies and when to split services

Load when: service splitting, modular monolith vs microservices, deployment units, extraction criteria, distributed monolith anti-pattern.

## Rule

Start as a modular monolith and extract services only under forcing
functions: independent scaling, independent deploy cadence, team
ownership boundaries, fault isolation, or compliance separation.
Splitting on noun boundaries alone manufactures distributed monoliths.

## Extraction triggers (name yours)

- **Scale divergence**: one module needs 10x instances while others
  idle; running as a service scales it without replicating the rest.
- **Deploy cadence**: a module ships daily inside a monthly monolith
  release train, or has a different risk/audit profile.
- **Team autonomy**: multiple teams blocked on one release pipeline and
  shared database deserve separate deployables with contracts.
- **Fault isolation**: a noisy module's saturation must not take down
  the revenue path; bulkheads first, extraction when bulkheads are not
  enough (see `../scaling/cell-architecture-and-isolation.md` and the
  dotnet-operations pack).

## Extraction mechanics

- The module already has ports, its own data ownership, and published
  contracts (see `../fundamentals/modular-monoliths-and-modules.md`), so
  extraction is a deployment change, not a rewrite.
- Replace in-process calls with the messaging/HTTP contracts already
  designed for them; add the distributed-systems taxes consciously:
  latency, partial failure, observability across hops, versioning.
- Data extraction follows expand-and-contract: the module's tables
  move ownership via replication/outbox and dual-read windows, never a
  flag-day schema split (dotnet-data pack).

## Anti-patterns

- **Distributed monolith**: services that only work when deployed
  together, sharing a database or requiring lockstep releases. It has
  network costs and monolith coupling, the worst of both.
- **Nano-services**: per-entity services that turn one transaction
  into six network calls and a saga nobody designed.

## Boundaries

Regulatory or vendor constraints can force splits early (data
residency, partner-operated components). Those are legitimate forcing
functions; record them in ADRs so future simplifications can revisit.

## Check before merging

- Split proposal names its forcing function and measured pressure.
- Module boundaries/contracts pre-exist the extraction (no rewrite).
- Distributed costs (failure modes, tracing, versioning) are budgeted.
- Rollback to monolith path is understood before the first extraction.
