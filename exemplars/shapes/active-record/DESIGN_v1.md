# Design — v1: a makerspace's membership and booking back office

An invented exemplar. Nothing was built or measured. How we intend to satisfy REQUIREMENTS_v1, and what we
rejected. Every mechanism here can be replaced without renegotiating a requirement (SE1/R5).

## Components and the dependency rule

| Component | Layer | Kind | Contract (one line) | Holds state? |
| --------- | ----- | ---- | ------------------- | ------------ |
| Generic screens: list, edit, export | 2 | one of each, for all kinds | Given a kind, shows its fields; hands what was typed to the kind; shows what comes back. | No |
| Import | 2 | one reader | Turns each row of a file into a record and saves it; reports each row's result. | No |
| Member, Tool, Induction, Booking, Payment | 1 | one per glossary kind | Lists its fields; finds records; saves or removes one record, or returns every field at fault with its reason. | No |
| Store | 0 | one relational database, one table per kind | Keeps rows; one save commits whole or not at all; refuses a duplicate email and an overlapping booking. | Yes |

A kind may read another kind and the store. Nothing above the kinds touches the store, and no kind knows a
screen (REQ1/SHAPE-1). A check reads the imports and fails on either. A table's columns are its kind's
fields, by the same names. There is no object between them.

```
screens ─┐
         ├─> kind ──(fields, rules, find, save)──> its table
import ──┘     └──(reads only)──> another kind
```

## State

| State | Owner (authoritative) | Copies | Max staleness | While wrong, the user sees |
| ----- | --------------------- | ------ | ------------- | -------------------------- |
| Members, tools, inductions, bookings, payments | Store | Nightly off-site copy | 24 hours | After a restore, a day's entries missing |
| A record open on a desk's screen | Store | The screen is a copy | Until saved; each record carries a change count | "This record changed", with the other desk's values (REQ1/REC-3) |
| Paid through, good standing | Nobody; worked out on each ask (SE1/D6, REQ1/SHAPE-3) | None | 0 | Not applicable |
| An exported file | The file | A copy of a list | From its export time, written in it | Old rows; the time says how old |
| Today's date | The store's machine | None | Whatever its clock is out by | The date used, on every screen |

## Seams, and how each fails

- **Screen or import to kind.** In: field values, who is saving, and, for an edit, the change count seen. Out: the saved
  record, or a list of field and reason, or "changed since you opened it". The screens and the import get
  the same answer, because neither holds a rule (REQ1/SHAPE-2, REQ1/REC-2). "Only the manager changes a
  payment" is a rule on Payment that reads who is saving (REQ1/PAY-1). How a person signs in is not yet
  answered in the requirements, and nothing here decides it.
- **Kind to store.** One save, one row, one commit (REQ1/SHAPE-3). The kind checks its rules, then saves.
  Two desks can both pass the overlap check before either saves, so the store refuses the second as well,
  and the kind reports that refusal as the same field and reason (REQ1/BKG-1). Store down or full: nothing
  is saved, and the desk reads "not saved, try again".
- **Kind to kind.** Booking reads Member, Payment, and Induction to decide BKG-2. It reads and never writes.
  The one write across kinds is removing a member, the exception in the shape (REQ1/MEM-3), done in one
  commit.
- **Import to file.** Unreadable file: nothing is changed. A row is matched to a member by email, so a
  second run adds nobody (REQ1/IMP-1).

## One unit of work: take a booking

A desk volunteer opens the booking list, chooses "new", and the edit screen draws Booking's fields: member,
tool, day, start, end. She types them and saves. Booking checks its own fields: same day, on the half hour,
at most 4 hours. It asks Member for good standing on that day, which is worked out from Payment. It asks
Induction for a record of this member and tool on or before that day. It looks for an overlapping booking
of the tool. With no fault, it saves one row. None of this is asked again later (REQ1/BKG-2); the booking
list works out the member's standing today each time it is shown. The screen shows the saved booking, or every field at fault.
Nothing ran but the screen, Booking, the kinds it read, and the store.

## Essential complexity

- Two desks save at once (REQ1/BKG-1, REQ1/REC-3).
- A record arrives from a desk or a file and must be refused alike (REQ1/REC-2, REQ1/IMP-1).
- Good standing depends on payments and on the day asked about (REQ1/MEM-2, REQ1/BKG-2).
- A removed member's name goes and their payments stay (REQ1/MEM-3).

## One-way doors

- The tables, once the 400 members are in them. Review: the manager reads each kind's field list against the
  glossary before the import.
- The export's column names, once the treasurer's own sheet reads them.

## Decisions

- **Rules on the kind, checked at save** — REQ1/SHAPE-2 — rejected: checks in the edit screen, which the
  import would skip. *(inferred)*
- **No separate domain objects with a translator to the store** — REQ1/SHAPE-1 — rejected because the two
  sides would have the same fields and the translator would carry nothing. Revisit if a kind's kept form
  and its meaning part.
- **No script per desk job** — REQ1/SHAPE-3 — rejected because every job is one save, and five scripts
  would each repeat a kind's rules.
- **Paid through is not a column** — REQ1/MEM-2 — a kept copy is what failed in October.
- **Name and contacts are fields of Member only; every other kind points at the member** — REQ1/MEM-3 —
  so erasing is one record corrected, and a payment keeps adding up with no name on it. Rejected: the
  member's name copied onto a booking for a faster list.
- **The store also refuses overlap and duplicate email** — REQ1/BKG-1, REQ1/MEM-1 — a check before a save
  cannot see the other desk. This is the same rule said twice; the kind's wording wins, and a mismatch is a
  fault.

## Deferred

- Not yet: a week-at-a-glance view per tool — the booking list searched by tool and day serves; build it if
  the desk asks twice.
