# Lesson 50: MCP Clients

> **Source:** [MCP clients on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/mcp-clients), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain the role of the MCP client inside your application.
- Describe why MCP is transport-agnostic and name the common transports.
- Identify the core request/result message pairs for listing and calling tools.
- Trace a complete request from a user's question through CLD, the client, the server, and back.

## The client as the bridge

In the previous lesson your application became an MCP client. This lesson looks at what that client actually does. It is the component inside your server that owns the connection to an MCP server and speaks the protocol on your behalf: opening the connection, exchanging the defined message types, and translating between your application's code and the wire format. Your application code never formats protocol messages by hand; it asks the client for a tool list or tells it to run a tool, and the client handles the rest.

A useful mental model: one client maintains one connection to one server. Connect to three servers and your application runs three clients, each keeping its relationship separate. That separation is deliberate — capabilities, credentials, and failures stay scoped to the server they belong to.

## Transport-agnostic communication

MCP defines *what* messages mean, not *how* bytes move. The same protocol runs over different transports, and the choice is a deployment decision rather than an application-design decision:

- **Standard input/output (stdio)** is the most common local setup. The client launches the server as a subprocess on the same machine and exchanges messages over its stdin and stdout. This is ideal for development and for servers that need local access, such as reading files on the user's machine.
- **HTTP-based transport** suits servers running elsewhere — a shared internal service, or a provider-hosted endpoint — where the client connects over the network.
- Other network transports such as WebSockets exist in the ecosystem for cases needing persistent bidirectional channels.

Because the message semantics are identical, moving a server from a local subprocess to a hosted endpoint changes connection configuration, not your application logic. When you evaluate a server, the transport it supports tells you where it can run; it does not change what its tools do.

## The message types you will actually use

The specification defines a family of request/result pairs. For tools, two pairs carry almost all of the traffic:

| Request | Result | Meaning |
|---|---|---|
| `ListToolsRequest` | `ListToolsResult` | "What tools do you provide?" — returns names, descriptions, and input schemas |
| `CallToolRequest` | `CallToolResult` | "Run this tool with these arguments" — returns the execution output |

Parallel pairs exist for the other primitives: listing and reading resources, and listing and getting prompts. You will meet those in later lessons. The pattern is uniform — discover first, then invoke — which is what lets a client work with a server it has never seen before: it asks what is on offer, then uses exactly that.

Two consequences follow from discovery being explicit. First, tool definitions are data your application receives at runtime, so you can log, filter, or transform them before offering them to CLD. Second, a server can evolve its tools and clients pick up the change on the next listing, rather than breaking against hard-coded assumptions.

## A complete flow, end to end

Walk through a user asking your application, "What repositories do I have?" Six parties are involved: the user, your server, the MCP client inside it, an MCP server for GitHub, GitHub itself, and CLD.

1. **The question arrives.** Your server receives the user's message. Before calling CLD, it needs the list of tools CLD may use.
2. **Tool discovery.** Your server asks the MCP client for tools; the client sends a `ListToolsRequest` to the GitHub MCP server, which replies with a `ListToolsResult` describing everything it offers.
3. **First CLD request.** Your server sends CLD the user's question together with those tool definitions. CLD reasons about the question and decides it needs repository data, responding with a tool-use request naming the tool and its arguments.
4. **Tool execution.** Your server hands that request to the MCP client, which sends a `CallToolRequest` to the MCP server. The server makes the real GitHub API call.
5. **Result returns.** GitHub's data comes back to the MCP server, which wraps it in a `CallToolResult` and sends it through the client to your server.
6. **Second CLD request.** Your server sends the tool result back to CLD as part of the conversation. CLD now has the facts it needs and composes the final answer about the user's repositories.

Notice the division of responsibility at each hop. CLD decides *what* to call but executes nothing. Your server orchestrates the conversation but knows nothing about GitHub's API. The client manages protocol mechanics. The MCP server is the only component that understands the outside service. That clean separation is why each piece can be replaced or scaled independently.

Also notice that steps 2–5 repeat as often as CLD needs: a complex question may trigger several tool calls, possibly across different servers, before the final answer. Your orchestration loop should treat "CLD asked for a tool" as a normal iteration, not an exception.

## Practical implications

- **Cache the tool list** per connection rather than listing before every message; refresh when a server reconnects or signals change.
- **Filter before offering.** Discovery returns everything; your application decides what CLD sees. Fewer, relevant tools produce better tool selection.
- **Handle tool errors as results, not crashes.** A failed call should flow back to CLD as information it can react to — retry differently, ask the user, or explain the limitation.
- **Mind credentials per server.** Each client connection carries its own auth context for its server; keep tokens scoped and out of prompts and logs.

## Key takeaways

- The MCP client is your application's protocol-speaking bridge to one MCP server; one client per server keeps concerns separated.
- MCP is transport-agnostic: stdio locally, HTTP or similar over the network, with identical message semantics.
- `ListToolsRequest`/`ListToolsResult` handle discovery; `CallToolRequest`/`CallToolResult` handle execution.
- A full interaction loops: discover tools, ask CLD, execute the chosen tool through the client and server, return the result, and let CLD answer.

---

[← Previous: Introducing MCP](../49-introducing-mcp/README.md) · [Module index](../../README.md) · [Next: Project setup →](../51-project-setup/README.md)
