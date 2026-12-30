# Lesson 53: Implementing a client

**Source:** [Implementing a client — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/implementing-a-client)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example code. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- The two-layer client architecture: your wrapper class around the SDK's client session
- Why the wrapper exists — resource cleanup and a simpler interface for application code
- The two core operations, `list_tools` and `call_tool`
- Testing the client standalone, then end to end with CLD
- The schema-format mismatch between MCP tool definitions and what Bedrock expects, and where the conversion lives

Now that we have our MCP server working — verified in the inspector — it's time to build the client side. The client is what allows our application to communicate with the MCP server and access its functionality.

## Understanding the Client Architecture

Before diving into the code, let's clarify an important point about MCP projects. Normally, you'd implement either an MCP client or an MCP server — not both. We're building both in this project just so you can see how they work together, and the client is the piece your application would contain in the common case of consuming someone else's server.

The MCP client consists of two main components working together:

- **MCP Client** — a custom class we create to make using the session easier. It owns the session's lifecycle and presents a small, application-friendly interface; application code talks to the wrapper, and the wrapper talks to the session.
- **Client Session** — the actual connection to the server (part of the MCP Python SDK). It speaks the protocol, correlates requests with responses, and exposes typed methods.

The client session handles the low-level communication but requires careful resource cleanup when your program shuts down — it holds resources like a subprocess and its pipes, in the stdio case, that must be released or you leak processes. That's why we wrap it in our own class: to manage that cleanup automatically, typically by using the wrapper as an async context manager, which removes a whole category of shutdown bugs.

## How the Client Fits Into Our Application

Remember our application flow diagram? The client plays a crucial role in two key moments. Our CLI code uses the client to:

- Get a list of available tools to send to CLD — discovery, before the model call, because CLD can't choose a tool it hasn't been told about
- Execute tools when CLD requests them — after the model call, feeding the result back

Everything else in the loop — message assembly, the Bedrock call, rendering — is ordinary application code that never sees the protocol.

## Implementing Core Client Functions

Let's implement the two essential functions: `list_tools` and `call_tool`.

For `list_tools`, we need to connect to our session and request the available tools, unwrapping the result object to just the tool definitions:

```python
from mcp import types


class DocumentClient:
    """Application-facing wrapper around an MCP client session."""

    def __init__(self, session):
        self._session = session

    async def list_tools(self) -> list[types.Tool]:
        result = await self._session.list_tools()
        return result.tools
```

For `call_tool`, we pass the tool name and input parameters to the server:

```python
    async def call_tool(
        self, tool_name: str, tool_input: dict
    ) -> types.CallToolResult:
        return await self._session.call_tool(tool_name, tool_input)
```

That's it! The session handles all the complex communication details for us — serialization, transport, and response matching. That brevity is the point: your wrapper contributes lifecycle management and a stable interface the rest of the application can depend on. Later lessons add parallel wrapper methods for resources and prompts, following the same pattern.

## Testing the Client

The client file includes a simple test harness at the bottom. You can run it directly to verify everything works:

```bash
uv run mcp_client.py
```

This will connect to your MCP server and print out the available tools. You should see output showing your tool definitions, including names, descriptions, and input schemas — the two tools from the previous lessons. Reading that output is worthwhile: it's exactly what your application will hand to CLD (after conversion, below), so vague descriptions or missing parameter docs are visible here, cheaply, instead of manifesting as strange model behavior later. And if the connection fails, the problem is in process launch or transport configuration, not in your chat logic — the same isolation benefit the inspector gave you on the server side.

## Important Schema Differences

Here's a gotcha you need to know about: MCP tool definitions don't exactly match what CLD expects. The MCP spec has its own format for tool schemas, which is slightly different from what Bedrock requires. The concepts line up — name, description, JSON-schema input — but field names and nesting differ between the MCP specification and the Bedrock Converse/InvokeModel tool configuration, so passing MCP definitions through untouched produces API validation errors.

Don't worry — there's already code in the project that handles this conversion automatically. The `to_bedrock_tools` function in `core/bedrock.py` translates MCP tool definitions into the format CLD understands. The general lesson transfers beyond this codebase: whenever you bridge two specifications, expect a conversion layer, keep it in one place, and test it against real definitions from discovery rather than hand-written fixtures. Your application flow becomes: `list_tools()` → convert → include in the Bedrock request → on tool use, `call_tool(name, input)` with the arguments CLD produced.

## Testing with CLD

Now that both the server and client are working, you can test the complete flow. Try running your main application and asking CLD to read a document:

```bash
uv run main.py
```

Then ask: "What is the contents of the report.pdf document?"

CLD will:

1. Receive the list of available tools from your client
2. Decide to use the read_doc_contents tool
3. Your client will execute that tool on the MCP server
4. CLD will receive the document contents and respond

If you instrument or log each hop the first time, you'll see the abstract sequence diagram from two lessons ago happen literally — which is the moment the architecture stops being a diagram. The client acts as the bridge between your application code and the MCP server, making it easy to expose server functionality to CLD and other parts of your system.

## Key takeaways

- The client is two layers: the SDK session (protocol and connection) wrapped by your class (lifecycle and a clean interface).
- Application code needs the client at two moments: tool discovery before the model call, tool execution after it.
- `list_tools` and `call_tool` are thin async wrappers; the session does the heavy lifting.
- Test the client standalone (`uv run mcp_client.py`) before testing through CLD.
- MCP tool schemas need conversion before Bedrock accepts them; the project's `to_bedrock_tools` helper does this in one place.

---

**Previous:** [Lesson 52: The server inspector](../52-the-server-inspector/README.md) · **Next:** [Lesson 54: Defining resources](../54-defining-resources/README.md) · [Back to module overview](../../README.md)
