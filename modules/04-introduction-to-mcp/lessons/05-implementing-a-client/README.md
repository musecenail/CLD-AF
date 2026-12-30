# Lesson 5: Implementing a client

> **Source:** [Implementing a client — Introduction to Model Context Protocol, CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol/implementing-a-client). These are original study notes written to mirror the lesson, with equivalent code written from scratch; they are not Anthropic's lesson text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Explain the two components on the client side: your wrapper class and the SDK's client session.
- Say why the session needs careful resource management and how the wrapper handles cleanup.
- Implement `list_tools()` and `call_tool()` on the wrapper.
- Test the client standalone, then run the full application end to end.
- Trace where the client is used in the application flow: tool discovery and tool execution.

So far you've built the server side. In this lesson you'll implement the client that lives inside your application, so your chatbot can discover and call the tools you defined.

Here's a framing worth keeping first. In most real projects you implement one side of MCP, not both. Either you're building an application that consumes capabilities, so you write a client and connect to servers other people maintain; or you're exposing a system's capabilities, so you write a server and other people's clients connect to it.

This course builds both in one project purely so you can see how the halves fit together — the CLI chatbot contains the client, and `mcp_server.py` is the server it connects to. The skills overlap, since you need to understand the protocol either way, but the deliverable is usually one side, and the other side is somebody else's maintained code.

## Understanding the Client Architecture

The client side of the project has two layers, and confusing them is the main source of early bewilderment.

**The client session** is provided by the MCP Python SDK. It is the actual connection to the server: it speaks the protocol, sends requests, and returns typed results. You don't write this; you use it.

**Your `MCPClient` class** is a thin wrapper you author around the session. Its job is ergonomics and lifecycle: present a small, convenient API to the rest of your application, and make sure the connection is cleaned up properly when you're done.

Why wrap at all? Because a session is a resource. Behind it sits a running server subprocess and open streams. If you never close them, you leak processes and hang on exit.

Resource management like that is exactly the kind of detail that should be handled once, in one place, rather than remembered at every call site. So the wrapper is designed to be used as an async context manager: entering it establishes the connection, exiting it tears everything down, even if an exception intervenes. The rest of your application then just says, "inside this block, I have a client."

The wrapper also gives you a seam for growth. Later lessons add resource and prompt operations. They land as additional methods on this class, and the application code that consumes them stays clean.

## How the Client Fits Into Our Application

Recall the twelve-step flow from Lesson 2. Your CLI application touches the client at exactly two points:

1. **Discovery** — before sending a question to CLD, the application asks the client for the list of available tools, so those definitions can accompany the request.
2. **Execution** — when CLD responds with a tool call, the application asks the client to execute that tool on the server, then returns the result to CLD.

Everything else — the conversation loop, rendering output, handling user input — is ordinary application code. The client's surface area is deliberately small, which is why two methods are enough to get the whole system working.

Let's implement them.

## Implementing Core Client Functions

Open `mcp_client.py` in the project. The wrapper class skeleton, including session management, is provided. Your job is to fill in the operations.

### List Tools

The first operation is tool discovery:

```python
async def list_tools(self) -> list[types.Tool]:
    response = await self.session().list_tools()
    return response.tools
```

Here are three things to notice.

It is `async`, because talking to a server is I/O and the SDK is asynchronous throughout. Your application code that calls this must `await` it.

It delegates to the session's own `list_tools()` method, which performs the `ListToolsRequest`/`ListToolsResult` exchange from Lesson 2.

And it unwraps the result, returning just the list of `Tool` objects — each carrying the name, description, and input schema your server advertised — rather than making callers dig through the response envelope. That unwrapping is the wrapper earning its keep: application code gets exactly what it needs to hand to CLD.

### Call Tool

The second operation executes a tool:

```python
async def call_tool(
    self, tool_name: str, tool_input: dict
) -> types.CallToolResult | None:
    return await self.session().call_tool(tool_name, tool_input)
```

The inputs come straight from CLD's tool-use response: the name of the tool it chose and the argument dictionary it produced. The wrapper passes both through to the session, which sends the `CallToolRequest` and awaits the `CallToolResult`.

The full result object is returned to the caller, because the application needs to relay its content back to CLD as the tool result — and also to notice if the server reported an error, such as the unknown-document error your read tool raises.

Notice the symmetry. Discovery returns definitions; execution consumes a name plus arguments and returns a result. Those two shapes are the entire contract between your application and any MCP server, which is why this client would work unchanged against a completely different server.

## Testing the Client

Before involving the full application, test the client on its own. The bottom of `mcp_client.py` contains a small test harness. Point it at one of your new methods and print what comes back:

```python
async with MCPClient(command="uv", args=["run", "mcp_server.py"]) as client:
    tools = await client.list_tools()
    for tool in tools:
        print(tool.name, "-", tool.description)
```

The constructor takes the command that launches the server — here, `uv run mcp_server.py` — because over the stdio transport the client is responsible for spawning the server subprocess and speaking to it over its standard streams. The `async with` block is the lifecycle management in action: connect on entry, clean up on exit.

Now run the file directly:

```bash
uv run mcp_client.py
```

You should see your tool definitions printed, descriptions and input schemas included. Read that output critically — it is precisely what CLD will be shown. If a description is vague here, it will be vague to the model, and now is the cheapest time to fix it.

If the command hangs or errors, the usual suspects are the server failing to start — test it in the Inspector first, per Lesson 4 — or an environment problem with the launch command.

## Putting It All Together

With both methods implemented and verified, run the complete application:

```bash
uv run main.py
```

Ask it something that requires a document. For example: "What is the contents of the report.pdf document?"

Behind the scenes, the flow from Lesson 2 executes for real:

1. The application uses the client to fetch the available tools.
2. It sends your question and those tool definitions to CLD.
3. CLD decides to call the document-reading tool with the appropriate ID.
4. The application uses the client to execute that call on the server.
5. The result returns to CLD, which composes the answer you see.

Try a follow-up that requires the edit tool, and watch the same loop run again with a different tool. Then try asking about a document that doesn't exist, and observe how the server's error propagates back through the client to CLD, which should explain the problem rather than invent contents.

## Key takeaways

- Real projects usually implement a client *or* a server; this course builds both to show the fit.
- The SDK's client session is the real connection; your `MCPClient` wrapper provides a convenient API and guarantees cleanup via async context management.
- The application uses the client at two points: listing tools for CLD, and executing the tools CLD requests.
- `list_tools()` unwraps the session result into a list of `Tool` objects; `call_tool(name, input)` forwards CLD's choice and returns the `CallToolResult`.
- Test the client standalone (`uv run mcp_client.py`) before running the full app (`uv run main.py`), and read the printed tool definitions as CLD will see them.

---

**Previous:** [Lesson 4: The server inspector](../04-the-server-inspector/README.md) · **Next:** [Lesson 6: Defining resources](../06-defining-resources/README.md) · [Module overview](../../README.md)
