# Plan Template

> Copy and fill. Timestamps in UTC via `date -u +"%Y-%m-%dT%H:%M:%SZ"`. Keep the sections for the ticket's type, delete the rest and the guidance in angle brackets.

```md
---
created_at: <UTC timestamp>
updated_at: <UTC timestamp - update on every edit>
ticket: <KEY-123>
type: <feature | fix | chore>
reviewed: <yes | no - and why not>
---

# <KEY-123>: <title>

## Problem

<feature: the problem or opportunity in user or business terms, not the solution restated.
chore: why it's worth doing now - what it unblocks, removes, or de-risks.
fix: the observed and expected behaviour.>

## Root Cause

<fix only. How to reproduce it (exact commands or inputs), the evidence from symptom to cause, and the explanations ruled out. Why it happens, not a restatement of what happens.>

## Approach

<The chosen approach and why. For a fix, why it makes the cause impossible rather than the symptom unlikely. For a chore, what's explicitly out of scope so the implementer doesn't expand it.>

### Decisions

<Choices the implementer must not reopen, each with its reason - including any the user made.>

### Alternatives Considered

<At least one meaningfully different option and the smallest change that could correctly solve the problem. One line each on why it was rejected.>

## Prior Art

<Existing code the implementer should follow, by path, with what it shows.>

## MR Stack

| # | Scope | Done when | Depends on |
|---|-------|-----------|------------|

<Seam order: preparatory refactor, then core change with tests, then trailing fixes. "Done when" names the behaviour and tests that prove the MR, including the regression test for a fix. One MR is normal for fixes and chores - one row, and say why no seam exists.>

## Acceptance Criteria

- [ ] <independently verifiable - "works correctly" is not one>

## Validation Commands

<Commands that exist in this repo. For a fix, include re-running the reproduction.>

## Open Questions

<Unresolved ambiguities and review findings not applied, each with why. Delete if empty.>
```
