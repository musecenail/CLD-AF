# Lesson 1: Steering long sessions

> **Source:** [Steering long sessions — CLD Code in action, CLD Academy](https://academy.CLD.com/courses/CLD-code-in-action/steering-long-sessions). These are original study notes written to mirror the lesson at full depth; they are not Anthropic's lesson text.

[← Back to Module 5](../../README.md)

## Objectives

By the end of this lesson you can:

- Scope a long task with plan mode before any file changes happen, and review the plan critically.
- Steer a running session's context with directed compaction instead of accepting a blind summary.
- Recover from a wrong turn with the rewind menu, choosing between restoring code, conversation, or both, and summarizing from or up to a checkpoint.
- Hand CLD a completion condition with `/goal`, and poll external state with a loop.
- Run several sessions against one codebase safely using git worktrees, including the `.worktreeinclude` file.

## Why steering is a skill of its own

A short task is a single instruction: fix this, explain that. A long session is different. CLD makes dozens of decisions you never see individually, context fills up and gets summarized, and small misunderstandings compound. The failure mode is rarely that CLD cannot write the code; it is that it writes the wrong code confidently for forty minutes. Steering is the set of habits and mechanisms that keep a long run pointed at the right target without requiring you to watch every step.

There are three phases: scope before it starts, steer while it runs, and decide how much autonomy to grant. Parallel work adds a fourth concern: isolation.

## Scope the work first with plan mode

Plan mode separates research from editing. CLD reads the codebase, works out what needs to change, and presents a plan — but does not modify your source files while doing so. You review the plan, push back on wrong assumptions, add missing pieces, and only then let execution begin.

The discipline that makes this valuable is actually reading the plan. Skimming it defeats the purpose. A thorough plan surfaces the expensive mistakes — a missed call site, a wrong abstraction, an approach that fights the existing architecture — while they are still sentences rather than diffs. Correcting a plan takes one message; correcting an hour of implementation takes a revert and a re-brief.

Practical guidance:

- Use plan mode for anything multi-file, architectural, or unfamiliar. For a one-line fix in code you know, it is overhead.
- When the plan is close but incomplete, ask CLD to amend specific parts rather than regenerating from scratch; you keep the parts you already validated.
- Treat the plan as a contract for the execution phase: if the eventual diff contains work that was never in the plan, that is a signal to inspect closely.

## Steer while CLD works: compaction

Context is finite. When a long session fills its window, compaction summarizes the conversation so far and continues from the summary, discarding the original messages. That keeps the session alive, but the summary is a lossy compression: details that felt unimportant to the summarizer may be exactly the constraint you care about. The result is drift — CLD gradually forgetting decisions, re-litigating settled questions, or violating an instruction from an hour ago.

The fix is to direct the summary. `/compact` accepts instructions describing what the summary should preserve:

```text
/compact Keep the API contract decisions and the list of migrated endpoints;
the earlier debugging of the auth token refresh can be dropped.
```

Anything after the command shapes what survives. A good directed compaction reads like a handoff note to a colleague taking over mid-task: current goal, decisions made and why, files in play, constraints that must not be violated, and what remains. Compact proactively at natural boundaries — after finishing a sub-task, before starting a new phase — rather than waiting for the window to force it at an arbitrary moment.

## Steer while CLD works: rewind

Sometimes the problem is not context size but direction: CLD took a wrong turn several prompts ago and everything since is built on it. Prompting your way back out means arguing with a conversation whose premises are wrong. Rewind instead returns to an earlier checkpoint. Every prompt you send creates one; double-tap Escape on an empty prompt to open the rewind menu.

The menu offers distinct recovery shapes, and choosing the right one matters:

| Option | What it does | Reach for it when |
| --- | --- | --- |
| Restore code and conversation | Rolls back both files and chat to the checkpoint | The whole direction was wrong |
| Restore conversation | Rolls back only the chat; files stay | The code is fine but the discussion went sideways |
| Restore code | Rolls back only files; chat stays | You want to keep what was learned but undo the edits |
| Summarize from here | Compresses everything after the checkpoint | A side exploration is done and you want the space back |
| Summarize up to here | Compresses everything before the checkpoint | A long setup phase can shrink, but recent implementation detail must stay exact |

One caution: restoring code can discard your own later manual edits to files CLD touched. If you have hand-edited since the checkpoint, commit or copy those files before restoring.

Cheap, reliable undo changes how you work: you can let CLD attempt the bolder approach, because being wrong costs a rewind rather than a cleanup.

## Let CLD run more autonomously: goal

`/goal` sets a completion condition and CLD keeps working across turns until a fast evaluator model confirms the condition is met. Without it, CLD may stop the first time it believes it is finished — which is often one failing test short of actually finished.

```text
/goal all tests in src/billing pass and the type checker reports no errors
```

Cancel with `/goal clear`. The critical constraint: the evaluator only sees the transcript. It cannot inspect your filesystem or run commands itself, so the condition must be checkable from output CLD actually produces — test results printed in the session, a build log, a command's exit status echoed back. "The code is clean" is not a goal; "the test suite passes and lint reports zero warnings, shown in the output" is.

Write goals as observable evidence, and make sure CLD's workflow actually emits that evidence before claiming completion.

## Let CLD run more autonomously: loop

Loop re-runs a prompt on an interval, either fixed or self-paced. Its natural use is polling something external — a CI pipeline, a deployment, a long-running job — and acting when the state changes, rather than you refreshing a dashboard.

Mechanics worth knowing:

- A self-paced loop waiting for its next iteration can be stopped with Escape.
- A fixed-interval loop keeps running while the session stays open until you cancel it or 30 days pass — do not leave one running and forget it.
- The prompt should describe both the check and the action on each outcome ("if CI is green, open the PR; if it failed, read the logs and fix the first failure; otherwise keep waiting"), so each iteration is self-contained.

## Run parallel work with worktrees

Multiple sessions in one working tree fight over the same files. Git worktrees solve this by giving each session its own independent checkout of the repository, on its own branch, sharing the same underlying git history.

```bash
CLD --worktree feature-auth
```

Each agent edits its own tree, so concurrent sessions cannot clobber each other; you merge the branches when the work is done, with ordinary git conflict resolution if the changes overlap.

Lifecycle details:

- When a session exits, a clean worktree is removed automatically. If you named the session, CLD asks before removing.
- Git-ignored files do not count as changes, so they can be deleted along with the worktree. Copy out anything you need before exiting.
- A `.worktreeinclude` file at the repository root lists git-ignored files (a local `.env`, machine-specific config) to copy into every new worktree, so each parallel session starts with the local setup it needs. The copy happens at creation time; later edits to the original do not propagate into existing worktrees.

Worktrees are the isolation primitive that makes parallel agents practical: one task per tree, one branch per task, merge deliberately.

## Putting it together

A well-steered long session follows a rhythm: plan first and review the plan like a design doc; compact with instructions at phase boundaries; rewind instead of arguing when direction goes wrong; use `/goal` when "done" is easier to describe than the steps, and loop when the blocker is external state; and give parallel work separate worktrees. None of this requires watching every step — it requires setting up the checkpoints where your judgment applies.

## Key takeaways

- Plan mode moves mistakes from diffs into sentences, where they are cheap to fix — but only if you actually read the plan.
- Directed compaction is a handoff note you write; bare compaction is a summary you gamble on.
- Rewind offers five distinct recoveries; match the option to whether code, conversation, or context size is the problem, and protect your own manual edits first.
- `/goal` conditions must be verifiable from the transcript alone; loop is for polling external state, and fixed loops run until cancelled or 30 days pass.
- Worktrees give parallel sessions isolated trees; `.worktreeinclude` seeds each with your git-ignored local files at creation time.

---

**Next:** [Lesson 2: Writing a CLD.md that CLD actually follows](../02-a-CLD-md-that-follows/README.md) · [Back to Module 5](../../README.md)
