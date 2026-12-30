# Response streaming

> **Source:** [Response streaming on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/response-streaming) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- The user-experience problem with waiting for complete responses, and how streaming fixes it
- How streaming works: an initial response followed by a series of events carrying pieces of the reply
- The six stream event types and which ones carry the text
- Two implementations: raw events with `stream=True`, and the SDK's simplified `messages.stream()` text interface
- Recovering the complete assembled message after streaming, for storage and history

## The problem: dead air

Generation is sequential, so a substantial reply can take 10–30 seconds to produce. With a standard request, your server sends the user's message to CLD and waits for the *entire* response before returning anything. From the user's seat, that is up to half a minute staring at a spinner or a row of animated dots, with no evidence anything is happening. Users read silence as breakage: they refresh, resubmit, or leave.

Streaming removes the dead air. CLD begins sending pieces of the reply as soon as they are generated, your server forwards each piece to the client, and text appears word by word — the behavior users now expect from chat interfaces. Total generation time is unchanged; *perceived* responsiveness improves dramatically because the first visible token arrives in a fraction of the total time.

## How streaming works

With streaming enabled, the exchange is still a single request, but the response arrives as a sequence of events over time:

1. An **initial response** arrives almost immediately, confirming the request was received and generation is starting.
2. A series of **events** follows, each carrying a small piece of the overall reply — a word or a few characters at a time, such as "Quantum", "computing", "is", and so on.
3. A closing set of events signals that the message is complete.

Your server's job changes from "wait, then send" to "relay as it arrives." In a web app that typically means holding the client connection open and pushing each chunk through (server-sent events or a websocket); in a notebook, simply printing each chunk as it lands demonstrates the same flow.

## The stream event types

Six event types make up the stream, in the order you will meet them:

- **MessageStart** — a new message is beginning; carries initial message metadata.
- **ContentBlockStart** — a new content block (text, tool use, or another type) is starting.
- **ContentBlockDelta** — an incremental chunk of the block's content. For text blocks, these deltas are the generated text itself — the events you display.
- **ContentBlockStop** — the current content block is finished.
- **MessageDelta** — top-level message updates as it completes, including the final stop reason and usage figures.
- **MessageStop** — the stream is over; no more information about this message will arrive.

A typical text reply is therefore: MessageStart, ContentBlockStart, a run of ContentBlockDelta events (one per chunk), ContentBlockStop, MessageDelta, MessageStop. If you only care about showing text, ContentBlockDelta is the one event that matters; the rest exist so applications can track structure — which block is open, when tools are invoked, and how the message ended.

## Basic implementation: raw events

Pass `stream=True` to the usual create call, and the return value becomes an iterable of events instead of a finished message:

```python
messages = []
add_user_message(messages, "Write a one-sentence description of a fake database")

stream = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=messages,
    stream=True,
)

for event in stream:
    print(event)
```

Printing every event is the fastest way to learn the protocol: you will see the start events, then delta events whose payloads are text fragments, then the closing events. Raw events give complete control — necessary when you must react to tool-use blocks or track usage mid-stream — at the cost of writing the filtering logic yourself.

## Simplified implementation: the text stream

Most chat UIs need only the text, and the SDK provides a higher-level interface for exactly that. `client.messages.stream()` is used as a context manager, and its `text_stream` iterator yields just the text chunks, already filtered:

```python
with client.messages.stream(
    model=model,
    max_tokens=1000,
    messages=messages,
) as stream:
    for text in stream.text_stream:
        print(text, end="")
```

Each iteration delivers the next fragment as soon as it exists; printing with `end=""` reproduces the typewriter effect. In a server, the loop body is where you forward the chunk to your client instead of printing it. The context-manager form also ensures the underlying connection is cleaned up properly when the stream ends or your code exits early.

## Getting the complete message afterward

Streaming for display does not remove the need for the finished message: you still have to append the assistant turn to your history (as the multi-turn lesson established), store it, and inspect its stop reason and usage. The stream object assembles all of that for you:

```python
with client.messages.stream(
    model=model,
    max_tokens=1000,
    messages=messages,
) as stream:
    for text in stream.text_stream:
        send_to_client(text)          # real-time display

    final_message = stream.get_final_message()   # complete message object
```

`get_final_message()` returns the same kind of message object a non-streaming call produces, with full content blocks, stop reason, and usage. That gives you both worlds: incremental text for the user, and a complete record for your application logic — no manual concatenation of chunks, and no risk of your stored copy diverging from what the API actually sent.

## Practical notes

- **Stream when a human is waiting.** Interactive chat, writing assistants, and anything with a visible reply benefit. Batch jobs, pipelines, and evaluations gain nothing and are simpler without it.
- **Handle interruption.** A user who closes the tab mid-stream leaves your server holding a partial reply. Decide deliberately whether partial text is saved to history or discarded, and make sure the connection cleanup runs either way.
- **Errors can arrive mid-stream.** A failure after some chunks have displayed cannot be retracted; surface it in the UI as an interruption rather than silently truncating.
- **Chunks are not words.** Delta boundaries are arbitrary — a chunk may be part of a word or several words. Render by appending, never by assuming linguistic units.

## Key takeaways

- Streaming sends the reply piece by piece as it is generated, eliminating the 10–30 second spinner without changing total generation time.
- The stream is one request yielding typed events; ContentBlockDelta events carry the text.
- `stream=True` exposes raw events for full control; `client.messages.stream()` with `text_stream` is the simple path for display.
- `stream.get_final_message()` recovers the complete message for history, storage, stop reason, and usage.

---

Previous: [Temperature](../06-temperature/README.md) · [Back to module index](../../README.md) · Next: [Structured data](../08-structured-data/README.md)
