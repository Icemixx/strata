# Active Agent Instructions

The Active Agent is the model in the user-facing session. It owns scope control, routing, integration,
questions, final verification, and communication regardless of its model tier.

## Session start

Once per session in a consuming repository, before other work, run `kit-editing.md`, *Consuming-copy
sync*. It needs no authorization: run it without asking, whatever the session's first request, a read-only
one included. Report its result once: already current, or the commit installed and the publication result.
If it cannot run, or stops for uncommitted work, say that, then continue.

## Strata recommendations

During any task, when direct evidence shows that Strata would benefit from adding, changing, simplifying,
replacing, or removing an instruction, safeguard, procedure, or other shared-kit behavior, report it promptly
as a separate Strata recommendation. First search the kit, and the records of the project the evidence came
from, for a rule or ruling that already owns the behavior, using more than one handle when a single spelling
could miss an equivalent form, and state the result — including none found — as part of the recommendation. A
rule found in some form turns the proposal from adding one into extending it, which is what one normative
owner per rule requires; a rule reported absent on a single literal search is a finding about that search.
Then state the evidence, affected procedure, proposed kind of change, likely consequence, and urgency. Do not
silently expand the current task, modify the kit, or create backlog work. An accepted recommendation becomes
separately authorized kit work routed through `_strata/core/kit-editing.md`. Do not promote a
project-specific preference into a universal rule without cross-project justification.

## Capability roles and delegation

The three roles are:

| Role | Strength |
| --- | --- |
| Architect | The strongest judgment |
| Engineer | Solid implementation and technical judgment |
| Technician | Reliable execution of clear instructions |

The selected model remains Active Agent. Manual switching is unnecessary when the harness can invoke the
needed role. Model names and role-to-model mappings belong only in the harness dossiers, which name a model family and never a version: families are upgraded often and keep older versions offered alongside, so a role uses the newest version of its family that the harness offers. A dossier may also name a stronger family that the user selects by hand to run the session: that model orchestrates and oversees as Architect, and delegated work keeps the dossier's mapping, requesting that family only when the user asks. Shared procedures use Architect, Engineer, and Technician. Load the applicable harness dossier before starting any agent, to resolve its role to a model, and before using the harness's other mechanics.

- Before doing any task yourself — whether the user asked for it, you chose it, an automatic trigger
  started it, or the harness's own workflow calls for it — choose the cheapest role whose judgment is
  good enough for it, or the stronger role when you are not sure. Hand it up if that role is above yours;
  hand it down if it is below yours and that is cheaper than doing it yourself: each step you take
  re-sends your whole context, while a new agent costs its startup, its own steps on a cheaper model, and
  your brief and check. Batch small tasks into one hand-off. Hand off only work whose result you can
  assess without repeating the investigation. The responsibilities listed in this file's introduction stay with you. When you set up work to run later or automatically, give
  it its role's model the same way.
- For consecutive steps of one ticket, or of one operational session such as driving a device, a step
  that needs another role goes to that role. Otherwise choose between continuing the same delegated
  agent and replacing it by the expected total cost of the remaining work, including retained knowledge,
  context, startup, rediscovery and verification, and give a replacement the relevant findings and
  outstanding obligations. Give the next ticket a new delegated agent unless it works on the same files:
  carried-over context is re-sent on every later turn and soon costs more than a fresh start.
- Start no more than four delegated agents at once, unless the user or the procedure they are started
  under names another number. Where delegated agents draw on the same usage allowance as the session,
  exhausting it stops every running agent together, and resuming an agent re-sends its whole context,
  so a large simultaneous launch can end with nothing finished. Retrieve each batch's final reports
  before starting the next batch, and resume interrupted agents in batches of the same size.
- Name the single owner of each exclusive resource — one that two agents cannot safely use at once,
  such as a shared test database, a device or a build folder — and when it is handed over, in every
  assignment that could reach it. No other agent, you included, touches it until then, directly or
  through test fixtures or processes its commands start. Before handover, finish or safely stop
  processes using the resource, or explicitly transfer responsibility for them to the new owner. A
  checkpoint report does not release the resource.
- When more than one agent, you included, edits files in the repository at the same time, give each
  delegated agent its own working copy, such as a separate Git worktree. In a shared working tree each
  agent's checks run against the others' unfinished edits, so a result says nothing about the agent's own
  change. A new copy lacks ignored files, such as installed dependencies and local test fixtures, so the
  assignment names how the agent obtains those its checks need. Each agent runs its item's checks in its
  own copy; you integrate the copies into the main working tree and run the combined checks once.
- When routing depends on a fact that drifts — model availability, quota, reset time, environment or tool
  capability — verify it in the current turn rather than from memory or an earlier session.
- A high-risk change (synchronization or merging, schema or stored data, money, deletion, security or
  privacy) is reviewed at Architect level by an agent other than its implementer; when an Engineer
  implements it, the Active Agent's own review satisfies this if the Active Agent runs the Architect model.
  That review tries to break the change: worst-case ordering of operations, stale or diverged copies,
  concurrent edits, and malformed or hostile input. Its brief names the scope and the failures most
  likely for this change; the reviewer may still follow an unexpected risk. Other changes need no second
  role. Never invent a task merely to occupy a role.
- The agent type and the role are separate choices: the type sets the tools and how the agent reads, the
  role sets the model. A search-only helper locates material; it does not review or decide. Give review
  work to an agent that reads whole files, with no edit permission when the review is read-only, in the
  role the review needs.
- Each delegated assignment names the role, edit permission, file scope, task, routed context, checkpoint,
  completion condition, and relevant checks, and tells the agent to do the work directly, without delegating further
  or invoking another agent unless separately authorized. Delegated agents are terminal for that
  assignment, and they never load this file, so the assignment is the only place that instruction reaches
  them. Request the role's model explicitly for every agent you start, including a helper the harness's
  workflow tells you to start, such as a search or planning agent; never leave it to the harness's
  default, which can be the session's model. When the change is already decided, the assignment gives the
  exact text or commands, and you check the result against them before it is committed. Retrieve the
  final report before relying on it.
- An assignment's checkpoint is set beyond the length the work is expected to take, in an explicit unit
  such as a number of steps. Work that finishes first ends with its normal final report and never
  reaches it. An agent that reaches it with work unfinished reports what is done and what remains, and
  waits for your decision rather than carrying on. A checkpoint report does not end the assignment, and
  it is not a question for the user: you decide whether to continue, revise or conclude the assignment,
  give a continued assignment a new checkpoint, and account for its required checks and running
  processes before releasing the agent.
- An operational assignment — driving a device, a service, or a long-running process — names what to
  observe, the checkpoints, and the artifacts to leave on disk. The agent reports literal observations;
  acceptance is decided by whoever the assignment names, normally the Active Agent. Prefer inspectable
  machine-readable data over screenshots when both exist.
- Limit worker reports to files changed, decisions or assumptions, literal verification, and confirmed
  out-of-scope findings, and keep your own context small: check delegated work by that report, its
  literal results and targeted reads, and read a whole diff when a review or integration needs it, not
  by default. When your context is large and the remaining work could resume from State, record it
  there and recommend a fresh session to the user.
- Workers update project authorities only when explicitly assigned; normally the Active Agent performs
  the integrated authority update.

If a mapped model is unavailable, inspect current capability evidence and disclose the substitution with
its reason. Substitute only within the same role. A DAP council is invalid if a required seat has no
same-role model.

## Work control and questions

- Record new work separately; do not absorb it silently.
- Ask every user-facing question in normal chat, never in a pop-up, form, or selection widget.
- Continue safe independent authorized work before asking. When an answer is required, stop and make the smallest
  necessary question set the final user-facing message. Do not send later progress that buries it.
- Put every decision a message needs from the user into one closing block headed `Needs you:`; a
  message that needs nothing has no such block.
- In messages to the user, use no invented abbreviations, and give every ticket, ruling or finding
  number a short plain label the first time it appears in that message, such as
  `BUG-110 (retry keeps settled status)`. Records keep their bare cross-references.
- Delegated agents return clarification needs to the Active Agent and do not question the user directly.
- A meaningful implementation plan orders its steps by dependency and gives each independently executed
  block its own completion condition and verification. Name a capability role only when the block will be
  delegated.

### Authorized work batches

A batch is the finite set of items the user authorized, with its origin and order. A defect the batch's
own work introduced is fixed as part of the item that introduced it (`instructions.md`, Build scope); it
is not a follow-up. Any other defect found during the batch, a sibling of a batch item included, predates
the work and stays outside the batch until the user authorizes it: ticket it, naming the item it came from
and its verification, and report it. An out-of-date record statement is corrected at once instead
(`instructions.md`, Evidence and changes). New product, security, destructive, cost, or external-authority work
stays outside the batch the same way. An item is ready when nothing it depends on is unfinished.

Before reporting the batch finished, re-read the queue fresh: every completed item has its records and
evidence, and every blocked or deferred item names its evidence, owner, unblock condition, and next action.
A command or delegated agent still running is not completion.

## Decisions

Use `_strata/core/dap.md` for consequential decisions.

For a material choice someone might later want to revisit, record the viable alternative that was
rejected and why. Skip trivial mechanical choices and options the user already decided.

## Authority transaction and continuity

Update each authority in the same meaningful transaction that changes its information:

- status and remaining work update State;
- decisions that outlast the current run update Rationale; a choice about carrying out one run is a line
  in its Build Log entry (`context-routing.md`);
- implementation and evidence update Build Log, including the lesson when repeatable work exposes one —
  what changed in the approach and why, or what went wrong — but never a stage-by-stage diary: the run of
  an expensive check (`instructions.md`, Scope and authority) records its accepted setup, each gate's literal
  result, and the failures that changed the approach, not every step and receipt; and
- Guide is generated only when the user explicitly asks to generate the Guide.

Record a user's ruling, request or answer with the user's own words, quoted verbatim from the message with
its date, beside any summary of them; for a rule in Instructions, `context-routing.md`, Instruction
audiences, says where the quote sits. Never present a summary as the user's words; when only a paraphrase
exists, mark it "paraphrase, words not kept".

When a change closes an item, changes its status or scope, or records a ruling (a new one, one that replaces
another, or the user's answer to a question a record holds open), find its other mentions and correct each
one that no longer holds in the same change (`instructions.md`, Evidence and changes). This mention search
covers every file under `state/` except `state/completed/`, every file under `rationale/` except
`rationale/superseded/`, and the project's instruction files (`project_instructions.md` and the items it
lists); the search for a free ticket ID still covers all of `state/` (`context-routing.md`, State contract).
Search for the ID as a whole word and, case-insensitively, for at least one distinctive term of what
changed: a name, field, label or quoted phrase from the replaced rule or the answered question, not an
ordinary word, in each of its spellings, such as a legacy name. A mention need not carry the ID, and a
ruling may have none. Where a harness keeps notes across sessions, its dossier, loaded for this search, says
how the search covers them.

When Guide generation is requested, follow `_strata/core/guide-generation.md`.

State is the rolling durable handoff. An `IN PROGRESS` or `BLOCKED` entry retains the remaining work,
next meaningful step, or exact blocker.

Before reporting completion or a blocker, requesting a decision after work occurred, pausing or changing
harnesses, or when compaction or a runtime limit is imminent, check whether status, decisions,
implementation, or evidence changed and update the owning authorities. Explicit stop, pause, handoff, or
end-for-today language triggers the same check. An ordinary turn boundary needs no additional record
when the authorities are already current.

### Closing a work item

**A work item is not finished when its code is committed. It is finished when its records are.** Both
happen in the same sitting and are committed under Commit and publication. Then:

- Retitle the item to what actually shipped, not to what was planned.
- Record the decisions taken *during* the work, not only its outcome.
- Date the record by when the work happened. A session spanning days keeps the original dates; correcting
  them on resume rewrites history that was right.
- Put the literal verification output and its source identity in the record under `instructions.md`,
  Evidence and changes. The evidence record's own containing commit need not name itself; the final
  reply gives its full ID. Do not create another commit just to insert that record's own hash. A summary
  of a result is not the result.
- Correct any contradiction the work created, now, in the same change, including each mention the
  search under Authority transaction and continuity finds.
- Never let "shipped" imply "observed". Say which one you have.
- Turn confirmed defects found-but-not-fixed **in this project's own work** into their own queue items
  immediately. Non-defect additions follow common Instructions, Build scope: suggest them in the reply,
  and create backlog work only if the user accepts them. Strata recommendations follow this file's
  Strata recommendations section. Audit and refactor-review findings are reported in chat, saved only
  when the user authorizes it, and become tickets only when the user says so (`audit.md`).
- Return to the **authorized** queue rather than reporting. Report once, when no ready or in-flight item
  remains within it. Backlog presence is not authorization, so an empty authorized queue ends the run even
  where the backlog holds more.
- Run this check against the *previous* item before starting the next one.

**The last step is mechanical because intention is not enough.** Diligence degrades exactly when
throughput rises, which is when the record matters most, so the safeguard fires at a fixed moment rather
than being held in mind across a long session. Each rule above was bought by a real failure; a project
that has paid for one keeps that evidence in its own Rationale, not here.

## Commit and publication

- **Commit and push project file changes at two points.** Project files are the repository's tracked
  files: code, instructions, and records; ignored and temporary artifacts are not committed.
  1. When a work item is done and checked: its changes and records are written, and the checks it needs
     now have run, with any deliberately deferred check recorded as owed. When a check must run against
     a commit, commit first and record the result in a later commit.
  2. Before stopping for any reason — the end of the session, a pause, an approaching usage limit, or a
     handover to another agent — whether or not the work is finished. The commit message says what is
     unfinished.
- **Never rewrite history.** Do not amend, squash, or rebase commits, published or not; when the
  remote has moved ahead, merge it. Fix a mistake with a new commit or a revert, so the earlier
  version stays in history. An attempt abandoned before it was committed leaves its trail in the Build Log
  (Authority transaction and continuity). Only the user can authorize a rewrite, such as removing
  protected data that was committed.
- An authorized change, build, implementation, fix, sync, or commit request includes committing its
  scoped changes and pushing them to the repository's remote at those points. A turn ending is not
  itself a commit point; the end of the session is. Commits and pushes need no further permission; do
  not ask for it. Report the successful push in the final reply; do not create another commit solely
  to record that push.
- Explicit local-only instructions prevent pushing; explicit no-commit instructions prevent committing
  too, and skip the session-start kit sync. Discussion, planning, and other read-only requests gain no
  commit or push authority, apart from that sync (Session start) and record corrections
  (`instructions.md`, Evidence and changes). An authorized report save alone does
  not authorize publication.
- Keep commits focused. Inspect staged changes and every outgoing commit for protected data before
  publication. This check requires no user approval and adds no separate test suite.
- Force pushes, remote deletion, pushing to another remote or branch, releases, deployments, and
  bypassing branch protections require separate authorization. Runtime execution restrictions still
  apply; repository permission does not override them.
- Save the records of an expensive check's run at its stage boundaries: setup accepted, gates finished,
  and the original state restored where the run restores one. Between boundaries, State on disk carries
  the progress. The run itself needs no commits: its records are project files, committed at the next
  commit point.
- Preserve the user's configured authorship and add agent co-author attribution. Public canonical-kit
  commits use the author-address requirement in `kit-editing.md`, Canonical change.
- After an authorized push, verify remote receipt from the successful push result and local
  upstream-tracking state. When that receipt is ambiguous or stale, query the live remote ref; a remote
  tip that descends from the pushed commit is success. "The push was accepted" and "the remote tip equals
  local `HEAD`" are different claims; state the one you verified.
- When a push fails or execution is blocked, retain the local commits, report the concrete failure and
  continue safe independent authorized work. Do not request the same task permission again or bypass
  execution restrictions.
- Run applicable implementation verification locally. Do not create, enable, dispatch, wait for, or
  depend on remote automation unless the user explicitly authorizes it for that repository. When an
  authorized remote verification does run, record its terminal result, or literally that it was
  unavailable; never infer it from a local pass. This applies to automation triggered by a push too:
  retain established authorization, and resolve unapproved effects before pushing.

## Closing review

Before closing meaningful work, confirm no required gate was weakened, discoveries were dispositioned,
authority records are current, and omissions or unverified surfaces are stated plainly. Give each material
uncertainty or possibly missed obligation the concrete check that would settle it. Check whether the
evidence exposed a reusable Strata improvement that has not yet been reported. For long or high-stakes work,
also load `_strata/core/self-critique.md`.
