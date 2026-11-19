# Design — v1: a regional transit agency's timetable

An invented exemplar. Nothing was built or measured. Every mechanism here should be replaceable without
renegotiating a requirement (SE1/R5).

## Components and the dependency rule

| Component | Side | Contract, and how it fails | Holds state? |
| --------- | ---- | -------------------------- | ------------ |
| Draft editor | Editing | Changes a draft by route and run. A failed save is reported; nothing is half saved. | Yes |
| Validator | Editing | `check(draft)` returns the faults (REQ1/PLN-2). An empty list means publishable. Pure. | No |
| Publisher | Editing | Turns a valid draft into publication N with an effective day. All or nothing. | No |
| Publication store | The seam | Keeps publications by number. Refuses a change to one. Unreachable: the editing side cannot publish; the answering side keeps what it has. | Yes |
| Builder | Answering | Reads one publication and builds its read copy: departures by stop, and a table of transfers between stops. Compares a sample of its answers with a plain search of the publication, written apart from the builder so it can say no (SE1/U3). Then marks it ready, or failed with the reason. | No |
| Answers | Answering | Answers a question from one ready read copy and names the publication. Unknown stop: refused. No ready copy: refuses, and never asks the editing side. | Yes |

Neither side imports the other. Both import the publication's format and nothing else shared. A check on
imports enforces it (REQ1/SHAPE-3, SE1/D10).

```
planner -> draft -> check -> publication N -> builder -> read copy N -> answers -> riders, apps
   editing side              (all that crosses)             answering side
```

## State

| State | Owner | Copies | Max staleness | While wrong, the user sees |
| ----- | ----- | ------ | ------------- | -------------------------- |
| Draft | Its planner, on the editing side | None | None | Nothing; riders never see a draft (REQ1/PLN-1) |
| Publication | Planning office (REQ1/SHAPE-2). Never changes. | One read copy per publication | None | Its number, on every answer |
| Read copy N | Derived from publication N (REQ1/SHAPE-4). The publication wins; a mismatch is a fault. Kept for every publication in effect on some day of the next 60. | One per answering machine | None against its own publication. Up to 10 minutes behind a newer one for today (REQ1/PUB-1). | Answers from the earlier publication, named (REQ1/PUB-2) |
| Which publication answers a service day | Not stored. Computed by one pure function from the list of ready publications and the asked time (REQ1/PUB-1, SE1/D6). | The list, one per answering machine, refreshed within 1 minute | 1 minute, plus clock error at 03:00 | The publication's number and day |

## Essential complexity

- Riders ask by stop and time; planners edit by route and run: REQ1/QRY-1, REQ1/QRY-2.
- Peak questions must not meet a planner's publish: REQ1/QRY-3, REQ1/QRY-4.
- A timetable changes whole, on a day: REQ1/PLN-1, REQ1/PUB-1, REQ1/PUB-2.
- A wrong timetable must be refused, or undone quickly: REQ1/PLN-2, REQ1/PLN-3, REQ1/PLN-4.

## One publication, start to finish

1. A planner edits a draft. Only the editing side is touched.
2. The planner asks to publish. The validator runs; any fault refuses the draft (REQ1/PLN-2).
3. The planner sees the count of changed departures and confirms (REQ1/PLN-3).
4. The publisher writes publication N, whole.
5. The builder reads N, builds read copy N beside those in use, and checks a sample of its answers.
6. On a match it marks N ready and the planner is told. On a mismatch, or after 10 minutes, N is marked
   failed and nothing changes for riders (REQ1/PUB-1).
7. Each question about a time on or after N's effective day is answered from read copy N alone, until a
   later publication takes over.

A question never leaves the answering side: find which publication answers the asked time, look up the
stop in its read copy, return the departures with the publication's number. Publishing an earlier
publication again (REQ1/PLN-4) is steps 2 to 7 with old content and a new number.

## One-way doors

- The form of an answer, once an app depends on it. Fields are added, never renamed or given a new meaning
  (SE1/D11). Review: not held; this is an exemplar.
- The publication's format must stay readable for 2 years (REQ1/PLN-4). The builder reads old versions, so
  a change to what a planner can say, such as a holiday, costs both sides and this format.

## Decisions

- **Rebuild the whole read copy for each publication** — REQ1/SHAPE-4, REQ1/PUB-2 — 20 publications a year,
  and a whole copy cannot be a mixture. Rejected: applying each edit to the read copy as it happens; drafts
  would leak, and a missed edit leaves the copy wrong with nothing to compare it to. *(inferred)*
- **No log of edits** — REQ1/PLN-4 — the only history asked for is publications. Rejected: event sourcing;
  its force, every change kept as a fact, is absent (SE1/D8). *(inferred)*
- **Two models, not one model with copies** — REQ1/SHAPE-1 — a copy of the planners' model still answers
  "next departures at this stop" by searching every run. Rejected: one model with read replicas. *(inferred)*
- **The answering side never falls back to the editing side** — REQ1/SHAPE-3, REQ1/QRY-4 — a fallback is a
  second path used only on the worst day. Rejected: "ask the timetable directly if the copy is missing".
  *(inferred)*
- **The read copy is built after publishing, not inside it** — REQ1/QRY-4 — otherwise a planner cannot
  publish while the answering side is down. The price is the 10 minutes in REQ1/PUB-1. *(inferred)*

## Deferred

- Not yet: a whole-publication download for apps — waits on the data officer's answer (Not yet answered).
