# Anti-corruption layers (ACLs)

Load when: anti-corruption layer, ACL, external system integration, vendor API translation, legacy integration, partner APIs.

## Rule

An anti-corruption layer translates a foreign model into your domain's
language at the boundary, so upstream concepts, quirks, and churn stop
at the adapter. Integrating by leaking the upstream model straight
into your core makes your domain a dialect of someone else's system.

## Shape

- **Translator at the edge**: adapters implement your ports
  (see `../boundaries/dependency-direction-ports-adapters.md`) and
  inside them map vendor/legacy DTOs, status codes, error shapes,
  and id spaces into domain types and commands.
- **One translation, tested**: mapping tables/fixtures for every
  upstream variant (including their error payloads and deprecated
  fields), contract tests against recorded upstream fixtures.
- **Upstream churn stays upstream**: upstream renames, new enum
  values, pagination quirks, and retry semantics are absorbed or
  deliberately surfaced as domain outcomes, never forwarded raw.

## When ACLs pay

Vendor APIs, acquired-company systems, mainframe/legacy feeds, and
partner webhooks: anywhere the producer's model is not your ubiquitous
language. For your own published contracts consumed by your own
contexts, the published-language pattern may suffice without a full
ACL, but the translation point still exists explicitly.

## Boundaries

An ACL is not a generic ESB or a mapping library spree; it is a
per-upstream translation component with tests. Shared kernels
(see `bounded-contexts` in the domain guides) are the exception where
two contexts deliberately share a tiny model instead of translating.

## Check before merging

- No upstream types in domain/application signatures.
- ACL mappings tested with recorded upstream fixtures incl. errors.
- Upstream versioning/deprecation handled in the adapter first.
- ACL failures surface as domain outcomes, not raw upstream exceptions.
