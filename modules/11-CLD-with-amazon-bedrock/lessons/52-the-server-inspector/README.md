# Lesson 52: The server inspector

**Source:** [The server inspector — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/the-server-inspector)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- Why you want a way to test an MCP server without a full application attached
- Starting the browser-based inspector that ships with the MCP tooling
- Testing the read and edit tools interactively, including verifying an edit by reading back
- Version differences in the inspector interface to watch for
- The development loop the inspector enables

When building MCP servers, you need a way to test your functionality without connecting to a full application. Your document server now has two tools, but nothing to call them with — and wiring it into the CLI chatbot just to find out whether the read tool works would mix two debugging problems together: is the server wrong, or is the client wrong? The Python MCP SDK includes a built-in browser-based inspector that lets you debug and test your server in real-time. It acts as a minimal MCP client, so you get ground truth about the server in isolation, before any model is involved.

## Starting the Inspector

First, make sure your Python environment is activated (check your project's README for the exact command). Then run the inspector with:

```bash
# If using uv (recommended)
mcp dev mcp_server.py

# If using pip, without uv
npx @modelcontextprotocol/inspector mcp run mcp_server.py
```

This starts a development server and gives you a local URL (typically on port 6277) to access the inspector in your browser.

## Using the Inspector Interface

The pictures in the course and the video show version 1 of the inspector, but `mcp dev` now starts version 2, which needs Node.js 22.19 or later. In version 2, you turn on the switch on your server's card instead of clicking "Connect", the **Tools** tab lists your tools without a "List Tools" button, and "Run Tool" is called "Execute Tool". The differences are cosmetic, but worth knowing so you aren't hunting for buttons that moved.

When you first open the inspector, you'll see a "Connect" button on the left side (or the switch, in v2). Click this to start your MCP server and load your tools. The inspector launches the server as a subprocess over stdio, performs the protocol handshake, and discovers what the server offers.

## Testing Your Tools

Once connected, look for a navigation bar with sections like Resources, Prompts, and Tools. Click on the Tools section to see your available tools. At this point in the project only Tools has anything in it: the read and edit tools from the previous lesson.

Click "List Tools" to see all the tools your server provides (in v2 they're already listed). When you select a specific tool, the right panel updates to show a form where you can test that tool — one field per parameter, labeled with the descriptions you wrote in `Field(...)`. This is also your first chance to see the generated schema as a consumer sees it; if a field label is confusing to you, it will be confusing to the model.

## Running Tool Tests

For example, to test a document reading tool:

- Select the `read_doc_contents` tool
- Enter a document ID (like "deposition.md")
- Click "Run Tool"

The inspector will execute your tool and show the results, including success status and any returned data.

Then test the failure path deliberately: enter an ID that doesn't exist and confirm you get the error you raised, with your message intact. Both directions matter — the model will eventually send a bad ID, and you want that to arrive as a recoverable tool error, not a crash.

## Testing Document Editing

You can also test more complex tools like document editing:

- Switch to the `edit_document` tool
- Fill in the document ID, old text to replace, and new text
- Run the tool to see if it succeeds
- Use the read tool again to verify the changes were applied

That last step is the important one. Because the store is in-memory inside the server process, the edit persists across calls for as long as the inspector keeps that server running, so read-after-write is a genuine end-to-end check of state mutation through the protocol. It's also worth probing the exact-match contract: submit an `old_text` with slightly different whitespace and watch it fail, confirming the behavior your schema description promises.

## Development Workflow

The inspector shows a history of your tool calls on the left side, making it easy to track what you've tested and repeat previous operations. This creates an efficient development loop where you can:

- Make changes to your server code
- Restart the inspector (which restarts the server subprocess with the new code)
- Test your tools immediately, re-running earlier tests from history
- Verify the results, including error cases

This loop is fast because it removes the model, the CLI, and Bedrock from the equation. This inspector tool becomes essential as you build more complex MCP servers. It eliminates the need to wire up your server to a full application just to test basic functionality, making development much faster and more reliable — and when something later misbehaves in the full chatbot, you'll already know whether the server is innocent.

## Key takeaways

- The inspector is a browser-based MCP client for testing a server in isolation, before any application or model is attached.
- Launch it with `mcp dev mcp_server.py` (uv) or via `npx @modelcontextprotocol/inspector` (pip); it serves locally, typically on port 6277.
- Inspector v2 (current `mcp dev`, needs Node.js 22.19+) changes the connect control, removes the "List Tools" step, and renames "Run Tool" to "Execute Tool."
- Test success and failure paths, and verify edits by reading the document back.
- The call history makes edit → restart → retest a tight loop.

---

**Previous:** [Lesson 51: Defining tools with MCP](../51-defining-tools-with-mcp/README.md) · **Next:** [Lesson 53: Implementing a client](../53-implementing-a-client/README.md) · [Back to module overview](../../README.md)
