# Active record: a makerspace's membership and booking back office

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

A community makerspace keeps its members, tools, inductions, bookings, and payments in a shared spreadsheet
and on paper sheets by each tool. Nothing checks what is typed, a "paid up" column drifted from the payments
beside it, and a laser cutter slot was promised twice. The desk's work is finding a record and making or
correcting one. The rules are about a record's own fields and a few records it points at, and nobody argues
them. See [REQUIREMENTS_v1.md](REQUIREMENTS_v1.md) and [DESIGN_v1.md](DESIGN_v1.md).

## Forces

| Ask of the problem (SE1/D14) | Here |
| ---------------------------- | ---- |
| Does anything change state, and who owns it? | Present. One owner, the makerspace; two desks editing the same records. Each change is one record made or corrected. |
| Is the model ours, or someone else's? | Ours, and it is the records themselves. What is kept and what the desk sees have the same fields. |
| Do many cases differ only in data? | Present, and the strongest. Five kinds each need list, search, edit, and export, differing only in their fields. |
| Are there rules people argue about? | Absent. The rules are plain and belong to one record: a slot is free or taken, an email is used or not. |
| Does a word change meaning somewhere? | Absent. One desk vocabulary, one glossary. |
| More than one surface, or more than one source? | Weak. Desk screens and one import file. Both make the same records under the same rules. |
| Is history a requirement, or will outsiders extend it? | Absent. A record shows who last changed it, not what it was. The treasurer reads an export; nobody builds on it. |

## Why this shape

Two forces are present. The records are the domain, so nothing needs translating between what is kept and
what is meant. And the work on them is the same five times over. The rules are present but small: each
refuses one record. So the plainest true statement is that each kind of record is one named thing that
knows its fields, its rules, and how to save itself, with one set of screens over all of them. A rule on
the record is checked whoever saves it, which is what the spreadsheet lacked.

The neighbour most often confused with it is a domain model kept apart from storage. Both have a class named
Member. Tell them apart by asking whether the kept form and the meaning ever differ, and whether a rule
spans records in a way people dispute. Here neither holds, so a separate model would be a second copy of the
same fields. The other neighbour is transaction script. It fits when the jobs differ in steps. Here every
job is one save, and the rules would repeat in each script.

It stops fitting when the work grows steps or the rules grow arguments: a waiting list that offers a
cancelled slot, membership tiers with different booking rights, credit carried between periods. Then one
save changes many records, the rule has no single record to live on, and the shape moves in a new version
(SE1/W14).

## Template

Held by: ____. Each item is *(judged)* by ____ at ____.

- **SHAPE-A** The system is ____'s records. Each kind in the glossary is one piece of code by that name,
  owning its fields, its rules, and its reading and saving. What is kept has the same fields as what ____
  sees. Force: the work is finding and editing records (REQ_/__), and no word means one thing shown and
  another kept. Refuses: a model kept apart from its stored form, with a translator between.
- **SHAPE-B** A rule belongs to the kind of record it refuses and is checked at every save, whoever saves.
  Force: records arrive by more than one way and must be refused alike (REQ_/__). Refuses: a check in a
  screen; an operation layer that holds the rules.
- **SHAPE-C** One save changes one record. A value that follows from other records is worked out when asked.
  Force: no job has steps (name where this was asked), and two answers to ____ is a fault (REQ_/__).
  Refuses: a kept total or status; a write because time passed.
- **SHAPE-D** The screens are the same for every kind and differ only in its fields. Force: the same
  actions are asked for ____ times over (REQ_/__). Refuses: a screen built by hand for one kind. Drop this
  item if there are fewer than three kinds.
- **Exceptions:** ____ changes two kinds at once, because ____ (REQ_/__).

If you cannot fill a force with a requirement or a fact, drop the item. If the exceptions pass two or three,
the force behind SHAPE-C has gone.

## Five likely changes, and where each lands

1. Members gain a membership type, full or concession. One field in the Member kind. The screens, the
   export, and the import follow from the field list. If the type is meant to change the grace period, it
   collides with a scope decision and goes to the committee first.
2. The makerspace starts keeping a maintenance log for each tool. One new kind, after a glossary decision.
   No screen is written and no existing kind changes.
3. The longest booking is set per tool, not 4 hours for all. A field on Tool, one rule in Booking that
   reads it, and 25 tools to fill in with 4 hours.
4. A member's name is split into given name and family name. The Member kind, the kept data, the import
   file's layout, and the treasurer's sheet that reads the export. A field is seen everywhere, so a renamed
   field is felt everywhere. This is the shape's price.
5. A member who falls out of good standing has their future bookings cancelled automatically. This does not
   land. Standing lapses because the date moved, so there is no save to hang the rule on. It collides with
   a non-goal and with REQ1/SHAPE-3, and it is a question for the manager. What fits today is REQ1/BKG-2:
   the list shows the lapse and a desk removes the booking.

## Tells

- A kind with fields and no rules, and a `Service` or `Manager` beside it that holds them. The record no
  longer refuses itself.
- A check in one screen that the import does not make.
- A kept column that repeats what other records say, such as `is_paid` or `booking_count`, with code to
  keep it in step.
- A save that quietly writes other records "after" or "before" itself. Count them against the exceptions
  list.
- A kind whose fields no longer match its glossary line, with a method that converts between the two. A
  second model has arrived unannounced.

## How this was checked

A blind reader was given the requirements without the glossary, mission, or shape, and asked for a shape.
It proposed forms over data: one described kind per table, active-record style, with rules checked at the
one place a record is saved and derived values worked out on reading. That agrees. Because of it,
REQ1/REC-1 now names the five kinds and covers making and removing, the reason for "the same for every
kind" moved into the pain, REQ1/BKG-2 says the check is not repeated, REQ1/REC-4 and REQ1/TOOL-1 were
added, and two questions it raised (a corrected payment's earlier value, and who is at the desk) are listed
as not yet answered.
