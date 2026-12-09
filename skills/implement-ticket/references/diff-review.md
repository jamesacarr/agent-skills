# Diff Review

> A fresh-context review of an MR's diff against plan.md before the MR opens, for MRs where the implementer made judgement calls. It checks the finished MR against its completion criteria and looks for the shortcuts the implementer took alone.

## When to review

Most debt enters at implementation time: the implementer meets a case the plan didn't anticipate and takes a shortcut - a second helper beside the one it should have extended, a TODO, a suppressed lint rule, a test weakened until it passes. A reviewer sharing the implementer's context inherits its justifications, so the review is a fresh invocation, and it runs before the MR exists rather than as MR comments the user has to triage.

Review an MR when that risk is real: it makes decisions the plan left open, touches something hard to reverse, or adds a lot of new code. Skip it when the validation commands are the whole check, like a CSS or copy fix, and say so in the summary. This review doesn't hunt correctness bugs; where the harness has a code-review skill, use it when the MR warrants one.

## Brief

Give the reviewer plan.md, the MR's row in the stack, and the diff command: `git diff <base>...HEAD` on the MR's branch, where base is the branch this MR depends on, or the default branch for the first. Ask it to verify against the working tree, not the diff alone, and report:

- **Done:** the MR's "done when" and the acceptance criteria it covers are met, and the plan's validation commands pass - it re-runs them rather than trusting the implementer's summary
- **Scope:** nothing outside the MR's scope landed - no drive-by refactors or unrelated fixes - and its reviewer-facing size is within the plan's cap
- **Decisions:** the plan's decisions were followed, and any deviation is justified in a commit message
- **Shortcuts:** TODOs, suppressed lint or type errors, skipped or weakened tests, hardcoded values, copied logic, or a second way of doing something the prior art already does

Each finding names the file (with a line where it helps), what's wrong, and the evidence. Run it as one read-only subagent, on a model able to judge the implementer's work. Without subagents, do a separate self-review pass against the same brief and say in the summary that it was a self-review.

## Acting on findings

Fix what would block the MR - unmet done criteria, failing validation, a shortcut that's expensive to reverse - before it opens. Fix or note the rest in the MR description with the reason. Re-review only if a fix changed the design. If a blocking finding contradicts the plan itself, the plan was wrong, not the code: take it to the user with the plan section it contradicts.
