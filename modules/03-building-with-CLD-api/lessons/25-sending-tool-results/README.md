# Sending Tool Results

> **Source:** [Sending tool results on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/sending-tool-results) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Extract the tool use block from a multi-block response by searching on block type rather than assuming a fixed position.
- Run the requested function by unpacking the block's input dictionary into keyword arguments.
- Package the outcome as a tool result block with the matching `tool_use_id`, the output as string content, and an `is_error` flag.
- Handle several tool calls in one response, matching each result to its request by ID even if results are returned in a different order.
- Assemble the follow-up request with the complete history and the tool schemas still included, and receive CLD's final answer.

## Finding and running the requested tool

The previous lesson ended with CLD's reply sitting in your history: a multi-block assistant message containing a text block and a tool use block. Now your code must act on that request. The first task is locating the tool use block inside `response.content`, and the reliable way is to search by type:

```python
tool_use = next(b for b in response.content if b.type == "tool_use")

tool_use.input
```

Searching by type, rather than reaching for a fixed index, matters because the composition of the reply is not guaranteed. CLD often writes a sentence of explanation before the tool use block, which would put the block at index 1 — but it does not always. A reply can begin directly with the tool request, in which case code that assumes `response.content[1]` either grabs the wrong block or raises an `IndexError` when the list has only one element. The generator expression above asks the question you actually mean — give me the block whose type is `"tool_use"` — and stays correct whatever else the reply contains and in whatever order.

The block's `input` attribute is a dictionary of the arguments CLD chose, keyed by parameter name. For the time tool, that might be a mapping from `date_format` to a pattern for hours, minutes, and seconds. Your function, however, expects keyword arguments, not a dictionary. Python's unpacking syntax bridges the two: prefixing the dictionary with `**` in a call spreads its key-value pairs into named arguments.

```python
result = get_current_datetime(**tool_use.input)
```

That single line is the moment the tool actually runs. The function validates its input, reads the clock, formats the result, and returns a string such as a time in `HH:MM:SS` layout. Everything before this line was negotiation; everything after it is reporting back. Note how clean the seam is: CLD supplied data, your function consumed it exactly as it would data from any other caller, and neither side needed to know the other's internals.

## The tool result block

Running the function is only half the job. CLD is waiting, in effect, for the outcome, and the outcome must be sent back in a specific structure: a **tool result block**, placed inside a user message. It feels slightly odd that a machine-generated result travels in a message with the user role, but that is the convention of the conversation format — from CLD's perspective, everything that is not its own speech arrives from the other side of the conversation, and the block type is what distinguishes a tool result from something a human typed.

A tool result block has three important properties:

- **`tool_use_id`** identifies which request this result answers. It must match the `id` of the corresponding tool use block exactly. This is the thread that ties result to request, and it becomes indispensable when several tools are called at once.
- **`content`** carries the output of running your tool, serialised as a string. Whatever your function returned — a time string, a JSON payload, a confirmation — is rendered into this field for CLD to read.
- **`is_error`** is a boolean flag, true when something went wrong during execution. This is where the meaningful error messages from the tool-functions lesson pay off: if the function raised, you can report the failure with this flag set and the message as content, giving CLD the information it needs to correct its arguments and try again rather than leaving it to guess.

## When CLD asks for several tools at once

A single response can contain more than one tool use block. If a user asks two independent things in one breath — the lesson's illustration is asking what ten plus ten is and what thirty plus thirty is — CLD may issue two calculator requests in the same reply rather than waiting for the first answer before asking the second question. Each request gets its own unique ID.

Your code must then run each requested function and return a result for every one of them, each result stamped with the ID of the request it answers. The IDs are what make this unambiguous. Results do not have to come back in the same order the requests were made: if the second calculation finishes first, its result can be listed first, and CLD will still match it to the correct question because the ID, not the position, carries the correspondence. In the illustration, the results for the two sums can be returned in either order and CLD will attribute twenty to the first question and sixty to the second, guided purely by the matching IDs.

## Building the follow-up request

With the result in hand, you append it to the conversation history as a user message whose content is a list containing the tool result block:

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

Here `result` is whatever string the function returned — for the time tool, the formatted current time — and `tool_use.id` is taken directly from the block you extracted earlier, guaranteeing the match rather than relying on copying an identifier by hand. `is_error` is `False` because the call succeeded.

Step back and look at the history as a whole. It now contains three messages that tell a complete story: the original user message asking the question, the assistant message with its text and tool use blocks requesting the time, and the user message carrying the tool result. That completeness is not bookkeeping for its own sake. CLD has no memory outside what you send, so this history *is* its understanding of what has happened. Each element earns its place: without the question it would not know what the time is for; without its own tool request it would not know a result was expected; without the result it would have nothing new to say.

## The final request — schemas still included

The follow-up call itself looks almost identical to the first one, and one detail in it is easy to get wrong: you must still include the tool schemas, even though you are not expecting CLD to call a tool again.

```python
final_response = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=messages,
    tools=[get_current_datetime_schema],
)
```

The schemas are not only an invitation to make new calls; they are also the reference that lets CLD interpret the tool use and tool result blocks already present in the history. Those blocks mention a tool by name, and the schema is what defines that name. Omit the schemas and you are handing CLD a transcript that references machinery it has not been told about in this request. Keeping `tools` in every request of a tool-using conversation is the simple rule that avoids the problem entirely.

CLD's reply to this call is the payoff: a final message that folds the tool result into a natural answer for the user. The user asked for the exact time in a particular format, and they receive exactly that, phrased conversationally and grounded in a real clock reading rather than a guess. The loop introduced at the start of the section — question, tool request, retrieval, final answer — has now been executed in full, with real code at every step.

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
