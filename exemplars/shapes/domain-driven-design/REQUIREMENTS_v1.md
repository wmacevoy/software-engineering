# Requirements — v1: crop claims adjudication

An invented exemplar. Nothing was built or measured; every number is *(invented)*.

Client: the claims director of a regional crop insurer · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

"Loss" and "open" are never used bare below.

| Term | Used by | Meaning |
| ---- | ------- | ------- |
| Unit | all | The fields of one policy insured together for one crop. |
| Date of loss | all | The day the damage happened. |
| Notice of loss | adjusters | A farmer's report that a unit was damaged. |
| Claim | adjusters | A notice of loss being worked, from filing to closed. |
| Open claim | adjusters | Their "open": a claim not yet closed. |
| Appraisal | agronomists | A signed measurement of one unit after damage, naming its sampling method. |
| Yield loss | agronomists | Their "loss": bushels per acre below the guarantee. |
| Rule set | adjusters | One crop year's rules. |
| Rule set version | adjusters | A rule set as put into effect on a day. A correction is a new version. |
| Decision | adjusters | A rule set version applied to a claim: an indemnity and its reasons. |
| Approved | adjusters | Said of a decision its adjuster, and a second where REQ1/AD-3 asks, has signed. |
| Indemnity | adjusters | Their "loss": the dollars a decision says are owed. |
| Payable | finance | Their "claim": an approved amount owed to a farmer. |
| Open payable | finance | Their "open": a payable not fully sent. |
| Paid loss | finance | Their "loss": dollars actually sent. |
| Supplement | adjusters | A later decision on a claim that adds to or recovers from an earlier one. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* A farmer with a damaged crop is paid what the policy owes, and
  anyone can say why. Judge: the claims director, on ten closed claims drawn at random, at season's
  end. Veto: one payment nobody can explain.

## Fundamental shape

Held by: the claims systems lead, who judges every item at each change review.

- **SHAPE-1** *(since v1)* *(judged)* Three models, one per group that owns its words: field assessment
  (agronomists), adjudication (adjusters), payment (finance). Each is a bounded context; the bound is
  where "loss" and "open" change meaning. Force: the pain, REQ1/WD-1, REQ1/AP-2. Refuses: a type or a
  count shared between groups, beyond the exceptions. Judged from the *Used by* column and the imports.
- **SHAPE-2** *(since v1)* *(judged)* What crosses between models is a named fact that never changes
  once stated. Force: REQ1/AP-1, REQ1/AD-4; one group's correction must not silently move another's
  money. Refuses: one model reading or editing another's records; a fact corrected in place. Judged
  from where a diff lands.
- **SHAPE-3** *(since v1)* *(judged)* The rules of adjudication live in one place that touches nothing:
  terms, appraisal, and rule set version in; decision and reasons out. A decision keeps what it was
  computed from. Force: REQ1/AD-2, REQ1/RU-1; the rules are argued yearly and must replay. Refuses: a
  rule in a screen, a query, or payment; explaining an old decision from today's terms or rules.
  Judged from the imports.
- **SHAPE-4** *(since v1)* *(judged)* The claim alone guards every change to itself (an aggregate; here
  it exists so no payable arises without an approved decision). Who may act is guarded here, not in a
  rule set. Force: REQ1/NT-1, REQ1/AD-3, REQ1/PY-1. Refuses: an update that goes around the claim,
  even for a fix. Judged from the diff: a new approval step lands in the claim only.
- **SHAPE-5** *(since v1)* *(judged)* The policy system's model is the vendor's and the bank's is the
  bank's. Each one's spelling stays at one edge (an anticorruption layer; here it exists so a vendor
  rename is one edit). Force: the vendor renames fields without asking (see Assumptions). Refuses:
  their names anywhere else; a call to either from the rules. Judged by searching for those names.
- **Foundation:** SE1.
- **Says no to:** one claim record every group reads; reports joining the three models' records;
  rules edited in place.
- **Exceptions:** policy number, claim number, money, and dates mean the same to everyone, so all share them.

## The pain

The payout spreadsheet had one column called "loss". Last year agronomists changed how hail damage to
corn is sampled, and the number they wrote in that column changed meaning. The payout formula read it
as before. Forty-one decisions were paid $310,000 over *(invented)*. The auditor called the claims
director and asked which rule produced each amount. Nobody could say. Finance and adjusters then found
their "open claims" counts differed: adjusters counted claims not yet closed, finance counted amounts
not yet sent.

## People this touches

Farmers, who wait for the money. Agents, who file notices. Adjusters (12), agronomists (8), finance
clerks (3) *(invented)*. The underwriter, who writes each rule set. The auditor and the state regulator.
An adjuster who is also a policyholder is treated differently (REQ1/AD-3).

## Requirements

- **WD-1** *(since v1)* Every figure on a screen, list, or report carries its glossary name: yield
  loss, indemnity, paid loss; open claims, open payables. None is labelled "loss" or "open" alone,
  and the two open counts are shown separately, each with its members.
- **NT-1** *(since v1)* A notice of loss filed more than 15 days *(invented)* after its date of loss is
  marked late, and cannot be decided until an adjuster records a reason.
- **AP-1** *(since v1)* A signed appraisal cannot be changed. A correction is a new appraisal naming the
  one it replaces; both stay visible.
- **AP-2** *(since v1)* Agronomists can add a sampling method. An appraisal by a method no rule set
  version names cannot be decided, and the claim says so. No decision already made changes.
- **AD-1** *(since v1)* A decision shows its indemnity, rule set version, appraisal, policy terms, and
  each rule that reduced the amount, in words an adjuster can read to a farmer.
- **AD-2** *(since v1)* Deciding again from the same terms, appraisal, and rule set version gives the
  same decision, to the cent, for 7 years *(invented)*. The version is the one in effect for the date
  of loss on the day of deciding, and the decision records it.
- **AD-3** *(since v1)* Only an approved decision is payable. A decision above $50,000 *(invented)*
  needs a second adjuster's approval as well. Nobody decides or approves a claim on their own policy.
- **AD-4** *(since v1)* When an appraisal is replaced after a decision, adjusters and finance see
  "decision out of date" on the claim within 1 minute *(invented)* and unsent money is held. Sent
  money is not altered; the difference, up or down, is a supplement.
- **PY-1** *(since v1)* Finance sees a payable only after its decision is approved. No payment is sent
  that would take paid loss above the approved indemnity, and a payable released twice is sent once.
- **RU-1** *(since v1)* Before a rule set version takes effect, the underwriter can run it against last
  season's 2,000 decided claims, each with its own terms and appraisal, and see every decision that
  would differ, within 10 minutes *(invented)*.
- **AU-1** *(since v1)* From any payment, an auditor reaches its decision, rule set version, appraisal,
  and notice within 5 minutes *(invented)*, unaided.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| Notice of loss | No claim. | Marked late (REQ1/NT-1). | Unknown policy or unit: refused, with the reason. | Date of loss outside the crop year: refused. |
| Appraisal | Claim waits, showing since when. | Over 21 days *(invented)*: listed for the lead adjuster. | Yield below zero or over 3 times the guarantee *(invented)*: refused. | The same visit signed again: shown as a replacement (REQ1/AP-1). |
| Policy terms | No decision; the claim says why. | Older than 24 hours *(invented)*: age shown and recorded. | Another crop year's terms: refused. | Changed after the date of loss: terms as of that date are used. |
| Rule set version | No decisions for that year. | In effect after decisions were made under an earlier version: those decisions are listed, not changed. | Cannot complete REQ1/RU-1's run: cannot take effect. | Two versions taking effect the same day: both refused. |
| Bank confirmation | "Sent, unconfirmed", with its age. | Over 3 business days *(invented)*: listed for finance. | Amount differs: flagged, not booked. | Confirmed twice: booked once. |

## Operating envelope

- **Scale:** 6,000 claims in a bad year; 400 notices in one day after hail *(invented)*. One insurer only.
- **Speed:** 95% of decisions appear within 2 seconds at that peak *(invented)*.
- **Recovery:** while down, notices go on paper and are entered with their true filing date. Back within
  4 hours *(invented)*, by the operator on call. No signed appraisal, decision, or payment is lost.
- **Availability:** 99% of business hours, April to November *(invented)*.

## Assumptions (K4s), read back to the client

- "We're assuming a claim covers one unit for one cause. True?" — not yet asked
- "We're assuming the policy system can give terms as of a past date, and that its vendor renames
  fields without notice. True?" — not yet asked

## Scope decisions

- The date of loss picks the rule set — the farmer is owed what the policy promised that day.
- Sent money is never edited — the auditor reads history, not a final state.
- Lateness blocks a decision; it does not change the amount — this year's policy says so.
- A rule set version takes effect only after adjusters, agronomists, and finance have each seen its
  REQ1/RU-1 run — the rules are argued, and the run is the evidence.

## Non-goals

- Not selling or rating policies — the policy system does that.
- Not a farmer-facing site — agents file notices.
- Not detecting fraud — adjusters judge that.
- Not regulator filings — finance prepares those by hand.

## Not yet answered

- May one appraisal cover several units? — lead agronomist, before the first demo
- Who decides when the second adjuster disagrees with the first? — claims director, before the first demo
- Does the underwriter hand over a rule set as a document, or enter it? — underwriter, before the first demo
