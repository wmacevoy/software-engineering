# Actors: a timed online auction for a charity

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

A charity sells 400 donated lots in one evening, online. Every lot is open at once. Each has its own leading
bid and its own closing time, and a bid in the last two minutes moves that lot's closing time later. In the
last seconds many bidders change one lot at the same moment, and the lot must also close itself, on time,
with nobody asking. A bid and the close race, and bidders dispute the result. No rule looks at two lots.
Last year one popular lot slowed and then stopped all the others, one job closing lots in turn closed some
late, and one lot was sold twice.

## Forces

SE1/D14's seven questions, asked of this problem.

| Ask of the problem | Here | Present? |
| ------------------ | ---- | -------- |
| Does anything change state, and who owns it? | Yes, fast and at once. Each lot's leading bid, closing time, and open-or-closed change under many hands, and the lot changes itself when its time comes. Each lot is a natural owner. | Strong, and that is the point |
| Is the model ours, or someone else's? | Ours. The listing comes from the organizer and is read once. | Absent |
| Do many cases differ only in data? | Every lot runs the same rules on its own listing. | Present |
| Are there rules people argue about? | The disputes are about order, not the rules. The rules are few: the increment, the closing window. One pure function in the design is enough. | Weak |
| Does a word change meaning somewhere? | No. "Bid" and "closed" mean one thing to bidder and organizer. | Absent |
| More than one surface, or more than one source? | Lot pages, a catalogue, an organizer's screen: all only watch. One way in for bids. | Weak |
| Is history a requirement, or will outsiders extend it? | The bid record must show every winner for 90 days, so its entry form is a one-way door. Nobody outside reads or extends it. | Present, and left to the design |

## Why this shape

State that many change at once, that also changes itself on a clock, in hundreds of pieces that never touch:
that calls for one owner per piece. The owner takes one thing at a time, so the order of a bid and the close
is a single fact. It keeps its own clock, so nothing outside decides a close. It shares nothing, so its
trouble is its own.

The neighbour most often confused with it is a stored record guarded by a lock, changed by whichever request
arrives: a transaction script over a table of lots. It is the boring version, and it can give one order per
lot if the close takes the same lock. Two tests separate them. Does the thing act when no request comes? A
lot does: it closes, so with a lock something outside must go round finding the lots that are due. Must one
piece fail or flood alone? Here it must, and pieces in one store are kept apart only by the store being fast
enough. If neither answer is yes, take the lock.

It stops fitting when a rule reads two lots. A bidder's spending cap, or a bid on a bundle, needs one answer
across several owners, and owners that must agree are no longer independent. It also stops fitting if the
race goes away: sealed bids opened once at night need no clock per lot and no order.

## Template

Fill the blanks. Each item needs its force; without one, drop the item.

- **SHAPE-A** A ____ owns everything about itself: ____, ____, and ____. Nothing else writes these or reads
  them at their source. Force: many ____ change one ____ at once, and ____ must hold (REQ_/____). Refuses: a
  second writer, however careful.
- **SHAPE-B** A ____ takes one thing at a time, and the order it takes them is the order that counts. Force:
  ____ and ____ race, and one answer must settle both (REQ_/____). Refuses: any other path that changes a
  ____.
- **SHAPE-C** A ____ does ____ to itself, when its own time comes. Force: each ____'s time is its own and
  moves (REQ_/____). Refuses: a sweep from outside. Drop this item if nothing happens without a request.
- **SHAPE-D** ____s share nothing. No rule reads two. One that fails stops only itself. Force: they are
  independent in the problem (REQ_/____). Refuses: every rule across ____s, named in the non-goals.
- **SHAPE-E** What people see of a ____ is a copy it sent out, with an age. Only its answer says what counted.
  Force: many watch what few change (REQ_/____). Refuses: a view that reads the owner's state directly.

## Five likely changes, and where each lands

| Change | Lands in |
| ------ | -------- |
| Premium lots get a closing window of 5 minutes instead of 2. | One field in the listing and one line in the lot rules. Nothing else. |
| A lot can have a "buy now" price that closes it at once. | The lot rules: one more outcome of a bid. The close path already exists (REQ1/SHAPE-3). |
| A bidder who is outbid gets a text message. | A new watcher of the notices. No lot changes (REQ1/SHAPE-5). It adds a service and keeps phone numbers: both are decisions for people. |
| A bidder can leave a maximum, and the lot bids for them up to it. | Inside the lot, so the shape holds (REQ1/SHAPE-1), but not small. A new kind of bid record entry, which is a one-way door. A secret the organizer's reading of the record must not show. New questions: does a bid the lot makes extend the close? |
| A bidder may set a spending cap across all lots. | Nowhere cleanly. It is a non-goal, and accepting it breaks REQ1/SHAPE-4: a new version of the shape, argued first. |

## Tells

- Something other than the lot reads the lot's stored state, "just for the catalogue".
- An actor with no state of its own: a validator, a manager, one per layer. An actor is for owning something.
- Actors that ask each other and wait. That is a call stack with more ways to hang.
- A lock or a shared table beside the queue. One of them is not doing its job.
- One actor that every bid passes through. The order is back to being global, and so is the slowness.

## How this was checked

A blind reader was given the requirements without the glossary, mission, or shape, and asked for a shape. It
proposed one owner per lot taking one thing at a time, the lot making its own close in that order, and views
as aged copies: the same five items. It added that a row lock per lot would also satisfy them, and that the
record is the truth. Because of it, the pain and REQ1/SHAPE-3 and REQ1/SHAPE-4 now say why a lot must act and
fail alone; REQ1/CLK-1 and REQ1/CLK-3 say which moment the close is; REQ1/ISO-2 is stated from outside; the
availability arithmetic agrees with itself; and the maximum-bid change admits its cost.
