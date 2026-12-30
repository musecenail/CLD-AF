# Lesson 28: Implementing Multiple Turns

> **Source:** [Implementing multiple turns — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/implementing-multiple-turns)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Detect tool requests reliably using `stop_reason`.
- Implement the full conversation loop around `chat`, history helpers, and `run_tools`.
- Process every tool-use block in a response and build matching tool-result blocks.
- Handle tool errors by returning error results instead of crashing.
- Route tool calls by name through a dedicated `run_tool` function.

## Knowing when CLD wants a tool

The loop from the previous lesson needs one decision each iteration: did CLD ask for a tool, or is this the final answer? The response message answers it directly through its `stop_reason` field. When CLD stops because it wants to call a tool, `stop_reason` is `"tool_use"`. Any other value — most commonly `"end_turn"` — means CLD is done and the text is the answer.

```python
if response.stop_reason != "tool_use":
    break  # final answer; no more tools needed
```

Prefer this over scanning blocks for tool-use types as your loop condition. `stop_reason` is the API's explicit signal of intent; block inspection is for execution, not control flow. (The two should agree — a `"tool_use"` stop reason comes with tool-use blocks — but the field is the contract.)

## The conversation loop, implemented

With detection settled, the loop is short:

```python
def run_conversation(messages):
    while True:
        response = chat(messages, tools=[get_current_datetime_schema])
        add_assistant_message(messages, response)
        print(text_from_message(response))

        if response.stop_reason != "tool_use":
            break

        tool_results = run_tools(response)
        add_user_message(messages, tool_results)

    return messages
```

Read it as a state machine. Send history plus tools. Record CLD's reply in full. Show any text it produced — the preamble explaining what it is about to do is useful feedback while tools run. If CLD stopped for tools, execute them, append the results as a user message, and go around again with the enriched history. Otherwise, exit with the final answer already in `messages`.

One production consideration the course loop leaves implicit: bound the iterations. A misbehaving prompt or tool can make CLD request tools forever, and each lap costs tokens and latency. Real systems cap the loop — ten or twenty turns is a common ceiling — and fail gracefully when the cap is hit. Add that guard before shipping anything resembling this code.

## Executing blocks: run_tools

A single response can contain several tool-use blocks — recall the two calculator calls from Lesson 26. `run_tools` filters the content down to tool-use blocks and processes each one, building a result block per request:

```python
import json


def run_tools(message):
    tool_requests = [b for b in message.content if b.type == "tool_use"]
    tool_result_blocks = []

    for tool_request in tool_requests:
        try:
            tool_output = run_tool(tool_request.name, tool_request.input)
            tool_result_block = {
                "type": "tool_result",
                "tool_use_id": tool_request.id,
                "content": json.dumps(tool_output),
                "is_error": False,
            }
        except Exception as e:
            tool_result_block = {
                "type": "tool_result",
                "tool_use_id": tool_request.id,
                "content": f"Error: {e}",
                "is_error": True,
            }
        tool_result_blocks.append(tool_result_block)

    return tool_result_blocks
```

Points to absorb:

- **One result per request, id-matched.** Every tool-use block gets exactly one result block carrying its id in `tool_use_id`. This is the invariant the API enforces; `run_tools` exists to maintain it mechanically so call sites cannot forget.
- **Content is serialized.** `json.dumps` turns the tool's return value into a string CLD can read. For a plain string result this adds quotes; many implementations pass strings through directly and dump only structured values. Either way, decide on one convention and keep it consistent, because CLD will learn to expect that shape.
- **Errors become results.** The `try/except` wraps execution, and a failure produces a result block with `is_error: True` and the exception message as content. The conversation survives: CLD reads the error, and typically retries with corrected arguments or explains the problem. This is the validation feedback loop from Lesson 23, now wired into the machinery. Never let a tool exception escape the loop and kill the request — from CLD's perspective, an unanswered tool call is worse than an error answer.

## Routing by name: run_tool

`run_tools` delegates actual execution to `run_tool`, which dispatches on the tool name:

```python
def run_tool(tool_name, tool_input):
    if tool_name == "get_current_datetime":
        return get_current_datetime(**tool_input)
    elif tool_name == "add_duration_to_datetime":
        return add_duration_to_datetime(**tool_input)
    elif tool_name == "set_reminder":
        return set_reminder(**tool_input)
    raise ValueError(f"Unknown tool: {tool_name}")
```

Separating routing from block processing keeps both functions simple and makes adding a tool a two-line change: one branch here, one schema in the tools list. The explicit `raise` for unknown names matters — if CLD requests a tool you did not implement (a schema/routing mismatch), the error result tells it so, instead of the call silently returning `None` and confusing everyone. As tool counts grow, a dictionary mapping names to functions replaces the if-chain, but the structure — one registry, consulted in one place — stays the same.

## The complete workflow

Assembled, multi-turn tool use runs like this:

1. Send the user message with the available tool schemas.
2. CLD replies with text and/or tool-use blocks; append the reply to history.
3. If `stop_reason` is not `"tool_use"`, that reply is the final answer — stop.
4. Otherwise execute each requested tool, building id-matched result blocks, errors included.
5. Append the results as a user message and return to step 1.

The user experiences a single question and a single answer. In between, CLD may have consulted the clock, done date math, and set a reminder — each step grounded in real execution rather than model guesswork. This loop, with more tools and better guardrails, is the skeleton of nearly every agent system you will build.

## Key takeaways

- `stop_reason == "tool_use"` is the loop's continue signal; anything else means final answer.
- `run_tools` answers every tool-use block with exactly one id-matched result block.
- Tool failures return as `is_error: True` results with the message as content — CLD recovers, the conversation survives.
- `run_tool` routes by name in one place; adding a tool means one branch plus one schema.
- Cap loop iterations in production; unbounded tool loops burn tokens and latency.

---

**Previous:** [Lesson 27: Multi-Turn Conversations with Tools](../27-multi-turn-conversations-with-tools/README.md) · **Next:** [Lesson 29: Using Multiple Tools](../29-using-multiple-tools/README.md) · [Back to Module 12 index](../../README.md)
