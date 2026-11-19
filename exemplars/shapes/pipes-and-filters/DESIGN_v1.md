# Design — v1: observation ingest for a volunteer bird survey

An invented exemplar. Nothing was built or measured. Every mechanism here should be replaceable without
renegotiating a requirement (SE1/R5).

## Components and the dependency rule

| Component | Layer | Contract, and how it fails | Holds state? |
| --------- | ----- | -------------------------- | ------------ |
| Common form | 0 | An observation as a plain value: the fields, each present or not yet filled, and its trail. | No |
| Stage, one per step | 1 | Takes observations and the run's references (taxonomy version, review decisions); gives the same observations back, each untouched or changed, flagged, merged, or rejected, with a trail entry (REQ1/SHAPE-5). Declares the fields it needs filled. Reads no clock and no store. Never drops a row. A fault stops the run and names the stage and the row. | No |
| Reader, one per source app | 1 | Turns a submission into observations in the common form. A file it cannot read is refused whole, naming the first fault. An unreadable row becomes a rejected observation. | No |
| Runner | 2 | Reads a method version and calls its stages in the order given. After each stage it checks that no observation appeared or vanished. It decides nothing about an observation. | No |
| Stores: submissions, method versions, taxonomy versions, review decisions, releases | 2 | Keep what they are given. A submission and a version are never edited. A failed write is reported and the run stops. | Yes |
| Publish and preview | 3 | Run the season; write a release, or show the difference between two runs. | No |

A component depends only on lower layers. A stage imports the common form and nothing else: no other stage,
no reader, no store (REQ1/SHAPE-1, REQ1/SHAPE-2). A check on imports enforces it (SE1/D10).

```
submissions ─> reader per app ─> [ stage ─> stage ─> ... ─> stage ] ─> release
                                   order from the method version
                                   references: taxonomy, review decisions
```

## State

| State | Owner | Copies | Max staleness | While wrong, the user sees |
| ----- | ----- | ------ | ------------- | -------------------------- |
| Submission, as received | This system (REQ1/SHAPE-4) | None | None; never edited | Nothing wrong: it is what was sent |
| Review decision | The reviewer who made it; kept here, added to, never overwritten | None | None | "Awaiting review" until one exists |
| Which versions are in use | Coordinator, after a preview (REQ1/MET-2) | None | None | The versions, on every release |
| Method version | Method committee | None; a version never changes | None | The version, on every release and trail |
| Taxonomy version | National records committee | Our kept copy of each version | Until the coordinator takes a new one | The version, on every release (REQ1/ING-4) |
| Release | Derived (SE1/D6); kept as a copy | Researchers' downloads | Stale once any input moves | The release's date and versions. A new run wins; a mismatch on the same inputs is a fault |

## Essential complexity

- Each app writes its own format: REQ1/ING-1.
- The steps change and move every season: REQ1/MET-2, REQ1/MET-3.
- Some orders make no sense, such as finding duplicates before species are matched: the pain, REQ1/ING-5.
- A release must be made again exactly: REQ1/MET-4.
- People ask what was done to a row: REQ1/MET-1, REQ1/ING-2.

## One submission, start to finish

1. A volunteer sends a file. The submission store keeps it, with the time it was received. One from the same
   app with the same content as an earlier one is not kept twice (REQ1/ING-3). The season's close is judged
   here, once, so a later run never refuses what this one took.
2. Publish reads the season's submissions, the method version, the taxonomy version, and the review
   decisions.
3. The runner checks the method version: every step names a stage, and every field a stage needs is filled
   by an earlier one. If not, it refuses and names the step (REQ1/SHAPE-3).
4. Each submission goes to its app's reader and comes out in the common form.
5. The runner calls each stage in order. A stage that rejects or merges an observation marks it; later
   stages pass a marked observation through untouched. The review stage reads the decisions and re-flags an
   observation whose reviewed values changed (REQ1/REV-1).
6. Publish writes the release: the unmarked, unflagged observations, with what the last release had and this
   one lacks listed as withdrawn (REQ1/MET-4).

A receipt is steps 2 to 5 with no release written; the volunteer's counts are read from that run
(REQ1/ING-2). Preview is steps 2 to 5 run twice, under the versions in use and the proposed ones, with the
two results compared by observation and the first differing trail entry named (REQ1/MET-3).

## One-way doors

- The release's download format. Researchers keep files and scripts that read it, so a field is added, never
  renamed or given a new meaning (SE1/D11). Review: not held; this is an exemplar.
- The identity of an observation (submission and row). Review decisions point at it. After a merge the
  decision still belongs to its row; if the merged values differ from those shown, REQ1/REV-1 flags it again.

## Decisions

- **A run is the whole season** — REQ1/SHAPE-4, REQ1/MET-4 — duplicates are then found inside the run, and no
  stage reads what was published before. Rejected: publishing only new submissions; a release would mix
  methods. *(inferred)*
- **Stages declare fields, not other stages** — REQ1/SHAPE-1 — a bad order is refused, and a stage still
  knows nobody. Rejected: each stage listing the stages it must follow; adding a step would edit its
  neighbours. *(inferred)*
- **A receipt is a whole-season run too** — REQ1/ING-2, REQ1/SHAPE-4 — duplicates and the unusual need the
  season, so a run of the new file alone would give counts the next release contradicts. This is the
  shape's price: a run must fit in 15 minutes *(invented, unmeasured)*, not the hour REQ1/MET-4 allows.
  Rejected: a second, row-at-a-time path for receipts; two places for every rule. *(inferred)*
- **Stages are functions called in one process** — REQ1/MET-4 — 150,000 observations *(invented)* fit in an
  hour on one machine. Rejected: a queue and a service per stage; it buys throughput nobody needs and loses
  the exact re-run (SE1/D8). *(inferred)*
- **A marked observation travels to the end** — REQ1/ING-1, REQ1/MET-1 — the counts add up and the trail is
  whole. Rejected: stages that remove rows; the runner could not tell a rejection from a loss. *(inferred)*
- **The method version is a list of step names with their numbers** — REQ1/SHAPE-3 — a reorder is data.
  Rejected: a method with branches or conditions; it would be a second place for rules. *(inferred)*
- **Clocks stay outside the run** — REQ1/MET-4 — the coordinator's lists of silent volunteers and waiting
  reviews are made beside publishing, from stored times. *(inferred)*
