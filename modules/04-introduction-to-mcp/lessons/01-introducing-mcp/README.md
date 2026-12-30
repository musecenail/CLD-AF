# Lesson 1: Introducing MCP

> **Source:** [Introducing MCP — Introduction to Model Context Protocol, CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol/introducing-mcp). These are original study notes written to mirror the lesson; they are not Anthropic's lesson text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Explain, in one sentence, what the Model Context Protocol is for.
- Describe the integration burden that appears when an Al application needs access to a large external service.
- Say what an MCP server contains and what role it plays between your application and an outside system.
- Distinguish MCP from direct API calling, and from tool use itself.
- Recognize who typically builds MCP servers and why that matters for reuse.

## The one-sentence version

MCP is a communication layer that lets CLD reach context and tools living in other systems, without your application having to hand-write the integration code for each of those systems. The defining move is a shift of responsibility: instead of your server owning every tool definition and every tool implementation, that work moves into specialized MCP servers, and your application connects to them.

That sentence is worth unpacking slowly, because almost everything else in this course is a consequence of it.

## The picture you will see everywhere

The standard architecture diagram has three kinds of boxes. On one side is your application — the chat product, agent, or backend you are building — which contains an MCP **client**. On the other side are one or more MCP **servers**. Each server holds some combination of **tools** (actions), **prompts** (pre-written instruction templates), and **resources** (readable data), and each server is a front door to some outside service: a code host, a database, a document store, a ticketing system.

Two things about this picture matter immediately. First, the client lives inside your application; it is the component that speaks the protocol on your behalf. Second, a server is not a general-purpose backend. It is a focused adapter whose whole job is to present one external system's capabilities in the standard shape. When people say "connect CLD to GitHub," the MCP way of saying it is: run or connect to a GitHub MCP server, and let your client talk to it.

## The problem: integration code multiplies

Consider building a chat interface where users ask CLD questions about their GitHub data — for example, asking which pull requests are open across all of their repositories. CLD cannot answer that from memory; it needs tools that call GitHub's API.

Now count what "tools that call GitHub's API" actually means. GitHub is enormous: repositories, pull requests, issues, projects, actions, releases, teams, and much more. For CLD to use any of that surface, someone has to write, for each capability, a tool schema (the name, description, and argument definitions the model reads) and a function (the code that executes the call, handles authentication, paginates, and shapes the result). Eight tools means eight schemas and eight functions; a serious integration means dozens.

And writing them once is the cheap part. You also test them, and you maintain them as the upstream API evolves, as your own product changes, and as you discover which descriptions make the model choose tools correctly. Multiply that by every external system your users ask for — GitHub this quarter, a CRM next quarter, an internal database after that — and integration code becomes the product, crowding out the features you actually set out to build.

This is the burden MCP exists to remove: not the existence of integrations, but the fact that every application was re-implementing the same ones privately.

## How MCP removes the burden

With MCP, the tool definitions and their execution move out of your server and into a dedicated MCP server for that external system. A GitHub MCP server already contains the tools for repositories, pull requests, and issues, each with its schema and implementation, and it talks to GitHub's API directly. Your application does not author those tools at all. It connects its client to the server, asks what is available, and passes the discovered tool definitions along to CLD.

Notice what changed and what did not. CLD still decides which tool to call and with what arguments — that part is unchanged. What changed is **who wrote the tools** and **where they run**. The expertise about GitHub's API — its endpoints, its pagination, its error shapes — now lives in one reusable component instead of being re-derived inside every application that wants GitHub access.

A useful analogy: direct integration is like every appliance manufacturer inventing its own plug. MCP is the wall socket. The appliance (your application) and the power source (the external service) each conform to a standard once, and then any combination works.

## What an MCP server actually is

An MCP server is a program that provides access to data or functionality implemented by an outside service, exposing that access as tools, prompts, and resources in a standardized way. Three properties follow from that definition:

1. **It wraps something.** A server almost always sits in front of an existing system — an API, a database, a filesystem, a SaaS product — and translates between the protocol and that system's native interface.
2. **It is self-describing.** Because the exposure is standardized, a client can connect to a server it has never seen, enumerate its tools, prompts, and resources, and use them without custom code. Discovery is part of the protocol, not documentation you read on the side.
3. **It owns the details.** Authentication to the upstream service, request construction, and result shaping are the server's problem. Your application deals in protocol messages, not in each vendor's quirks.

In the GitHub example, the server might expose a tool for listing repositories. Your server sends a protocol request; the MCP server turns it into GitHub API calls and returns the result. From your application's perspective, GitHub has become just another set of well-described tools.

## Who builds MCP servers?

Anyone can. That openness is deliberate, and in practice two kinds of authors dominate:

- **Service providers themselves**, who publish official servers for their own platforms. A cloud provider, for instance, can ship a server exposing tools for its services, maintained by the people who know those services best.
- **Application teams**, who build servers for internal systems — the company wiki, the deployment pipeline, the support database — so that every internal Al tool can reuse the same integration.

Either way, the economic point is the same: an integration written once, in the standard shape, can be consumed by many applications. When you evaluate whether to build a server yourself, the first question is always whether a maintained one already exists.

## Two distinctions that prevent most confusion

### MCP versus calling APIs directly

If you call an API directly from your application, you are the author of everything CLD sees: every tool schema, every description, every function. That can be the right choice for a small, bespoke capability. MCP's offer is that the schemas and functions come already defined by the server, so your work shrinks to connecting and orchestrating. The trade is control for leverage: you accept the server author's choices about which operations exist and how they are described, in exchange for not writing and maintaining them.

### MCP versus tool use

These are complementary, not competing. **Tool use** is the mechanism by which CLD requests that a tool be run — the model emits a structured call, your code executes it, and the result goes back into the conversation. **MCP** is about where tool definitions and implementations come from and how they are delivered to your application. In an MCP system, tool use still happens exactly as before; the difference is that the tools CLD is choosing among were supplied by a server rather than hand-written in your codebase. If someone says "we already use tools, so we don't need MCP," they are conflating the calling mechanism with the supply chain.

## Why this matters beyond convenience

It is tempting to file MCP under "saves typing," but the deeper effect is architectural. Standardized, discoverable capabilities mean an application can gain new abilities by configuration — connecting another server — rather than by shipping new integration code. It also means capability quality improves centrally: when a server author sharpens a tool description so models pick it more reliably, every connected application benefits. And it draws a clean boundary for credentials and permissions: the server holds access to the external system, scoped to what it exposes, instead of every application holding raw API keys for everything.

The rest of this course builds the pieces one at a time: how clients and servers exchange messages, how to define tools, resources, and prompts in a server of your own, how to test with the Inspector, and how to write the client side inside an application.

## Key takeaways

- MCP is a communication layer that gives CLD context and tools without bespoke integration code per system.
- The core move is shifting tool definitions and execution from your application into specialized MCP servers.
- A server wraps an outside service and exposes tools, prompts, and resources in a standard, discoverable shape.
- Anyone can build a server; providers often publish official ones, which is where much of the reuse comes from.
- MCP is not direct API calling (you stop authoring the tools) and not tool use (that is still how CLD invokes them).

---

**Next:** [Lesson 2: MCP clients](../02-mcp-clients/README.md) · [Module overview](../../README.md)
