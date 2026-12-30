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

## Streaming meets tool use

Earlier in the course, streaming was introduced for ordinary text: instead of waiting for a complete reply, your code receives a sequence of events as CLD generates, and can display words as they appear. Tool use complicates that picture, because a tool request is not prose. Its arguments form a JSON object, and that object is generated token by token like everything else. When you stream a response in which CLD calls a tool, you therefore receive the arguments progressively, in pieces, before the complete request exists.

The event stream reflects this. Alongside the familiar events marking the start and end of the message and its content blocks, and the text-delta events carrying prose, there is an event type dedicated to tool input: the input-JSON event. Each such event gives you two views of the same progress. The first, `partial_json`, is the newest raw chunk of JSON text exactly as generated — a fragment that may begin or end in the middle of a string, a number, or a structure. The second, `snapshot`, is the accumulation so far, already parsed into a Python dictionary representing the arguments received up to this point.

```python
for event in stream:
    if event.type == "input_json":
        raw_chunk = event.partial_json
        args_so_far = event.snapshot
        # update a progress display, or inspect args_so_far
```

## Why the stream arrives in bursts

If you actually watch input-JSON events arrive for a tool with substantial arguments, the flow is not smooth. There are pauses during which nothing arrives, followed by a flurry of chunks delivered almost at once. It is tempting to blame the network or the model, but the cause is deliberate behaviour on the API side: buffering with validation.

The API does not forward each chunk the moment CLD produces it. Instead, it accumulates chunks until it holds a complete top-level key-value pair from the arguments object — one whole property, key and finished value together. It then checks that pair against the tool's schema. Only after the pair passes does it release the buffered chunks to you, all at once, and begin accumulating the next top-level property.

Consider a tool that saves an article, with arguments shaped like a long abstract string plus a nested metadata object holding a word count and a review:

```json
{
  "abstract": "A lengthy summary of the paper ...",
  "meta": {
    "word_count": 847,
    "review": "An assessment of the paper ..."
  }
}
```

Under the default behaviour, nothing reaches you while the abstract is being generated, however long that takes, because the `abstract` pair is not complete until its closing quote arrives. Then the whole abstract's worth of chunks is released in a burst. The same happens for `meta`: the nested object must be generated in full, word count and review included, before any of it is sent, because validation happens at the top level and `meta` is a single top-level pair. A small field buried inside a large nested object therefore arrives late, held hostage by its siblings.

## Turning validation off: eager input streaming

Fine-grained tool calling is the opt-out from that buffering. It is enabled per tool, by adding a flag to the tool definition you pass with the request:

```python
tools = [{**save_article_schema, "eager_input_streaming": True}]
run_conversation(messages, tools=tools)
```

Spreading the existing schema into a new dictionary and adding the flag keeps the original schema untouched, which matters if the same schema is used elsewhere without the flag. The flag's name states its effect: input is streamed eagerly, as generated, rather than held back for validation.

With the flag set, chunks reach you as soon as CLD produces them. The pauses and bursts disappear, replaced by the steady trickle you would expect from streaming text. Fields become visible as soon as they are generated, even when nested: in the article example, the word count inside `meta` can appear well before the review text that follows it has been written, instead of waiting for the entire metadata object. That enables genuinely responsive interfaces — showing a form filling in field by field, starting downstream work on early fields while later ones are still being generated, or simply convincing a waiting user that progress is being made.

The trade is stated plainly in the lesson and should be taken seriously: JSON validation on the API side is disabled. Nothing checks the chunks against your schema before you receive them, and nothing repairs them. Whatever CLD generates is what arrives, including, occasionally, JSON that is not valid at all.

## Living with invalid JSON

Invalid output is not a hypothetical. A model generating a numeric field might emit a token such as `undefined` where a number belongs — a plausible-looking placeholder to a language model, but not legal JSON. Under default streaming, the API's validation would catch this before delivery and might coerce it into a string, which could then mismatch your schema in a different way. Under fine-grained streaming, the raw text reaches your client, and the SDK, which parses chunks as they arrive, raises a `ValueError` when it encounters the malformed fragment.

The correct response is to wrap the streaming loop so that this failure is handled deliberately rather than crashing the application or, worse, being ignored while partial arguments are treated as final:

```python
try:
    for event in stream:
        if event.type == "input_json":
            args_so_far = event.snapshot
            # display or stage args_so_far, but do not execute yet
except ValueError as exc:
    # The streamed arguments were malformed.
    # Discard them; do not run the tool.
    print(f"Discarding malformed tool input: {exc}")
```

Two principles are embedded in that sketch. First, streamed snapshots are for display and staging, not for execution. A tool should only run once its complete request has arrived and been checked by your own code, because a snapshot mid-stream is by definition incomplete and, with validation off, possibly wrong. Second, malformed input must have a planned fate: discard the attempt, inform the user or log the failure, and if appropriate retry the request or report the problem back through the conversation so CLD can try again. What you must not do is paper over the error by guessing at the intended value, especially for tools with side effects. Running a save, send, or delete operation with invented arguments is far worse than failing visibly.

## Choosing between the two modes

The decision is a straightforward trade between responsiveness and guarantees. Default streaming gives you schema-checked, top-level-complete chunks, at the cost of delays that grow with argument size. For most applications that is entirely adequate: arguments are often small, the burstiness is barely noticeable, and the safety net is free. Fine-grained streaming gives you immediate, granular chunks, at the cost of handling malformed JSON and validating arguments yourself.

Reach for the fine-grained option when the user experience genuinely depends on immediacy: when arguments are large and generation takes noticeable time, when you want to render progress field by field, or when early fields can trigger useful work before the rest arrive. Be more cautious when tools perform irreversible actions, when your error handling is thin, or when nobody is watching the stream anyway — in a background job, chunks arriving a second earlier buy nothing, while invalid JSON still costs you the same handling code.

## Key takeaways

- Streaming a tool call delivers arguments progressively through input-JSON events, each carrying a raw `partial_json` chunk and a parsed `snapshot` of the arguments so far.
- By default the API buffers chunks until a complete top-level key-value pair exists, validates it against the schema, then releases the buffered chunks together — hence pauses followed by bursts.
- Nested fields wait for their entire top-level parent, so small values inside large objects can arrive late under default streaming.
- Setting `"eager_input_streaming": True` on a tool definition enables fine-grained tool calling: chunks arrive as generated, with API-side JSON validation disabled.
- With validation off, malformed JSON such as an `undefined` numeric value can reach your code; the SDK raises `ValueError`, so wrap the streaming loop and discard bad input rather than executing with it.
- Use snapshots for display and staging only; execute tools on complete, self-validated arguments.
- Prefer the default unless immediacy matters; the flag is per tool, so eager streaming can be enabled selectively.

---

[← Previous: Using multiple tools](../28-using-multiple-tools/README.md) · [Back to module index](../../README.md) · [Next: The text edit tool](../30-the-text-edit-tool/README.md)
