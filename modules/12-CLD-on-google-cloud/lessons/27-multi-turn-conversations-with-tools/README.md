# Lesson 27: Multi-Turn Conversations with Tools

> **Source:** [Multi-turn conversations with tools — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/multi-turn-conversations-with-tools)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Describe the multi-turn pattern: several tool calls, in sequence, behind one user question.
- Sketch the conversation loop that runs until CLD stops requesting tools.
- Refactor message helpers to accept strings, block lists, and full message objects.
- Update the chat helper to accept tools and return the full message, and extract text from a message when needed.

When you build applications with multiple tools, you need to handle a new scenario: CLD may need to call several tools in sequence to answer a single user question.

The single tool cycle from the previous lessons answers questions like "What time is it?" Real requests chain.

Suppose a user asks what day is 103 days from today. No single tool suffices. CLD first needs the current date, then it needs to add 103 days to that date.

That creates a multi-turn pattern your application must handle automatically.

## The Multi-Turn Tool Pattern

Here is what happens behind the scenes when CLD needs multiple tools:

1. The user asks: "What day is 103 days from today?"
2. CLD responds with a tool use block requesting `get_current_datetime`.
3. Your server calls the function and returns the result.
4. CLD realizes it needs more information and requests `add_duration_to_datetime`, with today's date and 103 days.
5. Your server calls that function and returns the result.
6. CLD now has enough information to provide the final answer.

Notice the dependency. The second call's arguments depend on the first call's result, so you cannot run them together. You run them in sequence, one round at a time.

The user asked once. The back-and-forth between CLD and your tools is machinery they should never have to supervise, and that machinery is a loop.

## Building a Conversation Loop

To handle this pattern, you need a conversation loop that continues until CLD stops requesting tools. That final response, the one with no tool request, is the answer.

Here is the pattern in outline:

```python
def run_conversation(messages):
    while True:
        response = chat(messages, tools=TOOL_SCHEMAS)
        add_assistant_message(messages, response)

        if not response_is_requesting_tools(response):
            break

        tool_result_blocks = run_tools(response)
        add_user_message(messages, tool_result_blocks)

    return messages
```

Read each iteration. You call CLD, you append its complete reply to history, and you check whether it asked for tools.

If it did, you execute those tools and append the results as a user message before you loop. If it did not, you break, and the reply you just recorded is the final answer.

That loop is the heart of every tool-using application and, scaled up, of agents generally. In the next lesson you fill in the details: how you detect a tool request reliably, how `run_tools` processes blocks, and how you handle errors.

Before that, your supporting helpers need to grow up. The loop passes around full messages and block lists, and helpers written for plain-text chat will break on them.

## Refactoring Helper Functions

Before you implement the conversation loop, you update your helper functions to handle multiple message blocks properly.

### Updating Message Handlers

Your `add_user_message` and `add_assistant_message` functions currently assume they are always working with plain text. Tool-enabled conversations violate that assumption constantly: assistant turns are block lists, and user turns carry tool results.

Update both helpers to handle full message objects as well:

```python
from anthropic.types import Message


def add_user_message(messages, message):
    content = message.content if isinstance(message, Message) else message
    messages.append({"role": "user", "content": content})


def add_assistant_message(messages, message):
    content = message.content if isinstance(message, Message) else message
    messages.append({"role": "assistant", "content": content})
```

The `isinstance` check unwraps a `Message` to its content blocks. Anything else, a string or a list of blocks, passes through as-is.

So you can now pass in a string, a list of blocks, or a complete message object, whichever you have at the call site.

The important property is preservation. When CLD's response goes into history, every block goes in, exactly as you received it.

Helpers that silently strip tool-use blocks are a classic source of "tool result does not match any tool use" errors, because the result you append later references a call your history no longer contains.

### Updating the Chat Function

Next, modify your `chat` function in two ways: it accepts a list of tools, and it returns the full message instead of just text.

```python
def chat(messages, system=None, temperature=1.0, stop_sequences=None, tools=None):
    params = {
        "model": MODEL,
        "max_tokens": 1000,
        "messages": messages,
        "temperature": temperature,
    }
    if stop_sequences:
        params["stop_sequences"] = stop_sequences
    if tools:
        params["tools"] = tools
    if system:
        params["system"] = system
    return client.messages.create(**params)
```

Returning the full message is essential. Your loop needs more than text: it needs the content blocks to find tool requests, and the stop reason to know whether CLD is done.

A helper that returns only text throws away exactly the information tool handling depends on.

Build the `params` dictionary conditionally, as above, so you send optional arguments, tools, system prompt, stop sequences, only when you provide them. That keeps your requests clean.

Note that your client here is the same `AnthropicVertex` client from earlier in the course. Multi-turn tool use changes conversation management, not transport: same endpoint, same authentication through Google Cloud, same billing.

### Extracting Text from Messages

Since `chat` now returns full messages instead of just text, add a helper to extract text when you need it:

```python
def text_from_message(message):
    return "\n".join(
        block.text for block in message.content if block.type == "text"
    )
```

This function finds all the text blocks in a message and joins them together. You use it when you display the final response to users, or when you print CLD's preamble while tools run.

Keep it deliberately separate from history handling. What you display is text; what you store is the complete block list. Keeping those two concerns in different functions prevents your display path from corrupting the transcript.

## Why These Changes Matter

These refactoring steps prepare your code for the reality of tool-enabled conversations. Each one removes a class of bug:

- **Multiple blocks per message** — CLD's responses can contain both text and tool use blocks, and you now handle that by design rather than by exception.
- **Flexible message handling** — your functions work with various message formats, so call sites pass whatever they have without conversion ceremony.
- **Full message preservation** — you maintain all the information CLD provides, not just the text portions, so tool requests and results stay matched in history.
- **Tool list support** — your `chat` function can receive and use multiple tools, so every request in the loop carries the schemas, as the previous lesson required.

With these foundations in place, you are ready to implement the full conversation loop. It handles multiple tool calls automatically, creating a seamless experience where CLD can use whatever tools it needs to answer user questions completely.

## Key takeaways

- One user question can require several sequential tool calls; a loop drives them automatically.
- The loop: call CLD, append reply, stop if no tool requested, else execute tools, append results, repeat.
- Message helpers must accept strings, block lists, and full `Message` objects — and preserve content verbatim.
- `chat` takes a tools list and returns the full message; text extraction is a separate, display-only helper.

---

**Previous:** [Lesson 26: Sending Tool Results](../26-sending-tool-results/README.md) · **Next:** [Lesson 28: Implementing Multiple Turns](../28-implementing-multiple-turns/README.md) · [Back to Module 12 index](../../README.md)
