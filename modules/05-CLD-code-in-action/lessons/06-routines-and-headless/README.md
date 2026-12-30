# Lesson 6: Routines and headless

> **Source:** [Scheduled tasks and headless — CLD Code in action, CLD Academy](https://academy.CLD.com/courses/CLD-code-in-action/routines-and-headless). These are original study notes written to mirror the lesson at full depth; they are not Anthropic's lesson text. The lesson page is titled "Scheduled tasks and headless"; the course lists it as "Routines and headless."

[← Back to Module 5](../../README.md)

## Objectives

By the end of this lesson you can:

- Describe a cloud scheduled task as a bundle of prompt, repository, connectors, and trigger, and create one from the web or with `/schedule`.
- State the limits of cloud scheduled tasks before relying on them: research preview, hourly floor, fresh-clone branch behavior.
- Run CLD Code headlessly with `-p`, pipe data through it, and get schema-constrained JSON back.
- Chain multi-step automation by resuming sessions by ID.
- Use `--bare` for consistent CI runs, knowing what it skips and what it still reads.
- Place the Agent SDK on the spectrum and choose the right rung for a given job.

## Scheduled tasks: a saved prompt that runs in the cloud

Start with the simplest automation: a cloud scheduled task.

You don't write a script. You don't run a server. You bundle a prompt, the repository it should work on, and the connectors it needs, and that bundle runs in the cloud whenever something triggers it.

The infrastructure is Anthropic's. Nothing of yours has to stay awake overnight, and there's no workflow file for you to maintain. Describe the job once, and it runs.

Don't let the name fool you — a scheduled task doesn't actually need a schedule. It can fire on:

- A cron schedule, like every morning at 9am.
- An HTTP POST to its API endpoint, so your own code can start it.
- A GitHub event, like a new pull request landing.

If it's the same prompt on a recurring trigger, it's a good fit. A morning dependency audit. A PR triager that wakes up when a pull request opens. A daily scan of your Sentry tickets to work out what needs attention first.

Keep the mental model in front of you: **prompt + repo + connectors + trigger**. That's the whole bundle.

## Two ways to create one

You can create one from the web at `CLD.al/code/routines`. Give it a name, write the instructions for each session, pick a repository, and choose a trigger.

Or stay in your terminal. Run `/schedule` inside CLD Code and describe the job in plain language:

```text
/schedule daily dependency audit at 9am
```

Either entry point gets you to the same place. Pick whichever fits how you work.

One check applies both ways. A new task includes all of your connected connectors by default, and CLD can use them to write as well as read. So prune the list. Remove anything the task doesn't need.

An unattended job should hold the minimum access its prompt requires. A dependency audit doesn't need write access to your issue tracker, your chat, and your docs all at once.

## Three things to know before you rely on cloud scheduled tasks

Before you lean on these for anything important, keep three limits in mind.

- **Cloud scheduled tasks are a research preview.** Behavior and limits will keep moving. Don't build a critical process on exact current semantics without a fallback, and re-check the docs when something changes.
- **A recurring schedule runs at most hourly.** If the job needs a faster cadence, this isn't the tool.
- **Runs start from a fresh clone of your default branch and push to a `CLD/` branch, unless your prompt names another branch.** When a GitHub pull request event triggers the run, that pull request's repository starts from the PR's head commit instead — as long as it's the first repository in the task. To control which branches a run can push to, use GitHub branch protection rules or rulesets. Remember that GitHub applies them to the access you connected, so a rule your own access can bypass won't block the push.

That fresh clone cuts both ways. Runs are reproducible, and your local state can't pollute them. But they also can't see uncommitted work or local-only files.

If the job needs something, it has to be in the repo, or reachable through a connector.

## Headless mode: when you need your own environment

Cloud tasks suit work that can run on Anthropic's infrastructure.

Sometimes it can't. The job needs your environment, or you need logic wrapped around the run. That's when you drop to headless mode — the docs now call it non-interactive mode.

The core is the `-p` flag, short for `--print`. CLD Code runs as a one-shot command with no interactive UI. It reads standard in and writes standard out, so it pipes like any other shell tool:

```bash
git diff | CLD -p "summarize the changes in this diff"
```

Know what you're getting by default. On its own, `-p` loads the same context an interactive session would: hooks, skills, plugins, MCP servers, and CLD.md.

That's convenient for ad-hoc scripting in your own repo. In CI, it's a reproducibility hazard. `--bare`, below, is the opt-out.

## Getting structured output back

Pipelines usually want data, not prose.

So pair a JSON schema with the JSON output format. CLD constrains its output to match your schema, and the object that fits lands in the `structured_output` field of the JSON response.

Pull it out with `jq`, and hand it to whatever comes next:

```bash
CLD -p "Extract the exported function names from src/core/style.js" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}' \
  | jq '.structured_output.functions'
```

Now you have a clean array for a database, another script, or a report generator.

This is what turns headless CLD from a text generator you parse hopefully into a component you can build on. Define the contract, validate against it, and treat violations as errors — not surprises.

## Multi-step automation with sessions

Work that spans multiple steps doesn't need cramming into one command.

Save the JSON output of a run. Then resume that session by its ID in a later invocation:

```bash
CLD -p "Plan how to add input validation to the signup form" \
  --output-format json > /tmp/plan.json

CLD -p "Carry out the plan" \
  --resume "$(jq -r .session_id /tmp/plan.json)" \
  --permission-mode acceptEdits
```

One script kicks off the work. Another resumes it later, with full context.

The natural shape is plan-then-execute, or investigate-then-fix — with a human, or a gate, able to inspect the intermediate state between steps.

Note the permission mode on the second call. Unattended steps need their approval posture chosen explicitly (Lesson 4), not inherited by accident.

## Consistent runs for CI

When you want CI runs to depend less on each machine's setup, there's a mode built for that: `--bare`.

It skips auto-discovery of hooks, skills, plugins, MCP servers, and CLD.md. You get CLD with the Bash, file-read, and file-edit tools, plus whatever you pass explicitly with flags like `--settings` or `--mcp-config`.

Startup is faster. Behavior is more uniform across machines.

Know the fine print, though:

- Hooks passed via `--settings` still don't run in bare mode. If your CI safety story depends on hooks, bare mode removes them. Design accordingly.
- CLD Code still reads settings files such as `~/.CLD/settings.json` for things like permission rules. "Bare" is not "no configuration at all."
- Bare mode doesn't use your subscription login. Set `ANTHROPIC_API_KEY` in the environment first.

## The Agent SDK: CLD Code inside your own app

At the far end sits the Agent SDK, a library for embedding CLD Code in your own TypeScript or Python application.

Both languages expose a `query` function and the same primitives as the CLI. You pass a prompt plus options:

- `allowedTools`, for the tools CLD may use without asking,
- a system prompt,
- and a permission mode.

Then you iterate over the messages streamed back and handle them however your app needs.

You get the CLI's engine, callable from inside your product — with your code owning the loop, the UI, and the error handling.

## Which one should you reach for?

Use this to decide:

- **Cloud scheduled tasks** — the default for repeat work. Anthropic hosts; there's nothing for you to run.
- **Headless mode with `-p`** — the job needs your pipeline, your environment, or data piped through a script.
- **`--bare`** — CI runs that must not depend on machine setup.
- **The Agent SDK** — the work belongs inside your own product.

Start at the top. Drop down only when the job needs the extra control.

Each step down trades convenience for ownership: of the schedule, of the environment, of the process itself.

## Key takeaways

- A scheduled task bundles prompt + repo + connectors + trigger and runs in the cloud; triggers include cron, HTTP POST, and GitHub events. Create one at `CLD.al/code/routines` or with `/schedule`, and prune the default all-connectors access.
- Limits: research preview, at most hourly, fresh clone of the default branch pushing to a `CLD/` branch (PR-triggered runs start from the PR head). Branch protection only binds if your connected access cannot bypass it.
- Headless `-p` pipes stdin to stdout and loads full session context by default; `--output-format json` with `--json-schema` returns a schema-conforming object in `structured_output`.
- Resume sessions by ID to chain steps with full context, choosing permission modes explicitly for unattended steps.
- `--bare` skips discovery of hooks/skills/plugins/MCP/CLD.md for consistent CI, but still reads settings files, ignores hooks passed via `--settings`, and needs `ANTHROPIC_API_KEY`.
- The Agent SDK embeds the same engine in your TypeScript or Python app via `query`. Start with scheduled tasks; descend the spectrum only for control you actually need.

---

**Previous:** [Lesson 5: Hooks](../05-hooks/README.md) · **Next:** [Lesson 7: GitHub Actions and code review](../07-github-actions-and-code-review/README.md) · [Back to Module 5](../../README.md)
