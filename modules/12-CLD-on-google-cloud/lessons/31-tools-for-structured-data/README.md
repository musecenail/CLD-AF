# Lesson 31: Tools for Structured Data

> **Source:** [Tools for structured data — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/tools-for-structured-data)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Contrast prompt-based structured output with the tool-based approach.
- Define a schema whose fields are the data you want extracted.
- Force a specific tool call with `tool_choice`, and explain its three modes.
- Extract structured data from the tool-use block's `input` — with no follow-up request.

## Two roads to structured data

Earlier in the course, structured output meant prompt craft: prefill the assistant turn with the start of a JSON object, set a stop sequence, and parse what comes back. That works, and it is quick to set up. But it rests on the model continuing your format faithfully — usually true, occasionally not, and every failure is a parsing error in your code.

The tool-based approach inverts the relationship. Instead of asking CLD to *write* structured data in prose, you define a tool whose input schema *is* the structure you want, and require CLD to call it. CLD fills in the arguments; the API returns them as a typed dictionary in the tool-use block. There is nothing to parse and no format to drift from, because the structure is enforced by the tool-calling machinery itself.

The trade is setup complexity: a schema to write, a `tool_choice` to configure, a block to unpack. For data your code will consume programmatically — extraction pipelines, classification, form filling — that trade is usually worth it. Reliability is the product.

## The technique, step by step

1. **Write a schema describing the data.** The tool's input properties are your fields, typed as they should arrive: an integer balance, an array of insight strings, and so on.
2. **Force the tool call** with `tool_choice`, so CLD cannot reply with prose instead.
3. **Extract the data** from the tool-use block's `input` field.
4. **Stop.** No tool result, no follow-up request, no loop. The "tool" was never meant to execute; it was a mold for the answer. Once you have the input dictionary, you are done.

That last step is what makes this a distinct pattern from the reminder project. There, tool calls were requests for your code to act. Here, the tool call *is* the deliverable. Same machinery, opposite intent.

## Controlling tool use with tool_choice

Forcing the call is the critical move, and `tool_choice` is the control. It has three modes:

- **`{"type": "auto"}`** — the default. CLD decides whether to use a tool at all. Right for assistants; wrong for extraction, where a prose reply is a failure.
- **`{"type": "any"}`** — CLD must call some tool, but chooses which. Useful when several extraction shapes are possible and the model should pick the fitting one.
- **`{"type": "tool", "name": "TOOL_NAME"}`** — CLD must call the named tool. This is the extraction setting: one schema, guaranteed invocation.

Think of `tool_choice` as the dial between CLD's discretion and your determinism. The reminder assistant wants `auto`, because most messages need no tool. An extraction endpoint wants the named-tool mode, because every response must arrive in shape.

## Implementation

Suppose you want a title, author, and key insights extracted from an article. The schema names the fields:

```python
article_summary_schema = {
    "name": "article_summary",
    "description": "Extracts structured data from an article.",
    "input_schema": {
        "type": "object",
        "properties": {
            "title": {"type": "string", "description": "The article's title"},
            "author": {"type": "string", "description": "The article's author"},
            "key_insights": {
                "type": "array",
                "items": {"type": "string"},
                "description": "The article's main points, one per item",
            },
        },
        "required": ["title", "author", "key_insights"],
    },
}
```

Field descriptions still matter — they tell CLD what belongs in each slot, exactly as argument descriptions did for real tools. Marking fields `required` states that the extraction is incomplete without them.

Your `chat` helper needs to forward `tool_choice`. Add a parameter and pass it through when set:

```python
def chat(messages, system=None, temperature=1.0, stop_sequences=None,
         tools=None, tool_choice=None):
    params = {
        "model": MODEL,
        "max_tokens": 1000,
        "messages": messages,
        "temperature": temperature,
    }
    if tools:
        params["tools"] = tools
    if tool_choice:
        params["tool_choice"] = tool_choice
    if system:
        params["system"] = system
    return client.messages.create(**params)
```

Then make the call with the tool forced:

```python
messages = [
    {"role": "user", "content": f"Extract the summary data from this article:\n\n{article_text}"}
]

response = chat(
    messages,
    tools=[article_summary_schema],
    tool_choice={"type": "tool", "name": "article_summary"},
)

tool_block = next(b for b in response.content if b.type == "tool_use")
structured_data = tool_block.input
# {"title": ..., "author": ..., "key_insights": [...]}
```

Select the block by type rather than index, as established in Lesson 25 — forced tool use usually puts the block first, but robust code does not rely on layout. `structured_data` is now a plain dictionary your application can store, validate further, or pass downstream. No JSON parsing, no fence-stripping, no repair heuristics.

## Designing extraction schemas

The schema design habits from tool writing carry over, with extraction-specific twists:

- **Type fields as you want them consumed.** Numbers as `integer` or `number`, not strings you must convert; lists as arrays with typed items; categories as strings with an `enum` of allowed values when the set is closed.
- **Describe ambiguous fields.** "Balance" could be opening, closing, or available; the description is where you disambiguate, and CLD will follow it.
- **Decide required vs. optional honestly.** If a field may legitimately be absent from the source, leave it optional so CLD omits it rather than inventing a value to satisfy `required`.
- **Keep one schema per extraction task.** A schema that tries to cover every document type extracts none of them well.

Validate the result anyway. Tool-based extraction is far more reliable than prompt-based formatting, but "more reliable" is not "infallible": check required fields, ranges, and enums in code, and treat failures as retryable.

## Choosing between the approaches

Prompt-based structured output — prefills and stop sequences — wins on setup speed and suits prototypes, one-off scripts, and formats too loose to schema. Tool-based extraction wins wherever the data feeds code that must not break: pipelines, integrations, anything at volume. Both techniques belong in your toolkit; the decision is about how much a malformed response costs you. When the answer is "a crashed job," force the tool.

## Key takeaways

- A tool schema can serve as a mold for structured data: CLD fills the arguments, you read `input`.
- `tool_choice` modes: `auto` (model decides), `any` (must call some tool), `tool` with a name (must call that tool — the extraction setting).
- No execution and no follow-up: the tool call itself is the deliverable.
- Type fields as consumed, describe ambiguous ones, keep required honest, and validate the result in code.
- Prompt-based formatting for speed; tool-based extraction for reliability.

---

**Previous:** [Lesson 30: The Batch Tool](../30-the-batch-tool/README.md) · **Next:** [Lesson 32: The Text Edit Tool](../32-the-text-edit-tool/README.md) · [Back to Module 12 index](../../README.md)
