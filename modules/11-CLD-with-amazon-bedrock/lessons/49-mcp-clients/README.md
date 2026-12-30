# Lesson 49: MCP clients

**Source:** [MCP clients — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/mcp-clients)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- The role of the MCP client as the bridge between your application and MCP servers
- Why MCP is transport agnostic, and the transports you will actually meet
- The core request/result message pairs for discovering and calling tools
- A complete end-to-end flow, from a user's question to CLD's final answer

The MCP client is the communication bridge between your server and MCP servers. Think of it as your access point to everything an MCP server provides: when you need external functionality, the client handles all the message passing and protocol details for you. Your application code never speaks the protocol directly — you ask the client to list tools or run a tool, and it takes care of message formatting, matching requests to responses, and the underlying connection.

That abstraction is the practical payoff. Your application logic stays focused on the conversation with CLD — assembling messages, handling tool-use blocks, returning tool results — while the client absorbs everything about how the external capability is reached.

## Transport Agnostic Communication

One of MCP's key strengths is being transport agnostic — a fancy way of saying the client and server can talk to each other using different communication methods. MCP separates *what* is said from *how* it travels, so the same messages can ride over different transports.

The most common setup runs both the MCP client and server on the same machine, where they communicate through standard input/output. In that arrangement your client launches the MCP server as a subprocess and exchanges messages over its stdin and stdout — no ports, no network exposure, and the server's lifecycle is tied to your application.

But you're not limited to that approach. MCP clients and servers can also connect over:

- HTTP — in current MCP, streamable HTTP, which suits servers running elsewhere: a shared internal service or a provider-hosted endpoint, where authentication headers and existing infrastructure come naturally
- WebSockets
- Various other network protocols — the specification's message layer doesn't care

Here's the practical consequence for you: a server you prototype locally over stdio can later be deployed remotely, and your client code changes only in how it connects, not in how it lists or calls tools.

## Message Types

Once connected, the client and server exchange specific message types defined in the MCP specification. The main ones you'll work with are:

**ListToolsRequest/ListToolsResult:** The client asks the server "what tools do you provide?" and gets back a complete list of available functionality — names, descriptions, and input schemas.

**CallToolRequest/CallToolResult:** The client tells the server "run this specific tool with these arguments" and receives the execution results.

Analogous pairs exist for resources and prompts, which you'll cover in later lessons. The pattern is uniform: you send a typed request, the server replies with the matching result type, and the SDKs surface these as ordinary method calls like `list_tools()` and `call_tool()`.

## Complete Flow Example

Here's how all the pieces work together in a real scenario. Let's say a user asks "What repositories do I have?" — here's the complete communication flow, with the user, your server, the MCP client inside it, a GitHub MCP server, GitHub itself, and CLD (reached here through Bedrock) all playing their parts.

The process starts when a user submits their question to your server. But before your server can ask CLD for help, it needs to know what tools are available — CLD can't choose a tool it hasn't been told about.

Your server asks the MCP client for a list of tools. The client sends a `ListToolsRequest` to the MCP server and gets back a `ListToolsResult` with all available tools.

Now your server has everything it needs to make the initial request to CLD: the user's question plus the list of available tools, in the same tool-use format you used for hand-written tools earlier in this course.

CLD analyzes the tools and decides it needs to call one to answer the question. It responds with a tool use request naming the appropriate repository-listing tool and its arguments.

Your server recognizes that CLD wants to run a tool, but your server doesn't execute tools directly anymore — that's the MCP server's job. So it asks the MCP client to run the tool with CLD's specified arguments.

The MCP client sends a `CallToolRequest` to the MCP server, which then makes the actual request to GitHub to fetch the user's repositories.

GitHub responds with the repository data, which the MCP server wraps in a `CallToolResult` and sends back to the MCP client.

The MCP client passes the tool result back to your server, which then sends it to CLD as part of a follow-up message — appended to the conversation as a tool result, exactly as in the hand-written loop.

Finally, CLD has all the information it needs and formulates a response like "Your repositories are..." which gets sent back through your server to the user.

Yes, this flow involves many steps, but each component has a clear responsibility. Notice how little of it is actually new: the model calls and the tool-result turn are the ordinary tool-use loop. MCP replaces only the parts you used to hand-write — where the schemas come from, and who runs the function. The server owns the external API, the client owns the protocol, your application owns the conversation, and CLD owns the decision of what to call. Each piece can be developed, deployed, and replaced independently, which is precisely what makes a shared ecosystem of servers possible — and that's what you buy with the extra hops, even though each hop is a place where latency or failure can enter.

## Key takeaways

- The MCP client is your application's bridge to MCP servers; it hides protocol and connection details behind simple calls.
- MCP is transport agnostic: stdio for local subprocess servers, HTTP-based transports for remote ones, same messages either way.
- `ListToolsRequest`/`ListToolsResult` handles discovery; `CallToolRequest`/`CallToolResult` handles execution.
- The end-to-end flow is the familiar tool-use loop, with discovery and execution delegated to the server.
- Each component has one responsibility, which is what allows servers to be shared across applications.

---

**Previous:** [Lesson 48: Introducing MCP](../48-introducing-mcp/README.md) · **Next:** [Lesson 50: Project setup](../50-project-setup/README.md) · [Back to module overview](../../README.md)
