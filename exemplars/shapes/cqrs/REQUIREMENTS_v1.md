# Requirements — v1: a regional transit agency's timetable

An invented exemplar. Nothing was built or measured, and every number is *(invented)*.

Client: the agency's head of service planning · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

| Term | Meaning |
| ---- | ------- |
| Stop | A place where riders board or leave a vehicle. |
| Route | A named line that serves a fixed sequence of stops. |
| Run | One vehicle's scheduled pass along a route, start to end. Planners edit runs. |
| Stop time | The time a run is scheduled to leave one stop. |
| Service day | The agency's day, from 03:00 to 03:00 local time *(invented)*, so a run after midnight belongs to the evening before. |
| Timetable | Every route, run, and stop time, with the service days each run operates. |
| Planner | A member of the planning office who changes the timetable. |
| Draft | A planner's timetable in progress. Riders never see it. |
| Publication | A whole timetable a planner has published, numbered, with its effective day. It never changes afterward. |
| Effective day | The first service day whose questions a publication answers. |
| Departure | What a rider is told: a route leaves this stop at this time. |
| Journey | A rider's way from one stop to another: one or more departures, with transfers. Riders ask for journeys, never runs. |
| Rider | Anyone asking for departures or journeys, in person or through an app. |
| App | Software outside the agency that asks on a rider's behalf. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* A rider who asks gets the departure the agency actually scheduled, at
  once, and a planner can change the timetable without fear of what riders see meanwhile. Judge: the head of
  service planning, on the first weekday after each publication's effective day, from the complaints log and
  20 answers *(invented)* checked by hand. Veto: a rider sent to a departure no publication contains.

## Fundamental shape

Separate read and write models (CQRS). Held by: the team's architect. The holder proposes a change; the
client makes it, in a new version.

Two words used below. The **editing side** is where the timetable is changed. The **answering side** is where
riders are answered.

- **SHAPE-1** *(since v1)* *(judged)* There are two models of the timetable, each for one job. The write model
  is the timetable as planners think of it, by route and run; it exists to be changed correctly. The read
  model is the same facts arranged by the questions riders ask, by stop and time; it exists to be answered
  from, and is never edited. Force: riders' questions are shaped nothing like what planners edit
  (REQ1/QRY-1, REQ1/QRY-2, The pain), and outnumber edits about a hundred thousand to one (Operating
  envelope). Judge: the holder, at design review, from the glossary and from which side owns each word.
- **SHAPE-2** *(since v1)* *(judged)* The planning office owns the timetable, and it changes through one door:
  a draft, checked whole, published by a planner. Every rule about what a valid timetable is lives on the
  editing side. Force: a wrong stop time strands people, so changes are few and careful (REQ1/PLN-2). Judge:
  the holder, at each new validation rule, from where the diff lands.
- **SHAPE-3** *(since v1)* *(judged)* The publication is the only thing that crosses. The answering side reads
  publications and nothing else of the editing side; the editing side knows nothing of how riders are
  answered. Force: riders must be answered while editing is down, and a publish must not slow them
  (REQ1/QRY-4). Judge: the holder, at every review, from each side's imports.
- **SHAPE-4** *(since v1)* *(judged)* The read model is a copy and says so. It can be thrown away and rebuilt
  from a publication, and every answer names the publication it came from. Force: riders may be answered
  from the earlier publication for 10 minutes, but never from a mixture (REQ1/PUB-1, REQ1/PUB-2). Judge: the holder, before
  each release, by asking what is lost if the read model is deleted. The right answer is time.
- **SHAPE-5** *(since v1)* *(judged)* A new kind of question is a new arrangement on the answering side, built
  from the publication. It changes nothing a planner edits. Force: apps ask for about 6 new kinds of question a year; what a
  planner edits has changed twice in ten years (Operating envelope). Judge: the holder, at each new question, from where the diff
  lands.
- **Says no to:** answering riders from the write model "because it is the truth"; a quick fix typed
  straight into the read model on a bad morning; anything the answering side writes back or keeps about a
  rider; a validation rule on the answering side; keeping every edit
  as a history (only publications are kept, REQ1/PLN-4); a read model per planner screen (eight planners read
  their own model well enough); live delays written into the timetable (a non-goal).
- **Exceptions:** a planner's count of what a draft would change (REQ1/PLN-3) is computed on the editing
  side, from the draft and the publication it would replace. It answers no rider.

## The pain

Today planners and riders share one schedule system. Planners edit the live timetable, so a rider can be
shown a route half changed. On the first morning of the autumn timetable, rider traffic made the planners'
screens too slow to fix a wrong stop time, and the wrong time was shown for three hours. The duty supervisor
got the calls. App developers ask for departures by stop and get a route-by-route export they must
rearrange themselves, and some do it wrong.

## People this touches

- Riders, about 250,000 a weekday *(invented)*: they stand at a stop on the strength of an answer.
- Riders without a phone, who read screens at stops fed by the same answers, and printed boards that carry
  their publication's number.
- Planners, 8 *(invented)*: they change the timetable and answer for it.
- App developers outside the agency, about 15 apps *(invented)*.
- Drivers and duty supervisors: they hear first when an answer was wrong.

## Requirements

- **PLN-1** *(since v1)* A planner changes a draft as often as they like. No rider answer changes until the
  draft is published and its effective day arrives.
- **PLN-2** *(since v1)* Publishing refuses a draft with a fault and names each one: a stop time earlier than
  the one before it on the same run, a stop not on the run's route, a run with no service days, a route with
  no runs. On the planning office's 30 faulty drafts *(invented)* every one is refused.
- **PLN-3** *(since v1)* Before publishing, the planner sees how many departures the draft adds, removes, and
  moves, by route, against the publication it would replace on its effective day.
- **PLN-4** *(since v1)* Any publication of the last 2 years *(invented)* can be published again, its content
  unchanged, with a new number and effective day. It is checked like a draft; one that today's rules refuse
  (REQ1/PLN-2) is refused. Older publications may be removed.
- **PUB-1** *(since v1)* Within 10 minutes *(invented)* of publishing, the planner is told the publication is
  ready for riders, or that it failed and why. A failed publication never answers a rider; the earlier ones
  keep answering. A question about a time is answered from the ready publication with the latest effective
  day not after that time's service day; of two with the same effective day, the later published. This
  holds for times up to 60 days ahead. A change of publication, at 03:00 or when a late one becomes ready,
  is seen by every rider within 1 minute *(invented)*.
- **PUB-2** *(since v1)* Every answer comes from exactly one publication, and names its number and effective
  day. No answer mixes two. A journey is answered whole from the publication of the service day it starts
  in.
- **QRY-1** *(since v1)* Given a stop and a time, a rider gets the next departures from that stop, in time
  order, each with its route. On 200 questions *(invented)* that planners answered by hand from a fixed test
  publication, every answer matches.
- **QRY-2** *(since v1)* Given two stops and a time, a rider gets up to 3 journeys *(invented)* leaving after
  that time, each with at most 2 transfers *(invented)*, or is told there is none.
- **QRY-3** *(since v1)* At 2,000 questions a second, nine departure questions to each journey question
  *(invented)*, 95% of departure answers arrive within
  200 ms and 95% of journey answers within 1 second *(invented)*.
- **QRY-4** *(since v1)* Riders are answered within REQ1/QRY-3 while planners cannot edit, and while a planner
  is publishing. Planners can edit and publish while riders cannot be answered.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| Planner's draft | Nothing to publish: riders keep the current publication. | Published after its effective day began: it answers from the moment it is ready (REQ1/PUB-1). | Refused at publishing, each fault named (REQ1/PLN-2). | Valid but mistaken, such as a run typed an hour late: the count of moved departures shows it before publishing (REQ1/PLN-3). If missed, an earlier publication is published again (REQ1/PLN-4). |
| A publication, on its way to riders | Never ready: after 10 minutes the planner is told it failed. The earlier one answers. | Same. | Does not match what was published: it fails, and never answers. | Ready but answering differently from what was published: before it answers a rider, a sample of its answers is compared with answers read straight from the publication, run by run. A mismatch fails it. |
| Rider's question | No stop or no time: refused, saying which. | Not applicable. | Unknown stop: refused. A time more than 60 days ahead *(invented)*: refused. | An app asking far more than a rider would: limited per app, by the name the agency issued it, and told so. Callers with no name share one limit. Other riders stay within REQ1/QRY-3. |
| The time of day | No clock: no answer is given, and it counts against availability. | Not applicable. | Off by minutes at 03:00: an answer may come from the earlier publication for longer than REQ1/PUB-1 allows. It names the publication and day (REQ1/PUB-2), so it can be seen. | Same as wrong. |

## Operating envelope

- **Scale:** 400 routes, 6,000 stops, 1.2 million stop times in a publication *(invented)*. About 20
  publications a year and a few hundred draft edits a day. About 6 new kinds of question a year; what a
  planner edits changed twice in ten years. 300 questions a second on a normal day, 2,000 at
  a storm-morning peak; 4,000 in two years *(all invented)*. Not designing for a second agency.
- **Speed:** REQ1/QRY-3. Planners' screens: 95% within 2 seconds *(invented)*.
- **Recovery:** while riders cannot be answered, stops show printed times. Back within 15 minutes
  *(invented, never timed)*, by the agency's on-call. A lost draft costs a planner's day; a publication is
  never lost within its 2 years.
- **Availability:** riders, 99.9% of each month. Planners, 99% of office hours *(both invented)*.
- **Interruption:** a publish cut off at any instant leaves the earlier publication answering, whole.

## Assumptions (K4s), read back to the client

- "We're assuming a rider may be answered from a publication up to 10 minutes after a newer one was
  published for today. True?" — not yet asked.
- "We're assuming a publication is a whole timetable, never a patch to one. True?" — not yet asked.
- "We're assuming one time zone, and that 03:00 is the quietest moment of the service day. True?" — not yet
  asked.

## Scope decisions

- A publication may be effective today — a same-day fix is needed a few times a year, and 10 minutes is
  soon enough.
- Nothing is kept about riders. Questions are counted per app, not per person — the safest record is one
  never kept (SE1/R8).

## Non-goals

- Not showing live delays or vehicle positions — they change by the second and no planner publishes them.
- Not fares, tickets, or rider accounts — a different pain, with money and data about people under it.
- Not assigning vehicles or drivers to runs — the planning office does that elsewhere.

## Not yet answered

- Must each publication also be offered to apps as one whole download in a public format? — the agency's
  data officer, before the first app is told an address. That format would be a promise to outsiders.
- Is a detour for one day a publication, or something lighter? — the head of service planning, by the second
  demo.
