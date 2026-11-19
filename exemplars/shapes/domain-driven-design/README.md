# Domain-driven design: claims adjudication for a crop insurer

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

A regional crop insurer pays farmers for damaged crops. Agronomists measure the damage, adjusters
decide what the policy owes, and finance sends the money. Each group says "claim", "loss", and "open"
and means something different; one shared "loss" column has already cost money. The rules change every
crop year and are argued over. A correction can arrive after money has moved, and a wrong payout is
real dollars an auditor will ask about.

## Forces

SE1/D14's seven questions, asked of this problem.

| Ask of the problem | Here | Present? |
| ------------------ | ---- | -------- |
| Does anything change state, and who owns it? | A claim moves from notice to decided to paid, with guards (REQ1/NT-1, REQ1/AD-3, REQ1/PY-1). | Strong |
| Is the model ours, or someone else's? | Ours, except policy terms (the vendor's) and confirmations (the bank's). | Ours; two foreign edges |
| Do many cases differ only in data? | Rule set versions are cases picked by date, but they differ in logic too. | Weak |
| Are there rules people argue about? | Yearly, between three groups, with money on the answer (REQ1/AD-2, REQ1/RU-1). | Strong |
| Does a word change meaning somewhere? | "Loss" is bushels, decided dollars, or sent dollars; "open" is a claim or a payable (REQ1/WD-1). | Strong |
| More than one surface, or source? | Three groups of users; two foreign sources. | Present |
| Is history a requirement, or will outsiders extend it? | Decisions are explained for 7 years *(invented)* (REQ1/AU-1). Nobody outside extends anything. | History yes; extension absent |

Scale and speed are absent too: 23 users *(invented)*.

## Why this shape

Words that change meaning call for borders and a name for what crosses them. Argued rules call for a
place that touches nothing. Guarded state calls for one owner of each change. That is domain-driven
design: strategic in the borders, tactical in the claim and the rules.

The neighbour most often confused with it is ports and adapters. Both keep logic away from I/O, but
ports and adapters has one model inside. Ask whether a word changes meaning between groups. If none
does, one model is right and three are accidental complexity (SE1/D8).

It stops fitting if the insurer adopts an industry-standard claims model (the model is then theirs:
conform), or if the rules shrink to a table nobody disputes. If the auditor starts asking what a claim
looked like on a given day, the history force has grown and event sourcing is the rival.

## Template

- **SHAPE-A** ___ models, one per group that owns its words: ___. Force: ___ means ___ to one group and
  ___ to another. Refuses: one shared record or count of ___.
- **SHAPE-B** What crosses between models is a named, unchanging fact: ___. Force: a change by ___ must
  not silently move ___. Refuses: one model reading another's records.
- **SHAPE-C** The rules of ___ live in one place that touches nothing, and each result keeps what it was
  computed from. Force: ___ argue about them, and ___ needs them replayed. Refuses: a rule inside a
  screen or a query.
- **SHAPE-D** ___ alone guards every change to itself, so that ___ never happens. Force: requirement ___.
  Refuses: an update that goes around it, even for a fix.
- **SHAPE-E** ___'s model is theirs; its spelling stays at one edge. Force: ___ changes it without
  asking. Refuses: their names anywhere else. Omit if no foreign model exists.

## Five likely changes, and where each lands

1. Next year's rule set turns late notice from a block into a percentage reduction. Awkwardly. The
   rules and a new rule set version, as hoped, but lateness is guarded by the claim (REQ1/SHAPE-4) and
   is not an input to the rules. So REQ1/AD-2 gains an input and becomes REQ2/AD-2, a scope decision
   is reversed, and the stored decision, a one-way door, gains a field. The shape put "who may act"
   and "how much" on two sides of a line, and this change crosses it.
2. Agronomists add satellite estimates beside field sampling. Field assessment, then one rule set
   version that names the method (REQ1/AP-2). Not the claim, not payment.
3. Finance pays half on approval and the rest after harvest. Payment only.
4. The policy system's vendor renames its fields. The policy edge only. An edit anywhere else says the
   shape is not being held.
5. The regulator asks for a quarterly report of yield loss, indemnity, and paid loss by county. First a
   decision: regulator filings are a non-goal. If accepted, a new reader of the facts, and a new field
   on a fact if county is missing. This is the shape's price: no join across models.

## Tells

- A "domain" folder whose types are named after the vendor's columns.
- Every table has an aggregate and a repository, and none refuses anything.
- Three contexts that all import one shared `Claim` type.
- A crossing fact named "claim updated" that carries the whole record.
- Contexts drawn around teams or deploys, with no word that changes meaning between them.

## How this was checked

A blind reader, given the requirements without the glossary, mission, or shape, proposed a pure rule
place, records that are replaced rather than edited, an edge that translates the policy system and the
bank, a guarded claim, and two models (adjusting, finance): this shape, short one border. It missed the
agronomists' border because the changing word lived only in the glossary, so the pain now names the
shared "loss" column and REQ1/WD-1 and REQ1/AP-2 carry the force. It also showed that change 1 crosses
the shape, which is now said, and it found the gaps in "approved" and "rule set version" that the
glossary now closes.
