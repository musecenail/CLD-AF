# Lesson 7: Streaming

**Source:** [Streaming — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/streaming)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain why streaming matters for chat user experience.
- Call `converse_stream` and iterate its event stream.
- Identify the event types and extract text from `contentBlockDelta` events.
- Describe how streamed chunks reach a real frontend.

Streaming lets your users see CLD's answer as it's generated, instead of waiting for the whole response. In this lesson, you'll call the streaming API, inspect its events, and pull the text out of them.

## How Streaming Works

With plain `converse`, your user watches a spinner until the full response is ready. For a long answer, that can easily take 10–30 seconds.

The total generation time is the same either way. What changes is how it feels. Text that appears within a second and keeps growing feels responsive. A long blank wait feels broken.

Streaming closes that gap. You get the response in pieces, as CLD produces them, and you pass each piece on to your user right away.

Here's how the flow changes. `converse_stream` takes the same parameters as `converse`: model ID, messages, system prompt, and inference config. But instead of returning a finished envelope, it returns immediately with a `stream` object. That stream is a generator, and it yields events as generation proceeds. Your server reads those events and forwards the text chunks onward, to a terminal, a WebSocket, or a Server-Sent Events channel. Your user watches the answer take shape.

## Basic Implementation

Here's a first version to try. You make the streaming call, then loop over the events and print each one:

```python
messages = []
add_user_message(messages, "Write a one-sentence description of a fake database.")

response = bedrock.converse_stream(modelId=MODEL_ID, messages=messages)

for event in response["stream"]:
    print(event)
```

Printing the raw events is a good first experiment. You'll see small dictionaries arrive in sequence instead of one large blob.

## Understanding Stream Events

Events arrive in a predictable order:

1. **`messageStart`** — the assistant message has begun. This event carries the role.
2. **`contentBlockStart`** — a new content block is starting. This matters once blocks can be text, tool use, and so on.
3. **`contentBlockDelta`** (repeated) — an incremental piece of the block. For text, each one carries a `delta` with a `text` chunk, often a word fragment like "The" or "XenonLin".
4. **`contentBlockStop`** — the block is complete.
5. **`messageStop`** — generation has ended. This event carries the stop reason.
6. **`metadata`** — final accounting, such as token usage and latency.

For basic text streaming, you only need to handle `contentBlockDelta`. The rest is framing and bookkeeping.

That said, don't ignore `messageStop` and `metadata` in production code. The stop reason tells you whether CLD finished naturally or hit a limit. The usage data feeds your cost tracking.

## Extracting the Text

Here's how you get usable text out of the stream. You filter for delta events, pull out each chunk, display it without adding newlines, and keep a running copy of the full text:

```python
response = bedrock.converse_stream(modelId=MODEL_ID, messages=messages)

full_text = ""
for event in response["stream"]:
    if "contentBlockDelta" in event:
        chunk = event["contentBlockDelta"]["delta"]["text"]
        print(chunk, end="", flush=True)
        full_text += chunk

print("\n--- complete ---\n" + full_text)
```

Two details matter here. First, `end=""` stops `print` from adding a newline, so your chunks join into natural prose. And `flush=True` pushes each chunk out immediately instead of letting Python buffer it, which would defeat the whole purpose.

Second, **you can consume a stream only once**. It's a live generator, not a recording you can replay. If you printed the raw events in an experiment and now want the text, make a fresh request.

Accumulating `full_text` isn't optional bookkeeping, either. When the stream ends, you need the complete assistant message for your conversation history (Lesson 4). Bedrock won't remember it for you.

## Practical Applications

In a real product, the loop body changes, but the shape stays the same:

- **Forward each chunk to the frontend** over WebSockets or Server-Sent Events. Your UI appends it to the growing message.
- **Render incrementally.** Watch out for markdown that's temporarily unclosed mid-stream. An open code fence will resolve by the end.
- **Persist the assembled message** once streaming completes. Only then should you treat the turn as finished.
- **Handle mid-stream errors.** A failure halfway through leaves a partial answer on screen. Decide in advance whether you'll keep, mark, or discard partial output, and surface the error honestly instead of freezing the UI.

Streaming also works with everything you've learned so far. System prompts, temperature, and multi-turn history all pass through unchanged. It's purely a delivery mechanism.

Streaming also changes what failure looks like. With a single blocking call, an error means no answer. With streaming, an error can mean half an answer is already on screen. Decide whether partial text gets kept, marked as interrupted, or replaced by a retry. And make sure your history storage only records completed turns. Otherwise, your next request replays a truncated assistant message as if it were whole.

Streaming helps perceived performance outside chat, too. A long report, a code generation panel, or a summarization view all feel faster when content appears progressively. Batch pipelines are the opposite case. No human is watching, so you gain nothing, and the simpler plain-call envelope is easier to handle.

A few mistakes to avoid:

- **Iterating the same stream twice.** The second pass yields nothing. Make a new request if you need another look.
- **Buffering chunks**, by skipping the flush or collecting everything before you send it to the client. That recreates the spinner problem with extra steps.
- **Forgetting to accumulate and store the full text.** That breaks the next turn's history.
- **Ignoring the stop reason and metadata.** You lose truncation signals and usage accounting.
- **Assuming chunks are words or sentences.** They're arbitrary token fragments. Concatenate them, and never insert spaces between them.

## Key takeaways

- `converse_stream` returns a generator of events immediately, and text arrives in `contentBlockDelta` chunks.
- Event order: `messageStart`, then block start, deltas, and stop, then `messageStop`, then `metadata`.
- Display chunks with `end=""` and flushing, and accumulate the full text for history and storage.
- Streams are single-use. Forward chunks over WebSockets or SSE in real apps, and plan for partial-output errors.

---

[Module index](../../README.md) · Previous: [Lesson 6: Temperature](../06-temperature/README.md) · Next: [Lesson 8: Controlling model output](../08-controlling-model-output/README.md)
