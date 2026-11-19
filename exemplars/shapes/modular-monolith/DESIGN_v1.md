# Design — v1

How we intend to satisfy REQUIREMENTS_v1, and what we rejected. An invented exemplar: nothing is
built or measured, and every number is *(invented)*.

## Components and the dependency rule

One program, one database, one release (REQ1/SHAPE-4). Inside it, one module per area (REQ1/SHAPE-1).

| Component | Contract (one line) | Holds state? |
| --------- | ------------------- | ------------ |
| Front desk | Books appointments; publishes *arrival* and *arrival withdrawn*; answers "who is the client for this appointment?" | Yes |
| Clinical | Keeps medical records; publishes *consultation signed* and *consultation amended*; answers "which consultations were signed today?" | Yes |
| Accounts | Keeps the fee list, account holders and invoices; publishes nothing | Yes |
| Sign-in (shared) | Says who a member of staff is and their role | Yes |
| Shell | One web surface; sends each screen to the area that owns it | No |

A module has a contract and an inside; another module may use only the contract (REQ1/SHAPE-2).
Dependencies run one way: clinical may use front desk's contract, accounts may use both, front desk
uses neither. Each module's tables sit under its own name, and no query names another module's
tables. The check command enforces both, and must be seen to refuse once (SE1/T3).

## State

| State | Owner | Copies | Max staleness | While wrong, the user sees |
| ----- | ----- | ------ | ------------- | -------------------------- |
| Clients, booked animals, appointments | Front desk | Clinical keeps each *arrival*'s contents | Not refreshed after arrival | "As booked" on the vet's list |
| Patients, consultations, treatment list | Clinical | None | — | — |
| Fee list, account holders, invoices, credit notes | Accounts | An issued invoice copies the holder's address and each price | Kept as issued, on purpose (REQ1/BL-2) | The invoice as sent |
| Handovers not yet received | The sender | The receiver's mark of the last one handled | 5 s, or 10 s for *consultation signed* | A missing arrival; a line in the daily report (REQ1/BL-1) |
| Staff and roles | Sign-in | A session's role | 12 hours | A departed locum signed in until the session ends |

## Seams and how they fail

- **A question** is an ordinary call inside the program. It cannot time out. An unknown identifier
  returns "not found", and the asker shows that.
- **A handover** is a row the sender writes in the same transaction as the fact it reports
  (REQ1/SHAPE-4). The receiver reads rows in order and marks each handled. It carries identifiers
  and listed facts only (REQ1/SHAPE-3): *consultation signed* carries the consultation, the
  appointment, and each treatment's code and quantity. No notes (REQ1/MR-2). *Consultation
  amended* carries the whole list again; accounts compares it with its own invoice and proposes
  the difference to the bookkeeper.
- **Handled twice** equals handled once: accounts keys the draft on the consultation (SE1/D4).
  **Handled never** shows in the daily report. **A fault in the receiver** leaves the row
  unhandled and logged; the sender's work stays saved.
- **Sign-in** fails closed: no role, no screen.

## One unit of work

```
phone call -> Front desk: appointment                     REQ1/FD-1
arrival    -> Front desk: mark + handover, one transaction
           -> Clinical: vet's list                        REQ1/FD-2
signature  -> Clinical: sign + handover, one transaction  REQ1/MR-1
           -> Accounts: asks Front desk for the client, finds the account
              holder named for that client, prices each treatment, saves a draft
                                                          REQ1/BL-1, REQ1/BL-3
```

A power cut between signature and draft: the row survived with the signature, and accounts handles
it at restart.

## One-way doors

- The stored form of a signed consultation, once real records are in it (SE1/D11). The senior vet
  reviews it first.
- A handover's contents are not one: sender and receiver ship in one release, so both change together.

## Decisions

All sources *(invented)*.

- **Handover written with the fact, received afterwards** — REQ1/BL-1, REQ1/SHAPE-4. Rejected:
  calling accounts inside the vet's signing, since a pricing fault would stop a vet signing; a
  message broker, a second thing to run and restore (SE1/D12); accounts writing its draft
  inside clinical's transaction, since clinical would then change accounts' state (REQ1/SHAPE-2).
- **Treatment list in clinical, prices in accounts** — REQ1/SHAPE-1. Rejected: one shared
  catalogue, since clinical and accounts would each depend on the other.
- **Modules by area, not by technical layer** — REQ1/SHAPE-1. Rejected: program-wide layers for
  screens, logic and storage, since every request crosses all three and nothing stops a shared "visit".
- **One database, a name per module** — REQ1/SHAPE-2, REQ1/SHAPE-4. Rejected: a database per area,
  since recovery wants every area at the same moment, and three restores make that a procedure
  where one makes it a fact.

## Deferred

- Not yet: a second site — unanswered in the requirements; a "yes" reopens REQ1/SHAPE-4.
