# Requirements — v1: observation ingest for a volunteer bird survey

An invented exemplar. Nothing was built or measured, and every number is *(invented)*.

Client: the survey's coordinator · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

| Term | Meaning |
| ---- | ------- |
| Row | One line of a submission, as the source app wrote it. |
| Observation | One volunteer's record of one species at one site and time, with a count. Known by its submission and row. |
| Submission | One file of observations, sent by a volunteer from one source app. Kept as received. |
| Source app | A phone or web app volunteers use to record observations. Each has its own file format. |
| Taxonomy | The national records committee's list of species, with codes and accepted names. It has versions. |
| Method | The survey's written procedure for a season: the steps applied to every observation, in order. It has versions. |
| Step | One named part of the method, such as "match the species to the taxonomy" or "check the count". |
| Rejected | A verdict on one observation: it cannot be used. It carries a reason. A file, a version, or a decision that is not taken at all is *refused*. |
| Duplicate | A second row for the same sighting. It is merged into the first, not published twice. A submission received twice is not this (REQ1/ING-3). |
| Flag | A step's mark that a reviewer must look before the observation is published. |
| Review decision | A reviewer's accept or decline on a flagged observation, with every value of it the reviewer was shown. A declined observation is rejected, with the reviewer's reason. |
| Trail | For one observation, what each step of the method did to it, and why. |
| Published set | The season's observations that passed the method, as researchers download them. |
| Release | One published set, with the method version, taxonomy version, and date it was made under. |
| Method committee | The four people *(invented)* who decide the method. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* Researchers can use a season's observations knowing exactly what was
  done to each one, and the survey can change its method without losing that. Judge: the chair of the method
  committee, on 40 published observations *(invented)* drawn at random with their trails, at each season's
  close. Veto: a published observation whose trail nobody on the committee can follow.

## Fundamental shape

Pipes and filters. A filter here is one step of the method, as one piece of code, so a step can be added,
dropped, or moved without editing another. A pipe is the hand-off of the season's observations, in one
common form, from a step to the next, so no step cares which one came before. Held by: the survey's
volunteer architect. The holder proposes a change; the client makes it, in a new version.

- **SHAPE-1** *(since v1)* *(judged)* Each step of the method is one stage, and a stage knows no other stage.
  It takes observations and gives observations. It does not import, name, or ask about any other stage.
  Force: the committee adds, removes, and reorders steps every season (REQ1/MET-2). Judge: the holder, at
  every review, from each stage's imports.
- **SHAPE-2** *(since v1)* *(judged)* One common form of an observation is the only thing that passes between
  stages. A source app's own format is read once, before the first step, and appears nowhere after. Force:
  four apps today and more coming (REQ1/ING-1); a step must not care which app sent a row. Judge: the
  holder, when an app is added, from where the diff lands.
- **SHAPE-3** *(since v1)* *(judged)* The order of steps is stated once, in the method version, which the
  method committee owns. No stage chooses what runs next, and none is skipped for some observations. Force:
  a reorder must take effect the day it is decided (REQ1/MET-2), and be previewed first (REQ1/MET-3). Judge:
  the holder, at each method change, from the diff: a reorder touches the method version and no stage.
- **SHAPE-4** *(since v1)* *(judged)* The published set is derived. It is what the method version gives when
  run over the kept submissions, the taxonomy version, and the review decisions. This system owns the
  submissions as received and keeps the reviewers' decisions. The taxonomy is the national committee's:
  read, never corrected. Awaiting review is a result of a run, and a decision is an input to the next: no
  run waits for a person. Force: the same inputs must give the same release (REQ1/MET-4). Judge: the holder,
  at design review, from what the system writes.
- **SHAPE-5** *(since v1)* *(judged)* A stage that changes, flags, merges, or rejects an observation writes
  the trail entry in the same act. Nothing explains an observation afterward. Force: volunteers and
  researchers ask what was done and why (REQ1/MET-1). Judge: the holder, at every review, from each stage's
  contract.
- **Says no to:** a stage that asks whether another has run ("skip the range check on merged rows"); one
  combined stage because two steps are faster together; a special case for one app in a later step; a
  branch in the method (it is a list); mending a published observation by hand; a stage that reads the
  published set, a clock, or the network; a rule about observations in a reader or in publishing; a queue
  and a separate service per stage (one machine does a season in an hour).
- **Exceptions:** finding duplicates and judging what is unusual compare observations with each other, so a
  pipe carries the whole season's set, not one row, though most stages could work a row at a time. The
  readers, one per source app, are chosen by the submission's app and not by the method's order.

## The pain

Today a volunteer admin runs one long script by hand each week. The method committee changed the method
three times last season *(invented)*. Each change meant editing the script in several places, and after the
second one the duplicate check ran on species names that had not yet been matched to the taxonomy. About
1,900 sightings *(invented)* were published twice before a researcher noticed. Nobody could say which
earlier downloads were affected. Volunteers whose rows were dropped were told nothing, and a new app's
files waited two months for someone to fit them into the script.

## People this touches

- Volunteers, about 400 *(invented)*: they want to know their observations counted, or why not.
- Reviewers, 6 *(invented)*: experienced birders who accept or refuse flagged observations.
- The method committee, 4 *(invented)*: they decide the steps and answer for them.
- Researchers who download the published set, about 30 a season *(invented)*: they are not in the room.
- The coordinator and one volunteer admin, who run the system.
- The national records committee, which owns the taxonomy and does not know this system exists.

## Requirements

- **ING-1** *(since v1)* A submission from any of the 4 supported source apps *(invented)* is accepted. In
  any release, every row received is exactly one of: published, awaiting review, merged as a duplicate, or
  rejected with a reason. The four counts add up to the rows received.
- **ING-2** *(since v1)* Within 15 minutes *(invented)* of sending a submission, the volunteer can see those
  four counts for its rows and the reason for each rejected row, as they stand then. The receipt says that
  a later submission or release can change them.
- **ING-3** *(since v1)* A submission received twice, the same file from the same app, is counted once.
- **ING-4** *(since v1)* Every published observation names its species by the taxonomy's code and accepted
  name, and names the taxonomy version. The name as the volunteer wrote it is kept beside it.
- **ING-5** *(since v1)* Two rows for the same sighting (same observer, species, and site, within 10 minutes
  *(invented)* by the times the volunteer logged) are published once, and the published observation names
  both submissions.
- **REV-1** *(since v1)* A flagged observation is not published until a reviewer accepts it. The decision
  stays with the observation under later method and taxonomy versions. If a later version changes any value
  the reviewer was shown, the observation is flagged again and says which value changed.
- **MET-1** *(since v1)* Every observation, published or not, has a trail: the method version, and for each
  step, whether it left the observation alone, changed it (from what, to what), flagged it, merged it, or
  rejected it, and why.
- **MET-2** *(since v1)* The method committee can remove a step or change the order of steps by issuing a
  new method version. The coordinator can put it in use the same day, after the preview (REQ1/MET-3), or
  hold it back; nobody else alters it. A new kind of step can be in use within 5 working days *(invented)*
  of being decided.
- **MET-3** *(since v1)* Before a method or taxonomy version is put in use, the coordinator sees which of the
  season's observations would change (newly published, withdrawn, flagged, or altered) and which step is
  responsible for each.
- **MET-4** *(since v1)* Each night in season, and when a method or taxonomy version is put in use, the whole
  season is published again within 1 hour *(invented)*, under one method version and one taxonomy version,
  as a new release that lists what was withdrawn. The same submissions,
  method version, taxonomy version, and review decisions give the identical release whenever asked.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| Submission | Nothing happens. A volunteer who has sent nothing for 30 days *(invented)* in season appears on the coordinator's list. | Accepted until the season closes, by the time it was received, which is kept with it. After that it is refused, and the volunteer is told. | A file that cannot be read is refused whole, naming the first fault. A bad row is rejected with its reason (REQ1/ING-1); the other rows go on. | A believable false sighting cannot be detected here. An unusual one is flagged for a reviewer (REQ1/REV-1). The trail shows what was claimed. |
| Taxonomy version | None in use: nothing is published. | A new version waits until the coordinator has seen the preview (REQ1/MET-3). The release names the version it used. | A version with a duplicate code or a missing name is refused, naming the fault. | A code that quietly changed meaning: the preview shows the observations that move. A surprise there is the signal. |
| Method version | None in use: nothing is published. | The method in use stays in use. | A version that names an unknown step, or puts a step ahead of one it depends on (duplicates before species are matched), is refused, naming the step. | A reorder that runs but gives a worse result: the preview shows what changes and by which step (REQ1/MET-3). |
| Review decision | The observation stays awaiting review. One waiting more than 14 days *(invented)* appears on the coordinator's list. | Same. | A decision on an observation that does not exist is refused. | A reviewer accepts in error: a second reviewer can reverse it. Both decisions are kept, and both are in the trail. |

## Operating envelope

- **Scale:** 400 volunteers, 60,000 observations a season, 4 source apps, 9 steps *(all invented)*. In two
  years: 800, 150,000, 6, and 15 *(invented)*. Not designing for a second survey or a national feed.
- **Speed:** REQ1/ING-2 and REQ1/MET-4, at the season's peak of 3,000 observations a day *(invented)*.
- **Recovery:** while down, a send fails where the volunteer can see it, and they send again later. Nothing
  already received is lost. Back within one working day
  *(invented, never timed)*, by the volunteer admin. The last release stays downloadable.
- **Availability:** 95% of days in the season *(invented)*, for volunteers. No promise out of season.
- **Interruption:** publishing cut off partway publishes nothing. The previous release stays the current one.

## Assumptions (K4s), read back to the client

- "We're assuming every step can be decided from the season's observations, the taxonomy, and the review
  decisions, and never needs a person to answer partway through: a reviewer answers between one release
  and the next. True?" — not yet asked.
- "We're assuming researchers accept that an observation can be withdrawn by a later release, as long as the
  release says so. True?" — not yet asked.
- "We're assuming a submission is never edited after it is received. True?" — not yet asked.

## Scope decisions

- A method change publishes the whole season again, not only new submissions — a release under two methods
  is what hurt last season.
- Reviewers accept or refuse; they do not edit an observation — an edited record is no longer the
  volunteer's.

## Non-goals

- Not alerting anyone to a rare sighting as it arrives — the survey counts a season; alerts are another
  group's job.
- Not recording observations — the source apps do that.
- Not correcting the taxonomy — a fault in it is reported to the national records committee.
- Not letting the method committee write new kinds of step themselves — there are a few a year, and each is
  argued first.

## Not yet answered

- May the published set show an observer's name, or the exact site of a sensitive nesting species? — the
  survey's board with the national records committee, before any real submission is read.
- How does a volunteer correct a submission already sent: a replacement, or a note to a reviewer? — the
  coordinator, by the first demo.
- How long are submissions and old releases kept? A limit ends REQ1/MET-4 for the seasons it reaches. — the
  survey's board, before the first season closes.
