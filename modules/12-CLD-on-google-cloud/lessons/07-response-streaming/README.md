# Lesson 7: Response Streaming

> **Source:** [Response streaming — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/response-streaming)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain the user-experience problem streaming solves and why total generation time is not the whole story.
- Describe the stream event types and which ones carry displayable text.
- Stream raw events with `stream=True` on `messages.create`.
- Use the SDK's `messages.stream` helper and `text_stream` for the common case.
- Recover the assembled final message after streaming for history and storage.
- Forward chunks to a client in production without assuming chunk boundaries.

Build a chat app on CLD and you will hit this quickly: a good reply can take ten to thirty seconds to generate. Streaming is how you stop that wait from feeling broken — your users watch text arrive as CLD produces it instead of staring at a spinner.

## The Problem with Standard Responses

In the setup you have used so far, your server sends the user's message to CLD and waits. Nothing goes back to the client until the complete reply exists.

From the user's seat, that silence is the whole experience. There is no sign anything is happening, and perceived quality drops even though the model is working exactly as it should.

Notice that the real issue is not total generation time. It is time-to-first-token: how long before the user sees anything at all. Streaming attacks that number directly, because reading can start within a second or so while the rest of the reply is still being written.

## How Streaming Works

Turn streaming on and the shape of the exchange changes. CLD first signals that your request landed and generation is starting, then sends a series of events, each carrying a small piece of the response, and finally signals that it is done.

Your server forwards each text piece to the client the moment it arrives — usually over Server-Sent Events or a WebSocket — and the interface renders the reply building up in place.

It is still a single API request over one open connection. Only the delivery becomes incremental.

## Understanding Stream Events

A text response arrives as this sequence of events:

- **MessageStart** — a new message is beginning, with its initial metadata.
- **ContentBlockStart** — a content block (text, tool use, or another type) is starting.
- **ContentBlockDelta** — an incremental chunk of that block's content. For text blocks, this is the generated text.
- **ContentBlockStop** — the current block is complete.
- **MessageDelta** — message-level updates near the end, including the stop reason and final usage figures.
- **MessageStop** — the message is finished; nothing more follows.

For a chat interface, the `ContentBlockDelta` text is the payload you care about. The rest is structure and bookkeeping — essential once responses contain tool calls or several blocks, easy to ignore when you only render text.

## Basic Streaming Implementation

The low-level switch is `stream=True` on the create call. Instead of a message object, you get back an iterable of events:

```python
history = []
add_user_turn(history, "Write a one-sentence description of a fake database.")

events = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=history,
    stream=True,
)

for event in events:
    print(event)
```

Print the raw events at least once. You will see the start events, a run of deltas each carrying a few characters or words, and the closing events with stop reason and usage.

That picture makes the simplified interface below obvious rather than magical. Raw events are also what you reach for when you need tool-use blocks or finer control than plain text.

## Simplified Text Streaming

Most of the time you only want the text. The SDK gives you a context-manager helper that filters the event stream down to text chunks:

```python
with client.messages.stream(
    model=model,
    max_tokens=1000,
    messages=history,
) as stream:
    for chunk in stream.text_stream:
        print(chunk, end="", flush=True)
print()
```

`text_stream` yields strings as they arrive, and printing them with `end=""` stitches them back into continuous prose. In a web backend, that loop body is where you write each chunk to the client connection instead of to stdout.

## Getting the Final Message

Streaming for display does not remove your need for the complete message object. Conversation history, database storage, stop-reason checks, and usage logging all want the assembled result.

Ask the stream helper for it once iteration finishes:

```python
with client.messages.stream(
    model=model,
    max_tokens=1000,
    messages=history,
) as stream:
    for chunk in stream.text_stream:
        send_to_client(chunk)  # your transport: SSE, WebSocket, etc.

    final = stream.get_final_message()

add_assistant_turn(history, final.content[0].text)
print(final.stop_reason, final.usage)
```

One request now gives you both behaviors: incremental display for the user, and the same complete message a non-streaming call would have returned.

## Practical Considerations

Chunk size comes with no guarantees. A delta might hold part of a word, several words, or a whole sentence, depending on generation speed and buffering. Never write client logic that assumes one word — or one token — per event. Append chunks to a buffer and render the buffer.

Plan for mid-stream failure, too. A connection can drop after partial text is already on screen, so decide in advance what your interface does with a truncated reply: mark it incomplete, offer a retry, and never quietly store a partial assistant turn as if it were complete.

Timeouts also change shape. Streaming requests are long-lived, so proxy and load-balancer idle timeouts that never mattered for short calls can sever a slow stream. Configure the whole path — server, proxy, client — for streaming explicitly, including turning off response buffering that would hold chunks back and defeat the purpose.

Finally, stream only where it helps. Batch jobs, extraction pipelines, and other machine-consumed calls gain nothing from incremental delivery and stay simpler as ordinary requests. And keep your history discipline: append the assistant turn once, after the stream completes successfully, using the assembled final message rather than concatenating chunks yourself.

## Key takeaways

- Streaming delivers the response incrementally over one request, collapsing perceived latency to time-to-first-token.
- Events: message start, block start, content deltas (the text), block stop, message delta, message stop.
- `stream=True` gives raw events; `client.messages.stream(...)` with `text_stream` gives just the text.
- `stream.get_final_message()` returns the complete message for history, storage, and metadata.
- Chunks have no guaranteed size; buffer and render, handle partial failure, and configure proxies for long-lived responses.

---

**Previous:** [Lesson 6: Temperature](../06-temperature/README.md) · **Next:** [Lesson 8: Controlling model output](../08-controlling-model-output/README.md) · [Back to Module 12 index](../../README.md)
