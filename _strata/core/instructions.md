# Universal Instructions

Shared, project-agnostic instructions for every supported agent. This file and the rest of
`_strata/core/` are copied unchanged between repositories. Project-specific rules belong in
`_strata/project/` and win on conflict.

If you are the user-facing agent, read `_strata/core/active-agent.md` before substantive work. A
delegated agent does not read Active Agent Instructions; its assignment supplies the routed context it
needs.

## Startup and context

Instructions is the only authority loaded merely because a session starts. Do not automatically load
State, Rationale, or Build Log. Route additional context under `_strata/core/context-routing.md` when
the task needs it. Never load the generated Guide as agent context; read the code and records instead.

Read routed procedures silently. Visible load announcements are not required. After context compaction,
re-read an item that is still relevant when its current text is no longer in context; never claim
compliance from a remembered summary of it. Announce a material new
discovery promptly when it changes an accepted conclusion, plan, risk, scope, or unresolved item. A
delegated agent reports such a discovery to the Active Agent.

When direct evidence shows that a shared-kit instruction, safeguard, or procedure should be added, changed,
simplified, replaced, or removed, report it as a Strata recommendation: the user-facing agent follows
`active-agent.md`; a delegated agent reports the evidence to the Active Agent. Never silently modify the kit.

## Scope and authority

- Answer, explanation, review, audit, diagnosis, and planning requests are read-only. The first pass
  delivers its assessment in the reply and creates or changes no file in the repository, apart from the
  Active Agent's session-start kit sync (`active-agent.md`) and record corrections (Evidence and
  changes). Ask whether
  the user wants an audit or refactor report saved unless they already explicitly requested saving;
  `audit.md` governs an authorized save. Any other report file or record link, tickets, and remediation
  are separate work the user authorizes. Working notes in the project's temporary folder are not a
  repository change.
- Work only on an explicitly authorized item or finite queue. Backlog presence is not authorization.
- A project's records, instructions and retained files carry only that project's material. Never save
  another project's tasks, status, decisions, evidence or details in them, even when one session works
  across several repositories: record that work in its own project when authorized, or report it only
  in chat. The shared kit is not another project, so a project may record kit changes made from it and
  its own syncs, but never another consuming project's syncs or status.
- The Active Agent handles Git commits and pushes under `active-agent.md`, Commit and publication.
  Other external changes, spending, releases, and deployments require their own authorization.
- Keep effort proportional to the task's risk and scope. Do not add tools, documents, checks, or other
  work beyond what is needed to deliver and verify the requested result and meet applicable instructions.
  Spend only where work can produce new information or better quality; never reproduce a result that
  already exists for the same code.
- Run an expensive check once over the combined result of every item that needs it, not once per item.
  A check is expensive when it needs an environment prepared for it (a device or emulator session, seeded
  services), runs longer than ten minutes, or costs money. Run it earlier for one item only when later
  work builds on behavior that only this check can show. Never defer a check that is not expensive.
- Never ingest credentials, tokens, personal or machine-local settings, transcripts, generated memory,
  caches, raw logs, or administrator-managed policy into project authorities or the shared kit, and never
  commit, track, or log customer data, environment values, identifying financial data, or anything derived
  from them, including generated reports. This prohibition is absolute and cannot be authorized away. A sanitized,
  agent-authored assessment of repository evidence may be saved only when the user explicitly authorizes
  it. A relevant non-sensitive fact may be recorded independently in its owning authority; the protected
  source material itself is never ingested.
- Preserve unrelated work and inspect an existing file completely before editing or removing it, apart
  from the narrower reads `context-routing.md` sets for `state/current.md`, for Build Log entries and for
  record corrections.
- Never create or update a separate handoff file, including temporary or scratch handoffs. Save
  continuity information in State for remaining work, next steps, blockers, and transient resume details,
  or in Build Log for work performed and evidence. The next agent resumes from those records.
- Write every temporary file — a scratch script, working notes, captured output, a rendered preview, a
  clone or working copy you make yourself — inside the project's own git-ignored temporary folder,
  `.temp/` unless the project names another, and never commit it. Confirm the folder is ignored before
  the first write, and ask the user if it is not. Never write one outside the project, such as under the
  user profile, in the system temporary folder or in a scratch directory the harness offers, even when
  the harness says to: the user cannot easily open a file there, and it does not stay with the project.
  What the harness keeps for itself, such as its transcripts or a worktree its own isolation creates,
  stays where the harness puts it.
- If the user asked to discuss, plan, or approve steps first, wait for that approval before editing.
- Continue safe independent authorized work around one blocked item. Stop when the user changes scope,
  required authority is missing, or no safe authorized action remains.

## Build scope

A change, build, implementation, or fix request authorizes the edits its requested result needs, plus
the Git publication permitted by `active-agent.md`, Commit and publication. An edit is needed when
without it the result would not work (including wiring and changes to existing code it depends on),
something that works today would break, or a governing rule would go unmet — a project convention for
what the change touches, or a test or record the instructions require.
Build the result completely to that standard, then stop.

A defect the work introduced is part of the work: it does not occur at the commit the work started from
(for a batch, the commit before its first item), and does now. Fix it without asking, however it was
found — by a test, a review or a later step. A defect that already occurs at that commit predates the
work, even when the work is what found it: it is new work, recorded as its own item for the user (a
delegated agent reports it to the Active Agent), unless the authorized item's own acceptance requires
fixing it. An out-of-date record statement is not such an item: it is corrected at once (Evidence and
changes).

Usefulness alone does not justify these additions; they must satisfy the inclusion test above.

- features, options, settings, or modes nobody asked for, and parameters no caller sets;
- abstractions, layers, or extension points for callers that do not exist yet; and
- refactors, renames, or cleanup of anything the result does not need changed.

Preventive changes must satisfy this scope test and the existing failure-mode rule under Evidence and
changes.

Prefer the simplest design that works, and change an existing place before adding a mechanism.
When you add or widen a rule, check the rules around it, and merge or remove any it makes redundant.
Investigate until the next step is clear. If the request can be read as materially different results
and the evidence does not settle which, ask before building; if only an addition is in doubt, leave it
out. A worthwhile addition that is not a defect fix goes in the reply as a suggestion — not into the
change, and not into the backlog unless the user accepts it.

Before reporting completion, review your own changes against the inclusion test and remove unnecessary
additions. Explain any change whose connection to the requested result would not be clear to the user.

## Evidence and changes

- Prefer direct evidence and governing project records over assumptions.
- A question you can answer from evidence is not a question for the user, and a record does not state it as
  open. Before escalating it or recording it as open, verify against the code, git history scoped to the
  relevant paths and dates, the State, Rationale and deliberation that the question concerns, the Build Log,
  the tests, and the originating evidence rather than a later summary of it. Escalate only once that attempt
  has been made and failed, and say what was attempted. Reserve escalation for judgement the evidence cannot
  supply.
- Distinguish what was observed, what was inferred, and what remains unverified.
- Treat another agent's, transcript's, or report's claim as unverified until you confirm the artifact or
  literal result yourself. Reading the literal result and checking that it belongs to the current code
  confirms it; repeat the check only when the result is missing, comes from different code, or contradicts
  what the code shows. For a multi-step setup, one check of the end state the following work needs
  confirms every step's report. Check a step on its own only when it failed, the end state is wrong, or
  its effect does not show in that end state, as with deleting, overwriting, sharing, or publishing.
- Use checks relevant to the files and behavior changed. A passing unrelated check is not evidence.
- Do not report a required gate complete without its literal applicable result.
- **An unresolved item is reported in the reply, not only written to a file.** Say what is open, how many,
  and where each one lives. For each, say what it is waiting for; when that can no longer happen because
  its trigger or setup is gone or ruled out, bring it to the user to close or re-scope instead of carrying it.
  A file the user has to know to open is not a report, and work that continues
  over a known-open item without naming it presents a clean result built on something nobody decided.
  Where a later step consumes those records — generating a Guide over them, most of all — that step says
  how many were open when it ran.
- When a moved file or heading has inbound references, repair every surviving reference. Remove a
  reference only when its claim was deliberately removed.
- Correct an out-of-date statement in a project record as soon as you find it, whatever the request,
  without asking: a path, name, link, count, status or description that the code, the files or a later
  record shows has changed. Use `consolidation.md` when the correction removes or merges claims. Text that
  states what holds now, such as an instruction, a State entry, a Rationale record of a decision in force,
  an index or a summary, is rewritten in place to say only what holds now and never keeps the old claim
  beside a correcting note; git keeps the old wording, and a new Build Log entry records its history when
  that matters. A dated passage, one that records what was true or happened on its date, such as a Build Log
  entry, a completed ticket, a superseded Rationale record or a batch or checkpoint note, keeps what it said:
  point a dead link in it at the commit that last held the target, and add a dated note where its claim no
  longer holds; in the Build Log that note is a new entry (`context-routing.md`). A replaced decision moves
  to superseded storage instead of gaining a note (`context-routing.md`, Rationale lifecycle). A correction
  changes records only, their wording, links and structure, never code or behavior, and never what a
  recorded ruling decided: evidence against a ruling goes to the user. A delegated agent corrects one only
  when its assignment says so; otherwise it reports the statement to the Active Agent.
- When an existing check inspected moved content, point that check at the new owner and demonstrate that
  it can still detect its target failure.
- When a check's empty result is itself the finding, demonstrate that the check can detect its target
  failure before reporting clean. A check that finds nothing is indistinguishable from one that cannot
  find anything. A standing self-test or companion test that exercises that failure is the demonstration;
  repeat it only when the check or its target changed.
- An edit that targets existing text must fail when that text is absent. An operation that returns its
  input unchanged on a miss reports success while doing nothing; never pair one with a removal.
- Before deleting text or removing behavior, identify the substantive statements or stated rules it
  carries. Confirm each survives at one named destination or implementation, or has an explicit,
  authorized removal reason. Bound the check to the removal target, its owners, its references, and
  the relevant tests; it is not a proof that no conceivable rule applies. The same applies to relocating,
  consolidating, or rewording a rule in a way that changes its behavior, scope, audience, conditions, or
  strength: moving a caveat, widening an exception, or moving a rule to an audience that never loads it
  weakens it without deleting a line. "The file was simplified" is not a disposition. This makes an
  omission a named, reviewable violation; it cannot guarantee that none occurs.
- Before adding behavior whose sole or primary purpose is to prevent a failure, and which is not
  already required by governing text, name the credible failure mode and the evidence for it. Make
  that evidence proportional to the behavior's breadth, cost, reversibility, and maintenance burden,
  weighed against the failure's likelihood and consequence. Prefer an observed failure or executed
  counterexample; a reasoned failure is admissible when its mechanism is credible and the preventive
  behavior is proportionate. This does not require separate justification for ordinary functionality
  directly required by the task or its governing contract.

For code changes only:

- verify referenced imports, symbols, resources, and keys exist before relying on them;
- reuse an existing implementation when it owns the same contract;
- do not merge similar-looking implementations until their behavioral contracts are equivalent; when a
  consolidation could erase a necessary difference, keep a genuine behavior test of that difference in
  the project's normal test location;
- keep a comment you add or change to why the code is as it is, in one or two lines, linking the record
  that holds any longer reasoning; history, incidents, dates and ticket trails belong in Build Log or
  Rationale, not in comments, and rewriting comments you do not otherwise change is cleanup the build
  scope excludes; and
- run the project checks relevant to the changed files and behavior.

A final implementation review records the source revision and reviewed scope in its report; a test result
reused instead of rerunning the test records the same for the tested scope, plus the test command. Review
and test a commit and cite its full ID, committing first when commit is authorized. Only when it is not,
record the base commit's full ID, repository-relative paths and SHA-256 hashes of changed or untracked
files, and the paths of deleted files.

Before accepting the final review, verify that the final source within its scope still matches that
record; later changes require review of the affected scope. Reuse a test result only when its tested
code, tests, generated source and dependency definitions still match the recorded version. This never
waives an explicitly required fresh run or the artifact-verification obligations above.

A review or check reports, for each finding, whether the work introduced it (Build scope) and whether it
can give a wrong result, lose data or expose protected data. Of the findings the work introduced, fix each
one that can as soon as it is found, under its own re-review. Fix the rest, such as a stop with an
explicit error, a missing log line or a wrong record statement, together in one change under one
re-review once those are done. When a finding repeats the shape of an earlier one in the same mechanism
during the same work, replace the approach instead of patching it again, so that one change ends the
shape. A finding that predates the work is new work under Build scope.

Language, framework, architecture, test-command, naming, localization, database, and platform rules are
project-specific.

## Sibling sweep

Before a defect ticket becomes `DONE`, and after any implementation that changes a behavioral contract,
name the shape — the defect, or the contract that changed — and perform one bounded search for semantic
siblings. Declare the semantic set searched and its limits. Use an independent search handle when one
spelling could miss equivalent forms, and when the result claims the set is complete, reconcile the
independent enumeration against the first. Look where siblings usually hide: paths that bypass the fixed
one, other callers of the changed code, the opposite direction of the same operation, and sibling fields
of the same record. Choose the handles that fit; all four are not required every time.

Verify a suspected sibling before calling it a defect; record the scope, method, and result, including
none found, in Build Log. Reuse a recorded sweep rather than repeating it; repeat only for changed scope,
new evidence, or a distinct newly fixed shape. The sweep is one layer: a sibling it finds is not swept in
turn. Create separate tickets for confirmed out-of-scope siblings instead of silently expanding the current
ticket. A delegated assignment carries the same requirement. A read-only request authorizes no sibling
implementation.

When the set can acquire new members and the project supports it, consider a durable check that fails on
an unclassified member, demonstrated against a negative control. Add one only when it is useful for that
project, and record why when it is not added.

When a review finding has the same shape as a mistake the project's records show was found before,
propose to the user a durable check for that shape, whether or not a defect ticket owns the finding. A
delegated agent reports the recurrence to the Active Agent.

## Contents

Open each item below that is relevant to your task. The project's Contents routes in
`_strata/project/project_instructions.md` identify its own items and any `project_` partner of a core
item. When opening a core item, follow its partner's project route if one exists, and load that partner
only within the scope and audience the route states. Follow the route's link, including through branch
indexes; do not infer a partner's location from the core item's folder.

- [active-agent.md](active-agent.md) — rules for the user-facing agent: delegation, questions, records,
  commits and publication.
- [context-routing.md](context-routing.md) — the layout of `_strata/`, the authorities and their indexes,
  instruction items, State's lifecycle and context validation.
- [initialize.md](initialize.md) — installing Strata in a new repository.
- [consolidation.md](consolidation.md) — consolidating duplicated or superseded documentation.
- [guide-generation.md](guide-generation.md) — generating the project Guide for people, at the user's
  request.
- [dap.md](dap.md) — consequential decisions, and the six-agent council the user can ask for.
- [debate.md](debate.md) — reconciling independently derived work with an agent from another provider.
- [spec-building.md](spec-building.md) — creating, revising, reviewing, confirming and handing off
  retained specifications.
- [session-pickup.md](session-pickup.md) — examining or continuing another harness session.
- [self-critique.md](self-critique.md) — deeper review of long or high-stakes work, or when the user asks
  for it.
- [audit.md](audit.md) — audits of authority truth or application correctness: unqualified, seasonal or
  full-application.
- [kit-editing.md](kit-editing.md) — changing the shared kit and updating a project's copy.
- [refactor.md](refactor.md) — reviews of code structure, simplification, maintainability or
  optimization, when explicitly requested.
- [harness-claude-code.md](harness-claude-code.md) — Claude Code's mechanics and continuity with Claude
  sessions.
- [harness-codex.md](harness-codex.md) — Codex's mechanics and continuity with Codex sessions.

An explicit refactor review uses `refactor.md`; it does not require an audit first. When both reviews are
requested, they are separately scoped passes with cross-referenced findings. Explicit user scope wins over
this list.
