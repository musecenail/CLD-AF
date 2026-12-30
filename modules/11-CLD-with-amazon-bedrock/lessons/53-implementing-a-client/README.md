# Lesson 53: Implementing a client

**Source:** [Implementing a client — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/implementing-a-client)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example code. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- The two-layer client architecture: your wrapper class around the SDK's client session
- Why the wrapper exists — resource cleanup and a simpler interface for application code
- The two core operations, `list_tools` and `call_tool`
- Testing the client standalone, then end to end with CLD
- The schema-format mismatch between MCP tool definitions and what Bedrock expects, and where the conversion lives

## Client architecture

With the server verified in the inspector, this lesson builds the other side. Recall the caveat from the project setup: real projects normally implement a client *or* a server. This project builds both so the interaction is visible, and the client is the piece your application would contain in the common case of consuming someone else's server.

The client code has two layers:

- **The client session**, provided by the MCP Python SDK, is the actual connection to the server. It speaks the protocol, correlates requests with responses, and exposes typed methods. It also holds resources — a subprocess and its pipes, in the stdio case — that must be cleaned up carefully when your program exits, or you leak processes.
- **Your wrapper class** (conventionally in `mcp_client.py`) owns the session's lifecycle and presents a small, application-friendly interface. Application code talks to the wrapper; the wrapper talks to the session. Cleanup happens automatically when the wrapper is used as an async context manager, which removes a whole category of shutdown bugs.

## Where the client sits in the flow

In the end-to-end sequence from the MCP clients lesson, the CLI touches the client at exactly two moments:

1. **Discovery** — before calling CLD, fetch the tool list so the definitions can be included in the request.
2. **Execution** — when CLD's response contains a tool-use request, run that tool through the client and feed the result back.

Everything else in the loop — message assembly, the Bedrock call, rendering — is ordinary application code that never sees the protocol.

## The two core functions

Both operations are thin asynchronous wrappers over session methods. Listing tools unwraps the result object to just the tool definitions:

```python
from mcp import types


class DocumentClient:
    """Application-facing wrapper around an MCP client session."""

    def __init__(self, session):
        self._session = session

    async def list_tools(self) -> list[types.Tool]:
        result = await self._session.list_tools()
        return result.tools

    async def call_tool(
        self, tool_name: str, tool_input: dict
    ) -> types.CallToolResult:
        return await self._session.call_tool(tool_name, tool_input)
```

That brevity is the point. The session handles serialization, transport, and response matching; your wrapper contributes lifecycle management and a stable interface the rest of the application can depend on. Later lessons add parallel wrapper methods for resources and prompts, following the same pattern.

## Testing the client on its own

Before involving CLD, verify the client in isolation. The client module carries a small test harness under its `__main__` guard, so running it directly connects to the server and prints what discovery returns:

```bash
uv run mcp_client.py
```

You should see the two tool definitions from the previous lessons — names, descriptions, and input schemas. Reading that output is worthwhile: it is exactly what your application will hand to CLD (after conversion, below), so vague descriptions or missing parameter docs are visible here, cheaply, instead of manifesting as strange model behavior later. If the connection fails, the problem is in process launch or transport configuration, not in your chat logic — the same isolation benefit the inspector gave you on the server side.

## The schema conversion gotcha

One mismatch needs handling: **MCP's tool definition format is not identical to the tool format Bedrock expects.** The concepts line up — name, description, JSON-schema input — but field names and nesting differ slightly between the MCP specification and the Bedrock Converse/InvokeModel tool configuration. Passing MCP definitions through untouched produces API validation errors.

The project already contains the translation: a `to_bedrock_tools` helper (in `core/bedrock.py`) converts each MCP tool definition into Bedrock's shape. The general lesson transfers beyond this codebase: whenever you bridge two specifications, expect a conversion layer, keep it in one place, and test it against real definitions from discovery rather than hand-written fixtures. Your application flow becomes: `list_tools()` → convert → include in the Bedrock request → on tool use, `call_tool(name, input)` with the arguments CLD produced.

## End-to-end test with CLD

With server, client, and conversion in place, run the full application and ask about a document:

```bash
uv run main.py
```

> What is the contents of the report.pdf document?

The expected sequence: the CLI fetches tools through the client, converts and sends them with your question to CLD on Bedrock; CLD decides to call the document-reading tool; the client executes it against the MCP server; the contents return as a tool result; CLD answers with the document's substance. If you instrument or log each hop the first time, you will see the abstract sequence diagram from two lessons ago happen literally — which is the moment the architecture stops being a diagram.

## Key takeaways

- The client is two layers: the SDK session (protocol and connection) wrapped by your class (lifecycle and a clean interface).
- Application code needs the client at two moments: tool discovery before the model call, tool execution after it.
- `list_tools` and `call_tool` are thin async wrappers; the session does the heavy lifting.
- Test the client standalone (`uv run mcp_client.py`) before testing through CLD.
- MCP tool schemas need conversion before Bedrock accepts them; the project's `to_bedrock_tools` helper does this in one place.

---

**Previous:** [Lesson 52: The server inspector](../52-the-server-inspector/README.md) · **Next:** [Lesson 54: Defining resources](../54-defining-resources/README.md) · [Back to module overview](../../README.md)
