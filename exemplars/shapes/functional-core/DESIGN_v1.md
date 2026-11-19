# Design — v1: aid eligibility calculator for a college

An invented exemplar. Nothing was built or measured. Every mechanism here should be replaceable without
renegotiating a requirement (SE1/R5).

## Components and the dependency rule

| Component | Layer | Contract, and how it fails | Holds state? |
| --------- | ----- | -------------------------- | ------------ |
| Calculation | 0 | `determine(record, rule set)` returns a determination: one line per program, each with its reasons. It never fails on a record: a missing or impossible value gives "cannot determine" on the lines that need it. | No |
| Rule set check | 0 | `check(rule set)` returns the faults: a missing value, bands that overlap or leave a gap. An empty list means usable. | No |
| Shell: one student, every student, publish | 1 | Reads, calls layer 0, shows or records the result. Reports which read or write failed; never substitutes a value. | No |
| Record reader | 1 | Reads one student record from the registrar, with the time read, and returns it in glossary words; the registrar's field names stop here. Fails as unreachable (5 seconds *(invented)*) or no such student. | No |
| Rule set store | 1 | Keeps published rule sets by aid year and version. Refuses an edit to a published one. | Yes |
| Determination store | 1 | Puts each determination on record with the record values and rule set version it read. Never updates one. A failed write is reported, and the answer is shown marked "not on record". | Yes |

Layer 0 imports nothing from layer 1 and nothing that reads the world. A check on imports enforces it
(REQ1/SHAPE-1, SE1/D10).

```
registrar ──> record ──┐
rule set store ────────┼─> determine(record, rule set) ─> determination ─> screen, determination store
officer's what-if ─────┘
```

## State

| State | Owner | Copies | Max staleness | While wrong, the user sees |
| ----- | ----- | ------ | ------------- | -------------------------- |
| Student record | Registrar (REQ1/SHAPE-5) | The values kept with each determination | As of the time read; never refreshed | "Record read at", on the determination (REQ1/DET-4) |
| Rule set | Aid office (REQ1/SHAPE-4) | None; a published version never changes | None | The version, on the determination |
| Determination on record | This system (REQ1/SHAPE-5) | None. It is a dated record, not a copy of the current answer (SE1/D6) | None: it claims only its date | Its date and "record read at". The current answer is calculated; a different answer from the same values and version is a fault |

## Essential complexity

- The rules, per program, each with its why: REQ1/DET-1, REQ1/DET-2.
- An appeal asks about an old answer: REQ1/DET-3, REQ1/DET-4.
- Records have holes: REQ1/DET-5.
- The numbers change every year, and a typo costs letters taken back: REQ1/RUL-1, REQ1/RUL-2.

## One determination, start to finish

1. An officer asks for a student and an aid year.
2. The shell reads the record from the registrar and the year's rule set from the store. Either missing: it
   refuses and says which.
3. A what-if replaces the values the officer altered, in the shell, before the call (REQ1/DET-6).
4. The shell calls `determine` once. Every comparison is made there, and each one adds a reason to its line
   (REQ1/SHAPE-2, REQ1/SHAPE-3).
5. The shell shows the determination. It does not filter, round, or reorder by any rule about aid.
6. Unless it is a what-if, the shell puts the determination on record with the record values and the rule
   set version.

Publishing runs `check`, then `determine` on each worked case under the old and new rule sets, and shows the
lines that differ (REQ1/RUL-1). The run of every student is steps 2 to 6 in a loop, listing each student
whose lines differ from their last determination on record, and each whose record could not be read
(REQ1/RUN-1). An appeal reads the recorded values and version and calls the same `determine` (REQ1/DET-3).

## One-way doors

- The recorded form of a determination's inputs, and the form of a rule set. Both are read 18 months later,
  so a field is added, never renamed or given a new meaning (SE1/D11). Review: not held; this is an
  exemplar.
- A published rule set is never edited (SE1/R10). A correction is a new version, in force from
  publishing, and every student is run again.

## Decisions

- **The calculation takes the whole record as a value** — REQ1/SHAPE-1, REQ1/DET-3 — an old answer is then one
  call on kept values. Rejected: passing a student ID and letting the calculation fetch; every test and
  appeal would need the registrar. *(inferred)*
- **No interfaces around the readers and stores** — REQ1/SHAPE-2 — each has one source, so the force that
  calls for ports is absent (SE1/D8). Rejected: ports and adapters. *(inferred)*
- **Rule sets hold numbers and lists, not logic** — REQ1/SHAPE-4 — a new kind of rule is a code change the
  committee has argued first. Rejected: a rules engine, whose rule language would be a second place for rules
  that no reviewer reads. *(inferred)*
- **Reasons are structured values; the shell words them** — REQ1/SHAPE-3 — wording is not a decision about
  aid. Rejected: an explainer that reads a finished determination and reconstructs why. *(inferred)*
- **A determination on record holds the values it read** — REQ1/SHAPE-5, REQ1/DET-3 — the registrar's record
  will have moved on by the appeal. It puts income data in this system's store, so it waits on the
  retention answer. Rejected: asking the registrar again; serving the recorded answer for speed. *(inferred)*
