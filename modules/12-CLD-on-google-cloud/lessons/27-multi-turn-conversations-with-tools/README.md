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

## One question, several tool calls

The single tool cycle from the previous lessons answers questions like "What time is it?" Real requests chain. Ask "What day is 103 days from today?" and no single tool suffices: CLD must first learn today's date, then add 103 days to it, then answer. Two tools, in sequence, where the second call's arguments depend on the first call's result.

Behind the scenes, that one user question becomes a small conversation of its own:

1. User asks: "What day is 103 days from today?"
2. CLD responds with a tool-use block requesting `get_current_datetime`.
3. Your server runs it and returns the current date as a tool result.
4. CLD, now knowing today, requests `add_duration_to_datetime` with that date and 103 days.
5. Your server runs it and returns the computed date.
6. CLD has everything it needs and gives the final answer.

Your application must drive this automatically. The user asked once; the back-and-forth between CLD and your tools is machinery they should never have to supervise. That machinery is a loop.

## The conversation loop, in outline

The pattern is simple to state: keep calling CLD, executing any tools it requests, until a response arrives with no tool request. That response is the final answer.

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

Each iteration appends CLD's complete reply to history, checks whether it asked for tools, and if so executes them and appends the results as a user message before looping. The loop is the heart of every tool-using application — and, scaled up, of agents generally. The next lesson fills in the details: how to detect a tool request reliably, how `run_tools` processes blocks, and how errors are handled.

Before that, the supporting helpers need to grow up. The loop passes around full messages and block lists, and the helpers written for plain-text chat will break on them.

## Refactoring the message helpers

The original `add_user_message` and `add_assistant_message` assumed content was always a string. Tool-enabled conversations violate that assumption constantly: assistant turns are block lists, user turns carry tool results. The refactor makes both helpers accept three shapes — a string, a list of blocks, or a complete `Message` object from the SDK:

```python
from anthropic.types import Message


def add_user_message(messages, message):
    content = message.content if isinstance(message, Message) else message
    messages.append({"role": "user", "content": content})


def add_assistant_message(messages, message):
    content = message.content if isinstance(message, Message) else message
    messages.append({"role": "assistant", "content": content})
```

The `isinstance` check unwraps a `Message` to its content blocks; anything else — string or block list — passes through as-is. The important property is preservation: when CLD's response goes into history, every block goes in, exactly as received. Helpers that silently strip tool-use blocks are a classic source of "tool result does not match any tool use" errors, because the result you append later references a call that history no longer contains.

## Updating the chat function

The `chat` helper changes in two ways: it accepts a `tools` list, and it returns the full message instead of extracted text.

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

Returning the full message is essential. The loop needs more than text: it needs the content blocks to find tool requests, and the stop reason to know whether CLD is done. A helper that returns only text throws away exactly the information tool handling depends on. Build the params dictionary conditionally so optional arguments — tools, system prompt, stop sequences — are sent only when provided, keeping requests clean.

Note that the client here is the same `AnthropicVertex` client from earlier in the course. Multi-turn tool use changes conversation management, not transport: same endpoint, same authentication through Google Cloud, same billing.

## Extracting text when you need it

Since `chat` now returns messages, displaying a reply needs a small extractor that pulls the text blocks out and joins them:

```python
def text_from_message(message):
    return "\n".join(
        block.text for block in message.content if block.type == "text"
    )
```

This is for presentation — printing CLD's preamble while tools run, or showing the final answer. It is deliberately separate from history handling: what you *display* is text; what you *store* is the complete block list. Keeping those two concerns in different functions prevents the display path from corrupting the transcript.

## Why the refactor matters

These changes look like plumbing, but each one removes a class of bug:

- **Multiple blocks per message** are handled by design, not by exception.
- **Flexible inputs** mean call sites pass whatever they have — string, blocks, message — without conversion ceremony.
- **Full preservation** keeps tool requests and results matched in history.
- **Tool support in `chat`** means every request in the loop carries the schemas, satisfying the rule from the previous lesson.

With foundations in place, the next lesson implements the loop for real: detecting tool requests via `stop_reason`, executing blocks in `run_tools`, routing by tool name, and returning errors CLD can recover from.

## Key takeaways

- One user question can require several sequential tool calls; a loop drives them automatically.
- The loop: call CLD, append reply, stop if no tool requested, else execute tools, append results, repeat.
- Message helpers must accept strings, block lists, and full `Message` objects — and preserve content verbatim.
- `chat` takes a tools list and returns the full message; text extraction is a separate, display-only helper.

---

**Previous:** [Lesson 26: Sending Tool Results](../26-sending-tool-results/README.md) · **Next:** [Lesson 28: Implementing Multiple Turns](../28-implementing-multiple-turns/README.md) · [Back to Module 12 index](../../README.md)
