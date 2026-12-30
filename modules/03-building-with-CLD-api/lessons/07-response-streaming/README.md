# Response streaming

> **Source:** [Response streaming on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/response-streaming) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- The user-experience problem with waiting for complete responses, and how streaming fixes it
- How streaming works: an initial response followed by a series of events carrying pieces of the reply
- The six stream event types and which ones carry the text
- Two implementations: raw events with `stream=True`, and the SDK's simplified `messages.stream()` text interface
- Recovering the complete assembled message after streaming, for storage and history

When you build a chat app on CLD, you hit a user-experience problem right away: a reply can take 10–30 seconds to generate, and your user spends that time looking at a loading spinner. Streaming is your fix. You show text chunk by chunk as CLD produces it, and your app feels responsive even though the total wait is unchanged.

## The Problem with Standard Responses

Picture the usual setup. Your user asks "What is quantum computing?", your server passes the message to CLD, and then everyone waits. You send nothing back to the client until the complete response is ready.

From your user's seat, that is up to half a minute of animated dots with no sign that anything is happening. People read silence as breakage: they refresh, they resubmit, or they leave.

Streaming removes that dead air. The first visible words arrive in a fraction of the total time, so your user can start reading while CLD is still writing. That word-by-word appearance is what people now expect from a chat interface.

## How Streaming Works

Turn streaming on and the exchange is still a single request to CLD — but the response reaches you as a sequence of events spread over time.

First, an initial response comes back almost immediately. It tells you CLD received your request and has started generating.

After that, you receive a series of events, each holding a small piece of the overall reply. For the quantum computing question, those pieces might arrive as "Quantum", then "computing", then "is", and so on. A closing set of events tells you the message is complete.

Your server's job changes from "wait, then send" to "relay as it arrives." You forward each chunk to your client the moment you get it, so the answer builds up on screen. In a web app you would typically hold the client connection open and push chunks through with server-sent events or a websocket; in a notebook, printing each chunk as it lands shows you the same flow.

## Understanding Stream Events

Six event types make up the stream, and you will meet them in this order:

- **MessageStart** — a new message is beginning, with its initial metadata.
- **ContentBlockStart** — a new content block is starting; it might hold text, a tool call, or another kind of content.
- **ContentBlockDelta** — an incremental chunk of that block. For a text block, these deltas are the generated text itself.
- **ContentBlockStop** — the current content block is finished.
- **MessageDelta** — top-level updates as the message completes, including the final stop reason and usage figures.
- **MessageStop** — the stream is over, and no more information about this message is coming.

So a typical text reply runs MessageStart, ContentBlockStart, a run of ContentBlockDelta events — one per chunk — then ContentBlockStop, MessageDelta, and MessageStop.

If you only care about showing text, ContentBlockDelta is the event that matters to you. The rest let your application track structure: which block is open, when a tool is invoked, and how the message ended.

## Basic Streaming Implementation

To see the raw protocol, add `stream=True` to your usual create call. Instead of a finished message, you get back an iterable of events:

```python
messages = []
add_user_message(messages, "Write a one-sentence description of a fake database")

events = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=messages,
    stream=True,
)

for event in events:
    print(event)
```

Run this and print everything. You will see the start events first — a raw message-start event, then a content-block-start event — followed by delta events carrying text fragments, and finally the closing events.

Printing every event is the fastest way for you to learn the protocol. Raw events also give you complete control, which you need when you must react to tool-use blocks or track usage mid-stream. The cost is that you write the filtering logic yourself.

## Simplified Text Streaming

Most of the time, you do not want to parse events by hand — you just want the text. The SDK gives you a higher-level interface for exactly that. You open `client.messages.stream()` as a context manager and iterate over its `text_stream`, which yields only the text chunks, already filtered:

```python
with client.messages.stream(
    model=model,
    max_tokens=1000,
    messages=messages,
) as stream:
    for chunk in stream.text_stream:
        print(chunk, end="")
```

Each iteration hands you the next fragment as soon as it exists. Printing with `end=""` gives you the typewriter effect; in a server, that loop body is where you forward the chunk to your client instead. The context-manager form also cleans up the underlying connection for you when the stream ends or your code exits early.

One thing to remember as you render: chunks are not words. A delta boundary is arbitrary, so a chunk might be part of a word or several words at once. Always append; never assume linguistic units.

## Getting the Complete Message

Streaming chunks to your user does not remove your need for the finished message. You still have to append the assistant turn to your history, store it, and check its stop reason and usage.

You do not have to assemble that yourself. After the text loop, ask the stream object for the complete message:

```python
with client.messages.stream(
    model=model,
    max_tokens=1000,
    messages=messages,
) as stream:
    for chunk in stream.text_stream:
        send_to_client(chunk)  # show it as it arrives

    final_message = stream.get_final_message()
```

`get_final_message()` returns the same kind of message object a non-streaming call produces, with full content blocks, stop reason, and usage. You get both worlds: real-time text for your user, and a complete record for your application logic — no manual concatenation, and no risk that your stored copy drifts from what the API actually sent.

A few practical notes before you ship this. Stream when a human is waiting — interactive chat and writing assistants benefit, while batch jobs, pipelines, and evaluations gain nothing and stay simpler without it. Decide what happens if your user closes the tab mid-stream: do you save the partial reply to history, or discard it? And plan for errors that arrive after some chunks have already displayed, since you cannot retract text your user has seen; surface the failure as an interruption rather than truncating silently.

## Key takeaways

- Streaming sends the reply piece by piece as CLD generates it, eliminating the 10–30 second spinner without changing total generation time.
- The stream is one request yielding typed events; ContentBlockDelta events carry the text you display.
- `stream=True` exposes raw events for full control; `client.messages.stream()` with `text_stream` is the simple path when you only need text.
- `stream.get_final_message()` recovers the complete message for history, storage, stop reason, and usage.

---

Previous: [Temperature](../06-temperature/README.md) · [Back to module index](../../README.md) · Next: [Structured data](../08-structured-data/README.md)
