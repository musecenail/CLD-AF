# Lesson 59: CLD Code in Action

**Source:** [CLD Code in action on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/CLD-code-in-action)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version and for the starter project download.

## Objectives

By the end of this lesson you should be able to:

- Initialize a project with `/init` and explain what `CLD.md` is, where its scopes live, and how to maintain it.
- Run the three-step workflow — context, plan, implement — that reliably gets good results from CLD Code.
- Run the test-driven variant of that workflow and explain why it produces more robust code.
- Use the supporting commands (`/clear`, `/memory`) and delegate routine development tasks.

Download `app_starter.zip` from the lesson's Downloads section and unzip it into a fresh folder. Install `uv` if needed, follow the project's `README.md` setup steps, and start CLD Code there. Everything below assumes that session is running.

Do not think of CLD Code as only a code generator. You can work with it through every project phase — discovering, designing, building, deploying, and supporting and scaling afterward. Picture another engineer on your team: fast, tireless, and familiar with your codebase once shown it, but best with clear direction and review. This lesson is about giving that engineer good context and process.

## The /init Command

When you begin working on a project, the first thing you should do is run `/init`. CLD scans your codebase — its structure, dependencies, coding style, and architecture — and writes what it learns into a file called `CLD.md`. That file is included automatically as context in your future conversations, so CLD starts every session already knowing your build commands, conventions, and patterns instead of rediscovering them.

You can steer the scan, too. Add directions when you run `/init` to point CLD at areas you especially want documented. The file it generates will typically capture how you build and test the project, your coding guidelines, and the project-specific patterns CLD should follow.

You can keep `CLD.md` files at several scopes:

- **Project** — checked into the repository and shared by everyone working on it. Put your team conventions here.
- **Local** — your personal notes for this project, not checked into git.
- **User** — applies across all of your projects, holding your standing preferences as a developer.

You maintain the file conversationally: ask CLD to add "always use descriptive variable names" to `CLD.md`, or run `/memory` and edit it yourself. Treat it as living documentation — if you correct CLD on the same point twice, that correction belongs in the file. It is your cheapest way to make the next session smarter.

## Common Workflows

CLD works best for you when you treat it as an effort multiplier. The more context and structure you provide, the better the results you get back. Here is the most effective general workflow, in three steps.

### Step 1: Feed Context into CLD

Before you ask CLD to build anything new, identify the files in your codebase that are most relevant to the feature and ask CLD to read and analyze them first. That gives CLD your coding patterns, naming conventions, and error-handling style, plus the existing functionality it should build on rather than duplicate. If you skip this step, you will often get code that is correct in isolation but foreign to your project — the most common failure mode in this workflow.

### Step 2: Tell CLD to Plan a Solution

Next, ask CLD to think through the problem and produce a plan, and tell it explicitly not to write any code yet. Reviewing a plan costs you very little; reviewing a wrong implementation costs you a lot. The plan surfaces misunderstandings while they are still sentences — the wrong file, the wrong abstraction, a missing edge case. Correct the plan now, and the implementation that follows inherits your corrections.

### Step 3: Ask CLD to Implement the Solution

Once you have context loaded and a plan you agree with, ask CLD to implement it. CLD writes the code, updates the files that need updating, and — because it has terminal access — can run your test suite to verify its own work before reporting back to you.

## Test-Driven Development Workflow

When correctness really matters, you can get even better results by adding tests to the loop:

1. **Feed context into CLD** — just as before, show CLD the relevant files.
2. **Ask CLD to think of test cases** — have CLD brainstorm what tests would validate your new feature, including edge cases and failure modes.
3. **Ask CLD to implement those tests** — pick the most relevant cases and have CLD write them.
4. **Ask CLD to write code that passes the tests** — CLD implements the feature and iterates against the tests until they all pass.

You get more robust code this way because you give CLD clear, checkable success criteria. "Build the feature" leaves done-ness to judgment; "make these tests pass" gives the agent a target it can measure itself against on every iteration. That is the same reason environment feedback matters for agents generally, a theme the final section of this course returns to.

## Practical Example

Here is how the workflow looks in practice. Say you want to add a document conversion tool to the starter project, which already has an MCP server with existing tools:

```text
// First, point CLD at the code it should imitate
> Read the math.py and document.py files so you understand how
  tools are structured and registered in this project.

// Then ask for a plan, not an implementation
> Plan (don't implement yet) a document_path_to_markdown tool that:
  1. Creates a function that takes a file path, validates the file
     exists, determines its type from the extension, reads the binary
     data, reuses the existing binary_document_to_markdown helper,
     and returns a markdown string
  2. Adds appropriate documentation
  3. Registers the tool with the MCP server
  4. Adds tests

// Finally, give the go-ahead
> Implement the plan
```

CLD then creates the function, wires it into the server, writes tests, and runs them. Because step 1 loaded your patterns and step 2 fixed the design, the result belongs in your project.

## Additional Commands

You have a few more commands worth knowing:

- `/clear` — clears your conversation history and frees up context. Reach for it when you switch tasks, so stale context stops influencing — and costing — the new one.
- `/init` — scans your codebase and creates your `CLD.md` documentation.
- `/memory` — opens your `CLD.md` files so you can edit them.

You can also hand CLD the routine work: staging and committing your changes to git, running your tests, managing your dependencies. Instead of switching between your editor and your terminal, let CLD handle those tasks while you keep your attention on the bigger picture. Every context switch you avoid is attention you keep for the actual problem.

Remember the key idea: CLD Code is designed to be your collaborative partner, not just a code generator. The more context and structure you provide, the more effectively CLD can help you build and maintain your projects.

## Downloads

- **Starter project (`app_starter.zip`)** — the Python project for this lesson, available from the Downloads section of the lesson itself.

## Key takeaways

- `/init` turns a codebase scan into `CLD.md`, persistent context at project, local, and user scopes; keep it current and every session starts smarter.
- The reliable workflow is context → plan → implement; never let implementation outrun an unreviewed plan.
- The TDD variant — context → test cases → tests → code until green — gives the agent measurable success criteria and produces more robust results.
- Treat CLD Code as a collaborative partner and effort multiplier: the context and structure you provide determine the quality you get back.

---

**Previous:** [Lesson 58: CLD Code Setup](../58-CLD-code-setup/README.md) · **Next:** [Lesson 60: Enhancements with MCP Servers](../60-enhancements-with-mcp-servers/README.md) · [Back to Module 3 index](../../README.md)
