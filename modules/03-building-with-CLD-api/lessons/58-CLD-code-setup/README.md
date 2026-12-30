# Lesson 58: CLD Code Setup

**Source:** [CLD Code setup on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/CLD-code-setup)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version, and check the current CLD Code quickstart for installation details, which change over time.

## Objectives

By the end of this lesson you should be able to:

- Describe CLD Code's built-in toolset and why each category exists.
- Install CLD Code and sign in for the first time.
- Know which platforms it runs on and what the non-terminal alternative is.
- Explain why MCP server support matters for extending the tool.

## What CLD Code is

CLD Code is a coding assistant that runs directly in your terminal, in the directory of the project you are working on. Instead of copying code into a chat window and pasting answers back, you talk to CLD where the code already lives, and it works on the real files.

That placement is the whole design. A chat assistant knows only what you paste; a terminal agent can explore. It can search the repository to find where something is defined, read the surrounding code before proposing a change, run the test suite to check its own work, and iterate when a check fails. The conversation is still there — you direct, it reports — but the unit of work shifts from "answer my question" to "accomplish this task in my project."

## The built-in toolset

CLD Code ships with a comprehensive set of tools covering the development workflow:

- **File operations** — search across the project, read files, and edit them. Search is what lets it ground answers in your actual codebase rather than in generic knowledge; editing is what turns suggestions into changes you can review as a diff.
- **Terminal access** — run commands directly from the conversation: tests, builds, linters, git, package managers, your own scripts. This is also its feedback mechanism. An agent that can run the tests can verify its own fix instead of asserting that the fix works.
- **Web access** — search documentation and fetch code examples, so questions about a library's current API can be answered from the source rather than from memory.
- **MCP server support** — connect Model Context Protocol servers to add tools beyond the built-ins. This is the extension point you already know from the MCP section of this course: any server you built there — a document store, a database wrapper, an internal API — can be attached to CLD Code, and its tools become available in the session.

The MCP integration deserves emphasis because it changes what the tool *is*. Out of the box, CLD Code knows about files, terminals, and the web. With MCP servers connected, it can know about *your* systems: your issue tracker, your database schema, your deployment pipeline, your design files. Lesson 60 of this module shows enhancements of exactly this kind. When you later design agents of your own, remember this pattern — a capable general agent plus pluggable, specialized tools beats a monolith with every integration baked in.

CLD Code runs on macOS, Windows (natively or inside WSL), and Linux, so the development environment you already have is almost certainly supported.

## Installation

Setup is deliberately short — two steps:

1. **Install CLD Code** following step 1 of the official CLD Code quickstart (linked from the lesson; the exact install command depends on your platform and is maintained there, so always take it from the quickstart rather than from notes like these).
2. **Start it and log in** by running `CLD` in your terminal. On first launch it prompts you to sign in to your Anthropic account, which connects the CLI to your plan.

A typical first session looks like:

```bash
# from the root of a project you want to work on
cd ~/projects/my-app
CLD
```

Then ask for something small and verifiable to confirm everything works — for example, ask it to explain the project structure, or to fix lint errors (the suggestion the welcome screen itself offers). Starting with a read-only question is a good smoke test: it exercises search and reading without changing anything, and the quality of the answer tells you immediately whether it is seeing your real codebase.

If you hit trouble, the full setup guide in Anthropic's documentation covers platform-specific details, authentication options, and troubleshooting in more depth than this lesson does.

## Using CLD Code without a terminal

The terminal is not the only entry point. The CLD desktop app includes CLD Code in its Code tab, available on Pro, Max, Ultra, Team, and Enterprise plans. That is a reasonable way to use it day to day if you prefer a graphical interface.

For this course, though, install the terminal version: the following lessons drive CLD Code with the `CLD` command, and the MCP enhancement lesson configures servers from the command line. Following along in the same interface the lessons use will save you translation effort.

## Setup checklist

Before moving on, confirm:

- [ ] `CLD` launches from a project directory without error.
- [ ] You are signed in to your Anthropic account.
- [ ] A read-only question about your project returns an answer grounded in your files.
- [ ] You know where the quickstart and full setup guide live for platform-specific questions.

## Key takeaways

- CLD Code is a terminal agent whose power comes from working inside your project: file operations, terminal access, web access, and MCP-extensible tools.
- MCP support is the extension mechanism — the same protocol from earlier in this course, now used to specialize a general agent for your stack.
- Installation is two steps: install per the quickstart, then run `CLD` and sign in.
- It runs on macOS, Windows (native or WSL), and Linux; a desktop-app Code tab exists, but this course uses the terminal.

---

**Previous:** [Lesson 57: Anthropic Apps](../57-anthropic-apps/README.md) · **Next:** [Lesson 59: CLD Code in Action](../59-CLD-code-in-action/README.md) · [Back to Module 3 index](../../README.md)
