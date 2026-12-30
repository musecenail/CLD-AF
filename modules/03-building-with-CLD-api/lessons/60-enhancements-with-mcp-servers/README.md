# Lesson 60: Enhancements with MCP Servers

**Source:** [Adding MCP servers to CLD Code on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/enhancements-with-mcp-servers)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Explain how CLD Code's built-in MCP client extends what CLD can do.
- Register an MCP server with `CLD mcp add`, including why the `--` separator matters.
- Describe a worked example: giving CLD a document-conversion tool.
- Survey popular MCP integrations and the trust considerations of installing third-party servers.
- Design a multi-server setup matched to a real development workflow.

CLD Code has an MCP client built right into it, so you can connect MCP servers and dramatically expand what CLD can do for you. That opens up powerful ways to customize your development workflow around the services you actually use.

## How MCP Extends CLD

The Model Context Protocol lets CLD Code connect to external services and tools through MCP servers. Recall the architecture from the MCP section of this course: your host application runs one client per server, and each server offers some combination of three primitives — **tools** (model-controlled actions), **prompts** (user-controlled templates), and **resources** (application-controlled data).

That makes CLD Code's capability set open-ended for you. The built-in tools cover your files, terminal, and web access. Everything else — your database, your ticket system, your monitoring, your internal APIs — arrives through servers you choose to connect. You are no longer limited to what Anthropic shipped; you assemble the assistant your workflow actually needs.

## Setting Up an MCP Server

Adding a server takes a single command from your command line:

```bash
CLD mcp add [server-name] -- [command-to-start-server]
```

The `--` is load-bearing, so do not drop it. It marks where CLD Code's own arguments end and your server's launch command begins. Without it, flags meant for your server — the `-y` in an `npx -y ...` launch command, for instance — get parsed as CLD Code options, and your registration fails or misbehaves.

Say you have a local document-processing server that you start with `uv`. You register it like this:

```bash
CLD mcp add documents -- uv run main.py
```

Once you have registered a server, CLD Code connects to it automatically when it starts up, discovers its tools, prompts, and resources, and makes them available in your session. You never invoke the server manually; you just ask for outcomes, and CLD decides when a connected tool is the right way to achieve them.

## Example: Document Processing

Consider the tool you built in the previous lesson: a `document_path_to_markdown` function, exposed through an MCP server, that reads PDF and Word documents and returns their contents as markdown. Register that server as above, and it becomes a native-feeling capability. You ask:

```text
Convert the tests/fixtures/mcp_docs.docx file to markdown
```

CLD recognizes that its built-in file reading cannot parse a `.docx`, selects your custom tool on its own, calls it with the path, and presents you with the converted markdown — tables, headings, and all. Nothing about the interaction announces that a tool you wrote was involved, and that seamlessness is the point: the boundary between "CLD Code feature" and "your extension" disappears for you, which is exactly how a well-designed agent platform should feel.

Notice the layering you benefit from. You wrote a plain Python function, wrapped it in an MCP server using the patterns from the MCP section, registered the server once, and now every CLD Code session you start can use it. The same server could equally serve any other MCP host you work with.

## Popular MCP Integrations

The MCP ecosystem already covers much of a typical development stack, so you will likely find servers for the tools you use:

- **Sentry** (`sentry-mcp`) — fetch production errors so CLD can discover and fix logged bugs.
- **Playwright** (`playwright-mcp`) — browser automation for testing and troubleshooting your web interfaces.
- **Figma context** (`figma-context-mcp`) — expose your design files so CLD can implement against real designs.
- **Atlassian** (`mcp-atlassian`) — read Confluence pages and Jira tickets, bringing your requirements into the session.
- **Firecrawl** (`firecrawl-mcp-server`) — web scraping for gathering external content.
- **Slack** (`slack-mcp`) — post messages and reply in threads, for example to announce completed work.

Take two cautions with this list. First, these are project names, and a package with a similar name may belong to someone else — so install each server only using the command published on its maker's own page, never a lookalike. Second, add only servers you trust. An MCP server's tools run with real access, and a malicious or careless server can steer CLD into running code or exfiltrating data. Treat installing a server with the same seriousness as installing any other developer tool that executes on your machine, because that is what it is.

## Building Your Development Workflow

The real power comes when you combine multiple MCP servers that match your specific development process. Imagine you set up:

- A **Sentry** server, so "fix the top production error" starts from real stack traces.
- A **Jira** server, so CLD reads your ticket's acceptance criteria before writing code.
- A **Slack** server, so finished work gets announced to your team channel.
- **Custom servers** wrapping your internal tools and APIs, which no public server will ever cover.

Now a single instruction from you can flow across systems: read the ticket, check the error logs, implement the fix, run the tests, post the summary. CLD Code stops being a generic assistant and becomes one fitted to your environment — and you do the fitting with the same MCP skills this course taught you for building servers and clients from scratch.

As you compose your own setup, add servers one at a time and confirm each one earns its place. Every server you connect adds tools CLD must choose among and context it must carry, so a small set of well-described, high-value servers will outperform a sprawling collection. That is the tool-design lesson from earlier in this course, applied at the level of whole integrations.

## Key takeaways

- CLD Code's built-in MCP client makes its capabilities extensible through tools, prompts, and resources from connected servers.
- Register with `CLD mcp add <name> -- <launch command>`; the `--` protects your server's flags from CLD Code's own parser, and connection is automatic at startup.
- Custom tools feel native once registered — CLD selects them on its own when a task needs them.
- Install third-party servers only from their makers' official instructions, and only ones you trust; they execute with real access.
- Compose a few high-value servers around your workflow rather than connecting everything available.

---

**Previous:** [Lesson 59: CLD Code in Action](../59-CLD-code-in-action/README.md) · **Next:** [Lesson 61: Agents and Workflows](../61-agents-and-workflows/README.md) · [Back to Module 3 index](../../README.md)
