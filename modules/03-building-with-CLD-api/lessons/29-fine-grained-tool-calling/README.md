# Fine-grained Tool Calling

> **Source:** [Fine-grained tool calling on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/fine-grained-tool-calling) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Describe how tool arguments arrive when streaming is combined with tool use.
- Handle input-JSON streaming events, distinguishing the raw partial chunk from the parsed snapshot.
- Explain why streamed tool arguments can arrive in bursts separated by pauses, even though streaming is on.
- Understand the API-side buffering and validation of complete top-level key-value pairs.
- Enable fine-grained tool calling on a tool definition and state what it changes.
- Handle malformed JSON that fine-grained streaming can deliver, without running a tool on bad arguments.
- Judge when the extra responsiveness is worth the extra error-handling responsibility.

If you are following along in the notebook, download `notebooks.zip` from the Downloads section at the end of the lesson and unzip it. Put `003_tool_streaming.ipynb` in the same folder as your `.env` file.

The notebook needs an older version of the Anthropic Python SDK. Run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the notebook's kernel.

To try fine-grained tool calling yourself, replace the `run_conversation` call in the notebook's last cell with the one shown in this lesson.

When you combine tool use with streaming, you get updates in real time as CLD generates the tool arguments. That makes your interface feel much more responsive.

There are some important details behind the scenes, though. In this lesson, you will see how the chunks actually reach you, and what changes when you ask for them sooner.

## Basic Tool Streaming

With streaming enabled, CLD sends you a sequence of events as it works on your request. You already know some of these, such as the `ContentBlockDelta` events that carry ordinary text.

Tool use adds one more event type for you to handle: `InputJsonEvent`. A tool request is not prose, after all. Its arguments form a JSON object, generated token by token like everything else, so you receive that object progressively, in pieces, before the complete request exists.

Each `InputJsonEvent` gives you two views of the same progress:

- **partial_json** — the newest raw chunk of JSON text, exactly as generated. It is a fragment, and it may begin or end in the middle of a string, a number, or a structure.
- **snapshot** — everything received so far, already parsed into a Python dictionary representing the arguments up to this point.

Here is how you handle these events in your streaming pipeline:

```python
for chunk in stream:
    if chunk.type == "input_json":
        # Process the partial JSON chunk
        print(chunk.partial_json)

        # Or use the complete snapshot so far
        current_args = chunk.snapshot
```

## How JSON Validation Works

Here is where things get interesting. If you watch these events arrive for a tool with sizeable arguments, the flow is not smooth.

You get pauses where nothing arrives, then a flurry of chunks delivered almost at once. It is tempting to blame the network, but the cause is deliberate: the Anthropic API buffers chunks and validates them before sending them to you.

The API waits until it holds a complete top-level key-value pair from the arguments object. Only then does it check that pair against your schema and release the buffered chunks.

Say your tool saves an article, and its arguments look like this:

```json
{
  "abstract": "This paper presents a novel...",
  "meta": {
    "word_count": 847,
    "review": "This paper introduces QuanNet..."
  }
}
```

Here is what the API does with that object:

1. It waits until the entire `abstract` value is complete.
2. It validates that key-value pair against your schema.
3. It sends you all the buffered chunks for `abstract` at once.
4. It repeats the whole process for the `meta` object.

So nothing reaches you while the abstract is being generated, however long that takes. The `abstract` pair is not complete until its closing quote arrives, and only then do you get the burst.

The same applies to `meta`. The nested object must be generated in full — word count and review included — before any of it is sent, because validation happens at the top level and `meta` is a single top-level pair.

That means a small field buried inside a large nested object arrives late, held back by its siblings. This buffering is exactly why you see delays followed by bursts of text, even with streaming turned on.

## Fine-Grained Tool Calling

If you need faster, more granular streaming, you can enable fine-grained tool calling. You might want it to show users immediate updates, or to start processing partial results as quickly as possible.

Fine-grained tool calling does one main thing: it disables JSON validation on the API side. That means:

- You get chunks as soon as CLD generates them.
- There are no buffering delays between top-level keys.
- The behaviour looks like the steady streaming you would expect from text.
- **Critical:** JSON validation is disabled, so your code must handle invalid JSON.

You enable it by setting `eager_input_streaming` to `True` on the tool:

```python
run_conversation(
    messages,
    tools=[{**save_article_schema, "eager_input_streaming": True}],
)
```

With fine-grained tool calling on, the pauses and bursts disappear. Fields become visible as soon as they are generated, even when they are nested.

In the article example, you might receive the `word_count` value much earlier in the stream, without waiting for the entire `meta` object to be completed. The review text that follows it may not even have been written yet.

But take the trade seriously. Nothing checks the chunks against your schema before you receive them, and nothing repairs them. Whatever CLD generates is what arrives — including, occasionally, JSON that is not valid at all.

## Handling Invalid JSON

Invalid output is not hypothetical. When CLD generates a numeric field, it might produce something like `"word_count": undefined` instead of a proper number.

To a language model, `undefined` is a plausible-looking placeholder. As JSON, it is illegal.

Without fine-grained tool calling, the API's validation would catch this error before delivery. It might wrap the problematic value in a string, which could then fail to match your expected schema in a different way.

With fine-grained tool calling, the raw text reaches your client. If you use `client.messages.stream`, the SDK parses the chunks as they arrive, and it raises a `ValueError` on JSON like the `undefined` example.

So wrap your whole streaming loop in a `try` block:

```python
try:
    for chunk in stream:
        if chunk.type == "input_json":
            current_args = chunk.snapshot
            # Display or stage current_args, but do not execute yet
except ValueError as error:
    # The arguments are incomplete or malformed,
    # so don't run the tool with them
    print(error)
```

Two principles sit inside that sketch. First, treat streamed snapshots as material for display and staging, not for execution.

Only run a tool once its complete request has arrived and your own code has checked it. A snapshot mid-stream is incomplete by definition, and with validation off, it may also be wrong.

Second, give malformed input a planned fate. Discard the attempt, tell the user or log the failure, and retry the request or report the problem back through the conversation so CLD can try again.

What you must not do is guess at the intended value, especially for tools with side effects. Running a save, send, or delete operation with invented arguments is far worse than failing visibly.

## When to Use Fine-Grained Tool Calling

Consider enabling fine-grained tool calling when:

- You need to show users real-time progress as tool arguments are generated.
- You want to start processing partial tool results as quickly as possible.
- The buffering delays are hurting your user experience.
- You are comfortable implementing robust JSON error handling.

For most applications, the default behaviour with validation is perfectly adequate. Your arguments are often small, the burstiness is barely noticeable, and the safety net costs you nothing.

But when you do need that extra responsiveness, fine-grained tool calling gives you control. You get chunks as fast as CLD can generate them, and you take on the validation responsibility in exchange.

## Downloads

The lesson's `notebooks.zip` includes `003_tool_streaming.ipynb`, the notebook for this lesson, and a completed version.

## Key takeaways

- Streaming a tool call delivers arguments progressively through input-JSON events, each carrying a raw `partial_json` chunk and a parsed `snapshot` of the arguments so far.
- By default, the API buffers chunks until a complete top-level key-value pair exists, validates it against your schema, then releases the buffered chunks together — hence pauses followed by bursts.
- Nested fields wait for their entire top-level parent, so small values inside large objects can arrive late under default streaming.
- Setting `"eager_input_streaming": True` on a tool definition enables fine-grained tool calling: chunks arrive as generated, with API-side JSON validation disabled.
- With validation off, malformed JSON such as an `undefined` numeric value can reach your code; the SDK raises `ValueError`, so wrap your streaming loop and discard bad input rather than executing with it.
- Use snapshots for display and staging only, and execute tools on complete, self-validated arguments.
- Prefer the default unless immediacy matters; the flag is per tool, so you can enable eager streaming selectively.

---

[← Previous: Using multiple tools](../28-using-multiple-tools/README.md) · [Back to module index](../../README.md) · [Next: The text edit tool](../30-the-text-edit-tool/README.md)
