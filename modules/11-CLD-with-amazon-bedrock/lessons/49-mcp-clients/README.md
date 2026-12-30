# Lesson 49: MCP clients

**Source:** [MCP clients — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/mcp-clients)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- The role of the MCP client as the bridge between your application and MCP servers
- Why MCP is transport agnostic, and the transports you will actually meet
- The core request/result message pairs for discovering and calling tools
- A complete end-to-end flow, from a user's question to CLD's final answer

## The client's job

If MCP servers are where tools live, the **MCP client** is how your application reaches them. It sits inside your server (your backend application) and acts as the single access point to everything a connected MCP server provides. Your application code never speaks the protocol directly; it asks the client to list tools or run a tool, and the client handles message formatting, correlation of requests with responses, and the underlying connection.

That abstraction is the practical payoff of the protocol. Your application logic stays focused on the conversation with CLD — assembling messages, handling tool-use blocks, returning tool results — while the client absorbs everything about how the external capability is reached.

## Transport agnostic communication

MCP separates *what* is said from *how* it travels. The same messages can ride over different transports, and the client/server pair negotiates nothing about your application logic when the transport changes. The setups you will encounter:

- **Standard input/output (stdio).** The most common arrangement, especially for local development: the client launches the MCP server as a subprocess on the same machine and exchanges messages over its stdin and stdout. No ports, no network exposure, and the server's lifecycle is tied to your application.
- **HTTP-based transports.** For servers running elsewhere — a shared internal service, a provider-hosted endpoint — the client connects over the network using HTTP (in current MCP, streamable HTTP), which also makes authentication headers and deployment behind existing infrastructure natural.
- **WebSockets and other network protocols** are possible in principle; the specification's message layer does not care.

The practical consequence: a server you prototype locally over stdio can later be deployed remotely, and your client code changes only in how it connects, not in how it lists or calls tools.

## The message types that matter

The MCP specification defines a family of typed messages. For tool use, two request/result pairs carry almost everything:

| Message pair | Direction | Purpose |
|---|---|---|
| `ListToolsRequest` → `ListToolsResult` | client → server | Discover every tool the server offers, with names, descriptions, and input schemas |
| `CallToolRequest` → `CallToolResult` | client → server | Execute one named tool with concrete arguments and receive its output |

Analogous pairs exist for resources and prompts, covered in later lessons. The pattern is uniform: the client sends a typed request, the server replies with the matching result type, and the SDKs surface these as ordinary method calls such as `list_tools()` and `call_tool()`.

## The complete flow, step by step

Take the running example: a user asks your application, "What repositories do I have?" The participants are the user, your server, the MCP client inside it, a GitHub MCP server, GitHub itself, and CLD (reached here through Bedrock).

1. **The question arrives.** Your server receives the user's message. Before it can involve CLD, it needs to know which tools exist — CLD cannot choose a tool it has not been told about.
2. **Tool discovery.** Your server asks the MCP client for the tool list. The client sends a `ListToolsRequest`; the GitHub server replies with a `ListToolsResult` describing all of its tools and their schemas.
3. **First model call.** Your server sends CLD the user's question together with those tool definitions, in the same tool-use format you used for hand-written tools earlier in the course.
4. **CLD chooses a tool.** Rather than answering from memory, CLD responds with a tool-use request naming the appropriate repository-listing tool and its arguments.
5. **Delegation.** Your server does not execute the tool — execution now belongs to the MCP server. It hands the tool name and CLD's arguments to the MCP client.
6. **Tool execution.** The client sends a `CallToolRequest`. The GitHub MCP server translates it into a real GitHub API call, receives the repository data, and wraps it in a `CallToolResult`.
7. **Result returns.** The client passes the result to your server, which appends it to the conversation as a tool result and calls CLD again.
8. **Final answer.** With the data in context, CLD composes the reply — "Your repositories are…" — and your server delivers it to the user.

Notice how little of this is new. Steps 3, 4, 7, and 8 are the ordinary tool-use loop. MCP replaces only the parts you used to hand-write: where the schemas come from (step 2) and who runs the function (steps 5–6).

## Why the extra hops are worth it

The flow has more moving parts than calling a local function, and each hop is a place where latency or failure can enter. What you buy with those hops is separation of responsibilities: the server owns the external API, the client owns the protocol, your application owns the conversation, and CLD owns the decision of what to call. Each piece can be developed, deployed, and replaced independently — which is precisely what makes a shared ecosystem of servers possible.

## Key takeaways

- The MCP client is your application's bridge to MCP servers; it hides protocol and connection details behind simple calls.
- MCP is transport agnostic: stdio for local subprocess servers, HTTP-based transports for remote ones, same messages either way.
- `ListToolsRequest`/`ListToolsResult` handles discovery; `CallToolRequest`/`CallToolResult` handles execution.
- The end-to-end flow is the familiar tool-use loop, with discovery and execution delegated to the server.
- Each component has one responsibility, which is what allows servers to be shared across applications.

---

**Previous:** [Lesson 48: Introducing MCP](../48-introducing-mcp/README.md) · **Next:** [Lesson 50: Project setup](../50-project-setup/README.md) · [Back to module overview](../../README.md)
