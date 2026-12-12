# Event storming and flow design

Load when: event storming, workshops, domain discovery, process mapping, event flows, identifying aggregates and contexts.

## Rule

Event storming is a facilitated modeling technique, not documentation
theatre: domain experts and engineers place past-tense domain events on
a timeline, find the commands that caused them, the aggregates they
mutate, and the policies that react, until language and boundaries
sharpen.

## The board, minimally

- **Orange events**: things that happened in the domain, past tense
  (`PaymentCaptured`), discovered from real process walkthroughs.
- **Blue commands**: intentions that cause events (`CapturePayment`),
  owned by actors (people/systems) who issue them.
- **Aggregates**: where commands land and invariants live; clustering
  events/commands by aggregate is where boundaries become visible.
- **Policies**: reactions ("when payment captured, dispatch shipment"),
  which become process managers/sagas or simple event handlers.
- **External systems/read models**: integrations and projections enter
  the board explicitly, with the ACL/context questions they raise.

## What it produces

- A **shared vocabulary** (ubiquitous language) with contested terms
  resolved by the people who own the process, not by developers
  guessing.
- **Boundary candidates**: clusters that change together are context
  candidates; events crossing clusters are integration contracts.
- **Hot spots**: missing commands, unclear owners, policy loops:
  these become design questions and, later, tests and ADRs
  (see `../decisions/adrs-and-tradeoff-records.md`).

## Operating it

Keep it timeboxed and specimen-driven (walk a real recent case end to
end), photograph the board into the repo with date/attendees, and
harvest outcomes into context maps and model updates. A storming board
nobody converts into code structure within weeks was a workshop, not
architecture.

## Boundaries

Event storming discovers flows; it does not design schemas, APIs, or
deployments. Follow it with the data/messaging/http packs for those
layers, and revisit the board when the domain process changes.

## Check before merging

- New processes get a storming pass or an explicit reason to skip.
- Board outputs land as context maps, models, and ADRs in the repo.
- Hot spots have owners and follow-up tickets.
- Language changes propagate to code names, not just the board photo.
