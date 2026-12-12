# Quality attributes and fitness functions

Load when: quality attributes, architecture fitness functions, tradeoffs, performance security operability requirements, architecture evaluation scenarios.

## Rule

Architecture is tradeoff management among quality attributes
(performance, security, availability, cost, evolvability, operability).
Name the attributes, quantify the scenarios that test them, and encode
the measurable ones as fitness functions the build enforces.

## From adjectives to scenarios

"Scalable", "secure", and "fast" are not requirements. Scenarios are:

- "Sustain 2,000 rps with p95 < 250ms on 4 instances" (performance is
  tested by load tests, see the dotnet-testing and dotnet-operations
  packs).
- "A compromised read-only credential cannot read other tenants'
  rows" (security is tested by authorization-matrix tests).
- "Deploy a new payment provider behind the existing port in under a
  week" (evolvability is tested by how many seams change, reviewed
  structurally).

Each scenario names stimulus, environment, response, and measure.
Quality-attribute workshops exist to surface conflicts early:
consistency vs availability, security friction vs conversion,
performance vs evolvability, each resolved by priorities per context,
not by slogan.

## Fitness functions

Executable checks that an attribute decision still holds:

- Architecture tests for dependency/coupling rules (dotnet-testing pack).
- Performance budgets in CI (allocation/latency regressions).
- Security gates: dependency audit, secret scanning, header/auth
  assertions (dotnet-security pack).
- Operability checks: SLO dashboards exist, alerts have runbooks,
  probes split correctly (dotnet-operations pack).

Fitness functions rot like tests: review them when attributes change,
delete the ones measuring yesterday's priorities.

## Boundaries

Not every attribute deserves a function; unmeasurable aspirations stay
review criteria. The discipline is making the important tradeoffs
explicit and recurrently verified, not turning architecture into a
dashboard of vanity numbers.

## Check before merging

- Significant designs name quality scenarios with measures.
- Traded-off attributes and accepted losses are written in the ADR.
- Measurable claims have fitness functions in CI or scheduled jobs.
- Fitness suite reviewed when priorities/attributes change.
