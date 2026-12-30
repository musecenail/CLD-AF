# Lesson 52: The server inspector

**Source:** [The server inspector — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/the-server-inspector)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- Why you want a way to test an MCP server without a full application attached
- Starting the browser-based inspector that ships with the MCP tooling
- Testing the read and edit tools interactively, including verifying an edit by reading back
- Version differences in the inspector interface to watch for
- The development loop the inspector enables

## The testing problem

Your document server now has two tools, but nothing to call them with. Wiring it into the CLI chatbot just to find out whether `read_document` works would mix two debugging problems together: is the server wrong, or is the client wrong? The MCP ecosystem solves this with an **inspector** — a browser-based tool that acts as a minimal MCP client, connects to your server, and lets you exercise its tools, resources, and prompts by hand. You get ground truth about the server in isolation, in real time, before any model is involved.

## Starting the inspector

Activate your project's Python environment first (the exact command depends on how the project was set up). Then launch the inspector against your server file:

```bash
# With uv (recommended)
mcp dev mcp_server.py

# With pip and no uv, run the inspector via npx instead
npx @modelcontextprotocol/inspector mcp run mcp_server.py
```

Either way a local development server starts and prints a URL — typically on port 6277 — which you open in your browser.

A version note, because the interface has changed: course screenshots show inspector version 1, but `mcp dev` now launches version 2, which requires Node.js 22.19 or later. The differences are cosmetic but worth knowing so you are not hunting for buttons that moved:

- In v2 you flip the switch on your server's card to connect, instead of clicking a **Connect** button.
- The **Tools** tab lists your tools directly; there is no separate "List Tools" step.
- The button that runs a tool is labeled **Execute Tool** rather than "Run Tool."

## Connecting and browsing

On first load the inspector shows your server configuration — stdio transport, since the inspector launches the server as a subprocess — in a disconnected state. Connect, and the server process starts; the inspector performs the protocol handshake and discovers what the server offers. A navigation bar gives you sections for **Resources**, **Prompts**, and **Tools**. At this point in the project only Tools has anything in it: the read and edit tools from the previous lesson. Selecting a tool renders a form generated from its schema — one field per parameter, labeled with the descriptions you wrote in `Field(...)`. This is also your first chance to see the generated schema as a consumer sees it; if a field label is confusing to you, it will be confusing to the model.

## Testing the read tool

Pick the document-reading tool, enter a document ID that exists in the in-memory store (the course's corpus includes IDs like `deposition.md`), and run it. The inspector shows the result panel with a success status and the returned text. Then test the failure path deliberately: enter an ID that does not exist and confirm you get the error you raised, with your message intact. Both directions matter — the model will eventually send a bad ID, and you want that to arrive as a recoverable tool error, not a crash.

## Testing the edit tool

Switch to the edit tool and fill in its three fields: the document ID, the exact passage to replace, and the replacement. Run it and check for success. Then — the important step — run the read tool on the same document and verify the change is actually there. Because the store is in-memory inside the server process, the edit persists across calls for as long as the inspector keeps that server running, so read-after-write is a genuine end-to-end check of state mutation through the protocol. It is also worth probing the exact-match contract: submit an `old_text` with slightly different whitespace and watch it fail, confirming the behavior your schema description promises.

## The development loop

The inspector keeps a history of your calls, so repeating a test after a code change is one click. The loop becomes:

1. Change the server code.
2. Restart the inspector (which restarts the server subprocess with the new code).
3. Re-run the relevant tool tests from history.
4. Verify results, including error cases.

This loop is fast because it removes the model, the CLI, and Bedrock from the equation. When something later misbehaves in the full chatbot, you will already know whether the server is innocent — and that certainty is what makes the inspector essential rather than merely convenient as servers grow beyond two tools.

## Key takeaways

- The inspector is a browser-based MCP client for testing a server in isolation, before any application or model is attached.
- Launch it with `mcp dev mcp_server.py` (uv) or via `npx @modelcontextprotocol/inspector` (pip); it serves locally, typically on port 6277.
- Inspector v2 (current `mcp dev`, needs Node.js 22.19+) changes the connect control, removes the "List Tools" step, and renames "Run Tool" to "Execute Tool."
- Test success and failure paths, and verify edits by reading the document back.
- The call history makes edit → restart → retest a tight loop.

---

**Previous:** [Lesson 51: Defining tools with MCP](../51-defining-tools-with-mcp/README.md) · **Next:** [Lesson 53: Implementing a client](../53-implementing-a-client/README.md) · [Back to module overview](../../README.md)
