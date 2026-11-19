# Functional core, imperative shell: a college's aid eligibility calculator

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

A college's aid office must tell each student what aid the year's rules give them, and why. The rules are
many, argued over, and renumbered every July. Today they live in a spreadsheet and in five heads, two
officers give two answers, and nobody can say why last autumn's answer was what it was. The inputs are
already owned: the registrar's student record and the aid office's rule set. All the difficulty is in the
calculation. The reading and writing around it is thin.

## Forces

SE1/D14's seven questions, asked of this problem.

| Ask of the problem | Here | Present? |
| ------------------ | ---- | -------- |
| Does anything change state, and who owns it? | Nothing. A determination is computed from a record and a rule set. The registrar owns the record. A determination on record is a dated note of what was said, and is never updated. | Absent, and that is the point |
| Is the model ours, or someone else's? | The rules and the determination are ours. The record is the registrar's, read once at one place. | Weak |
| Do many cases differ only in data? | Aid years differ in thresholds and amounts. Programs share a few kinds of rule. | Present |
| Are there rules people argue about? | Every one of them, in committee, every year. | Strong |
| Does a word change meaning somewhere? | Only at the scope line, where "qualifies" becomes "offered" and "paid". That side is out of scope. | Absent inside |
| More than one surface, or more than one source? | Four askers of one calculation; one registrar, one store. No edge varies. | Absent |
| Is history a requirement, or will outsiders extend it? | An old answer must be produced again, so the recorded values and the rule set have a form that lasts. Nobody outside extends it. | Weak |

## Why this shape

Argued rules, no state of our own, and an answer that must be the same next year: that calls for the rules
as a function of values, in one place that touches nothing, and for everything that touches the world kept
thin and free of decisions. One function then serves the officer, the appeal, the what-if, and the
publishing preview.

The neighbour most often confused with it is hexagonal (ports and adapters). Both keep a middle that imports
nothing from outside. Hexagonal's force is edges that vary: several askers, sources that get replaced. It
pays for a contract at each edge, and its middle calls out through them. Here the edges do not vary, so
there are no ports, and the core calls nothing: the shell fetches everything first and hands it in.
The test: can the calculation run on two plain values, with no stand-in for anything? If it needs a fake
registrar, it is calling out.

It stops fitting when the answer depends on something that changes between two askers. A fund that runs out,
shared first come first served, is the plain case: the calculation would need the balance, and the order of
asking becomes the hard part. It also stops fitting if the rules shrink to one threshold: a single procedure
is then enough.

## Template

Fill the blanks. Each item needs its force; without one, drop the item.

- **SHAPE-A** A ____ is a function of ____ and ____, and of nothing else. The calculation imports no store,
  network, clock, or random source. Force: nothing here changes state, and ____ must get the same answer
  later (REQ_/____). Refuses: the calculation fetching what it needs.
- **SHAPE-B** Every rule about ____ lives in the calculation, and every asker calls the same one. The shell
  reads ____, calls it, and shows or records the result; it decides nothing about ____. Force: the
  difficulty is in rules ____ argue over (REQ_/____), and the reading and writing is thin. Refuses: a rule
  in a screen, a query, or a report, and a second path for ____.
- **SHAPE-C** The why is made with the answer, in the same step. Force: ____ must explain the answer to ____
  (REQ_/____). Refuses: an explanation worked out afterward. Drop this item if nobody asks why.
- **SHAPE-D** What differs between ____ is data in ____, owned by ____. Force: ____ changes every ____
  (REQ_/____). Refuses: a language for writing new kinds of rule.
- **SHAPE-E** This system owns ____ and nothing else; ____ is read, never corrected. What it records is what
  was said, not the current answer. Force: an owner already exists. Refuses: a local fix to someone
  else's record, and a recorded answer shown as current.

## Five likely changes, and where each lands

| Change | Lands in |
| ------ | -------- |
| The committee lowers the income threshold for the state grant next year. | The new year's rule set. No code (REQ1/SHAPE-4). The publishing preview shows which worked cases move. A code edit here means the shape is wrong. |
| A new program pays more when a sibling is also enrolled, a kind of rule the system has not seen. | Awkwardly. If the registrar puts "sibling enrolled" on the student's own record: the calculation, one field in the record reader and the rule set, a worked case. If it is on the sibling's record, the calculation's input is a household, the shell must read more before the call, and REQ1/SHAPE-1 is reworded in a new version. The first assumption in the requirements is this question. |
| The registrar replaces the student record system. | The record reader only. The worked cases give the same determinations before and after. |
| Students get a page to estimate their own aid. | A new asker in the shell. The calculation is untouched (REQ1/SHAPE-2). What moves is who may ask, and the load: 12,000 askers, not 5. |
| A scholarship fund is limited and shared first come, first served. | Nowhere cleanly. It is a non-goal, and accepting it breaks REQ1/SHAPE-1: a new version of the shape, argued first. |

## Tells

- The "pure" function takes a student ID. It will have to fetch.
- The calculation's tests need a database, a fake registrar, or a set clock.
- The shell has an `if` about aid: a screen hides a line, a report rounds an amount.
- The core returns yes or no, and the reasons are rebuilt somewhere else.
- Each reader and store has an interface with one implementation. That is another shape's vocabulary, without
  its force.

## How this was checked

A blind reader was given the requirements without the glossary, mission, or shape, and asked for a shape.
It proposed a pure rules function behind a thin shell, with the year's values as data and each answer
recorded with what it read: the same shape. Its doubts changed the problem's wording: a determination on
record is now plainly a dated record and not a cache of the current answer (REQ1/SHAPE-5), every asker
calls the one calculation (REQ1/SHAPE-2), each item carries its own refusal, and the sibling change now
says where it lands badly.
