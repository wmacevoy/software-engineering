# Requirements — v1: a citation manager that outsiders extend

An invented exemplar. Nothing was built or measured, and every number is *(invented)*.

Client: the research-support librarian, as proxy for the researchers · Date sent: 2026-11-11 · *Tell us what is wrong with it.*

## Glossary

| Term | Meaning |
| ---- | ------- |
| Researcher | A person who collects references and cites them in what they write. |
| Manager | The program a researcher installs. The maintainers write it and release it. |
| Library | One researcher's collection of references, kept on their own machine. |
| Reference | The record of one cited work: a book, an article, a dataset. |
| Field | A named part of a reference: title, authors, year. The manager fixes the set of fields. |
| Extension | A separately released addition to the manager, of exactly one kind: importer, style, or sync target. |
| Importer | An extension that turns text in one foreign format into candidate references. |
| Style | An extension that turns references into the formatted citations and bibliography one journal asks for. |
| Sync target | An extension that carries a sealed copy to and from one storage place. |
| Sealed copy | The library in a form only the researcher's own machines can read. |
| Contributor | A person outside the maintainers who writes and releases an extension: a volunteer, a journal's staff. |
| Maintainer | One of the three *(invented)* people who write the manager. |
| Extension contract | The published, versioned document saying what each kind of extension is given and must return. "Version", said of an extension, means a version of this contract. |
| Conformance kit | The published checks a contributor runs to learn whether an extension keeps the contract. |
| Disabled | An extension the manager no longer runs, by the researcher's choice or after a fault. It says which. The researcher can enable it again. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* A researcher's library is safe and usable for a whole career, and any
  format, journal, or storage place can be served by whoever knows it best, without waiting for the
  maintainers. Judge: the librarian, on the help desk's log and the open requests, each term. Veto: a library
  damaged by an extension.

## Fundamental shape

Microkernel with plugins. Here the plugins are called extensions. Held by: the lead maintainer. The holder
proposes a change; the client makes it, in a new version.

- **SHAPE-1** *(since v1)* *(judged)* The manager owns the library and what a reference means. An extension
  is handed values and hands values back; only the manager decides what is stored. With no extension
  installed the manager is still whole. Force: the library is years of a researcher's work and must outlive
  any stranger's fault (REQ1/LIB-1, REQ1/EXT-3). Judge: the holder, at every review, from what writes the
  library.
- **SHAPE-2** *(since v1)* *(judged)* Whatever knows a foreign format, a journal's rules, or a storage place
  is an extension, and the manager names none of them. "Plugin" means exactly this: code written and released
  by someone outside the maintainers, on their own schedule, which the manager runs without having been built
  with it. The maintainers' own extensions use the same door. Force: there are hundreds, and three
  maintainers cannot write or review them (REQ1/EXT-1; The pain). Judge: the holder, at every review, by
  searching the manager for a format's name and by where a new format's diff lands.
- **SHAPE-3** *(since v1)* *(judged)* The extension contract is the only thing the manager and an extension
  share, and it is a promise. An extension uses the contract's words and never the manager's insides. Force:
  a contributor cannot be reached to fix an extension when the manager changes (REQ1/EXT-4). Judge: the
  holder, at each release, from what extensions import and from the contract's diff.
- **SHAPE-4** *(since v1)* *(judged)* An extension is untrusted and expendable. It may fail, hang, or lie; it
  gets only what its kind needs; losing it loses one task. Force: strangers' code runs on the researcher's
  machine beside their library (REQ1/EXT-3, REQ1/EXT-5). Judge: the holder, at design review, from what an
  extension is handed.
- **SHAPE-5** *(since v1)* *(judged)* Extensions do not know each other. None requires, calls, or runs before
  another. Force: a researcher installs any few of hundreds, and nobody can test the combinations
  (REQ1/EXT-2). Judge: the holder, at each contract change, from what an extension may declare it needs.
- **Says no to:** the most popular format built into the manager "because everyone uses it"; an extension
  that adds a field to references; a shared helper extension that other extensions build on; a sync target
  that chooses between two changed references itself; extensions that add their own screens (the contract would then promise the
  screens too).
- **Exceptions:** the manager reads and writes its own backup file itself. Restoring a library cannot wait
  on an extension.

## The pain

Today every format and style is built into the manager. The formats are not variations on one another:
each has its own syntax and its own traps, and a storage place has its own sign-in. A researcher submitting to a journal whose style is
missing files a request and waits. There are 140 open requests *(invented)*; the median wait is 7 months
*(invented)*. The three maintainers do not know the journals' rules and cannot check what volunteers send.
Last year a contributed importer was merged, failed on one publisher's files, and left 60 *(invented)*
libraries with half-written references. The librarian at the help desk gets the call: "It ate my thesis
bibliography two days before the deadline."

## People this touches

- Researchers: about 8,000 *(invented)* now, students to emeritus. Some work offline for weeks in the field.
- Contributors: volunteers and journal production staff. Most write one extension and are never heard from again.
- The three maintainers, all part-time.
- The librarian and help desk, who answer for every failure whoever caused it.
- Readers and journal editors, who receive the formatted bibliography and never see the manager.
- Researchers who use a screen reader: every message about an extension must be text.

## Requirements

- **LIB-1** *(since v1)* With no extension installed and no network, a researcher can add, edit, find, and
  remove references. A search of 20,000 references *(invented)* answers within 0.5 s *(invented)*.
- **EXT-1** *(since v1)* A contributor can write, check, and release an importer, style, or sync target using
  only the extension contract and the conformance kit, with no change to the manager and no word from a
  maintainer. A volunteer new to the project releases a working importer within one working day *(invented)*.
- **EXT-2** *(since v1)* A researcher can install, update, disable, and remove an extension without
  reinstalling or restarting the manager. The change takes effect within 5 s *(invented)*. With 300
  extensions installed *(invented)* the manager starts within 3 s *(invented)*.
- **EXT-3** *(since v1)* When an extension fails, hangs, or returns nonsense, the library is unchanged, the
  manager stays usable, every other extension still works, and within 5 s *(invented)* of the fault the
  researcher is told which extension failed and what was not done. An answer the contract does not allow
  also disables the extension.
- **EXT-4** *(since v1)* An extension released for one version of the extension contract works unchanged in
  every manager release published within 5 years *(invented)* of that version. A later release refuses to
  run it, and says so, naming the extension and the version, when that release is installed. A manager
  already installed never stops running an extension by the calendar, and never halfway through a task.
- **EXT-5** *(since v1)* An importer is given only the text to import. A style is given only the references
  being cited. A sync target is given only sealed copies. No extension reads a file or reaches a network
  address it did not declare and the researcher did not approve at install.
- **IMP-1** *(since v1)* Importing 1,000 entries *(invented)* finishes within 10 s *(invented)*. Each entry
  becomes a candidate reference or is listed with its reason. Each candidate is shown beside its source
  text, and nothing enters the library until the researcher confirms. An entry matching a reference already
  held is shown as a duplicate.
- **STY-1** *(since v1)* Formatting 200 references *(invented)* in a style takes under 2 s *(invented)*.
  Changing style changes no reference.
- **SYN-1** *(since v1)* With a sync target installed, a change made on one machine shows on the
  researcher's other machine within 60 s *(invented)* of both being online. If both changed the same
  reference, both are kept and shown, and the researcher chooses. The manager always shows the age of the
  last sync.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| Text to import | Nothing to do; say so. | Not applicable: it is a file in hand. | Entries that cannot be read are listed with reasons; the rest become candidates. | Reads cleanly with fields swapped. Each candidate is shown beside its source text before anything is stored (REQ1/IMP-1). |
| An extension's answer | Treated as a failure (REQ1/EXT-3). | Over 30 s *(invented)*: the task is dropped and the extension named. A slow, correct import is not a fault before then. | Not what the contract allows: refused whole, never stored in part. | Well-formed and false, such as a wrong year. The manager cannot tell; the source text beside each candidate and the extension's name on the result let the researcher tell. |
| An extension's declared contract version | Refused at install. | Not applicable. | A version the manager does not know: refused at install, never guessed. | Declares one version and behaves as another: the first answer the contract does not allow disables it (REQ1/EXT-3). |
| Storage place, through a sync target | The manager works in full and shows the age of the last sync. | Same as absent until it answers. | A sealed copy that does not open is discarded; the local library stands. | "Stored" when it was not: a copy counts as synced only after it has been read back. |

## Operating envelope

- **Scale:** one researcher, one library of up to 20,000 references *(invented)*; 300 extensions installed
  *(invented)*; 800 extensions in existence within two years *(invented)*. Not designing for shared libraries.
- **Speed:** as in LIB-1, IMP-1, STY-1, each at the 95th percentile on a five-year-old laptop.
- **Recovery:** the manager writes a backup file each day it is used. A researcher restores a library from
  that file alone, with no extension and no network, in under 5 minutes *(invented)*, losing at most one
  day's changes.
- **Interruption:** power cut at any instant leaves the library as it was before or after one whole change.

## Assumptions (K4s), read back to the client

- "We're assuming a library belongs to one researcher and lives on their machines. True?" — not yet asked.
- "We're assuming a contributor cannot be reached after release, so an extension must keep working untouched. True?" — not yet asked.
- "We're assuming a researcher reads what an extension asks for at install. True?" — not yet asked. If false, REQ1/EXT-5 protects less than it reads.

## Scope decisions

- Three kinds of extension and no others in v1 — each kind is a promise kept for years.
- The maintainers' own importers and styles are released as extensions — so the contract is tested by those who wrote it.
- The manager never repairs an extension's answer — a quiet fix hides a faulty extension from its contributor.

## Non-goals

- Not building shared or group libraries — a second owner of the library changes everything above.
- Not building a writing tool that inserts citations as you type — v1 produces formatted text to paste.
- Not building ratings, payment, or review of what an extension's results say — the maintainers cannot judge a journal's rules.
- Not building reading or annotating of the cited works themselves.

## Not yet answered

- Who lists extensions for researchers to find, and who removes a harmful one, how fast? — the librarian and the lead maintainer, before the first outside release.
- Do most journals' styles differ only in a few settings? If so, one style extension that reads settings may serve most of them, and the style kind's contract is different. — a journal's production editor, by 2026-12-01, before that kind's contract is published.
- What makes two references the same work, for showing a duplicate? People will argue about it. The rule lives in the manager. — the librarian.
- How does a researcher's second machine come to read a sealed copy, and what happens if that is lost? — the lead maintainer.
- Is 5 years the right promise for a contract version? — the librarian, from how long researchers keep one machine.
- May an extension be closed-source or paid? — the client.
