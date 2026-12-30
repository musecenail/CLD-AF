# Handling Message Blocks

> **Source:** [Handling message blocks on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/handling-message-blocks) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Make a tool-enabled API call by passing a `tools` list of schemas alongside the usual model, token limit, and messages.
- Understand how responses change once tools are available: an assistant message can contain several content blocks instead of a single block of text.
- Distinguish a text block from a tool use block, and know the fields a tool use block carries — its type, an ID, the tool name, and the input arguments.
- Preserve the complete multi-block assistant message in conversation history, because CLD stores no history of its own.
- Trace the full tool usage flow and recognise why helper functions written for text-only replies need updating.

When you work with CLD's tool functionality, you meet a new response structure. It's different from the simple text responses you've seen so far.

Instead of a single text block, CLD can return a multi-block message. That message can hold ordinary text and tool usage information side by side.

## Making Tool-Enabled API Calls

To let CLD use tools, you add a `tools` parameter to your API call. Everything else stays familiar: a model, a token limit, and your list of messages.

Tool use extends the conversation pattern you already know. It doesn't replace it. Here's how you structure the request:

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

The `tools` parameter takes a list of JSON schemas. Each schema describes an available function CLD can call.

Notice that you pass a list even though you only have one tool. The general case is several tools on offer at once, as your reminder project will soon have. A single-tool call is just that list with one element.

Also notice what you're sending: schemas, not functions. You're advertising capabilities. CLD responds by asking for one of them by name, and your code does the actual running.

Look at the question itself, too. It asks for the exact time in a specific layout, hours, minutes, and seconds.

That gives CLD something concrete to translate into a tool argument, a `strftime` pattern like `%H:%M:%S`. When the request comes back, you can verify whether it understood both the tool and the format convention you described in the schema.

One more thing to be clear about: offering a tool doesn't force CLD to use it. CLD reads your question, considers the tools you've advertised, and decides.

For a question about the exact current time, its own knowledge can't supply the answer and your tool plainly can, so expect a tool request. For a question it can answer from knowledge, it may simply answer.

Offering tools expands CLD's options. It doesn't compel a particular path.

## Understanding Multi-Block Messages

The visible change arrives in the response. When CLD decides to use a tool, it returns an assistant message with multiple blocks in the content list.

That's a significant change from the text-only responses you've worked with before. Your `content` is now a list of blocks of different kinds. You may also hear blocks called "parts" — the terms refer to the same units.

A multi-block message typically contains two things:

- **Text Block** — human-readable text explaining what CLD is doing, along the lines of saying it will look up the current time for you.
- **ToolUse Block** — instructions for your code about which tool to call and what parameters to use.

Treat the text block as something you could show a user as a status update. It's also part of the conversation record, which matters in the next section.

The tool use block isn't prose at all. It's a structured instruction, and it includes four pieces of information:

- **The type designation `"tool_use"`** — this is how your code recognises the block among the others.
- **An ID** for tracking this particular tool call. You'll need it when you send the result back and have to say which request the result answers.
- **The name** of the function CLD wants run, matching a name from the schemas you offered, like `get_current_datetime`.
- **Input parameters** formatted as a dictionary. In this example, that dictionary pairs `date_format` with the pattern for hours, minutes, and seconds.

This new shape breaks assumptions from your text-only code. Code that grabs the first block and reads its text may now be reading a preamble while the real instruction sits in the next block.

Worse, it may fail outright on a reply that contains a tool use block and no text at all. From here on, handling a response means inspecting a list of typed blocks and dealing with each kind appropriately.

## Managing Conversation History with Multi-Block Messages

Remember that CLD doesn't store conversation history. You manage it manually, and every call you make has to carry the full history your code has assembled.

That fact gains teeth with tool use. When CLD replies with a multi-block message, you must preserve the entire content structure, including all blocks.

Here's how you append that assistant message to your history properly:

```python
messages.append(
    {
        "role": "assistant",
        "content": response.content,
    }
)
```

Passing `response.content` through unchanged is both the simplest approach and the correct one. Whatever blocks CLD sent are exactly the blocks that go into your history.

Resist the temptation to extract just the text, or just the tool request, and store only that. Your follow-up request, where you return the tool's result, only makes sense in the context of the complete exchange.

Drop the tool use block, and the result you send next refers to a request that, as far as the history shows, never happened. Drop the text block, and you've altered what CLD said, which can subtly derail its continuation.

Preserving both blocks keeps the conversation context intact for your subsequent API calls. The ID in the tool use block is what your result will tie back to.

## The Complete Tool Usage Flow

You now have enough pieces to state the whole process. The tool usage flow follows this pattern:

1. Send the user message, together with your tool schemas, to CLD.
2. Receive an assistant message containing a text block and a tool use block.
3. Extract the tool information — name, input, and ID — and execute the actual function.
4. Send the tool result back to CLD, along with the complete conversation history.
5. Receive CLD's final response, which uses the result to answer the user.

Each step depends on you handling the message structure carefully. Your schemas in step 1 determine the quality of the request in step 2.

Preserving the blocks in step 2 is what makes step 4 intelligible. The ID you capture in step 3 is what links your result in step 4 to the request it answers.

Most tool-use bugs aren't exotic. They're a dropped block, a mismatched ID, or a history that doesn't reflect what actually happened.

## Updating Helper Functions

If you've been using helper functions like `add_user_message()` and `add_assistant_message()`, you'll need to update them. The same goes for a `chat()` helper that sends your history and returns the reply.

Your current versions likely only support single text blocks. They probably accept a string and wrap it into a message, or extract text from a response.

Now they need to accommodate more complex content structures, including tool use blocks. Your assistant-message helper has to accept the full list of content blocks from a response, not just a string.

Your user-message helper will soon need to accept tool result blocks as well as plain text. And any code that displays or returns "the reply" needs a decision about each block type: show the text, act on the tool use, or both.

Update your helpers to pass block lists through faithfully, storing exactly what was sent and received. That's what makes multi-block conversations robust.

This handling is essential if you want to build applications that integrate CLD's tool capabilities cleanly while keeping the conversation flowing properly. Next, you'll execute the requested tool and send its result back.

## Key takeaways

- Enable tools by passing a `tools` list of schemas to `client.messages.create`, alongside the model, `max_tokens`, and messages; offering a tool lets CLD choose it, it does not force a call.
- With tools available, an assistant reply can be a multi-block message whose `content` list mixes block types instead of holding a single text block.
- A text block is human-readable explanation; a tool use block is a structured instruction carrying a type of `"tool_use"`, a unique ID, the tool name, and the input arguments as a dictionary.
- CLD stores no conversation history, so append the assistant message with `response.content` preserved whole — every block — or later tool results will not line up with the requests they answer.
- The flow is: send question plus schemas, receive text and tool use blocks, extract and execute, return the result with full history, receive the final answer.
- Helper functions written for text-only messages, such as the add-message helpers, must be updated to handle multi-block content faithfully.

---

[← Previous: Tool schemas](../23-tool-schemas/README.md) · [Back to module index](../../README.md) · [Next: Sending tool results](../25-sending-tool-results/README.md)
