# Cell architecture, bulkheads and blast radius

Load when: cell architecture, bulkheads, blast radius, isolation by cell, shard architecture, failure containment, multi AZ design.

## Rule

Design the blast radius before outages design it for you: cells,
bulkheads, and per-dependency limits contain failures to a slice of
traffic or tenants instead of the whole system. Availability is
partitioning policy plus recovery mechanics, not hope.

## Cells

- A **cell** is a self-contained slice (app instances, data partition,
  queues, caches) serving a subset of tenants/users. Cells scale and
  fail independently; placement decisions route tenants to cells, and
  losing a cell affects only its slice.
- Cell sizing balances isolation against utilisation: too small wastes
  capacity and multiplies operational surfaces; too large re-creates
  the monolith blast radius. Rebalance tooling (tenant migration
  between cells) is part of the design, not an afterthought.
- Deployments roll by cell, so version skew across cells is normal:
  contracts must tolerate old/new coexistence (see
  `../evolution/contracts-and-versioning-strategy.md`).

## Bulkheads inside cells

- Per-dependency concurrency limits, connection pools, and thread
  pools stop one slow dependency or hot tenant consuming everyone
  (see the dotnet-operations pack's resilience guide).
- Queue-based load levelling with per-tenant fairness keeps noisy
  tenants from starving others; shed load explicitly (429/backpressure)
  instead of collapsing latency for all.

## Failure containment drills

- Az/region evacuation, cell loss, and dependency death are rehearsed
  (chaos guide in dotnet-operations): traffic drains, tenants rehome,
  data replication catches up, and the measured recovery time feeds
  SLO/error-budget decisions.
- Saturation signals per cell (queue age, pool waits) alert before
  the coupling between cells (shared databases, shared brokers)
  becomes the real blast radius nobody drew.

## Boundaries

Cells multiply operational surfaces: per-cell dashboards, deploys,
and capacity reviews. If the team cannot operate two cells well, one
well-run cell with bulkheads beats a pretend architecture nobody can
reason about.

## Check before merging

- Blast radius per failure mode stated (cell, dependency, tenant).
- Bulkheads/limits exist for shared downstreams and hot tenants.
- Cell placement and rebalancing procedures documented/tested.
- Cross-cell shared components inventoried as coupling risks.
