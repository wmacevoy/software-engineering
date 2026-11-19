# Transaction script: a food bank's back-office tool

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

A food bank with one desk and one paid coordinator runs its paperwork on a spreadsheet that broke. It needs
twelve operations: record a delivery, print Friday's pick list, export the monthly report for the funder,
and nine like them. Each is short. They share facts, such as what was delivered, and almost no rules. The
person who will maintain it is a volunteer with three hours a month. See
[REQUIREMENTS_v1.md](REQUIREMENTS_v1.md) and [DESIGN_v1.md](DESIGN_v1.md).

## Forces

| Ask of the problem (SE1/D14) | Here |
| ---------------------------- | ---- |
| Does anything change state, and who owns it? | Present, and plain. One owner, the food bank; one set of records; one operator at a time. Facts are added, sometimes corrected, and nothing has a lifecycle. |
| Is the model ours, or someone else's? | Ours, except the funder's categories and layout, which one operation uses. |
| Do many cases differ only in data? | Absent where it counts. The operations differ in steps. Items, size bands, and parcels differ in data, and they are already rows. |
| Are there rules people argue about? | Absent, as assumed: the rules are sums, eligibility is a non-goal, and two assumptions ask the coordinator whether that is true. |
| Does a word change meaning somewhere? | Once, at the funder: our item is their category. One operation crosses it (SHAPE-4). |
| More than one surface, or more than one source? | Absent. One desk, one printer, no feeds. A print is a copy that carries its time. |
| Is history a requirement, or will outsiders extend it? | Absent, as assumed. A correction replaces, a report is worked out afresh, a name must be erasable, and nobody builds on the tool. |

## Why this shape

One force is present, and it is the weakest kind: state that one owner changes by adding facts. Every force
that would pay for structure is absent, though three of the absences are assumptions not yet read back, so
the shape is marked provisional. No argued rules, so nowhere to put them. One second meaning, the
funder's, so one border, kept inside one operation. No second surface, so no contract. What is left is a list of things an operator does, and the
plainest true statement is that the tool is that list. Each operation is written out whole, where a
stranger with one evening can find it.

The neighbour most often confused with it is a domain model: an Item that knows its stock, a Household that
knows what it may receive. Tell them apart by asking whether a rule must hold whichever operation runs. Here
only one does, stock on hand, and it is a sum, written as the exception. Vertical slices look alike on the
page, but they exist because the units have different owners and different words. Here there is one of each.

The nearest rival by the forces is an append-only ledger of stock movements, with corrections as reversing
entries. One answer would tip it: the grants officer saying a finished month must stay reproducible as it
was sent. The requirements say the opposite on purpose (REQ1/DEL-3, REQ1/RPT-1) and ask (Assumptions).

It stops fitting when rules arrive that several operations must respect. Best-before dates would do it: the
pick list must pull oldest first, write-offs must name a batch, and a stock count must reconcile batches.
That is a rule living in four scripts. Then the shape moves, in a new version (SE1/W14), to a model that
owns the rule.

## Template

Held by: ____. Each item is *(judged)* by ____ at ____.

- **SHAPE-A** The system is a list of ____, and each is written out whole, from ____ to the records and
  back. A change ____ asks for is a diff in one. Force: ____ asks for one at a time, and ____ must change
  one in ____ (REQ_/__). Refuses: a general mechanism that every ____ passes through.
- **SHAPE-B** The ____ meet only in the records; none calls another, and the records carry no rules. Force:
  they share facts, not rules; no rule must hold across them (name where this was asked). Refuses: an
  object that knows its own rules; one ____ built from another.
- **SHAPE-C** A rule is written in the ____ that needs it, in the glossary's words. Force: the rules are few
  and each belongs to one ____ (REQ_/__). Refuses: a helper extracted because two looked alike.
- **SHAPE-D** ____'s words appear in ____ and nowhere else. Force: that model is theirs and changes on their
  calendar (REQ_/__). Refuses: their categories on our records. Drop this item if no outside model exists.
- **Exceptions:** ____ is worked out in one shared place, because two answers to ____ is a fault (REQ_/__).

If you cannot fill a force with a requirement or a fact, drop the item. If the exceptions grow past two or
three, the force behind SHAPE-B has gone.

## Five likely changes, and where each lands

1. The funder changes its food categories for next year. The export script, and nowhere else.
2. The coordinator asks for a thirteenth operation, a year-end list of donors to thank. One new script and
   one line on the first screen. No existing script changes. It is still a new requirements version:
   REQ1/OP-1 says twelve, and the list sits close to the non-goal on donor fundraising records.
3. A delivery gains a field, the donor's reference number. The records, record a delivery, and correct a
   delivery: two scripts for one field, because neither may call the other. The other ten do not read it.
   The requirements must also say whether the number joins REQ1/DEL-2's test for a repeat.
4. Weights are recorded to 100 grams, not whole kilograms. Every script that reads or prints a weight: about
   eight small diffs. This is the shape's price.
5. Items get best-before dates, and the pick list must pull oldest first. This does not land. It collides
   with a non-goal and with REQ1/SHAPE-2, and it is a question for the coordinator. A ledger of dated lots
   would have taken it better.

## Tells

- A script named "handler" or "service" that only passes its arguments to another script. The operation is
  no longer written out in one place.
- A `common` or `utils` part that grows with each change. The exceptions list has one entry; count what is
  really shared.
- The same rule fixed in three scripts in one month. That rule holds across operations, and the shape has
  no home for it.
- One operation imports another "to reuse the checks".
- Classes named for glossary nouns with no behaviour beyond holding fields, added because a model was
  expected.

## How this was checked

A blind reader was given the requirements without the glossary, mission, or shape, and asked for a shape. It
proposed a transaction script, one unit per operation over one local store, with stock derived and the
funder's words kept at the export: the same shape. Its second choice was an append-only ledger, and it found
the requirements silent on whether a correction replaces or appends. So the requirements now say it
(REQ1/DEL-3, REQ1/DST-1, REQ1/RPT-1, a new assumption), name the rival here and in the design, and mark
the shape provisional; REQ1/OP-1, OP-3, DEL-2, PCK-1, and HH-1 were tightened where it found them vague.
