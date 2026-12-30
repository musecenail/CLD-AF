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

## Why one tool call is often not enough

The earlier tool lessons handled a tidy case: the user asks something, CLD requests one function, you run it, you send the result back, and CLD answers. Real questions are frequently less tidy. Some of them decompose into a chain, where the output of one step becomes the input to the next, and CLD cannot even formulate the second request until it has seen the first result.

A small date example makes the dependency obvious. Suppose someone asks which day of the week falls a hundred and three days from now. CLD does not know today's date from its own knowledge, and it is also not the most reliable calculator for date arithmetic. Two separate capabilities are needed, in a fixed order. First, a function that reports the current date and time supplies the starting point. Only once that value is known can a second function, one that adds a duration to a date-time, be called with sensible arguments. Neither call alone answers the question, and the second call cannot be prepared in advance because its main argument is precisely what the first call produces.

That ordering constraint is the defining feature of this pattern. It differs from asking two independent questions at once, where both requests could be issued together. Here the requests are sequential by necessity: information flows from tool, to CLD, and back out into the next tool request. Your application therefore has to be prepared for CLD to ask, receive, think again, and ask for something else — possibly several times — before it finally has enough material to compose an answer for the user. If your code assumes exactly one round trip, it will either stop after the first result and present an unfinished exchange, or it will need awkward special-case handling for every possible chain length. A general loop removes that assumption.

## The exchange, step by step

It helps to picture the conversation history growing one message at a time. The user message opens the exchange with the original question. CLD's first reply is not an answer but a request, expressed as a tool use block naming the current-date function and carrying whatever arguments that function needs. Your server notices the request, runs the function locally, and appends a user-role message containing a tool result block with the date. That message goes back to CLD as part of the full history on the next request.

Now CLD has the starting date, so it can reason about what remains: adding the offset. Its next reply contains another tool use block, this time for the duration-adding function, with arguments built from the date it just received plus the number of days from the original question. Your server runs that function too and returns a second tool result. Only on the following turn, with both the starting point and the computed target date in its history, does CLD reply with ordinary text naming the weekday.

## A loop instead of a fixed sequence

Because you cannot know in advance how many rounds a question will need — zero for a question CLD can answer directly, one for a simple lookup, several for a chained calculation — the natural control structure is a loop with an exit test. In outline:

```python
def run_conversation(messages):
    while True:
        response = chat(messages, tools=available_tools)
        add_assistant_message(messages, response)

        if not asks_for_a_tool(response):
            break

        results = run_tools(response)
        add_user_message(messages, results)

    return messages
```

Read it as a small state machine. Each iteration sends the current history, records CLD's reply in that history immediately, and then decides. If the reply contains no tool request, it must be the final answer, so the loop breaks and the completed history is returned. If it does contain a request, you execute the requested work, append the results as the next user message, and go around again, giving CLD a chance to use those results — either to answer or to request something further.

## Making the helpers block-aware

The loop above leans on helper functions written earlier in the course, and those helpers were built for a simpler world in which messages were plain strings. Tool traffic breaks that assumption: an assistant reply may mix explanatory text with one or more tool use blocks, and a user message may consist entirely of tool result blocks. Before the loop can work, the helpers need to handle all of these shapes.

The message-adding helpers are the first to change. Instead of assuming their argument is a string, they should accept three kinds of input: a string for ordinary typed messages, a list of blocks for tool results, and a complete message object as returned by the API. The trick is to normalise at the boundary. If the caller passes a full message object, store its `content` — the list of blocks — in the history; otherwise store whatever was passed, unchanged.

```python
from anthropic.types import Message

def add_user_message(messages, content):
    if isinstance(content, Message):
        content = content.content
    messages.append({"role": "user", "content": content})

def add_assistant_message(messages, content):
    if isinstance(content, Message):
        content = content.content
    messages.append({"role": "assistant", "content": content})
```

## Letting the chat helper carry tools

The second helper to revisit is the one that actually calls the API. In its earlier form it accepted messages, an optional system prompt, sampling settings, and stop sequences, and it returned only the text of CLD's reply. Both halves of that design need to change for tool work.

On the way in, the helper must be able to forward tool schemas. The clean approach is to build the request parameters as a dictionary, always including the essentials — model, token limit, messages, temperature, stop sequences — and then adding optional entries only when the caller supplied them. If a list of tools was passed, it goes in under the `tools` key; if a system prompt was passed, it goes in under `system`. Building the dictionary conditionally avoids sending empty or null values for features a particular call is not using.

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

On the way out, the helper should return the complete message object rather than extracted text. That may feel like a step backwards if you liked receiving a tidy string, but text alone throws away exactly the information the loop needs: whether a tool was requested, which tool, with what arguments, and under what identifier. The full message preserves all of that, along with metadata such as the stop reason. Callers who only want prose can extract it, which leads to the third helper.

## Pulling text back out

Returning full messages creates a recurring small need: showing a human what CLD said, or logging progress during a multi-round exchange. A tiny extraction helper covers it by walking the content blocks, keeping the ones whose type is text, and joining their text with newlines.

```python
def text_from_message(message):
    parts = [block.text for block in message.content
             if block.type == "text"]
    return "\n".join(parts)
```

## Where this leaves the design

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
