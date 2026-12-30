# MCP Clients

> **Source:** [MCP clients on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/mcp-clients) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Describe the MCP client's role as the bridge between your application and MCP servers.
- Explain what "transport agnostic" means and name the common transports.
- Identify the core request/result message pairs for listing and calling tools.
- Trace the complete flow of a user question through your server, the client, the MCP server, the outside service, and CLD.

## The client's job

If the MCP server is where tools live, the **MCP client** is how your application reaches them. It sits inside your server (or desktop app, or CLI) and owns everything about talking to MCP servers: establishing the connection, exchanging protocol messages, and handing results back to your application code in a usable form. Your application logic never speaks the protocol directly; it asks the client for tools and asks the client to run tools, and the client handles the message passing underneath.

That separation is the point. Your code should be concerned with the conversation — what the user asked, what CLD decided, what to show next — not with connection management or wire formats for every external service you integrate.

## Transport agnostic communication

MCP does not mandate a single channel between client and server; the protocol is **transport agnostic**, meaning the same messages can travel over different communication methods depending on how the two sides are deployed.

The most common arrangement during development — and the one this section's project uses — runs the client and server on the **same machine**, communicating over standard input/output (stdio). Your application launches the MCP server as a subprocess and exchanges messages through its stdin and stdout. There is no network hop, no port to manage, and the server's lifetime is tied to your application's.

But locality is a choice, not a requirement. Clients and servers can also connect over network transports such as HTTP or WebSockets, which is how you would reach a server running on another machine — for example, a hosted MCP server operated by a service provider, shared by many applications. The important consequence of transport agnosticism is that your client code and the server's tool implementations do not change when the deployment does: the same list-tools and call-tool exchanges happen whether the bytes move through a pipe or a socket.

## The message types

Once connected, client and server exchange message types defined by the MCP specification. Two pairs cover the tool workflow:

- **`ListToolsRequest` / `ListToolsResult`** — the client asks, in effect, "what tools do you provide?" and the server replies with the list of available tools, including the schemas CLD needs to decide when and how to call them.
- **`CallToolRequest` / `CallToolResult`** — the client asks the server to execute a specific tool with specific arguments, and the server returns the outcome.

These two exchanges map directly onto the two moments your application needs the server: before talking to CLD, when you must know which tools to offer; and after CLD responds with a tool request, when that request must actually be executed. Later lessons add parallel message pairs for resources and prompts, but the pattern — a request from the client, a typed result from the server — is the same throughout.

## The complete flow, end to end

It helps to see every participant in one scenario. Suppose a user of your GitHub-aware chat asks, "What repositories do I have?" Six parties are involved: the user, your server, the MCP client inside it, the MCP server, GitHub, and CLD.

1. **The user asks.** The question arrives at your server. Before it can involve CLD, your server needs the list of tools to offer, because CLD can only request tools it has been told about.
2. **Your server asks the client for tools.** The MCP client sends a `ListToolsRequest` to the MCP server and receives a `ListToolsResult` describing its tools.
3. **Your server calls CLD.** It sends the user's question together with the tool definitions. From CLD's perspective this is ordinary tool use; it neither knows nor cares that the tools came from an MCP server.
4. **CLD requests a tool.** It decides it cannot answer from its own knowledge and responds with a tool-use request naming the appropriate tool and arguments.
5. **Your server delegates execution.** It hands the tool name and arguments to the MCP client, which sends a `CallToolRequest` to the MCP server. The MCP server makes the real request to GitHub's API.
6. **Results flow back.** GitHub returns the repository data; the MCP server wraps it in a `CallToolResult`; the client passes it to your server.
7. **Your server returns the result to CLD.** As with any tool use, the result goes back in a follow-up message so CLD can incorporate it.
8. **CLD answers.** With the data in context, it composes the reply — your list of repositories — and your server delivers it to the user.

Notice how responsibilities stay cleanly separated. CLD decides *what* is needed. Your server orchestrates the conversation. The MCP client owns protocol communication. The MCP server owns the integration with the outside service. No participant needs to know the others' internals.

## Why the abstraction pays off

The flow has many steps, but each is mechanical, and the client absorbs the protocol mechanics so your application code stays small: get tools, pass them to CLD, execute what CLD requests, return results. When you later connect a second or third MCP server — a database, a file system, an internal API — the pattern repeats without new integration code in your application. The next lessons implement exactly this: first the server side, then a client wrapper exposing `list_tools()` and `call_tool()` methods your CLI can call.

## Key takeaways

- The MCP client is your application's bridge to MCP servers; it owns connection and protocol details so application code does not have to.
- MCP is transport agnostic: stdio for same-machine servers is most common in development, while HTTP or WebSockets serve remote deployments, with identical messages either way.
- `ListToolsRequest`/`ListToolsResult` discovers tools before calling CLD; `CallToolRequest`/`CallToolResult` executes the tool CLD chose.
- In the full flow, CLD decides, your server orchestrates, the client communicates, and the MCP server performs the outside-service integration.

---

**Previous:** [Lesson 47: Introducing MCP](../47-introducing-mcp/README.md) · **Next:** [Lesson 49: Project setup](../49-project-setup/README.md) · [Back to module overview](../../README.md)
