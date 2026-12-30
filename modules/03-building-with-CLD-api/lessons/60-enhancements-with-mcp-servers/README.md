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

## CLD Code is an MCP host

CLD Code contains an MCP client, which means it can connect to Model Context Protocol servers and use whatever they expose. Recall the architecture from the MCP section of this course: a host application runs one client per server, and each server offers some combination of the three primitives — **tools** (model-controlled actions), **prompts** (user-controlled templates), and **resources** (application-controlled data).

That makes CLD Code's capability set open-ended. The built-in tools cover files, terminal, and web. Everything else — your database, your ticket system, your monitoring, your internal APIs — arrives through servers you choose to connect. You are no longer limited to what Anthropic shipped; you assemble the assistant your workflow actually needs.

## Registering a server

Adding a server is a single command:

```bash
CLD mcp add [server-name] -- [command-to-start-server]
```

The `--` is load-bearing. It marks where CLD Code's own arguments end and your server's launch command begins. Without it, flags meant for your server — the `-y` in an `npx -y ...` launch command, for instance — get parsed as CLD Code options and the registration fails or misbehaves.

For a local document-processing server started with `uv`, registration looks like:

```bash
CLD mcp add documents -- uv run main.py
```

Once registered, CLD Code connects to the server automatically at startup, discovers its tools, prompts, and resources, and makes them available in the session. You do not invoke the server manually; you just ask for outcomes, and CLD decides when a connected tool is the right way to achieve them.

## Worked example: document processing

Consider the tool built in the previous lesson: a `document_path_to_markdown` function, exposed through an MCP server, that reads PDF and Word documents and returns their contents as markdown. Registered with CLD Code as above, it becomes a native-feeling capability. Ask:

```text
Convert the tests/fixtures/mcp_docs.docx file to markdown
```

and CLD recognizes that its built-in file reading cannot parse a `.docx`, selects your custom tool, calls it with the path, and presents the converted markdown — tables, headings, and all. Nothing about the interaction announces that a tool you wrote was involved; that seamlessness is the point. The boundary between "CLD Code feature" and "your extension" disappears for the user, which is exactly how a well-designed agent platform should feel.

Note the layering: you wrote a plain Python function, wrapped it in an MCP server using the patterns from the MCP section, registered the server once, and now every CLD Code session can use it. The same server could equally serve any other MCP host.

## Popular integrations

The MCP ecosystem already covers much of a typical development stack. Examples the lesson highlights:

- **Sentry** — fetch production errors so CLD can discover and fix logged bugs.
- **Playwright** — browser automation for testing and troubleshooting web interfaces.
- **Figma context** — expose design files so CLD can implement against real designs.
- **Atlassian** — read Confluence pages and Jira tickets, bringing requirements into the session.
- **Firecrawl** — web scraping for gathering external content.
- **Slack** — post messages and reply in threads, e.g. announcing completed work.

Two cautions come with this list. First, these are project names, and a package with a similar name may belong to someone else — install each server only using the command published on its maker's own page, never a lookalike. Second, only add servers you trust. An MCP server's tools run with real access, and a malicious or careless server can steer CLD into running code or exfiltrating data. Treat installing a server with the same seriousness as installing any other developer tool that executes on your machine, because that is what it is.

## Composing a workflow

The real power is combinatorial. Imagine a setup matched to a team's actual process:

- A **Sentry** server so "fix the top production error" starts from real stack traces.
- A **Jira** server so CLD reads the ticket's acceptance criteria before writing code.
- A **Slack** server so finished work gets announced to the team channel.
- **Custom servers** wrapping internal tools and APIs that no public server will ever cover.

Now a single instruction can flow across systems: read the ticket, check the error logs, implement the fix, run the tests, post the summary. CLD Code stops being a generic assistant and becomes one fitted to your environment — and the fitting is done with the same MCP skills this course taught you for building servers and clients from scratch.

When composing your own setup, add servers one at a time and confirm each earns its place. Every connected server adds tools CLD must choose among and context it must carry; a small set of well-described, high-value servers outperforms a sprawling collection. This is the tool-design lesson from earlier in the course, applied at the level of whole integrations.

## Key takeaways

- CLD Code's built-in MCP client makes its capabilities extensible through tools, prompts, and resources from connected servers.
- Register with `CLD mcp add <name> -- <launch command>`; the `--` protects your server's flags from CLD Code's own parser, and connection is automatic at startup.
- Custom tools feel native once registered — CLD selects them on its own when a task needs them.
- Install third-party servers only from their makers' official instructions, and only ones you trust; they execute with real access.
- Compose a few high-value servers around your workflow rather than connecting everything available.

---

**Previous:** [Lesson 59: CLD Code in Action](../59-CLD-code-in-action/README.md) · **Next:** [Lesson 61: Agents and Workflows](../61-agents-and-workflows/README.md) · [Back to Module 3 index](../../README.md)
