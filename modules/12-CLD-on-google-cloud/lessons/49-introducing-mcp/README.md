# Lesson 49: Introducing MCP

> **Source:** [Introducing MCP on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/introducing-mcp), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain what the Model Context Protocol (MCP) is and the integration problem it removes.
- Describe the basic client/server architecture and what each side owns.
- Distinguish MCP from both direct API calls and CLD's tool use feature.
- Say who typically builds MCP servers and when you would build your own.

## The idea in one paragraph

MCP is a standard communication layer between an Al application and the outside systems it needs to reach. Instead of every application hand-writing integration code for every service — schemas, request plumbing, response shaping, error handling — that work moves into specialized **MCP servers**, each wrapping one service. Your application becomes an **MCP client** that connects to those servers and discovers what they offer: **tools** CLD can call, **prompts** users can invoke, and **resources** the application can read. The protocol standardizes how those capabilities are described and invoked, so a server written once works with any compliant client.

## The problem: integration code multiplies

Consider a chat product where users ask CLD questions about their GitHub data — for example, which pull requests are open across all of their repositories. CLD cannot answer from its own knowledge; it needs tools that reach the GitHub API.

GitHub is a large surface: repositories, pull requests, issues, projects, files, search, and more. Covering even a useful slice of it with hand-written tool use means authoring and maintaining a long list of tool definitions, each with a JSON schema describing its inputs and a function that calls the API and formats the result. Listing repositories, creating one, searching issues, updating an issue, creating a file — every operation is another schema to write, another function to test, another edge case to handle when the API changes.

None of that code is your product. It is undifferentiated plumbing, and it repeats for every service you integrate: the same effort again for a database, again for a ticketing system, again for a cloud provider. Worse, every team building on the same service re-implements the same tools independently, with inconsistent quality.

## How MCP changes the division of labor

MCP moves the tool definitions and their execution out of your application and into a server dedicated to that service. Someone — often the service provider — builds a GitHub MCP server once, containing the schemas and functions for the operations that matter. Your application connects to it as a client, asks what tools are available, and offers those tools to CLD. When CLD decides to call one, your client forwards the request to the server, the server talks to GitHub, and the result flows back.

The architecture to picture:

- **Your application (the client side)** owns the user experience, the conversation with CLD, and the decision about which servers to connect to.
- **Each MCP server** wraps one outside system — GitHub, a database, an internal API — and exposes its capabilities in the standard format.
- **CLD** sees the aggregated tools from all connected servers and chooses among them during a conversation, exactly as it would with tools you defined yourself.

Because the interface is standardized, adding a new integration becomes mostly a configuration act: connect to another server and its tools appear. The maintenance burden for that integration sits with the server's author, who is closest to the service.

## Who creates MCP servers

Anyone can. In practice you will encounter three kinds:

1. **Official servers** published by the service provider itself — a cloud vendor shipping a server for its own platform is the canonical example. These tend to track the service's API most closely.
2. **Community servers** built by third parties for popular services.
3. **Your own servers**, wrapping internal systems that no one else can publish: your document store, your deployment pipeline, your proprietary database. Building one is the subject of the next several lessons, and it is deliberately a small task — a focused program exposing a handful of well-described capabilities.

The design intent is many small, single-purpose servers rather than one giant server exposing everything a company owns. Small servers are easier to secure, version, and reason about, and a client can connect to exactly the combination a given application needs.

## Two distinctions that prevent confusion

**MCP versus calling an API directly.** If your code calls a service's API directly, you write everything: the tool schemas CLD sees, the functions behind them, the translation between CLD's tool calls and the API's requests. An MCP server provides those schemas and functions pre-built. The saving is implementation and maintenance work, not capability — the same API sits underneath either way.

**MCP versus tool use.** These are complementary, not competing. Tool use is the mechanism by which CLD requests an action and receives its result during a conversation. MCP is about who authors and hosts the tools on the other end of that mechanism, and how your application discovers them. When you connect an MCP server, CLD still uses ordinary tool use; the tools simply come from the server instead of from definitions hard-coded in your application. Framing it as a question of labor helps: tool use decides *how* CLD calls, MCP decides *who builds and maintains what it calls*.

## Why this matters on Google Cloud specifically

Nothing about MCP is tied to a particular cloud — the same servers work whether CLD is reached through Vertex Al or any other route. That portability is part of the point: integrations you adopt or build as MCP servers are assets that survive changes in where the model runs. In this course the client you build will talk to CLD through Vertex Al while delegating tool execution to MCP servers, which is the same shape you would use in production.

## Common pitfalls

- **Treating MCP as a replacement for tool use.** You still need to understand tool use; MCP feeds it.
- **Connecting servers you do not trust.** A server's tools execute with whatever credentials and network access you give it. Vet official versus community servers accordingly, and scope credentials narrowly.
- **One mega-server.** Wrapping every internal system into a single server recreates the maintenance problem MCP was meant to dissolve and widens the blast radius of any bug or compromise.
- **Assuming discovery means curation.** A server may expose dozens of tools; offering all of them to CLD in every conversation bloats context and invites wrong-tool choices. Select the subset your application actually needs.

## Key takeaways

- MCP standardizes how Al applications discover and invoke external capabilities, moving integration code into reusable servers.
- Your application is the client; each server wraps one service and offers tools, prompts, and resources.
- The win is avoided implementation and maintenance, especially across many services.
- MCP complements tool use rather than replacing it, and servers come from providers, the community, or your own team.

---

[← Previous: Prompt caching in action](../48-prompt-caching-in-action/README.md) · [Module index](../../README.md) · [Next: MCP clients →](../50-mcp-clients/README.md)
