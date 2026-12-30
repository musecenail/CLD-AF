# Sending Tool Results

> **Source:** [Sending tool results on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/sending-tool-results) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Extract the tool use block from a multi-block response by searching on block type rather than assuming a fixed position.
- Run the requested function by unpacking the block's input dictionary into keyword arguments.
- Package the outcome as a tool result block with the matching `tool_use_id`, the output as string content, and an `is_error` flag.
- Handle several tool calls in one response, matching each result to its request by ID even if results are returned in a different order.
- Assemble the follow-up request with the complete history and the tool schemas still included, and receive CLD's final answer.

CLD has requested a tool call, and its reply is sitting in your conversation history. Now you need to execute the function and send the results back.

That return trip completes the tool use workflow. It's how you give CLD the information it asked for, so it can finish answering your user.

## Running the Tool Function

Start by finding the tool use block inside `response.content`. You extract the input parameters from that block, then call your function with them:

```python
tool_use = next(b for b in response.content if b.type == "tool_use")

tool_use.input
```

Find the block by its type, not by its position. CLD doesn't always write text before the tool use block.

It often writes a sentence of explanation first, which would put the block at index 1. But a reply can also begin directly with the tool request.

If your code assumes `response.content[1]`, it can grab the wrong block. On a reply with only one element, it raises an `IndexError` instead.

The generator expression above asks the question you actually mean: give me the block whose type is `"tool_use"`. That stays correct whatever else the reply contains, and in whatever order.

Now look at what you extracted. `tool_use.input` is a dictionary of the arguments CLD wants to pass to your function, keyed by parameter name.

For your time tool, that might pair `date_format` with a pattern for hours, minutes, and seconds. Your function, though, expects keyword arguments rather than a dictionary.

Python's unpacking syntax bridges the two. Prefix the dictionary with `**` in the call, and its key-value pairs spread into named arguments:

```python
result = get_current_datetime(**tool_use.input)
```

That single line is the moment your tool actually runs. The function validates its input, reads the clock, formats the result, and returns a string.

Everything before this line was negotiation. Everything after it is reporting back.

Notice how clean the seam is. CLD supplied data, and your function consumed it exactly as it would data from any other caller. Neither side needed to know the other's internals.

## Tool Result Block

Running the function is only half your job. CLD is waiting for the outcome, and you have to send it back in a specific structure: a tool result block.

That block goes inside a user message. It tells CLD what happened when you executed the tool.

It can feel slightly odd that a machine-generated result travels under the user role. That's the convention of the conversation format, though.

From CLD's perspective, everything that isn't its own speech arrives from the other side of the conversation. The block type is what distinguishes a tool result from something a human typed.

Your tool result block has three important properties:

- **`tool_use_id`** — this must match the `id` of the ToolUse block your result corresponds to. It's the thread that ties a result to its request, and it becomes indispensable when several tools are called at once.
- **`content`** — the output from running your tool, serialized as a string. Whatever your function returned, a time string, a JSON payload, or a confirmation, is rendered into this field for CLD to read.
- **`is_error`** — `True` if an error occurred during execution, and `False` when the call succeeded.

That last flag is where your meaningful error messages pay off. If your function raised, you report the failure with the flag set and the message as the content.

CLD then has the information it needs to correct its arguments and try again, instead of being left to guess what went wrong.

## Handling Multiple Tool Calls

Don't assume you'll only ever get one request at a time. CLD can request multiple tool calls in a single response.

Suppose a user asks two independent things in one breath, like what ten plus ten is and what thirty plus thirty is. CLD might respond with two separate ToolUse blocks rather than waiting for the first answer before asking the second question.

Each tool call gets its own unique ID. Your code has to run each requested function and return a result for every one of them, with each result stamped with the ID of the request it answers.

Those IDs are what make the matching unambiguous. Your results don't have to come back in the same order the requests were made.

If the second calculation finishes first, you can list its result first. CLD will still match it to the correct question, because the ID, not the position, carries the correspondence.

In the calculator example, CLD attributes twenty to the first question and sixty to the second, guided purely by the matching IDs. Order is your choice. Identity is not.

## Building the Follow-up Request

With your result in hand, you append it to the conversation history. It goes in as a user message whose content is a list holding the tool result block:

```python
messages.append(
    {
        "role": "user",
        "content": [
            {
                "type": "tool_result",
                "tool_use_id": tool_use.id,
                "content": result,
                "is_error": False,
            }
        ],
    }
)
```

Here `result` is whatever string your function returned, the formatted current time in this case. And `tool_use.id` comes directly from the block you extracted earlier.

Taking the ID from the block guarantees the match. You're not copying an identifier by hand and hoping you got it right. `is_error` is `False` because the call succeeded.

Now step back and look at your complete message history. It contains three messages that tell a complete story:

- The original user message, asking the question.
- The assistant message, with its text and tool use blocks requesting the time.
- The user message carrying the tool result block.

That completeness isn't bookkeeping for its own sake. CLD has no memory outside what you send, so this history is its understanding of what has happened.

Each element earns its place. Without the question, CLD wouldn't know what the time is for. Without its own tool request, it wouldn't know a result was expected. Without the result, it would have nothing new to say.

## Making the Final Request

Your follow-up request must include that complete history plus the new tool result. It looks almost identical to your first call, with one detail that's easy to get wrong.

You must still include the tool schema, even though you're not expecting CLD to make another tool call:

```python
final_response = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=messages,
    tools=[get_current_datetime_schema],
)
```

CLD needs the schema to understand the tool references already in your conversation history. Those blocks mention a tool by name, and the schema is what defines that name.

Leave the schemas out, and you hand CLD a transcript that references machinery it hasn't been told about in this request. Keeping `tools` in every request of a tool-using conversation is the simple rule that avoids the problem entirely.

CLD then responds with a final message that folds the tool result into a natural response for the user. Your user asked for the exact time in a particular format, and they get exactly that, phrased conversationally.

Better still, that answer is grounded in a real clock reading rather than a guess. The workflow is now complete: question, tool request, execution, result, final answer, with real code at every step.

You've enabled CLD to access real-time information through your custom function. That same loop is what you'll repeat when a question needs more than one tool.

## Key takeaways

- Find the tool use block by searching `response.content` for the block whose type is `"tool_use"`; never assume a fixed index, because CLD does not always write text before the request.
- `tool_use.input` is a dictionary of arguments; run the function with unpacking, as in `get_current_datetime(**tool_use.input)`.
- Return the outcome as a tool result block inside a user message, with `tool_use_id` matching the request's ID, `content` holding the output serialised as a string, and `is_error` flagging failure so CLD can correct itself.
- CLD can request several tools in one response; each has a unique ID, every one needs a result, and IDs — not ordering — determine which result answers which request.
- The follow-up request carries the complete history: original question, assistant message with the tool use block, and the tool result message.
- Keep the `tools` schemas in the follow-up request even when no further call is expected, because CLD needs them to interpret the tool references already in the history.
- CLD then produces the final answer incorporating the result, completing the tool use loop.

---

[← Previous: Handling message blocks](../24-handling-message-blocks/README.md) · [Back to module index](../../README.md) · [Next: Multi-turn conversations with tools](../26-multi-turn-conversations-with-tools/README.md)
