# Implementing a Client

> **Source:** [Implementing a client on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/implementing-a-client) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain the two-part client architecture: your wrapper class and the SDK's client session.
- Implement `list_tools()` and `call_tool()` on the wrapper.
- Test the client standalone before integrating it into the chatbot.
- Trace the full loop from a user's document question to CLD's answer.

Now that your MCP server is working — you've verified it in the inspector — it's time for you to build the other side. The client is what lets your application talk to that server and reach everything it offers, so in this lesson you'll write the code your chatbot will use to list tools and run them.

## Understanding the Client Architecture

As you heard in the setup lesson, in most real-world projects you'll implement an MCP client *or* an MCP server, not both: you write a client to consume servers that already exist, or a server for others to consume. You're building both here purely so you can see how the two sides work together — though the wrapper pattern you're about to write is exactly what a production client looks like.

Your client code has two main components, each with a distinct job:

- **MCP Client** — a custom class you create to make using the session easier. It exposes simple methods your application can call, and it handles setup and cleanup of the underlying connection and server subprocess so the rest of your code never has to.
- **Client Session** — the actual connection to the server, provided by the MCP Python SDK. It knows how to send protocol messages — list tools, call a tool, and later read resources and fetch prompts — over your chosen transport.

The cleanup point deserves your attention. A session holds real resources — a subprocess, pipes, protocol state — that have to be released when you're done with it. That's why you wrap it in your custom class and use that class as an async context manager (`async with ... as client:`): teardown then happens automatically, even if something raises mid-conversation. It's the same reason you use context managers for files and network connections — resource management should be structural, not something every call site has to remember.

## How the Client Fits Into Our Application

Remember the application flow from the clients lesson? Your CLI code needs exactly two things from the MCP server:

1. Get a list of available tools to send to CLD, before you make the request.
2. Execute a tool when CLD requests one, after it responds.

Everything else — conversation state, prompting, display — is application logic that doesn't involve the server. So your client will provide those two capabilities through simple method calls your application code can use, and that's the whole job for now.

## Implementing the Core Methods

You'll implement two methods on your client class: `list_tools()` and `call_tool()`. Both are thin delegations to the session, and both are `async` — protocol communication is I/O, and the SDK is built on asyncio, so these are coroutines your application awaits.

### List Tools Method

This method gets all the available tools from the server and unwraps the result for you:

```python
async def list_tools(self) -> list[types.Tool]:
    result = await self.session().list_tools()
    return result.tools
```

It's straightforward: you reach your session — the connection to the server — call its built-in `list_tools()`, and return just the list of tool definitions from the result. Those definitions carry the names, descriptions, and input schemas your server published, which is precisely what your application will pass along to CLD.

### Call Tool Method

This method executes a specific tool on the server:

```python
async def call_tool(
    self, tool_name: str, tool_input: dict
) -> types.CallToolResult | None:
    return await self.session().call_tool(tool_name, tool_input)
```

You pass the tool name and input parameters — which, in the real flow, come directly from CLD's tool-use request — straight through to the server and return whatever comes back. Notice that your wrapper does no interpretation here: it doesn't validate that the tool exists or that the arguments are sensible, because the server and its Pydantic validation own that, and errors return as results CLD can react to. Keeping the wrapper this thin is deliberate — it's a transport adapter, not a policy layer. If you later need logging, retries, or permission checks around tool execution, this method is the natural seam to add them: one place, applied uniformly to every call.

## Testing the Client

Before you wire the client into the chatbot, exercise it on its own. The client file includes a small testing harness at the bottom; point it at one of your new methods and print the result:

```python
async with MCPClient(command="uv", args=["run", "mcp_server.py"]) as client:
    tools = await client.list_tools()
    for tool in tools:
        print(tool.name, "-", tool.description)
```

The constructor takes the command that launches the server — here, uv running `mcp_server.py` — which is the stdio transport in action: your client spawns the server as a subprocess and talks through its standard streams. When you run this test, you should see your tool definitions printed back, `read_doc_contents` and `edit_document`, descriptions included. That single check proves three things at once: the subprocess launches, the protocol handshake completes, and discovery works — three failure modes eliminated before CLD enters the picture. It's the same isolate-then-compose discipline as the inspector lesson, applied to the client layer.

## Putting It All Together

Now that your client can list tools and call them, you can test the complete flow. Run your main application and ask CLD about a document — let's say, "What is the contents of the report.pdf document?" Here's the circuit you'll watch execute:

1. Your code uses the client to get the available tools.
2. Those tools go to CLD along with your question.
3. CLD decides it needs the document and requests `read_doc_contents` with the right ID.
4. Your code passes that request through the client's `call_tool()`; the server reads its in-memory store and returns the text.
5. The result goes back to CLD, which answers using the actual document content — in the project's sample data, the report about the 20m condenser tower.

Contrast that with the setup lesson, where the same question could only draw on the model's imagination. Your answer is now grounded in data fetched through the protocol, and you can verify the grounding because you know what the document says. That before/after difference is the clearest possible confirmation that your integration works.

That's the client's role in one line: it acts as the bridge between your application logic and the MCP server, so you can reach server functionality without worrying about the underlying connection details. CLD decides, your app orchestrates, the client communicates, and the server executes.

## Key takeaways

- The client is two pieces: the SDK's session (the real connection) wrapped by your class (ergonomics plus guaranteed cleanup via async context manager).
- `list_tools()` fetches tool definitions to offer CLD; `call_tool()` forwards CLD's chosen tool and arguments to the server — both thin delegations to the session.
- The client launches the server as a subprocess (`uv run mcp_server.py`) and speaks over stdio.
- Test the client standalone first; seeing your tool definitions printed proves launch, handshake, and discovery before integration.
- In the full loop, CLD decides, your app orchestrates, the client communicates, and the server executes — answers become grounded in fetched data.

---

**Previous:** [Lesson 51: The server inspector](../51-the-server-inspector/README.md) · **Next:** [Lesson 53: Defining resources](../53-defining-resources/README.md) · [Back to module overview](../../README.md)
