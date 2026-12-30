# Module 8: Domain 3 — CLD Code Configuration & Workflows

CLD Code is capable out of the box, but there is a large difference between using it as clever autocomplete and configuring it as a member of your team. A configured CLD Code knows your conventions before you type a word, has reusable workflows the whole team shares, loads the right rules for the file you are editing, and can work unattended in your pipelines. None of that happens by accident — someone decided where each piece of knowledge lives. This module is about those placement decisions: the instruction hierarchy, commands and skills, path-specific rules, plan mode versus direct execution, iterative refinement, and CI/CD integration. The recurring theme, carried over from tool design, is putting knowledge at the right scope with clear boundaries.

> **Source:** [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material, not a copy of Anthropic's course content.

## Table of contents

- [Domain map](#domain-map)
- [3.1 CLD.md hierarchy and modular organization](#31-configure-CLDmd-files-hierarchy-scoping-and-modular-organization)
- [3.2 Custom slash commands and skills](#32-create-and-configure-custom-slash-commands-and-skills)
- [3.3 Path-specific rules](#33-apply-path-specific-rules-for-conditional-convention-loading)
- [3.4 Plan mode vs. direct execution](#34-determine-when-to-use-plan-mode-vs-direct-execution)
- [3.5 Iterative refinement](#35-apply-iterative-refinement-techniques-for-progressive-improvement)
- [3.6 CLD Code in CI/CD](#36-integrate-CLD-code-into-cicd-pipelines)
- [Common mistakes](#common-mistakes)
- [Recap](#recap)

## Domain map

| Task statement | In one line |
| --- | --- |
| 3.1 CLD.md hierarchy | Personal instructions at home, team standards in the project, specifics in directories — kept modular. |
| 3.2 Commands & skills | Saved prompt templates and packaged workflows, scoped project vs. user, with frontmatter controls. |
| 3.3 Path-specific rules | Conventions that follow file patterns, loaded only when editing matching files. |
| 3.4 Plan vs. direct | Plan architecture and scale; execute the small and clear directly; delegate exploration. |
| 3.5 Iterative refinement | Examples, tests, interviews, and well-batched feedback beat one-shot perfection. |
| 3.6 CI/CD | Non-interactive runs, structured output, project context, independent review with memory. |

## 3.1 Configure CLD.md files: hierarchy, scoping, and modular organization

### The onboarding document

A `CLD.md` file is markdown instructions CLD Code loads automatically at the start of a session — the onboarding document you wish every new teammate actually read. But there is not one such file; there is a hierarchy of three levels:

| Level | Location | Scope | What belongs there |
| --- | --- | --- | --- |
| User | `~/.CLD/CLD.md` | Only you, every project | Personal preferences: explanation style, favored tools, testing taste |
| Project | `.CLD/CLD.md` or root `CLD.md` | Everyone, via version control | Team standards: build/test commands, architectural conventions |
| Directory | `CLD.md` in a subdirectory | That part of the tree | Local conventions, e.g. rules for the payments folder only |

When instructions conflict, the more specific level refines the more general one, the way a local ordinance refines national law.

```markdown
# Project standards

## Build & test
- Install: `pnpm install`
- Test: `pnpm test` (never run tests against the production database)

## Conventions
- All API handlers validate input with a schema before touching the database.
- Errors crossing a service boundary use the shared `AppError` type.
```

### The classic mistake: team knowledge in a personal file

Someone writes excellent team instructions, puts them in their user-level file, then wonders why a new teammate's sessions behave completely differently. The answer is simple: **user-level files are never shared.** They are not in the repository; your teammate cannot see them. The fix is a habit: for every instruction you write, ask "is this mine, or is this ours?" Personal taste goes home. Team knowledge goes in the project, where version control distributes it to everyone — including future hires and automated CI runs.

When behavior is inconsistent between sessions or people, use the `/memory` command to see which memory files are actually loaded. It turns a mysterious inconsistency into a visible list you can reason about.

### Keeping it modular

As a project grows, one instruction file becomes a junk drawer, loaded in full every session whether relevant or not. Two tools keep it modular:

- **`@import` syntax** — each package's `CLD.md` imports only the standards relevant to it, based on what its maintainers know matters there.
- **`.CLD/rules/` directory** — topic-specific files (`testing.md`, `api-conventions.md`, `deployment.md`) instead of one monolith.

The principle is the same as tool descriptions: context is a budget, and irrelevant instructions are noise competing for attention.

## 3.2 Create and configure custom slash commands and skills

### Slash commands: saved prompt templates

A slash command is a prompt template you define once and invoke by name; it expands into a full set of instructions. Scope mirrors the instruction hierarchy:

- **Project commands** in `.CLD/commands/` — shared via version control.
- **User commands** in `~/.CLD/commands/` — personal.

If your team runs the same review checklist every week, that checklist belongs in a project command, versioned and improved together — not in one person's shell history.

### Skills: packaged workflows with controls

A skill is a folder containing a `SKILL.md` file whose frontmatter configures how it runs. Three settings deserve attention:

```markdown
---
name: codebase-audit
description: Audit a package for dead code and dependency drift
context: fork
allowed-tools: [Read, Grep, Glob, Write]
argument-hint: "[package-path]"
---
Audit the package at $ARGUMENTS ...
```

- **`context: fork`** runs the skill in an isolated subagent context. Essential when output is verbose (a full codebase analysis) or exploratory (brainstorming alternatives): the noisy work happens elsewhere and only a summary returns, instead of flooding your main conversation.
- **`allowed-tools`** restricts what the skill may use — a documentation skill limited to file writes can never run destructive commands.
- **`argument-hint`** prompts the user for required parameters when invoked without them, turning a confusing failure into a helpful question.

### CLD.md or skill?

Ask one question: **should this load always, or only on demand?** Universal standards, true in every session, belong in `CLD.md`. Task-specific workflows you invoke occasionally belong in skills. A migration playbook you run twice a year should not occupy context in every session; a rule that tests must never hit the production database should. And if you want a personal variant of a team skill, create it under a different name in `~/.CLD/skills/` rather than silently changing everyone's workflow.

## 3.3 Apply path-specific rules for conditional convention loading

Some conventions follow a file *type*, not a folder. Test files are scattered through the whole codebase, one beside each module, yet they share conventions: naming patterns, fixture usage, what counts as a valuable test. No single directory `CLD.md` can capture that, because there is no single directory.

Path-specific rules solve this. A file in `.CLD/rules/` declares glob patterns in its frontmatter, and the rule loads only when CLD edits a matching file:

```markdown
---
paths:
  - "**/*.test.tsx"
  - "**/*.test.ts"
---

# Testing conventions
- Name tests by behavior, not implementation: "rejects expired tokens", not "test validateToken 3".
- Use the shared fixtures in `test/fixtures/`; do not hand-roll database state.
- A test that only asserts a mock was called is not a valuable test.
```

```markdown
---
paths:
  - "terraform/**/*"
---

# Infrastructure conventions
- Every resource gets `owner` and `environment` tags.
- No inline secrets; reference the secret manager.
```

The benefits compound: less irrelevant context, fewer wasted tokens, and instructions arriving exactly when they are applicable — which is when the model is most likely to follow them. Choose path-specific rules over subdirectory `CLD.md` files whenever the convention must apply to files spread across the codebase. A useful tell: whenever you catch yourself writing a convention that begins "when editing such-and-such files…", that is a path-specific rule asking to be born.

## 3.4 Determine when to use plan mode vs. direct execution

| | Plan mode | Direct execution |
| --- | --- | --- |
| **Fits** | Large-scale changes, architectural decisions, migrations touching dozens of files, several valid approaches | Small, well-scoped changes: one validation check, a bug fix with a clear stack trace, a contained rename |
| **What happens** | CLD explores, reasons about approaches, presents a plan for approval before changing anything | CLD makes the change |
| **Failure mode if misused** | Planning trivial work wastes time and momentum | Charging into a 45-file migration with no agreed approach, then untangling half-finished edits |

Plan mode is the difference between an architect sketching and a builder swinging: safe exploration and design *before* committing, preventing costly rework. A useful rule of thumb: **if you could not describe the change completely in two sentences, plan it.**

Supporting both modes is the **Explore subagent**, which isolates verbose discovery — all that searching and reading — and returns summaries, so the main conversation stays focused on decisions instead of drowning in raw findings. In practice the modes combine: plan the migration thoroughly, approve the approach, then execute the plan directly, step by step, with the plan as your shared map.

## 3.5 Apply iterative refinement techniques for progressive improvement

Perfection in one shot is the wrong goal; convergence across rounds is the craft. Four techniques do most of the work.

**Concrete examples beat prose.** When descriptions are interpreted inconsistently, two or three input/output examples communicate the transformation you want more precisely than paragraphs of explanation. Show, don't just tell — the model generalizes from examples the way a good engineer generalizes from a worked case. When an edge case keeps coming out wrong, provide that specific case with its expected output rather than re-describing the general rule more loudly.

**Test-driven iteration.** Write the test suite first — expected behavior, edge cases, performance requirements — then share failures as they occur and let them guide each round. The tests become an objective referee, so refinement converges instead of wandering.

**The interview pattern.** In an unfamiliar domain, reverse the direction: ask CLD to interview *you* before implementing anything. It surfaces considerations you had not anticipated — cache invalidation strategies, failure modes, migration risks — while they are still cheap to address.

**Batch feedback by interaction.** When several problems interact, report them together in one detailed message, because fixing one in isolation may break another. When problems are independent, fix them sequentially, so each change is clean and attributable.

## 3.6 Integrate CLD Code into CI/CD pipelines

The same tool you use interactively can run unattended: reviewing pull requests, generating tests, posting feedback. The mechanics:

- **`-p` / `--print`** runs non-interactively, so automated jobs never hang waiting for a human who is not there.
- **`--output-format json`** with **`--json-schema`** produces machine-parseable structured findings that automation can post as inline PR comments on the exact lines involved.
- **Project `CLD.md`** supplies the context those runs need: testing standards, what makes a test valuable rather than noise, which fixtures exist, what reviewers here actually care about. Without it, automated review produces generic commentary; with it, the review sounds like a teammate.

```bash
CLD -p "Review this diff for bugs and security issues. Skip style points." \
  --output-format json \
  --json-schema '{"type":"object","properties":{"findings":{"type":"array","items":{"type":"object","properties":{"file":{"type":"string"},"line":{"type":"integer"},"issue":{"type":"string"},"severity":{"type":"string"}},"required":["file","line","issue","severity"]}}},"required":["findings"]}'
```

Two design principles make automated review trustworthy rather than annoying:

**Independence.** The session that generated code should not review it. A generator retains its own reasoning and defends its choices; it cannot see its work with fresh eyes. An independent instance, starting from the code alone, catches subtler problems — the same reason human teams don't let authors approve their own pull requests.

**Memory across runs.** When a review reruns after new commits, include the prior findings and ask only for new or still-unaddressed issues. Without that, every push generates a fresh pile of duplicate comments, developers learn to ignore the bot, and the system loses its value. The same applies to test generation: provide existing test files so the model suggests genuinely new scenarios instead of duplicating coverage you already have, and document valuable-test criteria and available fixtures in `CLD.md` to cut low-value output.

Automation amplifies whatever you feed it — context, or the lack of it.

## Common mistakes

- **Team knowledge stranded in personal files** — standards in `~/.CLD/CLD.md` that teammates never receive.
- **One giant instruction file** — everything loaded every session, relevant or not, instead of imports and rules files.
- **Workflows in one person's head** — repeated checklists never promoted to shared commands or skills.
- **Verbose skills polluting the main context** — no `context: fork` on analysis or brainstorming skills.
- **File-type conventions forced into folder files** — test rules that can't reach test files scattered across the tree.
- **Big migrations without a plan** — direct execution where architecture and scale demanded planning first.
- **Vague prose where examples would settle it** — re-describing a transformation instead of showing input/output pairs.
- **Automated review duplicating itself** — no prior-findings memory, no independence from the generating session.

Every one is a placement decision, fixable by a human: the tool-design lesson, one level up.

## Recap

- Instructions live in a hierarchy — personal at home, shared in the project, specific in directories — kept modular with `@import` and `.CLD/rules/`. Diagnose inconsistency with `/memory`.
- Commands save prompt templates; skills package workflows with `context: fork`, `allowed-tools`, and `argument-hint`. Always-loaded standards go in `CLD.md`; on-demand workflows go in skills.
- Path-specific rules load conventions by glob pattern, exactly when editing matching files — the right tool for conventions that span directories.
- Plan mode for architecture and scale, direct execution for the small and clear, Explore subagent to protect context, and the two combined for large work.
- Refine with examples, test-driven loops, the interview pattern, and feedback batched by whether problems interact.
- In CI/CD: `-p` for non-interactive runs, structured JSON output for machine consumption, project context via `CLD.md`, independent review, and prior-findings memory to prevent duplicate noise.

## Lessons

Full per-task-statement treatment, one file each:

| Lesson | Title | Focus |
| --- | --- | --- |
| 1 | [3.1 Configure CLD.md files: hierarchy, scoping, and modular organization](lessons/01-3-1-CLD-md-hierarchy/README.md) | Placement test across user/project/directory levels, imports and rules, diagnosing with `/memory` |
| 2 | [3.2 Create and configure custom slash commands and skills](lessons/02-3-2-slash-commands-and-skills/README.md) | Always-loaded vs. on-demand, command templates, skill frontmatter and triggering |
| 3 | [3.3 Apply path-specific rules for conditional convention loading](lessons/03-3-3-path-specific-rules/README.md) | Glob-scoped conventions for file types scattered across the tree |
| 4 | [3.4 Determine when to use plan mode vs. direct execution](lessons/04-3-4-plan-mode-vs-direct-execution/README.md) | Commitment cost, the five decision dimensions, phased plan-execute-checkpoint rhythm |
| 5 | [3.5 Apply iterative refinement techniques for progressive improvement](lessons/05-3-5-iterative-refinement/README.md) | Examples, test-driven loops, the interview pattern, feedback batching |
| 6 | [3.6 Integrate CLD Code into CI/CD pipelines](lessons/06-3-6-CLD-code-in-cicd/README.md) | Headless runs, structured findings, independent review with prior-findings memory |

---

**Next module:** [Module 9: Domain 4 — Prompt Engineering & Structured Output](../09-domain-prompt-engineering-structured-output/README.md)
