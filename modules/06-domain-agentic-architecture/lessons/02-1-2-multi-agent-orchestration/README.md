# 1.2 Multi-agent orchestration

> **Source:** Task statement 1.2 from the official exam guide for CLD Certified Architect – Foundations. These are original study notes, not Anthropic's text. See the [CLD Certified Architect – Foundations certification](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification).

## Objectives

After this lesson you will be able to:

- Design a hub-and-spoke system in which a coordinator owns decomposition, delegation, routing, error handling, and the final answer.
- Decide dynamically which subagents a given request actually needs, instead of always running the full pipeline.
- Partition scope between subagents so coverage has neither wasteful duplication nor unowned gaps.
- Run a coverage loop: review synthesized output, spot thin areas, and re-delegate targeted follow-ups.
- Judge when a single agent is the better architecture, and what multi-agent structure costs you.

## Why more than one agent?

A single agent with many tools and a long task eventually suffers from attention dilution: too many concerns in one context, shallow treatment of each, and a transcript full of intermediate exploration crowding out the actual goal. Splitting work across specialized subagents attacks that problem directly. Each subagent gets a focused role, a clean context, and only the tools its role needs. A research system might have a web-search subagent, a document-analysis subagent, a synthesis subagent, and a report-writing subagent. A support system might have billing, technical, and account-change specialists.

But decomposition is not free. Every subagent boundary is a place where context must be packaged, results must be interpreted, and errors must be handled. The architecture below exists to make those boundaries disciplined rather than ad hoc.

## Hub-and-spoke: the coordinator owns the whole

The standard topology is **hub-and-spoke**. The coordinator sits at the center; subagents are spokes. All communication flows through the coordinator, and subagents never talk to each other directly.

The coordinator owns five responsibilities, and it is worth listing them because systems fail when one of them is left unowned:

1. **Decomposition** — breaking the request into sub-tasks with clear boundaries.
2. **Delegation** — choosing which subagent gets which sub-task, with what brief.
3. **Information routing** — deciding what each subagent needs to know, and carrying findings from one stage into the briefs of the next.
4. **Error handling** — deciding what happens when a subagent fails, times out, or returns something unusable: retry, reassign, narrow the scope, or proceed with partial results and say so.
5. **Aggregation** — synthesizing subagent outputs into one coherent final answer, resolving contradictions rather than stapling reports together.

What hub-and-spoke buys is observability and control. Every handoff passes through one place where it can be logged, inspected, and redirected. When the system produces a bad answer, you can replay the coordinator's decisions: how it decomposed, what it sent where, what came back, how it synthesized. In a mesh where agents message each other freely, that reconstruction is nearly impossible, and debugging becomes archaeology. The cost is that the coordinator is a bottleneck and a single point of judgment failure — which is why its prompt and its briefs deserve the most design attention in the system.

Think of the coordinator as an editor with a team of reporters. A good editor assigns stories, checks what comes back, notices what is missing, and sends people out again. A coordinator that merely forwards subagent output to the user is not coordinating; it is relaying, and the user gets disjoint fragments with duplicated introductions and unresolved contradictions.

## Dynamic selection: run what the request needs

A common beginner design is a fixed pipeline: every request goes through search, then analysis, then synthesis, then writing, regardless of what was asked. That wastes time and money on simple requests and can actively degrade answers — a straightforward factual question pushed through four specialists and a synthesis pass accumulates paraphrase and hedging at every stage.

Instead, the coordinator should analyze the request and invoke the subagents it actually needs. A useful way to encode this is a routing decision made explicitly at the start:

| Request shape | Sensible routing |
|---|---|
| Single fact, already in context | Answer directly; no subagents |
| One document to summarize | Analysis subagent only |
| Broad question, many sources | Search subagents in parallel, then synthesis |
| Multi-concern support message | One specialist per concern, in parallel, then unified reply |
| Ambiguous or underspecified | Clarify first; delegate after the goal is clear |

Dynamic selection is a judgment call, so it belongs to the model — but you shape it with clear subagent descriptions. The coordinator chooses based on what each subagent's description says it is for, so vague or overlapping descriptions produce vague or overlapping routing. Write descriptions the way you would write a job posting: scope, inputs, outputs, and explicitly what the role does *not* cover.

## Partitioning scope: no duplication, no gaps

When several subagents work on parts of one problem, the coordinator must partition the scope deliberately. The two failure modes are mirror images.

**Duplication:** two search subagents given overlapping briefs return the same sources, doubling cost and giving the synthesis step a false sense of corroboration — the same claim arriving twice looks like independent confirmation when it is one source counted twice. Prevent it by assigning distinct subtopics, source types, or time ranges: one subagent covers regulatory filings, another covers trade press, a third covers the company's own publications.

**Gaps:** slicing a broad topic into thin pieces, each neatly bounded, can leave the seams unowned. If one subagent covers pricing before 2024 and another covers pricing after 2024, who covers the transition and explains the change? Partition along lines that make seams explicit, and make the coordinator responsible for the seams: the synthesis brief should name the boundaries and ask what falls between them.

A practical technique is to have the coordinator write the partition down before delegating — a short plan listing each sub-task, its owner, its scope boundary, and its expected output. That plan becomes both the delegation source and, later, the checklist against which coverage is judged.

## The coverage loop: iterate until sufficient

One round of delegation rarely produces complete coverage on open-ended work. The coordinator should treat synthesis as a review step, not a finish line:

1. Delegate the first round according to the partition.
2. Synthesize, and while synthesizing, note thin areas: claims resting on a single source, sub-questions nobody answered, contradictions between subagents.
3. Re-delegate targeted follow-ups — narrow briefs aimed exactly at the gaps, not a repeat of the original broad assignment.
4. Repeat until coverage is sufficient for the stakes of the task, or a budget guard says stop and report what remains uncertain.

This loop is where multi-agent research systems earn their keep. The first pass maps the territory; subsequent passes are informed by what the territory actually contains. Without it, you have parallelized a single guess. With it, the coordinator behaves like that editor sending a reporter back out with "the timeline is solid but nobody has confirmed the date of the second announcement — go get it."

Contradictions deserve special handling in aggregation. When two subagents disagree, the coordinator should not average their claims or pick the more confident-sounding one. It should surface the disagreement, weigh the sources (primary over secondary, recent over stale, direct evidence over inference), and either resolve it with a follow-up delegation or present both positions with attribution. Silent resolution is how multi-agent systems manufacture false certainty.

## Worked example: a market research request

Asked for "the competitive landscape for home battery storage," a coordinator might partition into: incumbent manufacturers, recent entrants, pricing and specifications, and regulatory incentives — four search-and-analysis briefs run in parallel. Synthesis reveals strong coverage of incumbents and pricing, thin coverage of entrants (mostly press releases), and a contradiction about whether a subsidy applies to retrofits. The coordinator re-delegates two narrow follow-ups: one to find independent coverage of entrants, one to check the subsidy's primary source text. Only then does it commission the final report, with the partition and the resolved contradiction visible in its structure. Total subagent calls: seven, but each after the first four was aimed by evidence rather than by the original guess.

## Costs and when not to use multiple agents

Multi-agent systems cost more tokens (each subagent re-reads its brief and produces its own reasoning), more latency when stages are sequential, and more engineering: briefs, result contracts, error paths, tracing. They also introduce a new failure class — coordination failure — where each subagent did its job and the whole still fails because the partition was wrong or the synthesis was careless.

Prefer a single agent when the task fits comfortably in one context, the tools are few, and the steps are interdependent enough that splitting would mean constantly re-sharing state. Prefer multiple agents when sub-tasks are genuinely separable, benefit from different tools or prompts, can run in parallel, or would otherwise dilute one agent's attention. If you cannot name the benefit a subagent boundary buys, do not draw the boundary.

## Failure modes

- **Mesh communication** between subagents — unobservable, undebuggable, prone to loops.
- **Relay coordination** — forwarding fragments instead of synthesizing one answer.
- **Fixed full pipeline** for every request, including trivial ones.
- **Overlapping briefs** that duplicate work and fake corroboration; **thin slicing** that leaves seams unowned.
- **No coverage loop** — accepting the first round's output as complete.
- **Silent contradiction resolution** during aggregation.

## Key takeaways

- Hub-and-spoke: the coordinator owns decomposition, delegation, routing, error handling, and aggregation; subagents never talk to each other.
- Select subagents dynamically based on the request; a fixed full pipeline wastes resources and can degrade simple answers.
- Partition scope explicitly to avoid both duplication and unowned gaps, and make the coordinator responsible for the seams.
- Iterate on coverage: synthesize, find thin areas and contradictions, re-delegate narrow follow-ups.
- Add subagent boundaries only where separability, specialization, or parallelism pays for the coordination cost.

---

**Previous:** [1.1 Agentic loops](../01-1-1-agentic-loops/README.md) · **Next:** [1.3 Subagent invocation and context passing](../03-1-3-subagent-invocation-context/README.md) · [Module 6 overview](../../README.md)
