# Lesson 60: Enhancements with MCP servers

**Source:** [Enhancements with MCP servers — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/enhancements-with-mcp-servers) (the lesson page itself is titled "Adding MCP servers to CLD Code")

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- CLD Code's built-in MCP client and what connecting servers unlocks
- Adding a server with `CLD mcp add`, including the `--` separator gotcha
- A worked example: a custom document-conversion server
- Popular development MCP servers and a supply-chain caution about installing them
- Composing several servers into a workflow matched to your stack

## CLD Code is an MCP host

Everything from the MCP section now pays off in a new setting. CLD Code ships with an MCP client built in, which means any MCP server — yours or a third party's — can be connected to it, contributing tools, prompts, and resources alongside CLD Code's native capabilities. The client you hand-wrote for the document chatbot and the client inside CLD Code play the same role; the difference is that CLD Code's is production-grade and already wired into its agent loop, permission system, and UI.

This turns CLD Code from a fixed tool into a platform. Its built-in abilities cover files, shell, and code search. Everything beyond that — your issue tracker, your error monitoring, your design files, your internal services — arrives through MCP servers you choose to connect.

## Adding a server

Registration is a single command. Stop any running CLD Code session first, then:

```bash
CLD mcp add documents -- uv run main.py
```

The command takes two parts:

- **A name** for the server — arbitrary, yours to choose (`documents` here). It namespaces the server's tools in the UI and in permission prompts.
- **The command that starts the server** — here `uv run main.py`, launching a local Python MCP server over stdio.

The `--` separator is load-bearing. Everything after it is the server's command line; without it, flags meant for your server get parsed as CLD Code's own options. The classic failure is a Node-based server launched with `npx -y …`: omit the `--` and CLD Code tries to interpret `-y` itself and errors. When an add command fails mysteriously, check the separator first.

After adding, restart CLD Code. It connects to the server at startup, discovers its tools, and makes them available to the model for the session.

## Worked example: document conversion

The lesson connects a custom server exposing a `document_path_to_markdown` tool that reads PDF and Word documents and returns markdown. With the server registered, you simply ask CLD Code to convert a document — say, a `.docx` file in the project — and it recognizes the task matches the MCP tool, calls it with the file path, and presents the converted markdown, tables and all. No file-format code was added to CLD Code; the capability arrived entirely through the protocol. This is the document project from the MCP section, promoted from a teaching exercise into a real extension of a real tool — and a template for wrapping any internal utility your team already has.

## Servers worth knowing

The ecosystem already covers much of a typical development stack:

- **sentry-mcp** — pull production errors from Sentry so CLD can diagnose and fix logged bugs with the actual stack traces in context.
- **playwright-mcp** — browser automation, letting CLD drive a real browser to test and troubleshoot web applications.
- **figma-context-mcp** — exposes Figma designs so implementation can follow the design file rather than a screenshot.
- **mcp-atlassian** — access to Confluence pages and Jira tickets, so requirements and documentation enter the conversation directly.
- **firecrawl-mcp-server** — web scraping for gathering external content.
- **slack-mcp** — post messages and reply in threads, closing the loop with the team from inside the coding session.

One caution deserves emphasis: these are project names, and a package published under the same name may belong to someone else entirely. An MCP server runs with your credentials and your machine's access, so install each one only using the command from its maker's own page, and treat an unfamiliar server with the same suspicion as any other code you execute.

## Composing a workflow

The real power is combination. A plausible setup for a product team: a Sentry server fetches the production error, a Jira server supplies the ticket's requirements, CLD Code implements the fix with both in context, and a Slack server posts the summary to the team channel when the work is done — plus custom servers for whatever internal tools your process depends on. Each server is small and single-purpose; the workflow emerges from composition inside one agent session.

The practical exercise is inventory: list the external services you touch during a normal week of development, and check which already have MCP servers. Odds are most do, and each connection removes a class of copy-pasting between browser tabs and your terminal.

## Key takeaways

- CLD Code contains an MCP client; connecting servers extends it with tools, prompts, and resources.
- Register a server with `CLD mcp add <name> -- <start command>`; the `--` prevents flag collisions, and a restart connects it.
- A custom server (document conversion) demonstrates wrapping internal utilities as model-callable tools.
- Popular servers cover Sentry, Playwright, Figma, Atlassian, Firecrawl, and Slack — install only from the maker's own instructions.
- Composing several servers around your stack is where the workflow leverage comes from.

---

**Previous:** [Lesson 59: CLD Code in action](../59-CLD-code-in-action/README.md) · **Next:** [Lesson 61: Parallelizing CLD Code](../61-parallelizing-CLD-code/README.md) · [Back to module overview](../../README.md)
