# Decisions and Devil's Advocate Policy

Use Level 1 for consequential decisions. Use Level 2 only for high-impact, hard-to-reverse, or genuinely
disputed decisions, and only when the user explicitly asks for it or a Project Instruction the user
approved expressly authorizes it for the current scope. A decision being hard is not authority to start a
council. Standing permission is not asked for again. State the trigger before starting. When no council is
authorized, Level 1 and any otherwise permitted independent verification remain available.

## Level 1

Re-read relevant context and prior reasoning. Compare viable alternatives and trade-offs. Separate
evidence from assumptions, revisit relevant prior mistakes, identify risks and reversibility, map the
affected scope, and surface open questions. Apply coding-specific lenses only to code-affecting
decisions. Record the settled result where `context-routing.md` places it: Rationale for a decision that
outlasts the current run, that run's Build Log entry for one that does not.

The coding-specific lenses, plus any the project adds:

- Naming: descriptive, and following the project's naming conventions?
- Boundaries: does it cross a layer or module boundary the project forbids?
- Duplication: is equivalent logic already defined elsewhere?
- Security: hardcoded secrets, unvalidated input, or data access outside the sanctioned layer?
- Side effects: does it change other callers or startup behavior?
- User-facing text: does it follow the project's text and localization conventions?

## Level 2 council

Create exactly six independent, terminal, read-only reviewers in addition to the Active Agent:

- two Architects;
- two Engineers; and
- two Technicians.

The Active Agent never occupies a seat. Failure of any seat invalidates the council.

Give every seat the same decision, evidence, constraints, and candidate options, while assigning useful
independent review lenses. Reviewers do not edit or coordinate with one another. The Active Agent
synthesizes their votes and reasoning.

Keep every leaning out of the council. The brief states the options without the user's or the Active
Agent's preference between them and without labels such as "recommended". When a record or file a seat
may read already states such a preference, the brief names it, down to the section, and tells every seat
not to read it. Each seat reports whether it met a stated preference anyway; the synthesis and the
Rationale entry name every seat that did.

A clear vote winner is selected. Without a clear winner, select the best-supported option from the
evidence and reasoning. Preserve material dissent; do not default to the most conservative option.

Emit exactly one verdict:

- `DAP: no dissent — chose [option] — [reason]`
- `DAP: dissent on [topic] — chose [option] — vote [count] — [reason]; dissent: [summary]`

Rationale stores the decision, vote breakdown, strongest support, material dissent, and verdict. Do not
store six full reviewer transcripts unless they are independently needed evidence.
