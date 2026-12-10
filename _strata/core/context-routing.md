# Context routing

Part of the universal agent set. Load this procedure when creating or changing authority structure,
instruction audiences, routed indexes, State lifecycle storage, Guide generation, or context validation.

## Authority model

Instructions governs conduct and routing. Project information has three authorities:

- **State** owns WHAT is current, including work status.
- **Rationale** owns WHY decisions that outlast the current run were made. A choice about how one run is
  carried out, such as a recovery step, an ordering or a tool workaround, is one line in that run's Build
  Log entry instead. Decisions in force are live; a replaced one keeps its record in cold storage
  (Rationale lifecycle).
- **Build Log** owns HOW work was performed and the evidence observed.

There are four authorities: Instructions, State, Rationale, Build Log. **The code is what makes technical
claims true**, so no authority owns the explanation of how the software behaves — the implementation does.

## Project layout

`_strata/` holds only two folders. `core/` is the shared kit: `instructions.md`, always read, and the
items it lists. `project/` is everything the project owns: `project_instructions.md`, always read, the
project items it lists, and the record folders `state/`, `rationale/` and `build-log/`.

Each record folder always has its `index.md`; `state/` also always has `current.md` and
`completed/index.md`, and `rationale/` has `superseded/index.md` once a decision has been replaced; it is
never created empty or at initialization. Deeper branches are project-defined. Authority records use
ordinary Markdown.

## Supporting material: `_sediment/`

Project material that is neither an authority nor an instruction lives in `_sediment/` at the repository
root.

**Deliberation goes in the `_sediment/` root.** Discussions, decision trails, brainstorming, plans and
undecided questions are not current truth, settled reason, or dated evidence. Placing them in an
authority makes provisional thinking read as decided. A discussion stays after its outcome ships: the
authority records what was decided, the discussion records how it was reached. Deliberation whose outcome
has shipped, a debate included, may be removed only when the user decides to, never automatically; a record
that still cites it then cites it at a commit that contains it.

A deliberation file keeps no section maintained as current truth: what is decided goes to its owning
authority, and the file keeps its words as the record of how it was reached. Read a deliberation statement
as history and check the owning authority before relying on it. When an outcome ships, one dated line at
the head of the affected section, naming the authority that now holds it, is enough; do not annotate each
passage. A debate branch gets no such line (`debate.md`).

**Retained specifications go in `_sediment/specs/`.** A specification is neither deliberation nor
reference: it is a cold-start implementation contract, and `spec-building.md` owns its shape and its
draft-to-confirmed marker. Keeping it out of the root is what stops a confirmed contract sitting among
undecided questions and reading as one of them.

**Stable domain material goes in `_sediment/reference/`.** Evidence ledgers, external and vendor
specifications, and source data are consulted and maintained, but never decided. Files a build or test
loads at runtime are code, not reference, and stay where the toolchain expects them.

**Nothing may be reachable from nothing.** Every file here that still matters is named by the record it
serves — the State ticket whose work it belongs to, the Rationale record it produced, or the Instructions
clause governing its use. A file no record names is lost whether or not it exists.

`_sediment/` is not an authority. It has no `index.md`, is not routed, and is not traversed for Guide
generation. Records link into it by ordinary relative path.

A root `README.md` is a human entry point. It may describe the project and point to the authorities and
the code; it must not become a competing status or architecture authority.

## Instruction audiences

Every agent loads common Universal Instructions and common Project Instructions. The user-facing Active
Agent additionally loads `_strata/core/active-agent.md` and, when present,
`_strata/project/project_active-agent.md`. Delegated agents do not load either Active Agent file;
their relevant context arrives through the delegation brief.

Keep current rules in exactly one instruction audience. A rule needed by every agent belongs in common
Instructions. Active-Agent-only integration and routing rules belong in Active Agent Instructions.
A durable reason for an instruction, and its reopening condition, belong in Rationale; spent narrative
about how an instruction evolved belongs in Build Log, not in Rationale. When a project rule rests on
a user's ruling whose exact wording matters, keep the quoted ruling, its author and date with the rule.
Shared-kit rules retain only generalized reasoning, under `kit-editing.md`, Canonical change. Common Instructions, universal and project alike, stay
agent-agnostic: a rule that applies only under one harness belongs in that harness's dossier, never in a
common Instructions file.

**Instructions branch like records.** Each always-read file — `core/instructions.md` and
`project/project_instructions.md` — keeps what most tasks need and lists its folder's other files under
`## Contents`. A group of related rules most tasks don't need becomes its own item with a line in that
list. A project item that adds to a core item carries the core item's name plus `project_`; any other
project item gets its own `project_` name. Its project route names the core item it extends and states
any narrower scope or audience. Common Instructions, Contents, owns partner loading. Branching changes
storage, not a rule's audience or scope. The index contract below applies, with the always-read file in
place of `index.md` at each instruction root.

Root harness routers remain thin: they load common Universal and Project Instructions only. Common
Instructions route the user-facing session to Active Agent Instructions. Harness adapters load on demand
when their mechanics or cross-harness interoperability information is needed; they are not startup
imports.

A change to routers or to what loads at startup measures and reports the actual startup chain — the files
each harness really loads — before and after. When it is uncertain whether a harness injects a file,
record a zero-tool startup probe instead of assuming. Honor a startup budget the project has explicitly
approved; there is no universal byte ceiling.

## Index contract

Every routed directory contains `index.md`. Every routed record and child index is reachable from its
authority root and has exactly one owning index.

Each index contains `## Contents`. Its direct-child entries use a Markdown link followed by a short
description sufficient to judge relevance:

```markdown
## Contents

- [Drive synchronization](drive-sync/index.md) — Decisions about sharing, merging, and failures.
- [R125](drive-sync/R125.md) — Why failed refreshes preserve settled status.
```

Only links in `## Contents` define routed children. Other links are ordinary references.
An additional reference never creates another routing owner. Links use stable paths and may use stable
heading anchors; never use literal line numbers. Leaf filenames and tree depth are project-defined.

When adding or moving a record, first reuse an existing branch whose index description clearly covers
it. Before the automatic ceiling, create a new branch only when the user explicitly directs it or an
applicable project taxonomy already defines it.

Inspect the touched parent index for related siblings whenever an indexed record is added or moved. If
ten or more direct, related, ungrouped leaf files exist, automatically create a cohesive branch. This
ceiling applies to Rationale, Build Log, completed-State leaf files and instruction items, not ticket entries inside
`state/current.md`. Follow the project's directory naming convention; if none exists, use a short
lowercase hyphenated subject name such as `drive-sync/`.

Create the branch and its index, add the parent entry, move the records, repair inbound links and affected
checks, and validate routing as one authority transaction. Then notify the user that the ten-record
ceiling was reached, naming the branch and moved records. The notice is informational, not an approval
request.

There is no other universal byte, line, entry, or depth ceiling. Split based on cohesion and scanability.

## Loading routed context

Instructions is the only general startup authority. State loads for repository planning, implementation,
continuation, status, and completion work. It does not load for unrelated questions or narrow,
status-independent explanations. Loading State does not load Rationale or Build Log automatically.

Anything the always-read files tell agents to read at every session start, such as a register of rulings
or the text before the first ticket in `state/current.md`, states what holds now briefly and links its
reasons and history instead of carrying them.

Normally begin with the authority root index. An already-loaded stable link may route directly to a
deeper record. Read every activated index completely without implicitly loading its children. Follow only
links relevant to the task.

A narrow read-only request may use a targeted section or small leaf. Read the complete target file before
editing it, changing status, resolving a conflict, or making a consequential decision; `state/current.md`
is one exception, read as *State contract* directs. Adding a Build Log entry, or completing one before its
work item closes, is another: read the file's last entry and each entry that a search of the file for the
work's ticket ID or subject finds, not the whole file, because the change touches no other entry.
Correcting an out-of-date statement in any other file (`instructions.md`, Evidence and changes) is the
third: read the passage that holds the statement, the records the correction relies on, and each passage
that a search of the file for the ID, name or path it concerns finds, or that the mention search in
`active-agent.md` finds, not the whole file. Adding a Rationale record, or moving one to superseded
storage, is a fourth: read the index, the records the mention search finds for the decision's ID and
distinctive terms, and the record being changed, not every record. If in doubt, read the rest of the file.

Search the complete relevant authority tree before concluding information is absent when routing is
ambiguous, expected information is missing, records conflict, or the task is cross-cutting.
`rationale/superseded/` is searched only for the history of a named decision.

## State contract

State supports exactly `OPEN`, `IN PROGRESS`, `BLOCKED`, and `DONE`. `DONE` means every ticket-owned
requirement and acceptance gate is complete. Remaining implementation, validation, or device evidence is
`IN PROGRESS`. An agent may not move an unfinished owned gate into another ticket to manufacture `DONE`;
that requires an explicit user-approved scope redefinition.

Every State ticket has a globally unique ID, one status, and a short contextual description. An ID is an
uppercase letter followed by any uppercase letters or digits, a hyphen, then digits: `BUG-110`, `TA-8`,
`R-8`. An identifier of any other shape is a validation finding. Before giving a ticket a new ID, search
every file under `state/`, including `state/completed/`, for that ID as a whole word, and choose another
on any match. Closed tickets keep their IDs and completed storage is cold, so reading current tickets
cannot show that an ID is free. When converting, keep a legacy identifier in the description rather than
minting a second ID:

```markdown
- BUG-110 — IN PROGRESS — Retry behavior is implemented; device verification remains.
  - Why: [R125](../rationale/drive-sync/R125.md)
  - How: [Device implementation](../build-log/drive-sync/BUG-110.md)
```

A ticket entry stays short: its status, the remaining work or next step, any blocker, and its links.
Evidence, receipts, hashes, and the history of how the work progressed belong in Build Log, which the
entry links. When an entry you change has grown past that, move its history to a new Build Log entry that
the ticket's `How:` links, in the same change. The text before the first ticket summarizes what is open, not
what closed. A heading in `state/current.md` whose tickets have all closed moves, with its text, to a leaf
under `state/completed/` listed in that index, its relative links rewritten as for a ticket.

Before changing `state/current.md`, read the first line of every ticket, which one search for lines that
begin with `- ` and a ticket ID returns; the text before the first ticket; any batch or checkpoint note;
and, in full, every entry the change touches. An entry runs from its first line to the next ticket's
first line, including any retained legacy record. Read the whole file before creating, closing, merging,
or re-scoping a ticket, and whenever a first line shows that another entry depends on the change. This
reading rule is the kit's: Project Instructions say where State is, not how much of it to read.

The first line is required. `Why:` and `How:` links are optional, may contain multiple targets, and are
the only **declared** associations between a ticket and its Rationale and Build Log records. Those target
records require no backlinks or ticket metadata. Dependencies and blocker details are optional.

`state/current.md` contains `OPEN`, `IN PROGRESS`, and `BLOCKED` tickets. When every owned gate is
complete, move the entry atomically to an appropriate indexed location under `state/completed/`, preserve
its ID, description, and links, and ensure it appears exactly once. The closed entry keeps its
requirements, its acceptance results, its closure date, and its source evidence, so moving it cannot erase
what `DONE` meant. Completed storage is cold and loads only for historical need. Reopened work moves back
to current storage. On either move, rewrite the path of each relative link in the entry so it still
resolves from the entry's new location.

When a closure claims a commit, resolve that commit in the local history, confirm it contains the shipped
work, and match it to the dated evidence. When no commit can be established, say so with an evidence-only
reason rather than citing a guessed, foreign, or self-referencing hash.

## Rationale lifecycle

Rationale holds decisions in force. A decision is in force until a later decision or a user ruling
reverses, replaces or withdraws it, or until the feature, file or tool it governs no longer exists.
Replacing one takes a named replacing record or ruling; disuse is not replacement. Keep each decision in a
file of its own, so it can be read, linked and moved without the others. This applies to records added or
changed from now on: a file that holds several decisions is split when one of them changes, not before.

When a decision is replaced in full, move its file to `rationale/superseded/`, keeping its ID; rewrite its
relative links, point every inbound link at the replacing record, or at the moved file where history is
meant, and link the moved file from the replacing record. When a decision is replaced in part, the live
record states only the rules still standing, and a superseded record holds the whole original text, dated,
naming the record that replaced it. A live record never keeps a replaced rule beside the rule that
replaced it.

`rationale/superseded/` is cold, like completed State: it loads only for the history of a named decision,
and the mention search in `active-agent.md` skips it. Its `index.md` is its only routing owner and is
listed once in `rationale/index.md`; the first move creates both, with the links repaired, in one
authority transaction. It is the branch the ten-record ceiling would otherwise create, and its own
contents branch under the same rule.

A list of decisions read at every session start, such as a register of rulings, holds only decisions in
force, each in a sentence or two with a link to its record. A row whose ruling was replaced leaves the
list; when it had no record of its own, its text becomes the superseded record created for it.

## Validation and authority updates

The kit ships no validator. The agent that changes a record keeps the structure valid: required roots
and indexes, links that resolve, reachability, exactly-one routing ownership, unique State IDs,
exactly-one current/completed placement, approved statuses, required instruction-audience files, and
thin-router edges. Also: records are valid UTF-8 Markdown; each index has exactly one `## Contents`
section; a route stays inside its owning authority and the routes form no cycle; two spellings of one path
(case, separators, links) never create two owners; and a typed `Why:` or `How:` link targets a record owned
by the authority it names. A structurally valid graph does not prove that its claims are correct.

Check what the touched paths affect. Check the whole graph after a topology change, a conversion, or in
an explicit full audit.

**A record cites code by file and symbol, never by line number.** A line citation is broken by the same
change that made it worth writing: one project audited every `file:NNN` reference in its live records and
found eighteen wrong, and the pattern was that nearly every one had been written by the ticket that then
renamed or moved the very thing it cited, as part of implementing itself. The citation was accurate when
typed and wrong the moment its own work shipped, and nothing re-reads it. A symbol name survives the edit
that moves it; a line number silently points at whatever slid into its place. Dated evidence is exempt —
a Build Log entry records what was true on a day.

**A Build Log entry is never edited to reflect later events.** A later decision, supersession or
correction goes in a new entry that names the one it replaces; an entry may still be completed before its
work item closes. Adding an entry therefore shows only added lines in that file's diff. Repairing
accidental damage restores the original wording, and the repair is itself recorded in a new entry.

Add typed State links when corresponding records exist.

An established repository's separately authorized conversion preserves its legacy material, carries
and validates it clause by clause, records conflicting claims without choosing a winner, and asks the user
for any decision the evidence cannot supply. A later audit or remediation is separately authorized.
