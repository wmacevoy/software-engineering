# Requirements — v1: outage notifier for a water utility

An invented exemplar. Nothing was built or measured, and every number is *(invented)*.

Client: the utility's operations manager · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

| Term | Meaning |
| ---- | ------- |
| Outage | Water off, or unsafe to drink, at a set of service addresses for a time. A dispatcher declares it, and dispatch gives it an identifier. |
| Suspected outage | An outage the telemetry feed reports and no dispatcher has declared. |
| Planned outage | An outage scheduled ahead for maintenance. |
| Contact | A person or organization at a service address, with an identifier and channels in an order, all held by the customer record. |
| Critical customer | A contact flagged as harmed by losing water: a dialysis patient, a clinic, a care home. |
| Asker | Whatever asks who must be told: the dispatcher's screen, the telemetry feed, the nightly run. |
| Recipient list | The answer: each contact to tell, by which channel, and no earlier than when. |
| Channel | Text message, email, or phone call. |
| Carrier | An outside company that delivers notices on one channel. |
| Attempt | One try at delivering one outage's notice to one contact on one channel. |
| Confirmed | Said of an attempt only: the carrier reports the notice reached the device, or the call was answered and a key pressed. "Accepted" and voicemail are not confirmed. |
| Quiet hours | 21:00 to 07:00 local time. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* Everyone who must know about a water outage is told in time to act, and
  the utility can show who was told. Judge: the operations manager, on the quarter's real outages, at the
  quarterly review. Veto: a critical customer neither told nor put on the dispatcher's list.

## Fundamental shape

Hexagonal (ports and adapters). Held by: the team's architect. The holder proposes a change; the client makes
it, in a new version.

- **SHAPE-1** *(since v1)* *(judged)* The recipient list is decided in one place, whoever asks. A change to who
  must be told is one diff there, and no asker changes. Force: three askers must agree (REQ1/DEC-1), and the
  rules are argued over (REQ1/DEC-2, REQ1/DEC-3). Judge: the holder, at each rule change, from where the diff
  lands.
- **SHAPE-2** *(since v1)* *(judged)* The decision does not know who asked or who delivers. It takes values,
  returns values, and imports no asker, carrier, store, or clock. Force: carriers change, and a swap must be
  shown to change no recipient list (REQ1/CAR-1). Judge: the holder, at every review, from the imports.
- **SHAPE-3** *(since v1)* *(judged)* A port is a request the decision states in glossary words: "send this
  notice", "contacts at these addresses". An adapter is the one place an outside system's words are
  translated into ours; a carrier's status codes appear there and nowhere else. Force: those models are
  theirs and change without asking, and "confirmed" must mean one thing on every channel (REQ1/NOT-2). Judge:
  the holder, at every review, by searching for outside words outside their adapter.
- **SHAPE-4** *(since v1)* *(judged)* The notifier owns its record of attempts and nothing else. Outages belong
  to dispatch and contacts to the customer record; both are read here, never corrected here. Force: two
  owners already exist, and a second copy would disagree with them. Judge: the holder, at design review, from
  what the notifier writes.
- **Says no to:** the dispatcher's screen calling the text carrier directly "for urgent ones" (a second
  decision); a carrier's own audience picker choosing recipients (the rule leaves with the carrier); a
  general plug-in scheme for channels nobody asked for; fixing a wrong phone number here.
- **Exceptions:** none in v1.

## The pain

In March a main broke at 02:10. The dispatcher phoned critical customers from a printed list four months
old. A home dialysis patient was not on it and called the emergency line at 06:30. The same week, the nightly
notice for a planned outage went to 300 addresses the dispatcher's map did not show as affected: the nightly
job and the screen each had their own copy of the rule. The text carrier's contract ends in 2027, and the
last change of carrier took three months. *(All invented.)*

## People this touches

Dispatchers on night shift. Customers at affected addresses, including those with no mobile phone or email.
Critical customers and their carers. The operations manager, who answers to the regulator. Customer service
staff, who take the calls when a notice is wrong. Not in the room: tenants whose landlord is the only contact.

## Requirements

- **DEC-1** *(since v1)* For the same outage and the same contacts, every asker gets the same recipient list.
- **DEC-2** *(since v1)* Every critical customer at an affected address is on the recipient list of every
  outage, by phone call first, at any hour.
- **DEC-3** *(since v1)* In quiet hours, notices of a planned outage wait until 07:00, except to critical
  customers. No other notice waits.
- **NOT-1** *(since v1)* When a dispatcher declares an outage, a first attempt is made for every recipient
  within 10 minutes *(invented)*, for up to 5,000 recipients *(invented)*.
- **NOT-2** *(since v1)* An attempt not confirmed within 15 minutes *(invented)* is followed by one on the
  contact's next channel. A contact with no channel left is shown as not reached. A critical customer with no
  attempt confirmed is on the dispatcher's list to phone within 30 minutes *(invented)* of the first.
- **NOT-3** *(since v1)* No contact gets a second notice on one channel for one outage identifier, however
  many times the outage is reported.
- **NOT-4** *(since v1)* For a suspected outage no notice is sent. The dispatcher sees the size of the
  recipient list and its critical customers within 1 minute *(invented)*.
- **LOG-1** *(since v1)* For any outage in the last 3 years *(invented)*, staff can show within 1 minute
  *(invented)* each recipient by contact identifier, each attempt, its channel and time, and whether it was
  confirmed.
- **CAR-1** *(since v1)* Replacing a channel's carrier takes at most 5 working days *(invented)*, and the
  recipient lists for 20 recorded outages *(invented)*, replayed against made-up contacts, are identical
  before and after.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| Outage report | No notice; dispatch owns detection. | Notices go late; report time is kept beside outage start. | No addresses, or an end before its start: refused, with the reason. | A repeat of an identifier: answered once (REQ1/NOT-3). |
| Telemetry signal | No suspected outage; the screen shows the feed's age. | Over 5 minutes *(invented)* old: shown with its age. | Unknown address: shown, no list. | A stuck sensor: only a suspected outage (REQ1/NOT-4). |
| Contacts | Contacts under 24 hours *(invented)* old are used, with their age shown; older, nothing is sent and the dispatcher is told. | As absent. | A number that cannot be dialed: next channel; a critical customer with no phone goes straight to the dispatcher's list. | A number that changed hands: not detectable here. |
| Carrier's report | None in 15 minutes: not confirmed (REQ1/NOT-2). | Recorded; no further attempts. | Names an attempt we never made: recorded, ignored. | Confirms what never arrived: within a day *(invented)* the dispatcher sees that channel as suspect. |

## Operating envelope

- **Scale:** 60,000 service addresses, 80,000 in two years; the largest outage reaches 5,000 contacts
  *(all invented)*. A larger outage is told by public broadcast, which the communications office owns.
- **Speed:** REQ1/NOT-1 and REQ1/NOT-4 at the largest outage.
- **Recovery:** while down, dispatchers phone critical customers from a list the nightly run prints, so it is
  the same decision on paper; yesterday's is shredded. The on-call engineer has it back within 15 minutes
  *(invented)*; real only when timed. No recorded attempt is lost.
- **Availability:** down at most 1 hour a month *(invented)*, for customers in an outage.

## Assumptions (K4s), read back to the client

- "We're assuming the customer record's critical flag is correct and current. True?" — not yet asked
- "We're assuming a dispatcher is always on shift to declare a suspected outage. True?" — not yet asked

## Scope decisions

- Telemetry alone never sends a notice — a stuck sensor at 03:00 would wake a neighbourhood.
- Names, numbers, and addresses of contacts are read when deciding and not kept beyond 24 hours; the 3-year
  record holds the contact's identifier and the channel — the safest copy of a phone number is the one not
  made.

## Non-goals

- Not building a way to edit contacts or the critical flag — the customer record owns them.
- Not building outage detection or crew dispatch — dispatch owns them.
- Not building two-way replies from customers — nobody is staffed to read them.

## Not yet answered

- Does the regulator's rule on unsafe water set a deadline shorter than REQ1/NOT-1? — operations manager,
  before the first demo.
- May a tenant register as a contact at a landlord's address? — customer service lead, by the second
  iteration.
- A planned outage that starts before 07:00: when are its notices sent? — operations manager, before the
  first demo.
