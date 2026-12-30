# Introducing MCP

> **Source:** [Introducing MCP on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/introducing-mcp) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain what the Model Context Protocol (MCP) is and what problem it removes.
- Describe the basic architecture: an MCP client inside your application talking to MCP servers that wrap outside services.
- Explain why hand-writing tools for a large service does not scale.
- Distinguish MCP from calling an API directly, and from tool use itself.
- Say who authors MCP servers and why that matters for reuse.

The Model Context Protocol is a communication layer that gives CLD context and tools without asking you to write a pile of integration code first. The idea to hold onto is simple: MCP moves the work of defining and running tools out of your server and into specialized MCP servers.

When you first look at MCP diagrams, you'll usually see the same basic picture. An MCP client — that's your server — connects to one or more MCP servers. Those servers hold tools, prompts, and resources, and each one acts as an interface to some outside service.

## Understanding MCP Through a Real Example

Let's say you're building a chat interface where users can ask CLD about their GitHub data. A user asks something like "What open pull requests are there across all my repositories?" To answer that, CLD needs tools that can reach GitHub's API.

Without MCP, you have to build those GitHub tools yourself. At a minimum you'd write a tool to list repositories and another to list pull requests — and for each one, you write both the schema CLD sees and the function that actually calls GitHub. That works, but notice what you've signed up for: every piece of GitHub functionality you want to support becomes a schema plus an implementation in your codebase.

## The Tool Function Problem

Now think about how big GitHub actually is. Repositories, pull requests, issues, projects, files, commits, branches, search, releases — the surface area is enormous. A genuinely useful GitHub chatbot might need tools like `get_repos`, `search_issues`, and `create_file`, and that's just the beginning. You could easily end up authoring dozens of tools.

Each of those tools needs two things from you: a schema definition that describes it well enough for CLD to use it correctly, and a function implementation that calls the API, handles errors, and formats the result. That's a lot of code to write, test, and maintain — and it keeps needing maintenance as the upstream API evolves.

There's a deeper problem, too. None of this work is specific to your product. Every team building a GitHub-aware assistant writes roughly the same tools. The same integration gets authored over and over by every consumer, and that duplication is exactly the burden MCP is designed to remove.

## How MCP Solves This

MCP shifts the burden of tool definitions and execution from your server to MCP servers. Instead of you writing all those GitHub tools, they're authored and executed inside a dedicated MCP server.

The MCP server acts as a wrapper around GitHub's functionality. It provides pre-built tools — schemas and functions already written — that you can use without implementing them yourself. Your application contains the counterpart, an MCP client. The client connects to the server, asks what it offers, and relays requests and results between your application and that server. When CLD wants to call a tool, the client forwards the request to the server that owns the implementation, and the result flows back the same way.

So in the GitHub example, the shape looks like this: your server holds the MCP client, the client connects to a GitHub MCP server, and that server calls GitHub's API. The tools for listing repositories, searching issues, or creating files live inside the MCP server, written once by whoever maintains it.

This is the real payoff. MCP servers package complex integrations into reusable components that any application can connect to. Instead of every application hand-writing integrations with every service, each service gets wrapped once, and each application implements one client. The work of wrapping GitHub, a database, a file system, or an internal company service is done once and shared by everyone who connects.

## Common Questions About MCP

Three questions come up again and again when people first meet MCP, so let's take them in turn.

Anyone can create an MCP server implementation. Often, service providers themselves will release official ones — a cloud provider might ship a server exposing its various services, for example, because they're best placed to keep it current as their API changes. Your own team can do the same for an internal system, so every internal Al tool reaches it through one governed interface instead of each team writing its own connector.

### How is MCP Different from Direct API Calls?

If an MCP server ultimately calls GitHub's API, why not just call that API yourself? You can — but then you're back to authoring the tool layer. Direct API access gives you endpoints; CLD needs tools, which means schemas describing each operation in terms a model can reason about, plus the code that executes them. MCP servers provide those tool schemas and functions already defined for you. What you save isn't the API call itself — it's the implementation and maintenance work around it.

### Isn't MCP Just Tool Use?

This is a common misconception. MCP and tool use are complementary, but they're different concepts. Tool use is the mechanism by which CLD requests that a function be run and receives its result, and that mechanism doesn't change. MCP is about who does the work of creating and maintaining the tools. With plain tool use, you write the schemas and functions yourself. With MCP, someone else has already written them and packaged them inside a server your client connects to. CLD still sees tools and calls them the same way — MCP changes the supply chain, not the interaction.

The key insight is that MCP servers provide tool schemas and functions already defined for you, eliminating the need to build and maintain complex integrations yourself. Over the rest of this section, you'll build both sides of the architecture — a document-management MCP server and a CLI chatbot whose client connects to it — so you can see exactly how discovery, tool routing, resources, and prompts work in practice.

## Key takeaways

- MCP is a standard protocol that moves tool definitions and execution out of your application into dedicated MCP servers wrapping outside services.
- Hand-writing tools for a large service means authoring and maintaining a schema plus implementation for every operation; MCP makes that work reusable across applications.
- Your application holds an MCP client, which discovers what servers offer and relays CLD's tool requests to the server that owns them.
- Anyone can author a server; service providers often ship official ones, which keeps integrations maintained by the people who know the API best.
- MCP differs from direct API calls because the tool schemas and functions come pre-built, and it differs from tool use because tool use is the calling mechanism while MCP is about who supplies the tools.

---

**Previous:** [Lesson 46: Code execution and the Files API](../46-code-execution-and-the-files-api/README.md) · **Next:** [Lesson 48: MCP clients](../48-mcp-clients/README.md) · [Back to module overview](../../README.md)
