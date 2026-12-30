# Lesson 60: Enhancements with MCP servers

**Source:** [Enhancements with MCP servers — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/enhancements-with-mcp-servers) (the lesson page itself is titled "Adding MCP servers to CLD Code")

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- CLD Code's built-in MCP client and what connecting servers unlocks
- Adding a server with `CLD mcp add`, including the `--` separator gotcha
- A worked example: a custom document-conversion server
- Popular development MCP servers and a supply-chain caution about installing them
- Composing several servers into a workflow matched to your stack

CLD Code has an MCP client built right into it, which means you can connect MCP servers to dramatically expand its functionality. This opens up some really powerful possibilities for customizing your development workflow. Everything from the MCP section now pays off in a new setting: any MCP server — yours or a third party's — can be connected, contributing tools, prompts, and resources alongside CLD Code's native capabilities. The client you hand-wrote for the document chatbot and the client inside CLD Code play the same role; the difference is that CLD Code's is production-grade and already wired into its agent loop, permission system, and UI.

## How MCP Integration Works

The Model Context Protocol allows CLD Code to connect to external services through MCP servers. Each server can provide tools, prompts, and resources that extend what CLD can do. This turns CLD Code from a fixed tool into a platform: its built-in abilities cover files, shell, and code search, and everything beyond that — your issue tracker, your error monitoring, your design files, your internal services — arrives through MCP servers you choose to connect.

In this example, we'll connect CLD Code to a custom MCP server that provides a document conversion tool. This will let CLD read and convert PDF and Word documents to markdown format.

## Adding an MCP Server to CLD Code

Setting up an MCP server is straightforward. First, stop any running CLD Code session, then use the MCP add command:

```bash
CLD mcp add documents -- uv run main.py
```

This command takes two arguments:

- The server name (can be anything you want — "documents" in this case). It namespaces the server's tools in the UI and in permission prompts.
- The command to start your MCP server — here `uv run main.py`, launching a local Python MCP server over stdio.

The `--` marks where your server's command starts. Without it, a command like `npx -y` fails because CLD Code reads `-y` as its own option. The separator is load-bearing: everything after it is the server's command line, and flags meant for your server otherwise get parsed as CLD Code's own. When an add command fails mysteriously, check the separator first.

After adding the server, restart CLD Code and it will automatically connect to your MCP server, discover its tools at startup, and make them available to the model for the session.

## Testing the Integration

Once connected, CLD can use the tools provided by your MCP server. In our example, we can ask CLD to convert document files to markdown format — say, a `.docx` file in the project — and it will automatically use the document conversion tool we created, recognizing that the task matches the MCP tool, calling it with the file path, and presenting the converted markdown, tables and all.

The tool successfully converts the document content, showing how MCP servers can add entirely new capabilities to CLD Code. No file-format code was added to CLD Code; the capability arrived entirely through the protocol. This is the document project from the MCP section, promoted from a teaching exercise into a real extension of a real tool — and a template for wrapping any internal utility your team already has.

## Popular MCP Servers for Development

There are many existing MCP servers that can enhance your development workflow. The ecosystem already covers much of a typical development stack:

- **sentry-mcp** — automatically discover and fix bugs logged in Sentry, diagnosing with the actual stack traces
- **playwright-mcp** — gives CLD browser automation capabilities for testing and troubleshooting
- **figma-context-mcp** — exposes Figma designs to CLD
- **mcp-atlassian** — allows CLD to access Confluence and Jira
- **firecrawl-mcp-server** — adds web scraping capabilities to CLD
- **slack-mcp** — allows CLD to post messages or reply to specific threads

These are project names. A package with the same name may be someone else's, so install each one only with the command on its maker's own page — an MCP server runs with your credentials and your filesystem access, so treat installing one with the same care as installing any other developer tool.

## Building Your Custom Workflow

The real power comes from combining multiple MCP servers that match your specific development needs. For example, you might set up:

- A Sentry server to fetch production error details
- A Jira server to read ticket requirements
- A Slack server to notify your team when work is complete
- Custom servers for your specific tools and processes

This flexibility makes CLD Code incredibly adaptable to different development environments and workflows. Take some time to think about which external services and tools you use regularly — there's likely an MCP server that can integrate them with CLD Code.

## Key takeaways

- CLD Code ships with an MCP client; connecting servers extends it with new tools, prompts, and resources.
- Register a server with `CLD mcp add <name> -- <start command>`; the `--` separator keeps server flags from being parsed as CLD Code's own.
- Restart CLD Code after adding; it connects and discovers tools at startup.
- Popular servers cover Sentry, Playwright, Figma, Atlassian, Firecrawl, and Slack — install only via each maker's own instructions.
- Compose several servers around your stack to build a custom workflow.

---

**Previous:** [Lesson 59: CLD Code in action](../59-CLD-code-in-action/README.md) · **Next:** [Lesson 61: Parallelizing CLD Code](../61-parallelizing-CLD-code/README.md) · [Back to module overview](../../README.md)
