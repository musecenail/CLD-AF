# Lesson 54: Implementing a Client

> **Source:** [Implementing a client on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/implementing-a-client), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain the two layers of the client side: your wrapper class and the SDK's client session.
- Implement `list_tools` and `call_tool` on top of the session.
- Test the client standalone, then verify the full chatbot flow end to end.

## Where the client sits

With the document server working and verified in the inspector, this lesson builds the other side: the client inside the chatbot application. Recall the architecture note from project setup — real projects usually implement a client *or* a server. Here you build both so the interaction is fully visible, but keep the boundary clean in your head: the client code knows nothing about documents, and the server knows nothing about users or CLD.

The client side has two layers:

- **The client session**, provided by the MCP Python SDK, is the actual connection to the server. It speaks the protocol: handshakes, `ListToolsRequest`, `CallToolRequest`, and their results. It also holds resources — a subprocess, streams — that must be cleaned up when you are done.
- **Your wrapper class** (the project's `MCPClient`) owns that session's lifecycle and exposes a small, convenient API to the rest of your application. Connection setup and teardown happen in one place, typically through an async context manager, so application code never juggles raw session objects or forgets cleanup.

This wrapper pattern is worth adopting generally: the SDK session is a low-level connection object, and your application deserves an interface expressed in its own terms.

## The two operations your application needs

Look at the chatbot's flow and exactly two client interactions appear: before calling CLD, the application needs the tool list to offer; when CLD requests a tool, the application needs to execute it. Those map directly onto two wrapper methods.

### Listing tools

```python
async def list_tools(self):
    result = await self.session().list_tools()
    return result.tools
```

The session sends the list request and returns a result object; the wrapper unwraps and returns just the tools — each with its name, description, and input schema, ready to pass to CLD. Everything is `async` because protocol communication is I/O: your application should not block while a server responds.

### Calling a tool

```python
async def call_tool(self, tool_name: str, tool_input: dict):
    return await self.session().call_tool(tool_name, tool_input)
```

The tool name and argument dictionary come from CLD's tool-use request, essentially unchanged. The wrapper forwards them and returns the full result, including any error state, for the application to feed back into the conversation. Notice how thin both methods are — that is the point. The SDK session does the protocol work; the wrapper exists for lifecycle management and a clean application-facing API, not to re-implement anything.

## Testing the client on its own

Before wiring the client into the chatbot, test it directly. The client module includes a small harness that connects to the server, lists tools, and prints them:

```python
async with MCPClient(command="uv", args=["run", "mcp_server.py"]) as client:
    tools = await client.list_tools()
    for tool in tools:
        print(tool.name, "-", tool.description)
```

Two details in this snippet generalize. First, the client launches the server as a subprocess — `uv run mcp_server.py` — and talks to it over stdio, the local transport from the clients lesson. The command and arguments are configuration, which is what makes swapping in a different server (or a different transport) a small change. Second, the `async with` block guarantees cleanup: exiting it closes the session and terminates the server subprocess, even if an exception occurs inside.

Running the harness should print `read_doc_contents` and `edit_document` with their descriptions and schemas. If it does, you have proven the client/server pair in isolation — the same discipline as testing the server in the inspector before building the client.

## End-to-end verification

Now run the full application and ask about a document, for example what a particular report contains. The complete chain should fire:

1. The application lists tools through the client and sends them to CLD with your question.
2. CLD decides it needs the document and requests `read_doc_contents` with the document's ID.
3. The application passes that request through the client's `call_tool`.
4. The server returns the contents.
5. The application sends the result back to CLD, which answers using the document's actual text.

If the answer reflects the document, every layer works: model, orchestration loop, client wrapper, session, transport, server, and tool. When something fails, debug by layer using the isolation tests you already have — inspector for the server, harness for the client — before suspecting the model.

## Design notes

- **Keep the wrapper thin.** Resist adding document-specific logic to the client; it should work unchanged against any MCP server.
- **One wrapper per server.** Multiple servers mean multiple client instances, each with its own lifecycle and credentials.
- **Surface errors, don't swallow them.** Tool results that represent errors belong in the conversation where CLD can react, not hidden in a log.
- **Mind the async boundary.** All client calls are coroutines; forgetting an `await` is the classic bug and produces confusing empty results.

## Key takeaways

- The client side pairs the SDK's session (protocol and connection) with your wrapper class (lifecycle and a clean API).
- `list_tools` and `call_tool` are the two operations the chatbot needs, and both are thin delegations to the session.
- Test the client standalone with a harness before integrating; use `async with` so cleanup is automatic.
- End-to-end success — CLD answering from real document contents — validates every layer of the architecture.

---

[← Previous: The server inspector](../53-the-server-inspector/README.md) · [Module index](../../README.md) · [Next: Defining resources →](../55-defining-resources/README.md)
