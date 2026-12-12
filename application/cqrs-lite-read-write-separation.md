# CQRS-lite: separating reads and writes when it pays

Load when: CQRS, read models, write models, command query separation, event sourcing decisions, projection rebuilds.

## Rule

CQRS separates the write model (behavior, invariants, aggregates)
from read models shaped for queries, at the price of eventual
consistency between them. Adopt the separation only where query shapes
genuinely fight the write model; command/query separation (distinct
handlers, projections) without distributed read stores captures most
of the benefit.

## The lite version (usually enough)

- **Commands** go through application services and aggregates
  (see `use-cases-and-application-services.md`), producing events.
- **Queries** read projections/DTOs shaped per screen or endpoint,
  served from the same database with `AsNoTracking` projections
  (dotnet-data pack) or a read-optimized schema.
- No event sourcing required: events are integration signals and
  projection updaters, not necessarily the source of truth.

## When full separation pays

- Read shapes are reporting-scale, differently scaled, or served from
  search indexes while writes stay transactional.
- Multiple consumers need denormalized views the write schema cannot
  serve without joins that hurt.
- Event sourcing itself is the requirement (audit replay, temporal
  queries), accepting its storage/upcasting costs deliberately
  (dotnet-messaging contracts guide applies to stored events too).

## Consistency price tag

Read models lag writes by however long projection updates take.
Name the staleness budget per query ("your own writes read back
immediately via session guarantees; other tenants' views lag
seconds"), and design handlers so users are not gaslit by their own
just-submitted changes unless the product accepts it.

## Boundaries

CQRS is not CRUD-with-extra-steps: if reads and writes share one shape,
one store, and one consistency requirement, a separated model is
ceremony. Event sourcing is a separate, larger commitment (event
store, snapshots, upcasters, rebuild operations) than CQRS naming.

## Check before merging

- Separation justified by named query/scale pressure, not fashion.
- Read-model lag/staleness budget documented per surface.
- Projection rebuild/replay procedure exists and is tested.
- Writes still enforce invariants in aggregates, not in read models.
