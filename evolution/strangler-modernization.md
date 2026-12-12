# Strangler modernization for legacy systems

Load when: strangler fig, legacy modernization, incremental migration, replacing legacy system, dual running, cutover planning.

## Rule

Replace legacy systems incrementally behind a facade: route slices of
traffic/behavior to the new implementation, keep old and new
consistent during overlap, and retire the old one slice by slice.
Big-bang rewrites fail on schedule a decade before they fail on design.

## The mechanics

- **Facade/routing**: a strangler façade (gateway, feature flags,
  route rules) decides per capability/request which system serves it.
  The seam is per use case, not per table or per class.
- **Anti-corruption layer**: the new system's port to the old one
  translates models at the boundary (see
  `../integration/anti-corruption-layers.md`); new domain code never
  speaks legacy dialect.
- **Data coexistence**: dual writes, CDC replication, or read-through
  with reconciliation jobs keep both stores consistent during overlap.
  Pick the mechanism per dataset and test reconciliation counts, not
  hopes.
- **Cutover per slice**: move read traffic, then writes, per capability,
  with old paths kept callable until the slice proves out. Rollback is
  routing, not redeployment.

## Operating the migration

- Characterization tests pin legacy observable behavior before touching
  each slice (dotnet-testing pack); contract tests pin the façade's
  external behavior throughout.
- The legacy system gets freeze discipline: new features land in the
  new system behind the façade, legacy receives only fixes needed for
  coexistence. Without this, the target moves forever.
- Retirement dates per slice with owners; "temporary" dual-run state
  left unowned becomes the permanent architecture by default.

## Boundaries

Strangling works when slices are behaviorally separable. Tightly
coupled transaction scripts across the whole legacy surface may need
replacement by bounded context (one whole context at a cutover, with
data migration) rather than per-endpoint routing.

## Check before merging

- Each migrated slice has characterization/contract tests and a cutover step.
- Data coexistence mechanism and reconciliation checks are automated.
- Legacy freeze scope written; new features route to the new system.
- Rollback per slice is routing/config, rehearsed before cutover.
