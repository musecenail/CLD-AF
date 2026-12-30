# Lesson 50: MCP Clients

> **Source:** [MCP clients on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/mcp-clients), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain the role of the MCP client inside your application.
- Describe why MCP is transport-agnostic and name the common transports.
- Identify the core request/result message pairs for listing and calling tools.
- Trace a complete request from a user's question through CLD, the client, the server, and back.

Think of the MCP client as the bridge between your server and an MCP server. It is how you reach every tool that server offers. When your code needs outside functionality, you do not format protocol messages yourself — the client passes the messages and takes care of the protocol details for you.

Keep one simple picture in mind: one client holds one connection to one server. If you connect to three servers, you run three clients. That keeps capabilities, credentials, and failures scoped to the server they belong to, instead of mixing them together.

## Transport Agnostic Communication

One of MCP's strengths is that it does not tie you to a single way of moving bytes. The protocol defines what messages mean, not how they travel, so the same client and server can talk over different transports.

The setup you will see most often runs both sides on the same machine. There, the client usually starts the server as a subprocess and they exchange messages over standard input and output (stdio). This works well for development, and for servers that need local access, such as reading files on the user's machine.

You are not limited to that. A client and server can also connect over:

- HTTP, which suits a shared internal service or a provider-hosted endpoint running somewhere else
- WebSockets, when you need a persistent channel in both directions
- Various other network protocols

Because the messages mean the same thing either way, moving a server from a local subprocess to a hosted endpoint changes your connection configuration, not your application logic. When you look at a server, its transport tells you where it can run. It does not change what its tools do.

## Message Types

Once you are connected, the client and server trade message types defined by the MCP specification. For tools, two pairs do most of the work:

**ListToolsRequest / ListToolsResult:** You ask the server what tools it provides, and it replies with the full list — names, descriptions, and input schemas.

**CallToolRequest / CallToolResult:** You tell the server to run a particular tool with particular arguments, and it sends back the output from running it.

You will meet parallel pairs later for the other primitives: listing and reading resources, and listing and getting prompts. The pattern stays the same — discover first, then invoke. That is what lets your client work with a server it has never seen before: it asks what is on offer, then uses exactly that.

Discovery being explicit has two useful consequences. First, tool definitions arrive as data at runtime, so you can log, filter, or reshape them before you offer them to CLD. Second, a server can change its tools and your client picks up the change on the next listing, instead of breaking against assumptions you hard-coded.

## Real-World Example Flow

Let's walk through a full example so you can see how the pieces fit together. Say a user asks your application, "What repositories do I have?" Six parties take part: the user, your server, the MCP client inside it, an MCP server for GitHub, GitHub itself, and CLD.

It starts when the user sends the question to your server. Before your server can ask CLD anything, it needs to know which tools CLD is allowed to use.

So your server asks the MCP client for a tool list. The client sends a `ListToolsRequest` to the GitHub MCP server, and the server answers with a `ListToolsResult` describing everything it offers.

Now your server has what it needs for the first CLD request: the user's question plus the available tools. CLD looks over the tools and decides it needs repository data to answer properly.

CLD replies with a tool use request, naming the tool and its arguments. Your server sees that and asks the MCP client to run the tool with the arguments CLD specified.

The client sends a `CallToolRequest` to the MCP server. The server is the one component that understands the outside service, so it makes the actual GitHub API call.

GitHub returns the repository data. The MCP server wraps it in a `CallToolResult` and sends it back through the client to your server. Your server can now make a follow-up request to CLD.

In that final step, you send the tool result to CLD as part of the conversation. CLD now has the facts it was missing, so it can put together a complete answer about the user's repositories.

Notice how responsibility is split at each hop. CLD decides what to call but executes nothing. Your server runs the conversation but knows nothing about GitHub's API. The client handles the protocol mechanics. The MCP server understands the outside service. That separation is why you can replace or scale each piece on its own.

Also notice that the middle steps repeat as often as CLD needs. A harder question might trigger several tool calls, possibly across different servers, before the final answer. Treat "CLD asked for a tool" as a normal loop iteration, not as an exception. A few habits help in practice:

- Cache the tool list for a connection instead of listing before every message, and refresh it when a server reconnects or signals a change.
- Filter before you offer. Discovery returns everything; you decide what CLD sees, and fewer, relevant tools lead to better tool selection.
- Treat a failed call as a result, not a crash, so CLD can react — try a different approach, ask the user, or explain the limit.
- Keep credentials scoped per server connection, and out of prompts and logs.

Yes, there are a lot of steps here. But once you understand the flow, building your own clients and servers gets much easier. Each component has a clear job, and the standard message types keep everything working together, whatever transport sits underneath.

## Key takeaways

- The MCP client is your application's protocol-speaking bridge to one MCP server; one client per server keeps concerns separated.
- MCP is transport-agnostic: stdio locally, HTTP or similar over the network, with identical message semantics.
- `ListToolsRequest`/`ListToolsResult` handle discovery; `CallToolRequest`/`CallToolResult` handle execution.
- A full interaction loops: discover tools, ask CLD, execute the chosen tool through the client and server, return the result, and let CLD answer.

---

[← Previous: Introducing MCP](../49-introducing-mcp/README.md) · [Module index](../../README.md) · [Next: Project setup →](../51-project-setup/README.md)
