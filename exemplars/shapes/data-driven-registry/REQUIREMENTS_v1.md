# Requirements — v1: readings from a field research station

An invented exemplar. Nothing was built or measured, and every number is *(invented)*.

Client: the station's director · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

| Term | Meaning |
| ---- | ------- |
| Station | The field site, its instruments, and the people who run them. |
| Instrument | One physical device at the station, with an identifier: a thermometer on mast 2. |
| Instrument type | A kind of instrument. All instruments of one type report the same fields. |
| Field | One named number an instrument type reports: air temperature, wind speed. One number, not a list. |
| Unit | What a field's number is measured in. Each field has a received unit and a published unit. |
| Limit | The lowest and highest value a field can plausibly take at this station. |
| Expected interval | How often an instrument of a type should report. |
| Type definition | The written statement of one instrument type: its fields, units, limits, and expected interval. |
| Definition version | One numbered state of a type definition, with a note saying why. In force from when it is accepted until the next; a type's first version also covers readings taken before it. |
| Reading | One instrument's values for its fields at one time. It names its instrument and its instrument type. |
| Flag | A mark on a published value. The only flag in v1 is "out of limits". |
| Held reading | A reading of a type with no definition yet. Kept, and published when the definition arrives. |
| Refused reading | A reading that will not be published, kept with the reason. Final: nothing retries it. |
| Data manager | The station employee who owns the type definitions. Not a programmer. |
| Reader | Anyone who fetches published readings: a researcher, a partner agency, a script. |
| Season | May to September, when the station is staffed and instruments are added. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* Every instrument the station runs is published, in units a reader can
  trust, within the season it arrives. Judge: the director, on the list of instruments installed against the
  list published, at the end-of-season review. Veto: an instrument that ran all season and was never published.

## Fundamental shape

Data-driven registry. Held by: the lead developer. The holder proposes a change; the client makes it, in a
new version.

- **SHAPE-1** *(since v1)* *(judged)* An instrument type is data. Everything that makes one type differ from
  another is in its type definition, and nowhere else. Adding a type is a diff in definitions only. Force:
  thirty types differ only in fields, units, and limits (The pain), and six more arrive each season with no
  developer on site (REQ1/TYP-1). Judge: the holder, at each new type, from where the diff lands.
- **SHAPE-2** *(since v1)* *(judged)* The code knows no instrument type and no field by name. Force: every type
  is received, checked, converted, and published the same way (REQ1/PUB-2), and a name in the code is a type
  that needs a release. Judge: the holder, at every review, by searching the code for the glossary's type and
  field names.
- **SHAPE-3** *(since v1)* *(judged)* The data manager owns the definitions. The developers own what a
  definition may say, and it may say only fields, units, limits, and an expected interval: facts that one
  reading can be checked against alone. A definition states; it does not compute. Force: its owner is not a programmer (People this touches), and a definition
  that computes is a program nobody tests. Judge: the holder, at each proposal to let a definition say more.
- **SHAPE-4** *(since v1)* *(judged)* The registry exists to answer one question, "what did type T say at
  version N", and it is the only answer. Checking, converting, and the description a reader sees are all read
  from it; none keeps its own copy of a limit or a unit. Force: a reader's description must match what was
  checked (REQ1/PUB-3), and today three copies disagree (The pain). Judge: the holder, at every review, by
  looking for a limit or unit written outside a definition.
- **SHAPE-5** *(since v1)* *(judged)* The record only grows. A published reading, and a definition version
  that readings were checked under, are never edited. A change is a new version. Force: published readings
  are cited in papers and must not move (REQ1/TYP-3). Judge: the holder, at each definition change, from the
  diff.
- **Foundation:** SE1.
- **Says no to:** a small piece of code for the one odd instrument; a formula inside a definition; a check
  that needs anything but one reading and its definition; one type inheriting from another; a page built by
  hand for a popular type. Each is cheap once and makes the next
  type unguessable.
- **Exceptions:** none in v1. The first is written here, with its reason.

## The pain

The station runs about 140 instruments of 30 types *(invented)*. Each type was added by copying the program
for a similar one and editing it. A limit is written in three places: the program, the web page, and the data
manager's spreadsheet. They disagree. In July a soil probe reported in tenths of a degree and was published
as whole degrees for 19 days *(invented)*; a partner agency found it. Six new types arrive each season
*(invented)*, brought by visiting groups. The developer works 400 km away and is on contract two days a
month. Last season two types waited until October to be published. The data manager gets the call, and says:
"I know exactly what this instrument reports. I just can't make the system know."

## People this touches

- **Data manager** (1): adds and corrects type definitions, alone on site during the season.
- **Visiting researchers** (about 40 a season *(invented)*): bring instruments, and tell the data manager what they report.
- **Readers** (about 300 *(invented)*): researchers and two partner agencies. Some cite readings in papers.
- **Developer** (1, remote, part time): not available in the hour a type is added.
- **Technicians** (3): need to see which instruments have gone silent.
- Not in the room: people downstream who act on a partner agency's flood and fire forecasts.

## Requirements

- **TYP-1** *(since v1)* The data manager adds an instrument type by supplying its type definition. Readings
  of that type are published within 1 hour *(invented)* of the definition being accepted, with no new release
  of the software and no developer.
- **TYP-2** *(since v1)* A type definition that is incomplete or contradicts itself (an unknown unit, a lower
  limit above the upper, a field named twice) is refused whole, with a message naming the field. Types
  already published keep publishing.
- **TYP-3** *(since v1)* Changing a type definition changes no reading already published. Every published
  reading names the definition version it was checked under.
- **TYP-4** *(since v1)* Before a definition is accepted, the data manager sees the held readings of that type
  as they would be published under it.
- **ING-1** *(since v1)* Every reading received is published, held, or refused within 60 seconds *(invented)*.
  A held reading is kept 7 days *(invented)*, then refused. A refused reading is kept for 90 days *(invented)*
  with its reason, where the data manager can see it.
- **ING-2** *(since v1)* A value outside its limits is published with the flag "out of limits". It is not
  dropped and not changed.
- **ING-3** *(since v1)* A reading delivered twice, same instrument and same time, is published once. If the
  second differs from the first, the first stands and the second is refused, with that reason.
- **PUB-1** *(since v1)* Every published value carries its unit, the published unit of the definition version
  it was checked under, beside the value and unit as received.
- **PUB-2** *(since v1)* A reader fetches readings of any type the same way: by instrument and time range. One
  instrument's day is returned in under 2 seconds, 95th percentile *(invented)*.
- **PUB-3** *(since v1)* A reader can fetch, for any type and definition version, its fields, units, limits,
  and note. These are the ones the readings were checked under.
- **PUB-4** *(since v1)* Each instrument shows the age of its last reading. After 3 expected intervals
  *(invented)* with none, it shows as silent.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| Reading | Instrument shows as silent (PUB-4). Nothing is filled in. | Published under the time it was taken, checked under the definition version in force then. Older than 7 days *(invented)*: refused. | Missing field, unknown field, not a number: refused whole, with the reason (ING-1). | In limits and false, such as a stuck sensor: not detected. A non-goal. |
| Reading's time | Refused. | The same as a late reading. | More than 5 minutes *(invented)* in the future: refused. | A clock wrong by less: published as given. Not detected. |
| Type definition | Readings of that type are held (ING-1). | Held readings are published under its first version once it is accepted. Held longer than 7 days: refused. | Refused whole (TYP-2). | Valid and false, such as the wrong received unit: the data manager may catch it in the trial (TYP-4). If not, published wrong until corrected. The correction is a new version with a note; readings taken before it stay as they are, named by version (TYP-3). |

## Operating envelope

- **Scale:** 140 instruments, 30 types, 200,000 readings a day *(invented)*. In two years: 250 instruments, 45
  types. Not designing for a second station.
- **Speed:** as PUB-2 and ING-1.
- **Recovery:** while down, instruments hold up to 7 days of readings and resend. The data manager restarts
  it from a written procedure in 15 minutes *(invented)*, not yet timed. An instrument resends a reading until
  told it was received, so no reading is lost and a repeat is harmless (ING-3).
- **Availability:** 99% a month for readers *(invented)*. Maintenance on the 1st, 06:00 to 07:00 local.

## Security, law, and ethics

No data about people is collected. Only the data manager may change a type definition. Published readings
are public.

## Assumptions (K4s), read back to the client

- "We're assuming every conversion between units is a multiply and an add. True?" — not yet asked. Ask this
  first: if it is false, types differ in behavior and SHAPE-3 does not hold.
- "We're assuming every instrument says its type in each reading. True?" — not yet asked
- "We're assuming the data manager is the only person who changes definitions. True?" — not yet asked
- "We're assuming an instrument's clock is right to within 5 minutes. True?" — not yet asked

## Scope decisions

- A published reading is never corrected in place — papers cite it. A correction is a new definition version
  with a note, and readers fetch the note (PUB-3).
- A new version may change a field's published unit — a time range across the change returns both, and each
  value carries its own.
- The data manager cannot add a unit; a new unit needs a release — a unit is a conversion, and the data
  manager states and does not compute.
- Out-of-limit values are published with a flag, not withheld — the record cold night is the one readers want.
- Limits are per type, not per instrument — one definition per type is what the data manager keeps today.

## Non-goals

- Not publishing computed quantities, such as dew point from temperature and humidity — that is analysis, and
  readers do it.
- Not handling images or sound — a camera trap's output is not a reading.
- Not controlling or configuring instruments — the technicians do that on site.
- Not detecting a stuck or drifting sensor — that needs earlier readings, and v1 checks one reading against
  its definition. Technicians and readers find these.
- Not charts — readers have their own tools.

## Not yet answered

- Is 90 days long enough to keep refused readings? — the director, by 2026-12-01.
- Is an instrument that reports many numbers in one field, such as a spectrum, in scope? Today a field is one
  number. — the director, before the season opens.
