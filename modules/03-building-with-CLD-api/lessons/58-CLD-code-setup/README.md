# Lesson 58: CLD Code Setup

**Source:** [CLD Code setup on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/CLD-code-setup)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version, and check the current CLD Code quickstart for installation details, which change over time.

## Objectives

By the end of this lesson you should be able to:

- Describe CLD Code's built-in toolset and why each category exists.
- Install CLD Code and sign in for the first time.
- Know which platforms it runs on and what the non-terminal alternative is.
- Explain why MCP server support matters for extending the tool.

CLD Code puts a coding assistant inside your command line. You start it from your project's folder and work with CLD right where your files already are, instead of copying snippets into a separate chat window and pasting the answers back.

That placement changes what you can ask for. A chat window only knows what you paste into it. An assistant sitting in your terminal can look around for itself: it can search your repository to find where something is defined, read the code around it before suggesting a change, run your test suite to check its own work, and try again when a check fails. You still direct the conversation, but your unit of work shifts from asking a question to handing over a task in your project.

## What CLD Code Can Do

You get a broad set of built-in tools that cover your everyday development workflow:

- **File operations** — search across your project, read files, and edit them. Search grounds CLD's answers in your actual codebase rather than in generic knowledge, and editing turns a suggestion into a change you can review as a diff.
- **Terminal access** — run commands directly from the conversation: your tests, builds, linters, git, package managers, and your own scripts. This doubles as CLD's feedback mechanism, because an assistant that can run your tests can verify a fix instead of merely asserting that it works.
- **Web access** — search documentation and fetch code examples, so you can get answers about a library's current API from the source instead of from memory.
- **MCP server support** — connect Model Context Protocol servers to add tools beyond the built-ins. This is the extension point you met in the MCP section of this course: a server you built there, whether it wraps a document store, a database, or an internal API, can attach to CLD Code and offer its tools inside your session.

Pay special attention to that last item, because it changes what the tool is. Out of the box, CLD Code understands your files, your terminal, and the web. Once you connect MCP servers, it can also understand your systems: your issue tracker, your database schema, your deployment pipeline, your design files. Lesson 60 shows enhancements of exactly this kind. Keep the pattern in mind for when you design agents of your own — a capable general agent plus pluggable, specialized tools beats a monolith with every integration baked in.

You can run CLD Code on macOS, on Windows either natively or inside WSL, and on Linux, so the environment you already develop in is almost certainly covered.

## Installation

Getting set up takes just two steps:

1. **Install CLD Code** by following step 1 of the official CLD Code quickstart, linked from the lesson. Take the exact install command from there rather than from notes like these, because it depends on your platform and is maintained in the quickstart.
2. **Start it and log in** by running `CLD` in your terminal. The first time you launch it, you will be prompted to sign in to your Anthropic account, which connects the CLI to your plan.

Your first session will look something like this:

```bash
# from the root of a project you want to work on
cd ~/projects/my-app
CLD
```

Once you are in, ask for something small that you can verify, just to confirm everything works. Ask CLD to explain your project structure, or to fix lint errors — the suggestion the welcome screen itself offers you. A read-only question makes a good smoke test: it exercises search and reading without changing anything, and the quality of the answer tells you right away whether CLD is seeing your real codebase.

If you run into trouble, turn to the full setup guide in Anthropic's documentation. It covers platform-specific details, authentication options, and troubleshooting in more depth than this lesson does.

Before you move on, check yourself against this list:

- [ ] `CLD` launches from a project directory without error.
- [ ] You are signed in to your Anthropic account.
- [ ] A read-only question about your project returns an answer grounded in your files.
- [ ] You know where the quickstart and full setup guide live for platform-specific questions.

You do not have to use a terminal, either. The CLD desktop app includes CLD Code in its Code tab, available on Pro, Max, Ultra, Team, and Enterprise plans, and that is a reasonable way to use it day to day if you prefer a graphical interface. For this course, though, install the terminal version: the lessons that follow drive CLD Code with the `CLD` command, and the MCP enhancement lesson configures servers from the command line. Working in the same interface the lessons use will save you translation effort.

Once you finish, you have CLD available directly in your terminal, ready to help with whatever coding project or task you bring to it.

## Key takeaways

- CLD Code is a terminal agent whose power comes from working inside your project: file operations, terminal access, web access, and MCP-extensible tools.
- MCP support is the extension mechanism — the same protocol from earlier in this course, now used to specialize a general agent for your stack.
- Installation is two steps: install per the quickstart, then run `CLD` and sign in.
- It runs on macOS, Windows (native or WSL), and Linux; a desktop-app Code tab exists, but this course uses the terminal.

---

**Previous:** [Lesson 57: Anthropic Apps](../57-anthropic-apps/README.md) · **Next:** [Lesson 59: CLD Code in Action](../59-CLD-code-in-action/README.md) · [Back to Module 3 index](../../README.md)
