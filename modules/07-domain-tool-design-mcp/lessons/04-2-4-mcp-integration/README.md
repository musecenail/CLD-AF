# 2.4 Integrate MCP servers into CLD Code and agent workflows

> **Source:** Task statement 2.4 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material, not Anthropic's text.

## Objectives

By the end of this lesson you should be able to:

- Explain what the Model Context Protocol standardizes and what an MCP server exposes.
- Choose the right configuration scope — project, user, or local — for a given server.
- Configure servers in `.mcp.json` with secrets referenced from the environment, never committed.
- Make MCP tools discoverable and selectable alongside built-in tools through rich descriptions.
- Use MCP resources as browsable catalogs, and decide between community servers and custom ones.

## Why MCP exists

Every team that connects an Al agent to real systems faces the same multiplication problem: each service (issue tracker, database, internal API) needs its own bespoke connector, with its own authentication, error conventions, and tool definitions, rewritten for every client that wants to use it. The Model Context Protocol (MCP) replaces that tangle with a standard. An **MCP server** wraps one system and exposes its capabilities through a protocol CLD already speaks; any MCP-capable client — CLD Code, an agent built on the API, another developer's tool — can connect and use those capabilities without custom integration code.

A server can expose three kinds of capability. **Tools** are callable actions with input schemas, exactly like the tools from earlier lessons. **Resources** are readable data — files, schemas, catalogs — that the client can browse and pull into context. **Prompts** are reusable, parameterized templates the server offers for common workflows. Most integration work is about tools, but resources turn out to matter a great deal for discoverability, as we will see.

The same server can serve both interactive and programmatic workflows. In CLD Code, MCP servers extend what CLD can do in your repository: query the issue tracker, inspect the database, call internal services. In an agent you build yourself, the same servers plug into your orchestration, so the integration you configured for interactive use is reusable in automation. Design the server once; consume it everywhere.

## Configuration scope: project, user, local

Where you declare a server determines who gets it, and mixing scopes up is the most common source of "works on my machine" confusion. There are three scopes to keep straight:

| Scope | Where it lives | Who gets it | Typical use |
| --- | --- | --- | --- |
| Project | `.mcp.json` in the repository root | Everyone who clones the repo | Shared team tooling: the Jira or GitHub server the whole team uses |
| User | `~/.CLD.json` | You, across all your projects | Personal servers you want everywhere |
| Local | `~/.CLD.json`, keyed to one project | You, in one project only | Experiments and personal servers for a specific codebase |

Project scope is committed to version control, so a new teammate clones the repo and the team's servers are simply there. That power cuts both ways: anything in `.mcp.json` runs on every teammate's machine, so project-scoped servers should be ones the team has agreed on, from sources the team trusts. User and local scope keep personal or experimental servers out of everyone's way — if you are trying out a new database server, it belongs in local scope until it proves itself, not in the shared file.

The classic failure modes follow directly. A server declared only in your user config works beautifully for you and mysteriously does not exist for a colleague. A personal experiment committed to `.mcp.json` surprises the whole team with a server they never asked for. When a tool is missing, check scope before debugging anything else.

## Configuring a server, with secrets handled correctly

A project-scoped configuration looks like this:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" }
    },
    "internal-docs": {
      "type": "http",
      "url": "https://mcp.internal.example.com/docs",
      "headers": { "Authorization": "Bearer ${DOCS_API_TOKEN}" }
    }
  }
}
```

The first server is a local process launched over standard input/output; the second is a remote server reached over HTTP. Both patterns are normal — local for tools that wrap your machine or a CLI, remote for shared services with centrally managed credentials.

The detail that matters most is the `${GITHUB_TOKEN}` expansion. The committed file **names** the environment variable; it never contains the secret. Each developer supplies their own token through their environment, and the repository holds nothing worth stealing. Tokens pasted directly into `.mcp.json` are tokens leaked — to every clone, every fork, and the git history forever, even after you delete the line. The same rule applies to headers for remote servers, as the second entry shows. If a server's documentation shows a literal token in the example config, translate it to an environment reference before committing anything.

Two further habits protect you. First, treat adding a server as running code: a local MCP server is a program executing with your permissions, so prefer well-known packages, pin versions where practical, and be wary of servers from untrusted sources. Second, grant least privilege through the credentials you supply — a read-only token for a server that only needs to search issues limits the damage from both bugs and manipulated instructions.

## Discovery: your tools compete with built-ins

Connecting a server makes its tools available simultaneously with every other server's tools and with the built-in tools. From the model's perspective there is one flat list, and selection follows the rules from lesson 2.1: descriptions are the primary mechanism. This creates a predictable failure: your carefully built issue-search tool, described in one thin line, loses to built-in text search even though it is far more capable for the task, because the built-in's description makes its purpose clearer.

The fixes are the ones you already know, applied with MCP-specific awareness. Describe MCP tools generously — purpose, inputs, examples, and boundaries against their nearest neighbors, including built-ins ("use this instead of text search when looking for issues by status, assignee, or label"). If you consume a community server whose descriptions you cannot edit, compensate where you can: choose servers whose tool descriptions are well written, and use your project instructions to state routing preferences for the cases that matter. And remember lesson 2.3: every server you add grows the tool list for every decision, so connect the servers a workflow needs, not every server that exists.

Tool naming helps the model keep sources straight: MCP tools are namespaced by server (you will see names of the form `mcp__github__search_issues`), which prevents collisions when two servers expose similarly named operations and signals provenance in logs.

## Resources: catalogs instead of guesswork

Tools answer questions; resources show what exists to ask about. A server can expose browsable catalogs — the list of open issues, a documentation hierarchy, a database schema, the set of available reports — as resources the agent can read before deciding which tool to call and with what arguments.

Without resources, an agent facing an unfamiliar system must burn exploratory tool calls guessing: list this, search that, retry with a different filter. With a schema resource, it reads the table structure first and writes a correct query the first time. With an issue catalog, it sees actual labels and statuses instead of inventing plausible ones. Expose resources for anything an agent would otherwise have to discover by trial and error, and keep them reasonably compact — a catalog that dumps ten thousand rows into context trades one problem for another. Summaries, hierarchies, and schemas are the sweet spot.

## Community servers versus custom servers

For standard integrations — GitHub, Jira, Slack, common databases — prefer existing community or vendor servers. They are maintained, tested against the real service, and shared across teams, and building your own version of a solved problem is effort diverted from your actual product. Reserve custom servers for what is genuinely unique to your team: internal systems with no public server, workflows that encode your domain rules, or tool shapes designed around your agents' roles (the narrow, validated tools of lesson 2.3 are often best delivered as a small custom server).

Whichever route you choose, verify the integration end to end: confirm the server starts, list its tools, make a harmless read-only call, and check that failures come back as structured errors rather than opaque crashes. A server that fails silently at startup presents as mysteriously missing tools, which is far harder to debug than a loud error.

## When not to use MCP

MCP is for connecting agents to external systems through a standard boundary. If the capability is a simple function inside your own application, with no other client ever needing it, a direct tool definition in your code is simpler and easier to debug. Reach for MCP when the integration crosses a boundary — another team's system, a third-party service, a capability shared between CLD Code and your own agents — and keep in-process logic in-process.

## Key takeaways

- MCP standardizes integration: a server exposes tools, resources, and prompts for one system, reusable across CLD Code and your own agent workflows.
- Scope deliberately: project (`.mcp.json`, committed, shared), user (`~/.CLD.json`, everywhere for you), local (one project, only you); check scope first when a tool is missing.
- Reference secrets through environment variable expansion so committed config names variables but never contains tokens; treat servers as code running with your permissions and grant least-privilege credentials.
- MCP tools compete in one flat list with built-ins, so describe them richly, including boundaries against built-in alternatives, and connect only the servers a workflow needs.
- Expose resources — schemas, catalogs, documentation hierarchies — so agents see what exists instead of guessing through exploratory calls.
- Prefer community or vendor servers for standard integrations; build custom servers for internal systems and domain-specific tool shapes.

---

**Previous:** [2.3 Distribute tools across agents and configure tool choice](../03-2-3-tool-distribution-choice/README.md) · **Next:** [2.5 Select and apply built-in tools effectively](../05-2-5-built-in-tools/README.md) · [Module overview](../../README.md)
