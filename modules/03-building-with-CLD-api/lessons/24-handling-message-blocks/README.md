# Handling Message Blocks

> **Source:** [Handling message blocks on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/handling-message-blocks) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Make a tool-enabled API call by passing a `tools` list of schemas alongside the usual model, token limit, and messages.
- Understand how responses change once tools are available: an assistant message can contain several content blocks instead of a single block of text.
- Distinguish a text block from a tool use block, and know the fields a tool use block carries — its type, an ID, the tool name, and the input arguments.
- Preserve the complete multi-block assistant message in conversation history, because CLD stores no history of its own.
- Trace the full tool usage flow and recognise why helper functions written for text-only replies need updating.

## Adding tools to the request

Up to now, an API call has consisted of a model, a token limit, and a list of messages. Enabling tools adds one more parameter: `tools`, whose value is a list of the schemas you built in the previous lesson. Everything else about the request stays familiar, which is deliberate — tool use extends the conversation pattern you already know rather than replacing it.

An equivalent call, asking for the exact current time in a specific layout, looks like this:

```python
messages = []

messages.append(
    {
        "role": "user",
        "content": "What is the exact time, formatted as HH:MM:SS?",
    }
)

response = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=messages,
    tools=[get_current_datetime_schema],
)
```

Two details in this snippet carry weight. First, the question itself asks for a format, hours, minutes, and seconds. That gives CLD something concrete to translate into a tool argument — a `strftime` pattern such as `%H:%M:%S` — and lets you verify from the returned request whether it understood both the tool and the format convention described in the schema. Second, `tools` takes a *list* even when there is only one tool. That is because the general case is several tools on offer at once, as the reminder project will soon have; the single-tool call is just the list with one element. Each element is a schema, not a function: you are advertising capabilities, and CLD will respond by asking for one of them by name.

Note what does not happen: CLD is not forced to use a tool merely because one is offered. It reads the question, considers the advertised tools, and decides. For a question about the exact current time, its own knowledge cannot supply the answer and the offered tool plainly can, so a tool request is the expected outcome. For a question it can answer from knowledge, it may simply answer. Offering tools expands CLD's options; it does not compel a particular path.

## Responses become multi-block

The visible change arrives in the response. In text-only work, an assistant message's content was effectively a single block of text, and code could treat it that way. Once CLD decides to use a tool, the reply is a **multi-block message**: the `content` is a list containing more than one block, of different kinds. (Blocks are sometimes called "parts" in discussion of this API; the terms refer to the same units.)

A typical tool-using reply contains two blocks:

- A **text block**, holding human-readable prose in which CLD explains what it is doing — along the lines of saying it will look up the current time. This is the part you would show a user as a status update, and it is also part of the conversation record.
- A **tool use block**, which is not prose at all but a structured instruction to your code: run this tool, with these arguments.

The tool use block carries four pieces of information. Its **type** designates it as `"tool_use"`, which is how your code recognises it among the blocks. It has an **ID**, a unique identifier for this particular tool call, which becomes essential later when you send the result back and must say which request the result answers. It has the **name** of the function CLD wants run, matching a name from the schemas you offered, such as `get_current_datetime`. And it has the **input**: the arguments CLD chose, as a dictionary — in the time example, a mapping that pairs `date_format` with the pattern for hours, minutes, and seconds.

It also means assumptions from text-only code break. Code that grabs the first block and reads its text may now be reading a preamble while the actual instruction sits in the next block, or may fail outright on a reply that contains a tool use block and no text at all. From here on, handling a response means inspecting a list of typed blocks and dealing with each kind appropriately.

## Preserving the whole assistant message

CLD keeps no memory of the conversation between requests. Every call must carry the full history, assembled by your code — a fact established earlier in the course, but one that gains teeth with tool use. When CLD replies with a multi-block message, you must append that message to your history **with its entire content structure intact**, all blocks included:

```python
messages.append(
    {
        "role": "assistant",
        "content": response.content,
    }
)
```

The temptation is to extract just the text, or just the tool request, and store that. Resist it. The follow-up request, in which you return the tool's result, only makes sense to CLD in the context of the complete exchange: the user's question, CLD's own reply including the tool use block with its ID, and then the result tied to that ID. Drop the tool use block and the result you send next refers to a request that, as far as the history shows, never happened. Drop the text block and you have altered what CLD said, which can subtly derail its continuation. Passing `response.content` through unchanged is both the simplest and the correct approach: whatever blocks CLD sent are exactly the blocks that go into history.

## The complete flow, end to end

With these pieces, the tool usage process can be stated as a five-step pattern that the remaining lessons fill in:

1. Send the user message together with the tool schemas.
2. Receive an assistant message containing a text block and a tool use block.
3. Extract the tool information — name, input, ID — and execute the actual function.
4. Send the tool result back to CLD, along with the complete conversation history.
5. Receive CLD's final response, which uses the result to answer the user.

Each step depends on the message structure being handled carefully. The schemas in step 1 determine the quality of the request in step 2; preserving the blocks in step 2 makes step 4 intelligible; the ID captured in step 3 is what links the result in step 4 to the request it answers. Most tool-use bugs are not exotic — they are a dropped block, a mismatched ID, or a history that does not reflect what actually happened.

## Updating your helper functions

Earlier in the course, helper functions such as `add_user_message()` and `add_assistant_message()` were introduced to keep history management tidy, along with a `chat()` function that sends the history and returns the reply. Those helpers were written for a world of single text blocks: they likely accept a string and wrap it into a message, or extract text from a response.

Tool use outgrows those assumptions. The assistant-message helper now needs to accept the full list of content blocks from a response, not just a string. The user-message helper will soon need to accept tool result blocks as well as plain text. And any code that displays or returns "the reply" needs a decision about what to do with each block type — show the text, act on the tool use, or both.

The lesson flags this as necessary maintenance rather than presenting it as an afterthought, and it is worth treating that way in your own projects. When a new content type enters a system, every helper that touches messages is a place where the old assumption can silently corrupt the new flow. Updating the helpers to pass block lists through faithfully — storing exactly what was sent and received — is what makes multi-block conversations robust, and it sets up the next lesson: executing the requested tool and sending its result back.

## Key takeaways

- Enable tools by passing a `tools` list of schemas to `client.messages.create`, alongside the model, `max_tokens`, and messages; offering a tool lets CLD choose it, it does not force a call.
- With tools available, an assistant reply can be a multi-block message whose `content` list mixes block types instead of holding a single text block.
- A text block is human-readable explanation; a tool use block is a structured instruction carrying a type of `"tool_use"`, a unique ID, the tool name, and the input arguments as a dictionary.
- CLD stores no conversation history, so append the assistant message with `response.content` preserved whole — every block — or later tool results will not line up with the requests they answer.
- The flow is: send question plus schemas, receive text and tool use blocks, extract and execute, return the result with full history, receive the final answer.
- Helper functions written for text-only messages, such as the add-message helpers, must be updated to handle multi-block content faithfully.

---

[← Previous: Tool schemas](../23-tool-schemas/README.md) · [Back to module index](../../README.md) · [Next: Sending tool results](../25-sending-tool-results/README.md)
