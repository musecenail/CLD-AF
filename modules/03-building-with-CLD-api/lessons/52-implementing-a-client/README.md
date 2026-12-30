# Implementing a Client

> **Source:** [Implementing a client on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/implementing-a-client) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain the two-part client architecture: your wrapper class and the SDK's client session.
- Implement `list_tools()` and `call_tool()` on the wrapper.
- Test the client standalone before integrating it into the chatbot.
- Trace the full loop from a user's document question to CLD's answer.

## Two pieces: wrapper and session

With the server verified in the inspector, this lesson builds the other side. The client code has two components with distinct jobs:

- The **client session**, provided by the MCP Python SDK, is the actual connection to the server. It knows how to send protocol messages — list tools, call a tool, and later read resources and fetch prompts — over the chosen transport.
- Your **MCP client class** is a thin wrapper you write around that session. Its purpose is ergonomics and lifecycle: it exposes simple methods your application can call, and it handles setup and cleanup of the underlying connection and server subprocess so the rest of your code never has to.

The cleanup point deserves emphasis. A session holds real resources — a subprocess, pipes, protocol state — that must be released when you are done. Wrapping it in a class used as an async context manager (`async with ... as client:`) guarantees that teardown happens even if something raises mid-conversation. This is the same reason you use context managers for files and network connections: resource management should be structural, not something every call site must remember.

As noted in the setup lesson, building both client and server is a teaching choice. In production you would typically write a client to consume existing servers, or a server for others to consume. The wrapper pattern, though, is exactly what a production client looks like.

## What the application needs from the client

Recall the flow from the clients lesson: your chatbot needs precisely two capabilities from the MCP layer. Before calling CLD, it must **get the list of available tools** so it can offer them in the request. After CLD responds with a tool request, it must **execute that tool** and return the result. Everything else — conversation state, prompting, display — is application logic that does not involve the server. So the wrapper's first job is two methods.

## Listing tools

`list_tools()` delegates to the session and unwraps the result:

```python
async def list_tools(self) -> list[types.Tool]:
    result = await self.session().list_tools()
    return result.tools
```

The session sends the `ListToolsRequest` and returns a result object; your wrapper returns just the list of tool definitions. Those definitions carry the names, descriptions, and input schemas the server published — precisely what your application will pass along to CLD. Note the method is `async`: protocol communication is I/O, and the SDK is built on asyncio, so client methods are coroutines your application awaits.

## Calling a tool

`call_tool()` takes the tool name and argument dictionary — which, in the real flow, come directly from CLD's tool-use request — and forwards them:

```python
async def call_tool(
    self, tool_name: str, tool_input: dict
) -> types.CallToolResult | None:
    return await self.session().call_tool(tool_name, tool_input)
```

The wrapper does no interpretation here. It does not validate that the tool exists or that the arguments are sensible; the server and its Pydantic validation own that, and errors come back as results CLD can react to. Keeping the wrapper this thin is deliberate: it is a transport adapter, not a policy layer. (If you later need logging, retries, or permission checks around tool execution, this method is the natural seam to add them — one place, applied uniformly to every call.)

## Test the client on its own first

Before wiring the client into the chatbot, exercise it directly. The client file includes a small test harness at the bottom; point it at one of your new methods and print the output:

```python
async with MCPClient(command="uv", args=["run", "mcp_server.py"]) as client:
    tools = await client.list_tools()
    for tool in tools:
        print(tool.name, "-", tool.description)
```

The constructor takes the command that launches the server — here, uv running `mcp_server.py` — which is the stdio transport in action: your client spawns the server as a subprocess and talks through its standard streams. Success looks like your two tool definitions printed back, `read_doc_contents` and `edit_document`, with their descriptions. That single test proves the subprocess launches, the protocol handshake completes, and discovery works — three failure modes eliminated before CLD enters the picture. It is the same isolate-then-compose discipline as the inspector lesson, applied to the client layer.

## The complete loop in the chatbot

Now integrate and run the main application. Ask about a document — for example, what `report.pdf` contains — and the full circuit from the clients lesson executes for real:

1. Your code asks the client for the tool list.
2. The tools go to CLD along with your question.
3. CLD decides it needs the document and requests `read_doc_contents` with the right ID.
4. Your code passes that request through the client's `call_tool()`; the server reads its in-memory store and returns the text.
5. The result goes back to CLD, which answers using the actual document content — in the project's sample data, the report about the condenser tower.

Contrast this with the setup lesson, where the same question could only draw on the model's imagination. The answer is now grounded in data fetched through the protocol, and you can verify the grounding because you know what the document says. That before/after difference is the clearest possible confirmation that the integration works.

## Key takeaways

- The client is two pieces: the SDK's session (the real connection) wrapped by your class (ergonomics plus guaranteed cleanup via async context manager).
- `list_tools()` fetches tool definitions to offer CLD; `call_tool()` forwards CLD's chosen tool and arguments to the server — both thin delegations to the session.
- The client launches the server as a subprocess (`uv run mcp_server.py`) and speaks over stdio.
- Test the client standalone first; seeing your tool definitions printed proves launch, handshake, and discovery before integration.
- In the full loop, CLD decides, your app orchestrates, the client communicates, and the server executes — answers become grounded in fetched data.

---

**Previous:** [Lesson 51: The server inspector](../51-the-server-inspector/README.md) · **Next:** [Lesson 53: Defining resources](../53-defining-resources/README.md) · [Back to module overview](../../README.md)
