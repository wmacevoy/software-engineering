# Requirements — v1: a makerspace's membership and booking back office

An invented exemplar. Nothing was built or measured, and every number is *(invented)*.

Client: the makerspace's manager · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

| Term | Meaning |
| ---- | ------- |
| Manager | The one paid member of staff. Decides what the back office does. |
| Desk volunteer | Whoever is at one of the two desks, taking bookings and payments. |
| Maintainer | The volunteer who changes the back office, a few evenings a month. |
| Member | A person who has joined. Known by name, email, and joined date. |
| Tool | A piece of equipment that is booked, such as the laser cutter. |
| Induction | The fact that one member was trained on one tool, on a date, by a named person. |
| Booking | One member's use of one tool, from a start to an end on one day. |
| Payment | Money received from one member, covering a period of membership. |
| Record | One member, tool, induction, booking, or payment. |
| Kind | One of those five. "The members" is a kind; one member is a record. |
| Field | One named value on a record, such as a member's email. |
| Rule | A reason a record is refused, such as a booking that overlaps another. |
| Paid through | The latest end date among a member's payments. |
| Good standing | Paid through, plus the grace period, has not passed. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* The desk can trust what the records say about a member, a tool, and a
  slot, and can find and correct any of it in a minute. Judge: the manager, on a month of desk work, at the
  monthly committee meeting. Veto: a member turned away from a tool they had booked and paid for.

## Fundamental shape

Active record. The name is for a record that carries its own rules and saves itself, so a rule cannot be
skipped by whoever is saving. That is what the spreadsheet lacked. Held by: the maintainer. The holder
proposes a change; the client makes it, in a new version.

- **SHAPE-1** *(since v1)* *(judged)* The back office is the makerspace's records. Each kind in the glossary
  is one piece of code with that name, and it owns that kind's fields, its rules, and how a record is read
  and saved. What is kept has the same fields as what the desk sees, one for one. Force: the desk's work is
  finding and correcting records (REQ1/REC-1), and nothing in the glossary means one thing on the screen
  and another when kept. Judge: the holder, at every review, by setting the kinds' names and fields beside the
  glossary.
- **SHAPE-2** *(since v1)* *(judged)* A rule belongs to the kind of record it refuses, and is checked every
  time such a record is saved, whoever saves it. A rule may read other records. No screen and no import
  holds a rule. Force: the old spreadsheet failed because the checks lived in the person typing (The pain),
  and a record must be refused the same way from the desk and from a file (REQ1/REC-2, REQ1/IMP-1). Judge:
  the holder, at every change to a rule, from where the diff lands.
- **SHAPE-3** *(since v1)* *(judged)* One save changes one record. A value that follows from other records,
  such as paid through, is worked out when asked and never kept. Nothing is written because time passed or
  because another record changed.
  Force: no work at the desk has steps; each is one record made or corrected (REQ1/BKG-1, REQ1/PAY-1; the
  first assumption below, not yet asked), and two answers to "is she paid up" is the fault we were called
  about (REQ1/MEM-2). Judge: the holder, at review, by reading what each save writes.
- **SHAPE-4** *(since v1)* *(judged)* The screens are the same for every kind and differ only in the kind's
  list of fields. Force: the same seven actions are asked for five times over and differ only in data, and a
  volunteer must not relearn them per kind (The pain, REQ1/REC-1). Judge: the holder, when a field or a
  kind is added, by checking the diff lands in the kind and in no screen.
- **Says no to:** a member or booking object kept apart from its stored form, with a translator between
  (there is one model, so it would translate nothing); an operation layer such as "take a booking" that
  several records pass through (it would hold the rules SHAPE-2 puts on the record); a kept balance or
  status field; a job that changes records on a timer; a check written in one screen; a screen built by
  hand for one kind; a history of every edit (not asked for).
- **Exceptions:** removing a member changes two kinds at once, the member and their future bookings
  (REQ1/MEM-3). It is written in the member kind, and it is the only such case. A second is a reason to
  revisit SHAPE-3, not to add quietly.

## The pain

Today the makerspace runs on a shared spreadsheet and a paper booking sheet taped by each tool. In October a
member drove 40 minutes *(invented)* for a laser cutter slot that two people had written their names on. The
same week a desk volunteer turned away a member as unpaid; her bank transfer was on the payments tab, but
the "paid up" column on the members tab had not been changed. The manager took both calls. Nobody checks
what is typed: there are members with no email, and three people listed twice. Each tab is laid out and
searched its own way, and a volunteer who works three hours a week relearns them every shift.

## People this touches

- The manager, who gets the calls and answers to the committee.
- Desk volunteers, about a dozen, each a few hours a week, at two desks.
- Members, who never use the back office but whose names, contacts, and payments are in it.
- Inductors, who train members and whose word an induction rests on.
- The treasurer, who reads an export of payments each month.
- The maintainer, who may be replaced by a stranger.

## Requirements

- **REC-1** *(since v1)* Records of each of the five kinds (member, tool, induction, booking, payment) can
  be listed, searched by any field shown, opened, made, corrected, removed, and exported as a file a
  spreadsheet program opens. Each takes the same steps for every kind. A desk can remove a booking; only
  the manager removes anything else. A list of 2,000 records *(invented)* shows in under 2 seconds
  *(invented)*.
- **REC-2** *(since v1)* A record that breaks a rule is refused whole, and nothing is saved. Every field at
  fault is named, with the reason beside it. The refusal is the same whether the record was typed at a desk
  or brought in from a file.
- **REC-3** *(since v1)* When two desks edit the same record, the second to save is told it changed and is
  shown the other's values. Nothing is overwritten unseen.
- **REC-4** *(since v1)* Each person at a desk works under their own name. Every record shows who last
  changed it and when. Earlier values are not kept.
- **MEM-1** *(since v1)* A member has a name, an email, and a joined date, and may have a phone number and an
  emergency contact. An email already held by another member is refused, and that member is shown.
- **TOOL-1** *(since v1)* A tool has a name and a place. An induction has a member, a tool, the date of the
  training, and the inductor, who is a member. A date in the future is refused.
- **MEM-2** *(since v1)* A member's paid-through date is the latest end date among their payments. A member
  is in good standing until 14 days *(invented)* after it. Both read the same wherever they are shown at
  the same moment.
- **MEM-3** *(since v1)* Removing a member erases their name, email, phone number, and emergency contact the
  same day, and removes their future bookings. Their payments, inductions, and past bookings stay, and
  show no name.
- **BKG-1** *(since v1)* A booking starts and ends on one day, on the half hour, and lasts at most 4 hours
  *(invented)*. A booking that overlaps another for the same tool is refused, and the other is shown. This
  holds when both desks save at the same instant.
- **BKG-2** *(since v1)* A booking is refused if the member will not be in good standing on its day, or has
  no induction on that tool dated on or before it. The refusal says which. This is checked when the
  booking is saved and not again. The booking list shows whether each booking's member is in good standing
  today, so a desk sees one that has lapsed.
- **PAY-1** *(since v1)* A payment has a member, an amount, a date received, a method (cash, bank transfer,
  or card at the desk), and the period it covers. It shows who recorded it and when. Only the manager can
  change or remove one.
- **IMP-1** *(since v1)* The old spreadsheet's 400 members *(invented)* are brought in from a file. Each row
  is accepted or refused under REQ1/REC-2. The result lists every refused row with its reasons. A row whose
  email is already held adds nobody, so running the same file twice changes nothing. A row with no email
  is refused and typed at a desk.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| Fields typed at a desk | A required field left empty is refused and named | Not applicable | Refused under REQ1/REC-2: an email with no @, an end before a start, an amount of zero or less | A plausible wrong value is saved. The record shows who last changed it and when (REQ1/REC-4) |
| A payment, typed from the bank statement or the cash tin | The member is not in good standing after the grace period, and bookings are refused with that reason | Typed days after the money arrived: the date received is the true date, and the 14 days cover the gap | A period that ends before it starts is refused. A wrong amount that passes is saved, and the treasurer's check finds it | A payment recorded that never arrived: the treasurer's monthly export, set against the bank, is the only check |
| An induction | No induction, no booking on that tool | Recorded after the training: the date is the training's date | A date in the future is refused | Recorded but never given: not caught. The inductor's name is on the record |
| The import file | The import says no file was read and changes nothing | Not applicable | A bad row is refused and listed; good rows are kept | A row that passes every rule and is wrong is kept, and is corrected at a desk |
| Today's date | Taken from the machine that keeps the records, not from a desk | Not applicable | Not applicable | That machine a day out moves good standing by a day. Every screen shows the date it used |

## Operating envelope

- **Scale:** 400 members, 25 tools, 150 bookings a week *(invented)*; double in two years. Not designed for
  a second site.
- **Speed:** any screen answers in under 2 seconds *(invented)* with both desks working.
- **Recovery:** the records are copied off-site nightly. At most a day's entries are lost. The maintainer
  restores within 4 hours *(invented, not yet timed)*; until then bookings go on paper by each tool, and
  are typed in afterwards under the same rules. A clash found then is the manager's to settle.
- **Availability:** needed in opening hours, 10 to 9, six days a week. Changes are made on Monday, when the
  space is closed.

## Assumptions (K4s), read back to the client

- "We're assuming no desk job has steps: each is one record made or corrected, and removing a member is
  the only job that touches more. True?" — not yet asked
- "We're assuming the rules are not argued: a slot is free or taken, a member is paid up or not. True?" —
  not yet asked
- "We're assuming every member pays the same way for the same thing, and nobody is owed change or credit.
  True?" — not yet asked
- "We're assuming a desk volunteer may see every member's contact details, the emergency contact included.
  True?" — not yet asked

## Scope decisions

- Payments are recorded, not taken — the bank and the cash tin already take them.
- Good standing is one rule for everyone — the committee has one membership.
- A removed member's payments are kept without the name — the accounts must still add up.

## Non-goals

- Not building anything a member logs in to — bookings are made at the desk or by phone, and it would be a
  second surface with its own rules.
- Not building waiting lists, recurring bookings, or automatic cancellation — each is a process over many
  records, and nobody has asked.
- Not building invoices, reminders, or refunds — the treasurer does these by hand, a few a month.
- Not building door access or tool lock-outs — the tools are unlocked by a person.

## Not yet answered

- How long may payments be kept after a member is removed, and under which rule? — the treasurer, before the
  first removal.
- Must a corrected payment's earlier amount be kept? — the treasurer, before the first month's export. A
  yes is a history requirement, and payments would want a different shape.
- How does the back office know who is at the desk? — the manager, before anything is built; it decides
  what REQ1/REC-4 and REQ1/PAY-1 can promise.
- Is 14 days the grace period, and does the committee want it the same for everyone? — the committee, at its
  next meeting.
