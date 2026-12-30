# Lesson 53: The Server Inspector

> **Source:** [The server inspector on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/the-server-inspector), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Start the MCP Inspector against your server.
- Navigate its interface and connect to the server.
- Test individual tools with chosen inputs and verify tool interactions in sequence.
- Use the inspector as your development loop before involving CLD or a full application.

## Why an inspector

A server bug and a model-behavior surprise look identical from inside a chat application: the tool call fails or returns something odd, and you cannot tell which side is at fault. The MCP Inspector removes the ambiguity. It is a browser-based test client that connects to your server directly, lists what it exposes, and lets you invoke tools with inputs you choose — no model, no application, no guessing. If a tool works in the inspector, remaining problems live in your client or in how CLD is using the tool; if it fails there, the bug is in the server and you can iterate quickly.

## Starting it

With your project environment active (the project README has the exact activation step for your setup), launch the inspector against your server file:

```bash
# With uv (recommended)
mcp dev mcp_server.py

# With pip, without uv
npx @modelcontextprotocol/inspector mcp run mcp_server.py
```

The command starts a local development proxy and prints a URL — typically the inspector UI on port 6274 with its proxy on 6277. Open that URL in your browser. One version note: the course screenshots show inspector version 1, while `mcp dev` now starts version 2, which requires Node.js 22.19 or later. The workflow is the same, but a few labels moved: in v2 you flip the switch on your server's card instead of clicking "Connect", the Tools tab lists tools immediately without a "List Tools" button, and "Run Tool" is labeled "Execute Tool". If your screen does not match a screenshot exactly, check which version you are running before assuming something is broken.

## The interface

Before connecting, the inspector shows the transport it will use — standard input/output for a local server file — and a disconnected status. Connect (or flip the switch in v2) and it launches your server as a subprocess and performs the protocol handshake. The navigation then offers sections for each primitive the server can expose:

- **Tools** — the callable functions, where most debugging happens.
- **Resources** — readable data the server publishes.
- **Prompts** — reusable instruction templates.
- Other capability areas the server may declare.

Empty sections are informative too: right now your document server exposes only tools, so Resources and Prompts should be empty until later lessons add them.

## Testing a tool

In the Tools section, list the tools (v1) or simply view them (v2). You should see `read_doc_contents` and `edit_document` with the descriptions you wrote — this is also your first chance to read those descriptions as CLD will see them, isolated from your code. Select `read_doc_contents` and the panel builds an input form from its schema: a single `doc_id` field. Enter a known document ID, such as `deposition.md`, run the tool, and check the result panel for success and the document's text.

Then test the failure path deliberately: enter an ID that does not exist and confirm you get the descriptive error you raised, not a crash or an empty success. Tool errors are part of the interface CLD consumes, so they deserve the same verification as happy paths.

## Testing interactions in sequence

Single-tool tests prove each function works; sequence tests prove the server behaves as a system. The natural pair here:

1. Run `read_doc_contents` on a document and note its opening text.
2. Run `edit_document` on the same ID, replacing a distinctive word or phrase.
3. Run `read_doc_contents` again and confirm the change is present.

Because the documents live in the server process's memory, this also demonstrates state: edits persist across calls within one server session and vanish when the server restarts. If step 3 does not show your edit, likely suspects are an exact-match failure on the old string (whitespace included) or the inspector having restarted the server between calls.

## The development loop

The inspector turns server development into a tight cycle:

1. Change server code.
2. Restart/reconnect in the inspector.
3. Exercise the affected tools with representative and edge-case inputs.
4. Verify interactions and error paths.
5. Only then connect the server to CLD through your client.

Catching a schema mistake, a bad description, or a broken edit here takes seconds. Catching it through a chatbot — where the model may compensate, retry, or paper over the failure in its reply — can take far longer and mislead you about where the problem is. Treat "works in the inspector" as the definition of done for each server change in this section.

## Key takeaways

- The MCP Inspector is a browser test client for your server: connect, list primitives, invoke tools with chosen inputs.
- Start it with `mcp dev mcp_server.py` (uv) or the `npx` equivalent; mind the v1/v2 label differences and Node version requirement.
- Test happy paths, error paths, and tool sequences (edit then re-read) to verify state behavior.
- Debug the server in isolation first; integrate with CLD only after the inspector passes.

---

[← Previous: Defining tools with MCP](../52-defining-tools-with-mcp/README.md) · [Module index](../../README.md) · [Next: Implementing a client →](../54-implementing-a-client/README.md)
