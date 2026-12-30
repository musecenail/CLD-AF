# Lesson 4: Permission modes

> **Source:** [Permission modes — CLD Code in action, CLD Academy](https://academy.CLD.com/courses/CLD-code-in-action/permission-modes). These are original study notes written to mirror the lesson at full depth; they are not Anthropic's lesson text.

[← Back to Module 5](../../README.md)

## Objectives

By the end of this lesson you can:

- Name the six permission modes and the line each draws between what runs freely and what needs sign-off.
- Cycle the everyday modes with shift-tab and read the current mode from the status bar.
- Explain how auto mode's classifier works, what it blocks, what it waves through, and what it fundamentally cannot judge.
- Pair auto mode with a stop hook so intent and correctness are both guarded.
- Choose don't ask for unattended runs and bypass permissions only inside isolation.

## The six permission modes

A permission mode sets the baseline for your session: what CLD may do without asking, and what stops for your approval. Here's the full set, each drawing that line somewhere different:

| Mode | What runs without asking | Reach for it when |
| --- | --- | --- |
| Manual | File reads inside your working directories and some other low-risk actions | Sensitive work, close supervision, learning what CLD does |
| Accept edits | Reads, file edits, and common file-system bash commands (in most cloud sessions, most other shell commands too) | Iterating on code you will review after the fact |
| Plan | Reads; CLD researches and proposes but makes no changes | Scoping before committing to an approach |
| Auto | Everything, with a separate classifier model reviewing most actions before they run | Hands-off work in a repository you trust |
| Don't ask | Reads in working directories and pre-approved tools; anything that would prompt is usually auto-denied | CI, scheduled scripts, overnight batches — no human to approve |
| Bypass permissions | Prompts skipped (apart from a few actions no mode approves on its own) | Only inside an isolated container or VM |

Two qualifications apply across the whole table.

First, the mode is a baseline, not the whole policy. Permission rules in your settings still allow or block specific tools on top of it, even in manual mode.

Second, what a session loads can widen what runs. A mod, a skill, or a subagent carrying its own mode can let some actions proceed that the session mode alone would not. Keep that in mind before you assume a restrictive mode is airtight.

Plan mode has a nuance worth knowing, too. When auto mode is available, plan mode's exploration commands get reviewed by auto's classifier, and approved ones run without prompting you. Research stays fluid while edits remain off the table.

And bypass deserves its warning up front. It skips permission prompts entirely, apart from a small set of actions no mode approves on its own — it's the equivalent of the dangerously-skip-permissions flag. Only run it inside an isolated container or virtual machine, where the blast radius of a mistake is the disposable environment itself. On a machine holding your credentials, your repos, and your production access, bypass removes the last checkpoint between a misunderstood instruction and an irreversible action.

## Cycling with shift-tab

You don't need a command for each mode. Press shift-tab to cycle through the everyday four: manual, accept edits, plan, and auto.

An interactive terminal session starts in auto by default. The status bar at the bottom always shows which mode you're in, so a glance tells you how much leash CLD currently has. Check it before a long run, not after a surprising one.

Don't ask and bypass sit deliberately outside the cycle. They're choices you make at launch for specific situations, not modes you drift into mid-session.

## How auto mode works

Auto is the hands-off mode. CLD runs on its own, but before most actions execute, a separate classifier model reviews them.

The classifier guards **intent**. It watches for moves that escalate beyond what you actually asked for.

Here's the kind of thing it's designed to block:

- Production deploys and database migrations.
- Force pushing, or piping downloaded code straight into a shell.
- Sending sensitive data to external endpoints.
- Irreversibly destroying files that existed before the session.

And it waves through everyday work: local edits in your project, installing dependencies from your lock file, read-only requests, and pushing to branches of the repository you're working in — including the default branch.

The exception is a branch whose name marks it as a deploy target, such as `production` or `gh-pages`. A push there gets judged on its own terms rather than waved through.

Notice what this design implies. Auto mode trusts that work inside your repo, on ordinary branches, is recoverable through git. It concentrates its scrutiny on actions that leave the repo, destroy pre-existing state, or touch production.

So branch protection on your default branch is still your own responsibility, if you want pushes there gated regardless.

## What the classifier can't do

The classifier checks intent, not correctness. It won't catch whether the code works.

Ask CLD to refactor authentication and it writes broken authentication: the classifier waves it through, because broken isn't dangerous. Every action sat within the scope you requested. The result is simply wrong.

That's why you pair auto mode with a stop hook that runs your tests (Lesson 5). The two work together:

- Auto mode watches what CLD is *trying* to do, before most actions run.
- The stop hook confirms the code actually works, after CLD tries to finish.

One guards intent, the other guards correctness. Run auto without a correctness gate and the only review is yours, afterward, on work you didn't watch.

Auto mode's guardrails are also still evolving. Check the current documentation for the up-to-date block and allow lists rather than treating this lesson's examples as permanent.

## Don't ask, for unattended runs

Don't ask is built for situations where no human is around to approve prompts: CI pipelines, scheduled scripts, overnight batches.

CLD runs what needs no approval in manual mode, such as reads inside your working directories, plus the tools you pre-approved. Anything that would otherwise prompt is usually auto-denied, instead of hanging the pipeline waiting for an answer nobody will give.

It isn't in the shift-tab cycle. Turn it on when you start CLD Code:

```bash
CLD --permission-mode dontAsk
```

Two caveats. First, the loaded-components qualification applies here too: an installed mod or a subagent with its own mode can still let some actions run. Audit what the session loads before you rely on don't ask as a hard boundary.

Second, cloud sessions ignore a `dontAsk` default set in your settings files. Check how cloud scheduled tasks handle permission prompts before you schedule one, or your unattended job may behave differently than your local test suggested.

Used well, don't ask plus a carefully pre-approved tool list is the permission shape of automation: the job can do exactly what you listed, and everything else fails closed instead of blocking forever.

## Match the mode to the job

Choose deliberately, per task, based on supervision and reversibility. To sum it up:

- **Manual or plan** when you're scoping, or the work is sensitive.
- **Accept edits** when you're iterating and reviewing diffs yourself.
- **Auto** is the hands-off mode: the classifier checks intent before most actions, and a stop hook checks correctness after.
- **Don't ask** covers unattended pipelines where no one is there to approve.
- **Bypass permissions** belongs only inside isolated containers and VMs.

Pick the mode that fits what you're doing, and let CLD run at that level. The mode is a statement about how much you trust the setup around CLD, not just CLD itself.

## Key takeaways

- Six modes draw six lines: manual, accept edits, plan, auto, don't ask, bypass. Settings permission rules layer on top, and loaded mods/skills/subagents can widen what runs.
- Shift-tab cycles manual → accept edits → plan → auto; interactive sessions start in auto; the status bar shows the current mode.
- Auto's classifier guards intent — blocking deploys, migrations, force pushes, data exfiltration, and destruction of pre-existing files — while waving through ordinary repo work, including pushes to the default branch (deploy-named branches excepted).
- The classifier cannot judge correctness. Pair auto with a test-running stop hook: intent before, correctness after. Check the docs, since the guardrails evolve.
- Don't ask (`--permission-mode dontAsk`) fails closed for unattended runs, but cloud sessions ignore a settings-file default. Bypass belongs only in containers and VMs.

---

**Previous:** [Lesson 3: Verification skills](../03-verification-skills/README.md) · **Next:** [Lesson 5: Hooks](../05-hooks/README.md) · [Back to Module 5](../../README.md)
