# Resource-oriented (REST): a library consortium's public API for outside apps

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

## The problem

Fourteen public library services share one catalogue. Outside developers want to build on it: a transit
app that shows the nearest branch with a copy on the shelf, a reading-list site that places holds. The
consortium will never meet most of them, cannot update their apps, and wants those apps to work for years,
through a change of library-system vendor. Requests arrive through caches the consortium does not run.
Descriptions change yearly; availability changes by the minute.

## Forces

SE1/D14's seven questions, asked of this problem.

| Ask of the problem | Here | Present? |
| ------------------ | ---- | -------- |
| Does anything change state, and who owns it? | The library system owns everything. Apps change only holds. Everyone else holds copies, so every copy needs an age. | Present, as copies |
| Is the model ours, or someone else's? | Two models. The vendor's stays behind one edge; the published one is the consortium's. | Present |
| Do many cases differ only in data? | Records, copies, branches, and holds are all read, linked, and reused the same way. | Present |
| Are there rules people argue about? | Who gets a copy next. The library system decides it; the API has no say. The rest is numbers. | Absent here |
| Does a word change meaning somewhere? | Twice. An identifier means the vendor's thing inside and ours outside. An answer about the catalogue is anyone's to reuse; one about a patron is nobody's. | Present, at two borders |
| More than one surface, or more than one source? | Hundreds of unknown apps and their intermediaries on one side; one source on the other. | Present, strongly |
| Is history a requirement, or will outsiders extend it? | Outsiders build on it and keep addresses for years. | Present, strongly |

## Why this shape

The strong forces are strangers, years, and intermediaries. Strangers who keep references need addresses
that stay true. Intermediaries need operations whose meaning they know without knowing libraries, and
answers that say how long they last. Years need a published form that only grows. That is the
resource-oriented shape, and each part of it answers one of those.

The neighbour most often confused with it is **remote procedure calls sent over the same protocol**:
addresses named for actions, every call a POST, answers marked "do not store." It looks the same in a
browser. Tell them apart with two questions. Could a cache that knows nothing about libraries serve this
correctly? Does the client follow addresses, or build them?

The shape stops fitting if the only client becomes the consortium's own app, released together with the
server. Then nobody keeps an address, no stranger's cache sits between, and answers shaped for each screen
are the cheaper choice. It also strains if most work becomes one step that changes many things at once.

## Template

- **SHAPE-A** The API is these published things: ____, ____, ____. Each has one address that means it for
  good. *Force:* who keeps references we cannot update: ____. *Refuses:* addresses named for actions.
- **SHAPE-B** The same operations mean the same on every kind: ____. A read changes nothing; ____ is safe
  to repeat because ____. *Force:* which parties in the middle must act without knowing the domain: ____.
  *Refuses:* a per-app query language; reads with side effects.
- **SHAPE-C** Every answer says what it is, its age, who may reuse it and for how long (____ for ____,
  ____ for ____), and where related things are. Public answers are the same for everyone; private ones
  are ____. No answer depends on an earlier request. *Force:* things that age at different rates: ____.
  *Refuses:* clients building addresses; server-held sessions; a public answer that varies by asker.
- **SHAPE-D** The published model is ours and only grows. ____ owns ____; its model stays behind one edge.
  *Force:* what will be replaced while clients remain: ____. *Refuses:* internal identifiers in addresses;
  a version in every address; a second copy of ____'s decisions.

## Five likely changes, and where each lands

1. **Branches start publishing events and bookable rooms.** Reading them is a new kind, with its own
   handler and reuse time, and one link added to a branch's answer. No existing field changes. Booking a
   room is a second thing an app can change. That collides with a scope decision and goes to the client.
2. **The consortium replaces its library-system vendor.** The library-system edge, and the address book's
   mapping, remapped once. No address and no published field changes. If one must, REQ1/SHAPE-4 was not
   true. The new system must also say what changed since a point, or the mirror has no feed.
3. **Availability must be no more than 10 seconds old.** A new version of REQ1/CCH-1 and one number in
   the copy kind's reuse statement. No app changes. The cost lands at the source: the mirror's feed must
   run several times as often against the library system, and intermediaries share far less. Pushing
   changes to apps stays refused; at 1 second that refusal is what to reopen.
4. **Subject headings move to a new classification scheme.** A new field beside the old one in a record's
   answer; the old one marked as going for 12 months (REQ1/CMP-1).
5. **A phone app asks for a record with all its copies and branches in one answer.** This lands badly. It
   collides with REQ1/SHAPE-3 and goes to the holder. If accepted, it is a new addressable thing any app
   can ask for, and its reuse time is its shortest part's: a 24-hour record fetched every minute. Round
   trips on a phone are this shape's standing price. If the request keeps coming, ask whether the
   intermediaries are still doing the work that justifies it.

## Tells

- An address contains a verb.
- Every answer carries the same reuse statement, or "do not store."
- Clients build addresses by joining strings and identifiers; answers carry links nobody follows.
- A refusal arrives marked as a success, with the error in the body.
- The address carries a version number that rises with each release.
- A public answer differs depending on who asked.

## How this was checked

A blind reader was given the requirements without the glossary, mission, or shape, and asked for a shape.
It proposed a hypermedia public API over a translated copy of a system of record, which is this shape. It
also said it was led: several requirements spell the published surface, because here the surface is the
product. What changed: the pain now states the facts those requirements rest on (built addresses that
broke, a network that reused a stale page); the public and private line and the queue's owner moved into
the shape items; hold timing, repeat requests, a hold's address after it ends, and field removal were
made exact; search got a requirement; changes 1 and 3 now say what they cost; the design says the inside
is a full mirror and why.
