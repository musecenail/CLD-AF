# MCP Clients

> **Source:** [MCP clients on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/mcp-clients) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Describe the MCP client's role as the bridge between your application and MCP servers.
- Explain what "transport agnostic" means and name the common transports.
- Identify the core request/result message pairs for listing and calling tools.
- Trace the complete flow of a user question through your server, the client, the MCP server, the outside service, and CLD.

You'll meet the **MCP client** as the piece of your own application that talks to MCP servers for you. Picture your server on one side and a server full of tools on the other: the client sits between them, inside your server (or your desktop app, or your CLI), and it's your way in to everything that tool server offers. Whenever you need something from an outside service, you don't assemble protocol messages yourself — you ask the client, and it takes care of the exchange underneath.

That's a separation you'll appreciate as your app grows. Your code gets to stay focused on the conversation: what the user just asked, what CLD decided to do about it, what you should show next. Connection handling and wire formats for each service you integrate live in the client instead, so your application logic never has to speak the protocol directly.

## Transport Agnostic Communication

Here's one of MCP's nicest properties: it doesn't lock you into a single way for the client and server to reach each other. You'll hear this called **transport agnostic** — the same protocol messages can travel over different communication methods, and you pick the one that fits how you've deployed things.

Let's start with the setup you'll see most often while developing, and the one this section's project uses: both sides run on the **same machine** and talk through standard input/output (stdio). Your application launches the MCP server as a subprocess and swaps messages with it through its stdin and stdout. You'll like how little there is to manage — no network hop, no port to pick, and the server's lifetime simply follows your application's.

But you're not stuck with that arrangement. When the server lives somewhere else — say a hosted MCP server run by a service provider and shared across many applications — you'll connect over a network transport instead, such as:

- HTTP
- WebSockets
- Various other network protocols

The payoff of transport agnosticism is that moving from one arrangement to the other doesn't change your code. Whether the bytes move through a pipe or a socket, your client still asks for tools and runs tools in exactly the same way, and the server's tool implementations don't care either.

## Message Types

Once you're connected, you and the server trade message types that the MCP specification defines. For working with tools, you'll mostly live in two request/result pairs:

**`ListToolsRequest` / `ListToolsResult`:** You ask the server, in effect, "what tools do you provide?" and it answers with the list of what's available, schemas included — the definitions CLD needs in order to decide when and how to call each one.

**`CallToolRequest` / `CallToolResult`:** You ask the server to run one specific tool with specific arguments, and it sends the outcome back to you.

Notice how neatly these map onto the two moments you'll need the server. Before you talk to CLD, you have to know which tools to offer it — that's the list exchange. After CLD replies asking for a tool, that request has to actually run somewhere — that's the call exchange. Later lessons will add matching pairs for resources and prompts, but you'll see the same shape every time: a request goes out from your client, and a typed result comes back.

## Complete Flow Example

Let's put every participant on stage at once. Say you're building a GitHub-aware chat and a user asks you, "What repositories do I have?" Six parties are about to get involved: the user, your server, the MCP client inside it, the MCP server, GitHub, and CLD. Here's how you'll watch it unfold:

1. **The user asks.** The question lands on your server. Before CLD can get involved, you'll need the list of tools to offer, because CLD can only request tools you've told it about.
2. **Your server asks the client for tools.** The MCP client sends a `ListToolsRequest` to the MCP server and gets a `ListToolsResult` back describing its tools.
3. **Your server calls CLD.** You send the user's question together with those tool definitions. From CLD's side of the table this is plain tool use — it neither knows nor cares that the tools came from an MCP server.
4. **CLD requests a tool.** It can tell it can't answer from its own knowledge, so it responds with a tool-use request naming the tool it wants and the arguments to use.
5. **Your server delegates execution.** You hand the tool name and arguments to the MCP client, which sends a `CallToolRequest` to the MCP server — and the MCP server makes the real request to GitHub's API.
6. **Results flow back.** GitHub returns the repository data, the MCP server wraps it in a `CallToolResult`, and the client passes it along to your server.
7. **Your server returns the result to CLD.** Just like any tool use, the result goes back in a follow-up message so CLD can fold it into its thinking.
8. **CLD answers.** Now that the data is in context, it writes the reply — your list of repositories — and your server delivers it to the user.

Yes, that's a lot of steps, but look at how cleanly the responsibilities divide. CLD decides *what* is needed. Your server orchestrates the conversation. The MCP client owns the protocol communication. The MCP server owns the integration with the outside service. Nobody needs to know anyone else's internals.

And because each step is mechanical, the client absorbs the protocol mechanics and your application code stays small: get the tools, pass them to CLD, run what CLD requests, return the results. When you later plug in a second or third MCP server — a database, a file system, an internal API — you'll repeat the same pattern without writing new integration code. In the lessons ahead you'll build exactly this, first the server side, then a client wrapper exposing `list_tools()` and `call_tool()` methods your CLI can call, and you'll see how each piece fits together in practice.

## Key takeaways

- The MCP client is your application's bridge to MCP servers; it owns connection and protocol details so application code does not have to.
- MCP is transport agnostic: stdio for same-machine servers is most common in development, while HTTP or WebSockets serve remote deployments, with identical messages either way.
- `ListToolsRequest`/`ListToolsResult` discovers tools before calling CLD; `CallToolRequest`/`CallToolResult` executes the tool CLD chose.
- In the full flow, CLD decides, your server orchestrates, the client communicates, and the MCP server performs the outside-service integration.

---

**Previous:** [Lesson 47: Introducing MCP](../47-introducing-mcp/README.md) · **Next:** [Lesson 49: Project setup](../49-project-setup/README.md) · [Back to module overview](../../README.md)
