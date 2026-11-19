# Design — v1: a citation manager that outsiders extend

An invented exemplar. Nothing was built or measured. How we intend to satisfy REQUIREMENTS_v1, and what we
rejected. Every mechanism here is replaceable without renegotiating a requirement (SE1/R5).

## Components and the dependency rule

| Component | Layer | Kind | Contract (one line) | Holds state? |
| --------- | ----- | ---- | ------------------- | ------------ |
| Extension contract | 0 | Published document and its types | Per kind: what goes in, what comes out, how it may fail. | No |
| Library | 1 | Manager | Stores whole changes to references or none; answers searches. | Yes |
| Runner | 1 | Manager | Runs one extension call apart from the manager, with a time limit and only what was passed in. | No |
| Registry | 1 | Manager | Knows which extensions are installed, their kind, version, approvals, and whether disabled. | Yes |
| Tasks | 2 | Manager | Import, format, sync: each asks the runner, checks the answer, and alone asks the library to store. | No |
| Extensions | outside | Contributors' code | Depend on the contract and nothing else. | No |
| Conformance kit | outside | Published checks | Drives an extension through the contract, including the bad cases. | No |

The manager depends on the contract, never on an extension. An extension depends on the contract, never on
the manager or another extension (REQ1/SHAPE-2, REQ1/SHAPE-3, REQ1/SHAPE-5). A check on imports enforces
both directions.

```
importer ─┐                      ┌─ library (only writer: tasks)
style ────┼─ contract ─ runner ─ tasks
sync ─────┘                      └─ registry
```

## State

| State | Owner (authoritative) | Copies | Max staleness | While wrong, the user sees |
| ----- | --------------------- | ------ | ------------- | -------------------------- |
| Library | Library component, on the researcher's disk | Backup file; sealed copies at a storage place | Backup: 1 day. Sealed copy: 60 s when online *(invented)* | The age of the last sync and of the last backup. |
| Installed extensions and approvals | Registry | None | — | A disabled extension, named, with the reason. |
| Candidate references in a preview | The import task, until confirmed | None | Discarded on cancel or failure | The preview, beside the source text. |
| Formatted bibliography | Nobody: computed from references and a style each time (SE1/D6) | Text the researcher pasted elsewhere | Unbounded once pasted | Old text in their paper; the manager does not track it. |
| An extension's own state | None. An extension keeps nothing between calls (REQ1/SHAPE-4). | — | — | — |

## Seams and how each fails

- **Importer:** text in; candidate references and per-entry reasons out. Fails by error, by time limit, or by
  an answer the contract does not allow. In each case the task ends, nothing is stored, and the extension is
  named (REQ1/EXT-3). The third case also disables it.
- **Style:** references and their order in; formatted text out. No file, no network. Fails the same way; the
  researcher keeps their references and picks another style.
- **Sync target:** put, get, and list sealed copies by name. Fails by being unreachable, slow, or by saying
  "stored" falsely. The sync task reads back what it put before it reports synced (REQ1/SYN-1). Finding
  that both machines changed one reference happens in the manager, after opening both copies; it keeps both
  and the researcher chooses. The target never sees a reference (REQ1/SHAPE-1).
- **Install:** a package declaring kind, contract version, and what it needs to reach. Unknown kind or
  version is refused, never guessed (REQ1/EXT-4).

## One import, start to finish

1. The researcher drops a file and picks an importer.
2. The import task asks the registry: installed, not disabled, version still supported.
3. The runner starts the importer apart from the manager, hands it the text and nothing else, and starts a 30 s clock.
4. The answer comes back. The task checks every candidate against the contract's fields. One bad candidate refuses the whole answer.
5. The task marks candidates that match held references as duplicates and shows the preview beside the source text.
6. The researcher confirms. The task asks the library to store the chosen candidates as one change.
7. On any failure in steps 3 to 4, the library was never touched; the researcher is told which extension and what was not done.

## One-way doors

- **Extension contract v1.** Once one outside extension is released, each sentence is a promise for 5 years
  (REQ1/EXT-4, SE1/D11). Review: one contributor who has not seen the manager writes an importer from the
  document alone before it is published.
- **The set of fields.** Adding a field is a new minor contract version; removing or redefining one is never
  done within a major version. The library, the backup file, and the sealed copy all change with it.
- **The backup file.** A researcher restores from one written years ago, so the manager reads every form of
  it that it ever wrote (Recovery).

## Decisions

- **Each extension call runs apart from the manager** — REQ1/EXT-3, REQ1/EXT-5, REQ1/SHAPE-4 — a fault or a
  hang cannot reach the library's writer. Rejected: loading extensions into the manager itself. Faster, but
  one bad importer takes the library down with it, which is last year's failure. *(inferred)*
- **Extensions return values; tasks store** — REQ1/SHAPE-1 — Rejected: giving extensions a handle to add
  references. A half-finished import would be in the library.
- **No events for extensions to listen to** — REQ1/SHAPE-5 — Rejected: hooks such as "after a reference is
  added". Two listeners make an order, and the order becomes something nobody tested.
- **Formats and styles are not rows in a table the manager reads** — REQ1/SHAPE-2 — Rejected for v1: importers
  differ in behavior, not settings, and their authors are outside. Open for styles; see Not yet answered.

## Deferred

- Not yet: look-up by identifier. It fits none of the three kinds: an importer is handed text and reaches
  nothing. A fourth kind, or an importer allowed a declared address, is the client's decision in a new
  requirements version — wait for v1's approvals to be seen working.
