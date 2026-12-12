# Modular monoliths and module boundaries

Load when: modular monolith, modules, vertical slices, module boundaries, monolith vs microservices, feature modules.

## Rule

A modular monolith is one deployable with enforced internal boundaries:
modules own their data and behavior, communicate through published
contracts, and never reach into each other's tables or internals. It is
not a big-ball-of-mud with folders; the boundaries are the point.

## Shape

- **Module per capability area** (Billing, Orders, Reporting), each with
  its own public surface (commands/queries/events), its own DbContext
  or schema slice, and private internals. Cross-module calls go through
  the published surface, in-process interfaces/events today, network
  tomorrow if a module is ever extracted.
- **Vertical slices** organize by feature end-to-end (endpoint,
  handler, data access for one capability) rather than by technical
  layer across the whole app. Slices keep change local; layers keep
  change broadcast. Choose slices for product code, layers only where
  a genuine platform concern repeats.
- **Data ownership per module**: a module's tables are its own. Shared
  databases with per-module schemas/DbContexts preserve extraction
  options; shared tables with cross-module joins weld the monolith
  shut. Reporting across modules goes through published read models
  or events, not foreign-key tourism.

## Enforcement

Boundaries unenforced are suggestions. Architecture tests (see the
dotnet-testing pack) assert no cross-module internal references,
no foreign keys across module schemas, and public-surface-only access.
Module contracts are versioned like APIs (see
`../evolution/contracts-and-versioning-strategy.md`).

## When to split

Extract a module into a service when it needs independent scaling,
independent deploy cadence, fault isolation, or a different change
rate/team. Splitting "because microservices" trades in-process calls
for distributed-systems taxes (latency, partial failure, observability)
with no forcing function.

## Boundaries

A modular monolith still needs the reliability/operations discipline
of any system (see the dotnet-operations pack). Distribution is not
the only source of partial failure; a bad deploy takes the whole
monolith, which is an argument for deployment discipline (flags,
expand-contract migrations), not automatically for services.

## Check before merging

- New code lands inside a module boundary with public surface only.
- Cross-module data access goes through contracts/events/read models.
- Architecture tests cover the boundaries modules claim to have.
- Split decisions cite scaling/deploy/isolation forcing functions.
