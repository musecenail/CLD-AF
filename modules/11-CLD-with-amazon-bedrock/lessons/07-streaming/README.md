# Lesson 7: Streaming

**Source:** [Streaming — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/streaming)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain why streaming matters for chat user experience.
- Call `converse_stream` and iterate its event stream.
- Identify the event types and extract text from `contentBlockDelta` events.
- Describe how streamed chunks reach a real frontend.

## The waiting problem

With plain `converse`, the user stares at a spinner until the entire response is generated — easily 10–30 seconds for a long answer. The total generation time is the same either way, but perceived responsiveness is not: text appearing within a second and growing steadily feels alive, while a long blank wait feels broken. Streaming closes that gap by delivering the response in pieces as the model produces them.

## How streaming changes the flow

`converse_stream` takes the same parameters as `converse` — model ID, messages, system prompt, inference config — but instead of returning a finished envelope, it returns immediately with a `stream` object: a generator that yields events as generation proceeds. Your server consumes events and forwards text chunks onward (to a terminal, a WebSocket, a Server-Sent Events channel), so the user watches the answer materialize.

```python
messages = []
add_user_message(messages, "Write a one-sentence description of a fake database.")

response = bedrock.converse_stream(modelId=MODEL_ID, messages=messages)

for event in response["stream"]:
    print(event)
```

Printing raw events is the right first experiment: you see the response arrive as a sequence of small dictionaries rather than one blob.

## The event sequence

Events arrive in a predictable order:

1. **`messageStart`** — the assistant message has begun; carries the role.
2. **`contentBlockStart`** — a new content block is starting (relevant once blocks can be text, tool use, etc.).
3. **`contentBlockDelta`** (repeated) — incremental pieces of the block; for text, each carries a `delta` with a `text` chunk, often a word fragment like "The" or "XenonLin".
4. **`contentBlockStop`** — the block is complete.
5. **`messageStop`** — generation ended; carries the stop reason.
6. **`metadata`** — final accounting such as token usage and latency.

For basic text streaming, only `contentBlockDelta` needs handling; the rest are framing and bookkeeping. But do not ignore `messageStop` and `metadata` in production code — the stop reason tells you whether the model finished naturally or hit a limit, and usage data feeds cost tracking.

## Extracting and displaying text

Filter for delta events, pull the chunk, display it without added newlines, and accumulate the full text for storage:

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

Two details matter. First, `end=""` suppresses print's automatic newline so chunks join into natural prose; `flush=True` forces each chunk out immediately instead of letting Python buffer it, which would defeat the purpose. Second, **a stream can be consumed only once** — it is a live generator, not a replayable recording. If you printed raw events in an experiment and now want the text, make a fresh request.

Accumulating `full_text` is not optional bookkeeping: when the stream ends you need the complete assistant message to append to your conversation history (Lesson 4), because Bedrock will not remember it for you.

## From terminal to real application

In a product, the loop body changes but the shape does not:

- **Forward each chunk to the frontend** over WebSockets or Server-Sent Events; the UI appends to the growing message.
- **Render incrementally**, being careful with markdown that is temporarily unclosed mid-stream (an open code fence will resolve by the end).
- **Persist the assembled message** once streaming completes, and only then treat the turn as finished.
- **Handle mid-stream errors.** A failure halfway leaves a partial answer on screen; decide in advance whether you keep, mark, or discard partial output, and surface the error honestly rather than freezing the UI.

Streaming also composes with everything learned so far: system prompts, temperature, and multi-turn history all pass through unchanged. It is purely a delivery mechanism.

One more design consideration: streaming changes failure semantics. With a single blocking call, an error means no answer; with streaming, an error can mean half an answer already shown to the user. Decide whether partial text is kept, marked as interrupted, or replaced by a retry, and make sure your history storage only records completed turns — otherwise the next request replays a truncated assistant message as if it were whole.

Streaming is also worth enabling for perceived performance even in non-chat surfaces: a long report, a code generation panel, or a summarization view all feel faster when content appears progressively. Conversely, batch pipelines gain nothing from it and should use plain calls, since no human is watching and the simpler envelope is easier to handle.

## Common mistakes

- **Trying to iterate the same stream twice** — the second pass yields nothing. Re-request if you need another look.
- **Buffering chunks** (no flush, or collecting everything before sending to the client), which recreates the spinner problem with extra steps.
- **Forgetting to accumulate and store** the full text, breaking the next turn's history.
- **Ignoring stop reason and metadata**, losing truncation signals and usage accounting.
- **Assuming chunks are words or sentences.** They are arbitrary token fragments; concatenate, never insert spaces between them.

## Key takeaways

- `converse_stream` returns a generator of events immediately; text arrives in `contentBlockDelta` chunks.
- Event order: `messageStart` → block start/deltas/stop → `messageStop` → `metadata`.
- Display chunks with `end=""` and flushing; accumulate the full text for history and storage.
- Streams are single-use; forward chunks via WebSockets/SSE in real apps and plan for partial-output errors.

---

[Module index](../../README.md) · Previous: [Lesson 6: Temperature](../06-temperature/README.md) · Next: [Lesson 8: Controlling model output](../08-controlling-model-output/README.md)
