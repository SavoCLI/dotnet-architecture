# ADRs and tradeoff records

Load when: ADRs, architecture decision records, tradeoff analysis, decision documentation, reviewing architecture proposals.

## Rule

Significant architecture choices get a short written record: context,
alternatives considered, decision, and consequences. The next team
should be able to learn *why* in five minutes instead of excavating
chat logs and blaming the code.

## ADR shape (one page)

```markdown
# ADR-0042: Adopt transactional outbox for order events

## Status
Accepted (supersedes ADR-0017), 2026-01-15

## Context
Order writes must publish OrderPlaced reliably; direct publish after
SaveChanges lost events in two incidents.

## Options considered
1. Outbox table + polling relay (chosen)
2. CDC (Debezium) publishing
3. Accept at-most-once with reconciliation job

## Decision
Option 1: atomicity inside the existing database, relay lag SLO 5s.

## Consequences
+ No lost events on crash/delivery failure windows
+ Relay operations and lag alerting owned by Orders team
- Extra table + relay service to operate; consumers must dedupe
```

## Operating the records

- ADRs live in the repo (`docs/adr/####-title.md`), numbered, immutable
  once accepted: supersede with a new ADR, never edit history rewrites.
  Status line (`Proposed/Accepted/Superseded by ADR-XXXX`) is the index.
- Triggers: new service/module boundaries, persistence/consistency
  model changes, auth/trust boundary changes, vendor/platform choices,
  anything expensive to reverse. Routine coding choices do not need ADRs.
- Reviewers read ADRs during architecture review; an ADR that contradicts
  the diff is a finding, and superseding it is a PR, not a hallway chat.

## Boundaries

ADRs record decisions, not designs: detailed design belongs in code,
RFCs, or specs that ADRs link to. A perfect ADR process that produces
no records because everything is trivial is fine; a repo with fifty
"temporary" choices and zero records is excavating later.

## Check before merging

- Irreversible/expensive choices carry an ADR or link an existing one.
- Alternatives and rejected options are named honestly.
- Consequences include operational costs and owners.
- Superseded ADRs point forward; history is not rewritten.
