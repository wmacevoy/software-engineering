# Design — v1: a credit union's member share ledger

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

How we intend to satisfy the requirements, and what we rejected. Every mechanism here could be replaced
without renegotiating a requirement (SE1/R5).

## Components and the dependency rule

| Component | Layer | Kind | Contract, and how it fails | Holds state? |
| --------- | ----- | ---- | -------------------------- | ------------ |
| Entry kinds | 0 | data | The written form of each kind, by version, and a reader for every version ever recorded (REQ1/SHAPE-5). An unknown kind or version is refused, never skipped. | No |
| Entry log | 0 | store | `append(entries, expected sequence per account)`: all recorded or none. Fails with *conflict* (someone recorded first), *duplicate* (slip number seen; returns the first entry), or *unavailable*. `read(account, recorded up to)`. Offers no update and no delete (REQ1/SHAPE-1). | Yes: the only authority |
| Rules | 1 | pure | `decide(entries so far, request, rate and fee tables, business day)` returns entries to record, or a refusal with its reason. Touches nothing (SE1/D7, REQ1/SHAPE-4). | No |
| Balance | 1 | pure | `balance(entries, for date, as known on)` returns the sum and the entries that make it (REQ1/SHAPE-2). | No |
| Recorder | 2 | shell | The one way in for every source (REQ1/SHAPE-4). One request: read, decide, append. Retries once on *conflict*; on *unavailable* tells the teller nothing was recorded. | No |
| Kept balances | 2 | copy | Current balance per account, with the sequence number of the last entry in it. Rebuilt from the log by one command. | Yes: discardable |
| Desk, file intake, statements, export, morning check | 3 | surfaces | Each calls the Recorder or Balance. None reads the log's storage directly. | No |

A component may depend only on lower layers; a check on imports enforces it.

## State

| State | Owner (authoritative) | Copies | Max staleness | While wrong, the user sees |
| ----- | --------------------- | ------ | ------------- | -------------------------- |
| Entries | Entry log | Backup; an examiner's export | Backup: 15 min *(invented)*, the loss the envelope allows. Export: its stated range. | Nothing wrong: a copy only lacks the newest entries, and says where it ends. |
| Kept balance | None. It is derived (SE1/D6). | One per account | None when written with the entry. After a rebuild starts, behind by its sequence number. | The balance with "as of entry N". The morning check reports any mismatch as a fault. |
| Slip numbers seen | Entry log, as a field of each entry | None | — | — |
| Rate and fee tables | The board, through the accountant | The rate or fee used, inside each entry | Never: an entry's copy is what was decided that day. | The rate on the entry, even after the table changes (REQ1/DIV-1). |
| Statements | Not stored, and no issue day is kept. Worked out as known on the quarter's last business day. | The member's paper | Never (REQ1/HIS-3) | — |
| General ledger total | The accounting system | One, with its date | One business day; older shows as stale. | "Not checked", and since when. |
| Names, addresses, and who owns an account | The member record, outside this system | None here | — | An account number only. |

## One unit of work

A teller keys a $40.00 withdrawal from slip 7731.

1. The desk sends the request and the slip number to the Recorder.
2. The Recorder reads the account's entries, or the kept balance when its sequence matches the log's.
3. Rules decide: $52.10 less $40.00 leaves more than par, so one withdrawal entry. Otherwise a refusal, and
   nothing is recorded (REQ1/LED-5).
4. The log appends the entry, expecting sequence 311. On *conflict* the Recorder goes back to step 2, once.
   On *duplicate* it returns the first entry (REQ1/LED-4).
5. The kept balance is written in the same step as the entry.
6. The desk shows the entry and the new balance (REQ1/LED-1).

A past balance (REQ1/HIS-1, REQ1/HIS-3) skips the Recorder: the surface reads entries recorded up to the
"as known on" day and calls Balance.

```
entry: account, sequence, kind, kind version, amount in cents, effective date,
       recorded time, slip number, recorded by, reason, reverses (a reversal only)
```

## Essential complexity

- Two times on every entry, because paper slips are keyed late and statements must not move (REQ1/HIS-3).
- A sequence per account, because two tellers can serve joint owners at once (REQ1/LED-5).
- Slip number as identity, because a teller retries after a timeout (REQ1/LED-4).
- A transfer is two entries appended together, and so is its reversal (REQ1/LED-5, REQ1/LED-3).
- A reader per kind version, because old entries are never rewritten (REQ1/LED-2, REQ1/SHAPE-5).

## One-way doors

- **The entry format, and what "effective date" means.** Once entries exist, both are promises (SE1/D11).
  Not reviewed: nothing here was built. In a real project the accountant reviews both before the first
  entry is recorded.

## Decisions

- **Entries are the authority; balances are derived** — REQ1/SHAPE-1, REQ1/SHAPE-2 — rejected: a balance
  column with an audit table beside it. A list of field changes cannot answer "as known on", and when the
  two disagree nothing says which is wrong. *(inferred)*
- **The kept balance is written with the entry** — REQ1/LED-1 — rejected: a separate reading side that
  catches up later. One branch and 900 entries a day do not need it, and "the screen is behind" would be a
  new thing to explain to tellers. *(inferred)*
- **Old kind versions are read, not migrated** — REQ1/SHAPE-5 — rejected: rewriting old entries to the new
  form, which breaks REQ1/LED-2. *(inferred)*
- **A dividend or fee entry carries its rate and amount** — REQ1/SHAPE-4 — rejected: working them out from
  the tables on reading. A corrected table would move old statements. *(inferred)*
- **A statement is a reading, not a record** — REQ1/SHAPE-2 — rejected: storing printed figures, a second
  copy needing its own authority sentence. The glossary fixes the "as known on" day instead. *(inferred)*
- **No broker, no subscribers** — REQ1/SHAPE "Says no to" — the general ledger needs one total a day.
  *(inferred)*

## Deferred

- Not yet: saved balances per quarter to shorten the sum — an account has about 40 entries a year
  *(invented)*. Trigger: REQ1/HIS-1 misses 3 s on production-sized data.
