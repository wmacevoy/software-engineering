# Design — v1: timed online auction for a charity

An invented exemplar. Nothing was built or measured. Every mechanism here should be replaceable without
renegotiating a requirement (SE1/R5).

## Components and the dependency rule

| Component | Contract, and how it fails | Holds state? |
| --------- | -------------------------- | ------------ |
| Lot | One per lot. Takes messages from its own queue, one at a time: `bid`, `close`, `suspend`, `resume`. Answers each bid once: accepted, or refused with a reason. Sends out a notice after every change. A fault inside stops this lot only. | Yes: all of one lot's state (REQ1/SHAPE-1) |
| Lot rules | `decide(lot state, message, now)` returns the new state, the answer, and the notices. No I/O (SE1/D7). | No |
| Front door | Checks who the bidder is and that the bid is well formed, hands it to the lot named, and waits 2 seconds *(invented)* for the answer. On timeout it answers "unknown: send again with the same bid reference". | No |
| Lot keeper | Starts a lot for each listing. Rebuilds a failed lot from its bid record and leaves it suspended until the organizer resumes it (REQ1/ISO-2). Knows which lots exist, and nothing inside them. | Only the list of lots |
| Bid record store | Appends one entry for one lot, and reads one lot's entries back in order. An append that fails is reported to the lot, never retried silently. | Yes, as the lot's durable form |
| Watchers | Receive notices and show them: lot pages, the catalogue, the organizer's screen. A lost notice means an older page, which shows its age (REQ1/VIEW-1). Age is the sender's reported age plus the time the page has held it, both elapsed times (SE1/D5). | Copies only (REQ1/SHAPE-5) |

Nothing but a lot imports the lot rules or writes to a lot's entries in the store. Lots do not hold
references to each other (REQ1/SHAPE-4). A check on imports enforces the first; review enforces the second.

```
bidder ─> front door ─> [queue] ─> lot 117 ─> bid record store
                           ^          │ └──> notice ─> watchers
                           └─ close ──┘  (the lot's own timer)
```

## State

| State | Owner | Copies | Max staleness | While wrong, the user sees |
| ----- | ----- | ------ | ------------- | -------------------------- |
| Leading bid, closing time, open or not | The lot (REQ1/SHAPE-1) | Lot pages, catalogue, organizer's screen | 3 seconds *(invented)*, then marked | The age, then "not current". A bid placed from an old page gets the lot's true answer. |
| Bid record | The lot; the store holds it | None | None | — |
| The lot's timer | The lot (REQ1/SHAPE-3) | None; derived from closing time | None | — |
| Answers already given, by bid reference | The lot, rebuilt from the bid record | None | None | — |
| Listing | The organizer | The lot reads it once, at start | Fixed once the auction opens | — |

The lot in memory and its bid record are the same value twice. The record wins; a mismatch is a fault, and
the lot suspends itself (SE1/D6).

## Essential complexity

- Many bidders, one leader: REQ1/BID-1, REQ1/BID-2.
- A bid and the close race: REQ1/CLK-1, REQ1/CLK-3.
- The closing time moves under the timer: REQ1/CLK-2.
- Networks repeat and lose messages: REQ1/BID-3.
- One lot must not hurt another: REQ1/ISO-1, REQ1/ISO-2.

## One bid, start to finish

1. The front door checks the bidder and the bid's form, and puts the bid on lot 117's queue.
2. The lot takes it in turn (REQ1/SHAPE-2). A bid reference it has answered before gets the same answer.
3. `decide` compares the amount to the leading bid and the increment, and `now` to the closing time.
4. If accepted, the lot appends the entry to its bid record and waits for the store to confirm. If the append
   fails, the bid is refused as "not recorded, try again", and after 3 failures *(invented)* the lot suspends.
5. If the bid fell in the closing window, the lot moves its closing time and sets a new timer.
6. The lot answers the front door and sends a notice to the watchers.

The close is the same path. A timer puts `close` on the lot's own queue, carrying the closing time it was set
for. If the closing time has since moved, or the lot is suspended, the lot ignores it. Otherwise the lot
appends the close to its bid record and refuses every bid behind it in the queue as closed (REQ1/CLK-3). The
timer measures elapsed time, not the wall clock (SE1/D5). `resume` sets a new closing time and timer.

## One-way doors

- The form of a bid record entry. Lots are rebuilt from it and disputes are read from it for 90 days
  *(invented)*, so a field is added, never renamed or given a new meaning (SE1/D11). Each entry names its
  kind (bid, close, suspend, resume), so a new kind, such as a withdrawal, is an addition. Review: not held; this is
  an exemplar.

## Decisions

- **One queue and one owner per lot** — REQ1/SHAPE-1, REQ1/SHAPE-2, REQ1/BID-2 — the order of bids is then a
  fact, not a result of who got a lock. Rejected: lot state as a stored row that each request locks, changes,
  and releases, with the close taking the same lock. It can answer REQ1/BID-2 and REQ1/CLK-3. It loses on
  REQ1/SHAPE-3 and REQ1/SHAPE-4: something outside must find the lots due, and every lot shares the store's
  locks and connections, so one flooded lot is kept from the rest only by the store being fast enough.
  *(inferred)*
- **The lot sets its own timer** — REQ1/SHAPE-3, REQ1/CLK-2 — Rejected: a sweep each second that closes every
  lot due. It reads lot state from outside, and its lateness grows with the number of lots. *(inferred)*
- **Record before answering** — REQ1/CLK-3, the envelope's Interruption line — an answer the record does not
  hold cannot be defended. Rejected: answering first and recording behind, for speed. *(inferred)*
- **One process, all lots** — the envelope's Scale line — 2,000 lots fit in one. Rejected: lots spread over
  several machines. The force is absent (SE1/D8), and it adds messages that can be lost between machines.
  *(inferred)*
- **Notices are sent and not confirmed** — REQ1/SHAPE-5, REQ1/VIEW-1 — a watcher that falls behind shows an
  age. Rejected: the lot waiting for watchers, which lets a slow page slow a lot. *(inferred)*
- **No lot waits on another lot** — REQ1/SHAPE-4 — Rejected: nothing yet proposed; named because it is the
  first thing a cross-lot rule would ask for. *(inferred)*
