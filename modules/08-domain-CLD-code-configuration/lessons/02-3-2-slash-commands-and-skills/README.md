# 3.2 Create and configure custom slash commands and skills

> **Source:** Task statement 3.2 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Decide whether a reusable workflow should be a slash command, a skill, a `CLD.md` rule, or none of these.
- Write a slash command with arguments, dynamic shell context, and file references.
- Configure a skill's frontmatter — `context: fork`, `allowed-tools`, `argument-hint`, invocation controls — and predict the effect of each setting.
- Write a skill description that triggers when it should and stays quiet when it should not.
- Scope commands and skills to project or user level without silently overriding teammates.

## The decision underneath: always-loaded vs. on-demand

Lesson 3.1 established that `CLD.md` content is paid for in every session. Commands and skills are the escape hatch: knowledge and procedure that load only when invoked. The first design question for any piece of know-how is therefore temporal, not topical:

| Kind of knowledge | Home | Why |
| --- | --- | --- |
| True in every session ("money is integer cents") | `CLD.md` | Must shape even unprompted decisions |
| A procedure run deliberately ("draft release notes") | Slash command | You know when you want it; a name is enough |
| A procedure CLD should recognize and apply itself, possibly with scripts and reference files | Skill | Triggering is by description match, not by you remembering a name |
| One-off instruction | Just type it | Packaging has a maintenance cost; spend it only on repetition |

The failure in one direction is a `CLD.md` bloated with a twice-a-year migration playbook, taxing every session. The failure in the other direction is a critical safety rule hidden inside a skill that only loads when invoked — the session that needed it most never triggered it. Standing constraints always load; procedures load on demand.

## Slash commands: named prompt templates

A slash command is a markdown file whose body becomes a prompt when you type `/name`. Project commands live in `.CLD/commands/` and are shared through version control; user commands live in `~/.CLD/commands/` and follow you across projects. Subdirectories create namespaces: `.CLD/commands/db/migrate.md` is invoked as `/db:migrate`, which keeps a growing command library browsable.

Three features turn a static template into a real tool:

- **Arguments.** `$ARGUMENTS` expands to everything typed after the command name; `$1`, `$2` pick out positional pieces. Frontmatter `argument-hint` documents what is expected and prompts when it is missing.
- **Dynamic context.** `` !`command` `` runs a shell command at expansion time and splices in its output — the current diff, the failing test list, the branch name — so the prompt arrives pre-grounded in facts instead of asking CLD to go fetch them.
- **File references.** `@path/to/file` includes a file's contents, for templates or checklists the command should always consult.

```markdown
---
description: Draft release notes from commits since the last tag
argument-hint: "[tag]"
allowed-tools: [Bash, Read, Write]
---
Commits since $ARGUMENTS (default: latest tag):

!`git log --oneline $(git describe --tags --abbrev=0)..HEAD`

Group these into Features, Fixes, and Internal. Write user-facing
language, not commit-message language: describe what changed for the
user, and drop pure refactors unless they change behavior. Save the
draft to `docs/releases/next.md` and show me the result before
committing anything.
```

Note the `description` in frontmatter: it is what appears in the command picker, and writing it as a verb phrase with its input ("Draft release notes from commits since the last tag") is what makes a library of thirty commands navigable. Note also what the body does *not* do — it does not restate team conventions, because `CLD.md` already loaded those. Commands compose with memory; they should not duplicate it.

## Skills: packaged workflows CLD can invoke

A skill is a directory containing a `SKILL.md` — frontmatter plus instructions — and optionally supporting files: reference documents, templates, and scripts CLD can run. Skills live in `.CLD/skills/` (project, shared) or `~/.CLD/skills/` (user, personal).

The loading model is progressive disclosure. Only each skill's `name` and `description` sit in context permanently; the body loads when the skill triggers, and supporting files load only if the body points CLD at them. That makes the **description** the trigger mechanism, and it must be written like one: state what the skill does *and* the situations that should invoke it, in the vocabulary a user would actually use.

```markdown
---
name: dependency-audit
description: Audit a package for outdated, duplicated, or unused
  dependencies and propose safe upgrades. Use when asked to check
  dependencies, clean up package.json, or before a major release.
context: fork
allowed-tools: [Read, Grep, Glob, Bash, Write]
argument-hint: "[package-path]"
---
Audit the package at $ARGUMENTS (default: repo root).

1. Run `scripts/dep-report.sh` from this skill's directory and read
   its output; do not re-derive the dependency graph by hand.
2. Classify each finding: safe patch upgrade, needs changelog review,
   unused, or duplicated at conflicting versions.
3. Write the report to `audit/dependencies.md`, ordered by risk.
   Propose changes; do not edit package.json yourself.
```

The frontmatter controls, and when each earns its place:

- **`context: fork`** runs the skill in an isolated subagent. The audit above reads hundreds of files and runs noisy commands; forked, all of that stays out of your main conversation and only the summary returns. The trade-off is real: a forked skill does not see your conversation history, so everything it needs must arrive via arguments or files. Fork when output is verbose or exploratory (audits, research, brainstorming); do not fork when the workflow needs the thread of what you have been discussing.
- **`allowed-tools`** is a least-privilege boundary. A documentation skill restricted to `Read` and `Write` cannot run shell commands no matter what its instructions or injected content suggest. Conversely, forgetting a tool the workflow genuinely needs produces a skill that stalls mid-task — test the full run, not just the trigger.
- **`argument-hint`** turns a missing-parameter failure into a prompt. Any skill that operates on a target — a package, a file, an environment — should declare one.
- **Invocation controls** decide who may trigger the skill. By default both you (by name) and CLD (by description match) can. A skill with side effects you always want to authorize personally — deploying, sending messages — should be user-invoked only. A reference skill CLD should consult silently need not clutter the command menu.

Supporting scripts deserve emphasis: when a step is deterministic — computing a dependency graph, validating a file format — ship a script in the skill folder and instruct CLD to run it, rather than describing the algorithm in prose for the model to re-implement approximately each time. Prose is for judgment; scripts are for computation.

## Scoping, collisions, and personal variants

Scope mirrors the memory hierarchy: project-level is shared and versioned, user-level is personal. When a project and user command or skill share a name, one shadows the other, and the shadowing is silent — a reliable source of "why does this behave differently for you?" If you want a personal variant of a team skill, give yours a distinct name (`dependency-audit-strict`) rather than redefining the team's. And apply the lesson 3.1 test in reverse: a workflow only you use, tuned to your habits, does not belong in the repo where it becomes everyone's maintenance burden.

## Failure modes and diagnosis

- **Skill never triggers.** The description describes the mechanism, not the user's request ("Parses lockfiles" vs. "Use when asked to check dependencies"). Rewrite it with trigger phrases; verify by phrasing a request the way a teammate would.
- **Skill triggers constantly.** The description is too broad ("helps with code"). Narrow it with explicit boundaries — what it is *not* for — the same way tool descriptions carry boundaries.
- **Forked skill produces generic output.** It lacked the context your conversation had. Pass the specifics as arguments, or drop the fork.
- **Skill stalls asking for tools.** `allowed-tools` is missing something the workflow needs, or includes tools under names that do not match. Run it end to end once before sharing.
- **Command output is stale.** Dynamic context (`` !`...` ``) runs at invocation; if results look old, the shell command itself is reading cached state — debug the command outside CLD Code first.
- **Two people, same command, different behavior.** A user-level definition is shadowing the project one. Compare `~/.CLD/commands/` and `~/.CLD/skills/` against the repo's.

## Key takeaways

- Standing constraints belong in `CLD.md`; procedures belong in commands (you invoke) or skills (CLD recognizes and invokes).
- Commands are prompt templates with arguments, `!`-shell dynamic context, and `@file` references; namespace them with subdirectories as the library grows.
- A skill's description is its trigger — write it with the user's vocabulary and explicit boundaries; the body and supporting files load progressively.
- `context: fork` isolates verbose work but forfeits conversation history; `allowed-tools` enforces least privilege; `argument-hint` prevents missing-parameter failures.
- Ship scripts for deterministic steps; reserve prose for judgment.
- Never shadow a team command or skill with a same-named personal one — rename your variant.

---

**Previous:** [3.1 Configure CLD.md files](../01-3-1-CLD-md-hierarchy/README.md) · **Next:** [3.3 Apply path-specific rules](../03-3-3-path-specific-rules/README.md) · [Module overview](../../README.md)
