# Microkernel / plugin: a citation manager that outsiders extend

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

Researchers keep a library of references on their own machines and cite from it for a whole career. Three
part-time maintainers write the manager. The formats references arrive in, the styles journals demand, and
the places a library can be synced to number in the hundreds, and the people who know each one are volunteers
and journal staff outside the team. Today everything is built in: requests wait seven months, and one merged
contribution damaged sixty libraries.

## Forces

| Ask of the problem (SE1/D14) | Here |
| ---------------------------- | ---- |
| Does anything change state, and who owns it? | Present. The library changes, and one researcher owns it. It must survive every fault around it. |
| Is the model ours, or someone else's? | Both. A reference is ours. Every format, style, and storage place is someone else's, and there are hundreds. |
| Do many cases differ only in data? | Mostly absent. Importers and sync targets differ in behavior. Styles may differ mostly in settings; that is not yet answered. |
| Are there rules people argue about? | Present, but outside the team: each journal's rules, argued by the journal. Nobody inside can settle them. |
| Does a word change meaning somewhere? | Present at one border: "author" in a foreign format is not our field until translated, and what an importer returns is a candidate, not a reference, until the researcher confirms. |
| More than one surface, or more than one source? | Present, in the hundreds, and the sources are written by strangers. |
| Is history a requirement, or will outsiders extend it? | Outsiders extend it: that is the whole pain. History is absent. |

## Why this shape

The last force decides it. Outsiders will write most of the system's knowledge, on their own schedule, and
then vanish. That calls for a small centre that owns the state, a published contract that is kept as a
promise, and extensions that are untrusted, replaceable, and ignorant of each other.

The neighbour most often confused with this is hexagonal (ports and adapters). Both put a contract at the
edge. Tell them apart by who writes the other side and when it ships. If the team writes a handful of
adapters and releases them with the core, the contract is private, can change in one commit, and the adapters
can be trusted: that is hexagonal. If strangers write hundreds and release them separately, the contract is a
one-way door and every answer is suspect: that is this shape. A second neighbour is a data-driven registry,
which fits when the cases differ only in data and the team writes the one piece of code.

It stops fitting if the outsiders go away, if the cases turn out to be settings, or if extensions need to
work together: plugins that depend on plugins are a platform, with a different price.

## Template

- **SHAPE-A** The ______ owns ______ and what a ______ means. An extension is handed values and hands values
  back. With no extension, the ______ still does ______. Force: ______ must outlive any outside fault.
  Refuses: an extension that writes ______ directly.
- **SHAPE-B** Whatever knows ______ is an extension, written and released by ______ on their own schedule.
  The ______ names none of them, and the team's own use the same door. Force: there are ______ of them and
  the team cannot write or check them. Refuses: building the most popular one in.
- **SHAPE-C** The contract is the only thing shared, it is published, and version ______ is kept for ______.
  Force: ______ cannot be reached to update. Refuses: an extension that reaches the ______'s insides.
- **SHAPE-D** An extension is untrusted and expendable: it gets only ______, and losing it loses ______.
  Force: ______ runs beside ______. Refuses: fixing up a bad answer quietly.
- **SHAPE-E** Extensions do not know each other. Force: any ______ of ______ may be installed together, and
  nobody tests combinations. Refuses: a helper extension others build on; extensions that run in an order.

## Five likely changes, and where each lands

1. A journal publishes a new citation style. Lands in one new style extension, written by the journal.
   No diff in the manager or the contract.
2. A common import format gets a new revision of its syntax. Lands in that importer, released by its
   contributor. Researchers update one extension.
3. Researchers ask for a new field on references, for a dataset identifier. Lands in the manager, its
   library, backup file, and sealed copy, and in a new minor contract version. Old extensions run unchanged
   and ignore the field. This is the shape's price, and it recurs with every field.
4. A storage provider changes how people sign in. Lands in that sync target. Meanwhile the manager shows the
   age of the last sync, and no library is touched.
5. Researchers want to fetch a reference by typing its identifier. This lands awkwardly. It fits none of
   the three kinds: an importer is handed text and reaches nothing. Nobody can just write it. It is a new
   requirements version, then either a fourth kind or an importer allowed a declared address, each a promise
   for years. The first popular request falls outside the shape's door, and the shape says stop.

## Tells

- Every "plugin" is written by the team and released with the core on the same day. The contract is private;
  this is ports and adapters under a heavier word.
- The core names a plugin: a branch on one format, or a popular one loaded first.
- A plugin requires another plugin, or the order they load in matters.
- The contract has no version, or changes whenever the core does, and plugins break at each release.
- A plugin holds a handle to the core's state, so a plugin's fault is a fault in the library.

## How this was checked

A blind reader was given the requirements with the glossary, mission, and shape removed, and asked for a
shape. It proposed a microkernel with plugins, with a data-driven interpreter as its second choice if styles
turn out to be settings; it also warned that the requirements' own nouns lead a reader to this answer, so its
agreement is weaker evidence than it looks. Because of it, the pain now says the formats differ in behavior,
"version" means one thing, the time limit and the 5-year cutoff are each stated once, and change 5 is written
as a stop rather than as a new kind.
