# 1.3 Subagent invocation and context passing

> **Source:** Task statement 1.3 from the official exam guide for CLD Certified Architect – Foundations. These are original study notes, not Anthropic's text. See the [CLD Certified Architect – Foundations certification](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification).

## Objectives

After this lesson you will be able to:

- Explain why subagent context isolation is a feature, and what it obliges you to do explicitly.
- Configure subagents in the Agent SDK: the Task tool, `allowedTools`, and `AgentDefinition` entries with role-matched tool restrictions.
- Write a subagent brief that carries goals, context, constraints, and an output contract — without prescribing step-by-step procedure.
- Structure findings so content and metadata (source, date, attribution) survive synthesis intact.
- Spawn independent subagents in parallel and recognize when parallelism is unsafe.

## Isolation is the point

A subagent runs with **isolated context**. It does not inherit the coordinator's conversation history. It does not share memory with sibling subagents. It does not remember its own previous invocations; each spawn starts fresh with only what its brief contains.

New architects often experience this as a limitation and try to work around it. It is better understood as the mechanism that makes specialization work:

- **Focus.** A subagent briefed on one slice spends its whole context on that slice, instead of carrying the coordinator's full history and every other concern.
- **No cross-contamination.** One subagent's long, messy exploration — dead ends, discarded hypotheses, enormous tool outputs — never enters another subagent's reasoning.
- **Safe parallelism.** Because subagents share nothing, they can run concurrently without interfering with each other's state.
- **Least privilege.** Isolation pairs naturally with per-role tool restrictions: a search subagent that cannot write files or send messages cannot do damage outside its remit, whatever it is persuaded to attempt.

The cost is real and must be paid deliberately: **context passing is your explicit responsibility.** Whatever a subagent needs — the goal, relevant findings from earlier stages, verified facts such as a customer ID, constraints, quality criteria — must be placed into its prompt by the coordinator. The signature failure of this lesson is the subagent that behaves as if it never heard the crucial fact. It genuinely never did. When a subagent asks a question the coordinator already answered, or re-derives something already established, or contradicts a verified fact, suspect the brief before suspecting the model.

## Mechanics: Task tool, allowedTools, AgentDefinition

In the Agent SDK, delegation happens through the **Task tool**: the coordinator calls it to spawn a subagent of a named type with a prompt. Two configuration facts follow.

First, the coordinator's `allowedTools` must explicitly include `"Task"`. If it does not, delegation cannot happen at all — and the failure mode is confusing, because the coordinator may still *talk* about delegating, or attempt the work itself in a degraded way, while no subagent ever appears. "The coordinator says it will delegate but nothing spawns" should send you straight to the tool allowlist.

Second, each subagent type is declared with an **AgentDefinition**: a description (which the coordinator uses to decide when this type fits), a system prompt (the role, standards, and output expectations), and a tool restriction list matched to the role.

```python
agents = {
    "web-researcher": AgentDefinition(
        description=(
            "Searches the web for a defined subtopic and returns "
            "sourced findings. Use for external facts. Does not "
            "analyze internal documents or write final prose."
        ),
        prompt=(
            "You are a research specialist. Return findings as a list; "
            "each finding separates the claim from its source URL, "
            "publisher, and date. Flag anything resting on one source."
        ),
        tools=["WebSearch", "WebFetch"],   # read-only, by design
    ),
    "doc-analyst": AgentDefinition(
        description=(
            "Analyzes provided internal documents and extracts "
            "claims with document name and section references."
        ),
        prompt="You are a document analyst. Cite document and section for every claim.",
        tools=["Read", "Grep"],
    ),
}

options = CLDAgentOptions(
    allowed_tools=["Task"],   # without this, no delegation happens
    agents=agents,
)
```

Note the design choices embedded in that snippet. Descriptions state scope *and* exclusions, because the coordinator routes on them. Tool lists are minimal: neither subagent can write, send, or spend. The system prompts specify the output contract, so results arrive in a shape the coordinator can synthesize without reformatting archaeology.

## Writing the brief: goals and criteria, not procedures

The coordinator's prompt to a subagent — the brief — is where context passing succeeds or fails. A complete brief carries five things:

1. **Goal.** The question to answer or outcome to produce, stated as an outcome: "Determine whether the subsidy applies to retrofit installations," not "search for subsidy, then open the first result, then…"
2. **Context.** The findings and verified facts the subagent needs and cannot discover itself: what earlier stages established, identifiers already verified, decisions already made.
3. **Scope boundary.** What is included, what is explicitly excluded, and which neighboring subagent owns the excluded parts — this prevents both duplication and gap-orphaning.
4. **Constraints.** Source quality requirements, date ranges, budget or depth limits, anything that must not be done.
5. **Output contract.** The exact shape of the return: fields, structure, how to mark uncertainty and single-source claims.

Resist prescribing step-by-step procedure. A brief that dictates the exact sequence of searches prevents the subagent from adapting to what it finds — the first result may reveal that the question needs reframing, and a procedure-bound subagent will march past that insight. Specify goals and quality criteria; let the specialist choose its path. This is the same judgment-versus-guarantee division as the agentic loop itself, applied one level up: the coordinator owns *what* and *how good*, the subagent owns *how*.

The opposite error is the under-specified brief: "Research the market." A subagent with no boundary, no context, and no output contract returns a generic essay the coordinator cannot use. Vagueness is not autonomy; it is abdication.

## Structured findings: content apart from metadata

When findings flow from subagents into synthesis, attribution must survive the trip. The reliable pattern is to separate **content** from **metadata** in every finding:

```json
{
  "claim": "The subsidy covers retrofit installations completed after March 2025.",
  "source_url": "https://example.gov/subsidy-rules",
  "publisher": "Example Energy Agency",
  "published": "2025-02-14",
  "confidence": "primary source, directly stated"
}
```

With this structure, the synthesis step can weigh sources, resolve contradictions by provenance, cite correctly in the final answer, and spot claims resting on a single weak source. Without it — findings returned as flowing prose with sources mentioned inline or not at all — synthesis blends everything into unattributed soup, and nobody downstream can tell a primary-source fact from a subagent's inference. The same pattern applies beyond research: a support subagent returns the diagnosis as content and the order ID, timestamps, and amounts as metadata; a code subagent returns the change summary apart from file paths and test results.

Apply the pattern in both directions. Context passed *into* a brief should also be structured — verified facts labeled as verified, earlier findings with their sources attached — so the subagent knows what it may rely on versus what it should re-check.

## Parallel spawning

When sub-tasks are independent, spawn their subagents **in parallel**: the coordinator emits multiple Task calls in a single response rather than one call per turn. Four research subagents with disjoint partitions should start together; run sequentially, the same work takes roughly four times the wall-clock time for no benefit.

Parallelism is safe exactly when independence is real. Ask two questions before spawning together. Does any brief depend on another subagent's *output*? If synthesis needs search results, synthesis waits — that is a stage boundary, not a parallel batch. Do the subagents write to shared state? Parallel readers are fine; parallel writers to the same file, record, or account need partitioning by target or sequencing, or they will overwrite and conflict. When in doubt, parallelize the investigation and sequence the mutation.

## Worked example: briefs for a support request

A customer reports a damaged item and asks about a billing charge. Identity has already been verified by a programmatic gate (lesson 1.4), producing a verified customer ID. The coordinator spawns two subagents in one response. The orders brief carries the verified ID, the order number from the message, the goal "establish what was delivered, its condition evidence, and the applicable remedy," and an output contract requiring order facts apart from amounts. The billing brief carries the same verified ID, the disputed charge date and amount, and the goal "explain this charge and whether it duplicates an earlier one." Neither brief repeats the customer's whole message; neither subagent can process a refund, because neither has that tool. The coordinator then synthesizes one reply from two structured returns — and because the verified ID traveled explicitly in both briefs, neither subagent wastes a turn re-asking who the customer is.

## Failure modes

- **Assuming shared memory** — omitting verified facts or earlier findings from the brief, then blaming the subagent for not knowing them.
- **Missing `"Task"` in `allowedTools`** — delegation silently never happens.
- **Overlapping descriptions** — the coordinator routes unpredictably because two subagent types claim the same scope.
- **Procedure-bound briefs** that prevent adaptation, or **vague briefs** with no boundary or output contract.
- **Prose findings without metadata** — attribution and confidence are lost before synthesis.
- **Sequential spawning** of independent work, or **parallel spawning** of dependent or write-conflicting work.
- **Over-privileged subagents** — tool lists copied from the coordinator instead of matched to the role.

## Key takeaways

- Subagents are context-isolated by design; everything they need must be passed explicitly in the brief.
- Delegation requires the Task tool in the coordinator's `allowedTools`; each subagent type is an `AgentDefinition` with a routing description, role prompt, and minimal tools.
- Brief goals, context, scope, constraints, and an output contract — not step-by-step procedures.
- Keep content and metadata separate in findings so attribution survives synthesis.
- Spawn independent subagents in parallel in a single response; sequence anything dependent or writing to shared state.

---

**Previous:** [1.2 Multi-agent orchestration](../02-1-2-multi-agent-orchestration/README.md) · **Next:** [1.4 Enforcement and human handoff](../04-1-4-enforcement-human-handoff/README.md) · [Module 6 overview](../../README.md)
