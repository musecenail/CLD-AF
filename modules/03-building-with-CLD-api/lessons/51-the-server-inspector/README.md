# The Server Inspector

> **Source:** [The server inspector on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/the-server-inspector) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Launch the MCP Inspector against your server and connect to it.
- List and run tools from the inspector UI, supplying parameters by hand.
- Chain operations (edit, then read) to verify state changes.
- Explain why testing the server in isolation beats debugging through a full application.
- Note the inspector version differences that affect the UI labels.

## Why an inspector

When a tool misbehaves inside a finished chatbot, the fault could live in many places: the model's choice, your client code, the protocol exchange, or the tool implementation itself. Debugging that stack end-to-end is slow. The **MCP Inspector** removes most of the stack: it is a browser-based tool, bundled with the Python SDK's CLI, that connects directly to your MCP server and lets you exercise its tools, resources, and prompts manually. If a tool works in the inspector, the server side is sound and any remaining problem lives in the client or the model interaction. If it fails in the inspector, you have reproduced the bug in the smallest possible environment.

## Starting it

With your project's Python environment active, launch the inspector against your server file:

```bash
# With uv (recommended)
mcp dev mcp_server.py

# Without uv (pip environment)
npx @modelcontextprotocol/inspector mcp run mcp_server.py
```

This starts a development server (on port 6277) and prints a local URL; open it in your browser to get the inspector dashboard. Initially it shows as disconnected, with the transport set to STDIO and the command that will launch your server — consistent with the same-machine, subprocess arrangement from the clients lesson.

One version caveat: the course's screenshots show inspector **version 1**, but `mcp dev` now launches **version 2**, which requires Node.js 22.19 or later. The workflow is the same, but some controls differ: in v2 you flip a switch on your server's card instead of clicking a Connect button, the Tools tab lists tools immediately without a separate "List Tools" step, and the run button is labeled "Execute Tool" rather than "Run Tool". If your screen does not match a screenshot, check which version you are running before assuming something is broken.

## Connecting and running tools

Connect to the server from the inspector, and a navigation bar appears with sections for **Resources, Prompts, Tools**, and other protocol features. The tool-testing loop is:

1. Open the **Tools** section.
2. List the tools (v1) or simply view them (v2) — you should see `read_doc_contents` and `edit_document` with the descriptions you wrote.
3. Select a tool to open its testing form; the inspector generates input fields from the tool's schema, which is itself a useful check that your type hints and `Field` descriptions produced the schema you intended.
4. Fill in parameters — for the read tool, a document ID such as `deposition.md`.
5. Run the tool and inspect the result, including returned content and success or error status.

Seeing your own descriptions rendered in the UI is a quiet but valuable review step: that text is what CLD will read, so if it looks ambiguous to you here, it will be ambiguous to the model later.

## Chaining operations to verify behavior

Single calls prove a tool runs; chained calls prove it does the right thing. The natural test for this server is an edit followed by a read: run `edit_document` to replace some text in a document, then immediately run `read_doc_contents` on the same document and confirm the new text is present and the old text is gone. Because the document store is in-memory and shared across calls within the server process, the edit persists between inspector invocations — exactly as it will between CLD's tool calls.

It is also worth deliberately provoking errors: read a document ID that does not exist and confirm you get your descriptive `ValueError` message back rather than a hang or an opaque failure. Error paths are part of the interface CLD depends on to recover, so they deserve the same verification as success paths.

## The development loop this enables

The inspector turns server development into a tight loop: change server code, re-run the affected tool in the inspector, verify the result, repeat — all without wiring the server into CLD or any host application. Issues get isolated to the layer that owns them, and by the time you connect a real client (next lesson), you already trust the server's behavior. This mirrors the baseline-verification habit from the setup lesson: prove each layer on its own before composing layers, so that when something breaks you know which layer to suspect.

As servers grow — more tools, resources, prompts — the inspector remains the fastest way to answer "what does my server actually expose, and what does it return?" The resources and prompts lessons later in this section use it the same way: define the capability, then inspect it before building client support for it.

## Key takeaways

- The MCP Inspector is a browser UI that connects straight to your server so you can test tools, resources, and prompts without a host application or model in the loop.
- Launch with `mcp dev mcp_server.py` (uv) or the `npx @modelcontextprotocol/inspector` equivalent; it serves locally on port 6277.
- Inspector v2 (current `mcp dev`, needs Node.js 22.19+) renames some controls versus the v1 screenshots — switch instead of Connect, tools listed automatically, "Execute Tool" instead of "Run Tool".
- Chain calls (edit then read) and provoke errors to verify state changes and error messages, not just happy paths.
- Testing each layer in isolation keeps debugging fast and tells you which layer owns a failure.

---

**Previous:** [Lesson 50: Defining tools with MCP](../50-defining-tools-with-mcp/README.md) · **Next:** [Lesson 52: Implementing a client](../52-implementing-a-client/README.md) · [Back to module overview](../../README.md)
