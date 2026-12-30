# 2.3 Distribute tools across agents and configure tool choice

> **Source:** Task statement 2.3 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material, not Anthropic's text.

## Objectives

By the end of this lesson you should be able to:

- Explain why tool count degrades agent reliability and scope each agent's toolset to its role.
- Handle legitimate cross-role needs with narrow tools instead of broad capability grants.
- Constrain generic, powerful tools into specific, validated ones.
- Choose among `tool_choice` settings — `auto`, `any`, and forced selection — based on how much freedom a step genuinely has.
- Recognize the failure modes of over-distribution and of leaving tool choice on autopilot in a pipeline.

## More tools make an agent worse

It is tempting to treat tools like permissions in a generous mood: give every agent everything, and it will use what it needs. In practice the opposite happens. Every tool you add makes each selection decision a harder classification problem — eighteen tools present far more near-neighbors to confuse than five do — and, more subtly, **a tool's mere presence suggests using it**. Agents misuse tools outside their specialization not because they were instructed to, but because the capability was sitting there and using it looked helpful.

Consider a research pipeline with a synthesis agent whose job is to combine findings that search subagents already gathered. Hand that synthesis agent a web search tool "just in case," and sooner or later it will search on its own: duplicating work already done, pulling in sources nobody vetted, and producing a report whose claims cannot be attributed to the pipeline's controlled process. Nothing malfunctioned. The architecture said synthesis happens from gathered evidence; the toolset said searching is also your job. The toolset wins, because it is concrete where instructions are abstract.

## Role-scoped toolsets

The remedy is to distribute tools by role: each agent receives only what its job requires, typically around four or five tools. A research pipeline might look like this:

| Agent | Role | Tools |
| --- | --- | --- |
| Coordinator | Decompose the question, delegate, assemble | `delegate_task`, `read_results` |
| Search subagent | Find and fetch sources | `web_search`, `fetch_page`, `extract_text` |
| Analysis subagent | Compare and verify claims | `read_source`, `compare_claims`, `flag_conflict` |
| Synthesis agent | Write the final report from findings | `read_findings`, `verify_fact`, `write_report` |

Scoping buys three things at once. Selection gets easier, because fewer tools compete and the ones present are clearly differentiated. Behavior gets more predictable, because whole categories of off-role action become impossible rather than merely discouraged. And the security surface shrinks: an agent that cannot call a destructive or exfiltrating tool cannot be talked into calling it, which matters when tool inputs or retrieved content may contain adversarial instructions. Least privilege is as good an idea for agents as it is for services.

Scoping is a design act, not just subtraction. When you define an agent, write down its job in one sentence, then admit a tool only if that sentence requires it. If you find yourself adding a tool "in case it helps," that is the signal to stop — helpfulness without a role boundary is exactly the failure mode you are designing against.

## Cross-role needs: narrow bridges, not open gates

Strict scoping occasionally collides with reality: the synthesis agent genuinely does need to check a date or a figure now and then, and routing every such check back through the coordinator adds latency and complexity. The answer is not to hand over the full search capability. It is to add **one narrow tool that covers the frequent case** — a `verify_fact` tool that takes a single claim and returns supported, contradicted, or unverifiable — and route anything more complex through the coordinator, where it belongs architecturally.

The same principle applies within a single agent: **constrain generic power into specific capability**. A raw `fetch_url` tool can retrieve anything — internal endpoints, arbitrary file hosts, URLs planted in untrusted content. A `load_document` tool that validates the URL against an allowlist of document sources, checks the content type, and returns extracted text does the job the agent actually has, with a fraction of the risk and far clearer selection semantics. Whenever you are about to expose a general-purpose primitive, ask what specific operation the agent needs it for, and expose that instead. The narrower tool is easier to describe, easier to choose correctly, and safer to get wrong.

## `tool_choice`: a dial between judgment and certainty

Distribution decides which tools an agent *can* call. `tool_choice` decides how strongly you steer whether and which it *must* call on a given turn. There are three settings that matter:

| Setting | Behavior | Use when |
| --- | --- | --- |
| `"auto"` | The model may call a tool or reply in plain text | Open conversation, where a text reply is a legitimate outcome |
| `"any"` | The model must call some tool, but chooses which | Output must be structured, but the type is not known in advance |
| `{"type": "tool", "name": "..."}` | The model must call that specific tool | A particular step must run, or must run first |

Think of it as a dial. At one end, `auto` trusts the model's judgment completely — right for a support chat where "thanks, that solved it" deserves a text reply, not a forced database lookup. In the middle, `any` guarantees structure without dictating content: a document-processing step that must classify each incoming item into one of several extraction schemas can force a tool call and let the model pick the schema that fits. At the far end, forced selection is a **sequencing guarantee**: force `extract_metadata` on the first turn of an enrichment pipeline, then handle subsequent steps in follow-up turns once the metadata exists.

```json
{
  "model": "CLD-sonnet-4-5",
  "tool_choice": { "type": "tool", "name": "extract_metadata" },
  "tools": ["..."],
  "messages": [{ "role": "user", "content": "Process this document: ..." }]
}
```

The canonical mistake is leaving `tool_choice` on `auto` inside a pipeline step where a conversational reply would break everything downstream. If the next stage parses a tool call and the model instead writes "Sure, I can help with that," your pipeline fails on a perfectly reasonable model behavior that you failed to rule out. Conversely, forcing a tool in an open-ended conversation produces stilted, over-eager tool calls when a sentence would have done. The question to ask per step is: *how much freedom does this step genuinely have?* Match the setting to the honest answer.

## Combining the two levers

Distribution and `tool_choice` compose. A well-designed pipeline step often uses both: a small, role-scoped toolset *and* a forced or `any` setting, so the model chooses among few options and cannot choose none. A conversational agent uses the opposite combination: a moderately sized toolset with `auto`, because declining to call a tool is frequently the correct move.

A few practical cautions round out the picture:

- **Forcing a call does not guarantee good arguments.** `tool_choice` controls selection, not input quality; schema design and validation errors (the previous lesson) still carry that load.
- **`any` with a bloated toolset is the worst of both worlds** — a guaranteed call chosen from too many confusable options. Shrink the set first.
- **Changing the toolset mid-conversation has costs.** Tool definitions sit at the front of the context; swapping them invalidates cached prefixes and can confuse an agent mid-task. Prefer stable toolsets per agent and separate agents per role.
- **Revisit distribution as roles evolve.** Toolsets accrete. Periodically check logs for tools an agent never calls (remove them) and tools it calls off-role (that is a scoping leak or a missing narrow bridge).

## Decision rules

When you are unsure how to distribute a capability, three questions usually settle it. First, whose job sentence requires this tool? If no agent's does, the tool may not need to exist. Second, if two agents want it, is one of them actually doing the other's job — and should the work move instead of the tool? Third, can the capability be narrowed to the specific operation needed, so that even misuse is bounded? Answer those honestly and the toolset designs itself: small, role-shaped, with narrow bridges where reality demands them and `tool_choice` set to exactly as much certainty as each step requires.

## Key takeaways

- Tool count degrades reliability: more tools mean harder selection and more off-specialization misuse, because a tool's presence suggests using it.
- Scope each agent's toolset to its role — typically four or five tools — gaining easier selection, predictable behavior, and a smaller security surface.
- For frequent cross-role needs, add one narrow tool (such as `verify_fact`) and route complex cases through the coordinator; constrain generic primitives like `fetch_url` into validated, specific tools like `load_document`.
- `tool_choice` is a dial: `auto` for open conversation, `any` when structure is guaranteed but type is unknown, forced selection when a specific step must run first.
- Never leave `auto` on a pipeline step where a text reply would break downstream processing, and never force calls where a sentence would do.

---

**Previous:** [2.2 Structured error responses for MCP tools](../02-2-2-structured-errors/README.md) · **Next:** [2.4 Integrate MCP servers into CLD Code and agent workflows](../04-2-4-mcp-integration/README.md) · [Module overview](../../README.md)
