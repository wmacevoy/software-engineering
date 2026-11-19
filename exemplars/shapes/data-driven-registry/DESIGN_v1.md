# Design — v1: readings from a field research station

An invented exemplar. Nothing was built or measured. How we intend to satisfy REQUIREMENTS_v1, and what we
rejected. Every mechanism here can be replaced without renegotiating a requirement (SE1/R5).

## Components and the dependency rule

| Component | Layer | Kind | Contract (one line) | Holds state? |
| --------- | ----- | ---- | ------------------- | ------------ |
| Unit list | 0 | pure | Converts a number between two known units by scale and offset; an unknown pair is an error. | No |
| Definition checker | 1 | pure | Takes a proposed definition; returns it accepted, or every fault with its field (REQ1/TYP-2). | No |
| Reading checker | 1 | pure | Takes one reading and one definition version, nothing else; returns values with flags, or refused with a reason. | No |
| Registry | 2 | store | Returns the definition for (type, version) or (type, time taken), or "unknown type". Never edits a version (REQ1/SHAPE-5). | Yes |
| Reading store | 2 | store | Keeps readings as received, each published (with its version), held, or refused; one published per (instrument, time). | Yes |
| Receiver | 3 | edge | Accepts a reading from an instrument, runs the flow below, answers accepted or refused. | No |
| Publisher | 3 | edge | Answers readers: readings by instrument and time range; a definition by type and version. | No |

A component may depend only on strictly lower layers. No component names an instrument type or a field
(REQ1/SHAPE-2); a check searches the code for the glossary's type and field names and fails on a match.

## State

| State | Owner (authoritative) | Copies | Max staleness | While wrong, the user sees |
| ----- | --------------------- | ------ | ------------- | -------------------------- |
| Type definitions, by version | Data manager, in the registry (REQ1/SHAPE-3) | One loaded copy in the receiver and publisher | 60 seconds *(invented)* | A new type's readings held a little longer, then published on the next load. |
| Unit list | Developers, in the code | None | Changes only by release | A definition using a missing unit is refused (REQ1/TYP-2). |
| Readings as received | Reading store | None | — | — |
| Published values and flags | Nobody: computed on each fetch from the reading and its named version (SE1/D6) | None | Cannot go stale | — |
| Held readings | Reading store, 7 days, then refused | None | — | — |
| Refused readings | Reading store, 90 days | None | — | — |
| Age of last reading | Nobody: computed from the reading store and the clock | None | Cannot go stale | — |

The data manager's spreadsheet and the web page's limits are retired. A limit written anywhere but a
definition is a fault (REQ1/SHAPE-4).

## Essential complexity

- Types differ only in fields, units, and limits, and arrive without a developer (REQ1/TYP-1).
- A definition can be wrong, and must fail before any reading meets it (REQ1/TYP-2).
- Definitions change while published readings must not (REQ1/TYP-3, REQ1/PUB-3).
- Readings arrive late, twice, and malformed (REQ1/ING-1, REQ1/ING-3).
- Out-of-limit values are evidence, not errors (REQ1/ING-2).

## Seams, and how each fails

- **Instrument to receiver.** Fails by silence (REQ1/PUB-4), by repeat (same key, one reading), or by a
  refusal with a reason. A refusal never stops other instruments.
- **Data manager to registry.** A proposed definition is checked whole. It fails by returning every fault;
  nothing is half-added. Before accepting, the data manager sees held readings run through the reading
  checker under it (REQ1/TYP-4). An accepted change to a type with readings becomes a new version.
- **Registry lookup.** Fails by "unknown type". The caller holds the reading; it does not guess a
  definition. A known type always has a version for any time: the first covers everything before it.
- **Publisher to reader.** Fails by an error naming the unknown instrument, type, or version. An empty range
  is an empty answer, with the age of the last reading.

## One reading, start to finish

```
instrument -> receiver -> registry: definition for (type, time taken)
                       -> reading checker(reading, definition) -> values + flags | refused
                       -> reading store: keep as received, with version | held | refused, with reason
reader     -> publisher -> reading store + registry -> convert with unit list -> answer
```

The receiver holds no rule. The same checker and the same unit list serve every type (REQ1/SHAPE-1).

## One-way doors

- **The definition's form.** Once the data manager has written thirty, changing it means rewriting them. To
  be reviewed by the data manager, writing three real definitions by hand, before the season.
- **The published reading's form.** Readers' scripts depend on it (SE1/D11). To be reviewed by one partner
  agency.

## Decisions

- **Definitions as data in one registry** — REQ1/TYP-1, REQ1/SHAPE-1 — a type is added with no release —
  rejected: a program per type, today's practice and the pain; a plug-in per type, which still needs a
  developer for each — *(invented)*
- **A definition states and does not compute** — REQ1/SHAPE-3 — rejected: formulas in definitions, which
  make the registry a second, untested program written by its least-supported author — *(invented)*
- **Store as received, convert on fetch** — REQ1/TYP-3, REQ1/PUB-1 — a stored converted value is a copy that
  can disagree with its definition — rejected: converting once at arrival — *(invented)*
- **Check against the version in force when the reading was taken** — REQ1/TYP-3 — a late reading is judged
  as its neighbours were, even when delivered after a correction — rejected: the newest version — *(invented)*
- **No definitions at all, accept any fields** — rejected: nothing would catch the soil probe's tenths
  (REQ1/ING-2, REQ1/PUB-3) — *(invented)*

## Deferred

- Not yet: limits per instrument — no requirement; triggered by a scope decision changing.
- Not yet: a second copy of the registry off site — triggered by a recovery number the client sets.
