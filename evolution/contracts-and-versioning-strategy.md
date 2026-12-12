# Contracts and versioning strategy

Load when: contract versioning, API evolution, schema evolution strategy, breaking changes, expand-and-contract across HTTP/messaging/data, compatibility policy.

## Rule

Every boundary that outlives a deploy is a contract, and contracts
evolve additively or by explicit version. One compatibility policy,
stated once, should govern HTTP APIs, message schemas, stored data
shapes, and module public surfaces alike.

## The policy, stated once

- **Additive is safe**: new optional fields, new endpoints/topics,
  new enum values (with tolerant consumers), new read-model columns.
- **Breaking is versioned**: removed/renamed/retyped fields, changed
  semantics under the same name, tightened validation. Breaking
  changes ship as v2 (route, schema subject, package version) with a
  deprecation window for v1.
- **Deprecation is a process**: announce, measure v1 usage, migrate
  consumers (generated clients make this visible), remove on schedule.
  "Deprecated" without telemetry and a date is permanent.

## Per-surface mechanics (pointers, not repeats)

- HTTP: URL/media-type versioning and sunset headers (dotnet-http pack).
- Messaging: registry compatibility modes and additive rules
  (dotnet-messaging pack).
- Data: expand-and-contract migrations (dotnet-data pack).
- Modules in a monolith: public-surface snapshots make internal
  breaking changes visible in review (dotnet-testing pack's
  architecture tests).

## Consumer readiness

Versioning succeeds when consumers can discover and adopt deliberately:
changelogs per contract, generated clients pinned per version, contract
tests in CI for every published surface. A version nobody can detect
consuming is a version nobody removes.

## Boundaries

Internal-only surfaces (same repo, same deploy) can break in lockstep;
the moment a second deployable, team, or external client consumes it,
the policy applies. When unsure whether it is internal, treat it as
external: the cost asymmetry is enormous.

## Check before merging

- Compatibility policy referenced in the PR for contract changes.
- Breaking changes carry new versions and migration windows.
- Deprecations have usage telemetry and removal dates.
- Generated clients/snapshots updated in the same change.
