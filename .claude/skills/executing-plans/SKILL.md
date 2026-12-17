---
name: "executing-plans"
description: "Use when executing an implementation plan in the current session as the implementer yourself, task by task, with a progress ledger and one final review."
---

# Executing Plans

Execute the plan yourself, task by task, in this session: no implementer
subagent per task, no reviewer per task. One fresh-context review of the
whole branch at the end.

**Core principle:** The plan already did the thinking. Execute it exactly,
prove each step with a test you watched fail and then pass, and leave a
record that survives your own forgetting.

**Narration:** between tool calls, narrate at most one short line — the
ledger and the tool results carry the record.

**Continuous execution:** Do not pause to check in with your human partner
between tasks. Execute all tasks from the plan without stopping.

**Rulings, not stalls.** Conflicts, ambiguities, plan defects — decide them.
The spec is the binding authority, the plan is its argument, and your
judgment settles what neither answers. Record every decision in the ledger
as `Ruling: <what you decided> — <why> — <what it costs if wrong>`, and keep
going. Deviating from the plan without a ledgered ruling is a decision made
in secret.

Four things stop you, and only these: an irreversible or destructive
operation; a security-sensitive action; a side effect outside this
workspace that norms say you ask about first (a merge, a push to a shared
branch, a publish); and a plan so broken that every path forward is a
guess. For those, stop and ask.

## When to Use

- You have a plan (e.g. from writing-plans) and your human partner chose
  inline execution, or no subagent tool is available.
- Tasks are mostly independent.

Prefer subagent-driven execution when your human partner wants a review
gate on every task, or when the plan is very long.

## Setup

Ensure the work happens in an isolated workspace (see using-git-worktrees).
Never start implementation on a main/master branch without your human
partner's explicit consent.

Conversation memory does not survive compaction. Track progress in a
ledger file, not only in todos.

- Use a git-ignored workspace directory for this plan:
  `<repo-root>/.superpowers/sdd/<plan-basename>/` (add `.superpowers/` to
  `.gitignore` if needed). Another plan's directory is never yours.
- Check for `<workspace>/progress.md`. If its first line names your plan
  file, tasks with a `Task <N>: complete` line are DONE — do not redo them;
  resume at the first task without one. After compaction, trust the ledger
  and `git log` over your own recollection.
- Otherwise create it with the first line
  `# SDD ledger — plan: <plan file path>`.

Read the plan once, note its context and Global Constraints, and create a
todo per task. If the plan names a Spec, read that too: conflicts inside
the plan resolve against it. A plan with no reachable spec gets a ledger
note saying so.

**REQUIRED:** follow test-driven-development for every step of every task.

Before Task 1, scan the plan's Interfaces blocks for conflicts: for every
task that consumes what an earlier task produces, one ledger row — the two
tasks, what one produces against what the other consumes, and what you
found. If tasks share nothing, write `Pre-flight: no shared interfaces`.
Rule on each conflict with the spec as authority and record the ruling.

## The Task Loop

Redirect long test output to a file in the workspace and read its tail;
re-read only the current task's section of the plan, not the whole plan.

### 1. Take the task

- Record BASE: `git rev-parse HEAD` (the commit this task's range starts from).
- Re-read the task's section of the plan in full, even if you remember it:
  the plan has the exact values, signatures, and test cases.
- Mark the task's todo in_progress.

### 2. Work the steps

The plan's steps are already in RED-GREEN order; follow them under TDD. A
test step's code is written first and run first. A test that passes before
the implementation exists is a finding about the test.

Every step that runs a command has an `Expected:` line. Run it, read the
output, and compare:

- **Matches.** Next step.
- **The code is wrong.** Use systematic-debugging. Find the cause; never
  patch the symptom to make the output match.
- **The plan is wrong** — a step contradicts the spec, an interface doesn't
  match, a command cannot work. Rule on the smallest change that satisfies
  the spec, ledger it as `Task <N>: Ruling: <finding> — <decision and why>`,
  and continue.

Commit as the plan's commit steps say.

### 3. The completion contract

Before a task's ledger line, all of these are true, with evidence in this
session:

- Every test the task names exists and ran, and you read the output.
- The final test run for the task passed.
- Every `Expected:` line was compared against real output.
- Every deviation has a `Ruling:` line in the ledger.

Follow verification-before-completion. If any item is missing, finish it.

### 4. Complete the task

Run the task's test command, saving full output to
`<workspace>/task-<N>-tests.log`. Only if it passes, append to the ledger
(in the same call as the commit where possible):

`Task <N>: complete (commits <base7>..<head7>, tests: <command> → <result>)`

A failing run records nothing. Mark the todo complete and take the next task.

## Final Review

Produce the whole-branch diff (`git diff $(git merge-base main HEAD)..HEAD`)
into a file in the workspace.

**With a subagent tool:** dispatch one reviewer on the most capable model,
using the requesting-code-review template, with the diff, plan and spec
paths, the plan's Review Focus section verbatim, and a pointer to the
ledger's `Ruling:` lines. Do not skip it or replace it with your own read.

**Without a subagent tool:** perform that review yourself as a separate
pass, write `Final review: self-review (no subagent tool)` to the ledger,
and say so in your final message.

Re-grade findings by effect on a reasonable person using the software, not
by whether the spec names the trigger. Every "declined to judge" line from
the reviewer becomes a ledgered ruling. Then:

- **Critical and Important** enter ONE fix pass. Each fix: write the test
  that reproduces the finding, watch it fail, make it pass, run the whole
  suite. Ledger as `Final: fixed <finding> — <test> RED→GREEN, suite <N>/<N>`.
- **Minor** goes to the ledger as `Final: minor (deferred): <one-liner>`.
- A finding you decide not to fix is a ruling:
  `Final: Ruling: <finding> — <why the code stands> — <cost if wrong>`.

There is no second fix pass.

## Finish

Collect every `Ruling:` line into your final message under "Rulings I
made", in order, each with its cost if wrong, and every `minor (deferred)`
line under "Deferred minors". Both lists are exhaustive.

When the final review is clean and fixes are committed, delete this plan's
workspace directory. Then use finishing-a-development-branch.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "I remember what Task N says" | You remember a summary. Re-read the task. |
| "The plan's code is right, skip watching the test fail" | A test you never saw fail proves nothing. |
| "I'll run the full suite at the end instead" | Per-step runs show which step broke it. |
| "The plan is wrong here, I'll just do the right thing" | Do it and ledger the ruling. |
| "I'll write the ledger lines after a few tasks" | Compaction does not wait. One line per task. |
| "Let me check in before the next task" | Only the four stops stop you. |
| "I read my own diff; the final reviewer is redundant" | Same author, same blind spots. |
| "Tests should pass, the change was trivial" | "Should" is not evidence. |
| "The reviewer said Minor, so it's Minor" | Grade what the person gets. Re-grade, then gate. |
| "The fix is obvious, no need for a failing test first" | The failing test is the only proof the finding was real and is gone. |
| "I'll fix the minors too while I'm in there" | Ledger them; your partner decides. |