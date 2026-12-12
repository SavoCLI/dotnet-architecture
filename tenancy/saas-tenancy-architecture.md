# SaaS tenancy architecture

Load when: SaaS tenancy architecture, tenant isolation strategies, noisy neighbor, control plane data plane, tiered tenants, per-tenant deployment.

## Rule

Tenancy is an architecture dimension, not a WHERE clause: isolation
strength, noisy-neighbour control, and operational cost trade off by
strategy. Choose per tenant tier with eyes open, and make the tenant
context flow through every layer (see the dotnet-data pack for the
data mechanics).

## Strategy ladder

- **Shared everything, tenant column**: one deployment, one schema,
  tenant predicates everywhere. Cheapest ops, weakest neighbour
  isolation; needs quotas/rate limits per tenant to survive abuse.
- **Shared app, isolated data** (schema/database per tenant): stronger
  isolation and per-tenant backup/restore, migration fan-out cost.
- **Dedicated deployments per tenant**: maximum isolation and
  customisability, maximum operational cost. Reserved for regulated,
  whale, or sovereignty-bound tenants.
- **Hybrid tiers**: most tenants shared, whales/incumbents dedicated,
  with the same codebase and contracts across tiers. The decision
  point is per-tenant placement, moved by data migration tooling,
  not code forks.

## Control plane vs data plane

- **Control plane**: tenant registry, provisioning, billing, plan
  changes, placement decisions. Slow-changing, strongly audited.
- **Data plane**: request processing under a tenant context resolved
  from auth (see `../domain/bounded-contexts-and-context-mapping.md`
  for context discipline around tenant-scoped terms).
- Tenant lifecycle (provision, suspend, export, erase) is a designed
  workflow with data movement verified per store, queue, cache, and
  backup retention (dotnet-data pack, dotnet-security privacy guide).

## Noisy neighbour controls

Per-tenant quotas and rate limits (dotnet-security pack), bulkheads
for expensive operations, per-tenant connection/queue budgets, and
placement of whale tenants onto dedicated cells (see
`../scaling/cell-architecture-and-isolation.md`) keep one tenant's
success from becoming everyone's outage.

## Boundaries

Tenancy strategy can change per tier over time (shared to dedicated
for a whale) only if placement is data, not code paths. Hard-coded
per-tenant branches are the anti-pattern this design avoids.

## Check before merging

- Isolation strategy per tier named with upgrade path.
- Control/data plane separation maintained; placement is data-driven.
- Per-tenant quotas and bulkheads exist for shared tiers.
- Tenant lifecycle (provision/erase/export) tested end to end.
