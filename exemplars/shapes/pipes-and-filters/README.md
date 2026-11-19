# Pipes and filters: observation ingest for a volunteer bird survey

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

A volunteer bird survey receives files of observations from several phone apps. Its written method says
what is done to every observation, step by step: match the species to the national taxonomy, check the
count, merge duplicates, flag the unusual for a reviewer. The method committee changes that list every
season: a step added, one dropped, two swapped. Today one long script does it all, each change edits it in
several places, and last season a swap went wrong and sightings were published twice. No single step is
hard. The difficulty is that the steps keep moving, and each one must be answerable for on its own.

## Forces

SE1/D14's seven questions, asked of this problem.

| Ask of the problem | Here | Present? |
| ------------------ | ---- | -------- |
| Does anything change state, and who owns it? | Little. Submissions are kept as received, reviewers' decisions are added and never overwritten, and the coordinator says which versions are in use. The published set is derived from them. | Weak |
| Is the model ours, or someone else's? | The apps' formats and the taxonomy are theirs. The observation and the method are ours. | Present, at the input edge |
| Do many cases differ only in data? | Method versions differ in which steps, in what order, with what numbers. Apps differ in format, which is code. | Present |
| Are there rules people argue about? | Every step, one at a time, in the method committee. | Strong |
| Does a word change meaning somewhere? | Only at the two ends: an app's row becomes our observation at the reader, and a published observation at the release. Between steps, no. | Present, at the edges |
| More than one surface, or more than one source? | Four source apps, more coming. One way out: the release. | Present, for sources |
| Is history a requirement, or will outsiders extend it? | A release must be made again exactly. Researchers read its format. Nobody outside adds steps. | Present, for the release |

## Why this shape

The rules come as a list of separate steps, and the list itself is what changes. That calls for each step as
a piece that knows nothing of the others, one form of observation handed between them, and the order
written in one place as data. Then a swap is one edit to the method version, and a new step is one new
piece. Several sources call for one reader each, before the first step, so no step learns an app's name.

The neighbour most often confused with it is event-driven (publish and subscribe). Both have small pieces
that do not call each other. There, a piece reacts to what interests it, and nobody owns the order: the flow
is whatever the subscriptions add up to. Here the order is the product, and the committee signs it. The
test: can you read the order of steps in one place, and does every observation go through all of them in
that order? If the answer needs a trace of who listens to whom, it is the other shape.

It stops fitting when steps must talk to each other, or a step must wait days for a person before the next
can run: that is a workflow with its own state. Review does not do that here. A run ends with the
observation awaiting review, and the reviewer's decision is an input to the next run. It stops fitting if an
observation must be answered alone, in seconds, against everything already published. And if the method
settles to three steps that never move, one plain procedure is enough.

## Template

Fill the blanks. Each item needs its force; without one, drop the item.

- **SHAPE-A** Each ____ of the ____ is one stage, and a stage knows no other stage. It takes ____ (one at a
  time, or the whole set if any stage compares them) and gives ____. Force: ____ adds, removes, and reorders
  ____ every ____ (REQ_/____). Refuses: a stage that asks whether another has run; two steps joined for
  speed.
- **SHAPE-B** One common form of a ____ is the only thing that passes between stages. Each source's own
  format is read once, before the first stage. Force: ____ sources, and more coming (REQ_/____). Refuses: a
  special case for one source in a later stage. With one source, keep the common form and drop the readers.
- **SHAPE-C** The order of stages is stated once, in ____, owned by ____. No stage chooses what runs next.
  Force: a reorder must take effect within ____ and be seen before it does (REQ_/____). Refuses: a branch or
  a condition in the order.
- **SHAPE-D** The ____ is derived: what the stages give when run over ____. This system owns ____; ____ is
  read, never corrected. Force: the same inputs must give the same ____ (REQ_/____). Refuses: mending the
  output by hand; a stage that reads a clock or the output of an earlier run. A person's answer is an input
  to the next run, never a wait inside one.
- **SHAPE-E** A stage that changes or refuses a ____ records what it did in the same act. Force: ____ ask
  what was done and why (REQ_/____). Refuses: an explanation worked out afterward. Drop this item if nobody
  asks.

## Five likely changes, and where each lands

| Change | Lands in |
| ------ | -------- |
| The committee adds a step that rejects an observation logged more than 5 km *(invented)* from any survey site. | One new stage and one line in the new method version; no other stage is edited (REQ1/SHAPE-1). Not free: the site list becomes a new input of the run, named in REQ1/SHAPE-4, and if apps do not send a logged position, every reader changes. Any shape would pay those two. |
| The committee moves the duplicate step ahead of the count check, so merged counts are the ones checked. | The method version only (REQ1/SHAPE-3). The preview shows what moves. If the count check needs a field the new order leaves unfilled, the version is refused, naming the step. |
| A fifth source app starts sending submissions in its own format. | One new reader. No stage is touched (REQ1/SHAPE-2). |
| The national records committee splits one species into two in a new taxonomy version. | Taxonomy data and a new release. The matching stage is unchanged; rows it cannot assign are flagged, and reviewed ones whose species moved are flagged again (REQ1/REV-1). |
| Researchers ask to be told of a rare sighting within a minute of its submission. | Nowhere cleanly. It is a non-goal, and a run is the whole season (REQ1/SHAPE-4): a new version of the shape, argued first. |

## Tells

- A stage asks which stage ran before it, or sets a field that exactly one later stage reads.
- Different pairs of stages pass different forms, so no two can be swapped.
- The order lives in the code that calls the stages, or in two places.
- A stage reads or writes a store, or the result of an earlier run.
- A second, faster path grows beside the run for one case, such as a receipt, and repeats some rules.
- The same stages have run in the same order for two years. The vocabulary is there, and the force is not.

## How this was checked

A blind reader was given the requirements without the glossary, mission, or shape, and asked for a shape.
It proposed a pipeline whose order is data, run as a whole-season recomputation over kept inputs, with a
reader per app: this shape. Because of it, review is now stated as an input between runs and not a stage
that waits; a pipe is said to carry the season's set, not a row; "in use" has one owner; clocks are named as
refused; and the design admits that a volunteer's receipt costs a whole run. "Step" stays in the
requirements: it is the committee's word for its own written method.
