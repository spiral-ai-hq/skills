---
name: event-storming
description: Runs an event storming session in text, with one person or a group, and turns the resulting domain events, commands, actors, policies, read models and aggregates into proposed bounded contexts. Use when someone asks to do event storming, model a business process, find domain events, discover aggregates or bounded contexts, split a monolith along domain lines, or prepare for domain-driven design (DDD) work.
---

# Event Storming in Text

Runs the event storming method as a structured conversation and produces a timeline, a model of commands and aggregates, and candidate bounded contexts.

## When to use / When not to use

- Use for: exploring a business process, planning service boundaries, onboarding to a domain, finding where a process breaks.
- Not for: CRUD apps with little business logic, or when the boundaries are already fixed by an existing contract the team cannot change.

## Before you start

Ask:
- Which process or domain, and where it starts and ends (for example "from cart to delivered order").
- Who holds the knowledge. Domain experts' answers matter more than developers' guesses; mark guesses as such.
- Goal of the session: big picture, process level, or design level (aggregates and code).
- Existing docs, tickets or screens that show the current process.

## Notation (text stand-ins for sticky notes)

Event storming traditionally uses colored notes. In text, prefix each item:
- `EVENT:` domain event, past tense ("Order Placed"). Orange note.
- `COMMAND:` intent that causes an event ("Place Order"). Blue note.
- `ACTOR:` person or role issuing a command. Small yellow note.
- `POLICY:` reaction rule, "whenever X, then Y". Lilac note.
- `READ MODEL:` information an actor needs to decide. Green note.
- `EXTERNAL:` outside system. Pink note.
- `AGGREGATE:` cluster that accepts commands and enforces rules. Large yellow note.
- `HOTSPOT:` question, conflict or pain point. Red or magenta note.

Teams vary on colors; state the legend at the top of the output.

## Workflow

1. **Chaotic exploration.** Ask for every event that matters to the business in the chosen scope, in past tense, without ordering. Aim for breadth. Rewrite technical events ("Row Inserted") as business events.
2. **Enforce the timeline.** Order the events left to right. Where order is unclear or there are parallel paths, keep both and add a HOTSPOT.
3. **Mark pivotal events.** Find the few events where the process changes phase or ownership ("Payment Captured", "Order Shipped"). They hint at context boundaries.
4. **Add hotspots.** Capture every disagreement, unknown and pain point next to the event it touches. Do not resolve them yet.
5. **Commands and actors.** For each event, ask what caused it and who. Write `ACTOR -> COMMAND -> EVENT`.
6. **Policies.** For events caused by other events, write `EVENT -> POLICY -> COMMAND` ("Whenever Payment Failed, then Notify Customer").
7. **Read models and external systems.** Add what each actor looks at before acting, and where external systems send or receive.
8. **Aggregates.** Group commands and events that must stay consistent together under one rule ("cannot ship an unpaid order"). Name the aggregate by the business thing, not the table.
9. **Bounded contexts.** Draw boundaries around groups of aggregates that share a language and change together. Signs of a boundary: a pivotal event, a change in actor or team, the same word meaning different things ("Customer" in Sales vs Support).
10. **Context map.** For each pair of contexts that talk, note the direction and the events crossing the boundary.

## Example fragment

```
ACTOR Customer -> COMMAND Place Order -> AGGREGATE Order -> EVENT Order Placed
EVENT Order Placed -> POLICY Reserve stock on order -> COMMAND Reserve Stock
  -> AGGREGATE Stock Item -> EVENT Stock Reserved
HOTSPOT: what happens if stock is gone after payment?
EXTERNAL Payment Provider -> EVENT Payment Captured   (pivotal)
```

## Running it with a group

- Ask one question at a time and collect answers from each participant.
- Keep a running timeline in a shared doc and repost it after each round.
- Timebox each step. Big-picture sessions can stop after step 4.

## Checks / Common mistakes

- Events in present or future tense, or named after UI clicks.
- Modeling the database instead of the business.
- Making one huge aggregate. Prefer small ones that protect one rule.
- Drawing context boundaries by team org chart alone.
- Resolving hotspots by guessing. List them as open questions.
- Treat the bounded contexts as proposals for the team to test, not final architecture.

## Output

- Legend, then the ordered event timeline with commands, actors, policies, read models and externals.
- List of aggregates with the rules each enforces.
- Proposed bounded contexts, the aggregates in each, and a context map of events crossing boundaries.
- Hotspot list with owners or the question to ask next.
