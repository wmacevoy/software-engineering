# Exemplars

Invented problems, each chosen because its forces call plainly for one well-known fundamental shape
(SE1/D14). They show what a statement of that shape looks like and how it follows from the problem. They
are not part of the guide's principles, and nobody copies them at a release.

Drafted by agents (Claude Fable 5.2) on 2026-11-11, on the branch `shape-choice`. **Nothing here was built
or measured, and every number is invented.** No person has read them through yet.

## What each one holds

- `README.md`: the problem, SE1/D14's seven questions answered for it, why this shape and its nearest
  neighbour, a template of shape items with blanks (lettered `SHAPE-A`, so nobody reads them as
  requirements), five likely changes and where each lands, tells of the name used without its purpose, and
  how it was checked.
- `REQUIREMENTS_v1.md`: a small working set's requirements, with the fundamental shape written as `SHAPE-1`
  and on, each naming its force, what it refuses, and its judge.
- `DESIGN_v1.md`: the mechanism, citing the shape items, with the state and its owners.

## How they were made

Three agents per exemplar. One drafted the three files from a seed problem. A second, the blind reader, was
given only the requirements, with the glossary, mission, and fundamental shape removed, and asked to derive
a shape from the problem, not knowing the intended one. A third compared the two and revised the files, and
was told to change the problem, not the shape section, where the force was not really there.

The blind reader read the requirements as first drafted. No reader has seen the revised text, so the
"agreed" column below describes the first draft.

| Shape | Problem | Blind reader | What it named, and the doubt left |
| ----- | ------- | ------------ | --------------------------------- |
| [Domain-driven design](shapes/domain-driven-design/README.md) | crop-insurance claims adjudication | partly | Two contexts, not three: it saw no need for the agronomists' own model. Two requirements were added to carry that border; whether they do is untested. |
| [Hexagonal](shapes/hexagonal/README.md) | a water utility's outage notifier | yes | "A functional core with ports and adapters." May read as the same shape as the functional-core exemplar. |
| [Functional core, imperative shell](shapes/functional-core/README.md) | a financial-aid eligibility calculator | yes | As much a data-driven decision table as a functional core. |
| [Vertical slices](shapes/vertical-slices/README.md) | a small town's resident services site | yes | The reader called it a modular monolith with one module per department. Rests on two assumptions not yet asked of the client. |
| [Modular monolith](shapes/modular-monolith/README.md) | a veterinary clinic's scheduling, records, and billing | yes | One shape item, on how a handover is recorded, is close to mechanism. |
| [Transaction script](shapes/transaction-script/README.md) | a food bank's back-office tool | yes | Clean only because three absences are assumed, so the shape is marked provisional. |
| [Active record / table module](shapes/active-record/README.md) | a makerspace's membership and equipment booking | yes | "Forms over data." One booking rule reads three kinds of record and is checked only at save. |
| [Data-driven registry](shapes/data-driven-registry/README.md) | a field station's thirty instrument types | yes | Rests on every conversion being a multiply and an add; if not, it becomes plug-ins. |
| [Pipes and filters](shapes/pipes-and-filters/README.md) | a bird survey's observation ingest | yes | A 15-minute receipt pulls toward handling one submission at a time, which the shape refuses. |
| [CQRS](shapes/cqrs/README.md) | a transit agency's schedule system | yes | The reader chose it for each side working while the other is down, not for the force CQRS is named for. |
| [Event sourcing](shapes/event-sourcing/README.md) | a credit union's member share ledger | yes | Whether an entry may ever be erased is open, and can break the first shape item. |
| [Actors](shapes/actors/README.md) | a timed charity auction | partly | The forces single out one writer per lot, not the mechanism: a lock per lot would meet most requirements. |
| [Microkernel / plugin](shapes/microkernel/README.md) | a citation manager with volunteer extensions | yes | The requirements use the shape's own nouns, so the agreement is weak. Styles may be data, not plug-ins. |
| [Resource-oriented (REST)](shapes/resource-oriented/README.md) | a library consortium's public API | yes | Several requirements are the shape in plain words, so another team could hardly satisfy them differently (SE1/R5). |

## What the run showed, and did not

- **The forces rarely single out one named shape.** Most blind readers answered with a combination: a
  functional core with ports, a registry with a pure check at the border. The names overlap more than a list
  of fourteen suggests, and the forces were what the readers agreed on.
- **Several fits rest on assumptions marked "not yet asked".** A happy path is one where the client has
  already answered; these are happy paths if the answers come back as hoped.
- **They are long.** The files run two to three times the length asked for, about 61,000 words together.
- **Same family, one run each.** The drafter, the reader, and the reviser are one model family, with the
  guide's quick reference in context. Agreement between them is weak evidence.
