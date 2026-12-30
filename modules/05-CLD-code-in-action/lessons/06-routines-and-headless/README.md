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

A cloud scheduled task (a routine) is the most direct way to automate repeat work. There is no script and no server of yours. It bundles three things — a prompt, the repository it works on, and any connectors it needs — and runs that bundle on Anthropic's infrastructure whenever it is triggered. No machine of yours stays on overnight, and there is no workflow file to maintain. You describe the job once and it runs.

Despite the name, a scheduled task does not need a schedule. Triggers include:

- A cron schedule, such as every morning at 9am.
- An HTTP POST to its API endpoint, so your own code can kick it off.
- A GitHub event, such as a new pull request landing.

Anything that is the same prompt on a recurring trigger is a good fit: a morning dependency audit, a PR triager that fires when a pull request opens, a daily scan of your error tracker to rank what is most urgent. The mental model is four parts tied together: **prompt + repo + connectors + trigger**.

## Two ways to create one

- **From the web** at `CLD.al/code/routines`: give it a name, write the instructions for each session, pick a repository, choose a trigger.
- **From inside CLD Code** with the `/schedule` command, describing the job in plain language:

```text
/schedule daily dependency audit at 9am
```

Same result either way; pick whichever fits your flow. One check applies to both: a new task includes all of your connected connectors by default, and CLD can use them to write as well as read. Remove the connectors the task does not need. An unattended job should hold the minimum access its prompt requires — a dependency audit does not need write access to your issue tracker, chat, and docs all at once.

## Three limits to know before you rely on them

- **Research preview.** Behavior and limits will keep moving. Do not build a critical process on exact current semantics without a fallback, and re-check the docs when something changes.
- **Hourly floor.** A recurring schedule runs at most once an hour. If the job needs a faster cadence, a cloud scheduled task is not the tool.
- **Branch behavior.** Runs start from a fresh clone of your default branch and push to a `CLD/` branch, unless your prompt names another branch. When a GitHub pull request event triggers the run, the pull request's repository instead starts from the PR's head commit, as long as it is the first repository in the task. To control which branches a run can push to, use GitHub branch protection rules or rulesets — remembering that GitHub applies them to the access you connected, so a rule your own access can bypass will not block the push.

The fresh-clone property cuts both ways: runs are reproducible and cannot be polluted by your local state, but they also cannot see uncommitted work or local-only files. If the job needs something, it must be in the repo or reachable through a connector.

## Headless mode: when you need your own environment

Cloud tasks suit work that can run on Anthropic's infrastructure. When the job needs your environment, or logic wrapped around the run, drop to headless mode — the docs now call it non-interactive mode.

The core is the `-p` flag (short for `--print`): CLD Code runs as a one-shot command with no interactive UI, reading stdin and writing stdout, so it pipes like any other shell tool:

```bash
git diff | CLD -p "summarize the changes in this diff"
```

By default, `-p` loads the same context an interactive session would — hooks, skills, plugins, MCP servers, and CLD.md. That is convenient for ad-hoc scripting in your own repo, and a reproducibility hazard in CI; `--bare`, below, is the opt-out.

## Getting structured output back

Pipelines usually want data, not prose. Pair a JSON schema with the JSON output format and CLD constrains its output to match the schema. The schema-conforming object lands in the `structured_output` field of the JSON response, ready to extract with `jq`:

```bash
CLD -p "Extract the exported function names from src/core/style.js" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}' \
  | jq '.structured_output.functions'
```

That yields a clean array to hand to a database, another script, or a report generator. Schema-constrained output is what turns headless CLD from a text generator you parse hopefully into a component you can build on: define the contract, validate against it, and treat violations as errors rather than surprises.

## Multi-step automation with sessions

Work spanning multiple steps does not need cramming into one command. Save the JSON output of a run, then resume its session by ID in a later invocation:

```bash
CLD -p "Plan how to add input validation to the signup form" \
  --output-format json > /tmp/plan.json

CLD -p "Carry out the plan" \
  --resume "$(jq -r .session_id /tmp/plan.json)" \
  --permission-mode acceptEdits
```

One script kicks off the work; another resumes it later with full context. The natural shape is plan-then-execute, or investigate-then-fix, with a human or a gate able to inspect the intermediate state between steps. Note the permission mode on the second call: unattended steps need their approval posture chosen explicitly (Lesson 4), not inherited by accident.

## Consistent runs for CI: `--bare`

When CI runs should depend as little as possible on each machine's setup, `--bare` skips auto-discovery of hooks, skills, plugins, MCP servers, and CLD.md. You get CLD with the Bash, file-read, and file-edit tools, plus whatever you pass explicitly with flags like `--settings` or `--mcp-config`. Startup is faster and behavior is more uniform across machines.

Know the fine print:

- Hooks passed via `--settings` still do not run in bare mode. If your CI safety story depends on hooks, bare mode removes them — design accordingly.
- CLD Code still reads settings files such as `~/.CLD/settings.json` for things like permission rules, so "bare" is not "no configuration at all."
- Bare mode does not use your subscription login; set `ANTHROPIC_API_KEY` in the environment first.

## The Agent SDK: CLD Code inside your own app

The far end of the spectrum is the Agent SDK: a library that embeds CLD Code inside your own TypeScript or Python application. Both languages expose a `query` function and the same primitives as the CLI. You pass a prompt plus options — `allowedTools` for tools CLD may use without asking, a system prompt, a permission mode — then iterate over the messages streamed back and handle them however your app needs. It is the same engine as the CLI, callable from inside your product, with your code owning the loop, the UI, and the error handling.

## Which one should you reach for?

- **Cloud scheduled tasks** — the default for repeat work; Anthropic hosts, nothing for you to run.
- **Headless `-p`** — the job needs your pipeline, your environment, or data piped through a script.
- **`--bare`** — CI runs that must not depend on machine setup.
- **Agent SDK** — the work belongs inside your own product.

Start at the top and drop down only when the job needs the extra control. Each step down trades convenience for ownership: of the schedule, of the environment, of the process itself.

## Key takeaways

- A scheduled task bundles prompt + repo + connectors + trigger and runs in the cloud; triggers include cron, HTTP POST, and GitHub events. Create one at `CLD.al/code/routines` or with `/schedule`, and prune the default all-connectors access.
- Limits: research preview, at most hourly, fresh clone of the default branch pushing to a `CLD/` branch (PR-triggered runs start from the PR head). Branch protection only binds if your connected access cannot bypass it.
- Headless `-p` pipes stdin to stdout and loads full session context by default; `--output-format json` with `--json-schema` returns a schema-conforming object in `structured_output`.
- Resume sessions by ID to chain steps with full context, choosing permission modes explicitly for unattended steps.
- `--bare` skips discovery of hooks/skills/plugins/MCP/CLD.md for consistent CI, but still reads settings files, ignores hooks passed via `--settings`, and needs `ANTHROPIC_API_KEY`.
- The Agent SDK embeds the same engine in your TypeScript or Python app via `query`. Start with scheduled tasks; descend the spectrum only for control you actually need.

---

**Previous:** [Lesson 5: Hooks](../05-hooks/README.md) · **Next:** [Lesson 7: GitHub Actions and code review](../07-github-actions-and-code-review/README.md) · [Back to Module 5](../../README.md)
