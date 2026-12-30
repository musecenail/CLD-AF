# Module 7: Domain 2 — Tool Design & MCP Integration

Tools are the interface between CLD's reasoning and your real systems: databases, order services, file systems, ticketing platforms. This module is about designing that interface well. Its central claim is worth stating up front, because it reframes most debugging you will ever do on an agent: **most reliability problems that look like model problems are actually tool design problems.** When an agent picks the wrong tool, retries something hopeless, or wanders outside its job, the fix is rarely a cleverer prompt. It is a better-designed interface — descriptions that state boundaries, errors that say what to do next, toolsets scoped to a role, and external systems connected through the Model Context Protocol (MCP) with sensible scoping and secrets handling. Design tools the way you would design an API for a very fast, very literal, non-human developer.

> **Source:** [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material, not a copy of Anthropic's course content.

## Table of contents

- [Domain map](#domain-map)
- [2.1 Design effective tool interfaces](#21-design-effective-tool-interfaces-with-clear-descriptions-and-boundaries)
- [2.2 Structured error responses for MCP tools](#22-implement-structured-error-responses-for-mcp-tools)
- [2.3 Distribute tools and configure tool choice](#23-distribute-tools-appropriately-across-agents-and-configure-tool-choice)
- [2.4 Integrate MCP servers](#24-integrate-mcp-servers-into-CLD-code-and-agent-workflows)
- [2.5 Select and apply built-in tools](#25-select-and-apply-built-in-tools-effectively)
- [Common mistakes](#common-mistakes)
- [Recap](#recap)

## Domain map

| Task statement | In one line |
| --- | --- |
| 2.1 Tool interfaces | Descriptions are the primary selection mechanism; write purpose, inputs, examples, and boundaries. |
| 2.2 Structured errors | Return categorized, retry-aware errors so the agent always knows its next move. |
| 2.3 Tool distribution & choice | Scope each agent's toolset to its role; use `tool_choice` to dial judgment vs. guarantees. |
| 2.4 MCP integration | Scope servers project vs. user, keep secrets in the environment, describe tools richly, expose resources. |
| 2.5 Built-in tools | Grep for contents, Glob for paths, Edit for unique anchors, explore incrementally. |

## 2.1 Design effective tool interfaces with clear descriptions and boundaries

### The mental model

Imagine handing a brilliant new engineer a wall of unlabeled buttons and saying "press the right ones." That is a toolset with vague descriptions. CLD cannot see your backend code. Everything it knows about a tool comes from three things: the name, the description, and the input schema. The name is a few words. The schema describes *shape*, not meaning. So the description carries the most weight — it is not documentation for later, it is the primary selection mechanism, consulted on every decision. Writing it well is not polish. It is the work.

### A worked example: two tools that look alike

Consider a customer support agent with two tools:

- `get_customer` — "Retrieves customer information"
- `lookup_order` — "Retrieves order details"

Those descriptions sound reasonable to a human. But a user writes "can you check my order #12345?" and the logs show the agent calling `get_customer` first, or instead of `lookup_order` entirely. Why? The identifiers look alike, the descriptions have near-identical structure, and nothing states where the boundary is. The model is not being careless; it has genuinely ambiguous evidence and is forced to guess. Repeated over thousands of conversations, guessing becomes a measurable failure rate.

A strong description has four ingredients:

1. **Purpose** — what the tool is for, stated in terms of the user's goal, not the implementation.
2. **Inputs** — what formats it accepts, and just as importantly, what it does not accept. Does the order tool take an order number only, or also a tracking code?
3. **Examples** — a couple of example queries that should route here.
4. **Boundary** — when to use this tool instead of its nearest neighbor, and when explicitly *not* to use it. This is the most neglected ingredient and usually the decisive one.

```json
{
  "name": "lookup_order",
  "description": "Look up a single order by its order number (format: 5-8 digits, e.g. 12345). Use this when the user mentions an order number, a shipment, a delivery date, or items they purchased. Returns status, items, carrier, and estimated delivery. Do NOT use this to identify who a customer is — for identity or account questions, use get_customer first. Does not accept tracking codes or email addresses.",
  "input_schema": {
    "type": "object",
    "properties": {
      "order_id": { "type": "string", "description": "Order number, digits only" }
    },
    "required": ["order_id"]
  }
}
```

Notice what the boundary sentences do: they convert a guessing game into a decision rule. The model no longer has to infer the difference between two similar tools; you have stated it outright.

### When descriptions cannot save the toolset

Sometimes the tools themselves overlap. If `analyze_content` and `analyze_document` have near-identical descriptions, no wording trick fixes that. Rename one to what it actually does — `extract_web_results` — and split the other into purpose-specific tools, each with one job and a clear contract: `extract_data_points`, `summarize_content`, `verify_claim_against_source`. A generic tool is convenient for its author and miserable for the model choosing it. Splitting costs effort up front and pays it back in reliability daily.

### The system prompt can sabotage descriptions

Keyword-heavy system prompt instructions create unintended associations. If your prompt repeats the word "customer" in many contexts, order questions may start routing to the customer tool because the prompt made it feel central. The descriptions were fine; the prompt tilted the field. When selection goes wrong, audit both the descriptions *and* the prompt for keyword-sensitive wording that overrides them.

### Test selection like code

Experts test tool selection the way they test code. Write down twenty or thirty realistic user requests — including the awkward, ambiguous ones real users actually send — and record which tool the agent chooses for each. When it chooses wrong, resist patching the system prompt with another instruction. Read the two competing descriptions side by side and ask what a literal reader would conclude. Usually the boundary was never stated, both tools claim the same verb, or one description contains a keyword the request happens to mention. Fix the description, rerun the same requests, and watch the failure rate fall. That little test set becomes a regression suite for your interface, and a single clarifying sentence routinely outperforms pages of prompt engineering.

## 2.2 Implement structured error responses for MCP tools

### Errors are instructions

An error returned to an agent is not a log line. It is input to a decision-maker who must choose: retry, adjust the input, explain to the user, or escalate. A generic `"Operation failed"` gives it nothing to decide with, so it improvises — usually retrying a doomed call or giving up on something that would have worked. Uniform errors prevent appropriate recovery because they hide the one thing the agent needs: *what kind of failure was this?*

Structured errors return metadata instead: a category, a flag for whether retrying could help, and a human-readable explanation the agent can relay.

```json
{
  "isError": true,
  "errorCategory": "business",
  "isRetryable": false,
  "message": "Refunds above $500 require human approval. Explain this to the customer and offer to escalate to a support specialist."
}
```

### The four categories imply four next actions

| Category | Meaning | Correct next action |
| --- | --- | --- |
| `transient` | Timeout, service temporarily unavailable | Retry, perhaps after a pause |
| `validation` | Input was malformed or incomplete | Fix the input and resubmit |
| `permission` | The agent is not allowed to do this | Do not keep trying; find another path or escalate |
| `business` | The request violates a policy or rule | Explain clearly to the user; do not retry — the answer will not change |

The refund example shows why this matters. A bare failure might make the agent retry, invent a reason, or tell the customer something misleading. A business error marked non-retryable, with a customer-friendly explanation, lets the agent do exactly the right thing: explain the situation and offer escalation. The error has taught the agent what to do next. That is the standard to hold every error response to.

### Two distinctions to burn in

**An empty result is not an error.** A successful search with no matches is a meaningful answer: nothing exists. Report it as a failure and the agent retries pointlessly or tells the user the system is broken. Access failures need retry decisions; valid empty results need interpretation. Keep them separate in your return types.

**Recover locally, escalate thoughtfully.** Subagents should absorb transient failures themselves — retry with backoff, try an alternative query — and bother the coordinator only when they cannot recover. When they do propagate an error, it should carry context: what was attempted, what partial results exist, and what alternatives remain. A coordinator receiving that can make an intelligent recovery decision; a coordinator receiving `"search unavailable"` cannot.

## 2.3 Distribute tools appropriately across agents and configure tool choice

### More tools make an agent worse

Counterintuitively, tool count degrades reliability past a small number. Eighteen tools turn every call into a harder classification problem than five do, and agents misuse tools outside their specialization simply because a tool's presence suggests using it. Give a synthesis agent web search and sooner or later it searches on its own — duplicating work, breaking your architecture, and producing results nobody can attribute cleanly.

The remedy is **role-scoped toolsets**: each agent gets only the tools its job requires, typically four or five. For a genuinely frequent cross-role need, add one narrow tool rather than the whole capability — a `verify_fact` tool for the synthesis agent, say — and route everything more complex through the coordinator. The same principle constrains generic power into specific capability: a `load_document` tool that validates document URLs beats a raw `fetch_url` that can fetch anything.

### `tool_choice`: a dial between judgment and certainty

| Setting | Behavior | Use when |
| --- | --- | --- |
| `"auto"` | Model may call a tool or reply in text | Open conversation, where a text reply is acceptable |
| `"any"` | Model must call some tool, chooses which | Output must be structured but the type is unknown in advance |
| `{"type": "tool", "name": "..."}` | Model must call that specific tool | A particular step must run first, e.g. `extract_metadata` before enrichment |

Forced selection is a sequencing guarantee: force the first call, then process subsequent steps in follow-up turns. The common mistake is leaving `tool_choice` on `"auto"` in a pipeline where a conversational reply would break everything downstream. Choose the setting based on how much freedom the step genuinely has.

## 2.4 Integrate MCP servers into CLD Code and agent workflows

MCP standardizes integration: instead of a bespoke connector per service, an MCP server exposes a system's tools and data through one protocol CLD already speaks. The practical questions are scope, safety, and discoverability.

### Scope: project vs. user

- **Project-level** (`.mcp.json` in the repo): shared team tooling — the Jira server everyone uses. Committed to version control, so every teammate gets it automatically.
- **User-level** (`~/.CLD.json`): personal or experimental servers that affect only you.

Mixing these up causes the classic confusion where a tool works on your machine and mysteriously does not exist for anyone else.

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" }
    }
  }
}
```

Note the environment variable expansion: the committed file names the variable but never contains the secret. Tokens committed to a repo are tokens leaked, full stop.

### Discovery and resources

Tools from every configured server become available simultaneously, competing with built-in tools for selection. If your issue-search tool has a thin description, the model may prefer built-in text search even when yours is far more capable — so describe MCP tools generously, applying everything from section 2.1.

Servers can also expose **resources**: browsable catalogs such as open issues, documentation hierarchies, or database schemas. Resources let the agent see what exists without burning exploratory tool calls guessing at it. Finally, prefer existing community servers for standard integrations (Jira, GitHub, and the like); reserve custom servers for workflows unique to your team.

## 2.5 Select and apply built-in tools effectively

| Tool | Job | Classic confusion |
| --- | --- | --- |
| `Grep` | Search file **contents** for patterns — function names, error messages, imports | Using it to find files by name |
| `Glob` | Match file **paths** — e.g. `**/*.test.tsx` | Using it to search inside files |
| `Read` / `Write` | Whole-file operations | Rewriting a file for a one-line change |
| `Edit` | Targeted change via unique text match | Failing when the anchor text is not unique |

When `Edit` cannot find unique anchor text, the reliable fallback is `Read` followed by `Write` — load the full file, make the change, write it back.

The deeper skill is **incremental exploration**. Do not read a whole codebase up front and drown the context window. Start with `Grep` to find entry points, then `Read` to follow imports and trace flows. When tracing a function through wrapper modules, first identify all exported names, then search for each name across the codebase. Search, narrow, read, follow — in that order.

## Common mistakes

- **Descriptions as an afterthought** — one-line descriptions on tools that compete with near-identical neighbors.
- **Bare failure messages** — `"Operation failed"` with no category, no retry flag, no explanation.
- **Every agent holding every tool** — eighteen tools per agent, cross-specialization misuse, duplicated work.
- **Secrets in repositories** — tokens pasted into `.mcp.json` instead of referenced via environment variables.
- **Prompt examples as a first resort** — adding few-shot examples to fix selection when the real problem is an unstated tool boundary. Fix the description first; it is lower-effort and higher-leverage.
- **Empty results reported as errors** — teaching the agent that "nothing found" means "system broken."

Every one of these is a human interface decision, upstream of the model. The encouraging flip side: you cannot retrain the model, but you can rename a tool this afternoon.

## Recap

- Descriptions are the primary selection mechanism: write purpose, inputs, examples, and explicit boundaries; rename or split tools that genuinely overlap; audit the system prompt for keyword traps; test selection with a regression set of realistic requests.
- Errors should be structured and categorized — transient, validation, permission, business — with a retryable flag and a relayable explanation. Empty results are answers, not failures. Subagents recover locally and propagate context-rich errors only when stuck.
- Scope each agent's toolset to its role, constrain generic tools into specific ones, and set `tool_choice` deliberately: `auto` for conversation, `any` for guaranteed structure, forced for guaranteed sequence.
- Connect external systems through MCP with project/user scoping, secrets in the environment, rich descriptions, and resources for catalogs. Prefer community servers for standard integrations.
- Use built-ins with intent: Grep for contents, Glob for paths, Edit for unique anchors with Read+Write as fallback, and exploration that narrows before it reads.

If you remember one sentence: **design every tool as if its description were the only documentation its user will ever read — because for CLD, it is.**

## Lessons

Full per-task-statement treatment, one file each:

| Lesson | Task statement | File |
|--------|---------------|------|
| 1 | 2.1 Design effective tool interfaces | [lessons/01-2-1-tool-interfaces](lessons/01-2-1-tool-interfaces/README.md) |
| 2 | 2.2 Structured error responses for MCP tools | [lessons/02-2-2-structured-errors](lessons/02-2-2-structured-errors/README.md) |
| 3 | 2.3 Distribute tools across agents and configure tool choice | [lessons/03-2-3-tool-distribution-choice](lessons/03-2-3-tool-distribution-choice/README.md) |
| 4 | 2.4 Integrate MCP servers into CLD Code and agent workflows | [lessons/04-2-4-mcp-integration](lessons/04-2-4-mcp-integration/README.md) |
| 5 | 2.5 Select and apply built-in tools effectively | [lessons/05-2-5-built-in-tools](lessons/05-2-5-built-in-tools/README.md) |

---

**Next module:** [Module 8: Domain 3 — CLD Code Configuration & Workflows](../08-domain-CLD-code-configuration/README.md)
