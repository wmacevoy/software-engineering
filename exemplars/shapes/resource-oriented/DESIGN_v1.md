# Design — v1: a library consortium's public API for outside apps

An invented exemplar. Nothing was built or measured. How we intend to satisfy REQUIREMENTS_v1, and what
we rejected. Every mechanism here can be replaced without renegotiating a requirement (SE1/R5).

## Components and the dependency rule

| Component | Layer | Kind | Contract (one line) | Holds state? |
| --------- | ----- | ---- | ------------------- | ------------ |
| Published surface | 3 | I/O | HTTP: one handler per kind; read on every kind, create and remove on holds only (REQ1/SHAPE-1, REQ1/SHAPE-2) | No |
| Representation | 2 | pure | Turns a thing into its published form with age, links, and a reuse statement (REQ1/SHAPE-3) | No |
| Address book | 2 | state | Consortium address to library-system identifier, and back; also moved and gone. Backed up: it is the only state that is ours alone | Yes |
| Catalogue mirror | 1 | state | A full dated copy of records, copies, branches; it can be rebuilt from the library system (REQ1/AGE-1, REQ1/SHAPE-4) | Yes |
| Library-system edge | 1 | I/O | The only code that speaks the vendor's model (REQ1/SHAPE-4) | No |

A component depends only on lower layers. Only the library-system edge imports the vendor's client; a
check on imports enforces it. Intermediaries are part of the design but not ours: the surface is written
so that they are correct without knowing us.

## State

| State | Owner (authoritative) | Copies | Max staleness | While wrong, the user sees |
| ----- | --------------------- | ------ | ------------- | -------------------------- |
| Records, branches | Library system | Mirror; intermediaries; apps | 24 h after the mirror; mirror refreshed nightly | An old description, with its age |
| Availability | Library system | Mirror (fed every 30 s); intermediaries | 60 s from the library system while it is reachable (REQ1/CCH-1) | A copy "on shelf" that just left; age shown; unknown after 15 min (REQ1/AGE-1) |
| Holds and the queue | Library system | None kept by us; never shared | 0: read through on each request | Nothing stale; refused while the library system is down |
| Addresses | Address book (ours) | Stored in every app, for years | Never: an address is not reassigned (REQ1/LNK-1). A hold's entry is deleted when the hold ends | Moved, or gone for good |
| Hold request names | Address book, 24 h | None | n/a | A repeat returns the first hold (REQ1/HLD-2) |

The mirror and the library system will disagree. The library system wins, and the answer's age says by
how much (SE1/D6).

## Essential complexity

- An address outlives the identifier behind it, so the two are kept apart (REQ1/LNK-1, REQ1/SHAPE-4).
- Availability and description age at different rates, so a record's answer links to its copies and does
  not contain them (REQ1/CCH-1).
- A reply can be lost, so creating a hold carries the app's own request name (REQ1/HLD-2).
- Some answers are private, so the reuse statement is computed per kind and never defaulted (REQ1/PRV-1).

## Seams and how each fails

- **App to surface.** The published contract: addresses, the four operations, the fields per kind, the
  refusals of REQ1/ERR-1. Fails as one of those five refusals, each with its own status and a
  machine-readable body. A conditional read (REQ1/CCH-2) answers "unchanged" with no body.
- **Surface to intermediaries.** The reuse statement and a validator on every read; the reuse time on an
  availability is 60 s less its age, and never below zero (REQ1/CCH-1). Fails silently if an
  intermediary ignores it; the answer's own age field is the only defence.
- **Mirror to library-system edge.** "Give me what changed since sequence N." Fails by timeout after 5 s;
  the mirror keeps serving and its age grows. A change that names an unknown branch is set aside and
  reported.
- **Surface to library-system edge, for holds.** Place, read, cancel, each with a 3 s timeout shorter than
  the app's. Not retried here; the app retries with the same request name. Fails as "cannot be reached."

## One request, start to finish

```
GET /copies/c-7Q2M            (address found in a record's answer)
 -> address book: known? moved? gone?
 -> mirror: copy, branch, availability, age 22 s
 -> representation: fields + links {record, branch} + age 22 s + "public, reuse 38 s" + validator
 <- 200; an intermediary answers the next 38 s of the same request without us
```

Placing a hold: the app creates under the patron's holds with its request name; the surface checks key
and permission, the address book checks the name, the edge places it, the address book mints the hold's
address, and the answer says "private."

## One-way doors

The address form, the field names, and the meaning of each field. Each is reviewed by an outside
developer before publication, who does not share our knowledge of the library system (SE1/D11).

## Decisions

- **Opaque minted addresses, not the vendor's numbers** — REQ1/LNK-1, REQ1/SHAPE-4 — rejected: reusing
  vendor identifiers, which is simpler until 2028.
- **Links, not embedding** — REQ1/CCH-1, REQ1/SHAPE-3 — rejected: a record containing its copies, which
  would force the whole answer to 60 s.
- **No version in the address; additive change only** — REQ1/CMP-1 — rejected: `/v2/`, which abandons
  every stored address.
- **Rejected: operation endpoints** such as "find and hold" — refused by REQ1/SHAPE-1; fewer round trips,
  but nothing an intermediary can share.
- **Rejected: a client-chosen query language** — refused by REQ1/SHAPE-2; it serves known apps well and
  shared caches not at all.
- **A full mirror, not a pass-through that keeps recent answers** — REQ1/AGE-1 needs every record
  answered while the library system is down — rejected: passing reads straight through, which also
  publishes the vendor's load limits. The mirror's feed is a contract a new vendor must meet.

## Deferred

- Not yet: cancelling the mirror's copies at intermediaries when a record is withdrawn — wait for a
  complaint that 24 h is too long.
