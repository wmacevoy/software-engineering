# Vertical slices: a small town's resident services site

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

A town of 18,000 wants residents to report a pothole, pay a parking ticket, reserve a picnic shelter, and
renew a dog licence online. Four departments each ask for one of these, each keeps its own records, and each
changes its mind on its own calendar. The current site puts every errand through one shared form, so a change for
parks broke public works. See [REQUIREMENTS_v1.md](REQUIREMENTS_v1.md) and [DESIGN_v1.md](DESIGN_v1.md).

## Forces

| Ask of the problem (SE1/D14) | Here |
| ---------------------------- | ---- |
| Does anything change state, and who owns it? | Present. Four owners, one per department, each with a record system. The site owns only what is in flight. |
| Is the model ours, or someone else's? | Theirs, four times over. Each service conforms to its department's records. |
| Do many cases differ only in data? | Only in the listing: name, department, phone number, state. The errands look alike and differ in rules: a hold, a late fee, a vaccination check. |
| Are there rules people argue about? | Present, but each argument stays inside one department. No rule crosses. |
| Does a word change meaning somewhere? | Present. "Location" against "mailing address"; "open" for a shelter against "open" for a ticket; a reference is a ticket to the court and one number to finance. |
| More than one surface, or more than one source? | One surface. Four sources, each used by one service. One source used by three: the card processor. |
| Is history a requirement, or will outsiders extend it? | Absent. |

## Why this shape

Every present force has the same boundary: the department. Owner, model, rules, and words all change
there, and requests arrive and leave there. So the unit is the service, cut from page to record system, and
the thing to protect is that one department's change lands in one place. The one source three services
share, the card processor, is the one shared part, written as an exception.

The neighbour most often confused with it is a modular monolith cut by domain. A module there holds a model
that many operations share, and modules call each other through contracts. A slice here shares no model
and calls no slice. Tell them apart by asking whether two units need the same thing to stay true. Here
none do. The slices are one deployable all the same: the shape says what may know what, not how many
things run. The other temptation is a form builder, which answers "cases differ only in data". That force
is present only for the listing, so the listing is a table and the errands are not.

It stops fitting when a rule crosses departments. If an unpaid ticket must block a licence renewal, or
residents get one account showing every matter, there is a shared model and something must own it. Then the
shape moves, in a new version (SE1/W14), most likely to modules with a shared resident.

## Template

Held by: ____. Each item is *(judged)* by ____ at ____.

- **SHAPE-A** The system is a set of ____, and each is whole by itself: a change ____ asks for is a diff in
  one and nowhere else. Force: ____ ask separately, and ____ come and go one at a time (REQ_/__).
  Refuses: a site-wide part that every change crosses.
- **SHAPE-B** No ____ knows another exists; none imports another or reads another's records. Force: each must
  fail alone and be withdrawn alone (REQ_/__). Refuses: one ____ checking another's state.
- **SHAPE-C** Each ____ keeps its owner's words; there is no shared ____. Force: the word ____ means ____
  here and ____ there. Refuses: one model of ____ for all.
- **SHAPE-D** ____ owns its records; a ____ keeps only what is in flight. Force: the owners already exist.
  Refuses: a second copy kept here.
- **SHAPE-E** Two ____ that look alike are still two; a shared thing is a listed exception and knows no
  ____. Force: the likeness is in appearance, not rule. Refuses: a helper extracted because two looked the
  same.
- **Exceptions:** ____, because ____ is truly one thing to ____ (REQ_/__).

If you cannot fill a force with a requirement or a fact, drop the item.

## Five likely changes, and where each lands

1. The town adds a fifth service, a block-party permit. A new slice and one row in the service list. No
   existing slice changes.
2. Parks sets a refund rule for cancelled reservations. The rule lands in the shelter slice. The first
   refund also changes payment's contract and finance's daily report, a shared edit paid once. No other
   slice changes.
3. The court replaces its record system. The ticket slice's seam to it, and nowhere else.
4. The town changes its card processor. Payment only. Payments unfinished at the switch are the risk. Each
   paying slice's walk-through is run again.
5. The council asks every service to confirm by text message. This lands badly. Four diffs, one in each
   slice, and every department retests, which is the pain the shape exists to avoid; or a new shared
   exception. It also keeps a phone number, so it is a question for the client before it is a task. If
   requests like this recur, the shape's price is due for another look.

## Tells

- A `shared` or `common` part that grows with every change. The exceptions list has three entries; count
  what is really shared.
- One slice imports another, or reads its records "just to check".
- A type named Resident, Address, or Case used by two slices.
- Every slice has the same inner layers because a template said so, and a one-rule change still touches
  each of them.
- A department's change needs another department to retest.
- A row in the service list gains a field that says how an errand works.

## How this was checked

A blind reader, given the requirements without the glossary, mission, or shape, proposed vertical slices in
one deployable around a small shared payment and service list: the same shape. Because of it, the service
list is now stated as the one place cases differ only in data, with its own refusal; the shared payment
failure is named; and three ambiguities were settled in the requirements: a paid ticket the court has not
recorded, how a resident learns a report was not sent, and what "available" means on the front page.
