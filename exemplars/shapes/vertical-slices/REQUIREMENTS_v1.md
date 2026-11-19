# Requirements — v1: resident services site for a small town

An invented exemplar. Nothing was built or measured, and every number is *(invented)*.

Client: the town clerk · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

| Term | Meaning |
| ---- | ------- |
| Resident | Anyone using the site. No account; a resident is known only by the reference they type. |
| Service | One thing a resident can do on the site, asked for and owned by one department. |
| Department | Public works, the municipal court, parks, or the clerk's office. Each owns its service's rules. |
| Record system | The system a department already keeps its records in. It stays the record. |
| Reference | The number a resident gets or types for one matter: a report number, ticket number, reservation number, licence number. Each means something only inside its service. |
| Pothole report | A location, a description, and an optional photo, sent to public works. |
| Location | Where a pothole is: a point on a street. Not a mailing address. |
| Ticket | A parking ticket in the court's record system, with an amount due. |
| Shelter | One of the parks' six picnic shelters, reserved by the day. |
| Hold | A shelter and date kept for one resident while they pay. |
| Licence | A dog licence in the clerk's register, valid one year. |
| Payment | One card charge for one reference in one service. |
| Withdrawn | A service switched off because its department asked. Its page says so and gives the department's phone number. |
| Unavailable | A service that cannot work now because its record system, or payment, is not answering. Its page says so and gives the phone number. |
| Walk-through | A service's written steps and expected results, run from a browser by someone outside the team. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* A resident can finish a routine errand with the town without a phone
  call or a trip, and a department can change its own errand without waiting on another. Judge: the town
  clerk, on a month's calls to the front desk and the month's change requests, at the monthly department
  heads' meeting. Veto: a change to one service that breaks another.

## Fundamental shape

Vertical slices. Held by: the town's web lead. The holder proposes a change; the client makes it, in a new
version.

- **SHAPE-1** *(since v1)* *(judged)* The site is a set of services, and each service is whole by itself. A
  slice is everything one service needs: its pages, its rules, its words, and its dealings with its
  department's record system. A change one department asks for is a diff in that slice and nowhere else.
  Force: four departments ask separately, and services arrive and leave one at a time (the pain,
  REQ1/SVC-2). Judge: the holder, at every change, from where the diff lands.
- **SHAPE-2** *(since v1)* *(judged)* No service knows another exists. A slice imports no other slice and
  reads no other service's records. Force: a service must fail alone and be withdrawn alone (REQ1/SVC-1,
  REQ1/SVC-3). Judge: the holder, at every review, from the imports.
- **SHAPE-3** *(since v1)* *(judged)* Each service keeps its department's words. There is no shared resident,
  address, case, or status. Force: the words change meaning between departments. A location is not a mailing
  address, and "open" is good news for a shelter and bad news for a ticket. Each department argues its own
  rules, and none crosses to another (Assumptions). Judge: the holder, at every review, from the glossary
  and by searching for a type two slices use.
- **SHAPE-4** *(since v1)* *(judged)* Each department owns its records, in its record system. A service keeps
  only what is in flight for its own errand: a hold, a report being sent, an unfinished payment. Force: four
  owners already exist, and a second copy would disagree with them (REQ1/TIK-1, REQ1/DOG-1). An amount or a
  date the record system can state is asked for, not worked out here. Judge: the holder, at design review,
  from what each slice writes.
- **SHAPE-5** *(since v1)* *(judged)* Two services that look alike are still two. Repeating a few lines in two
  slices is preferred to sharing them. A shared thing is an exception, listed below, and it knows no
  service. Force: the likeness is in appearance, not in rule, and a shared piece ties one department's
  change to another's (REQ1/SVC-2). Judge: the holder, whenever something shared is proposed.
- **Says no to:** one resident account showing every matter (a shared model of a person, and more data about
  people); a form builder that describes every service as data (the services differ in rules, not in data);
  an unpaid ticket blocking a licence renewal (one service reading another's records); one address checker
  for all services; one "case status" across departments; a row in the list of services that describes an
  errand's fields or steps (the form builder again).
- **Exceptions:** taking a card payment, because the town has one merchant account and finance reconciles it
  as one (REQ1/PAY-1); payment knows a service's name, a reference, and an amount, and not what the reference
  means. The list of services, because a name, a department, a phone number, and a state are the one thing
  services differ in only as data (REQ1/SVC-4). The look of a page, because the resident sees one town:
  header, footer, and styles, and no field, check, or step.

## The pain

On the current site every errand goes through one shared form. In June, parks asked for a second shelter time slot. The change touched the shared form, and for nine days
the pothole report dropped its photo without telling anyone. Public works found out from a resident at the
counter. Since then every change waits for all four departments to test, and the court has waited five
months to show late fees. The front desk takes about 40 calls a week *(invented)* for errands the site is
supposed to handle. The clerk gets the call, and what she hears is "I only asked for my own page".

## People this touches

- Residents, including those on a phone, on a slow connection, or using a screen reader.
- Visitors with a parking ticket, who are not residents and have no local address.
- Staff in public works, the court, parks, and the clerk's office, who keep working in their record systems.
- The finance officer, who reconciles card payments each day.
- The front desk, who take the call when a service is withdrawn or down.
- The town's web lead and one contractor, who change the site.
- Not in the room: residents without a card or without internet. The counter and the phone stay open for them.

## Requirements

- **SVC-1** *(since v1)* A department can have its service withdrawn within 15 minutes *(invented)* of asking,
  in office hours. The withdrawn service's page gives the department's phone number, and every other service
  works as before.
- **SVC-2** *(since v1)* When one service is added, changed, or withdrawn, every other service's walk-through
  gives the same results as before the change.
- **SVC-3** *(since v1)* When one department's record system is down, only that service is affected. Its page
  says the service is unavailable within 10 seconds *(invented)*; it never shows an error from the record
  system and never accepts something it cannot deliver. When payment is down, the three paying services say
  so and take no payment; this is the one failure services share.
- **SVC-4** *(since v1)* The front page lists every service with its department and whether it is available,
  unavailable, or withdrawn. The list is right within 1 minute *(invented)* of a change; a state it cannot
  learn is shown as unknown, never as available.
- **POT-1** *(since v1)* A resident can report a pothole with a location, a description, and an optional photo
  of up to 10 MB *(invented)*. The resident gets a report number once the report, with its photo, is in
  public works' record system. If that takes more than 30 seconds *(invented)*, the page says the report was
  not sent, and nothing is kept.
- **TIK-1** *(since v1)* A person with a ticket number and plate sees the amount due as the court's record
  system states it at that moment, late fee included, and can pay it. The court's record shows the ticket
  paid within 1 minute *(invented)* of the receipt. If it cannot, the receipt says the court's record will
  follow, the site keeps trying, and finance's daily report lists the payment as not yet recorded until it is.
- **SHL-1** *(since v1)* A resident can reserve a shelter for a day up to 180 days ahead *(invented)*. A
  shelter and date never has two reservations, counting those staff make at the counter; parks' record
  system decides. A hold lasts 15 minutes *(invented)*; unpaid, it is released.
- **DOG-1** *(since v1)* A resident can renew a licence by licence number if the clerk's register shows a
  rabies vaccination valid on the day of renewal. The renewed licence runs one year from the old expiry.
- **PAY-1** *(since v1)* No reference is charged twice, whatever the resident clicks or reloads. Every payment
  appears in finance's daily report with its service, reference, and amount, and the day's total equals the
  card processor's settlement to the cent.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| What a resident types (location, plate, dates) | Ask for it; nothing is sent. | An abandoned errand is dropped after 30 minutes *(invented)*. | Refused with the field named; never guessed. | A plate that does not match the ticket shows no ticket and no amount. |
| A department's record system | The service says unavailable (REQ1/SVC-3). | No answer in 5 seconds *(invented)* counts as absent. | An answer that cannot be read is treated as absent and logged. | An amount due of zero or less is not shown as "nothing owed"; the page says to call the court. |
| The card processor's result | The payment is unfinished; the resident is told not to pay again and given the reference. | Asked again for up to 24 hours *(invented)*, then finance is told. | A result for an unknown reference goes to finance; nothing is marked paid. | "Approved" that is missing from the settlement shows in finance's daily report as a mismatch. |
| A photo | The report goes without it. | The same as absent, after 2 minutes *(invented)*. | Not an image, or over 10 MB: refused, and the report can still be sent. | Not judged here; public works looks at it. |
| A request to withdraw a service | The service stays as it is. | Outside office hours it waits until 08:00 *(invented)*, and the department is told so. | A request naming no service is sent back. | Only the department's head or the clerk may ask. The web lead calls the department back on its listed number before acting. |

## Operating envelope

- **Scale:** 18,000 residents; 400 visits a day and 60 payments a day now, twice that in two years
  *(all invented)*. Four services now, up to twelve. Not designed for a city.
- **Speed:** 95% of pages in under 2 seconds at 50 people at once *(invented)*.
- **Recovery:** while a service is down, its page gives the phone number. The web lead restores it within 4
  hours *(invented)* in office hours. Holds may be lost. A payment may not, and neither may the fact that a
  paid errand is not yet in its record system.
- **Availability:** 99% a month *(invented)*, counted for each service by itself. Maintenance Sunday 02:00
  to 04:00.

## Assumptions

- "We're assuming no resident needs one page showing all their dealings with the town. True?" — not yet asked.
- "We're assuming no department's rule depends on another department's records. True?" — not yet asked.
- "We're assuming each department keeps its record system, and it stays the record. True?" — not yet asked.
- "We're assuming a hold lost in an outage is an annoyance, not a harm. True?" — not yet asked.

## Scope decisions

- No resident accounts — every errand here is finished with one reference, and an account is more data
  about people to keep.
- Card payment only — cash and cheques stay at the counter.
- The site keeps no photo and no card number after handing it on — the safest record is one never kept.
- Renewal only for licences — a first licence needs papers checked at the counter.

## Non-goals

- Not building staff screens — staff work in their record systems.
- Not building ticket appeals — a court process with its own rules.
- Not building a phone app — the site works on a phone.
- Not replacing any department's record system.

## Not yet answered

- Is a shelter refund given online, and under what rule? — the parks director, before SHL-1 is built.
- Can parks' record system keep a hold? If not, a counter reservation can take a date a resident is paying
  for. — the parks director, before SHL-1 is built.
- Who answers the phone number on a withdrawn service's page outside office hours? — the town clerk, before
  launch.
- May a visitor from another state pay a ticket with a card billed abroad? — the finance officer, by the
  first demo.
- Which accessibility standard applies, and who checks it? — the town attorney, before any page is built.
