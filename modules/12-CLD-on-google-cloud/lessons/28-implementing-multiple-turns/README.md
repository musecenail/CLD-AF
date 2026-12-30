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

Building a conversation system with tools means implementing a loop: you keep calling CLD until it stops requesting tool usage, which signals a final response is ready.

## Detecting Tool Requests

Your loop needs one decision each iteration: did CLD ask for a tool, or is this the final answer?

The key lies in the `stop_reason` field of the response message. When CLD decides it needs to call a tool, that field is set to `"tool_use"`.

That gives you a clean way to check whether you need to continue:

```python
if response.stop_reason != "tool_use":
    break  # CLD is done; no more tools needed
```

Any other value, most commonly `"end_turn"`, means CLD is done and the text is your answer.

Prefer this over scanning blocks for tool-use types as your loop condition. `stop_reason` is the API's explicit signal of intent; block inspection is for execution, not control flow.

The two should agree, since a `"tool_use"` stop reason comes with tool-use blocks. But the field is the contract, so you check the field.

## The Conversation Loop

Your main conversation function follows a simple pattern:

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

Read it as a state machine. You send history plus tools, record CLD's reply in full, and print any text it produced as feedback while tools run.

If CLD stopped for tools, you execute them, append the results as a user message, and go around again with the enriched history. Otherwise you exit, with the final answer already in `messages`.

This loop continues until CLD provides a final answer without requesting any tools.

One production consideration the course loop leaves implicit: bound your iterations. A misbehaving prompt or tool can make CLD request tools forever, and each lap costs you tokens and latency.

Real systems cap the loop, ten or twenty turns is a common ceiling, and fail gracefully when they hit the cap. Add that guard before you ship anything resembling this code.

## Handling Multiple Tool Calls

CLD can request multiple tools in a single response. Recall the two calculator calls from Lesson 26: one response, two tool-use blocks.

Your message content holds a list of blocks, and you need to process each tool use block separately. The `run_tools` function handles this by filtering for tool use blocks and processing each one:

```python
def run_tools(message):
    tool_requests = [
        block for block in message.content if block.type == "tool_use"
    ]
    tool_result_blocks = []

    for tool_request in tool_requests:
        # Process each tool request...
```

## Tool Result Blocks

For each tool use block, you create a corresponding tool result block. These blocks have specific required fields.

The result must include the same ID as the original tool use block, carried in the `tool_use_id` field:

```python
tool_result_block = {
    "type": "tool_result",
    "tool_use_id": tool_request.id,
    "content": json.dumps(tool_output),
    "is_error": False,
}
```

Every tool-use block gets exactly one result block carrying its id. That is the invariant the API enforces, and `run_tools` exists to maintain it mechanically so your call sites cannot forget.

Notice that you serialize the content. `json.dumps` turns your tool's return value into a string CLD can read.

For a plain string result, that adds quotes, and many implementations pass strings through directly and dump only structured values. Either way, pick one convention and keep it consistent, because CLD will learn to expect that shape.

## Error Handling

Robust tool execution means handling potential errors. When a tool fails, you still return a tool result block, but with error information in it:

```python
import json


def run_tools(message):
    tool_requests = [
        block for block in message.content if block.type == "tool_use"
    ]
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

Your `try/except` wraps execution, and a failure produces a result block with `is_error: True` and the exception message as its content.

The conversation survives. CLD reads the error and typically retries with corrected arguments or explains the problem. This is the validation feedback loop from Lesson 23, now wired into your machinery.

Never let a tool exception escape the loop and kill the request. From CLD's perspective, an unanswered tool call is worse than an error answer.

## Scalable Tool Routing

To support multiple tools, create a separate routing function instead of hardcoding tool names inside `run_tools`:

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

Separating routing from block processing keeps both functions simple, and adding a tool becomes one branch here plus one schema.

The explicit `raise` for unknown names matters. If CLD requests a tool you did not implement, a schema and routing mismatch, the error result tells it so. The call does not silently return `None` and confuse everyone.

As your tool count grows, a dictionary mapping names to functions replaces the if-chain: one registry, consulted in one place, so you add tools without modifying your core conversation logic.

## Complete Workflow

The complete multi-turn conversation works like this:

- You send the user message to CLD with the available tools.
- CLD responds with text and/or tool use blocks, and you append the reply to history.
- If `stop_reason` is not `"tool_use"`, that reply is the final answer, so you stop.
- Otherwise you execute each requested tool and create id-matched tool result blocks, errors included.
- You send the tool results back to CLD as a user message, and repeat until CLD provides a final response without tool requests.

Your user experiences a single question and a single answer. In between, CLD may have consulted the clock, done date math, and set a reminder, each step grounded in real execution rather than model guesswork.

This loop, with more tools and better guardrails, is the skeleton of nearly every agent system you will build.

## Key takeaways

- `stop_reason == "tool_use"` is the loop's continue signal; anything else means final answer.
- `run_tools` answers every tool-use block with exactly one id-matched result block.
- Tool failures return as `is_error: True` results with the message as content — CLD recovers, the conversation survives.
- `run_tool` routes by name in one place; adding a tool means one branch plus one schema.
- Cap loop iterations in production; unbounded tool loops burn tokens and latency.

---

**Previous:** [Lesson 27: Multi-Turn Conversations with Tools](../27-multi-turn-conversations-with-tools/README.md) · **Next:** [Lesson 29: Using Multiple Tools](../29-using-multiple-tools/README.md) · [Back to Module 12 index](../../README.md)
