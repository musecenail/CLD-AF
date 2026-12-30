# Module 6: Domain 1 — Agentic Architecture & Orchestration

This domain is about systems where CLD works through a task over many steps: calling tools, delegating to other agents, checking results, and deciding what to do next. That is a different world from a single request and response, where you control everything and the model fills in one step. In an agentic system the model makes a sequence of decisions, and your job as the architect is to design the structure those decisions happen inside. The central design question can be stated in one breath: **where do decisions live?** Judgment calls belong to the model. Rules that must always hold belong in your code. Almost every pattern in this module applies that sentence, and almost every failure violates it.

> **Source:** Domain 1 of the [CLD Certified Architect – Foundations certification](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification), covering task statements 1.1–1.7 from the official exam guide. These are original study notes that mirror that structure; they are not Anthropic's text.

## Table of contents

- [Domain map](#domain-map)
- [1.1 The agentic loop](#11-the-agentic-loop)
- [1.2 Coordinator–subagent orchestration](#12-coordinatorsubagent-orchestration)
- [1.3 Subagent invocation and context passing](#13-subagent-invocation-and-context-passing)
- [1.4 Enforcement and human handoff](#14-enforcement-and-human-handoff)
- [1.5 Hooks: intercepting tool calls](#15-hooks-intercepting-tool-calls)
- [1.6 Task decomposition strategies](#16-task-decomposition-strategies)
- [1.7 Sessions: resumption and forking](#17-sessions-resumption-and-forking)
- [Worked example: a multi-concern support request](#worked-example-a-multi-concern-support-request)
- [Common mistakes](#common-mistakes)
- [Key takeaways](#key-takeaways)

## Domain map

| Task statement | Topic | Core idea |
|----------------|-------|-----------|
| 1.1 | Agentic loops | Loop on `stop_reason`: `tool_use` continues, `end_turn` finishes |
| 1.2 | Multi-agent orchestration | Hub-and-spoke: a coordinator owns decomposition, routing, and aggregation |
| 1.3 | Subagent invocation & context | Isolated context; pass everything explicitly; spawn in parallel |
| 1.4 | Enforcement & handoff | Deterministic gates for must-hold rules; structured summaries for humans |
| 1.5 | Agent SDK hooks | Intercept results to normalize; intercept calls to block violations |
| 1.6 | Task decomposition | Fixed pipelines for predictable work, dynamic plans for open-ended work |
| 1.7 | Session state | Resume named sessions, fork to explore, handle staleness honestly |

## 1.1 The agentic loop

Everything starts with the loop, the heartbeat of these systems. You send a request; CLD responds, and the response carries a `stop_reason` — a structured signal for why the model stopped. If it is `tool_use`, CLD is asking to run one or more tools: your code runs them, appends the results to the conversation history, and sends everything back so the model can reason about what it learned and choose the next step. If it is `end_turn`, the task is finished and the response is the answer.

```python
messages = [{"role": "user", "content": task}]

while True:
    response = client.messages.create(
        model=MODEL, max_tokens=4096, tools=TOOLS, messages=messages,
    )
    messages.append({"role": "assistant", "content": response.content})

    if response.stop_reason == "end_turn":
        break  # the response is the final answer

    if response.stop_reason == "tool_use":
        results = []
        for block in response.content:
            if block.type == "tool_use":
                output = run_tool(block.name, block.input)
                results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": output,
                })
        messages.append({"role": "user", "content": results})
        continue
```

Two details make the loop work. First, **tool results must be appended every iteration**, because the conversation is the model's memory of the task. A result that is not in the history never happened as far as the model is concerned, and it will repeat work or reason from stale assumptions. Second, **never parse prose to decide completion.** Looking for phrases like "I'm done," or treating a confident paragraph as finished, eventually stops early on a task that merely sounded complete. The `stop_reason` is the reliable signal designed for the job; arbitrary iteration caps are a safety backstop, not the primary stopping mechanism.

Notice what the loop deliberately does not do: follow a fixed script. In a traditional workflow you decide the sequence in advance. In an agentic loop the model decides the next step from what it has seen — which is what makes agents adaptable when a search returns something unexpected, and also what makes them need architecture. A model choosing its own path will occasionally choose a bad one, so the surrounding system should make good paths easy, bad paths hard, and catastrophic paths impossible.

## 1.2 Coordinator–subagent orchestration

For larger work, one agent becomes a coordinator delegating to specialized subagents: in a research system, one searches the web, one analyzes documents, one synthesizes, one writes the report; in a support system, specialists handle billing, technical issues, and account changes.

The architecture is **hub-and-spoke**. All communication flows through the coordinator, which owns task decomposition, delegation, error handling, information routing, and the final answer. Subagents never talk to each other directly. That buys observability and control: every handoff passes through one place where it can be logged, checked, and redirected. When something goes wrong at two in the morning, there is exactly one place to look.

The coordinator's judgment matters as much as the mechanics:

- **Select subagents dynamically.** Analyze the request and invoke what it actually needs. A simple factual question routed through four specialists and a synthesis pass wastes time and money and can degrade the answer.
- **Partition scope to avoid duplication and gaps.** Assign distinct subtopics or source types to each subagent. The opposite error — slicing a broad topic so thin that coverage gaps have no owner — is just as real.
- **Iterate on coverage.** Review the synthesis, notice thin areas, and re-delegate targeted follow-ups to search and analysis until coverage is sufficient.

Think of the coordinator as an editor with a team of reporters: assigning, checking, and sending people back out — not forwarding whatever comes in.

## 1.3 Subagent invocation and context passing

Subagents run with **isolated context**. A subagent does not inherit the coordinator's conversation, share memory with other subagents, or remember its own previous invocations. Isolation is a feature: each subagent stays focused on its slice, one agent's messy exploration doesn't pollute another's reasoning, and parallel subagents don't interfere. The cost is that context passing is your explicit responsibility — whatever a subagent needs must be put into its prompt, deliberately. Architects who assume shared memory build systems that fail confusingly: the subagent behaves as if it never heard the crucial fact, because it genuinely never did.

Mechanics in the Agent SDK:

- Subagents are spawned through the **Task tool**, and the coordinator's `allowedTools` must explicitly include `"Task"` or delegation simply cannot happen. A coordinator that talks about delegating while no subagent ever appears is usually missing exactly this.
- Each subagent type is configured with an **AgentDefinition**: description, system prompt, and tool restrictions matched to its role.
- **Pass findings explicitly and structure them.** Separate content from metadata — the claim itself, alongside its source URL, document name, and date — so attribution survives the pipeline instead of blending into unattributed soup at synthesis time.
- **Spawn in parallel** when work is independent: emit multiple Task calls in a single coordinator response rather than one per turn. Parallelism is free speed when the work doesn't depend on itself.
- **Brief goals, not procedures.** Coordinator prompts should specify research goals and quality criteria rather than step-by-step instructions, so subagents can adapt to what they find.

## 1.4 Enforcement and human handoff

Here the opening sentence earns its keep. Suppose identity must be verified before a refund can be processed. You can write that rule firmly in the system prompt, and the model will follow it almost always. Almost always is the problem: when money moves, occasionally is too often.

The fix is a **programmatic gate**: code that blocks `process_refund` (and order lookups) until `get_customer` has returned a verified customer ID. The model can ask; the code decides whether the asking may proceed. Prompt guidance is probabilistic; code guarantees are deterministic. Any rule where a single violation is unacceptable — financial, legal, safety-related — belongs in code. Rules about tone, style, and general approach belong in prompts. Confusing those categories is the most consequential architectural mistake in this domain.

Multi-concern requests show the same structure from the other side: decompose a message with several issues into distinct items, investigate each in parallel using shared verified context, then synthesize one unified resolution instead of disjoint replies.

**Human handoff** is the companion pattern. Escalate when a customer demands a human, when policy is ambiguous or silent on the situation, or when the agent cannot make meaningful progress. Escalation is not failure; refusing to escalate is. But a handoff is only as good as the information that travels with it, because the human taking over usually cannot see the conversation. Compile a structured summary: customer ID, root cause, what was already tried, amounts involved, and the recommended action. Without it, the customer repeats everything and your impressive agent has produced a worse experience than a phone queue. Design the handoff as a first-class output, not an afterthought.

## 1.5 Hooks: intercepting tool calls

Hooks are deterministic control points inside the loop, and they work in two directions:

- **Post-tool-use hooks** intercept tool *results* before the model sees them. This is the place to normalize messy data: convert timestamps from different systems into one format (Unix epoch here, ISO 8601 there), translate numeric status codes into readable labels, and trim enormous payloads to the fields that matter. The model then reasons over clean, consistent information instead of spending attention on format archaeology.
- **Pre-call hooks** intercept outgoing tool *calls* and can block policy violations — a refund above an approved threshold, say — redirecting the flow to a safe alternative such as human escalation.

```python
def normalize_order_result(result: dict) -> dict:
    """PostToolUse-style transform: one shape, whatever the backend sent."""
    return {
        "order_id": result["id"],
        "placed_at": to_iso8601(result["created"]),       # epoch or ISO in, ISO out
        "status": STATUS_LABELS.get(result["status_code"], "unknown"),
        "total_usd": result["total_cents"] / 100,
    }

def guard_refund(call: dict, session: dict) -> dict:
    """Pre-call gate: deterministic rules the model cannot talk its way past."""
    if call["name"] == "process_refund":
        if not session.get("verified_customer_id"):
            return {"decision": "block", "reason": "Verify the customer first."}
        if call["input"]["amount"] > 500:
            return {"decision": "escalate", "reason": "Above agent authority."}
    return {"decision": "allow"}
```

Hooks embody the core principle at exactly the points where a guarantee is needed: the model proposes, the code disposes. Choose hooks over prompt instructions whenever a business rule requires guaranteed compliance rather than best-effort compliance.

## 1.6 Task decomposition strategies

How you break complex work into pieces is a real design decision, with two broad strategies:

**Fixed pipelines (prompt chaining)** use a predetermined sequence and suit predictable, multi-aspect work. Reviewing a large codebase is the classic example: analyze each file on its own first, then run a separate cross-file integration pass. Splitting this way prevents **attention dilution** — the failure mode where one giant prompt produces shallow, self-contradictory findings because the model cannot attend to everything at once.

**Dynamic decomposition** suits open-ended investigation, where the steps can't be known in advance. Adding comprehensive tests to an unfamiliar legacy codebase is like that: map the structure first, identify high-impact areas, then build a prioritized plan that adapts as dependencies are discovered. Adaptive investigation plans generate subtasks from what each step reveals.

The selection rule: fixed when the shape of the work is known; dynamic when the work itself has to reveal its shape. Many production systems mix them — a fixed outer pipeline with dynamic investigation inside a stage.

## 1.7 Sessions: resumption and forking

Sessions are how work persists across time:

- **Named resumption** (`--resume <session-name>`) continues a specific prior conversation with its context intact — valuable for long-running investigations spanning sittings.
- **Forking** (`fork_session`) branches independent explorations from a shared analysis baseline: compare two refactoring strategies or testing approaches from the same starting point without contaminating each other.

Both come with a staleness warning. If files changed since a session was saved, tell the resumed agent exactly what changed, so it re-analyzes only what matters instead of trusting old tool results. And when prior results are broadly out of date, the reliable move is a fresh session seeded with a structured summary, rather than resuming a context full of stale output. Memory is only an asset when it is accurate. Resume when prior context is mostly valid; restart with a summary when it isn't.

## Worked example: a multi-concern support request

A customer writes in with three problems at once: a damaged item, a billing question, and an address change. A well-built system:

1. **Decomposes** the message into three distinct concerns (1.6).
2. **Verifies identity once**, through a programmatic gate, before anything financial is touched (1.4) — the refund tool is simply blocked until a verified customer ID exists.
3. **Investigates in parallel** — order lookup, billing history, account details — with each subagent or tool call receiving the verified context explicitly (1.2, 1.3).
4. **Normalizes results** through a post-tool-use hook, so timestamps and status codes arrive in one consistent shape (1.5).
5. **Synthesizes one unified resolution** instead of three disjoint replies, looping on `stop_reason` until the work is done (1.1).
6. If the refund exceeds the agent's authority, a pre-call hook blocks it and routes to a human with a structured handoff: customer, root cause, amount, recommendation (1.4, 1.5).

Every pattern in this module appears in that one interaction, and none of them is exotic. Good agent architecture is simple mechanisms composed carefully, with guarantees in code and judgment in the model.

## Common mistakes

- **Parsing prose to detect completion**, or using iteration caps as the primary stopping mechanism, instead of trusting `stop_reason`.
- **Assuming subagents share memory** — with the coordinator, each other, or their past selves.
- **Forgetting to permit the Task tool**, so delegation silently never happens.
- **Always running the full pipeline** for trivial requests, or slicing broad work so thin that nobody owns the gaps.
- **Putting must-never rules in prompts** instead of gates and hooks.
- **Escalating without a handoff summary**, forcing the customer to repeat everything.
- **One giant prompt for multi-aspect work**, inviting attention dilution instead of per-file passes plus an integration pass.
- **Resuming stale sessions** as if nothing changed, or trusting old tool results after files moved.

Each one is a place where a decision lived in the wrong layer.

## Key takeaways

- The agentic loop runs while `stop_reason` is `tool_use` and stops on `end_turn`, with tool results appended every iteration.
- Coordinators decompose, delegate, and aggregate hub-and-spoke; subagents work in isolated context that you must fill explicitly, spawned in parallel when independent.
- Enforcement that must hold goes in code — prerequisite gates and hooks; guidance goes in prompts.
- Handoffs are structured outputs: customer, root cause, attempts, amounts, recommendation.
- Decomposition is fixed for predictable work, dynamic for open-ended work; split to avoid attention dilution.
- Sessions can resume and fork, but only with honest handling of staleness.
- **Judgment in the model, guarantees in the code.**

## Lessons

Full per-task-statement treatment, one file each:

| Lesson | Task statement | File |
|--------|---------------|------|
| 1 | 1.1 Agentic loops | [lessons/01-1-1-agentic-loops](lessons/01-1-1-agentic-loops/README.md) |
| 2 | 1.2 Multi-agent orchestration | [lessons/02-1-2-multi-agent-orchestration](lessons/02-1-2-multi-agent-orchestration/README.md) |
| 3 | 1.3 Subagent invocation and context passing | [lessons/03-1-3-subagent-invocation-context](lessons/03-1-3-subagent-invocation-context/README.md) |
| 4 | 1.4 Enforcement and human handoff | [lessons/04-1-4-enforcement-human-handoff](lessons/04-1-4-enforcement-human-handoff/README.md) |
| 5 | 1.5 Agent SDK hooks | [lessons/05-1-5-agent-sdk-hooks](lessons/05-1-5-agent-sdk-hooks/README.md) |
| 6 | 1.6 Task decomposition strategies | [lessons/06-1-6-task-decomposition](lessons/06-1-6-task-decomposition/README.md) |
| 7 | 1.7 Session state: resumption and forking | [lessons/07-1-7-session-state](lessons/07-1-7-session-state/README.md) |

**Next module:** [Module 7: Domain 2 — Tool Design & MCP Integration](../07-domain-tool-design-mcp/README.md) — architecture decides where decisions live; tool design decides how well those decisions can be executed.
