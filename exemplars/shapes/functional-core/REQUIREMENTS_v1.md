# Requirements — v1: aid eligibility calculator for a college

An invented exemplar. Nothing was built or measured, and every number is *(invented)*.

Client: the college's director of financial aid · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

| Term | Meaning |
| ---- | ------- |
| Aid year | The twelve months from 1 July that one set of rules covers. |
| Program | One kind of aid: a grant, a scholarship, a work award, a loan. |
| Kind of rule | A way of deciding that the aid committee has agreed: an income band, a minimum of credits. |
| Rule set | The aid office's published values for each kind of rule, and the program list, for one aid year, with a version. The latest published version is the one in force. |
| Student record | What the registrar holds about a student that the rules read: income, household size, enrollment, credits, grades, application date. |
| Determination | The answer for one student and one aid year, as of the time the record was read: for each program, qualifies or not, the amount, and the reasons. |
| Line | One program's part of a determination. |
| Reason | One kind of rule that applied to a line, the record values it read, and the rule set value it compared them to. |
| Cannot determine | A line's answer when a value it needs is missing or impossible. It is not "does not qualify". |
| Aid officer | A member of the aid office who answers students and families. |
| Appeal | A student's request that the office review a determination. |
| Worked case | A student record, real or made up, with the determination the aid office agrees is right for a given aid year. |
| What-if | A determination on a record an officer has altered to answer a question. It is never given as an answer and leaves no record. |
| On record | Every determination that is not a what-if is on record: what was said, on what values, on what date. It is never the current answer. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* Every student is told the aid the year's rules give them, with reasons an
  aid officer can read out and defend. Judge: the director of financial aid, on 50 determinations *(invented)*
  drawn at random, at the close of each award cycle. Veto: a determination nobody in the office can explain
  from its reasons.

## Fundamental shape

Functional core, imperative shell. Held by: the team's architect. The holder proposes a change; the client
makes it, in a new version.

- **SHAPE-1** *(since v1)* *(judged)* A determination is a function of a student record and a rule set, and of
  nothing else. The calculation imports no store, network, clock, or random source. Force: nothing here
  changes state, and an appeal must get the same answer 18 months later (REQ1/DET-3). Refuses: the
  calculation fetching what it needs. Judge: the holder, at every review, from the calculation's imports.
- **SHAPE-2** *(since v1)* *(judged)* Every rule about aid lives in the calculation, and every asker calls the
  same one: the officer, the what-if, the publishing preview, the run of every student. The shell is the
  rest: it reads a record and a rule set, calls the calculation, and shows or records what comes back. It
  decides nothing about aid. Force: the difficulty is all in rules the aid committee argues over, and two
  officers gave two answers (REQ1/DET-1, REQ1/RUL-1). Refuses: a rule in a screen or a report, and a quicker
  path for the run. Judge: the holder, at each rule change, from where the diff lands.
- **SHAPE-3** *(since v1)* *(judged)* Reasons are made with the answer, by the calculation, in the same step.
  Force: an officer reads the reasons to a family (REQ1/DET-2), and a second explanation would drift from
  the answer. Refuses: explaining a determination afterward. Judge: the holder, at every review, by
  searching for rule set values read outside the calculation.
- **SHAPE-4** *(since v1)* *(judged)* What differs between aid years is data in the rule set, which the aid
  office owns. A kind of rule is code. A year with the same kinds of rule is a new rule set and no code.
  Force: the numbers change every year (REQ1/RUL-1). Refuses: a threshold in code, and a language for
  writing kinds of rule. Judge: the holder, at each year's rollover, from the diff.
- **SHAPE-5** *(since v1)* *(judged)* This system owns determinations on record and nothing else. The student
  record is the registrar's: read here, never corrected here. A determination on record says what was
  said and on what values; the current answer is always calculated. Force: an owner already exists, and
  the record will have moved on by the appeal (REQ1/DET-3). Refuses: a local fix to a record, and showing
  a determination on record as current. Judge: the holder, at design review, from what the system writes.
- **Says no to:** the calculation taking a student ID "to save passing the record" (it would fetch); a
  rule language for officers (nobody asked); an interface around each source "in case it is swapped" (one
  source each); a balance, a queue, or an offer status (one student's answer would depend on another's).
- **Exceptions:** none in v1.

## The pain

Today the rules live in a spreadsheet one officer maintains and in the heads of four others. In February two
officers gave the same family two different grant amounts on the same day. In an appeal last spring nobody
could say why a student had been refused a work award the autumn before: the spreadsheet had since been
changed for the new year. Each July an officer retypes the thresholds, and the mistakes show up in September
as letters taken back.

## People this touches

- Students and their families, about 12,000 *(invented)*: they plan a year on the answer.
- Aid officers, 5 *(invented)*, and the director: they give the answer and defend it on appeal.
- The aid committee, which sets each year's rules, and the registrar, who owns the student record.
- Students with unusual records (independent, part time, returning): the cases most often got wrong today.

## Requirements

- **DET-1** *(since v1)* Given a student and an aid year, the system gives a determination with one line for
  each of the year's programs. On the aid office's 40 worked cases *(invented)* every line matches, to the
  dollar.
- **DET-2** *(since v1)* Every line carries its reasons: each rule that applied, the record values it read,
  and the rule set value it compared them to. An officer needs no other source to say why.
- **DET-3** *(since v1)* The same student record values and the same rule set version give identical lines and
  reasons whenever asked. Any determination put on record in the last 18 months *(invented)* can be produced
  again, line for line, after the registrar's record and the rules have both changed.
- **DET-4** *(since v1)* A determination names the aid year, the rule set version, and the time the student
  record was read. A later change to the record changes no determination on record; it shows when an
  officer asks again.
- **DET-5** *(since v1)* A line that needs a missing or impossible value says "cannot determine" and names the
  value. The other lines are still answered, except a line that reads one that cannot be determined: it says the
  same. No value is guessed.
- **DET-6** *(since v1)* An officer can alter a student's values and see the what-if determination. It is
  marked what-if on every line, leaves no record, and changes nothing the registrar holds.
- **RUL-1** *(since v1)* The aid office publishes a rule set for a new aid year without a software change,
  when the kinds of rule are unchanged. Before it is published, the system shows which worked cases would
  change, and how.
- **RUL-2** *(since v1)* A rule set with a missing value, or values that contradict each other (bands that
  overlap or leave a gap), is refused at publishing, naming the fault. It is never used.
- **RUN-1** *(since v1)* After a rule set is published, every student is determined again within 30 minutes
  *(invented)*. The officers get a list of the students whose determination differs from their last one on
  record, and of the students whose record could not be read.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| Student record | No record: refuse, and say so. A value missing: REQ1/DET-5. | The registrar cannot be reached in 5 seconds *(invented)*: refuse, and say so. Determinations on record can still be read, each under its date. | A value out of range (income below zero, more than 30 credits): REQ1/DET-5. | A believable false value cannot be detected here. The reasons show the values used (REQ1/DET-2), so the officer or family can see it. It is corrected at the registrar. |
| Rule set | None published for the year: refuse every determination for that year. | Not published by 1 July: the same. Last year's rule set is never used in its place. | Refused at publishing (REQ1/RUL-2). | A mistyped but consistent threshold: the worked cases that change are shown before publishing (REQ1/RUL-1). A surprise there is the signal. |
| Aid year asked for | Refuse. | Not applicable. | No such year: refuse. | The wrong year asked for: the determination names its year first (REQ1/DET-4). |

## Operating envelope

- **Scale:** 12,000 students and 15 programs *(invented)*; 14,000 and 20 in two years *(invented)*. Not
  designing for a second college.
- **Speed:** 95% of single determinations shown within 2 seconds *(invented)*, with 5 officers at work. A
  registrar that takes 5 seconds is in the other 5%, and is refused.
- **Recovery:** while down, officers give no new answers. Back within 1 hour *(invented, never timed)*, by the
  college's IT on-call. Determinations on record survive it (REQ1/DET-3); nothing else needs to.
- **Availability:** 99% *(invented)* of office hours per month, for the officers. Maintenance outside them.
- **Interruption:** a run of every student cut off partway is started again. Students whose record did not
  change in between get the same determination.

## Assumptions (K4s), read back to the client

- "We're assuming every rule can be decided from the student's own record and the year's rule set: nothing
  on a sibling's or a parent's record. True?" — not yet asked.
- "We're assuming a rule set, once published, is never edited; a correction is a new version. True?" — not yet
  asked.
- "We're assuming the registrar's record is right, and a wrong one is fixed there. True?" — not yet asked.

## Scope decisions

- A determination says what a student qualifies for. Offering, accepting, and paying aid stay where they are
  today — a different pain, with money moving under it.
- An appeal is answered by producing the determination again and reading out its reasons. An officer does
  not override a line here; a wrong value is fixed at the registrar, a wrong rule in a new rule set.

## Non-goals

- Not sharing out a limited fund among students who qualify — that answer depends on who asked first, which
  the record and the rule set do not say.
- Not letting officers write new kinds of rule — the committee adds a few a year, and each is argued first.

## Not yet answered

- How long must a determination on record, with the income values it read, be kept, and who may see them? — the director with
  the college's counsel, before any real record is read.
- May a student see their own what-if? — the director, by the first demo.
- Who agrees a worked case is right when two officers differ? — the director, before the cases are written.
