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

## Executing the requested call

CLD has asked; now your code acts. The steps are mechanical: find the tool-use block, read its arguments, call the function.

```python
tool_use_block = next(b for b in response.content if b.type == "tool_use")
input_params = tool_use_block.input
result = get_current_datetime(**input_params)
```

Three details deserve attention:

- **Find by type, not position.** The generator expression scans `response.content` for the block whose type is `"tool_use"`. CLD does not always write preamble text before the tool block, so indexing a fixed position like `response.content[1]` can raise an `IndexError` on exactly the responses where CLD got straight to business. Type-based selection is robust to layout.
- **`input` is a dictionary** whose keys match your schema's properties — here, `date_format`. The `**` unpacking turns it into keyword arguments, so the function receives `date_format="%H:%M:%S"` as if you had typed the call yourself. This is why parameter names in the function, the schema, and CLD's arguments must all agree.
- **The result is a string** in this case, ready to send back. Tools returning richer data serialize it — JSON is the usual choice — because what goes back into the conversation is content CLD reads as text.

Wrap execution in error handling from the start. If the function raises — remember the empty-format validation — you do not crash the conversation; you report the failure to CLD as an error result, and CLD can retry with corrected arguments. That is the feedback loop the tool-function lesson promised, and the `is_error` flag below is how you close it.

## The tool-result block

Results return to CLD as a user-role message containing a tool-result block:

```python
messages.append(
    {
        "role": "user",
        "content": [
            {
                "type": "tool_result",
                "tool_use_id": tool_use_block.id,
                "content": result,
                "is_error": False,
            }
        ],
    }
)
```

The fields:

- **`type`**: `"tool_result"`, identifying the block.
- **`tool_use_id`**: copied from the tool-use block you are answering. This is the link that tells CLD which request this result satisfies. It must match exactly.
- **`content`**: the function's output, as a string. For the time question, something like `"12:47:13"`.
- **`is_error`**: `False` for success. Set it `True` when execution failed, and put the error message in `content` — CLD reads it and can adjust, retry, or explain the problem to the user.

Why does a tool result travel in a *user* message? Because from the conversation's perspective, it is information supplied to CLD from outside, like user input. The role marks provenance, not authorship: your application is feeding the model data it requested.

## Multiple calls, matched by id

CLD can request several tools in one response. Ask "What is 10 + 10, and what is 30 + 30?" with a calculator tool available, and the response may contain two tool-use blocks — one per sum, each with its own unique id. You execute both and return two tool-result blocks in the follow-up message, each carrying the id of the call it answers.

The id system is what makes this unambiguous. Results can be listed in any order — the 60 before the 20 — because CLD matches by id, not position. This design also scales to parallel execution: run the calls concurrently, collect results as they finish, and let the ids sort out the correspondence. The multi-tool lesson later in the section builds on exactly this.

The rule to internalize: **every tool-use block must be answered by exactly one tool-result block with the same id**, in the very next user message. Missing or mismatched ids are the most common tool-use bug, and they surface as API errors about tool results not corresponding to tool uses. When you see that error, audit your id handling first.

## The follow-up request

With history updated — original question, CLD's complete multi-block reply, your tool result — send the follow-up:

```python
response = client.messages.create(
    model=MODEL,
    max_tokens=1000,
    messages=messages,
    tools=[get_current_datetime_schema],
)
```

Two things to note. First, the history is complete: nothing was summarized or dropped, so CLD sees its own tool request and your result in context. Second, **the tool schema is included again**, even though CLD probably will not call the tool a second time for this question. The schema must accompany the request because the history references the tool; CLD needs the definition present to interpret those references. Omitting `tools` on the follow-up is a classic mistake — the conversation mentions a tool the request no longer defines.

CLD's reply to the follow-up is an ordinary text answer, now incorporating the fetched time. The user asked for the exact time in HH:MM:SS, and gets it — accurate to the second, because your code read a real clock.

## The complete workflow

Assembled, one tool cycle is five steps:

1. User asks a question that needs outside information.
2. CLD responds with a tool-use block instead of a final answer.
3. Your code executes the function with CLD's arguments.
4. You append the tool result (matched by id) and resend, history and schema included.
5. CLD answers using the tool's output.

Everything else in this section is elaboration: looping this cycle when CLD needs several rounds, offering multiple tools at once, and using built-in tools where Anthropic runs the execution side. But the five steps above are the atom. Get them right — block selection by type, id matching, complete history, schema on every request — and the elaborations are straightforward.

## Key takeaways

- Extract the tool-use block by type, unpack `input` with `**`, execute, and handle errors as results rather than crashes.
- A tool-result block carries `tool_use_id` (must match), string `content`, and `is_error`.
- Ids match results to requests across multiple parallel calls; order does not matter, completeness does.
- Every tool-use block needs exactly one answering result in the next user message.
- Follow-up requests include full history *and* the tool schemas, every time.

---

**Previous:** [Lesson 25: Handling Message Blocks](../25-handling-message-blocks/README.md) · **Next:** [Lesson 27: Multi-Turn Conversations with Tools](../27-multi-turn-conversations-with-tools/README.md) · [Back to Module 12 index](../../README.md)
