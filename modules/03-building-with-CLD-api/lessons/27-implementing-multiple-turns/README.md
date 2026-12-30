# Implementing Multiple Turns

> **Source:** [Implementing multiple turns on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/implementing-multiple-turns) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Use the response's `stop_reason` to decide whether CLD wants a tool run or has finished answering.
- Implement the conversation loop that alternates between calling CLD and executing requested tools.
- Process every tool use block in a response, including responses that request several tools at once.
- Build a correctly shaped tool result block for each request, matched by identifier.
- Report tool failures back to CLD as error results instead of letting exceptions break the conversation.
- Route tool names to their Python implementations through a single dispatch function that is easy to extend.

If you are following along in the notebook, download `notebooks.zip` from the Downloads section at the end of the lesson and unzip it. Put `001_tools_008.ipynb` in the same folder as your `.env` file.

The notebook needs an older version of the Anthropic Python SDK. Run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the notebook's kernel.

To build a conversation system with tools, you need a loop. You keep calling CLD, running whatever tools it asks for, and sending the results back.

You stop when CLD no longer asks for a tool. That is your signal that its reply is the final answer for the user.

## Detecting Tool Requests

So how do you know whether CLD wants a tool? Check the `stop_reason` field on the response message.

When CLD pauses so that you can run a tool, `stop_reason` is set to `"tool_use"`. When CLD has simply finished saying what it wanted to say, the field holds something else.

That gives you a clean test for leaving the loop:

```python
if response.stop_reason != "tool_use":
    break  # CLD is done, no more tools needed
```

## The Conversation Loop

Now you can write the main conversation function. It takes your message history and repeats a simple pattern:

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

Walk through one pass. You call `chat` with the history and the schemas for the tools CLD may use.

You then record CLD's reply in the history, exactly as it arrived. You also print any text that came with it, so the user can see CLD explaining what it is about to do.

Next, you check `stop_reason`. If CLD did not ask for a tool, you break out of the loop.

If CLD did ask, you run the requested tools with `run_tools`. You append the results to the history as a user message, and the loop goes around again.

Notice what is not in this function. There is no counter, no list of tools you expect, and no branching on the content of the question.

That is deliberate. The same loop handles a single quick lookup and a chain of five dependent calls, because the decision to continue lives in CLD's replies, not in your code.

Also notice that the function returns the full history, not just the final text. That leaves you free to pull out the answer, inspect the tool traffic, or append a follow-up question and keep going.

## Handling Multiple Tool Calls

CLD can ask for more than one tool in a single response. Keep that in mind when you write the execution code.

Say the user asks two independent arithmetic questions in one message. CLD may request both calculations at once instead of waiting for the first answer before asking for the second.

In that case, `message.content` holds a mix of blocks: some text, and several tool use blocks. Each tool use block carries its own id, tool name, and input dictionary.

So do not write code that looks for "the" tool request. Treat the response as a collection, filter it down to the tool use blocks, and process each one:

```python
def run_tools(message):
    tool_requests = [
        block for block in message.content
        if block.type == "tool_use"
    ]

    tool_result_blocks = []

    for tool_request in tool_requests:
        # Process each tool request...
        ...
```

## Tool Result Blocks

Each tool use block needs a matching tool result block in reply. You connect the two through their ids.

A tool result block is a plain dictionary with four fields:

```python
tool_result_block = {
    "type": "tool_result",
    "tool_use_id": tool_request.id,
    "content": json.dumps(tool_output),
    "is_error": False,
}
```

The `type` field is the literal string `"tool_result"`. That is how CLD recognises what the block is for when it appears inside a user message.

The `tool_use_id` copies the `id` of the request you are answering. Because CLD matches results to requests by this id, the order of your result blocks is not what ties them together.

The `content` field holds the tool's output as a string. If your output is structured, serialise it with `json.dumps`, which preserves types and nesting in a form CLD can read easily.

Finally, `is_error` tells CLD whether the tool succeeded. Here it is `False`, because the tool ran fine.

## Error Handling

Tools fail sometimes. An input arrives in the wrong shape, a file is missing, or a network call times out.

When that happens, you still owe CLD a result block. Letting the exception crash your program would throw away everything CLD has done so far.

Instead, catch the error and report it back as a result. Set `is_error` to `True` and put the error message in `content`:

```python
import json

def run_tools(message):
    tool_requests = [
        block for block in message.content
        if block.type == "tool_use"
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

Look at the symmetry. Both branches append exactly one block per request, stamped with the same id.

That is the invariant CLD depends on: every request is answered exactly once, whether it succeeded or failed.

Make your error message concrete — which argument was invalid, and what values would be acceptable. Vague failures produce vague retries, while a specific failure often gets you a corrected call on the next turn.

CLD can then fix its arguments, pick a different tool, or explain the problem to the user. None of that happens if you swallow the error or let it crash the conversation.

## Scalable Tool Routing

One piece is still missing. You need to turn a tool name and an input dictionary into an actual function call.

Put that job in a small routing function that maps each name to its implementation:

```python
def run_tool(tool_name, tool_input):
    if tool_name == "get_current_datetime":
        return get_current_datetime(**tool_input)
    elif tool_name == "another_tool":
        return another_tool(**tool_input)
    raise ValueError(f"Unknown tool: {tool_name}")

    # Add more tools as needed
```

The pattern is simple. You compare the name CLD sent against the names in your schemas, call the matching function, and unpack the input dictionary into keyword arguments with `**`.

Keeping this routing separate is what lets your system grow. Your conversation loop does not change when you add a tool, and neither does `run_tools`, because it delegates by name.

To add a capability, you write the function, write its schema, include the schema in the list you pass to `chat`, and add one branch here. That is all.

Raising an error for an unknown name is deliberate. An unrecognised name means your schemas and your implementations have drifted apart, and you want that surfaced through the error-result path rather than hidden behind an empty success.

## Complete Workflow

Step back and look at the whole cycle:

- You send the user message to CLD, along with the available tools.
- CLD responds with text, tool requests, or both.
- You execute every requested tool and build a result block for each one.
- You send those results back as a user message.
- You repeat until CLD gives a final answer with no tool requests.

Each round, CLD builds on everything that came before: the original question, its own earlier requests, and the results you returned.

That growing history is what lets CLD use several tools across several turns and still produce one coherent answer to a complex request. To the user, it feels like a single seamless exchange.

## Downloads

The lesson's `notebooks.zip` includes `001_tools_008.ipynb`, the completed notebook for this lesson.

## Key takeaways

- `response.stop_reason == "tool_use"` is your signal to run tools and continue; any other value means CLD's reply is final.
- Your loop sends the history and schemas, records the reply, checks the stop reason, runs the requested tools, appends the results as a user message, and repeats.
- A response can contain several tool use blocks, so filter `message.content` by block type and process every request.
- Each tool result block carries `type`, a `tool_use_id` matching the request, string `content` (JSON for structured output), and an `is_error` flag.
- Catch tool exceptions and return them as error results with descriptive messages, so CLD can correct itself instead of your conversation crashing.
- A single `run_tool` dispatch function maps tool names to implementations and unpacks inputs with `**`, so your loop stays unchanged as you add tools.

---

[← Previous: Multi-turn conversations with tools](../26-multi-turn-conversations-with-tools/README.md) · [Back to module index](../../README.md) · [Next: Using multiple tools](../28-using-multiple-tools/README.md)
