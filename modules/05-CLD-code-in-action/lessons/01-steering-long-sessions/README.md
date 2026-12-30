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

## Scope the work first with plan mode

Before CLD writes any code, ask it for a plan.

In plan mode, CLD researches without editing your source files. It reads the codebase, works out what has to change, and gives you a plan to review.

Then actually read the plan. Don't skim it.

A detailed plan leaves fewer surprises for the execution phase. If something is wrong or missing, ask CLD to fix that part. Revising a plan is fast. Letting CLD run on a bad assumption and cleaning up afterwards is not.

A few habits help:

- Use plan mode for multi-file, architectural, or unfamiliar work. Skip it for a one-line fix in code you already know.
- If the plan is close, ask CLD to amend the parts that are off. You keep the parts you already checked.
- Treat the approved plan as the contract. If the diff later includes work that was never in the plan, look closely.

## Steer while CLD works

Once CLD is running, you still have ways to keep it pointed in the right direction. The first is compaction.

### Compact

Compacting summarizes the conversation, uses that summary as the new context, and deletes the old messages. That frees up the context window so the session can keep going.

The risk is obvious: the summary may drop something important. Then CLD drifts — forgetting a decision, reopening a settled question, or breaking an instruction from an hour ago.

So don't run `/compact` by itself. Add instructions after the command that tell CLD what the summary needs to keep:

```text
/compact Keep the API contract decisions and the list of migrated endpoints;
the earlier debugging of the auth token refresh can be dropped.
```

Anything you write after the command shapes what survives. Think of it as a handoff note: the current goal, the decisions made and why, the files in play, the constraints that must hold, and what is left to do.

Compact at natural boundaries, too — after a sub-task finishes, before a new phase starts. Don't wait for the window to force it at a random moment.

### Rewind

Sometimes the problem isn't context size. It's direction. CLD took a wrong turn several prompts ago, and everything since then builds on it.

You don't have to prompt your way back out. Rewind takes you to an earlier checkpoint. Every prompt you send creates one. Double-tap Escape on an empty prompt to open the menu.

You get a few options:

- **Restore code and conversation** — roll back both together. Use this when the whole direction was wrong.
- **Restore conversation** — roll back just the chat. Use this when the code is fine but the discussion went sideways.
- **Restore code** — roll back just the files. Use this when you want to keep what was learned but undo the edits.
- **Summarize from here** — compress everything after the checkpoint. Good when a side exploration is done and you want the space back.
- **Summarize up to here** — compress everything before the checkpoint. Good when a long setup phase can shrink but the recent implementation detail needs to stay exact.

One warning: restoring code can also discard your own later manual edits to a file CLD touched. If you've hand-edited since the checkpoint, commit or copy those files first.

Cheap undo changes how you work. You can let CLD try the bolder approach, because being wrong costs a rewind instead of a cleanup.

## Let CLD run more autonomously

So far, you're hands-on: watching, correcting, steering. If you want more autonomy, you have goal and loop.

### Goal

Goal sets a completion condition. You describe what "done" looks like, and CLD keeps working across turns until a fast evaluator confirms the condition is met. It doesn't stop the first time it thinks it's finished — which is often one failing test short of actually finished.

```text
/goal all tests in src/billing pass and the type checker reports no errors
```

Cancel it with `/goal clear`.

One constraint matters: the evaluator only reads the transcript. It can't inspect your filesystem or run commands itself. So your condition has to be checkable from output CLD actually produces — test results printed in the session, a build log, an exit status echoed back.

"The code is clean" is not a goal. "The test suite passes and lint reports zero warnings, shown in the output" is.

### Loop

Loop re-runs a prompt on an interval, fixed or self-paced. Use it to poll something external — a CI run, a deployment, a long-running job — and act when the state changes, instead of refreshing a dashboard yourself.

Know the mechanics:

- Press Escape to stop a self-paced loop while it waits for its next run.
- A fixed-interval loop keeps running while the session stays open, until you cancel it or 30 days pass. Don't leave one running and forget it.
- Make each iteration self-contained. Describe the check and the action for each outcome: "if CI is green, open the PR; if it failed, read the logs and fix the first failure; otherwise keep waiting."

## Run parallel work with worktrees

One steering wheel, one car. That metaphor breaks when you run multiple agents on the same codebase. Two sessions editing the same files will fight, and you'll get conflicts.

Worktrees fix that. Each session gets its own independent file tree — its own checkout, on its own branch, sharing the same git history. Start one by giving the worktree a name:

```bash
CLD --worktree feature-auth
```

Because each agent has its own tree, they can't clobber each other's changes. You merge the branches when the work is done, with normal git conflict resolution if changes overlap.

Know the lifecycle:

- When a session exits, a clean worktree is removed automatically. If you named the session, CLD asks first.
- Git-ignored files don't count as changes, so they can be deleted along with the worktree. Copy out anything you need before you exit.
- A `.worktreeinclude` file at the repo root lists git-ignored files — a local `.env`, a machine-specific config — to copy into each new worktree. The copy happens at creation time. Later edits to the original don't reach existing worktrees.

One task per tree, one branch per task, merge deliberately. That's what makes parallel agents practical.

## Putting it together

Handling long sessions comes down to a handful of habits:

1. Scope the work first, then steer.
2. Direct your compaction so the summary keeps what matters.
3. Use the rewind menu to course-correct when CLD drifts.
4. Set a goal when you can describe "done" better than you can describe the steps, and loop when the blocker is external state.
5. Run parallel work in worktrees.

Do that, and you can trust a long run without babysitting every step of it.

## Key takeaways

- Plan mode moves mistakes from diffs into sentences, where they're cheap to fix — but only if you actually read the plan.
- Directed compaction is a handoff note you write. Bare compaction is a summary you gamble on.
- Rewind gives you five distinct recoveries. Match the option to whether code, conversation, or context size is the problem, and protect your own manual edits first.
- `/goal` conditions must be verifiable from the transcript alone. Loop is for polling external state, and fixed loops run until cancelled or 30 days pass.
- Worktrees give parallel sessions isolated trees. `.worktreeinclude` seeds each one with your git-ignored local files at creation time.

---

**Next:** [Lesson 2: Writing a CLD.md that CLD actually follows](../02-a-CLD-md-that-follows/README.md) · [Back to Module 5](../../README.md)
