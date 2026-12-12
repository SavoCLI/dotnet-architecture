# Domain events vs integration events

Load when: domain events, integration events, event publishing, internal events, public contracts, event naming.

## Rule

Domain events live inside a context (in-memory notifications that
domain logic reacts to). Integration events are published contracts
for other contexts/services (versioned, additive, owned as public API).
Conflating them leaks internal domain language into public contracts
and couples consumers to your internals.

## Domain events

- Raised by aggregates during use-case execution, handled in-process
  (same transaction scope, same deployment) to trigger domain
  reactions: invariant follow-ups, domain service calls, state
  transitions.
- Shape is internal and free to change with the domain; names use the
  context's ubiquitous language in past tense (`OrderPlaced`).
- They are not persisted history by default and carry no compatibility
  duties beyond the context boundary.

## Integration events

- Published outside the context via the transactional outbox
  (dotnet-data/messaging packs), versioned like API contracts
  (additive evolution, tolerant readers), named for consumers
  (`OrderPlacedV1` at the schema level, clean past-tense names in code).
- Payloads are DTOs designed for consumers (ids, amounts, timestamps,
  correlation ids), never entity graphs.
- One domain happening may produce zero, one, or several integration
  events; translation from domain to integration events is an
  explicit mapping owned by the publishing context.

## Boundaries

If an event must survive restarts, cross services, or be replayed, it
is an integration event with persistence/retention duties, whatever
it started life as. Conversely, publishing every domain event to the
bus "for observability" welds consumers to internals; publish
deliberately.

## Check before merging

- Internal reactions use domain events; cross-boundary uses
  integration events via outbox.
- Integration payloads are DTOs with version/evolution plan.
- Consumer-facing names/shapes are reviewed like API contracts.
- No entity graphs or internal types in published payloads.
