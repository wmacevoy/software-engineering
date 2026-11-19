# Requirements — v1: timed online auction for a charity

An invented exemplar. Nothing was built or measured, and every number is *(invented)*.

Client: the charity's events director · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

| Term | Meaning |
| ---- | ------- |
| Auction | One evening's sale: a set of lots open for bidding over the same few hours. |
| Lot | One donated thing for sale, with a starting price and a closing time. |
| Listing | What the organizer enters for a lot before the auction: description, starting price, first closing time. |
| Bidder | A registered guest who may bid on any number of lots. |
| Bid | A bidder's offer of an amount on one lot. |
| Bid reference | An identifier the bidder's device makes for one bid, so the same bid sent twice is one bid. |
| Leading bid | The highest accepted bid on a lot that is still open. A lot has one or none. |
| Increment | The least amount a new bid must exceed the leading bid by. |
| Closing time | The instant after which a lot accepts no bid. It can move later, never earlier. |
| Closing window | The last stretch before the closing time. A bid accepted inside it moves the closing time. |
| Extension | One move of a lot's closing time, caused by a bid in the closing window. |
| Winning bid | The leading bid at the lot's close in its bid record. |
| Bid record | For one lot: every bid received with its answer and when, and the lot's close, in the order they counted. |
| Suspended | A lot that cannot record or answer bids. It is neither open nor closed, says so, and its closing time is held. |
| Organizer | Charity staff who enter listings, watch the evening, and settle disputes. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* The charity raises money from its lots in a way every bidder accepts
  as fair, most of all in the last minutes. Judge: the events director, on the disputes raised and the bid
  records behind them, in the week after each auction. Veto: a lot whose winner cannot be shown from its bid
  record.

## Fundamental shape

Actors: one per lot. Held by: the team's architect. The holder proposes a change; the client makes it, in a
new version.

- **SHAPE-1** *(since v1)* *(judged)* A lot owns everything about itself: its leading bid, its bid record,
  its closing time, and whether it is open. Nothing else writes these, and nothing else reads them at their
  source; everything else asks the lot or is told by it. Force: many bidders change one lot at once, and
  exactly one may lead (REQ1/BID-2). Judge: the holder, at every review, from what writes or reads lot state.
- **SHAPE-2** *(since v1)* *(judged)* A lot takes one thing at a time: a bid, its own close, a suspension or
  its end. The order in which the lot takes them is the order that counts, and there is no other. The word "actor" here
  means exactly this: the one thing that owns a lot's state and decides the order of what happens to it.
  Force: a last-second bid and the close race each other, and one answer must settle both (REQ1/CLK-3).
  Judge: the holder, at every review, by looking for a second path that changes a lot.
- **SHAPE-3** *(since v1)* *(judged)* A lot closes itself, with no request from anyone. The close takes its
  place in the lot's one order, among the bids. Nothing outside closes lots. Force: each lot's closing time
  moves on its own bids (REQ1/CLK-2), so hundreds of lots close at hundreds of instants with nobody asking
  (REQ1/CLK-1), and last year's one job closing lots in turn was late. Judge: the holder, at design review,
  from where closing time is compared to now.
- **SHAPE-4** *(since v1)* *(judged)* Lots share nothing. No rule reads two lots, and a lot that fails or is
  flooded stops only itself, because nothing of it is held in common, not because the rest is fast enough.
  Force: the lots are independent in the problem, and last year one lot slowed and then stopped the rest
  (REQ1/ISO-1, REQ1/ISO-2). Judge: the holder, at each new rule, by asking which lots it reads.
- **SHAPE-5** *(since v1)* *(judged)* Whatever shows a lot to people is a copy the lot sent out, with an age.
  Only the lot's answer to a bid says whether the bid counted. Force: hundreds watch a lot that a few change
  (REQ1/VIEW-1). Judge: the holder, at every review, from what a page reads.
- **Says no to:** a spending cap for a bidder across lots, and bids on a bundle of lots (each is a rule that
  reads two lots); one sweep that closes every lot due (a second thing deciding the close); a page reading a
  lot's stored state "to be fresher"; one order for all bids in the auction (one busy lot would hold up the
  rest); a lot that suggests other lots.
- **Exceptions:** none in v1.

## The pain

Last year the charity moved its silent auction from paper sheets to an online form. All 300 lots *(invented)*
closed at 21:00. In the last minute the site slowed for everyone because of one lot, a signed guitar, and
then a fault on that lot stopped bidding on every lot for four minutes *(invented)*. One job closed the lots
in turn, so some took bids for 40 seconds *(invented)* after 21:00 and some did not. Two bidders were each
emailed "you won" for the same weekend stay. Nobody could say in what order the last bids arrived. The events director took the
calls, refunded one donor, and a volunteer spent three days rebuilding the results from email timestamps.
Bidders said: "I bid in time and it ignored me."

## People this touches

- Bidders, about 1,500 *(invented)* on the evening, most on phones in one ballroom on one network.
- Bidders at home, who see no room and trust only the page.
- The organizer and two volunteers *(invented)*, who answer disputes on the night.
- Donors of lots, who are told what their gift raised.
- The cause the money goes to. A lot sold twice or voided raises nothing.
- Bidders on slow connections: their bids arrive later than they were sent, and they are the ones who dispute.

## Requirements

- **BID-1** *(since v1)* A bid is accepted only if its lot is open and its amount is at least the leading bid
  plus the increment of $5 *(invented)*, or at least the starting price when there is no leading bid. The
  bidder is told accepted or refused, with the reason: too low, closed, suspended, or not a valid bid. The
  answer leaves the system within 1 second of the bid reaching it, for 95% of bids *(invented)*.
- **BID-2** *(since v1)* A lot never has two leading bids. When 200 bids *(invented)* arrive on one lot in one
  second, its bid record shows them in one order, and each accepted amount is higher than the one before by
  at least the increment.
- **BID-3** *(since v1)* A bid sent again with the same bid reference, lot, and amount is one bid, for as long
  as the auction runs. The bidder gets the answer the first one got.
- **CLK-1** *(since v1)* A lot closes within 1 second *(invented)* of its closing time, whether or not anyone
  is watching it. The close has one place in the lot's bid record. The leading bid at that place is the
  winning bid. A lot with no bids closes unsold.
- **CLK-2** *(since v1)* A bid accepted in the closing window, the last 2 minutes *(invented)*, moves that
  lot's closing time to 2 minutes after the bid. No other lot's closing time changes.
- **CLK-3** *(since v1)* Every bid gets exactly one answer. A bid before the close in the bid record is
  answered by REQ1/BID-1, even in the second REQ1/CLK-1 allows; a bid after it is refused as closed. No bid
  is told "accepted" and then left out of the result.
- **ISO-1** *(since v1)* While one lot takes 200 bids a second *(invented)*, bids on every other lot still
  meet the time in REQ1/BID-1. Bids on the busy lot may be slower; each still gets its one answer.
- **ISO-2** *(since v1)* When bids on one lot cannot be recorded or answered, that lot shows as suspended
  within 5 seconds *(invented)* and refuses bids as suspended. Every other lot goes on taking bids and
  closing on time. The organizer resumes the lot; it then stays open at least 2 minutes *(invented)*.
- **VIEW-1** *(since v1)* A page showing a lot shows its leading bid, its closing time, and how old that
  information is. Information older than 3 seconds *(invented)* is marked "not current".
- **REC-1** *(since v1)* The organizer can read a lot's bid record during and after the auction, for 90 days
  *(invented)*. The winner of every closed lot can be shown from it alone, and any message that tells a
  bidder they won is made from it.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| Bid | Nothing happens. The lot closes on time (REQ1/CLK-1). | It counts by when it arrives, not when it was sent. After the close it is refused as closed (REQ1/CLK-3). | No such lot, an amount that is not money, an amount too low, a used bid reference with a different lot or amount: refused, with the reason. | A repeat with a used bid reference: one bid (REQ1/BID-3). An amount far above the leading bid looks the same as a keen bidder: accepted as typed. See *Assumptions*. |
| Bidder's own clock | Not used. | Not used. | Not used. | A phone that says 10 seconds remain when 2 do: the system's time decides, and the page shows the age of what it shows (REQ1/VIEW-1). |
| Listing | A lot with no listing is not in the auction. | Entered after the auction opens: refused. | A closing time before the opening, a starting price below zero: refused when entered, naming the fault. | A believable wrong starting price cannot be detected. The organizer sees every listing read back before opening. |
| Who the bidder is | Refused. | A sign-in that has run out: refused, and the bidder signs in again. Whether one may run out inside a closing window is in *Not yet answered*. | Unknown bidder: refused. | Someone bidding as another person is not detectable here. The bid record names the account. See *Not yet answered*. |

## Operating envelope

- **Scale:** 400 lots and 1,500 bidders *(invented)*; 2,000 lots and 8,000 bidders in two years *(invented)*.
  One auction at a time. Not designing for several charities at once.
- **Speed:** REQ1/BID-1, at 500 bids a second *(invented)* across the auction in its last ten minutes.
- **Recovery:** while down, no bid is accepted and every page says so. Back within 5 minutes *(invented, never
  timed)*, by the on-call developer. No accepted bid is lost. A lot whose closing time fell while down, or
  falls in the first 10 minutes *(invented)* after bidding returns, closes 10 minutes after it returns.
- **Availability:** at most one interruption, of at most 5 minutes, in an auction's open hours *(invented)*,
  for bidders. No maintenance while open.
- **Interruption:** if power is cut at any instant, a bid that was told "accepted" is in the bid record after
  the restart.

## Assumptions (K4s), read back to the client

- "We're assuming no rule ever looks at two lots at once: no bundles, no limit on what one bidder may spend
  in total. True?" — not yet asked.
- "We're assuming a bid counts by when it reaches us, not when the bidder pressed the button. True?" — not
  yet asked.
- "We're assuming a lot may be extended any number of times. True?" — not yet asked.
- "We're assuming an accepted bid cannot be taken back by the bidder. True?" — not yet asked.

## Scope decisions

- The system's time decides every close — a bidder's device cannot be trusted or checked.
- Taking payment and handing over lots stay with the charity's existing donor office — a different pain,
  with money moving under it.
- One increment for every lot in v1 — the organizer has not asked for more.

## Non-goals

- Not limiting a bidder's total across lots — it is a rule that reads every lot the bidder leads.
- Not selling lots as a bundle, all or nothing — the same reason.
- Not a live auctioneer's sale with a room and a hammer — a person decides the close there.
- Not sealed bids — no bidder would be racing a clock, and the pain is the race.

## Not yet answered

- Is there a latest time past which no lot is extended, so the evening ends? — the events director, by the
  first demo.
- What does the charity keep about a bidder, for how long, and who may read a bid record with names in it? —
  the events director with the charity's counsel, before any real bidder registers.
- How does a bidder prove who they are, may a sign-in run out inside a closing window, and who answers a
  claim that "that bid was not mine"? — the events director, before the first demo.
- May the organizer withdraw a lot that has bids? — the events director, by the first demo.
