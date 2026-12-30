# Lesson 53: The Server Inspector

> **Source:** [The server inspector on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/the-server-inspector), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Start the MCP Inspector against your server.
- Navigate its interface and connect to the server.
- Test individual tools with chosen inputs and verify tool interactions in sequence.
- Use the inspector as your development loop before involving CLD or a full application.

When you build an MCP server, you need a way to test it without wiring it into a full application first. A server bug and a model-behavior surprise look identical from inside a chat app — the call fails or returns something odd, and you cannot tell which side is at fault.

The Python MCP SDK includes a browser-based inspector for exactly this. It connects to your server directly, shows you what the server exposes, and lets you run tools with inputs you choose, in real time. No model, no application, no guessing. If a tool works in the inspector, your remaining problems live in your client or in how CLD uses the tool. If it fails there, the bug is in the server, and you can iterate quickly.

## Starting the Inspector

First, make sure your Python environment is activated — check your project's README for the exact command for your setup. Then run the inspector against your server file:

```bash
# If using uv (recommended)
mcp dev mcp_server.py

# If using pip, without uv
npx @modelcontextprotocol/inspector mcp run mcp_server.py
```

This starts a local development proxy and prints a URL to open in your browser — typically the inspector UI on port 6274, with its proxy listening on 6277.

## Using the Inspector Interface

One version note before you compare screens. The course pictures and video show version 1 of the inspector, but `mcp dev` now starts version 2, which needs Node.js 22.19 or later. The workflow is the same, but a few labels moved: in v2 you flip the switch on your server's card instead of clicking "Connect", the **Tools** tab lists your tools right away without a "List Tools" button, and "Run Tool" is called "Execute Tool". If your screen does not match a screenshot exactly, check your version before assuming something is broken.

Before you connect, the inspector shows the transport it will use — standard input/output for a local server file — and a disconnected status. Click "Connect" (or flip the switch in v2) and it launches your server as a subprocess and does the protocol handshake.

You will then see a navigation bar with sections for each primitive a server can expose:

- **Resources** — readable data your server publishes
- **Prompts** — reusable instruction templates
- **Tools** — the callable functions, where most of your debugging happens
- Other capability areas your server may declare

Empty sections tell you something too. Right now your document server exposes only tools, so Resources and Prompts should be empty until later lessons add them.

## Testing Your Tools

The Tools section is where you will spend most of your debugging time. Click "List Tools" (in v1; v2 shows them immediately) to see everything your server provides. You should see `read_doc_contents` and `edit_document` with the descriptions you wrote. This is your first chance to read those descriptions the way CLD will see them, apart from your code.

When you select a tool, the panel on the right shows its details and builds an input form from its schema. To test `read_doc_contents`:

1. Select the tool from the list
2. Enter a document ID, like `deposition.md`, in the `doc_id` field
3. Click "Run Tool" (or "Execute Tool" in v2)
4. Check the results panel for success and the document's text

Then test the failure path on purpose. Enter an ID that does not exist and confirm you get the descriptive error you raised — not a crash, and not an empty success. Tool errors are part of the interface CLD consumes, so they deserve the same check as the happy path.

## Testing Tool Interactions

Testing one tool at a time proves each function works. Testing them in sequence proves the server behaves as a system. The natural sequence here is:

1. Run `read_doc_contents` on a document and note its opening text.
2. Run `edit_document` on the same ID, replacing a distinctive word or phrase — for example, changing the opening word of `deposition.md`.
3. Run `read_doc_contents` again with the same document ID and confirm your change is there.

Because the documents live in the server process's memory, this also shows you state: edits persist across calls within one server session and vanish when the server restarts. If the second read does not show your edit, the likely suspects are an exact-match failure on the old string, whitespace included, or the inspector having restarted the server between calls.

## Development Workflow

The inspector gives you a tight development loop:

- Make changes to your MCP server code
- Restart or reconnect in the inspector
- Test individual tools with representative and edge-case inputs
- Verify tool interactions and error paths work as expected
- Debug issues without needing a full application setup
- Only then connect the server to CLD through your client

Catching a schema mistake, a bad description, or a broken edit here takes seconds. Catching it through a chatbot — where the model may compensate, retry, or paper over the failure in its reply — can take far longer and mislead you about where the problem is.

This browser-based testing environment is essential for MCP server development. Treat "works in the inspector" as your definition of done for each server change in this section, and you will catch issues early, before integrating with CLD or any other application.

## Key takeaways

- The MCP Inspector is a browser test client for your server: connect, list primitives, invoke tools with chosen inputs.
- Start it with `mcp dev mcp_server.py` (uv) or the `npx` equivalent; mind the v1/v2 label differences and Node version requirement.
- Test happy paths, error paths, and tool sequences (edit then re-read) to verify state behavior.
- Debug the server in isolation first; integrate with CLD only after the inspector passes.

---

[← Previous: Defining tools with MCP](../52-defining-tools-with-mcp/README.md) · [Module index](../../README.md) · [Next: Implementing a client →](../54-implementing-a-client/README.md)
