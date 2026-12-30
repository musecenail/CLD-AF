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

## The problem: dead air

Generation is token-by-token (Lesson 1), so a substantial reply can take ten to thirty seconds to complete. With a standard request, your server waits for the entire response before sending anything to the client. The user stares at a spinner with no evidence anything is happening, and perceived quality collapses even though the model is working normally.

Streaming fixes the perception, and partly the reality: text appears chunk by chunk as it is generated, so the user can start reading within a second or so while the rest is still being produced. Time-to-first-token, not total time, is what users feel.

## How streaming works

With streaming enabled, the single request returns a sequence of **events** over one open connection. CLD first signals that the message has started, then sends the content in pieces as it is generated, then signals completion. Your server forwards each text piece to the client immediately — typically over Server-Sent Events or a WebSocket — and the interface renders the reply building up in place. It is still one API request; only the delivery of the response is incremental.

## The event types

A text response produces this sequence:

- **`MessageStart`** — a new message is beginning; carries initial metadata.
- **`ContentBlockStart`** — a content block (text, tool use, or another type) is starting.
- **`ContentBlockDelta`** — an incremental chunk of the block's content. For text blocks, this is the generated text you display. Many of these arrive over the life of a block.
- **`ContentBlockStop`** — the current block is complete.
- **`MessageDelta`** — message-level updates near the end, including the stop reason and final usage figures.
- **`MessageStop`** — the message is finished; no more events follow.

For a chat UI, `ContentBlockDelta` text is the payload that matters. The other events are structure and bookkeeping — important when responses contain tool calls or multiple blocks, ignorable when you only render text.

## Raw event streaming

The low-level switch is `stream=True` on the create call, which returns an iterable of events instead of a message object:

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

Printing the raw events once is worth doing: you see the start events, a run of deltas each carrying a few characters or words, and the closing events with stop reason and usage. That mental picture makes the simplified interface below obvious rather than magical, and raw events are what you reach for when you need tool-use blocks or fine-grained control.

## The simplified text stream

Most applications only need the text. The SDK provides a context-manager helper that filters the event stream down to text chunks:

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

`text_stream` yields strings as they arrive; printing with `end=""` reassembles them into continuous prose. In a web backend, the loop body is where you write each chunk to the client connection instead of to stdout.

## Getting the final message

Streaming for display does not remove the need for the complete message object: conversation history (Lesson 4), database storage, stop-reason checks, and usage logging all want the assembled result. The stream helper provides it after iteration:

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

This gives you both behaviors from one request: incremental display for the user, and the same complete message object a non-streaming call would have returned.

## Practical considerations

- **Chunk size is not guaranteed.** A delta may contain part of a word, several words, or a whole sentence, depending on generation speed and buffering. Never write client logic that assumes one word — or one token — per event. Append chunks to a buffer and render the buffer.
- **Handle mid-stream failure.** A connection can drop after partial text has been shown. Decide in advance what your UI does with a truncated reply: mark it incomplete, offer retry, and do not silently store a partial assistant turn as if it were complete.
- **Timeouts change shape.** Streaming requests are long-lived; proxy and load-balancer idle timeouts that never mattered for short calls can sever a slow stream. Configure the path (server, proxy, client) for streaming explicitly, including disabling response buffering that would hold chunks back and defeat the purpose.
- **Not everything should stream.** Batch jobs, extraction pipelines, and other machine-consumed calls gain nothing from incremental delivery and are simpler as ordinary requests. Stream where a human is waiting and reading.
- **History discipline still applies.** Append the final assistant message to the transcript only once the stream completes successfully, using the assembled final message rather than concatenating chunks yourself.

## Key takeaways

- Streaming delivers the response incrementally over one request, collapsing perceived latency to time-to-first-token.
- Events: message start, block start, content deltas (the text), block stop, message delta, message stop.
- `stream=True` gives raw events; `client.messages.stream(...)` with `text_stream` gives just the text.
- `stream.get_final_message()` returns the complete message for history, storage, and metadata.
- Chunks have no guaranteed size; buffer and render, handle partial failure, and configure proxies for long-lived responses.

---

**Previous:** [Lesson 6: Temperature](../06-temperature/README.md) · **Next:** [Lesson 8: Controlling model output](../08-controlling-model-output/README.md) · [Back to Module 12 index](../../README.md)
