# Lesson 49: Introducing MCP

> **Source:** [Introducing MCP on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/introducing-mcp), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain what the Model Context Protocol (MCP) is and the integration problem it removes.
- Describe the basic client/server architecture and what each side owns.
- Distinguish MCP from both direct API calls and CLD's tool use feature.
- Say who typically builds MCP servers and when you would build your own.

The Model Context Protocol — MCP — is a communication layer that gives CLD context and tools without making you write piles of tedious integration code. Rather than building every tool function yourself, you shift that burden onto specialized servers that do the heavy lifting.

The first diagrams you'll meet show the basic architecture. An **MCP client**, which is your server, connects to **MCP servers** holding tools, prompts, and resources. Each server acts as an interface to some outside service — GitHub, AWS, a database — and the protocol standardizes how those capabilities are described and invoked, so a server written once works with any compliant client.

Here's how the responsibilities divide:

- **Your application, on the client side,** owns the user experience, the conversation with CLD, and the decision about which servers to connect to.
- **Each MCP server** wraps one outside system and exposes its capabilities in the standard format: **tools** CLD can call, **prompts** users can invoke, and **resources** your application can read.
- **CLD** sees the aggregated tools from every connected server and chooses among them during a conversation, exactly as it would with tools you defined yourself.

## The Problem MCP Solves

Say you're building a chat interface where users can ask CLD about their GitHub data. Someone asks, "What open pull requests are there across all my repositories?" CLD can't answer that from its own knowledge — it needs tools that reach GitHub's API.

GitHub is a huge surface: repositories, pull requests, issues, projects, files, search, and more. Covering even a useful slice of it means authoring and maintaining a long list of tool definitions, each with a JSON schema describing its inputs and a function that calls the API and formats the result:

- `get_repos()`
- `list_repos()`
- `create_repos()`
- `search_issues()`
- `update_issue()`
- `create_issue()`
- `get_issue()`
- `create_file()`

Every operation is another schema to write, another function to test, another edge case to handle when the API changes. And none of that code is your product — it's undifferentiated plumbing that repeats for every service you integrate: the same effort again for a database, again for a ticketing system, again for a cloud provider. Worse, every team building on the same service re-implements the same tools independently, with inconsistent quality.

## How MCP Changes This

MCP moves the tool definitions and their execution out of your application and into a server dedicated to that service. Instead of you writing all those GitHub integration tools, someone else builds a GitHub MCP server containing the schemas and functions for the operations that matter.

That server wraps the outside service and offers pre-built tools you can use right away. Your application connects to it as a client, asks what's available, and offers those tools to CLD. When CLD decides to call one, your client forwards the request to the server, the server talks to GitHub, and the result flows back.

Because the interface is standardized, adding a new integration becomes mostly a configuration act: connect to another server and its tools appear. The maintenance burden sits with the server's author, who is closest to the service.

Nothing about this is tied to a particular cloud, either. The same servers work whether you reach CLD through Vertex Al or any other route, and that portability is part of the point — integrations you adopt or build as MCP servers are assets that survive changes in where the model runs. In this course, the client you build will talk to CLD through Vertex Al while delegating tool execution to MCP servers, which is the same shape you'd use in production.

## Who Creates MCP Servers

Anyone can. In practice you'll encounter three kinds:

1. **Official servers** published by the service provider itself — AWS shipping a server for its own platform is the canonical example. These tend to track the service's API most closely.
2. **Community servers** built by third parties for popular services.
3. **Your own servers**, wrapping internal systems nobody else can publish: your document store, your deployment pipeline, your proprietary database. Building one is the subject of the next several lessons, and it's deliberately a small task — a focused program exposing a handful of well-described capabilities.

The design intent is many small, single-purpose servers rather than one giant server exposing everything a company owns. Small servers are easier to secure, version, and reason about, and a client can connect to exactly the combination a given application needs.

## Common Questions

**How is using an MCP server different from calling a service's API directly?**

An MCP server hands you the tool schemas and functions already defined. Call the API directly and you write those tool definitions yourself — the schemas CLD sees, the functions behind them, the translation between CLD's tool calls and the API's requests. The saving is implementation and maintenance work, not capability; the same API sits underneath either way.

**Aren't MCP servers and tool use the same thing?**

It's a common misconception, but no — they're complementary, not competing. Tool use is the mechanism by which CLD requests an action and receives its result during a conversation. MCP is about who authors and hosts the tools on the other end of that mechanism, and how your application discovers them. Connect an MCP server and CLD still uses ordinary tool use; the tools simply come from the server instead of definitions hard-coded in your application. Framing it as a question of labor helps: tool use decides *how* CLD calls, MCP decides *who builds and maintains what it calls*.

A few pitfalls follow from that distinction. Don't treat MCP as a replacement for understanding tool use — MCP feeds it. Don't connect servers you don't trust, since a server's tools execute with whatever credentials and network access you give it; vet official versus community servers accordingly and scope credentials narrowly. Avoid one mega-server wrapping every internal system, which recreates the maintenance problem MCP was meant to dissolve and widens the blast radius of any bug or compromise. And remember that discovery isn't curation: a server may expose dozens of tools, and offering all of them in every conversation bloats context and invites wrong-tool choices, so select the subset your application actually needs.

The key benefit, in the end, is access to sophisticated integrations without building and maintaining all that code yourself. You get the power of tool use with far less development overhead.

## Key takeaways

- MCP standardizes how Al applications discover and invoke external capabilities, moving integration code into reusable servers.
- Your application is the client; each server wraps one service and offers tools, prompts, and resources.
- The win is avoided implementation and maintenance, especially across many services.
- MCP complements tool use rather than replacing it, and servers come from providers, the community, or your own team.

---

[← Previous: Prompt caching in action](../48-prompt-caching-in-action/README.md) · [Module index](../../README.md) · [Next: MCP clients →](../50-mcp-clients/README.md)
