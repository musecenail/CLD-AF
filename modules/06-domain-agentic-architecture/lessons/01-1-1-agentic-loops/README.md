# 1.1 Agentic loops

> **Source:** Task statement 1.1 from the official exam guide for CLD Certified Architect – Foundations. These are original study notes, not Anthropic's text. See the [CLD Certified Architect – Foundations certification](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification).

## Objectives

After this lesson you will be able to:

- Implement an agentic loop driven by `stop_reason` rather than by parsing the model's prose.
- Maintain conversation history correctly across iterations, including parallel tool calls and tool errors.
- Decide which loop guards belong in code — iteration, cost, and time budgets — without making them the primary stopping mechanism.
- Recognize when a fixed workflow is safer and cheaper than an open-ended agent loop.
- Diagnose the common loop failures: premature stopping, runaway repetition, lost results, and truncated responses.

## The mental model: the model proposes, the loop disposes

A single request–response exchange has one decision point: you choose the prompt, CLD fills in one step. An agentic system is a sequence of decision points. CLD reads the task, decides it needs information or an action, asks for a tool, reads the result, and decides again. Your code is the plumbing that makes that sequence possible and safe.

That division of labor is worth stating precisely. The **model** owns judgment: which tool, with what arguments, whether the evidence is sufficient, what to try when something fails. Your **code** owns execution and boundaries: actually running tools, recording what happened, enforcing budgets and permissions, and deciding when the process must stop regardless of what the model wants. Almost every loop bug is a confusion between those two roles — code trying to second-guess judgment by reading prose, or the model being trusted with a boundary it cannot guarantee.

## The mechanism: loop on `stop_reason`

Every response carries a structured `stop_reason` explaining why generation stopped. Two values drive the ordinary loop:

| `stop_reason` | Meaning | Loop action |
|---|---|---|
| `tool_use` | CLD is requesting one or more tool calls | Execute every requested call, append all results, send the updated history back |
| `end_turn` | CLD has finished its turn naturally | Stop; the response content is the answer |
| `max_tokens` | Output was cut off by the token limit | Do not treat as finished; raise the limit, continue, or fail loudly |
| `stop_sequence` | A configured stop sequence was hit | Handle according to why you configured it |

The critical rule: **never infer completion from the text.** Phrases such as "I'm done," a confident summary paragraph, or the absence of a question are not signals. A model can write "Now I'll check the remaining orders" and still stop with `end_turn` if it believes it is finished; it can also write a polished-looking interim summary mid-task and then request another tool. Prose is written for a human reader and is ambiguous by design. `stop_reason` is a machine-readable contract. Systems that grep for completion phrases eventually stop early on work that merely *sounded* complete, and the failure is silent — the user receives a plausible answer built on half the evidence.

```python
messages = [{"role": "user", "content": task}]

while True:
    response = client.messages.create(
        model=MODEL, max_tokens=4096, tools=TOOLS, messages=messages,
    )
    # Always record the assistant turn exactly as returned,
    # including tool_use blocks and their ids.
    messages.append({"role": "assistant", "content": response.content})

    if response.stop_reason == "end_turn":
        break

    if response.stop_reason == "max_tokens":
        raise TruncatedResponse("Raise max_tokens or split the task")

    if response.stop_reason == "tool_use":
        results = []
        for block in response.content:
            if block.type != "tool_use":
                continue
            try:
                output, is_error = run_tool(block.name, block.input), False
            except ToolError as exc:
                output, is_error = str(exc), True
            results.append({
                "type": "tool_result",
                "tool_use_id": block.id,   # must match the request id
                "content": output,
                "is_error": is_error,
            })
        # One user message carrying every result from this turn.
        messages.append({"role": "user", "content": results})
        continue

    raise UnexpectedStop(response.stop_reason)
```

## History is the model's memory

The conversation history is not a log for your benefit; it is the only memory CLD has of the task. Three consequences follow.

**Append everything, every iteration.** The assistant turn (including its `tool_use` blocks) and then the tool results must both enter the history before the next request. A result you executed but forgot to append never happened from the model's perspective: it will repeat the call, or reason from the assumption it held before the call, and you will debug a "hallucination" that is really your bookkeeping.

**Match results to requests by id.** Each `tool_result` carries the `tool_use_id` of the call it answers. When CLD requests several tools in one turn — parallel tool calls — execute them (concurrently where they are independent) and return *all* of their results together in a single user message. Splitting them across messages, dropping one, or inventing ids breaks the contract the model relies on to know which observation belongs to which question.

**Errors are observations, not exceptions.** When a tool fails — a lookup finds nothing, an API returns a validation error — feed that failure back as a `tool_result` with `is_error` set and a message that explains what went wrong and what a corrected call might look like. The model can then adapt: fix an argument, try a different tool, or report the problem. Crashing the loop on the first tool error throws away exactly the adaptability you built an agent to get. Reserve hard crashes for failures the model cannot reason about, such as your own infrastructure being down.

## Guards: backstops, not steering wheels

An unbounded loop is a liability: a confused model can call the same search forever, burning money and time. So production loops carry guards — a maximum iteration count, a wall-clock deadline, a token or dollar budget. The design question is their role. Guards are **safety backstops**, not the primary stopping mechanism. The primary mechanism is `end_turn`: the model deciding, from evidence, that the task is complete.

This distinction matters in both directions. If you set the cap so low that it routinely fires, you have silently converted an agent into a truncated workflow, and tasks that needed one more lookup return half-answers. If you have no cap at all, a pathological loop runs until someone notices the bill. Set caps generously relative to the expected task shape, log every guard firing as an incident worth reviewing, and when a guard does fire, return a partial result that says so plainly rather than presenting unfinished work as final.

A subtler guard is repetition detection: the same tool called with identical arguments several times in a row usually means the model is not absorbing the result — perhaps the result is empty, malformed, or too large to be useful. Intervening with a clear error message ("this exact call already returned X twice") is often more effective than letting the iteration cap eventually kill the run.

## Worked example: investigating a failed payment

A support agent is asked why a customer's payment failed. There is no fixed script, because the answer depends on what the data shows. Iteration one: CLD calls `get_customer` and `list_recent_payments` in parallel. The results show a declined card. Iteration two: it calls `get_payment_details` for the declined transaction and learns the issuer flagged it as suspected fraud. Iteration three: it checks `get_account_flags` to see whether the account itself is restricted. It is not. Now the evidence supports a complete answer, so CLD responds with `end_turn` and an explanation plus next steps.

Notice what a fixed workflow would have missed: had the account been restricted, the correct path diverges — different tools, different answer, possibly escalation. The loop's value is that the *sequence itself* is chosen from evidence. Your architecture's job is to make the good paths easy (well-described tools, clean results), the bad paths hard (validation, least-privilege tools), and the catastrophic paths impossible (gates on irreversible actions, covered in lesson 1.4).

## Failure modes

- **Parsing prose for completion** — stops early on confident-sounding interim text, or loops past a finished answer.
- **Forgetting to append results** — the model repeats calls or reasons from stale assumptions.
- **Splitting parallel results** across messages or mismatching `tool_use_id` values — the model cannot attribute observations.
- **Treating `max_tokens` as completion** — a truncated tool call or half-written answer is presented as final.
- **Swallowing tool errors** instead of returning them as `is_error` results the model can recover from.
- **No guards at all**, or guards so tight they become the de facto stopping rule.
- **Non-idempotent tools in a retrying loop** — if `send_email` or `process_refund` can be called twice because the first result was lost, design the tool to accept an idempotency key so a repeat is harmless.

## When not to use an agentic loop

If the steps are known in advance, always the same, and each step's output feeds the next in a fixed way, write a workflow — ordinary code calling the model at defined points. It will be cheaper, faster, easier to test, and its behavior will not drift. Reach for the loop when the path genuinely depends on intermediate findings: investigation, debugging, research, open-ended support. A useful test: if you can draw the full flowchart before seeing any data, you probably do not need an agent. Many real systems mix both — a fixed outer pipeline with an agentic loop inside the one stage that requires exploration.

## Key takeaways

- Loop while `stop_reason` is `tool_use`; stop on `end_turn`. Never parse prose to detect completion.
- History is memory: append the assistant turn and every tool result, matched by `tool_use_id`, with parallel results returned together in one message.
- Tool errors go back as `is_error` results so the model can adapt; only unrecoverable infrastructure failures crash the loop.
- Iteration, time, and cost caps are backstops that should rarely fire — and should be loud when they do.
- Use a fixed workflow when the steps are known in advance; use the loop when the path must be chosen from evidence.

---

**Next:** [1.2 Multi-agent orchestration](../02-1-2-multi-agent-orchestration/README.md) · [Module 6 overview](../../README.md)
