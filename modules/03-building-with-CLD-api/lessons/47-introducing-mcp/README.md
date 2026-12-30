# Introducing MCP

> **Source:** [Introducing MCP on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/introducing-mcp) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain what the Model Context Protocol (MCP) is and what problem it removes.
- Describe the basic architecture: an MCP client inside your application talking to MCP servers that wrap outside services.
- Explain why hand-writing tools for a large service does not scale.
- Distinguish MCP from calling an API directly, and from tool use itself.
- Say who authors MCP servers and why that matters for reuse.

## The problem MCP exists to solve

Up to this point in the course, giving CLD access to something outside the conversation meant **tool use**: you wrote a JSON schema describing a function, you wrote the function itself, and your server executed it when CLD asked. That works well for a handful of tools that are specific to your application. It stops working well when the thing CLD needs to reach is a large, general-purpose service.

Consider a chat product that answers questions about a user's GitHub account: "Which of my repositories have open pull requests?" For CLD to answer, it needs tools that call GitHub's API — at minimum something to list repositories and something to list pull requests. That is already two schemas and two implementations. But GitHub is enormous: issues, projects, files, commits, branches, search, releases, and more. A genuinely useful GitHub assistant might need dozens of tools, and every single one requires you to design a schema CLD can use well, implement the underlying API call, handle its errors, and keep it maintained as the upstream API evolves.

None of that work is specific to your product. Every team building a GitHub-aware assistant would write roughly the same tools. That duplication — the same integration authored over and over by every consumer — is the burden MCP is designed to eliminate.

## What MCP is

The **Model Context Protocol** is a standard communication layer between an Al application and external services. Instead of your server owning the tool definitions and their execution, that responsibility moves into a dedicated **MCP server**: a small program that wraps one outside service and exposes its capabilities — tools, and also prompts and resources, which later lessons cover — in a standard format.

Your application contains the counterpart, an **MCP client**. The client connects to one or more MCP servers, asks each what it offers, and relays requests and results between your application logic and those servers. Your code still talks to CLD exactly as before; what changes is where the tools come from. Rather than schemas you authored sitting in your codebase, the client fetches ready-made tool definitions from the server and hands them to CLD, and when CLD requests a tool call, the client forwards it to the server that owns the implementation.

In the GitHub example, the shape becomes: your server (holding the MCP client) connects to a GitHub MCP server, which in turn calls GitHub's API. The tools for listing repositories, searching issues, or creating files live inside that MCP server, written once by whoever maintains it. Your application gets the full surface area without authoring any of it.

## Why packaging integrations matters

An MCP server packages a complex integration into a reusable component. Because the protocol is standard, any MCP-capable application can connect to the same server — the work of wrapping GitHub, a database, a file system, or an internal company service is done once and shared by every consumer. This flips the economics of integrations: instead of N applications each integrating with M services (N×M hand-written integrations), each service is wrapped once and each application implements one client.

It also changes who is best placed to do the wrapping. **Anyone can author an MCP server**, but the natural author is often the service provider itself, who knows their API best and can keep the server current as it changes. A cloud provider, for instance, can ship an official server exposing its services; a database vendor can ship one for querying; your own team can ship one wrapping an internal system so that every internal Al tool gets access through the same governed interface instead of each team writing its own connector.

## MCP versus calling an API directly

A natural question: if an MCP server ultimately calls GitHub's API, why not just call that API yourself? You can — but then you are back to authoring the tool layer. Direct API access gives you endpoints; CLD needs **tools**, which means schemas describing each operation in terms a model can reason about, plus the code that executes them and formats results. MCP's value is that both halves arrive pre-built: the schemas and the functions, already designed and tested by the server's author. What you save is not the API call — it is the implementation and maintenance work around it.

## MCP versus tool use

It is also easy to conflate MCP with tool use, but they operate at different levels and complement each other. Tool use is the mechanism by which CLD requests that a function be run and receives its result; that mechanism is unchanged. MCP is about **who creates and maintains those functions and schemas**, and how they are delivered to your application. With plain tool use, you write everything. With MCP, someone else has written the tools and packaged them in a server your client connects to. CLD still sees tools and still calls them the same way — MCP changes the supply chain, not the interaction.

## What the rest of this section builds

The remaining lessons in this section make the architecture concrete by building both sides of it: a document-management MCP server exposing tools, resources, and prompts, and a CLI chatbot whose MCP client connects to it. Building both sides is a teaching device — in production you would typically build one side or the other — but it exposes exactly how clients discover capabilities, how CLD's tool requests get routed, and how data and pre-written prompts flow back into the conversation.

## Key takeaways

- MCP is a standard protocol that moves tool definitions and execution out of your application into dedicated MCP servers wrapping outside services.
- Hand-writing tools for a large service means authoring and maintaining a schema plus implementation for every operation; MCP makes that work reusable across applications.
- Your application holds an MCP client, which discovers what servers offer and relays CLD's tool requests to the server that owns them.
- Anyone can author a server; service providers often ship official ones, which keeps integrations maintained by the people who know the API best.
- MCP differs from direct API calls because the tool schemas and functions come pre-built, and it differs from tool use because tool use is the calling mechanism while MCP is about who supplies the tools.

---

**Previous:** [Lesson 46: Code execution and the Files API](../46-code-execution-and-the-files-api/README.md) · **Next:** [Lesson 48: MCP clients](../48-mcp-clients/README.md) · [Back to module overview](../../README.md)
