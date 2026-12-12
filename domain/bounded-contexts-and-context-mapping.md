# Bounded contexts and context mapping

Load when: bounded contexts, context mapping, shared kernel, customer supplier, ubiquitous language, domain boundaries, DDD contexts.

## Rule

A bounded context is where a term has one precise meaning. "Customer",
"Order", and "Product" in Sales, Shipping, and Billing are different
models that happen to share nouns; the context map records how those
models relate so integration does not smear them into one mushy model.

## Mapping patterns that recur

- **Customer/Supplier**: downstream consumes upstream's published
  model as-is. The contract is the upstream's problem to keep stable.
- **Anti-Corruption Layer (ACL)**: downstream translates the upstream
  model into its own before use (see
  `../integration/anti-corruption-layers.md`). Essential when the
  upstream is a vendor API, a legacy system, or a politically separate
  team's context-blurred model.
- **Shared Kernel**: a small subset both contexts agree to own jointly
  (money, ids, shared enums). Deliberately tiny; kernel growth is
  coupling growth and must be governed.
- **Partnership / Separate Ways**: shared fate with joint planning, or
  consciously no integration and duplicated concepts. Naming the
  relationship honestly beats pretending all contexts are partners.
- **Open Host Service / Published Language**: upstream offers a stable,
  versioned protocol/language for many downstreams (the events of
  `../integration/domain-events-vs-integration-events.md`).

## Modeling discipline

- Names are context-scoped: `Sales.Order` and `Fulfilment.Order` can
  differ in shape safely because mapping contracts translate CSF.
  One global `Order` class shared by all teams is how contexts merge
  by accident.
- Integration points are where context maps are enforced: ACLs,
  published events with explicit schemas, ports implemented by adapters.
- Context boundaries follow change and ownership: teams that release
  together, data owned together, invariants enforced together.

## Boundaries

Bounded contexts are conceptual/logical first; deployment splits
follow later if justified (see
`../deployment/deployment-topologies-and-service-splitting.md`).
Drawing service boxes before contexts are understood manufactures
distributed monoliths with network latency.

## Check before merging

- Changed models name their context and affected mappings.
- Cross-context access goes through ACLs/published contracts, not shared tables.
- Shared kernel elements are few, reviewed, and versioned.
- New integrations state their relationship pattern in the context map.
