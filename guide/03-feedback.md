# 3. Feedback

How you find out you are wrong: what a test costs, which loop catches which error, why software has
to build its own warning signals, and what happens to a signal once it becomes a target. (How to
write tests worth trusting is [6. Testing](06-testing.md).)

---

### <a id="f1"></a>SE1/F1. The cost of a test decides the method

*Since v1.0 (2026-10-20).*

> **Quick:** Where a test costs a million dollars, front-load analysis and sign-off; where it costs a second, loop. The cost is per decision, not per project: a route handler loops, a schema with real data under it gets care.

You cannot build a second bridge to see whether the first one stands. A wind-tunnel hour is
expensive, a chip mask set is expensive, a recall is catastrophic. So those disciplines front-load
everything — analysis, simulation, review, sign-off — before anything is cut. That is not a bad
habit; it is the correct response to a test that costs a million dollars and takes a year.

Software tests can be free, run in a second, and run ten thousand times a day. Nearly everything
filed under "agile" is downstream of that single fact.

The cost is **per decision, not per project.** Changing a route handler takes seconds to verify.
Changing a schema with real data under it does not. A leaked private key cannot be unleaked. A
published interface with users on it is a promise. So you run a careful, front-loaded process around
the decisions that are expensive to test, and fast loops around the cheap ones — and that can change
twice in an afternoon ([SE1/W4](08-work.md#w4)).

> **Ask:** "What does it cost to find out we are wrong about this — and to undo it?"

### <a id="f2"></a>SE1/F2. The cost of a test is designed, not given

*Since v1.0 (2026-10-20).*

> **Quick:** The toolkit: pure functions with state at the edges, an injected clock, seeded randomness, faults on demand, one-command reset, conformance checked from outside, logs recording each decision's inputs. It multiplies against every future change. Hard to test is information about the design.

Lowering it is ordinary engineering work with a known toolkit:

- pure functions, with state pushed to the edges ([SE1/D7](05-design.md#d7));
- deterministic seeds, and an **injected clock** — the current time passed in as an argument
  instead of read from the system — so a failure is the same failure tomorrow;
- faults driven on demand through a **control plane** — a side channel, such as a test-only
  endpoint, that tells a component to be slow, down, or wrong — instead of waited for;
- one command that returns the whole system to a known state;
- **conformance** checkable from outside: a test suite that any implementation of an interface must
  pass, run without reading that implementation's source;
- logs that record the inputs that drove each decision, so a failure explains itself.

**Lowering the cost of a test is often the highest-leverage work available, because it multiplies
against every future change.** And the inverse is diagnostic: *if something is hard to test, that is
information about the design, not about testing.*

> **Ask:** "What would make this cheap to test — and what does its being expensive say about the
> design?"

### <a id="f3"></a>SE1/F3. Push each class of error down to the cheapest loop that can catch it

*Since v1.0 (2026-10-20).*

> **Quick:** Loops by cost: type checker, running it, unit, integration, review, client demo, production. When something slips through, ask which cheapest loop could have caught it and put a check there. "Wrong product" is caught only by a person at a demo.

Testing is one feedback loop among several. Each has a cost, a latency, and a fidelity, and each
catches a different class of error:

| Loop                  | Latency  | Catches                                                     |
| --------------------- | -------- | ----------------------------------------------------------- |
| Compiler, type checker, linter | instant | typos, wrong types, banned patterns — and style, so review needn't |
| Running the thing     | seconds  | "it doesn't work at all"                                    |
| Unit test             | seconds  | broken logic, regressions                                   |
| Integration test      | minutes  | wrong assumptions between components                        |
| Human review          | hours    | unclear intent, missing cases, bad design                   |
| Client demo           | days     | building the wrong product                                  |
| Production telemetry  | live     | everything you didn't imagine — at the worst possible price |

Some errors are catchable *only* by an expensive loop. No test suite in the world detects "we built
the wrong thing." Only a person looking at the running thing does.

> **Ask:** "What is the cheapest loop that could have caught this?"

### <a id="f4"></a>SE1/F4. Nothing has mass, so build the signals

*Since v1.5 (2026-11-04).*

> **Quick:** Nothing sags or cracks: a bad design holds itself up at full speed with the tests passing. Every signal a physical structure gives for free must be built on purpose. If this were wrong, what would tell us, and when?

Mass supplies error signals for free: a bad structure sags, cracks, or falls down, and nobody has to
be clever to notice. **Software has no gravity, so nothing collapses to tell you.** A bad design
holds itself up indefinitely, at full speed, with the tests passing. The one gravity a project makes for
itself ([SE1/W14](08-work.md#w14)) is a cost, not a signal.

Every feedback loop in this chapter exists to replace a signal that mass would have given away. None
of them arrive by default.

> **Ask:** "If this design were wrong, what would tell us — and when?"

### <a id="f5"></a>SE1/F5. When a measure becomes a target, it stops measuring

*Since v1.0 (2026-10-20).*

> **Quick:** Aim at coverage and get tests with no assertions; at velocity and estimates inflate; at "every requirement has a test" and get tests that assert nothing. Keep the reason attached to the rule wherever it appears; ask how you would cheaply fake it.

Not because people are dishonest. Structurally: the measure was a proxy for something you cared
about, and optimizing the proxy detaches it from the thing.

- Aim at coverage percentage, and you get tests with no assertions.
- Aim at velocity, and estimates inflate.
- Aim at uptime, and incidents get reclassified as maintenance.
- Require "every requirement has a test that names it," and you will get tests that name the
  requirement and assert nothing.

The only defense is to keep the *reason* attached to the rule everywhere the rule appears. A
practice whose purpose has been forgotten is already being gamed — including by people who think
they are following it.

> **Ask:** "If this were graded, what is the cheapest way to fake it?"

### <a id="f6"></a>SE1/F6. Give a hard problem a toy to experiment on

*Since v1.9 (unreleased).*

> **Quick:** Where checking a change to a domain takes longer than making it, keep a toy beside it: small, like the real problem in the way that matters, pinned to the real tools, saying what it leaves out. Try whole ideas there in minutes; believe them only once they have run on the real thing.

Sometimes the cheapest loop for a whole idea ([SE1/F3](#f3)) is not inside the real system at all.
When one run of a domain takes an hour, needs real machines or real data, or cannot be shown
outside the team, people stop trying ideas on it. That is what makes a domain **hard**: checking a
change to it takes longer than making the change. A toy is a small problem kept beside the hard one.
It is like the hard one in the way that matters, and a whole idea (a new tool, a new shape, a new
kind of check) runs on it end to end in minutes.

A toy is not a spike ([SE1/U2](02-unknowing.md#u2)), which answers one question and is thrown away.
A toy is kept, and many questions are asked of it. Nor is it a mock ([SE1/T6](06-testing.md#t6)),
which stands in for a dependency inside a test: a toy stands in for the problem. Like a mock,
though, it is a falsehood about the real thing, chosen on purpose ([SE1/U4](02-unknowing.md#u4)),
and wrong in places from the day it is made. Five rules keep it honest:

- **It says what it is for and what it leaves out:** the domain it serves, what is too costly to
  try there, and what the toy lacks. "It worked in the toy" says nothing about what the toy leaves
  out.
- **Tools go one way, ideas the other.** The toy uses the real project's tools, pinned to a version,
  so that any difference between the two shows. Ideas go from the toy to the real project and are
  tried again there. The toy's code is written again there, never copied as it is.
- **What a toy shows is a finding, and is marked as one:** in FINDINGS as seen in the toy, until it
  has run on the real thing.
- **It lives in `dev/toy/<domain>/`**, beside the working set ([SE1/W10](08-work.md#w10)). A toy
  with readers of its own, such as a course, gets a repository of its own, which `dev/toy/` names.
- **At most one per hard domain.** A domain where a change is checked as fast as it is made is its
  own toy, and so is a simple one ([SE1/D15](05-design.md#d15)).
  A toy is carried like any other code ([SE1/D12](05-design.md#d12)), so delete it when the domain stops being hard.

From the field: a tool that proves C++ classes keeps a public toy beside the larger system it
proves, a coffee machine of four small domains. Collections, sealed proofs, and a list of hints for
a small model were each tried on the toy in minutes before the slower real check. The cost was
drift: for a day the toy's lessons and its copy of the tool used different names, and the pin is
what showed it.

> **Ask:** "Where can I try this whole idea in five minutes, and what does that place leave out?"


---

Next: [4. Requirements](04-requirements.md) — where the problem comes from.
