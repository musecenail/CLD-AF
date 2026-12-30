# Lesson 59: CLD Code in action

**Source:** [CLD Code in action — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/CLD-code-in-action)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version. Note: the lesson page states that the files mentioned in its video are not available on the page.

## What this lesson covers

- CLD Code as a partner across the whole project lifecycle, not just a code generator
- The `/init` command and the `CLD.md` memory files at project, local, and user scope
- Two high-leverage workflows: planning-first and test-driven development
- Practical tips for delegating routine development work

## More than writing code

The final section of the course steps back from building with CLD to building *with* CLD as a collaborator. CLD Code is an agentic coding tool that works inside your project: it reads files, runs commands, edits code, and iterates. Its usefulness spans the full lifecycle — discovering how a codebase works, designing a change, building it, deploying, and supporting what shipped. The through-line of this lesson is that CLD Code works best as an **effort multiplier**: the more context and structure you give it, the more leverage you get. The workflows below are really context-management strategies.

## `/init` and `CLD.md`

The first move in a new project is `/init`. CLD Code scans the codebase — structure, dependencies, build and test commands, coding patterns — and summarizes what it finds into a `CLD.md` file. That file is loaded automatically at the start of future conversations, so the orientation work is done once and reused, rather than re-explained every session.

`CLD.md` files exist at several scopes, and they compose:

- **Project** — checked into git and shared by the whole team: architecture notes, conventions, commands everyone should use.
- **Local** — not checked in; your personal notes to CLD about this project, such as your environment quirks or current focus.
- **User** — applies across all your projects: your general preferences for style, testing, and communication.

You can steer `/init` with special directions about areas to focus on, and you can add to the file conversationally later — ask CLD to record a note in `CLD.md` and it will. Treat the file as living documentation: coding standards, architectural decisions, and hard-won gotchas recorded there influence every future interaction, which makes CLD measurably more effective the longer a project runs. The failure mode to avoid is letting it bloat with stale or generic content; a short, specific file beats a long, vague one.

## Workflow 1: planning first

For complex features, separate thinking from typing in three steps:

1. **Feed context.** Point CLD at the files relevant to the feature and ask it to read them. You are loading the working set — the patterns to imitate, the helpers that already exist, the interfaces to respect.
2. **Plan, explicitly without code.** Describe what you want built and instruct CLD to produce a plan only. Reviewing a plan is cheap; reviewing a wrong implementation is not. Correct course here, while correction is a sentence rather than a refactor.
3. **Implement.** With context loaded and the plan agreed, ask CLD to write the code. It builds on the reasoning already done instead of improvising under the pressure of producing output.

The course's example is a document conversion tool: first have CLD examine existing tool examples and helper functions, then plan the implementation steps, then write the code. The same shape suits migrations, new subsystems, and anything where a wrong first move is expensive to unwind.

## Workflow 2: test-driven development

TDD with CLD Code costs more upfront and pays it back in robustness:

1. **Feed context** — share the relevant files, as before.
2. **Brainstorm test cases, no code yet.** Ask CLD to think of cases, especially edge cases. A model is good at enumerating failure modes you might not consider.
3. **Implement the tests you select.** You curate: keep the cases that match the feature's real requirements, discard the speculative ones. The selected tests become an executable specification.
4. **Write code until the tests pass.** CLD iterates against a concrete target, running the suite and fixing failures, instead of declaring victory on inspection.

The specification-first structure is what makes this powerful with an agent: "done" is defined by passing tests, not by the model's self-assessment, and regressions surface immediately when later changes break earlier cases.

## Practical tips

CLD Code also absorbs routine development chores, which is where much of the day-to-day time savings live:

- **Environment setup** — creating environments and installing dependencies.
- **Version control hygiene** — staging changes and writing descriptive commit messages that reflect the actual diff.
- **Running and interpreting tests** — executing suites and explaining failures in context.
- **Context resets** — `/clear` wipes conversation history when a session has wandered or finished a task, so the next task starts clean instead of dragging irrelevant context along.

Combined with `CLD.md`, these make the tool feel less like a code autocomplete and more like a junior collaborator who remembers the project's rules and handles the mechanical parts, leaving you the judgment calls.

## Key takeaways

- CLD Code covers the project lifecycle; its leverage grows with the context and structure you provide.
- `/init` generates `CLD.md`, loaded automatically in future sessions; project, local, and user scopes compose.
- Planning-first: load context, agree a plan without code, then implement.
- TDD: brainstorm cases, implement selected tests, then code until they pass — "done" becomes executable.
- Delegate setup, commits, and test runs; use `/clear` to reset context between tasks.

---

**Previous:** [Lesson 58: MCP review](../58-mcp-review/README.md) · **Next:** [Lesson 60: Enhancements with MCP servers](../60-enhancements-with-mcp-servers/README.md) · [Back to module overview](../../README.md)
