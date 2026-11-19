# Requirements — v1: a library consortium's public API for outside apps

An invented exemplar. Nothing was built or measured, and every number is *(invented)*.

Client: the consortium's digital services librarian · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

| Term | Meaning |
| ---- | ------- |
| Consortium | The 14 public library services that share one catalogue and one library card. |
| Branch | One building a patron can visit, with opening hours and a pickup desk. |
| Record | The catalogue's description of one edition of one work: title, author, format, subjects. |
| Copy | One physical item of a record, kept at one branch. |
| Availability | Where a copy is now: on the shelf, on loan with a due date, in transit, or withdrawn. |
| Hold | One patron's request for the next free copy of a record, to collect at a named branch. |
| Patron | A person with a library card. |
| App | Software written outside the consortium that reads the catalogue or places holds. |
| Developer | Whoever wrote an app. The consortium has usually never met them. |
| Key | What a developer registers for. It names an app, so one app's requests can be told from another's. It proves nothing. |
| Address | The name of one record, copy, branch, or hold, as an app stores it and asks for it. |
| Entry address | The one address a developer is given. Every other address is found from it. |
| Intermediary | Anything between an app and the consortium that may keep and reuse an answer, run by someone else. |
| Library system | The vendor's system the branches work in. It decides who gets a copy and when. |
| Reuse statement | The part of an answer that says who may reuse it and for how long. |
| Age | How long ago the library system said what an answer says. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* Anyone can build something useful on the consortium's catalogue
  without asking, and it keeps working after the people who built it have moved on. Judge: the digital
  services librarian, on the list of registered apps and which still work, at the yearly members' meeting.
  Veto: an app that worked last year fails this year and nobody outside was told.

## Fundamental shape

Resource-oriented (REST). Held by: the consortium's systems architect. The holder proposes a change; the
client makes it, in a new version. The name is borrowed for two things: operations an intermediary
understands without knowing libraries, and answers that carry their own addresses, so the consortium can
move things under apps it cannot reach.

- **SHAPE-1** *(since v1)* *(judged)* The API is the glossary's four things, published. Each record, copy,
  branch, and hold is a resource: a thing with one address that never comes to mean another thing. A
  resource here is for letting a stranger keep a reference for years. Nothing is named after what an app
  wants to do. Force: developers store addresses in apps the consortium never sees and cannot update
  (REQ1/LNK-1). Judge: the holder, at every change to the published reference, by setting the list of
  addresses beside the glossary.
- **SHAPE-2** *(since v1)* *(judged)* The same few operations mean the same thing on every kind: read,
  create, remove. A read changes nothing. Read and remove are safe to repeat, and create is made safe by
  the app's own request name. Force: intermediaries the consortium does not run must handle answers
  correctly knowing nothing about libraries (REQ1/CCH-1), and a phone that lost the reply will ask again
  (REQ1/HLD-2). Judge: the holder, at review, by asking of each new operation what an intermediary would
  do with it.
- **SHAPE-3** *(since v1)* *(judged)* Every answer explains itself: what it is, its age, who may reuse it
  and for how long, and the addresses of what it relates to. A public answer is the same whoever asks; a
  private one is for the asker only, and the two never share an answer. An app follows addresses it was
  given and never builds one. No answer depends on an earlier request. Force: availability changes in a
  minute and a record in a year, the intermediary has only the answer to go on (REQ1/CCH-1, REQ1/PRV-1),
  and the consortium must be free to move things under an app it cannot reach (REQ1/LNK-2). Judge: the
  holder, twice a year, by running a client that knows only the entry address.
- **SHAPE-4** *(since v1)* *(judged)* What is published is the consortium's model and a promise. It grows
  by addition; a field leaves only after notice (REQ1/CMP-1). The library system owns the catalogue and
  the queue for a copy: we publish copies of what it says, with an age, and decide nobody's place. Its
  names, numbers, and states stay behind one edge. Force: apps outlive vendor contracts, the library
  system is up for tender in 2028, and a patron at a desk must not be jumped (REQ1/CMP-1, REQ1/HLD-1,
  Assumptions). Judge: the holder, at every change, from where the diff lands and from the published
  reference's diff.
- **Says no to:** an address named for an action, such as "search and hold" or "renew all" (it has no
  meaning to an intermediary and no thing a stranger can keep); a query language that lets each app choose
  its own fields and joins (good for an app we know, but no two answers are the same, so none can be
  shared); answers shaped for one app's screen; a public answer that varies with the key; a server that
  remembers where an app was in a list; the library system's own identifiers in an address (they end with
  the contract); a version number in every address (raising it breaks every stored address at once); a
  hold accepted now and placed later (that is a queue of our own); pushing changes to apps.
- **Exceptions:** search results (REQ1/SRC-1) are a list computed on request, not a thing in the
  glossary; they still have an address and a reuse statement, because the same question is asked
  thousands of times.

## The pain

Today there is no public way in. Eleven apps *(invented)* are known to read the catalogue by copying the
public website's pages. They build each page's address from the vendor's catalogue number. When the
website was reorganised last year, every one of them broke on the same day. The app's users phoned their
branch, the branch phoned the digital services librarian, and she said "it is not ours, we cannot fix it."
One transit app asked for the same pages every minute in March, changed or not, and the catalogue was slow
for an afternoon. A school network kept a page for a day and showed pupils copies on the shelf that had
gone. Developers who ask first are sent a vendor export format nobody outside can read.

## People this touches

- **Developers** of outside apps: hobbyists, a university class, a city transit app, a reading-list startup.
  Most never contact the consortium.
- **Patrons** using those apps, who do not know or care who wrote them, and who blame the library.
- **Patrons who use no app.** A hold placed through an app must not jump the queue ahead of theirs.
- **Branch staff**, who answer the phone and pull held copies from the shelf.
- **The digital services librarian**, who registers keys and gets the call.
- **Operators of intermediaries**: phone carriers, school networks, the developers' own servers.
- **The library system's vendor**, whose system takes the load and whose contract ends in 2028.

## Requirements

- **LNK-1** *(since v1)* An address issued for a record, copy, or branch still answers five years later
  *(invented)*: with the same thing, with the address it moved to (two records merged into one), or with
  a statement that it is gone for good. It never answers with a different thing. A hold's address lasts
  while the hold does; afterwards it answers "no such thing," and nothing about the hold is kept.
- **LNK-2** *(since v1)* The consortium can reorganise its addresses, and an app that knows only the entry
  address and uses only addresses found in answers does not break. Such an app can reach every record,
  copy, and branch, and can place a hold.
- **SRC-1** *(since v1)* An app can ask for the records matching words in a title, author, or subject. The
  answer lists their addresses, is the same whoever asks, and may be reused for 1 hour *(invented)*.
- **CCH-1** *(since v1)* Every answer to a read carries its age and a reuse statement: 24 hours for a
  record or a branch, 60 seconds for a copy's availability *(invented)*. An intermediary that obeys it,
  knowing nothing else, adds at most that long to the age the answer states. An availability already
  older than 60 seconds may not be reused at all.
- **CCH-2** *(since v1)* An app holding an earlier answer can ask whether it has changed. If it has not,
  the reply is under 1 kB *(invented)* and renews the reuse statement, so asking every minute is cheap for
  both sides.
- **HLD-1** *(since v1)* An app acting for a patron, with that patron's permission, can place a hold on a
  record for pickup at a branch, read it, and cancel it. The hold has its own address, given when placed.
  Its place in the queue is the one the library system gives it at the moment the library system accepts
  it, as for a hold placed at a desk.
- **HLD-2** *(since v1)* An app names each request to place a hold. Repeating a request under the same
  name within 24 hours *(invented)*, because the reply was lost, gets the first hold back. One hold
  exists. A different name is a different hold.
- **PRV-1** *(since v1)* An answer about a patron or a hold says that nobody but the asker may reuse it,
  and is given only with that patron's permission; knowing a hold's address is not enough. Nothing about
  a patron appears in an answer about a record, copy, or branch.
- **CMP-1** *(since v1)* An answer an app understood on the day the app was written, it still understands.
  Fields are added and never given a new meaning. A field is removed only after the answer itself has
  marked it as going for 12 months *(invented)*.
- **ERR-1** *(since v1)* A refusal says, in a form a program can read, which it is: no such thing, gone
  for good, not permitted, too many requests (with when to ask again), or the library system cannot be
  reached. A refusal is never dressed as a success.
- **AGE-1** *(since v1)* While the library system cannot be reached, records and branches are still
  answered. Availability is answered with its age, and past 15 minutes *(invented)* says unknown. Holds
  are refused, with when to try again.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| An app's request | Nothing happens. | Answered as asked; a hold repeat is REQ1/HLD-2. | Refused, saying which part (REQ1/ERR-1). | An address the app made up gets "no such thing"; guessing is not rewarded. |
| A key | Reads allowed at 60 a minute per source *(invented)*; holds refused. A school behind one source shares that limit, and its apps are told to get a key. | n/a | Refused as not permitted. | A key shipped in an app can be copied. The copy shares the key's limit; the developer is told by email if one is on file. |
| A patron's permission | Holds refused. | Expired: refused, and the app is told to ask the patron again. | Refused. | Permission for one patron used for another: refused and logged. |
| The library system's catalogue and availability | REQ1/AGE-1. | Age is shown in the answer. | A copy at a branch that does not exist is left out and listed for the digital services librarian. | "On shelf" unchanged for 90 days *(invented)* is listed for the digital services librarian, not hidden. |
| An intermediary | The app reaches us directly. | n/a | Ignores the reuse statement: we cannot stop it; the answer's own age lets the app see it. | Serves one patron's hold to another: prevented only by REQ1/PRV-1 being obeyed; see Assumptions. |

## Operating envelope

- **Scale:** 60 branches, 1.2 million records, 4 million copies, 300 keys, 2 million requests a day; in two
  years 1,000 keys and 10 million a day *(all invented)*. No one-file download of the catalogue: an app that
  wants all of it follows addresses at its key's limit.
- **Speed:** 95% of reads answered within 300 ms at today's peak of 200 requests a second, and at 1,000 a
  second in two years, measured from outside *(invented)*.
- **Recovery:** REQ1/AGE-1 while the library system is down. The API itself is brought back by the systems
  team within one hour. A confirmed hold lives in the library system; what we must not lose is its address.
- **Availability:** reads 99.5% a month, for developers, measured from outside; a published maintenance
  hour on Sunday mornings *(invented)*. Holds are available when the library system is.

## Assumptions (K4s), read back to the client

- "We're assuming the library system will be replaced or re-tendered in 2028, and apps must not notice.
  True?" — not yet asked
- "We're assuming intermediaries obey a reuse statement that says an answer is private. True enough to put
  a patron's holds behind?" — not yet asked
- "We're assuming a withdrawn record's address should say gone, not vanish. True?" — not yet asked

## Scope decisions

- Holds are the only thing an app can change — loans, renewals, and fines carry money and disputes.
- One catalogue for all 14 services, with no per-service view — the card is already shared.
- Keys are free and given without review — the mission says "without asking."

## Non-goals

- Not building an app, a website, or a search page — others will.
- Not building answers tailored to one app — an answer only one app asks for is shared by nobody.
- Not telling apps when something changes — an app asks again (REQ1/CCH-2).
- Not publishing loan history or reading habits — the safest record is one never published.

## Not yet answered

- How a patron gives an app permission, and takes it back — the consortium's privacy officer, before any
  hold work starts.
- Whether e-book licences are copies — the collections committee, by January.
- What request limit a key gets — the systems team, after a month of real use.
