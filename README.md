# dotnet-architecture

A Savo skill pack for principal-level software architecture in .NET
systems. It is a set of small, single-topic guides an LLM loads on
demand through Savo, so only the context a task actually needs enters
the conversation: modular monoliths and module boundaries, dependency
direction with ports and adapters, bounded contexts and context
mapping, aggregates and consistency boundaries, use-case application
services, CQRS-lite read/write separation, domain vs integration
events, anti-corruption layers, event storming, strangler
modernization, contract/versioning strategy, ADRs, quality attributes
and fitness functions, deployment topologies and service splitting,
SaaS tenancy architecture, and cell architecture.

This pack runs at two moments that matter. At **initial design and
planning**, because boundaries, consistency models, and deployment
topologies are the decisions that are expensive to reverse once code
and data depend on them. And again at **review**
(quality-control and final-review stages), where the guides for
changed areas are re-read and the diff is audited against stated
boundaries: dependency direction, module data ownership, public
surface changes, and fitness functions. Architecture that is only
reviewed at birth drifts into the very coupling it was drawn to avoid.

## Install and use

```bash
savo install github:SavoCLI/dotnet-architecture
savo install github:SavoCLI/dotnet-architecture -g   # global
savo get-skills architecture
savo read dotnet-architecture fundamentals/modular-monoliths-and-modules.md
savo stage review                                  # load at review time
```

In a task prompt, ask the LLM to use Savo (`savo introduce`), then let
it route by tag and load guides as topics come up. The guides are
small on purpose: each states a rule, the mechanism that makes the
naive shape fail, the shape to use instead, where it stops applying,
and the checks to run before merging.

## Categories

| Category | Guides |
| --- | --- |
| `fundamentals/` | Modular monoliths, module data ownership, vertical slices |
| `boundaries/` | Dependency direction, ports and adapters, composition roots |
| `domain/` | Bounded contexts/context mapping, aggregates and consistency boundaries |
| `application/` | Use-case application services, CQRS-lite read/write separation |
| `integration/` | Domain vs integration events, anti-corruption layers, event storming |
| `evolution/` | Strangler modernization, one compatibility policy across surfaces |
| `decisions/` | ADRs: context, options, decision, consequences |
| `quality/` | Quality-attribute scenarios and executable fitness functions |
| `deployment/` | Monolith-to-service extraction triggers, distributed-monolith traps |
| `tenancy/` | SaaS isolation strategies, control/data plane, noisy neighbours |
| `scaling/` | Cells, bulkheads, blast-radius design and drills |

## Stance

Architecture here is tradeoff management with receipts: boundaries
are enforced by tests, significant choices are recorded as ADRs,
contracts evolve additively or by explicit version, and deployment
splits follow measured forcing functions rather than fashion. The
sibling packs own the mechanics (data, http, messaging, testing,
operations, performance, security); this pack owns how they compose
into systems that stay understandable as they grow.

Part of the `SavoCLI` skill family. See the `savo-skills` contributor
guide (`Creating-A-Skill.md`) for how guides like these are written and
kept small.
