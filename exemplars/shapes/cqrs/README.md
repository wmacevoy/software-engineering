# CQRS (separate read and write models): a regional transit agency's timetable

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

A transit agency's eight planners make careful, checked changes to a timetable they think of by route and
run. A quarter of a million riders a day ask something else: what leaves this stop next, and how do I get
from here to there. Today both share one system. Riders see half-made changes, and rider traffic on the
first morning of a new timetable makes the planners' screens too slow to fix a mistake. The edits are few
and must be right. The questions are many, must be fast, and may be a little old, so long as they are whole.

## Forces

SE1/D14's seven questions, asked of this problem.

| Ask of the problem | Here | Present? |
| ------------------ | ---- | -------- |
| Does anything change state, and who owns it? | The timetable changes, a few hundred edits a day, and the planning office owns it. Riders change nothing. | Present, on one side only |
| Is the model ours, or someone else's? | Ours. No outside model is conformed to yet. | Absent |
| Do many cases differ only in data? | Routes differ only in data, as in any timetable. It asks for no structure. | Weak |
| Are there rules people argue about? | What makes a timetable valid. A short list that will grow, all applied at publishing. | Present, in one spot |
| Does a word change meaning somewhere? | The same facts are wanted in two arrangements. "Trip" would mean two things, so the glossary has run and journey. | Present |
| More than one surface, or more than one source? | Two surfaces with opposite needs: few careful writers, and readers a hundred thousand to one who ask differently. | Strong |
| Is history a requirement, or will outsiders extend it? | Publications are kept 2 years to publish again, so their format is a one-way door. No edit-by-edit history. Apps read answers. | Weak |

## Why this shape

One owner changes the state; a far larger crowd reads it in a different arrangement and can accept a copy
with a name on it. That calls for a model made to be changed correctly, a second made to be answered from,
and one contract between them: the publication.

The neighbour most often confused with it is event sourcing, because the two are usually taught together.
Event sourcing's force is history: every change kept as a fact, and state worked out from them. Here only
publications are kept. The test: delete the read model. If it can be rebuilt from the current publication,
with no log of edits, this is CQRS alone. The other neighbour is one model with read copies. That is enough
when readers ask what writers edit; here they do not.

It stops fitting when readers must see their own writes at once. If riders booked seats, an answer ten
minutes old would sell a seat twice, and one model with transactions is the honest shape. It also stops
fitting if the riders go: eight planners reading their own model need no second one.

## Template

Fill the blanks. Each item needs its force; without one, drop the item.

- **SHAPE-A** There are two models of ____. The write model is ____ as ____ think of it; it exists to be
  changed correctly. The read model is the same facts arranged by ____; it exists to be answered from and is
  never edited. Force: the questions are shaped unlike the edits (REQ_/____) and outnumber them ____ to one.
  Refuses: answering from the write model because it is the truth.
- **SHAPE-B** ____ owns ____, and it changes through one door: ____. Every rule about a valid ____ lives on
  the writing side. Force: a wrong ____ costs ____ (REQ_/____). Refuses: a fix made in the read model.
- **SHAPE-C** ____ is the only thing that crosses. Neither side imports the other. Force: ____ must be
  answered while ____ is down or busy (REQ_/____). Refuses: a fallback from one side to the other.
- **SHAPE-D** The read model is a copy and says so: it can be rebuilt from ____, and every answer names the
  ____ it came from. Force: readers may be answered up to ____ old, never from a mixture (REQ_/____).
  Refuses: an answer with no age. Drop this shape if no staleness is allowed at all.
- **SHAPE-E** A new kind of question is a new arrangement on the reading side and changes nothing ____ edit.
  Force: questions are added ____ times as often as the model changes. Refuses: a field added to the write
  model for a screen.

## Five likely changes, and where each lands

| Change | Lands in |
| ------ | -------- |
| Apps ask for the last departure of the night from a stop. | The answering side: one new question over the read copy. Nothing a planner touches (REQ1/SHAPE-5). |
| The planning office refuses a draft in which a run travels between two stops faster than a set minimum. | The validator, on the editing side, and one more faulty draft. The answering side is untouched (REQ1/SHAPE-2). |
| Peak questions double to 4,000 a second. | The answering side's capacity only. The editing side does not know. |
| Planners can mark a public holiday as running the Sunday timetable. | Awkwardly, on both sides: the draft editor, the publication's format, and the answering side's reading of which runs operate on a date. Publications of the last 2 years lack the mark and must still be read. This is the shape's price: a new fact a planner can state crosses the seam. |
| Departures show live delays from vehicles. | Nowhere cleanly. It is a non-goal: a second source of change that no planner publishes, which breaks REQ1/SHAPE-2. A new version of the shape, argued first. |

## Tells

- Classes named command and query that read and write the same model. The names are there; the two models
  are not.
- The read model cannot be rebuilt, or something writes to it besides the builder. It has become a second
  truth.
- An answer does not say which publication it came from. A copy with no age.
- The answering side asks the editing side when its copy is missing.
- Every edit is kept as an event and nobody reads them. That is the neighbour's vocabulary, without its
  force.

## How this was checked

A blind reader was given the requirements without the glossary, mission, or shape, and asked for a shape.
It proposed an editing side and an answering side joined only by whole, numbered, unchangeable
publications, with the answering side a rebuilt and checked copy: this shape, at a coarse grain and
without event sourcing. The shape items stood. The requirements changed where it found holes: which
publication answers a question about a future day, a stated window for the 03:00 change, a readiness
check that can say no, old publications checked against today's rules, and the holiday change, which the
draft said landed on one side and which lands on both.
