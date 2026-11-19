# Design — v1: crop claims adjudication

An invented exemplar. Nothing was built or measured. Every mechanism here is replaceable without
renegotiating a requirement (SE1/R5).

## Components and the dependency rule

One deployable. Three models, each with its own code and storage (REQ1/SHAPE-1), meeting only at the
fact log (REQ1/SHAPE-2).

| Component | Contract (one line) | Holds state? |
| --------- | ------------------- | ------------ |
| Field assessment | Signs an appraisal or a replacement, with its method; publishes *appraisal signed*. | Appraisals |
| Adjudication: rules | `decide(terms, appraisal, rule set version)` gives a decision with reasons, or *cannot decide* and why (REQ1/SHAPE-3). | No |
| Adjudication: claim | Accepts a command or refuses it, naming the guard broken; publishes *decision approved* and *decision out of date* (REQ1/SHAPE-4). | Claims, decisions |
| Rule sets | Gives the version in effect for a date of loss; refuses two taking effect the same day. | Rule set versions |
| Payment | Turns *decision approved* into a payable; sends once; publishes *payment made*. | Payables |
| Policy edge | Gives terms as of a date, in our words, with their age; fails as *missing* (REQ1/SHAPE-5). | A dated copy |
| Bank edge | Sends once per key; gives a confirmation in our words, or *unconfirmed* with its age (REQ1/SHAPE-5). | No |
| Fact log | Delivers each fact at least once, in order per claim, with a key. | Facts |

No model imports another. The rules import only the shared exceptions. A check enforces both (SE1/D10).

## State

| State | Owner | Copies | Max staleness | While wrong, the user sees |
| ----- | ----- | ------ | ------------- | -------------------------- |
| Appraisal | Field assessment | The fact, held by the claim | None: facts do not change | A replaced appraisal marked replaced |
| Claim, decisions | Adjudication | None | — | — |
| Rule set version | Rule sets | None; a decision stores which | — | — |
| Policy terms | The vendor | Policy edge; each decision keeps what it used | 24 hours *(invented)* | The terms' age |
| Payable, paid loss | Payment | The claim shows paid loss, from *payment made* | 1 minute *(invented)* | The amount with its age |
| Whether money arrived | The bank | Payment's confirmation | 3 business days *(invented)* | "Sent, unconfirmed", with its age |
| Open claims, open payables | Computed, one per model | None | — | Two named counts (REQ1/WD-1) |

Where a copy and its owner disagree, the owner wins and the mismatch is a fault (SE1/D6).

## Seams and how they fail

- **Fact log.** A fact may arrive twice or late. The same key twice is one fact (SE1/D4). A reader more
  than 1 minute behind *(invented)* raises an alert. A field a reader lacks is a change to the fact's
  contract, agreed by both owners; the reader does not go and look.
- **Policy edge.** Timeout 5 seconds *(invented)*. On failure the claim says terms are missing. It never guesses.
- **Bank edge.** Send carries the payable's key. Unconfirmed is a state with an age, not an error.

## One claim, start to finish

```
notice -> claim opened -> [appraisal signed] -> decide -> approved, twice if large
       -> [decision approved] -> payable -> sent -> [payment made] -> closed
```

Bracketed steps are facts crossing a border. If *appraisal signed* names an appraisal it replaces, the
claim marks its decision out of date and publishes that; payment holds what is unsent; the adjuster
decides again, and the difference is a supplement (REQ1/AD-4).

## One-way doors

Each fact's contract, once another model reads it. The stored form of a decision, kept 7 years
*(invented)*. Every rule set version, kept runnable as long (REQ1/AD-2): a carry nobody has priced
(SE1/D12). The lead of the model on the other side reviews each before first use (SE1/D11).

## Decisions

- **Three models, one deployable** — REQ1/SHAPE-1. Rejected: a service per model. The border is in
  meaning, and 23 users do not need the network's failures.
- **Facts, not shared records** — REQ1/SHAPE-2, REQ1/AD-4. Rejected: one claim record with columns per
  group. That is the spreadsheet that caused the pain.
- **Rules as reviewed, versioned code** — REQ1/SHAPE-3, REQ1/RU-1. Rejected: a rule editor for the
  underwriter. It skips the argument the rules need. Open until the underwriter answers.
- **Lateness guarded by the claim, not passed to the rules** — REQ1/SHAPE-4, REQ1/NT-1. Price: a rule
  that puts a dollar figure on lateness changes REQ1/AD-2 and the stored decision.
- **Current state stored, facts logged** — REQ1/AU-1. Rejected: rebuilding every claim from its events.
  The audit follows a payment back to its inputs; it does not ask what a claim looked like on a day.

All *(inferred)*: no client has read them.
