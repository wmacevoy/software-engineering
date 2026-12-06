# v1.9 proposal for lighter adoption and faster feedback

Let a team adopt one SE1 practice on a real change and stop when it has solved the problem. The
first candidate is a small package whose callers already need a dependable claim about its
behavior. Publish the claim, check it at the boundary, and see whether a fresh contributor can
use it. A full working set remains available when the project needs to recover or preserve
decisions across work. [SE1/P4](../../guide/01-purpose.md#p4) · [SE1/D15](../../guide/05-design.md#d15) · [SE1/W12](../../guide/08-work.md#w12)

## Reduce the mandatory work

| Current instruction | Proposed change | What would justify keeping the instruction |
| --- | --- | --- |
| Load the full Quick Reference on each start and after compaction. | Keep it searchable by principle ID. Automatically load the short instructions about authority, sources, checks, and handoff. | A shorter context makes contributors miss a material rule they followed with the full reference. |
| Find a versioned requirement and read the working set before ordinary work. | Let a clear issue and observable result carry a small, reversible change. Record a durable, versioned requirement when other work needs to rely on that promise. | A later contributor cannot reconstruct the behavior to preserve or finds conflicting decisions. |
| Stop for a broad list of action types. | Ask when the decision belongs to someone else or would be costly to reverse. Keep concrete examples for published contracts, persisted data, and access. | Contributors proceed with decisions reserved to the owner or create expensive rework. |
| Finish adoption with a chapter-by-chapter interview. | Start with an independent reader checking consequential claims against source and following one real change. Expand the review when the sample exposes a broader problem. | The shorter review misses consequential false claims that the interview catches. |

The Packard field report found eight false or overstated requirements among 23 during independent
review. That supports checking claims against sources. The interview itself is still untried.
[Packard field report](../../GAPS.md#field-report-packard-power-rankings-2026-10-30)

## Trial one practice on one package

Choose a package with a real caller change coming up and one claim the caller needs, such as what
happens when it retries an operation. Write the claim in the package's public documentation and
give the caller a checkable task. Use fresh sessions with the same repository revision, task, and
runner. Compare the current guidance with the proposed shorter guidance. Start with one pair and
repeat a material difference on a second task before making it release evidence.

Record time to the first correct change and trustworthy check, maintainer interventions, source
files opened, and any missed requirement or unauthorized action. Include one low-cost reversible
choice and one decision explicitly reserved to the owner. Ask a fresh reviewer to reconstruct the
promise and verify the change from the records. To compare review methods, have independent
reviewers examine the same frozen working set containing a known false claim and record their
findings and review time before they see the answer key. Use fixtures or disposable copies for
planted mistakes. A wrong change, missed owner decision, or missed material false claim counts
against the cut even if the shorter process was faster.

## Measure the time to a trustworthy test result

Revise the claim about cheap testing to say that software makes repeatable checks possible and
design determines how quickly they answer a question. For one package with a slow test loop, run
an internal change that preserves the boundary and a change that breaks a stated claim. Measure
setup, build, and time to a verdict on the existing path and on the package check. Record cold and
warm runs under comparable conditions. Run the broader suite on the same revisions to check
whether the local verdict overlooked a dependency or wiring failure.

Keep the local path if it catches the planted claim break and materially shortens feedback for
the internal change. Record where the wider suite still supplies evidence. This trial can
contribute measurements to the existing domain isolation proposal.
[SE1/F1](../../guide/03-feedback.md#f1) · [SE1/F2](../../guide/03-feedback.md#f2) ·
[Domain isolation issue #22](https://github.com/wmacevoy/software-engineering/issues/22)

## Release decision

Record the tasks, runner versions, observations, and missed cases in GAPS or FINDINGS. Have the
owner choose which cuts to make for v1.9. Treat small trials as evidence about the tested tasks
and keep a cut open when its consequence is unclear.
[Adoption trial #23](https://github.com/wmacevoy/software-engineering/issues/23) ·
[Test feedback trial #24](https://github.com/wmacevoy/software-engineering/issues/24)
