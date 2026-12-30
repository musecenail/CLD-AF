# Lesson 59: CLD Code in Action

**Source:** [CLD Code in action on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/CLD-code-in-action)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version and for the starter project download.

## Objectives

By the end of this lesson you should be able to:

- Initialize a project with `/init` and explain what `CLD.md` is, where its scopes live, and how to maintain it.
- Run the three-step workflow — context, plan, implement — that reliably gets good results from CLD Code.
- Run the test-driven variant of that workflow and explain why it produces more robust code.
- Use the supporting commands (`/clear`, `/memory`) and delegate routine development tasks.

## Setup for this lesson

The lesson provides a starter project (`app_starter.zip`) in its Downloads section. Unzip it into a fresh folder, install `uv` if you do not have it, follow the setup steps in the project's own `README.md`, and start CLD Code in the project folder. Everything below assumes that session is running.

## A partner across the whole project lifecycle

CLD Code is not only a code generator. It is designed to work alongside you through every phase of a software project — discovering what exists, designing an approach, building it, deploying it, and supporting it afterward. The mental model that works best is *another engineer on the team*: one who is fast and tireless, knows the codebase once shown it, but works best with clear direction and review. Everything in this lesson is about giving that engineer good context and a good process.

## The `/init` command and `CLD.md`

The first thing to do in a new project is run `/init`. CLD scans the codebase — structure, dependencies, coding style, architecture — and writes what it learns into a file called `CLD.md`. That file is then included automatically as context in future conversations, so CLD starts every session already knowing the project's build commands, conventions, and patterns instead of rediscovering them.

You can steer the scan by adding directions when you run it, pointing CLD at areas you especially want documented. The generated file typically captures how to build and test the project, coding guidelines, and project-specific patterns to follow.

`CLD.md` exists at several scopes:

- **Project** — checked into the repository and shared by everyone working on it. This is where team conventions belong.
- **Local** — your personal notes for this project, not checked into git.
- **User** — applies across all of your projects; your standing preferences as a developer.

Maintaining the file is conversational: ask CLD to record a rule ("add 'always use descriptive variable names' to CLD.md"), or run `/memory` to open the files and edit them yourself. Treat `CLD.md` as living documentation. Every time you correct CLD on the same point twice, that correction probably belongs in the file — it is the cheapest way to make the next session smarter than the last.

## The core workflow: context, plan, implement

CLD Code multiplies the effort you put into structuring the work. The most effective general workflow has three steps:

### Step 1: Feed context

Before asking for anything new, point CLD at the existing files most relevant to the feature and have it read and analyze them. This gives it your coding patterns, naming conventions, error-handling style, and the existing functionality it should build on rather than duplicate. Skipping this step is the most common cause of code that is correct in isolation but foreign to your project.

### Step 2: Plan before code

Ask CLD to think through the problem and produce a plan — and explicitly tell it not to write code yet. Reviewing a plan is cheap; reviewing a wrong implementation is not. The plan surfaces misunderstandings while they are still sentences: wrong file, wrong abstraction, missing edge case. Correct the plan, and the implementation that follows inherits the corrections.

### Step 3: Implement

With context loaded and a plan agreed, ask CLD to implement. It writes the code, updates the necessary files, and — because it has terminal access — can run the test suite to verify its own work before reporting back.

## The test-driven variant

For features where correctness really matters, add tests to the loop:

1. **Feed context** — same as before, show CLD the relevant files.
2. **Brainstorm test cases** — ask what tests would validate the new feature, including edge cases and failure modes.
3. **Implement the tests** — pick the most relevant cases and have CLD write them.
4. **Implement until green** — CLD writes the feature code and iterates against the tests until they pass.

This works better because it gives CLD *clear, checkable success criteria*. "Build the feature" leaves done-ness to judgment; "make these tests pass" is a target the agent can measure itself against on every iteration — the same reason environment feedback matters for agents generally, a theme the final section of this course returns to.

## A practical example

Suppose the starter project has an MCP server with existing tools, and you want to add a tool that converts a document on disk to markdown. The workflow in action:

```text
> Read the existing tool modules so you understand how tools are
  structured and registered in this project.

> Plan (don't implement yet) a new tool that takes a file path,
  validates the file exists, detects its type from the extension,
  reads it, reuses the existing binary-to-markdown conversion helper,
  and returns markdown. Include documentation, MCP registration,
  and tests in the plan.

> Implement the plan.
```

CLD creates the function, wires it into the server, writes tests, and runs them — and because step 1 loaded your patterns and step 2 fixed the design, the result looks like it belongs in the project.

## Additional commands and routine work

- `/clear` — clears conversation history and frees up context. Use it when switching tasks so stale context stops influencing (and costing) the new one.
- `/init` — scans the codebase and creates `CLD.md`.
- `/memory` — opens your `CLD.md` files for editing.

Beyond feature work, delegate the routine: staging and committing changes, running tests, managing dependencies. Every context switch you avoid is attention you keep for the actual problem.

## Key takeaways

- `/init` turns a codebase scan into `CLD.md`, persistent context at project, local, and user scopes; keep it current and every session starts smarter.
- The reliable workflow is context → plan → implement; never let implementation outrun an unreviewed plan.
- The TDD variant — context → test cases → tests → code until green — gives the agent measurable success criteria and produces more robust results.
- Treat CLD Code as a collaborative partner and effort multiplier: the context and structure you provide determine the quality you get back.

---

**Previous:** [Lesson 58: CLD Code Setup](../58-CLD-code-setup/README.md) · **Next:** [Lesson 60: Enhancements with MCP Servers](../60-enhancements-with-mcp-servers/README.md) · [Back to Module 3 index](../../README.md)
