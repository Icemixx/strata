# Truth audit

Use this procedure for an unqualified, seasonal, or full-application audit, and for auditing the authority records. It examines whether records are accurate and sufficiently complete for their declared scope, and whether the application satisfies its governing requirements. The first pass is read-only and reports in the reply. Saving the report, tickets, and remediation each require authorization.

Code is evidence of what happens, not automatic proof of what should happen. A record can describe a defective implementation accurately, and code and prose can agree while both violate a governing requirement. Those are correctness findings. A request for code simplification, maintainability, dead-code, or optimization opportunities uses `refactor.md`; do not start that separate review from this procedure unless the user asks for both.

## Record reasoning depth

Record the actual reasoning depth for each pass when it is available; otherwise record it as unverified. Before beginning, read the applicable harness dossier for its advisory audit guidance. Work proceeds at the user's chosen effort; an audit does not pause or request a change solely because it differs from a recommendation. Depth does not replace coverage: narrow a pass and say so rather than reading a broad scope shallowly.

## Declare coverage

Record the revision and worktree state, requested roots, records and flows, exclusions, available environments, selected checks, and gates that cannot run. Read Project Instructions and any audit supplement applicable under their routes. Inventory material first-party surfaces and classify generated, vendor, archive, and test material by role. Every declared area ends reviewed, excluded with a reason, or not assessed with a named blocker. The archive is provenance only when the requested audit includes it.

## Establish governing claims

Read the relevant Instructions, technical State, tickets, Rationale, and Build Log with their different time meanings. Superseded Rationale is history, not a governing claim. A dated Build Log event remains a dated observation; its disagreement with current State does not establish a conflict merely because one is newer. Establish which requirements and invariants govern before treating an implementation, comment, or test as a pass.

## Check claims and behavior in both directions

Trace material requirements through entry points, validation, calculations, state transitions, persistence, reload or synchronization, failure handling, and user-visible outcomes. Inspect implementing code and callers; comments, test names, and passing tests are claims or evidence, not self-proving contracts. Also identify material behavior absent from the records when it exposes a missing claim within the declared scope.

Apply the relevant correctness lenses: data, schema, and access integrity; versioning and migration contracts; resource ownership and lifecycle; concurrency; error handling; security and privacy boundaries; and dependency behavior against required invariants. Test whether a relevant check can detect the claimed failure. Do not imply current external advisory research or runtime/device validation unless performed. Project hard constraints cannot be waived by refactor economics: report a demonstrated defect even when correction is expensive, and do not weaken a checker or substitute an unrelated green test for a required observation. Performance belongs here only for a demonstrated contract violation or unbounded resource behavior that threatens required operation; discretionary speedups belong to `refactor.md`.

## Compare records

Find duplicates, overlapping or contradictory claims, superseded claims left live, a replaced decision outside `rationale/superseded/`, wrong current/completed status, missing qualifications, and broken evidence relationships. Use `consolidation.md` for the semantic definitions. Do not select the newest record merely to resolve a conflict: preserve competing claims and request the decision that evidence cannot supply. Intentional complementary records remain distinct.

## Assess without changing anything

The first pass delivers the assessment in the reply. For every finding, identify the claim or requirement, record and code or evidence locations (both records for a record conflict), observed result, verified or probable status, consequence, affected scope, missing evidence, and smallest correction. An absence finding names the searched scope and expected source. Severity follows demonstrated consequence and scope; never inflate it. Deduplicate one cause while retaining affected occurrences. Refer an incidental structural opportunity to `refactor.md` without expanding this pass.

The assessment states revision, scope, coverage, prioritized findings, literal verification, exclusions, blockers, and supported strengths. It is **Complete for declared scope** when every required area was reviewed or explicitly excluded and findings were recorded; defects may remain unfixed. It is **Partial** when a required area was not assessed. Remediation status is separate. Do not claim whole-application correctness beyond the covered scope.

Close with up to five supported material correctness risks if the application ships as examined; fewer or none are valid. Completing the assessment does not authorize tickets or remediation, launch a refactor review, or generate a Guide; out-of-date record statements are the exception, corrected at once (`instructions.md`, Evidence and changes) and listed in the assessment.

## Save the report

This section also governs `refactor.md`. Deliver the complete first-pass assessment, including every finding's detail, in the reply. Ask whether the user wants it saved unless they already explicitly requested saving. Conducting the review alone creates no report or Build Log entry. If saving is authorized, exclude all material Universal Instructions protect. Use a report path supplied by Project Instructions; otherwise use the procedure's default path — here `_sediment/truth-audit-YYYY-MM-DD.md` — adding the next unused `-2`, `-3` suffix on a same-day collision. Preserve an earlier report rather than overwriting it. Then append a dated Build Log entry that names the review and the revision it examined and links the report by relative path; a report no record names is lost. Name the report's path in the reply.

An authorized save writes nothing else. Findings become tickets only when the user says so; ask in the reply. Remediation and publication stay separately authorized. If an authorized save cannot be written, report that limitation; an unanswered offer to save creates no deferred-save obligation.
