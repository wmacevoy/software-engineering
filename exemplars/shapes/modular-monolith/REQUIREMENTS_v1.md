# Requirements — v1

An invented exemplar: Fernhill Veterinary Clinic. Nothing is built or measured; every name, number
and answer is *(invented)*.

Client: Marta Lindqvist, practice manager · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

| Term | Area | Meaning |
| ---- | ---- | ------- |
| Area | all | Front desk, clinical or accounts: a group of staff with its own work and words. |
| Client | front desk | The person who books and whom we contact. |
| Booked animal | front desk | The name and species given at booking. |
| Appointment | front desk | A reserved time with a vet for a booked animal. |
| Patient | clinical | An animal with a medical record. A vet matches a booked animal to one, or opens a new record, on starting a consultation. |
| Consultation | clinical | One examination by a vet: notes and treatments. Once signed, only amended. |
| Treatment | clinical | Something done or dispensed in a consultation. |
| Account holder | accounts | Who owes for care. Often the client, not always. The bookkeeper names one for each client. |
| Fee list | accounts | The price of each treatment. |
| Invoice | accounts | One charge per treatment of one consultation, issued to one account holder. |
| Handover | all | What one area tells another: *arrival*, *arrival withdrawn*, *consultation signed*, *consultation amended*. |
| Visit | none | Staff say it for an appointment, a consultation or an invoice. Never used alone here. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* Each group of staff does its own work in its own words, and
  no care goes unrecorded or unbilled because a change for one desk broke another. Judge: the
  practice manager, at the monthly staff meeting. Veto: a change for one area that altered another's
  figures or screens.

## Fundamental shape

Held by: Ines Okafor, lead developer. The holder proposes a change; the client makes it, in a new version.

- **SHAPE-1** *(since v1)* *(judged)* The system is three areas, matching the three groups of
  staff. Every glossary term belongs to one area, and each area's part uses only its own terms and
  the handovers. *Force:* "visit", "patient" and "client" change meaning between desks (Glossary;
  The pain). *Judged from:* the glossary's Area column and the nouns in each part. Judge: the
  holder, when a change adds a noun.
- **SHAPE-2** *(since v1)* *(judged)* One area owns each fact and alone changes it. Another area
  asks the owner or hears a handover; it never reads or writes the owner's stored state. *Force:* a
  change at one desk must not be able to alter another's work (REQ1/MR-1, REQ1/MR-2, REQ1/BL-2).
  *Judged from:* each part's imports, and where a diff lands. Judge: the holder, at every review; a
  check may veto.
- **SHAPE-3** *(since v1)* *(judged)* What crosses a border is a named handover carrying
  identifiers and the few facts the receiver needs, never the sender's record. *Force:* notes stay
  in clinical (REQ1/MR-2); the account holder is not the client (REQ1/BL-3). *Judged from:* the
  glossary names every handover. Judge: the holder, when one is added or gains a field.
- **SHAPE-4** *(since v1)* *(judged)* It is one program: released, run and restored as one, by one
  team. An owner's change and its handover are recorded together or not at all. *Force:* one site,
  three part-time developers, nobody on call, and a restore that brings every area back to the
  same moment (Operating envelope); no signed consultation may lose its invoice (REQ1/BL-1).
  Nothing asks for areas that release, scale or fail apart. *Judged from:*
  the count of things to start and restore: one. Judge: the client and the holder, at each release.
- **Says no to:**
  - One shared "visit" record, or a "common" part holding client and patient for everyone. It is today's pain.
  - A report that reads every area's stored state directly. All storage becomes a promise to the report.
  - A separately released service per area. It buys independence nobody asked for, and a handover can be lost.
  - Accounts reading consultation notes "only for the description line".
- **Exceptions:** Staff sign-in is shared by all areas: the same people stand at every desk.

## The pain

The clinic runs one program bought in 2014 and altered since. Everything hangs on one "visit"
record. When the front desk asked for a "no-show" status, the bookkeeper's month-end report counted
61 *(invented)* no-shows as unbilled, and she spent two days checking. When a rescue charity's
foster carer changed her phone number, the charity's invoices went to the carer. Vets' notes show
on the front-desk screen, facing the waiting room. The practice manager gets the call: "Every time
we fix one desk, another breaks."

## People this touches

Front-desk staff (3). Vets (4), nurses (3), and locum vets who work a week and leave. The
bookkeeper, part time. The practice manager. Clients, and account holders who are not clients: a
rescue charity, an owner's relative. The veterinary board's inspector. Three part-time developers,
one team.

## Requirements

All numbers are *(invented)*.

- **FD-1** *(since v1)* Front desk books an appointment in under 60 s from a client's name and a
  booked animal's name and species. No medical record is needed. An appointment is 20 minutes,
  and no vet has two that overlap. A walk-in is booked the same way on arrival: no consultation
  starts without an appointment.
- **FD-2** *(since v1)* A booked animal marked arrived appears on its vet's list within 5 s.
- **MR-1** *(since v1)* A signed consultation cannot be changed by anyone. An amendment is added
  with author and time, and both are shown.
- **MR-2** *(since v1)* Only a vet's sign-in can write to a medical record. A front-desk or
  accounts sign-in can display no consultation notes.
- **BL-1** *(since v1)* Every signed consultation has exactly one invoice draft within 10 s of
  signing. The bookkeeper's daily report lists signed consultations without one; it is normally
  empty.
- **BL-2** *(since v1)* An issued invoice does not change when the fee list, the client's details
  or the medical record change later. Only a credit note corrects it.
- **BL-3** *(since v1)* An invoice goes to the account holder the bookkeeper named for the client.
  Until she names one, the draft shows "no account holder" and cannot be issued. Changing a
  client's details changes no account holder, and the reverse.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| Booking details, by phone | No booking without name, species, contact. | Slot gone: the next is offered. | Front desk corrects them. Existing consultations and invoices do not change. | The same person under two names: two clients. Front desk corrects either; nothing merges them. |
| Arrival mark | 15 min past the start: shown "not arrived". The vet may start anyway. | The list shows the time marked. | Front desk withdraws it. If a consultation has started, the vet sees that and decides. | Nobody there: the vet tells front desk, who withdraws it. No consultation, so no invoice. |
| Consultation signature | Unsigned at closing: listed for the vet and the practice manager. No invoice. | Signed next day: the invoice carries the signing date. | Amended. The bookkeeper is shown a proposed credit note or charge; nothing is applied silently. | Signed with no treatments: an empty draft, flagged to the bookkeeper. |
| Fee list | No price: the charge shows "unpriced" and the invoice cannot be issued. | A new price applies only to consultations signed after it. | Credit note. | A price of 0 is charged, and listed in the bookkeeper's daily report. |

## Operating envelope

- **Scale:** one site, 12 staff, 60 appointments a day, 9,000 patients. Not designed for several
  clinics or public traffic.
- **Speed:** 95% of screens in under 1 s with 12 staff signed in.
- **Recovery:** while down, front desk works from the morning's printed list. The practice manager
  restores everything with one command in under 30 minutes, to be timed. Every area comes back
  as it was at the same moment. At most 15 minutes of entries are lost, and staff enter them again
  from the day's paper.
- **Availability:** 07:00 to 19:00 on opening days, at most 2 unplanned hours down a month, for staff.
- **Interruption:** power cut at any instant: after restart every signed consultation has its
  invoice draft within 10 s, and no unsigned one has any.

## Assumptions (K4s), read back to the client

- "We're assuming each consultation is billed to exactly one account holder. True?" — Yes, for now. 2026-11-04
- "We're assuming the three developers stay one team and release together. True?" — Yes. 2026-11-04
- "We're assuming all staff work in the building. True?" — Yes. 2026-11-04

## Scope decisions

- Card payments stay on the existing terminal; the bookkeeper records each by hand — it keeps the
  card company's rules out.
- Clients and account holders are never merged automatically — a wrong merge sent invoices to the
  wrong person.

## Non-goals

- Not building online booking by clients — the front desk wants the phone call.
- Not building pharmacy stock control — a separate ledger works.
- Not building insurance claims or laboratory connections — paper works at this size.

## Not yet answered

- How long must a medical record be kept, and who says? — the practice manager, from the veterinary board, by 2026-12-01.
- May a treatment's name appear on an invoice to an account holder who is not the owner? We assume yes, and notes never. — the senior vet, by 2026-11-25.
- May a nurse write to a medical record? — the senior vet, by 2026-11-25.
- Will a second site open within two years? — the practice owner, by 2027-01-15.
