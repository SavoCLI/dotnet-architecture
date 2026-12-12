# Aggregates and consistency boundaries

Load when: aggregates, consistency boundaries, transaction boundaries, invariant design, aggregate roots, eventual consistency between aggregates.

## Rule

An aggregate is the smallest unit that must be consistent in one
transaction: the set of objects invariants govern together, loaded and
saved whole through its root. Everything beyond the aggregate is
eventually consistent by design, via events and compensations.

## Designing aggregates

- **One root, controlled access**: external code references the root;
  children are created/accessed through root methods that enforce
  invariants (order lines change state only via `Order` operations,
  never by poking a line entity directly).
- **Invariants decide the boundary**: if two objects must never be
  observed inconsistent (order total equals sum of lines at commit),
  they are one aggregate. If a business process tolerates minutes of
  divergence, they are separate aggregates joined by events.
- **References by id across aggregates**: no object graphs spanning
  aggregates in memory or database joins by default. Load the other
  aggregate by id through its own repository when a use case needs it.

## Transaction shape

- One aggregate per transaction is the default (and the pattern
  ACID-shaped stores reward). Multi-aggregate workflows become sagas
  (see the dotnet-messaging pack) with compensations named up front.
- Optimistic concurrency tokens live on roots (see the dotnet-data
  pack's transactions guide); version conflicts are domain outcomes,
  not surprise exceptions.
- Aggregate size is a performance decision: loading a giant root per
  request is a modeling smell; split at the invariant boundary that
  still keeps consistency where users observe it.

## Boundaries

Aggregates are not tables or classes. A table can hold several
aggregates, and an aggregate can span tables; persistence is the
dotnet-data pack's mapping problem. Overly large aggregates are often
"the whole domain" wearing a trench coat; overly small ones push
invariants into sagas nobody wrote down.

## Check before merging

- Each aggregate's invariants are listed and owned by root methods.
- Cross-aggregate work names its eventual-consistency mechanism.
- Transactions touch one aggregate, or a saga is explicitly designed.
- Roots carry concurrency tokens where contention is real.
