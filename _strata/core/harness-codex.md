# Codex interoperability

Load this dossier when Codex mechanics are needed or when examining, continuing, or preparing a handoff
for a Codex session.

## Roles and delegation

| Role | Model family |
| --- | --- |
| Architect | Sol |
| Engineer | Terra |
| Technician | Luna |

The stronger family the user may select for the session is Astra, which Codex always offers.

**Model self-identification.** A Codex session's reliable self-identification source is the runtime's
`turn_context` record for the current turn. In a native rollout, this is persisted as JSONL at
`<CODEX_HOME>/sessions/YYYY/MM/DD/rollout-*.jsonl`: when `CODEX_SESSION_ID` is available, select the file
whose `session_meta.payload.id` or `session_meta.payload.session_id` exactly matches it, then read the
latest `turn_context.payload.model`. That field returns the exact runtime model id, not a separate family.
It wins over session-start metadata, model catalogs or caches, requested thread settings, delegation-tool
model lists, and inference from behavior; none of those identifies the model executing the current turn.

For a runtime id of the form `gpt-<version>-<family>`, read the family after the final hyphen and match
it case-insensitively to the table or the session family. For other id formats, use the live model
catalog if it identifies the family for that exact id. Map the family to its role. A user-selected Astra
session acts as Architect under `active-agent.md`, *Capability roles and delegation*. If the current
rollout cannot be selected unambiguously, the current-turn model field is missing, or the family cannot
be resolved, report the exact available fact and what cannot be determined. If no source is available,
report "cannot determine" and continue.

Use Codex's in-session `spawn_agent` tool. For each assignment, find the role's family in the live
declaration of the tool's `model` parameter. Compare dot-separated version components numerically to
choose the newest offered version in that family, then pass its exact id as `model` with
`fork_turns="none"`. A full-history fork inherits the parent model. Request Astra for a delegated
assignment only when the user asks. Delegated agents work in the shared workspace, so their file edits
are immediately visible.

## Reasoning depth

Codex exposes `/reasoning` as the current-chat control. The persistent configuration key is
`model_reasoning_effort`; the CLI has no dedicated reasoning flag, but its generic override accepts
`-c model_reasoning_effort='"xhigh"'`. These are user-side controls. A running main agent has no tool that
changes its own effort; selecting `reasoning_effort` when spawning an agent changes the child, not the
parent.

The accepted values depend on the offered version of each family. For a delegated agent, read the
selected model's accepted `reasoning_effort` values in the live `spawn_agent` declaration. For the main
session, read the values offered by the current effort control for the selected model.

When the native rollout is available, read the current value from the latest current-turn
`turn_context.payload.effort`, selecting the rollout by `CODEX_SESSION_ID` as described above. It is a
per-turn fact. Do not infer it from the user config, a model default, or a previous turn. If the field or
unambiguous rollout is unavailable, report the depth as unverified. The user may change the chat's depth
with `/reasoning`; the agent cannot invoke that composer command for them.

Suggested levels are advisory. Work proceeds at the user's chosen effort; an audit reports the actual
depth when available, or marks it unverified.

| Work | Level |
| --- | --- |
| Deterministic inventory or running an already-defined check | `low` |
| Coordinating inventory and recording complete coverage | `medium` |
| Judgement over evidence | `high` |
| The record checks in `audit.md` or truth checks against code | `xhigh` |

Use `max` only for an unusually hard bounded judgement where the extra latency is warranted. It deepens
one agent's work; it does not add coverage.

Codex's reach mechanism is a **subagent workflow**: the in-session delegation controls can fan independent
assignments out across several agent threads and collect their results. A Codex session can start that
fan-out itself when the user or an applicable `AGENTS.md` or skill instruction requests delegation; tool
availability alone is not authority to do so. `ultra`, where the selected model exposes it, combines
maximum reasoning with automatic task delegation, so it is not a pure depth increment and must not be
reported as one. Governing instructions and the runtime's concurrency limit still apply.

## Native sessions and continuity

Codex native rollouts normally live under `<CODEX_HOME>/sessions/YYYY/MM/DD/rollout-*.jsonl`, with older
sessions possibly under `<CODEX_HOME>/archived_sessions/`; `<CODEX_HOME>` normally defaults to
`<user-home>/.codex`. Use `session_meta` to match normalized repository `cwd` and a user-originated main
thread. Exclude subagent and approval-review rollouts. A session index, when present, may help identify
top-level sessions, but content and timestamps still require validation.

Rollouts contain structured messages, tool calls, results, and compaction records. Recover only the
portion needed for continuity and verify all claimed artifacts in the live repository.

A Codex turn ends when the session emits a message with no tool call after it. Native rollout evidence on
2026-09-07 recorded an `agent_message` with `phase: "final_answer"` at `18:45:11.463Z`, then
`task_complete` 114 ms later with no intervening tool call. While work remains outstanding, a message must
not be the turn's last action: report progress if useful, then issue the next call in the same turn.

When local memory use is enabled, Codex injects the store's `memory_summary.md` into new sessions.
The v1 store is `<CODEX_HOME>/memories/`, with `MEMORY.md` as its searchable registry. The v2 store is
`<CODEX_HOME>/memories_v2/`, where the summary points directly into `rollout_summaries/`. See the
[Codex memory documentation](https://learn.chatgpt.com/docs/customization/memories).

The mention search in `active-agent.md`, *Authority transaction and continuity*, covers the injected
summary, `MEMORY.md` where present, project-relevant notes in `extensions/ad_hoc/notes/`, and relevant
guidance in the files the summary or registry points to. Check both stores when the client uses both.
Keep memory content in Codex's local store. Disregard a stale claim as soon as it is confirmed.

On an explicit user request to correct or forget a claim, add a `<timestamp>-<short-slug>.md` note under
the store's `extensions/ad_hoc/notes/` with the replacement or the claim to remove. Codex applies the
note during background consolidation and refreshes the generated summary and registry where present.
Verify that the affected guidance and index reflect the request before reporting it complete.

## Permissions, artifacts, and publication

Runtime sandbox and approval rules control execution; they do not grant task authority. Return useful
artifacts through shared files or explicit worker reports. Repository authorization to commit or publish
still governs publication; a runtime escalation is an execution mechanism, not a second policy decision.

**Selective routine execution.** Keep `approval_policy = "on-request"` and
`approvals_reviewer = "auto_review"` when remaining approval requests need automatic review. Ordinary
workspace reads already run inside the sandbox. For trusted commands needing host execution, place
`prefix_rule(pattern=[...], decision="allow")` in a `.rules` file beside an active configuration layer,
for example `~/.codex/rules/default.rules`, then restart Codex. Project-local rules require a trusted
project configuration layer; managed restrictions still win. Changing the reviewer only selects who
handles a request, not which operations create one.

Allow only reviewed, fixed-purpose read/inspection, screenshot, local-build, host-test and checker
entry points. A host-test runner must exclude device integration, and an inspection runner must exclude
input actions, installs, resets and data writes. Generated build/test/capture artifacts are part of those
routine operations; restoring persistent data is a separate entry point. Do not allow a general shell,
interpreter, `adb shell` or unrestricted test prefix. Prefixes permit trailing arguments: validate the
runner's accepted arguments, rather than assuming a prefix describes every possible side effect.

For a profile keeping mutations reviewed, give delete, persistent-data-overwrite, upload and push entry
points explicit `decision="prompt"` rules, including the exact executable/argument spelling actually used.
For example, `prefix_rule(pattern=["git", "status", "--short"], decision="allow")` permits that read form,
while `prefix_rule(pattern=["git", "push"], decision="prompt")` keeps that push form reviewed; adapt both
to the actual invocation. Matching prompt rules override
allow rules. This is a command filter, not a semantic guarantee about arbitrary script contents or other
write tools; keep mutating entry points separate. Neither this dossier nor a proposed tool-call prefix
installs an active policy. Policy changes remain user/admin configuration work.

Check candidate rules without executing their commands:
`codex execpolicy check --rules <candidate.rules> -- <executable> <arguments>`. Demonstrate allow for each
routine form and prompt for delete, overwrite, upload and push forms before adopting the configuration.
Local native checks on 2026-10-12 confirmed those decisions for separate synthetic entry points; they did
not test an active session's reviewer invocation count. Use literal executable paths or the installed
host-executable resolution mechanism when a basename rule does not match a Windows invocation.

Sources: [Rules](https://learn.chatgpt.com/docs/agent-configuration/rules),
[Configuration Reference](https://learn.chatgpt.com/docs/config-file/config-reference),
[Auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review).

**Pushing with execution approvals.** Once the repository's commit-and-push is authorized, execute the
push without asking the user to authorize that repository operation again. Run it as a standalone command
with the absolute repository path, exact destination and branch:

```text
git -c safe.directory=<absolute-repo> push <remote> <branch>
```

Use the current execution tool's declared approval mechanism; do not infer it from another runtime. The
`exec_command` interface exposes `sandbox_permissions: "require_escalated"`, `justification`, and
`prefix_rule`. When that interface requires escalation, submit the authorized push with a justification
naming its destination and branch. If requesting a reusable prefix, include the full destination and
branch, not merely the Git executable or shell:

```text
["git", "-c", "safe.directory=<absolute-repo>", "push", "<remote>", "<branch>"]
```

When the selected profile keeps pushes reviewed, omit a reusable allow-prefix request for a push;
use its prompt rule instead. The reusable-prefix example applies only when the user's policy permits it.

The request carries existing repository push authorization; it does not request new task consent or
guarantee execution approval. If execution rejects it, keep the commit and report the literal platform
blocker. Never describe that rejection as missing user authorization, broaden the approval, or bypass
the reviewer. Verify an accepted push under `active-agent.md`'s publication rule; permission to execute
and evidence that publication succeeded are separate.

A yielded `exec_command` result with a `session_id` identifies a command that is still running, including
when its `output` is empty. Empty output on a live session is not a completed command and must not be read
as a finished check that found nothing. Preserve the complete result and collect that exact session with
`write_stdin` until it reports completion before starting another wait.

`write_stdin` collection returns after approximately 300 seconds while a command may continue running;
measured returns were 300.007 s and 300.011 s. One launch plus two chained collections spanned a
615.085-second command, which completed normally. A wait longer than five minutes therefore uses one
launch plus as many collections as completion requires, not one blocking call.
