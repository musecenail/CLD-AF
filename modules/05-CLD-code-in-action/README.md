# Module 5: CLD Code in Action

Most developers start with CLD Code as a quick-task tool: fix this bug, write this function, explain this file. This module is about the shift to longer, more autonomous sessions you can actually trust — scoping work before it starts, steering it while it runs, configuring instructions CLD follows, enforcing rules that cannot be skipped, handing repeat work to scheduled and headless runs, verifying what came back, and packaging the whole setup for your team. The theme is trust at a distance: not blind trust, and not hovering over every keystroke, but habits and mechanisms that let you delegate real work and check it efficiently.

> **Source:** [CLD Code in action — CLD Academy](https://academy.CLD.com/courses/CLD-code-in-action) (9 lessons). These are original study notes that mirror the course structure; they are not Anthropic's course text. The course assumes you have used CLD Code and know basic Git and command line; scheduled tasks need a paid CLD plan, the GitHub Action needs admin rights on a repo, and managed Code Review needs an Owner on a Team or Enterprise plan.

## Table of contents

- [Course map](#course-map)
- [Steering long sessions](#steering-long-sessions)
- [Writing a CLD.md that CLD actually follows](#writing-a-CLDmd-that-CLD-actually-follows)
- [Verification skills](#verification-skills)
- [Permission modes](#permission-modes)
- [Hooks: the enforcement layer](#hooks-the-enforcement-layer)
- [Routines and headless runs](#routines-and-headless-runs)
- [GitHub Actions and code review](#github-actions-and-code-review)
- [Trust it: verifying unsupervised runs](#trust-it-verifying-unsupervised-runs)
- [Plugins: share the setup](#plugins-share-the-setup)
- [Common mistakes](#common-mistakes)
- [Key takeaways](#key-takeaways)

## Course map

| # | Lesson | What it covers |
|---|--------|----------------|
| 1 | Steering long sessions | Plan mode, directed compaction, rewind, goal/loop autonomy, parallel worktrees |
| 2 | Writing a CLD.md that CLD actually follows | The four file locations, imports, specific checkable rules, hard rules belong in hooks |
| 3 | Verification skills | Packaging repeatable procedures; the verification skill as the first one to build |
| 4 | Permission modes | Manual, accept edits, plan, auto, don't ask, bypass — matching autonomy to the job |
| 5 | Hooks | Events, matchers, exit codes, JSON decisions, guardrails that actually block |
| 6 | Routines and headless | Scheduled saved prompts and non-interactive runs for pipelines |
| 7 | GitHub Actions and code review | Wiring CLD into pull requests and managed review |
| 8 | Trust it: verifying unsupervised runs | Checking work you didn't watch, in proportion to how little you saw |
| 9 | Plugins | Packaging skills, hooks, and configuration so the whole team inherits them |

The arc is deliberate: **steer, configure, automate, verify, share.** Each stage makes the next one safe.

## Steering long sessions

The single most valuable habit is **plan before code**. For anything beyond a small, well-understood change, use plan mode: CLD researches the codebase without editing source files and hands you a plan to review. Read it properly. Wrong assumptions, missed files, and over-engineered solutions are cheap to catch on paper and expensive to catch in a large diff — the difference between reviewing an architect's sketch and reviewing a finished building.

Planning also forces decomposition. Break a long job into checkable stages — map how the system works today, make the structural change, migrate the callers, update the tests — each with an observable result. Handing over a huge vague goal ("modernize this module") and discovering hours later that CLD interpreted it differently is a briefing failure, not a model failure. Brief with the goal, the constraints, what must not change, and what proves success; then let CLD explore. Asking for its map of the codebase before any change is a cheap misunderstanding detector: if the explanation is wrong, you caught it at the lowest possible cost.

Once a session is running, three steering mechanisms matter:

- **Directed compaction.** Compaction summarizes the conversation to free context, and a careless summary can drop the one constraint that mattered. Don't run `/compact` bare — append instructions about what must survive, e.g. `/compact Focus on the --version flag implementation`. A summary you steer is a handoff document; a summary you accept blindly is a game of telephone with your own project.
- **Rewind.** Every prompt creates a checkpoint. When a session takes a wrong turn, rewind to a checkpoint instead of arguing with a conversation built on a bad assumption. You can restore code and conversation together, either one alone, or summarize from/up to a checkpoint to reclaim space. Cheap undo changes your psychology: you let CLD try the bolder approach because being wrong costs a rewind, not a cleanup. (Commit or copy your own later edits before restoring code, since a restore can discard them.)
- **Goal and loop.** `/goal` sets a completion condition — described in terms checkable from the transcript, like test results — and CLD keeps working across turns until an evaluator confirms it is met, instead of stopping the first time it thinks it is finished. Loop re-runs a prompt on an interval, fixed or self-paced, which suits polling something external like a CI run or a deploy and acting when the state changes.

Match supervision to risk and reversibility. A documentation sweep can run loose; a database migration cannot. Ask two questions before any long run: if this goes wrong, how bad is it, and how easily can I undo it? Let the answers set the leash length.

## Writing a CLD.md that CLD actually follows

First, ask whether a rule belongs in `CLD.md` at all. Some rules are guidance; some are hard lines. "Never push to main" in a markdown file is a polite request that holds most of the time — and most of the time is not good enough for something dangerous. Hard rules belong in hooks (below), where code can actually block the action. Let `CLD.md` handle softer conventions.

There are four locations, and they stack — CLD loads all of them together at launch:

| Location | Purpose |
|----------|---------|
| Managed policy | Org-level file controlled by the platform team |
| User (`~/.CLD/CLD.md`) | Your personal preferences across every project |
| Project (`CLD.md` in the repo) | Shared team conventions, checked into version control |
| Local (`CLD.local.md`, git-ignored) | Your personal notes for this one repository |

When the project file grows, split it with imports (`@.CLD/conventions/testing.md` and friends). Imports organize; they do **not** reduce context, because imported files still load up front at launch. The counterintuitive headline is that lean beats exhaustive: a giant rulebook gets skimmed and its critical rules drown among trivia, while a short file with real conventions, build/test commands, and known gotchas actually shapes behavior. Write it like a briefing for a strong new teammate. If everything is important, nothing is — attention is a budget and your instructions spend it.

Phrasing decides whether rules stick:

- **Be specific and checkable.** Not "follow best practices for API routes" but "put new API routes in `src/api/handlers`, one per file." If you can't check whether a rule was followed, neither can CLD.
- **Name the replacement, don't just ban.** "Use named exports, not default exports" closes the door that "don't use default exports" leaves open.
- **Word it plainly.** Shouting with "IMPORTANT" and "YOU MUST" rarely rescues a missed rule and mostly causes over-application. If a rule can't bend, make it a hook; if it's getting lost, shorten the file.

## Verification skills

A skill is a packaged, repeatable procedure: a folder with a `SKILL.md` whose name and description trigger it when a matching task appears, plus the procedure itself. Only descriptions load into context until a skill is needed, so packaging procedures is cheap. The rule of thumb: if you have typed the same multi-step instruction twice, that is a skill.

Build the **verification skill** first. Normally, checking CLD's work depends on you remembering to ask. A verification skill removes that dependency: after a refactor, the skill fires on its own, runs the test suite, reads the diff, checks that no test was quietly weakened to make things pass, and reports pass or fail with evidence attached. That last check matters — green tests prove little if a test was loosened until it passes no matter what. "Done" is not the code looking right; done is the gates being run and observed, with results stated explicitly.

Keep the three instruction surfaces straight:

| Surface | Owns |
|---------|------|
| `CLD.md` | Conventions that apply all the time |
| Skills | Procedures and reference material for a particular kind of task |
| Hooks | Rules CLD must not be able to skip |

## Permission modes

Permission modes draw the line between what runs freely and what needs your sign-off:

| Mode | Behavior | Reach for it when |
|------|----------|-------------------|
| Manual | Reads in working directories run freely; other actions prompt | Sensitive work, close supervision |
| Accept edits | Reads, edits, and common file commands run without asking | Iterating on code you review after the fact |
| Plan | Research and propose, no changes | Scoping before committing to an approach |
| Auto | Everything runs, with a separate classifier reviewing most actions first | Hands-off work in a repo you trust |
| Don't ask | Pre-approved tools run; anything that would prompt is auto-denied | CI, scheduled scripts, overnight batches |
| Bypass permissions | Prompts skipped | Only inside an isolated container or VM |

Auto mode deserves a clear mental model: the classifier guards **intent**, not correctness. It is designed to block escalation beyond what you asked for — production deploys and migrations, force pushes, piping downloaded code into a shell, sending sensitive data out, irreversibly destroying pre-existing files — while waving through everyday work like local edits, installing from the lock file, and pushes to ordinary branches. But if you ask for an auth refactor and CLD writes broken auth, the classifier waves it through, because broken isn't dangerous. Pair auto mode with a stop hook that runs your tests: one guards what CLD is *trying* to do, the other confirms the code actually works. Guardrails here evolve, so check the current docs for block/allow details.

## Hooks: the enforcement layer

A hook is deterministic code that fires at a defined moment. It has three parts: an **event** (when it runs), a **matcher** (which tools it applies to), and a **command** (the script that does the work). Configuration lives in settings files such as `.CLD/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|Monitor",
        "hooks": [
          { "type": "command", "command": "${CLD_PROJECT_DIR}/.CLD/hooks/check-command.sh" }
        ]
      }
    ]
  }
}
```

CLD Code sends the script the details as JSON on standard input; the script answers with an exit code or printed JSON. Run `/hooks` to confirm registration.

The event decides what a hook can change — only a hook that runs *before* an action can stop it:

| Goal | Event | Fires |
|------|-------|-------|
| Stop or change a tool call | `PreToolUse` | Before a tool call |
| Format or lint after an edit | `PostToolUse` | After a tool call succeeds |
| Keep CLD working until a check passes | `Stop` | When CLD wants to end its turn |
| Same, for a subagent | `SubagentStop` | When a subagent finishes |
| Set up environment or add context | `SessionStart` | When a session starts (including after compaction) |
| Act around compaction | `PreCompact` / `PostCompact` | Before/after compaction |

Exit codes are the simple answer channel: **0** is success (printed JSON is read), **2** blocks on events that can block, and anything else — including 1 — lets the action proceed. That last point is the classic trap: exit 1 *feels* like an error but does not block. On `PreToolUse`, exit 2 stops the call and CLD reads your stderr as the reason. On `Stop`, exit 2 keeps CLD working, so stderr should say what remains. For a Stop hook that runs tests, blocking with JSON (`{"decision": "block", "reason": "..."}` and exit 0) is more reliable than exit 2, and stdout must contain nothing else.

JSON answers allow finer control on `PreToolUse`: `permissionDecision` of `allow`, `deny`, or `ask`, plus `updatedInput` to rewrite the call — remembering that `updatedInput` replaces the whole input object, so include fields you aren't changing. Rewriting enables guardrails like redacting a live-looking secret from a command and asking you to approve the sanitized version, instead of denying outright.

The sentence to remember: **prompts persuade, hooks guarantee.** Anything that must always happen, or must never happen, belongs in a hook.

## Routines and headless runs

Automation moves CLD Code from interactive tool to background worker. **Routines** run saved prompts on a schedule on Anthropic's infrastructure — issue triage, daily reports, maintenance sweeps — without your machine being involved. **Headless mode** runs CLD Code non-interactively from your own scripts and pipelines, producing structured output other tools can consume, for jobs that must live inside your systems.

## GitHub Actions and code review

## Trust it: verifying unsupervised runs

Verification is the discipline that makes hands-off work safe, and the rule is proportionality: **the less you watched a run, the more rigorously you check it.**

- Read the actual diff, not just the summary of the diff. Summaries are written by the same system that did the work and naturally emphasize intent over outcome.
- Run the gates yourself, or better, gate the session on real results through hooks so success cannot be declared while tests fail.
- Question confident claims that arrive without evidence. If a refactor is "behavior preserving," ask what proves it: which tests, which comparisons, which checks actually ran.

## Plugins: share the setup

A setup you have tuned and trust — skills, hooks, commands, configuration — can be packaged as a **plugin** your whole team installs. Without packaging, every developer reinvents their own guardrails, quality varies wildly, and the team's hard lessons live in one person's dotfiles. With it, everyone gets the same workflows and the same safety net, and improving the setup improves everyone's sessions at once. That is the endpoint of the arc: steer, configure, automate, verify, and share.

## Common mistakes

- **Treating a long session like a long prompt**: skipping the plan and reviewing only the final diff.
- **Letting compaction happen to you** instead of directing what the summary keeps.
- **An enormous instruction file**, then wondering why the important rules are ignored; or hard rules in prose instead of hooks.
- **Scheduling autonomous runs** before the interactive version of the task is reliable.
- **Accepting summaries as verification**, or trusting auto mode to catch incorrect code — it guards intent, not correctness.
- **Hooks that silently don't run**: wrong paths, missing dependencies, exit 1 instead of 2, or sessions started in a subfolder.
- **Parallel sessions in one tree** instead of separate worktrees.

## Key takeaways

- Plan before code; break long jobs into checkable stages; brief goal, constraints, and definition of done.
- Direct compaction, rewind freely, and match supervision to risk and reversibility; parallel work goes in worktrees.
- Keep `CLD.md` lean, specific, and checkable; imports organize but don't shrink context.
- Package repeat procedures as skills — verification first — and put guarantees in hooks.
- Choose permission modes deliberately: auto guards intent, a stop hook guards correctness, dontAsk serves unattended runs, bypass belongs in isolation.
- Automate repeat work only once the interactive version is trustworthy; verify in proportion to how little you watched.
- Package the whole setup as a plugin so your team inherits it.

**Next module:** [Module 6: Domain 1 — Agentic Architecture & Orchestration](../06-domain-agentic-architecture/README.md) — the architecture underneath the tool: how agents loop, delegate, and stay reliable.

## Lessons

Full-depth notes for each lesson in this module, in course order:

| # | Lesson | Notes |
|---|--------|-------|
| 1 | Steering long sessions | [lessons/01-steering-long-sessions](lessons/01-steering-long-sessions/README.md) |
| 2 | Writing a CLD.md that CLD actually follows | [lessons/02-a-CLD-md-that-follows](lessons/02-a-CLD-md-that-follows/README.md) |
| 3 | Verification skills | [lessons/03-verification-skills](lessons/03-verification-skills/README.md) |
| 4 | Permission modes | [lessons/04-permission-modes](lessons/04-permission-modes/README.md) |
| 5 | Hooks | [lessons/05-hooks](lessons/05-hooks/README.md) |
| 6 | Routines and headless | [lessons/06-routines-and-headless](lessons/06-routines-and-headless/README.md) |
| 7 | GitHub Actions and code review | [lessons/07-github-actions-and-code-review](lessons/07-github-actions-and-code-review/README.md) |
| 8 | Trust it: verifying unsupervised runs | [lessons/08-trust-it-verifying-unsupervised-runs](lessons/08-trust-it-verifying-unsupervised-runs/README.md) |
| 9 | Plugins | [lessons/09-plugins](lessons/09-plugins/README.md) |
