# Lesson 26: Sending Tool Results

> **Source:** [Sending tool results — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/sending-tool-results)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Extract a tool-use block from a response and execute the function with CLD's arguments.
- Build a tool-result block with the correct `tool_use_id`, string content, and `is_error` flag.
- Explain how ids match results to requests when several calls are in flight.
- Send the follow-up request with full history and the tool schema still attached.

CLD has requested a tool call. Now you execute the function and send the results back.

That return trip completes the tool use workflow: you give CLD the information it asked for, and it can finish answering the user.

## Running the Tool Function

When CLD responds with a tool use block, you extract the input parameters and call your function. Here is how you access those parameters:

```python
# Find the tool use block
tool_use_block = next(b for b in response.content if b.type == "tool_use")

# Get the input parameters CLD chose
input_params = tool_use_block.input

# Call your function with them
result = get_current_datetime(**input_params)
```

Three details deserve your attention.

First, find the block by its type, not its position. CLD does not always write text before the tool use block, so a fixed index such as `response.content[1]` can raise an `IndexError` on exactly the responses where CLD got straight to business. Type-based selection is robust to layout.

Second, `input` is a dictionary whose keys match your schema's properties, here `date_format`. The double asterisk (`**`) unpacks that dictionary into keyword arguments, so your function receives `date_format="%H:%M:%S"` as if you had typed the call yourself.

That is why the parameter names in your function, your schema, and CLD's arguments must all agree.

Third, your result here is a string, ready to send back. When a tool returns richer data, you serialize it, and JSON is the usual choice, because what goes back into the conversation is content CLD reads as text.

Wrap execution in error handling from the start. If your function raises, remember the empty-format validation, you do not crash the conversation.

You report the failure to CLD as an error result instead, and CLD can retry with corrected arguments. That is the feedback loop the tool-function lesson promised, and the `is_error` flag below is how you close it.

## Tool Result Block

After you run the tool, you send the results back to CLD in a tool result block. It travels inside a user-role message, and it has several important properties:

- **`type`** — `"tool_result"`, identifying the block.
- **`tool_use_id`** — copied from the tool use block you are answering. It must match the ID from the original request exactly, because it tells CLD which request this result satisfies.
- **`content`** — the output from your tool function, converted to a string. For the time question, something like `"12:47:13"`.
- **`is_error`** — `False` for success. Set it to `True` if an error occurred during execution, and put the error message in `content`, so CLD can adjust, retry, or explain the problem to the user.

You might wonder why a tool result travels in a user message. From the conversation's perspective, it is information supplied to CLD from outside, like user input.

The role marks provenance, not authorship. Your application is feeding the model data it requested.

## Handling Multiple Tool Calls

CLD can request multiple tool calls in a single response. Suppose a user asks what 10 + 10 is and what 30 + 30 is, with a calculator tool available. CLD might send two separate tool use blocks, one per sum.

Each tool use block gets a unique ID, and you must match those IDs when you send back results. You execute both calls and return two tool-result blocks in the follow-up message, each carrying the id of the call it answers.

This ID system ensures CLD matches each result with its corresponding request, even if your results arrive in a different order. You can list the 60 before the 20; CLD matches by id, not position.

That design also scales to parallel execution. You run the calls concurrently, collect results as they finish, and let the ids sort out the correspondence. The multi-tool lesson later in this section builds on exactly that.

Internalize the rule: every tool-use block must be answered by exactly one tool-result block with the same id, in the very next user message.

Missing or mismatched ids are the most common tool-use bug. They surface as API errors about tool results not corresponding to tool uses. When you see that error, audit your id handling first.

## Sending the Follow-up Request

Your follow-up request to CLD must include the complete conversation history plus the new tool result. First you append the result:

```python
messages.append({
    "role": "user",
    "content": [{
        "type": "tool_result",
        "tool_use_id": tool_use_block.id,
        "content": result,
        "is_error": False,
    }],
})
```

Then you send the request again, with that updated history:

```python
response = client.messages.create(
    model=MODEL,
    max_tokens=1000,
    messages=messages,
    tools=[get_current_datetime_schema],
)
```

Notice two things. Your history is complete: the original question, CLD's complete multi-block reply, and your tool result. Nothing was summarized or dropped, so CLD sees its own tool request and your result in context.

And you include the tool schema again, even though CLD probably will not need to call tools again for this question. CLD needs the schema present to understand the tool references in the conversation history.

Omitting `tools` on the follow-up is a classic mistake. The conversation mentions a tool your request no longer defines.

## Complete Workflow

Here is the full process:

1. The user asks a question requiring tool use.
2. CLD responds with a tool use block instead of a final answer.
3. You execute the requested tool function with CLD's arguments.
4. You send a follow-up request with the tool result, matched by id, plus full history and schema.
5. CLD provides a final answer using the tool output.

That final request includes your complete message history, the tool result block, and the tool schema. CLD then responds with a regular text message that incorporates the information from your tool execution.

For the time question, the user asked for the exact time in HH:MM:SS and gets it, accurate to the second, because your code read a real clock.

Everything else in this section elaborates on these five steps: looping the cycle when CLD needs several rounds, offering multiple tools at once, and using built-in tools where Anthropic runs the execution side.

But the five steps are the atom. Get them right, block selection by type, id matching, complete history, schema on every request, and the elaborations become straightforward.

## Key takeaways

- Extract the tool-use block by type, unpack `input` with `**`, execute, and handle errors as results rather than crashes.
- A tool-result block carries `tool_use_id` (must match), string `content`, and `is_error`.
- Ids match results to requests across multiple parallel calls; order does not matter, completeness does.
- Every tool-use block needs exactly one answering result in the next user message.
- Follow-up requests include full history *and* the tool schemas, every time.

---

**Previous:** [Lesson 25: Handling Message Blocks](../25-handling-message-blocks/README.md) · **Next:** [Lesson 27: Multi-Turn Conversations with Tools](../27-multi-turn-conversations-with-tools/README.md) · [Back to Module 12 index](../../README.md)
