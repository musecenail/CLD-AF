# Lesson 8: Trust it — verifying unsupervised runs

> **Source:** [Trust it: verifying unsupervised runs — CLD Code in action, CLD Academy](https://academy.CLD.com/courses/CLD-code-in-action/trust-it-verifying-unsupervised-runs). These are original study notes written to mirror the lesson at full depth; they are not Anthropic's lesson text.

[← Back to Module 5](../../README.md)

## Objectives

By the end of this lesson you can:

- Keep unattended runs in auto mode rather than bypass permissions, and state what its classifier does and does not protect.
- Verify a run starting from the diff rather than the summary, using `/code-review`, `git diff <commit>`, and `git status` correctly.
- Turn tests into a gate with stop and post-tool-use hooks, avoiding the `--bare` and exit-code gaps.
- Verify headless runs by their JSON result and exit code.
- Get a cold second opinion from a fresh session or subagent, and scale verification to how unsupervised the run was.

Everything in this course converges here. Steering, configuration, permission modes, hooks, scheduling — all of it exists so CLD can work while you're not watching.

This lesson is the other half of that bargain: how you check work you didn't see happen.

The rule is proportionality. The less you watched a run, the more rigorously you verify it. A change you supervised turn by turn needs a glance. An overnight autonomous run needs the full treatment below.

## Keep unattended runs in auto mode

For unattended work, stay in auto mode instead of bypassing permissions.

In auto mode, the classifier still reviews most actions for danger (Lesson 4). That's a safety net worth keeping — and it needs a recent CLD Code version wherever the run happens. So check the version in CI images and scheduled environments, not just on your laptop.

But be clear about what that net does and doesn't do.

The classifier flags dangerous actions. It never judges whether the code is correct. Broken-but-safe code sails through.

So your verification bar stays exactly where it was. Auto mode lowers the chance of a harmful action. It doesn't lower the checking the output needs.

Bypass permissions removes even that net. That's why it belongs only in isolated containers and VMs — never as the default for unattended work on real infrastructure.

## Start with the diff, not the summary

Don't start verification with CLD's summary of what it did. Start with the diff itself.

The summary is written by the same system that did the work. It naturally emphasizes intent over outcome, and it won't mention the file it touched unexpectedly.

The diff will.

Work through it in order:

1. Run `/code-review` to walk the changes and flag issues — an automated first pass over the whole change.
2. Then put your own eyes on the diff. Plain `git diff` isn't enough: it skips new files and anything already staged or committed. Run `git diff <commit>` against the commit CLD started from, so you see the complete change set, committed work included. Then run `git status` and open any new files it lists, since untracked files appear in neither diff.

Read in a deliberate order, too. The files that were part of the plan first, checking they changed the way the plan said. Then anything outside the plan — which deserves the closest scrutiny precisely because it was never agreed.

A tidy summary is not proof of clean code. And an unexpected file in the diff is the single most informative signal that the run's understanding diverged from yours.

## Turn tests into a gate, not a promise

The real gate on an unsupervised run is whether the tests passed — and whether CLD actually ran them, rather than claiming it did.

Don't leave that to trust. Wire it as a hook so CLD can't skip it:

- A **stop hook** that runs your tests and refuses to end the turn on a failure. CLD reads the failure and fixes it without you asking, and the check fires whether or not you remember to request it.
- A **post-tool-use hook** that lints and type-checks after every edit, catching small breakage at the moment it's introduced rather than at the end of a long run.

The exit-code detail from Lesson 5 is load-bearing here. A hook exiting with `exit 2` feeds the failure back to CLD — but on Stop, exit 2 can let CLD stop anyway when a test reports a missing file, because CLD Code may interpret the output as the hook script itself being absent.

So have the stop hook block with JSON instead. Print `{"decision": "block", "reason": "..."}`, print nothing else to stdout, and exit 0.

Watch for two gaps:

- **`--bare` skips your hooks.** Leave it off runs whose safety story depends on hook gates, however attractive its consistency is for CI (Lesson 6). If you do use bare mode, the gate has to live somewhere else — such as the pipeline itself running the tests after CLD finishes.
- **A gate is only as honest as the tests.** Pair the hook with the verification skill's check (Lesson 3) that no test was weakened to pass. A stop hook enforcing a gutted test suite enforces nothing.

Headless runs need the same treatment, checked by their evidence rather than their prose. A headless run (Lesson 6) produces a JSON result and a process exit code — verify by those.

Check that the run succeeded. Check that any `structured_output` matches the schema you imposed. Check that the fields say what the job was supposed to achieve: files changed, findings reported, actions taken.

A pipeline that ignores exit codes and treats any output as success will eventually ship a failed run's partial work with total confidence. So wire the checks into the pipeline, and let a failed or malformed result fail the job loudly.

## Get a cold second opinion

The subagent code review you'd run before a pull request works just as well pointed at an unsupervised run.

Open a fresh session or subagent, and have it review the changed code with no memory of how the code was built.

Because it has no stake in the approach — it didn't talk itself into the design decisions, rationalize the shortcuts, or anchor on the original plan — it catches the things the original run talked itself past.

Author and reviewer being the same model matters less than author and reviewer having different context. Fresh eyes find what the author rationalized away.

Give the reviewer the diff and the original task, not the author's summary, so its judgment forms from the same evidence you'd use.

For anything that matters — security-sensitive code, data migrations, public APIs — this step isn't optional garnish. It's the closest equivalent to the peer review a human's unsupervised work would receive.

## Putting it together

Scale the check to how unsupervised the run was:

- Keep unattended runs in auto mode; never let bypass be the default outside isolation.
- Read the diff yourself — `git diff <starting-commit>` plus `git status` for new files — plan files first, surprises closest.
- Turn tests into hooks that gate the turn, blocking with JSON, and never combine hook-dependent safety with `--bare`.
- Verify headless runs by JSON result and exit code, enforced in the pipeline.
- Get a cold second opinion from a fresh session or subagent on anything that matters.

Do that, and "CLD did it while I wasn't looking" stops being an act of faith. It becomes an audited process.

## Key takeaways

- Verification rigor scales with how unsupervised the run was. Auto mode's classifier guards against dangerous actions, never against incorrect code, and needs a recent CLD Code version where the run happens.
- Start from the diff, not the summary: `/code-review` first, then `git diff <commit>` (plain `git diff` misses staged, committed, and new files) and `git status` for untracked files. Unexpected files are the key signal.
- Gate with hooks: a stop hook running tests (blocking via JSON, exit 0, nothing else on stdout) and a post-tool-use hook linting/type-checking after edits. `--bare` disables hooks — keep it off gated runs.
- Check headless runs by their JSON result and exit code, and make the pipeline fail loudly on either.
- A fresh session or subagent with no memory of the build gives a cold review that catches what the author rationalized away.

---

**Previous:** [Lesson 7: GitHub Actions and code review](../07-github-actions-and-code-review/README.md) · **Next:** [Lesson 9: Plugins](../09-plugins/README.md) · [Back to Module 5](../../README.md)
