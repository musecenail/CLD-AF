# Lesson 54: Implementing a Client

> **Source:** [Implementing a client on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/implementing-a-client), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain the two layers of the client side: your wrapper class and the SDK's client session.
- Implement `list_tools` and `call_tool` on top of the session.
- Test the client standalone, then verify the full chatbot flow end to end.

Now that your MCP server is working and verified in the inspector, it's time to build the client side. The client is what lets your application talk to the MCP server and use what it offers.

## Understanding the Client Architecture

Before you look at code, keep the architecture note from project setup in mind. Normally you would implement either an MCP client or an MCP server, not both. You are building both in this project just so you can see how they work together — but keep the boundary clean in your head. The client code knows nothing about documents, and the server knows nothing about users or CLD.

The client side has two main components:

- **MCP Client** — a custom class you create (the project's `MCPClient`) to make using the session easier
- **Client Session** — the actual connection to the server, provided by the MCP Python SDK

The session is the low-level piece. It speaks the protocol — handshakes, `ListToolsRequest`, `CallToolRequest`, and their results — and it holds resources like a subprocess and streams that need cleaning up when you are done.

That cleanup is why you wrap the session in your own class. Your wrapper owns its lifecycle and handles setup and teardown in one place, typically through an async context manager, so your application never juggles raw session objects or forgets cleanup.

## How the Client Fits Into Our Application

Remember your application flow? Your CLI code needs to interact with CLD in two key ways. Before calling CLD, it needs the list of tools to offer. And when CLD requests a tool, it needs to execute that tool.

The client enables both interactions by exposing the server's functionality to your codebase. Look at the flow and exactly those two client interactions appear, which is why you only need to build two methods.

## Implementing Core Client Functions

You need to implement two essential functions: `list_tools` and `call_tool`.

### List Tools Function

This function gets all the available tools from the server:

```python
async def list_tools(self) -> list[types.Tool]:
    result = await self.session().list_tools()
    return result.tools
```

It's straightforward. You access your session — the connection to the MCP server — call its built-in `list_tools`, and return the tools from the result. The wrapper unwraps the result object so your application just gets the tools, each with its name, description, and input schema, ready to pass to CLD.

Everything here is `async` because protocol communication is I/O. Your application should not block while a server responds — and forgetting an `await` is the classic bug, producing confusing empty results.

### Call Tool Function

This function executes a specific tool on the server:

```python
async def call_tool(
    self, tool_name: str, tool_input: dict
) -> types.CallToolResult | None:
    return await self.session().call_tool(tool_name, tool_input)
```

You pass the tool name and input parameters — which come from CLD's tool use request, essentially unchanged — to the server, and return the result. Return the full result, including any error state, so your application can feed it back into the conversation where CLD can react, rather than hiding it in a log.

Notice how thin both methods are. That is the point. The SDK session does the protocol work; your wrapper exists for lifecycle management and a clean application-facing API, not to re-implement anything. Resist adding document-specific logic to it, too — a good client works unchanged against any MCP server. And if you connect to multiple servers, you create one client instance per server, each with its own lifecycle and credentials.

## Testing the Client

Before you wire the client into the chatbot, verify it on its own. The client file includes a small testing harness that connects to the MCP server and runs commands against it. Have it call `list_tools()` and print the result:

```python
async with MCPClient(
    command="uv", args=["run", "mcp_server.py"]
) as client:
    result = await client.list_tools()
    print(result)
```

Two details in this snippet generalize. First, the client launches the server as a subprocess — `uv run mcp_server.py` — and talks to it over stdio, the local transport from the clients lesson. The command and arguments are just configuration, which is what makes swapping in a different server, or a different transport, a small change. Second, the `async with` block guarantees cleanup: leaving it closes the session and terminates the server subprocess, even if an exception happens inside.

Running `uv run mcp_client.py` should return a list of the available tools with their descriptions and input schemas. You should see `read_doc_contents` and `edit_document`, the tools you defined on the server. If you do, you have proven the client and server pair in isolation — the same discipline as testing the server in the inspector before building the client.

## End-to-End Testing

Now that both the client and server are working, test the complete flow. Run your main application and ask CLD something like "What is the contents of the report.pdf document?" That should:

1. Send the list of available tools to CLD, along with your question
2. CLD decides to use the `read_doc_contents` tool, with the document's ID
3. Your client calls the tool on the server through `call_tool`
4. The server returns the document contents
5. Your application sends the result back, and CLD responds using the document's actual text

If the answer reflects the document, every layer works: model, orchestration loop, client wrapper, session, transport, server, and tool. When something fails, debug by layer with the isolation tests you already have — the inspector for the server, the harness for the client — before you suspect the model.

The client acts as the bridge between your application code and the MCP server. It makes server functionality easy to reach, without your code dealing with the low-level connection details directly.

## Key takeaways

- The client side pairs the SDK's session (protocol and connection) with your wrapper class (lifecycle and a clean API).
- `list_tools` and `call_tool` are the two operations the chatbot needs, and both are thin delegations to the session.
- Test the client standalone with a harness before integrating; use `async with` so cleanup is automatic.
- End-to-end success — CLD answering from real document contents — validates every layer of the architecture.

---

[← Previous: The server inspector](../53-the-server-inspector/README.md) · [Module index](../../README.md) · [Next: Defining resources →](../55-defining-resources/README.md)
