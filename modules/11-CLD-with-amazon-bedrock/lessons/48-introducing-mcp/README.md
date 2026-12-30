# Lesson 48: Introducing MCP

**Source:** [Introducing MCP — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/introducing-mcp)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- What the Model Context Protocol (MCP) is and the integration problem it removes
- The basic architecture: your application, an MCP client, and MCP servers wrapping outside services
- The three things a server can offer — tools, prompts, and resources
- Who writes MCP servers, and how MCP differs from calling an API directly and from plain tool use

## The problem: every integration is a pile of tool definitions

Earlier in this course you built tool use by hand: for each capability you wanted CLD to have, you wrote a JSON schema describing the tool and a function that executes it, then wired the request–response loop yourself. That works well for a handful of tools that are specific to your application. It scales badly when the capability you want is "talk to a large existing service."

Consider a chat application that answers questions about a user's GitHub account — for example, asking which pull requests are open across all of their repositories. GitHub's surface is enormous: repositories, pull requests, issues, projects, reviews, releases, search, and more. Supporting even a useful subset means authoring a schema and an implementation for every operation: list repositories, fetch a pull request, search issues, read a file, and so on. Each one needs parameter definitions, error handling, authentication plumbing, pagination logic, and tests. None of that code is your product's differentiator; it is pure integration overhead, and it has to be maintained every time the underlying API changes.

Multiply that by every service you want to connect — a database, a ticketing system, a cloud provider, an internal API — and the integration code quickly dwarfs the application logic. This is the burden MCP exists to remove.

## What MCP is

The Model Context Protocol is a standardized communication layer between an Al application and external systems. Instead of your application defining every tool itself, dedicated programs called **MCP servers** define and execute the tools, and your application connects to them through an **MCP client**. The protocol specifies how the client discovers what a server offers and how it invokes those offerings, so any compliant client can talk to any compliant server.

The architectural picture has three layers:

1. **Your application** (the host) — the chat interface, agent, or backend service you are building. It talks to CLD, in this course through Amazon Bedrock, and decides which servers to connect to.
2. **The MCP client** — the component inside your application that maintains the connection to a server, asks it what it provides, and forwards requests and results. Typically there is one client connection per server.
3. **MCP servers** — separate programs, each wrapping one outside service such as GitHub, AWS, or a database. A server translates between the protocol and that service's real API.

A server can expose three kinds of capability, which the following lessons take one at a time:

- **Tools** — functions CLD can decide to call, such as fetching open pull requests. Each tool arrives with its schema already written.
- **Resources** — data your application can pull in as context, such as a file's contents or a database record, identified by URI.
- **Prompts** — reusable, parameterized instruction templates the server publishes for common workflows.

## How the work shifts

With hand-written tool use, your server holds both halves of every tool: the schema CLD sees and the function that runs. With MCP, both halves move into the MCP server. Your application asks the server to list its tools, passes those definitions along to CLD, and when CLD requests a tool call, your application forwards the request to the server and returns the result. The GitHub server, for instance, already knows how to authenticate to GitHub, shape the API calls, and format the responses; you inherit all of that by connecting.

This changes the economics of integration in a few ways:

- **Reuse across applications.** A server written once can be connected to many different hosts — your Bedrock application, a desktop assistant, an IDE — without re-implementing anything.
- **Reuse across services.** Your application can connect to several servers at once, composing capabilities (GitHub plus a database plus an internal service) without writing the glue for each.
- **Maintenance moves to the specialist.** When the underlying service changes its API, the server's maintainer updates the server; your application is insulated.

## Common questions

**Who writes MCP servers?** Anyone can. In practice, service providers often publish official servers for their own platforms — a cloud provider shipping a server that exposes its services is the canonical example — and the community publishes many more. You can also write a private server for an internal system, which is exactly what the next several lessons do.

**How is this different from calling the API directly?** Direct API calls still require you to author the tool schemas and the functions CLD will invoke; the API gives you endpoints, not model-ready tools. An MCP server provides the schemas and implementations pre-built, in the shape the model needs.

**Is MCP just tool use by another name?** No — they are complementary. Tool use describes the mechanism by which CLD requests that a function be run. MCP describes where those functions come from and how they are packaged and discovered. When CLD calls a tool that lives on an MCP server, it is still tool use from the model's perspective; the difference is that someone else wrote and maintains the tool. Hand-written tools remain the right choice for capabilities that are unique to your application and will never be shared; MCP is the right choice for wrapping established services.

## Where this fits with Bedrock

Nothing about MCP changes how you call CLD on Bedrock. Your application still sends messages to the model and receives tool-use requests in the response. MCP sits on the other side of your application, standardizing how the tools behind those requests are supplied and executed. That separation is the point: the model interface and the integration interface evolve independently.

## Key takeaways

- MCP is a protocol for supplying CLD with tools, resources, and prompts from external servers, instead of hand-authoring every integration.
- The architecture is host application → MCP client → MCP servers, each server wrapping one outside service.
- The burden that moves is schema authoring, function implementation, and API maintenance.
- MCP complements tool use rather than replacing it: tool use is the calling mechanism, MCP is the packaging and discovery layer.
- Servers are written by providers, the community, or you — and one server can serve many applications.

---

**Previous:** [Lesson 47: Rules of prompt caching](../47-rules-of-prompt-caching/README.md) · **Next:** [Lesson 49: MCP clients](../49-mcp-clients/README.md) · [Back to module overview](../../README.md)
