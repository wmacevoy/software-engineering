# Design — v1: resident services site for a small town

An invented exemplar. Nothing was built or measured. How we intend to satisfy REQUIREMENTS_v1, and what we
rejected. Every mechanism here can be replaced without renegotiating a requirement (SE1/R5).

## Components and the dependency rule

| Component | Layer | Kind | Contract (one line) | Holds state? |
| --------- | ----- | ---- | ------------------- | ------------ |
| Pothole slice | 2 | slice | Takes a report; returns a report number, or "not sent". | No |
| Ticket slice | 2 | slice | Shows the court's amount due; takes payment; tells the court. | No |
| Shelter slice | 2 | slice | Holds a shelter and date; turns a paid hold into a reservation. | Holds |
| Licence slice | 2 | slice | Checks the register; takes payment; renews. | No |
| Front page | 2 | shared | Lists services and whether each is available. | No |
| Payment | 1 | shared | Charges one key once; answers paid, refused, or unfinished; remembers whether the slice has recorded it. | Payments |
| Service list | 1 | shared | Name, department, phone, switch, and last reported state, for each service. | Switches and reported states |
| Page frame | 1 | shared | The town's header, footer, and styles. | No |

A slice may depend on layer 1 and on its own department's record system, and on nothing in layer 2
(REQ1/SHAPE-2). Layer 1 names no slice: payment is handed a service name as a value (REQ1/SHAPE-5). A check
reads the imports and fails the build on a slice importing a slice. There are no layers inside a slice
that the design requires; a slice is laid out as its own errand needs (REQ1/SHAPE-1). All of it is one
deployable; the slices are kept apart by the import check, not by the network.

```
front page ──reads──> service list
slice ──> payment, service list, page frame        slice ──> its department's record system
slice ──x──> slice
```

## State

| State | Owner (authoritative) | Copies | Max staleness | While wrong, the user sees |
| ----- | --------------------- | ------ | ------------- | -------------------------- |
| Ticket and amount due | Court's record system | None; read on each view and again before charging | 0 at charge | "Amount changed", with the new amount |
| Reservations | Parks' record system | None | 0 | Not applicable |
| Holds | Shelter slice | None | 15 minutes, by elapsed time | A free date shown as taken until the hold lapses |
| Licence and vaccination | Clerk's register | None; the slice applies the clerk's rule to the register's dates | 0 | Not applicable |
| Payments | Payment | Processor's settlement; a slice asks, never stores | 24 hours, unfinished | "Do not pay again", with the reference |
| Paid, not yet recorded | Payment, one mark per payment, cleared by the slice | None | 1 minute, then listed for finance | A receipt saying the record will follow |
| Service switches | Service list | Front page, 1 minute | 1 minute | A service listed as available that says withdrawn when opened |
| Reported states | Each slice, written to the service list every 30 seconds *(invented)* | Front page | 1 minute by elapsed time, then "unknown" | A service listed as available that says unavailable when opened |

No state is shared between slices (REQ1/SHAPE-4). The pothole slice keeps nothing: the resident waits on the
page for the report number (REQ1/POT-1). The settlement wins over payment's own record, and a mismatch is a
fault reported to finance (REQ1/PAY-1).

## Seams, and how each fails

- **Slice to record system.** One per slice, in that department's words (REQ1/SHAPE-3). Timeout 5 seconds.
  Fails as: down, slow, unreadable, or implausible. The slice turns all four into "unavailable" for its own
  pages and logs which (REQ1/SVC-3). Writes carry the reference, so a repeat is one write (SE1/D4).
- **Slice to payment.** `charge(key, amount, service)` where the key is service plus reference. The same key
  twice is one charge (REQ1/PAY-1). Fails as: refused (say so), unfinished (say "do not pay again"; payment
  keeps asking the processor), down (the slice offers no pay button and reports itself unavailable). This
  is the one failure three slices share (REQ1/SVC-3).
- **Slice to service list.** A slice reads its own switch and writes its own state, and no other row. Fails
  as: silent. A state older than 1 minute is shown as unknown.
- **Front page to service list.** Fails as: unreadable. The front page lists every service as unknown, and
  each slice still answers for itself (REQ1/SVC-4).

## One unit of work: paying a ticket

The resident types a ticket number and plate. The ticket slice asks the court's system and shows the amount
due. On "pay", it asks again; if the amount moved, it shows the new one and stops. Otherwise it calls
payment with the key. On "paid", it writes "paid" to the court's system with the same reference, then shows
the receipt and clears payment's "not yet recorded" mark (REQ1/TIK-1). If that write fails, the receipt says
the court's record will follow. The slice asks payment for its own marked payments and writes each again;
the same reference twice is one write. Nothing outside the ticket slice and payment ran.

## Essential complexity

- Two people want one shelter on one day: the hold (REQ1/SHL-1).
- A click, a reload, and a late processor answer are one payment (REQ1/PAY-1).
- The amount due can change between view and pay (REQ1/TIK-1).
- A record system can be down, slow, or wrong (REQ1/SVC-3).
- A service is switched off while someone is halfway through it (REQ1/SVC-1).

## One-way doors

- The form of a reference handed to a resident, and the payment key built from it. Review: the finance
  officer, who did not share our assumption that a reference is never reused across years.

## Decisions

- **Slices by service, not layers across the site** — REQ1/SHAPE-1, REQ1/SVC-2 — a department's change is one
  diff. Rejected: pages, rules, and data access as three site-wide parts; every change would cross all
  three and every department would retest, which is the pain. *(inferred)*
- **Each slice written out, not described as data** — REQ1/SHAPE-5 — a hold, a late fee, and a vaccination
  check are different rules. Rejected: a form builder; it fits the pothole report and nothing else.
  *(inferred)*
- **Payment shared, and only payment** — REQ1/PAY-1 — one merchant account, one reconciliation. Rejected:
  payment in each slice; three settlements for finance to match. *(inferred)*
- **One deployable** — two maintainers and 400 visits a day *(invented)*. Rejected: one deployment per
  service; it would show REQ1/SVC-2 by release, at the price of twelve things to run. *(inferred)*
- **Location and mailing address kept apart** — REQ1/SHAPE-3. Rejected: one address checker; it would refuse
  "the bend past the mill". *(inferred)*

## Deferred

- Not yet: shelter refunds — waits on the parks director's rule.
