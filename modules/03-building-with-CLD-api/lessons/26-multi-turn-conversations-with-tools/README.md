# Multi-turn Conversations with Tools

> **Source:** [Multi-turn conversations with tools on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/multi-turn-conversations-with-tools) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Recognise when a single user question requires several tool calls made one after another, rather than a single call.
- Trace the back-and-forth between your server and CLD when each answer unlocks the next tool request.
- Sketch a loop that keeps the exchange going until CLD stops asking for tools and replies in plain text.
- Refactor the message helpers so they accept a plain string, a list of content blocks, or a complete response message.
- Refactor the chat helper so it can forward tool schemas and return the whole message object instead of only its text.
- Extract readable text from a multi-block message when you need something to show a person.

First, get your notebook ready. Download `notebooks.zip` from the Downloads section at the end of this lesson and unzip it.

Put `001_tools_007.ipynb` in the same folder as your `.env` file. As before, the notebook needs an older version of the Anthropic Python SDK:

```python
%pip install "anthropic<1" python-dotenv
```

Run that in a new cell, then restart the notebook's kernel so the packages load.

Now consider a harder kind of question. So far, you've handled a tidy case: CLD requests one function, you run it, you send the result back, and CLD answers.

Real questions are often less tidy. When you build applications with multiple tools, CLD may need to call several of them in sequence to answer a single user question.

Suppose a user asks what day of the week falls 103 days from today. CLD doesn't know today's date from its own knowledge, and it isn't the most reliable calculator for date arithmetic either.

So it needs two capabilities, in a fixed order. First it gets the current date, then it adds 103 days to that date.

Neither call alone answers the question. And the second call can't be prepared in advance, because its main argument is exactly what the first call produces.

Unlike two independent questions, which could be asked at once, these requests are sequential by necessity. Information flows from a tool, to CLD, and back out into the next tool request. Your application has to handle that automatically.

## The Multi-Turn Tool Pattern

Walk through what happens behind the scenes, and watch your conversation history grow one message at a time:

1. Your user asks what day falls 103 days from today.
2. CLD responds with a tool use block requesting `get_current_datetime`. This isn't an answer yet — it's a request.
3. Your server calls that function and returns the result in a user-role message holding a tool result block.
4. Now CLD has the starting date, so it can reason about what remains. It requests `add_duration_to_datetime`, with arguments built from the date it just received plus the offset from the original question.
5. Your server calls that function too and returns a second tool result.
6. CLD now has both the starting point and the computed target date in its history, so it replies with ordinary text naming the weekday.

That could repeat several times for a longer chain. If your code assumes exactly one round trip, it will stop after the first result and present an unfinished exchange, or you'll end up with awkward special cases for every possible chain length.

## Building a Conversation Loop

You can't know in advance how many rounds a question needs. It might be zero, for a question CLD can answer directly. It might be one, for a simple lookup. It might be several, for a chained calculation.

So you need a conversation loop that continues until CLD stops requesting tools. Here's the shape of it:

```python
def run_conversation(messages):
    while True:
        response = chat(messages, tools=available_tools)
        add_assistant_message(messages, response)

        if not asks_for_a_tool(response):
            break

        tool_result_blocks = run_tools(response)
        add_user_message(messages, tool_result_blocks)

    return messages
```

Read it as a small state machine. Each iteration sends your current history and records CLD's reply in that history immediately.

Then you decide. If the reply contains no tool request, it must be the final answer, so you break and return the completed history.

If it does contain a request, you execute the requested work and append the results as the next user message. Then you go around again, giving CLD the chance to use those results — either to answer, or to request something further.

That loop leans on helper functions you wrote earlier in the course, and those helpers were built for a simpler world. Before the loop can work, you need to update them.

## Refactoring Helper Functions

Your helpers assumed messages were plain strings. Tool traffic breaks that assumption.

An assistant reply may mix explanatory text with one or more tool use blocks. A user message may consist entirely of tool result blocks. Your helpers need to handle all of these shapes.

### Updating Message Handlers

Start with `add_user_message` and `add_assistant_message`. They currently assume you're always working with plain text, so update them to handle full message objects:

```python
from anthropic.types import Message


def add_user_message(messages, message):
    content = message.content if isinstance(message, Message) else message
    messages.append({"role": "user", "content": content})


def add_assistant_message(messages, message):
    content = message.content if isinstance(message, Message) else message
    messages.append({"role": "assistant", "content": content})
```

The trick is to normalise at the boundary. If you pass a complete message object, the helper stores its `content` — the list of blocks — in your history.

Otherwise, it stores whatever you passed, unchanged. That lets you pass a string for an ordinary typed message, a list of blocks for tool results, or a complete message object from the API.

### Updating the Chat Function

Next, modify your `chat` function. In its earlier form it accepted messages, an optional system prompt, sampling settings, and stop sequences — and it returned only the text of CLD's reply.

Both halves of that design need to change. On the way in, the function must accept a list of tools and forward those schemas. On the way out, it must return the full message instead of just text:

```python
def chat(messages, system=None, temperature=1.0,
         stop_sequences=None, tools=None):
    params = {
        "model": model,
        "max_tokens": 1000,
        "messages": messages,
        "temperature": temperature,
        "stop_sequences": stop_sequences or [],
    }
    if tools:
        params["tools"] = tools
    if system:
        params["system"] = system
    return client.messages.create(**params)
```

Build your request parameters as a dictionary. Always include the essentials — model, token limit, messages, temperature, and stop sequences.

Then add optional entries only when the caller supplied them. Tools go in under the `tools` key, and a system prompt goes in under `system`.

Returning the complete message object may feel like a step backwards if you liked receiving a tidy string. But text alone throws away exactly what your loop needs.

You need to know whether a tool was requested, which tool, with what arguments, and under what identifier. The full message preserves all of that, along with metadata such as the stop reason.

### Extracting Text from Messages

Returning full messages creates a recurring small need. Sometimes you just want to show a human what CLD said, or log progress during a multi-round exchange.

So create a helper that extracts text when you need it:

```python
def text_from_message(message):
    parts = [block.text for block in message.content
             if block.type == "text"]
    return "\n".join(parts)
```

This walks the content blocks, keeps the ones whose type is text, and joins them together with newlines. That's what you display to users as the final response, while your history keeps every block intact.

## Key Improvements

These refactoring steps prepare your code for robust tool handling:

- **Flexible message handling** — your helper functions can now work with different message formats: strings, block lists, and full message objects.
- **Tool support in chat** — your chat function can receive tool schemas and pass them through when a call needs them.
- **Full message returns** — you get complete message objects instead of just text, preserving all blocks and metadata.
- **Text extraction utility** — you have an easy way to get readable text from complex messages when you need to show it to a person.

With these foundations in place, you're ready to implement the conversation loop itself. That's what lets CLD use as many tools as it needs, one after another, to answer a user's question.

## Downloads

- **Notebooks (`notebooks.zip`)** — includes `001_tools_007.ipynb`, the completed notebook for this lesson.

## Key takeaways

- Some questions need tools in sequence, because a later call's arguments depend on an earlier call's result — for example, fetching today's date before adding an offset to it.
- The exchange grows the history message by message: user question, assistant tool request, user tool result, and so on, until CLD replies with plain text.
- A conversation loop handles any number of rounds: send history, record the reply, stop if no tool was requested, otherwise run the tools, append results, and repeat.
- CLD, not a counter in your code, decides when the loop ends, by choosing whether to request another tool or answer.
- Message helpers should accept a string, a list of blocks, or a full message object, storing the object's `content` when one is given.
- The chat helper should forward tool schemas when supplied and return the complete message, preserving tool use blocks and metadata.
- A text-extraction helper that filters content blocks by type recovers readable prose from any multi-block message.

---

[← Previous: Sending tool results](../25-sending-tool-results/README.md) · [Back to module index](../../README.md) · [Next: Implementing multiple turns](../27-implementing-multiple-turns/README.md)
