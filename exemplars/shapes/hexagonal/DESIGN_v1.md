# Design — v1: outage notifier for a water utility

An invented exemplar. Nothing was built or measured. Every mechanism here should be replaceable without
renegotiating a requirement (SE1/R5).

## Components and the dependency rule

| Component | Layer | Contract, and how it fails | Holds state? |
| --------- | ----- | -------------------------- | ------------ |
| Decision | 0 | Given an outage, contacts, the attempts so far, and a time, returns the recipient list and the attempts now due. Refuses a malformed outage, with the reason. | No |
| Ports | 0 | `contacts at addresses`, `send notice`, `record attempt`, `attempts for outage`, `now`. Each fails as unreachable, refused, or unknown. | No |
| Notify | 1 | Runs one outage through the decision and the ports. Tells the asker which port failed. | No |
| Asker adapters: screen, telemetry, nightly | 2 | Turn their input into an outage in our words and call Notify. Refuse what they cannot translate. | No |
| Carrier adapters: text, email, voice | 2 | Implement `send notice`; turn the carrier's reports into confirmed, failed, or unknown. Time out at 10 seconds *(invented)* as unknown. | No |
| Contacts adapter | 2 | Implements `contacts at addresses`. Customer record unreachable: the last read, with its age. | A copy |
| Attempt record | 2 | Implements `record attempt` and `attempts for outage`. A failed write stops the send that needed it. | Yes |

A component depends only on lower layers, and adapters never import each other. A check on imports enforces
both (REQ1/SHAPE-2, SE1/D10).

```
screen    ─┐                        ┌─ text, email, voice carriers
telemetry ─┼─> Notify ─> Decision   ├─ customer record
nightly   ─┘      └────> ports <────┴─ attempt record
```

## State

| State | Owner | Copies | Max staleness | While wrong, the user sees |
| ----- | ----- | ------ | ------------- | -------------------------- |
| Outage | Dispatch | The report, kept with its attempts | As of the report; a change is a new report | Report time beside outage start |
| Contacts | Customer record | Last read, in the contacts adapter; the attempt record keeps only the identifier | 24 hours *(invented)* | "Contacts as of", with the age |
| Attempts and results | The notifier (REQ1/SHAPE-4) | None | None | Not applicable |
| Delivery status | Carrier | The result on the attempt | Not confirmed at 15 minutes *(invented)* | "Not confirmed", never "sent" |
| Channel health | Derived when shown, from a daily test attempt to a utility phone (SE1/D6) | None | 1 day *(invented)* | "Suspect" beside the channel |

## Essential complexity

- Three askers, one answer: REQ1/DEC-1.
- Rules people argue about: REQ1/DEC-2, REQ1/DEC-3.
- A notice may not arrive, and the carrier may not say: REQ1/NOT-2.
- A report may come twice: REQ1/NOT-3.
- A sensor may lie: REQ1/NOT-4.
- Carriers change: REQ1/CAR-1.

## One outage, start to finish

1. A dispatcher declares an outage. The screen adapter builds an outage in our words and calls Notify.
2. Notify asks the ports for the contacts, the attempts so far, and the time.
3. The decision returns the recipient list and the attempts now due. It touches nothing (REQ1/SHAPE-1,
   REQ1/SHAPE-2).
4. Notify records each due attempt, then calls `send notice` with a key of outage identifier, contact
   identifier, and channel. The same key twice is one attempt (SE1/D4, REQ1/NOT-3).
5. The carrier adapter translates the carrier's report and records the result (REQ1/SHAPE-3).
6. Every minute *(invented)* Notify repeats steps 2 to 4 for each open outage. The decision reads the attempts
   so far, so the next channel and the dispatcher's list come from the same function (REQ1/NOT-2).

A suspected outage stops after step 3 and shows the list's size (REQ1/NOT-4). The nightly run's printed
list of critical customers is step 3 asked of every address.

## One-way doors

- The attempt record's format, kept 3 years (REQ1/LOG-1), and the attempt key: changing its parts would
  resend notices for open outages. Neither is reviewed yet. They need a reviewer who does not assume one
  carrier per channel.

## Decisions

- **One pure decision behind ports** — REQ1/DEC-1, REQ1/CAR-1 — recorded outages replay against made-up
  contacts, with no carrier and no store — rejected: a shared rules library called by each asker, since
  each would still own its own sending and fallback.
- **Fallback by deciding again from the attempts** — REQ1/NOT-2, REQ1/NOT-3 — one rule, safe to repeat —
  rejected: a timer per notice, which a restart loses. The shape does not settle this; a durable workflow
  per outage would also satisfy it, and is the choice to revisit if escalation grows past one next channel.
- **Rejected: layers, with the decision reading the store** — it could not be replayed without a store, so
  REQ1/CAR-1 could not be shown.
- **Rejected: a carrier's audience picker choosing recipients** — the rule would leave with the carrier
  (REQ1/SHAPE-3).
- **Rejected: a message broker between the parts** — one process serves 5,000 recipients *(invented)*; no
  requirement calls for it (SE1/D8).

All *(invented)*: no commit, issue, or person stands behind them.

## Deferred

- Not yet: a second carrier per channel for when the first is suspect — triggered by a carrier failing
  during a real outage.
