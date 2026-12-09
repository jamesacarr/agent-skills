---
name: plan-ticket
description: Authors an implementation plan for a ticket - codebase research, a scope check that returns a proposed split when the work is bigger than one ticket, and a persisted plan.md with an MR stack, reviewed once when the design is hard to reverse. Use when planning a ticket, spec'ing out a feature, fix, or chore before implementation, or whenever a plan is needed before implementing. Produces the plan or the split only. Do NOT use for writing ticket content (use write-tickets) or for executing a finished plan.
---

# plan-ticket

## Essential Principles

- **A plan covers one ticket.** When research shows the work is really a project, the useful output is a proposed split, not a longer plan. A plan spanning repos, teams, and a dozen MRs costs a lot to write and review, and goes stale before the last MR lands.
- **The plan carries decisions, not instructions.** The implementer is a capable model reading the same repo. It needs the goal, the design decisions with their reasons, the prior art to follow, and what "done" means for each MR. Step-by-step instructions go stale, anchor the implementer, and make the plan long enough that every review of it is expensive.
- **Review is for designs that are expensive to get wrong, and it runs once.** Repeated rounds of critics re-read an ever-larger plan; one fresh read at the right moment catches what matters.

## When to Use

In a ticket flow, this skill runs after the ticket is validated and a branch or worktree exists, and before implementation. Its output is the input to implementation, and the user can ask to approve it first.

Skip it when the user asks for a direct change with no ticket-shaped scope - planning a one-line edit is waste.

## Steps

### Step 1: Intake

Get the ticket details (key, description, acceptance criteria) from the conversation, the tracker's skill, or the user - never plan from a bare key. Check the ticket still describes a real problem; a stale ticket should stop here, before research.

Classify it as a feature (new or changed behaviour users notice), a fix (existing behaviour is wrong), or a chore (no user-visible change). The type decides which template sections apply.

### Step 2: Research

Learn enough of the codebase to make the plan's decisions: the project's conventions (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`), prior art the implementer should extend rather than reinvent, what the change touches, and the repo's real validation commands.

For a fix, reproduce the symptom - or for production-only bugs, gather the logs, traces, and error reports - and establish the root cause before designing anything (see debug-code). A fix designed before the cause is known is a guess.

### Step 3: Check the Scope

Before writing a plan, decide whether this is one ticket. Signals that it isn't:

- More than one repo or deployable has to change
- The MR stack is long enough that the plan will go stale before the last MR lands
- It waits on something outside the team's control: a schema publish, another team's change, a permission model change
- Parts of it deliver value, or could ship, on their own

Weigh them rather than counting them: a config change and its one consumer in a second repo can still be one ticket.

If it isn't one ticket, stop. Don't write plan.md. Return a proposed split to the user: for each candidate ticket, a title, what's in and out of scope, what it depends on, and why it stands alone, in the order they should land. The user decides whether to restructure the tickets (write-tickets drafts them) and which one to plan first.

### Step 4: Clarify

Before writing, ask the user about ambiguous requirements, competing approaches, breaking changes (API contracts, schemas), and UX decisions. Answers now are far cheaper than a plan or an implementation built on the wrong assumption.

### Step 5: Author

Write the plan from templates/plan.md to `.planning/<TICKET-KEY>/plan.md`, unless the project has its own plan location (`specs/`, `docs/plans/`).

- Include the smallest change that could correctly solve the problem among the alternatives - first designs skew toward adding surface.
- No code in the plan, except a schema or data shape that is itself the design contract. Code written now goes stale and anchors the implementer.
- Design the MR stack here; left to implementation time, it collapses into one oversized MR. Seam order: preparatory refactor (no behaviour change), then the core change with its tests, then trailing incidental fixes. Each MR merges cleanly and leaves the codebase working without the later ones. Keep each within the user's MR-size guidelines (default ~300 production lines, excluding tests, renames, lockfiles, and generated files).
- If the plan keeps growing, revisit Step 3 rather than writing on - length is often the first sign the work is more than one ticket.

### Step 6: Review

Get a review when the design is hard to reverse - a schema or data model, a public API or contract, a permission model, a shared abstraction - or when the user asks for one. Otherwise skip it and say so in the handoff.

The review is one fresh-context reviewer (a subagent, on whichever model the design's stakes warrant), because the author's own context will defend its choices. Give it the plan path and ticket summary, and ask it to verify the plan against the repo and report what would make the plan fail or cost the team later: the wrong problem or size, a cause that isn't established, a pattern forked instead of extended, a shortcut that's expensive to reverse. Each finding needs its evidence. Without subagents, do a separate self-review pass against the same brief and say it was a self-review.

Fix findings that would make the plan fail or are expensive to reverse; take the rest on judgement. Re-review only if a revision changed the design. If a finding conflicts with a decision the user made, take it to the user instead.

### Step 7: Handoff

Report to the user:

- The path to plan.md
- The MR stack, one line per MR
- Whether it was reviewed, and any findings you didn't apply, with why
- Open questions needing their decision

If the user asked to approve the plan, stop for their response. Otherwise implementation can carry on from plan.md, one MR at a time - unless an open question needs the user's decision before the work it affects.

## Related Skills

| Skill | Boundary |
|-------|----------|
| write-tickets | Authoring tickets, including the ones a proposed split becomes. plan-ticket consumes a ticket; it doesn't write one. |
| use-jira / use-gh | Fetching ticket details and updating ticket status. |
| debug-code | For fixes, the evidence-gathering discipline behind the root cause. |
| implement-ticket | Executes the plan, MR by MR, and chooses the implementer's model. |

## Templates

| Template | Purpose |
|----------|---------|
| templates/plan.md | The plan, with sections marked by ticket type. |
