# Modular monolith: a veterinary clinic's front desk, records and billing

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

Fernhill Veterinary Clinic has one site, twelve staff and three part-time developers. Its present
program hangs everything on one "visit" record. To the front desk a visit is an appointment; to a
vet it is a consultation; to the bookkeeper it is an invoice. Each change for one desk breaks
another's screens or figures. Nobody needs the three kinds of work to run, release or fail apart.
They need them to stop reaching into each other.

## Forces

SE1/D14's seven questions, asked of this problem.

| Question | Answer here | Force |
| -------- | ----------- | ----- |
| Does anything change state, and who owns it? | Yes. Front desk owns appointments, vets own medical records, the bookkeeper owns invoices. | Present, with three owners |
| Is the model ours, or someone else's? | Ours. Card payments stay on a separate terminal by scope decision. | Absent: nothing foreign to keep out |
| Do many cases differ only in data? | Only prices, and the fee list holds them. | Absent as structure |
| Are there rules people argue about? | A few, about charging. They stay inside accounts. | Weak |
| Does a word change meaning somewhere? | Yes: visit, patient and client, at each desk. | Present, and the strongest |
| More than one surface, or more than one source? | Three desks, but one building, one team, one release. | Absent between programs; present only as the borders |
| Is history a requirement, or will outsiders extend it? | Signed consultations and issued invoices are kept unaltered. No outsider extends anything. | Present, each inside one area |

## Why this shape

Two forces are present: three owners of state, and words that change meaning between them. They
call for borders, and a name for what crosses each one. One force is absent: nothing asks the parts
to be separate programs. So the borders go inside one program.

**The neighbour most often confused with it is a set of services**, one per area. The borders are
the same; what differs is their price. Ask: must an area keep working while another is down,
release on its own calendar, or carry a different load? Here the answer is no three times, and a
network between areas only adds a way to lose a handover. The other neighbour, a monolith split by
technical layer, has one program and no border where a word changes.

**It stops fitting** when a second team takes one area and wants its own release day, or when one
area must stay up while another is down. In the other direction: at a one-vet practice where one
person books, treats and bills, no word changes meaning, and the borders are accidental complexity
(SE1/D8).

## Template

Fill the blanks from your problem. If you cannot name the force, drop the item.

- **SHAPE-A** The system is ___ areas, matching ___ (groups of people). Every glossary term belongs
  to one area. *Force:* the word ___ means ___ to one group and ___ to another. *Refuses:* a shared
  record or "common" part holding ___ for everyone.
- **SHAPE-B** One area owns each fact and alone changes it; others ask or are told. *Force:* a
  change for ___ must not be able to alter ___ (requirement ___). *Refuses:* reading another
  area's stored state, even for a report.
- **SHAPE-C** What crosses a border is a named ___ carrying identifiers and ___, never the sender's
  record. *Force:* ___ must not be seen or depended on outside ___ (requirement ___). *Refuses:*
  passing the whole record "to save a call".
- **SHAPE-D** It is one program, released and restored as one by ___ (one team). An owner's change
  and what it tells others are recorded together or not at all. *Force:* ___ people, ___ sites,
  nobody on call; ___ must never be lost (requirement ___). *Refuses:* a separately released
  service per area.

## Five likely changes, and where each lands

1. **The front desk adds a "no-show" outcome for appointments.** Front desk only. No handover is
   sent. This is the change that broke the old program.
2. **The veterinary board requires a log of who viewed each medical record.** Clinical only: no
   other area can display one (REQ1/MR-2).
3. **The bookkeeper wants one invoice split between two account holders.** Accounts only. It first
   needs a new requirements version: one assumption says one account holder.
4. **The clinic starts charging a fee for missed appointments.** This one lands awkwardly. It
   needs a new handover from front desk to accounts, so a glossary entry and a SHAPE-3 review. It
   also breaks a rule accounts relied on: every draft began with a signature (REQ1/BL-1, the
   interruption requirement), so both need new words in a new requirements version. Clinical is
   untouched. A shared visit record would have made this change one line, and that is the price.
5. **A second site opens.** Front desk gains a site on each appointment. If each site must work
   while the link between them is down, the force behind SHAPE-4 has changed: a new version, by
   its holder. The three borders and the handovers should survive it; if they do not, they were wrong.

## Tells

- A "common" or "shared" part that grows each week and holds client, patient or visit.
- A query that joins two areas' stored state, "just for a report".
- A handover that carries the sender's whole record, or one so thin the receiver asks for
  everything back.
- A module named for a technique (core, utils, notifications), not for a group of people in the glossary.
- Most changes still edit all three areas.

## How this was checked

A blind reader was given the requirements without the glossary, mission or shape, and asked for a
shape. It proposed one program cut into three areas by owner, with a short list of named facts
crossing between them: the same shape, and the same three borders. Its doubts changed the problem,
not the shape: a "not seen" record that contradicted REQ1/BL-1 is gone, who names an account holder
and who matches a booked animal to a patient are now stated, recovery says every area returns to
the same moment, and the fourth change now admits where it hurts.
