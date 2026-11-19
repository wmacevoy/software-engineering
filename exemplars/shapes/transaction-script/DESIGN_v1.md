# Design — v1: a food bank's back-office tool

An invented exemplar. Nothing was built or measured. How we intend to satisfy REQUIREMENTS_v1, and what we
rejected. Every mechanism here can be replaced without renegotiating a requirement (SE1/R5).

## Components and the dependency rule

| Component | Layer | Kind | Contract (one line) | Holds state? |
| --------- | ----- | ---- | ------------------- | ------------ |
| Twelve operations | 2 | script, one each | Takes what the operator typed; changes the records whole or not at all; says what happened. | No |
| First screen | 2 | list | Names the twelve operations and starts one. | No |
| Stock on hand | 1 | calculation | Given an item and the records as read, returns kilograms. May be negative. | No |
| Lists | 0 | files the maintainer edits | Items, donors, donor types, size bands, and the "are you sure?" limits. Read at start; refused whole if malformed. | Yes |
| Records | 0 | one database file on the desk machine | Keeps facts; one database transaction commits whole or not at all. | Yes |

An operation may use stock on hand and the records. It may not use another operation (REQ1/SHAPE-2). A check
reads the imports and fails on one script importing another. The records hold facts and no rules. The check
that a weight is sensible is in the script that takes the weight (REQ1/SHAPE-3). There is no layer between a
script and the records: a script asks the records for what it needs in the records' own query language.

```
first screen ──> operation ──> records
                 operation ──> stock on hand ──> records
                 operation ──x──> operation
```

## State

| State | Owner (authoritative) | Copies | Max staleness | While wrong, the user sees |
| ----- | --------------------- | ------ | ------------- | -------------------------- |
| Deliveries, write-offs, stock counts, distributions | Records | Nightly copy off the machine | 24 hours | After a restore, a day's entries missing until re-entered from slips |
| Households, parcels | Records | Nightly copies, the last 7 kept (REQ1/HH-1) | 24 hours | The same |
| A distribution's items and weights | Records | It is a copy of the parcel on that day, on purpose (REQ1/DST-1) | Never refreshed | Not applicable: the parcel may change, what was handed out may not |
| Lists and limits | The maintainer's files | Read at start | Until the tool is restarted | The old list; a new item cannot be picked yet |
| Stock on hand | Nobody; computed on each ask (SE1/D6) | None | 0 | Not applicable |
| Printed pick list | The print | It is itself a copy of the records | From its print time, shown on it | Thursday's weights on Friday; "short" marks may be out of date |
| Exported funder report | The file sent | It is a copy of a month | Until a late entry lands in that month | The operator is warned when recording into a finished month |

Stock on hand is never stored, so REQ1/STK-1 cannot be broken by a missed update.

## Seams, and how each fails

- **Operator to operation.** A form in, a result out. Fails as: refused, with the reason and the field.
  Nothing was written.
- **Operation to records.** One database transaction per operation; it is here to make an interrupted
  operation change nothing (REQ1/OP-2). Fails as: interrupted, full, or unreadable. The transaction is
  undone and the operator reads "nothing was recorded". On the next start the tool says whether the last
  operation finished.
- **Operation to stock on hand.** A pure calculation; it cannot fail. A negative answer is returned as it
  is, and the caller shows it marked, not clamped.
- **Print and export.** They read and never write the records. Fails as: printer off, or file cannot be
  written. The result stays on screen to try again. The export writes a whole file or none.

## One operation: record a delivery

The operator picks a donor and a date and types lines of item and weight. The script checks each line:
weight present, not negative, confirmed if over 2,000 kg. It opens a transaction. It looks for a delivery
with the same donor, date, and lines; if one exists it shows it and goes on only if the operator says this
is a second delivery (REQ1/DEL-2). It writes the
delivery and its lines, and commits. It shows the new stock on hand for each item (REQ1/DEL-1). If the date
is in a finished month it adds the warning. Nothing but this script, stock on hand, and the records ran.

## Essential complexity

- An interruption must not leave half a delivery (REQ1/OP-2).
- One number for stock on hand everywhere (REQ1/STK-1).
- A slip entered twice is one delivery (REQ1/DEL-2).
- The funder's categories are not our items (REQ1/RPT-1).
- A household's name must be erasable while the month's count stays a number (REQ1/HH-1; open question).

## One-way doors

- The layout of the records once they hold a year of deliveries. Review: the coordinator and a second
  volunteer, before the first real entry. Not yet done.

## Decisions

- **One script per operation, written out** — REQ1/SHAPE-1, REQ1/OP-3 — the maintainer reads one file to
  change one operation. Rejected: objects for Item, Household, and Delivery that carry behaviour; with no
  rule to keep they would be twelve scripts spread over six classes. *(inferred)*
- **No operation calls another** — REQ1/SHAPE-2 — correct a delivery repeats the weight check from record a
  delivery. Rejected: a shared "save delivery" step; a change to one walk-through would need the other run
  again. *(inferred)*
- **No layer between scripts and records** — REQ1/SHAPE-1 — a reader follows one request in one file.
  Rejected: a gateway per kind of record; it would hide the query and add a file to every change. The
  price is that a change to the records' layout touches every script that reads it. *(inferred)*
- **Stock on hand computed, not stored** — REQ1/STK-1, the shape's one exception. Rejected: a running total
  on each item; four operations would each have to remember to update it. *(inferred)*
- **Funder categories kept inside the export** — REQ1/SHAPE-4 — the export holds a table from item to funder
  category, with the month each row applies from. Rejected: a category on each item; the funder's yearly
  change would then reach the item records. *(inferred)*
- **Corrected in place, no history** — REQ1/DEL-3, REQ1/HH-1 — a correction overwrites, and a removal
  erases. Rejected: an append-only ledger with corrections as reversing entries; nobody asks what a record
  used to say, and an entry that cannot be changed fights erasing a name. If the third assumption comes
  back false, this is the decision that reopens, and the shape with it. *(inferred)*

## Deferred

- Not yet: what a past month counts after a household is removed — waits on the coordinator and the funder.
