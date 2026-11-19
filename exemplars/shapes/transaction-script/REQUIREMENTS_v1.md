# Requirements — v1: a food bank's back-office tool

An invented exemplar. Nothing was built or measured, and every number is *(invented)*.

Client: the food bank's coordinator · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

| Term | Meaning |
| ---- | ------- |
| Coordinator | The one paid member of staff. Decides what the tool does. |
| Operator | Whoever is at the desk: the coordinator or a desk volunteer. One at a time. |
| Maintainer | The volunteer who changes the tool, about three hours a month. |
| Operation | One thing an operator does at the desk from start to finish, such as record a delivery. |
| List | Items, donors, donor types, and size bands. The maintainer edits them, on the coordinator's word. |
| Item | A kind of food the food bank stocks, such as rice. Kept in kilograms. |
| Donor | A shop, farm, or person who gives food. |
| Delivery | Food arriving from one donor on one date: lines of item and weight. |
| Household | The people fed from one parcel. Known by name, size, and postcode district. |
| Parcel | The items and weights a household of a given size band gets. Set by the coordinator. |
| Distribution | One parcel handed to one household on one date, recorded with the items and weights handed out. |
| Write-off | Stock thrown away, with a reason. |
| Stock count | A weighing of what is on the shelf, recorded to correct the records. |
| Stock on hand | An item's latest stock count, plus deliveries dated since, less distributions and write-offs dated since. |
| Finished month | A calendar month whose last day has passed. |
| Pick list | The printed list of items and weights to pull for Friday's distribution. |
| Funder report | The monthly file the funder asks for, in the funder's layout and categories. |
| Walk-through | An operation's written steps and expected results, run by someone outside the team. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* One desk runs the week's paperwork, and a volunteer with a few hours
  a month can keep the tool going. Judge: the coordinator, on the week's paperwork and the month's change
  requests, at the monthly trustees' meeting. Veto: a Friday run from handwritten lists because the tool
  could not be trusted or changed in time.

## Fundamental shape

Transaction script: one procedure for each thing the operator does, so that a change to one thing is found
and made in one place. Held by: the maintainer. The holder proposes a change; the client makes it, in a new
version. Provisional until the first four assumptions below are read back: each is a force this shape
rests on.

- **SHAPE-1** *(since v1)* *(judged)* The tool is a list of operations, and each operation is written out
  whole: one script, read top to bottom, from what the operator typed to the records and back. A change the
  coordinator asks for is a diff in one script. Force: the coordinator asks for one operation at a time, and
  the maintainer must find and change it in an evening (REQ1/OP-3). Judge: the holder, at every change, from
  where the diff lands.
- **SHAPE-2** *(since v1)* *(judged)* Operations meet only in the records. No operation calls another, and
  the records are plain facts that carry no rules. Force: the operations share facts, not rules; no rule
  here is argued about or must hold across operations, and nobody asks what a record said before it was
  corrected (Assumptions). Judge: the holder, at every review,
  from the imports.
- **SHAPE-3** *(since v1)* *(judged)* A rule is written in the operation that needs it, in the glossary's
  words. Two operations that look alike stay two. Force: the rules are few and each is one operation's
  arithmetic (REQ1/PCK-1, REQ1/RPT-1). Judge: the holder, whenever something shared is proposed.
- **SHAPE-4** *(since v1)* *(judged)* The funder's categories and layout appear in the funder report
  operation and nowhere else. Force: that model is the funder's and changes on the funder's calendar
  (REQ1/RPT-1). Judge: the holder, at review, by searching for a funder category outside that operation.
- **Says no to:** an Item or Household that knows its own rules (there are none to keep, so it would guard
  nothing); one operation built from another, such as correcting a delivery by calling record a delivery (it
  ties two walk-throughs together); one general "record anything" form (the operations differ in steps, not
  in data); a helper extracted because two scripts look alike; a history of every change, such as
  corrections kept as reversing entries (nobody asks what a record used to say, and a household's name must
  be erasable, REQ1/HH-1).
- **Exceptions:** stock on hand is worked out in one shared place, because two answers to "how much rice is
  there" is a fault (REQ1/STK-1). It is a calculation over the records, and it knows no operation.

## The pain

Today the food bank runs on one spreadsheet with eleven tabs. In September a volunteer sorted one column of
the deliveries tab, the rows came apart, and the monthly report to the funder was 400 kg out *(invented)*.
The funder rang the coordinator. She spent two evenings rebuilding the month from paper slips. Small changes
wait months, because nobody dares touch a formula that three tabs read.

## People this touches

- The coordinator, who gets the funder's call.
- Desk volunteers, who use the tool a few hours a week and forget it in between.
- Warehouse volunteers, who work only from the printed pick list.
- The maintainer, who has three hours a month *(invented)* and may be replaced by a stranger.
- Households, who never see the tool but whose names are in it.
- The funder's grants officer, who reads the report and nothing else.

## Requirements

- **OP-1** *(since v1)* The operator can do twelve things, the operations: record a delivery, correct a
  delivery, record a write-off, record a stock count, register a household, update a household, remove a
  household, record a distribution, set a parcel, print the pick list, print the stock sheet, export the
  funder report. A desk volunteer who has not used the tool for a month starts any of them without help.
- **OP-2** *(since v1)* An operation finishes whole or changes nothing. After an interruption the operator
  is told which.
- **OP-3** *(since v1)* Each operation has a walk-through. A change the coordinator asks for to one
  operation is delivered within one month's maintainer hours, and the other eleven walk-throughs then pass
  unedited.
- **DEL-1** *(since v1)* One operator records a delivery of up to 20 lines in under 3 minutes *(invented)*.
  Afterwards stock on hand for each item is higher by the weight recorded.
- **DEL-2** *(since v1)* A delivery with the same donor, date, and items and weights (in any order) as one
  already recorded is not recorded until the operator has been shown the first and has said it is a second
  delivery.
- **DEL-3** *(since v1)* Correct a delivery replaces what was recorded. Every figure shown afterwards uses
  the corrected delivery, and the tool does not show what it said before.
- **DST-1** *(since v1)* Record a distribution takes one household and the date. Stock on hand falls by
  that household's parcel as it is set that day. A later change to the parcel changes no past distribution.
- **STK-1** *(since v1)* Stock on hand for an item is the same number wherever it is shown at the same
  moment: pick list, stock sheet, and screen.
- **PCK-1** *(since v1)* The pick list for Friday prints within 30 seconds *(invented)*. Each line is an
  item and the weight to pull: for each size band, its parcel times the households expected in that band. A
  line that exceeds stock on hand is marked "short", with the weight on hand. The list carries its print
  time.
- **RPT-1** *(since v1)* The funder report for a finished month is produced within 2 minutes *(invented)*,
  in the funder's layout: kilograms received by donor type, kilograms distributed by funder category, and
  households served, each counted once. It is worked out afresh from the records each time: run twice with
  nothing recorded between, it gives the same figures, and after a late entry or a correction it gives the
  new ones. The tool does not keep the report as it was sent.
- **HH-1** *(since v1)* The tool keeps a household's name, size, postcode district, and date last served,
  and nothing else. Remove a household erases the name from the records the same day, and no nightly copy
  older than 7 days *(invented)* is kept.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| Weights typed from a delivery slip | A line without a weight is refused | Recorded later under its true date; if the month is finished, the operator is warned the report has changed | Negative refused; over 2,000 kg a line *(invented)* asks "are you sure?" | A plausible wrong weight shows only at the next stock count, which shows the gap and becomes the new starting point |
| Household details | Size is required; no size, no registration | Registered at the desk on the day | Corrected by update a household | The same household twice: warned on same name and district, otherwise not caught |
| Households expected on Friday, per size band | The pick list uses last Friday's counts and says so | Same as absent | Over 600 in all *(invented)* asks "are you sure?" | More arrive than expected: the warehouse pulls extra by hand; each extra household is still recorded as a distribution |
| The funder's layout | Export refuses and names what is missing | A layout changed mid-year applies from the month the funder names | The funder's upload page rejects the file; the coordinator sees their message | The published layout differs from what the upload accepts: found only at upload, so export by the 5th for the 10th |
| The date | Taken from the desk machine | Not applicable | A date in the future is refused | A machine clock a day out puts Friday's parcels on Saturday; the stock sheet prints the date so someone can see |

## Operating envelope

- **Scale:** 300 households, 40 deliveries a week, 150 items *(invented)*; double in two years. Not
  designed for a second site or two desks.
- **Speed:** any screen answers in under 2 seconds *(invented)* at that scale.
- **Recovery:** the records are copied off the desk machine nightly. At most one day's entries are lost, and
  they are re-entered from paper slips, which are kept 7 days. The maintainer restores within 4 hours
  *(invented, not yet timed)*.
- **Availability:** needed Tuesday to Friday, 9 to 5. If the tool is down on Friday, distribution runs from
  Thursday's printed pick list.
- **Interruption:** REQ1/OP-2 holds if power is cut at any instant.

## Assumptions (K4s), read back to the client

- "We're assuming every household of the same size band gets the same parcel, and nobody argues it. True?"
  — not yet asked
- "We're assuming nothing must be checked before a delivery, write-off, or distribution is recorded, beyond
  the numbers being sensible. True?" — not yet asked
- "We're assuming nobody needs to see what a delivery said before it was corrected, or a report as it was
  first sent. True?" — not yet asked
- "We're assuming one person uses the tool at a time, and that a second desk is not coming. True?" — not
  yet asked
- "We're assuming the funder report is the only thing anyone outside reads. True?" — not yet asked

## Scope decisions

- Stock is kept in kilograms only — the funder counts kilograms.
- One site, one desk — there is one of each.
- A short pick list line is marked, not solved — the coordinator decides what to swap.
- The lists and the "are you sure?" limits are changed by the maintainer, not by an operation — they change
  a few times a year *(invented)*.
- If the tool is down on Friday, Thursday's pick list is used knowing its stock is a day old — a chosen
  falsehood; the print time is on it.

## Non-goals

- Not building best-before tracking — stock turns over within two weeks *(invented)*.
- Not building eligibility checks — referral agencies decide who is served.
- Not building a volunteer rota or donor fundraising records — other tools do these.
- Not building anything a household or donor logs in to — no one asked, and it would keep more about people.

## Not yet answered

- After a household is removed, does a rerun of a past month still count it? That needs a distribution to
  point at a household that has no name. — the coordinator, with the funder, before the first removal.
- Does the funder want a corrected report when a late delivery changes a finished month? — the grants
  officer, by the first export.
- How many size bands are there, and where do they break? — the coordinator, before set a parcel is built.
