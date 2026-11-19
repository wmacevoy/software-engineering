# Hexagonal (ports and adapters): a water utility's outage notifier

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

A water utility must tell the right people when water goes off. One question, "who must be told about this
outage, and how", is asked from three places: the dispatcher's screen, a telemetry feed, and a nightly run
for planned work. The answer goes out as text message, email, or phone call, through outside carriers whose
contracts end. The rules behind the answer are argued over: critical customers, quiet hours. Today each asker
has its own copy of the rule, and the copies disagree.

## Forces

SE1/D14's seven questions, asked of this problem.

| Ask of the problem | Here | Present? |
| ------------------ | ---- | -------- |
| Does anything change state, and who owns it? | Dispatch owns outages; the customer record owns contacts. The notifier owns only its record of attempts. | Weak |
| Is the model ours, or someone else's? | The rule is ours. Carriers' statuses and the feed's signals are theirs. | Present |
| Do many cases differ only in data? | Three channels and two kinds of outage. Too few to need a table. | Absent |
| Are there rules people argue about? | Who is critical, what waits for morning, when to try the next channel. | Present |
| Does a word change meaning somewhere? | Only at the carriers: their "delivered" is not our "confirmed". | Weak |
| More than one surface, or more than one source? | Three askers in, three channels out, carriers that change. | Strong |
| Is history a requirement, or will outsiders extend it? | Attempts are kept for the regulator. Nobody outside reads the format or adds to the system. | Absent |

## Why this shape

One argued rule sits between several surfaces that change on someone else's schedule. That calls for the
rule in one place that knows none of them, and a contract at each edge stated in the rule's own words.

The neighbour most often confused with it is the layered shape: screen, logic, data. Both have a middle. In
layers the logic depends on the store beneath it. Here the store is one more outside thing, and every
dependence points at the decision. The test: can the decision run on a recorded outage with no store and no
carrier? If not, it is layers with new names.

It stops fitting when the edges stop varying. With one asker and one carrier on a ten-year contract, a plain
procedure does the job and the ports are accidental complexity (SE1/D8). The same holds if the rule becomes
"tell everyone": nothing is left to protect.

## Template

Fill the blanks. Each item needs its force; without one, drop the item.

- **SHAPE-A** The decision "____" is made in one place, whoever asks. Force: ____ askers must agree, and the
  rule is argued over (REQ_/____). Refuses: an asker that answers for itself.
- **SHAPE-B** That decision imports no ____, ____, store, or clock; it takes values and returns values. Force:
  ____ will be replaced, and the replacement must be shown to change no answer (REQ_/____). Refuses: a
  convenient call out from the middle.
- **SHAPE-C** A port is a request stated in glossary words: "____". An adapter is the one place ____'s words
  are translated. Force: ____'s model is theirs and changes without asking. Refuses: their codes stored or
  passed inward as they arrive.
- **SHAPE-D** This system owns ____ and nothing else; ____ and ____ are read, never corrected. Force: an owner
  already exists. Refuses: a local fix to someone else's record.

## Five likely changes, and where each lands

| Change | Lands in |
| ------ | -------- |
| The text message carrier is replaced when its contract ends. | A new text carrier adapter. The decision is untouched; 20 recorded outages replay the same (REQ1/CAR-1). |
| The regulator requires schools to be told of any outage over 4 hours. | The decision's rules. Awkward: "school" is a new noun and a flag only the customer record can supply, so the first step is a request to another owner, and the shape does not shorten it. |
| Field crews report outages from a phone app. | A new asker adapter, if the report goes through dispatch and gets its identifier. If a crew may declare an outage itself, that is a requirement first (REQ1/NOT-3 rests on the identifier); no adapter can answer it. |
| Push notification through the utility's app becomes a fourth channel. | A new carrier adapter and the glossary's Channel. Where push falls in a contact's order is the customer record's to say. The attempt record takes it as a value. |
| The telemetry supplier renames its signals in an upgrade. | The telemetry adapter. Nothing else. |

A change that lands in two adapters and the decision at once says a port is stated in the wrong words.

## Tells

- A port named after a product, or with a carrier's field in its signature.
- An adapter that decides something: it picks recipients, or skips quiet hours.
- A port with one adapter, no test double, and no outside system that could change.
- The decision's tests need a store or a network to run.
- Swapping a carrier produces a diff outside its adapter.

## How this was checked

A blind reader, given the requirements without the glossary, mission, or shape, proposed one pure decision
with sources and carriers at the edges, which is this shape, plus an append-only record of attempts that
drives sending. It said the problem does not single out how follow-ups are driven; the design now says so.
Because of it, "confirmed" means one thing and a dispatcher "declares"; an outage has dispatch's identifier;
the 3-year record keeps contact identifiers, not numbers; critical customers are exempt from quiet hours;
the printed list comes from the same decision; and two changes above admit where they land badly.
