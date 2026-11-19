# Event sourcing: a credit union's member share ledger

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

A community credit union keeps each member's savings as a share account. Members, tellers, and examiners
ask what a balance was on a past date, why, and why a statement issued in March shows a figure the screen
no longer does. Today the office system keeps one balance per account, and a fix is typed over the mistake.
Accounting already has the answer: a wrong entry is corrected by a new entry, and both stay. The history is
not a record of the product. It is the product.

## Forces

SE1/D14's seven questions, asked of this problem.

| Ask of the problem | Here | Present? |
| ------------------ | ---- | -------- |
| Does anything change state, and who owns it? | Every deposit does. The credit union owns the ledger outright. | Present |
| Is the model ours, or someone else's? | Ours. The payroll file and the general ledger total are others', each read at one place. | Ours; weak at the edges |
| Do many cases differ only in data? | Seven kinds of entry. Rates and fees are tables. | Weak |
| Are there rules people argue about? | A few: par share, fees, the dividend rate. The board votes; the rules are short. | Present, small |
| Does a word change meaning somewhere? | "Balance" means three things: now, for a date, and for a date as known on a later day. Two times on every entry settle it; no border between parts is needed. | Present; settled by names |
| More than one surface, or more than one source? | Desk, file, statements, export. All ours, over one ledger: one way in for recording, the same rules for each. | Present, small |
| Is history a requirement, or will outsiders extend it? | It is the requirement: any past date, with reasons, as known then, read by examiners for seven years. | Strong, and it decides |

## Why this shape

State we own, a past that must be answered exactly, and corrections that add but never erase: that calls
for keeping what happened as the one authority and working everything else out from it. A past balance, its
reasons, and "as known on" are then three readings of one list, not three features.

The neighbour most often confused with it is a current record with an audit trail beside it. Both keep
history. The test is which wins when they disagree. There, the balance is the truth and the trail is a copy
that can drift. Here, the entries are the truth and the balance is the copy. Ask: can every balance be thrown
away and rebuilt? A second neighbour is messaging between systems, which shares the word "event" and
nothing else: it is about who is told, not about what is kept.

It stops fitting when nobody asks about the past: a record of current values is then enough, and this shape
is only cost. It also stops fitting when the past must be erasable, or when the things recorded are edited
freely with no "why" anyone cares about.

## Template

Fill the blanks. Each item needs its force; without one, drop the item.

- **SHAPE-A** The ____ are the record. This system owns them, and one, once recorded, is never changed or
  removed. Force: ____ is corrected by adding, and ____ must see both (REQ_/____). Refuses: fixing a mistake
  in place.
- **SHAPE-B** Every ____ shown is worked out from the ____. A kept copy exists only for ____, can be rebuilt,
  and loses any disagreement. Force: ____ asks what ____ was on a past date (REQ_/____). Refuses: a current
  value kept as the truth with a history beside it.
- **SHAPE-C** Each ____ says what happened, in a kind from the glossary, with who, when, and why. Force: ____
  asks why (REQ_/____). Refuses: one general "changed" record holding new values. Drop this item if nobody
  asks why.
- **SHAPE-D** Rules decide whether a new ____ is recorded, the same for every source, and are never applied
  again to the past. Force: ____ changes by ____'s decision, and old answers must not move (REQ_/____).
  Refuses: working old ____ out again under today's rules, and a way in that skips them.
- **SHAPE-E** The written form of a ____ is a published, versioned format, readable for ____ years. Force:
  ____ reads it long after (REQ_/____). Refuses: rewriting old ____ when the form changes.

## Five likely changes, and where each lands

| Change | Lands in |
| ------ | -------- |
| The board adds a fee for accounts with no activity in 12 months. | One row in the fee table and one rule; "fee" is already a kind. No recorded entry is touched (REQ1/SHAPE-4). It opens a question: is a dividend activity? |
| Members get a page to see their own history. | One new surface calling Balance; the ledger and rules do not change. The cost is outside the shape: a non-goal reversed, sign-in, and which person may see which account. |
| The examiner wants every reversal, by teller, by month. | One new reading of entries already kept. It covers all seven years the day it ships. |
| Cash deposits over $10,000 *(invented)* must record the source of funds. | Awkwardly, in two places. "Cash" is a new noun and a new version of the deposit kind; old deposits say "not recorded" in every report, for good. That is the shape's price (REQ1/SHAPE-5). The source is about a person, so it is kept outside the ledger, keyed by the entry. |
| A closed member's history must be erased on request. | Nowhere cleanly. Names are already outside the ledger, though a free-text reason may hold one. If the amounts must go too, REQ1/SHAPE-1 breaks: a new version of the shape, argued first. |

## Tells

- An entry called "account updated" or "balance set", holding new values. That is a list of field changes.
- A script that fixes old entries, or a migration that rewrites them.
- Nobody has ever thrown the kept balances away and rebuilt them; or the rebuild disagreed and the kept
  figure was believed.
- The rules read the kept balance, change it, and write an entry afterward as a note. The entry is then a
  by-product, and can be forgotten.
- Entries are published to a broker with no subscriber, and still nobody can say what a balance was in
  March.

## How this was checked

A blind reader was given the requirements without the glossary, mission, or shape, and asked for a shape.
It proposed an add-only ledger with two times on each entry and balances worked out from it: this shape in
its narrow sense, with no separate reading side. Its shape did not move ours, but its doubts changed the
problem: a statement's "as known on" day is now fixed by the glossary rather than kept, reversals, fees,
the dividend's basis, and the slip number are spelled out, entries carry an account number, and the
recovery line states the loss it allows.
