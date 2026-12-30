# Lesson 2: MCP clients

> **Source:** [MCP clients — Introduction to Model Context Protocol, CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol/mcp-clients). These are original study notes written to mirror the lesson; they are not Anthropic's lesson text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Explain what the MCP client does inside your application and what it hides from you.
- Describe what "transport agnostic" means and name the common transports.
- Identify the core request/result message pairs for discovering and calling tools.
- Walk through the complete flow of a user question, from your server to CLD to an external service and back, naming which component is responsible at each step.

## The client's job

If the MCP server is the adapter in front of an external system, the MCP **client** is your application's handle on that adapter. It lives inside your server (your backend), maintains the connection to one MCP server, and is your access point to everything that server provides. When your application code wants to know what tools exist or wants one executed, it asks the client; the client handles the message exchange and the protocol details so your application logic never has to.

That division of labor is the point. Your code should think in terms of "give me the tool list" and "run this tool with these arguments." Framing messages, matching responses to requests, and speaking whatever transport connects the two processes — that is the client's problem, solved once by the SDK rather than re-solved in every application.

One structural consequence: because a client maintains a connection to a single server, an application connected to several servers runs several clients, one per server. Keeping those relationships separate is what lets a host connect to many independent systems without their capabilities, credentials, or failures bleeding into one another.

## Transport agnostic communication

MCP is **transport agnostic**: the protocol defines the messages, not the pipe they travel through. The same client–server conversation can run over different transports depending on how the system is deployed.

The most common setup is also the simplest. Client and server run on the same machine, and the server is launched as a local subprocess; the two exchange messages over its **standard input and output** (stdio). There is no network, no port to open, and no separate service to deploy — the server's lifetime is tied to the application that spawned it. This is ideal for local capabilities: your files, a local database, a wrapped command-line tool, and it is how the project in this course runs.

When the server needs to live elsewhere — shared by many users, holding credentials centrally, scaling independently — the same messages can travel over network transports instead, such as **HTTP** or **WebSockets**, among other network options. Nothing about the tools, prompts, or resources changes; only the plumbing does.

The practical lesson is to treat transport as a deployment decision, not a design decision. You choose stdio versus a network transport based on where the server should run and who should reach it, and the capabilities you build on top stay the same. (Network deployment does add concerns the local case avoids — authentication, sessions, scaling — but those belong to operating the server, not to the protocol conversation itself.)

## The message types

Once connected, client and server exchange message types defined by the MCP specification. For tools, two request/result pairs carry almost everything:

| Exchange | Meaning |
|----------|---------|
| `ListToolsRequest` → `ListToolsResult` | The client asks "what tools do you provide?" and the server replies with the list of available tools, including their names, descriptions, and argument schemas. |
| `CallToolRequest` → `CallToolResult` | The client asks the server to run a specific tool with given arguments, and the server replies with the result of that execution. |

The pattern generalizes: discovery first, then invocation. The client never has to know in advance what a server offers — it asks, receives machine-readable descriptions, and only then decides (via CLD) what to call. Equivalent list/read and list/get exchanges exist for resources and prompts, which later lessons cover; the rhythm is identical.

Notice also what is *not* in these messages: anything GitHub-specific, database-specific, or vendor-specific. The protocol vocabulary is small and generic, which is exactly why a client written once can talk to servers its author never anticipated.

## The complete flow, step by step

Put the pieces together with a concrete question. A user of your chat application asks: "What repositories do I have?" Here is the full journey:

1. **User query.** The question arrives at your server, the backend of your application.
2. **Tool discovery begins.** Before your server can ask CLD anything useful, it needs to know which tools CLD may use, so it needs the tool list.
3. **Ask the client.** Your server asks its MCP client what tools are available.
4. **List-tools exchange.** The client sends a `ListToolsRequest` to the MCP server and receives a `ListToolsResult` describing the tools — say, one for listing repositories, one for searching issues, and so on.
5. **CLD request.** Your server sends CLD the user's question together with those tool definitions.
6. **Tool-use decision.** CLD reads the question and the tool descriptions and decides it needs to call the list-repositories tool to answer.
7. **Execution request.** Your server receives CLD's tool call and asks the MCP client to run that tool with the arguments CLD specified.
8. **External API call.** The client sends a `CallToolRequest` to the MCP server; the server translates it into the real GitHub API call.
9. **Results flow back.** GitHub responds with repository data, which the MCP server returns to the client as a `CallToolResult`.
10. **Tool result to CLD.** Your server sends that result back to CLD as the outcome of its tool call.
11. **Final response.** CLD composes the answer to the user using the repository data.
12. **User gets the answer.** Your server delivers CLD's response to the interface.

Twelve steps sounds like a lot, but look at how cleanly responsibility is divided. Your application owns the user experience and the conversation with CLD. CLD owns the decision about which tool to use. The MCP client owns protocol communication. The MCP server owns everything specific to GitHub. No component needs to understand another's internals — each only needs the interface in front of it.

A few observations worth internalizing from this flow:

- **Discovery happens before the model is involved.** The tool definitions CLD sees came from the server at connection time, not from your codebase. Swap in a different server and CLD's available tools change with no code change on your side.
- **Your server mediates everything.** CLD never talks to the MCP server directly, and the MCP server never talks to CLD. Your application is the conductor: it passes tool definitions to CLD, receives tool calls back, routes them through the client, and returns results. That mediation point is where you enforce policy — which servers are connected, which calls are allowed, what gets logged.
- **The loop can repeat.** One question may need several tool calls in sequence; steps 6–10 simply iterate until CLD has enough to answer.

## Why this mental model matters

Every later lesson plugs into this flow. Defining tools is about what shows up in the `ListToolsResult`. The Inspector is a way to perform the list/call exchanges by hand. Implementing a client is writing the code that performs steps 3–4 and 7–9 inside your own application. Resources and prompts add parallel exchanges alongside the tool ones. If you keep the twelve-step picture in mind, each new piece has an obvious place to sit.

## Key takeaways

- The MCP client is your application's bridge to one MCP server; it hides protocol and transport details behind simple operations like listing and calling tools.
- MCP is transport agnostic: stdio for local subprocess servers, HTTP or WebSockets (among others) for networked ones — same messages either way.
- Tool interaction is discovery then invocation: `ListToolsRequest`/`ListToolsResult`, then `CallToolRequest`/`CallToolResult`.
- In the full flow, your server mediates between CLD (which decides) and the MCP server (which executes against the external system), with the client carrying the protocol messages.

---

**Previous:** [Lesson 1: Introducing MCP](../01-introducing-mcp/README.md) · **Next:** [Lesson 3: Defining tools with MCP](../03-defining-tools-with-mcp/README.md) · [Module overview](../../README.md)
