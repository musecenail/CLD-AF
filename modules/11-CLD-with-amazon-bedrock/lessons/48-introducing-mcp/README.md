# Lesson 48: Introducing MCP

**Source:** [Introducing MCP — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/introducing-mcp)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- What the Model Context Protocol (MCP) is and the integration problem it removes
- The basic architecture: your application, an MCP client, and MCP servers wrapping outside services
- The three things a server can offer — tools, prompts, and resources
- Who writes MCP servers, and how MCP differs from calling an API directly and from plain tool use

Model Context Protocol (MCP) gives CLD context and tools through a shared communication layer, so you don't have to write tedious integration code for every service you want to reach. Instead of building each tool function yourself, you let specialized servers do that work for you.

When you first look at MCP diagrams, you'll see the same basic picture every time: an MCP client inside your server connects to MCP servers, and each of those servers holds tools, prompts, and resources. Every MCP server is an interface to some outside service — GitHub, AWS, a database, and so on. Your application talks to CLD (in this course, through Amazon Bedrock), the client inside it maintains the connection to each server — typically one client connection per server — and the servers translate between the protocol and the real APIs behind them.

## The Problem MCP Solves

Let's say you're building a chat interface where your users ask CLD questions about their GitHub data — something like "What open pull requests are there across all my repositories?" To answer that without MCP, you need a tool for every GitHub operation you want to support.

GitHub's surface is enormous: repositories, pull requests, issues, projects, reviews, releases, search, and much more. Building a complete integration means authoring an incredible number of tool schemas and functions — list repositories, fetch a pull request, search issues, read a file — each with parameter definitions, error handling, authentication plumbing, pagination logic, and tests.

That's a lot of code for you to write, test, and maintain, and none of it is what makes your product special. Multiply it by every service you want to connect — a database, a ticketing system, a cloud provider, an internal API — and the integration code quickly dwarfs your application logic. That's exactly the burden MCP comes in to remove.

## How MCP Works

MCP shifts the burden of tool definitions and execution from your server to dedicated MCP servers. Instead of writing all those GitHub tools yourself, you connect to a GitHub MCP server that already has them implemented.

Here's how the pieces fit together. Your application asks the server to list what it offers and passes those definitions along to CLD. When CLD requests a tool call, your application forwards the request to the server and returns the result. The MCP server acts as a wrapper around the outside service: it already knows how to authenticate to GitHub, shape the API calls, and format the responses, so you get access to all that functionality without writing the integration code yourself.

A server can expose three kinds of capability, and you'll take them one at a time in the lessons ahead:

- **Tools** — functions CLD can decide to call, such as fetching open pull requests, each arriving with its schema already written.
- **Resources** — data your application can pull in as context, such as a file's contents or a database record, identified by URI.
- **Prompts** — reusable, parameterized instruction templates the server publishes for common workflows.

This changes the economics of integration for you in a few ways. A server written once can connect to many different hosts — your Bedrock application, a desktop assistant, an IDE — without re-implementing anything. Your application can connect to several servers at once, composing capabilities without writing the glue for each. And when the underlying service changes its API, the server's maintainer updates the server while your application stays insulated.

Notice what doesn't change: how you call CLD on Bedrock. Your application still sends messages and receives tool-use requests in the response. MCP sits on the other side of your application, standardizing how the tools behind those requests are supplied and executed — so the model interface and the integration interface can evolve independently.

## Common Questions

Anyone can create an MCP server implementation. Often, service providers themselves publish official implementations for their own platforms — AWS might release an official MCP server with tools for its various services, for example — and the community publishes many more. You can also write a private server for an internal system, which is exactly what you'll do over the next several lessons.

### How is this different from calling APIs directly?

When you call a service's API directly, you still have to write the tool schemas and function implementations yourself. The API gives you endpoints, not model-ready tools. MCP servers provide those schemas and functions already defined for you, in the shape the model needs, which saves you the development time.

### Isn't MCP just the same as tool use?

This is a common misconception. MCP servers and tool use are complementary but different concepts. Tool use is about CLD calling functions to accomplish tasks — the mechanism. MCP is about who provides those functions and how they're packaged and discovered: instead of you writing them, someone else has already implemented them in an MCP server.

The key insight is that MCP servers provide tool schemas and functions already defined for you, while direct tool use requires you to author everything yourself. Both involve CLD using tools, but MCP dramatically reduces the development work required on your end. Hand-written tools are still the right choice for capabilities unique to your application; MCP is the right choice for wrapping established services.

## Key takeaways

- MCP is a protocol for supplying CLD with tools, resources, and prompts from external servers, instead of hand-authoring every integration.
- The architecture is host application → MCP client → MCP servers, each server wrapping one outside service.
- The burden that moves is schema authoring, function implementation, and API maintenance.
- MCP complements tool use rather than replacing it: tool use is the calling mechanism, MCP is the packaging and discovery layer.
- Servers are written by providers, the community, or you — and one server can serve many applications.

---

**Previous:** [Lesson 47: Rules of prompt caching](../47-rules-of-prompt-caching/README.md) · **Next:** [Lesson 49: MCP clients](../49-mcp-clients/README.md) · [Back to module overview](../../README.md)
