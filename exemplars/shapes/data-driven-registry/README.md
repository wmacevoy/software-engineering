# Data-driven registry: readings from a field research station

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

A field research station publishes readings from about 140 instruments of 30 types. Every type is received,
checked against limits, converted to a published unit, and served the same way. Types differ only in their
fields, units, and limits. Six new types arrive each season, brought by visiting groups, when the only
developer is remote and part time. Today each type is a copied program, a limit lives in three places, and
the person who knows what an instrument reports cannot make the system know it.

## Forces

SE1/D14's seven questions, asked of this problem.

| Ask of the problem | Here | Present? |
| ------------------ | ---- | -------- |
| Does anything change state, and who owns it? | A reading never changes after it arrives. Definitions change, and the data manager owns them. | Weak |
| Is the model ours, or someone else's? | Each instrument's fields are its maker's. The definition is where they are written down once. | Weak |
| Do many cases differ only in data? | Thirty types, six more a season, differing in fields, units, and limits. | Strong |
| Are there rules people argue about? | People argue about a limit's number. Nobody argues about what a limit does. | Absent |
| Does a word change meaning somewhere? | Only "unit": received on the way in, published on the way out. The definition names both, and both are published. | Weak |
| More than one surface, or more than one source? | Readings come in one way and go out one way, for every type. | Absent |
| Is history a requirement, or will outsiders extend it? | Readings are cited, so a definition's past versions must stay. A non-programmer extends it weekly. | Present |

## Why this shape

Many cases differ only in data, and the person who adds a case cannot write code. That calls for one table
of cases, one piece of code that reads it, and a hard line on what a row may say.

The neighbour most often confused with it is the plug-in shape: one small piece of code per case, found by
name. Both have a registry. A plug-in registry holds behavior, and adding a case needs a programmer. This
one holds facts. The test: can the data manager add a type, alone, and can the code be searched for a type's
name and come back empty? If not, it is plug-ins with a table in front.

It stops fitting when cases start to differ in behavior. If a third of new types need their own
calculation, the definitions grow formulas, and the table becomes a program with no tests. Then the honest
shape is code per type. It also stops fitting from the other side: four types that never change need four
plain functions, and a registry is accidental complexity (SE1/D8).

## Template

Fill the blanks. Each item needs its force; without one, drop the item.

- **SHAPE-A** A ____ is data. Everything that makes one differ from another is in its ____, and nowhere else.
  Force: ____ cases differ only in ____, and ____ more arrive each ____ (REQ_/____). Refuses: a copy of the
  code for a new case.
- **SHAPE-B** The code knows no ____ by name. Force: every case is handled the same way (REQ_/____). Refuses:
  a branch for the one odd case.
- **SHAPE-C** ____ owns the entries. ____ owns what an entry may say, and it may say only ____, ____, and ____.
  An entry states; it does not compute. Force: the entries' owner is ____, who cannot test a program.
  Refuses: a formula, a condition, or a script in an entry.
- **SHAPE-D** The registry exists to answer "____", and it is the only answer. Force: ____ and ____ must agree
  (REQ_/____). Refuses: a second copy of an entry's facts, kept for convenience.
- **SHAPE-E** An entry that ____ was made under is never edited; a change is a new version. Force: ____ must
  not move after the fact (REQ_/____). Refuses: a quiet fix to an entry in place. Drop this item if nothing
  outlives an entry.

## Five likely changes, and where each lands

| Change | Lands in |
| ------ | -------- |
| A visiting group installs a snow-depth sounder, a type the station has never had. | One new definition, written by the data manager. No code. |
| The lower limit on air temperature is widened after a record cold night. | A new version of one definition. Readings already published keep their flags and their version (REQ1/TYP-3), so the record night stays flagged. |
| Readers ask for pressure in hectopascals, not kilopascals. | A new version of the definitions that report pressure. No code, but the price lands on readers: a range across the change returns kilopascals, then hectopascals. If the unit is missing, one row in the unit list, by release. |
| A researcher asks for dew point, computed from temperature and humidity. | Nowhere: it is a non-goal, and REQ1/SHAPE-3 refuses it. If the client wants it, that is a new requirements version, and it lands outside the definitions. |
| A new instrument reports a spectrum, 512 numbers in one field. | Badly. A field is one number, so this is not a new definition. It changes what a definition may say, both checkers, the conversion, and the published form, and both forms are one-way doors. Or it is ruled out beside images. The client decides. |

A new type that lands anywhere but a definition is the shape's price being paid. Twice a season is a reason
to ask whether the force is still there.

## Tells

- A definition has an entry that names a piece of code: a handler, a kind, a script.
- The code compares against a type's or a field's name.
- Adding a type needed a release, and nobody wrote down why.
- A limit or a unit appears somewhere besides a definition, and the two differ.
- The registry has four entries and none has changed in a year.

## How this was checked

A blind reader, given the requirements without the glossary, mission, or shape, proposed a table-driven
system: versioned definitions read by one generic path, writing a record that only grows. That is this
shape. Its questions changed the problem, not the shape: a held reading is now distinct from a refused one,
a type's first version covers earlier readings, a definition is tried on held readings before it is accepted
(REQ1/TYP-4), stuck sensors became a non-goal, and SHAPE-5 now covers the published record.
