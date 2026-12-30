# The Server Inspector

> **Source:** [The server inspector on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/the-server-inspector) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Launch the MCP Inspector against your server and connect to it.
- List and run tools from the inspector UI, supplying parameters by hand.
- Chain operations (edit, then read) to verify state changes.
- Explain why testing the server in isolation beats debugging through a full application.
- Note the inspector version differences that affect the UI labels.

When you're building an MCP server, you'll want a way to test what you've written without wiring it into a full application first. Think about why: if a tool misbehaves inside a finished chatbot, the fault could live in many places — the model's choice, your client code, the protocol exchange, or the tool implementation itself — and debugging that stack end-to-end is slow. The Python MCP SDK gives you a built-in, browser-based inspector that connects straight to your server so you can exercise its tools, resources, and prompts by hand and debug in real time. If a tool works in the inspector, you'll know the server side is sound and any remaining problem lives in the client or the model interaction. If it fails there, you've reproduced the bug in the smallest possible environment.

## Starting the Inspector

First, make sure your project's Python environment is active — check your project's README for the exact command. Then launch the inspector against your server file:

```bash
# With uv (recommended)
mcp dev mcp_server.py

# Without uv (pip environment)
npx @modelcontextprotocol/inspector mcp run mcp_server.py
```

This starts a development server on port 6277 and prints a local URL for you to open in your browser. You'll land on the inspector dashboard, initially showing as disconnected, with the transport set to STDIO and the command that will launch your server — consistent with the same-machine, subprocess arrangement from the clients lesson.

## Important Note About the Interface

One version caveat before you go further: the course's pictures and video show inspector **version 1**, but `mcp dev` now launches **version 2**, which needs Node.js 22.19 or later. You'll follow the same workflow either way, but a few controls differ. In v2 you flip a switch on your server's card instead of clicking a Connect button, the Tools tab lists your tools immediately without a separate "List Tools" step, and the run button is labeled "Execute Tool" rather than "Run Tool". So if your screen doesn't match a screenshot, check which version you're running before you assume something is broken.

## Connecting and Testing Tools

Connect to the server from the inspector — that click (or switch flip) is what actually starts your MCP server — and you'll see a navigation bar appear with sections for **Resources, Prompts, Tools**, and other protocol features. Your tool-testing loop looks like this:

1. Open the **Tools** section.
2. List the tools (v1) or simply view them (v2) — you should see `read_doc_contents` and `edit_document` with the descriptions you wrote.
3. Select a tool to open its testing form. The inspector generates input fields from the tool's schema, which is itself a useful check that your type hints and `Field` descriptions produced the schema you intended.
4. Fill in the required parameters by hand.
5. Run the tool and inspect the result, including the returned content and its success or error status.

Seeing your own descriptions rendered in the UI is a quiet but valuable review step: that text is what CLD will read, so if it looks ambiguous to you here, it'll be ambiguous to the model later.

## Testing Document Operations

Let's say you want to test your document reading tool. You'd enter a document ID — `deposition.md`, for example — run the tool, and read the result the inspector shows you, returned content and success message included.

Single calls prove a tool runs; chained calls prove it does the right thing. So chain your operations to verify behavior: run `edit_document` to replace some text in a document, then immediately run `read_doc_contents` on the same document and confirm the new text is present and the old text is gone. Because your document store is in-memory and shared across calls within the server process, the edit persists between inspector invocations — exactly as it will between CLD's tool calls.

It's also worth deliberately provoking errors. Read a document ID that doesn't exist and confirm you get your descriptive `ValueError` message back rather than a hang or an opaque failure. Error paths are part of the interface CLD depends on to recover, so they deserve the same verification as your success paths.

## Development Workflow

The inspector turns your server development into a tight, efficient loop:

- Make changes to your MCP server code.
- Test individual tools through the inspector.
- Verify results without needing a full application setup.
- Debug issues in isolation, in the layer that owns them.

You'll feel the payoff as your servers grow. There's no need to wire your server up to CLD or another host application just to test basic functionality, which makes development much faster and more focused — and by the time you connect a real client in the next lesson, you'll already trust the server's behavior. It mirrors the baseline-verification habit from the setup lesson: prove each layer on its own before you compose layers, so when something breaks you know which layer to suspect. The resources and prompts lessons later in this section will use the inspector the same way: define the capability, then inspect it before building client support for it. Whenever you need to answer "what does my server actually expose, and what does it return?", this is the fastest way to find out.

## Key takeaways

- The MCP Inspector is a browser UI that connects straight to your server so you can test tools, resources, and prompts without a host application or model in the loop.
- Launch with `mcp dev mcp_server.py` (uv) or the `npx @modelcontextprotocol/inspector` equivalent; it serves locally on port 6277.
- Inspector v2 (current `mcp dev`, needs Node.js 22.19+) renames some controls versus the v1 screenshots — switch instead of Connect, tools listed automatically, "Execute Tool" instead of "Run Tool".
- Chain calls (edit then read) and provoke errors to verify state changes and error messages, not just happy paths.
- Testing each layer in isolation keeps debugging fast and tells you which layer owns a failure.

---

**Previous:** [Lesson 50: Defining tools with MCP](../50-defining-tools-with-mcp/README.md) · **Next:** [Lesson 52: Implementing a client](../52-implementing-a-client/README.md) · [Back to module overview](../../README.md)
