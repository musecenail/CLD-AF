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

When you need structured data out of CLD, you have two routes. You can lean on prompt craft — prefills and stop sequences — which is quick to set up. Or you can use tools, which costs you more setup and buys you far more reliable output.

## Tools for Structured Data

Earlier you got structured output by prefilling the assistant turn with the start of a JSON object, setting a stop sequence, and parsing what came back. That works, but it rests on CLD continuing your format faithfully. Usually it does; occasionally it does not, and every miss lands in your code as a parsing error.

The tool-based route flips the relationship. Instead of asking CLD to *write* structured data in prose, you define a tool whose input schema *is* the structure you want, then require CLD to call it. CLD fills in the arguments, and the API hands them back as a typed dictionary in the tool-use block. There is nothing to parse and no format to drift from, because the tool-calling machinery enforces the shape.

Here is your process:

- Write a schema describing the data you want.
- Force CLD to use a tool with the `tool_choice` parameter.
- Pull the structured data out of the tool-use response.
- Stop. You send no tool result and no follow-up request — once you have the data, you are done.

That last step sets this pattern apart from the reminder project. There, a tool call was CLD asking your code to act. Here, the call *is* the deliverable. Same machinery, opposite intent: the tool is a mold for the answer, never meant to execute.

Picture extracting a financial balance and key insights from a statement. Your schema would declare the balance as an integer and the insights as an array of strings, and CLD would return exactly those types.

## Controlling Tool Use

Forcing the call is the critical move, and `tool_choice` is your control. You get three modes:

- **`{"type": "auto"}`** — CLD decides whether to use a tool at all. This is the default, and it suits assistants. It is wrong for extraction, where a prose reply counts as failure.
- **`{"type": "any"}`** — CLD must call some tool, but picks which. Reach for this when several extraction shapes are possible and CLD should choose the fitting one.
- **`{"type": "tool", "name": "TOOL_NAME"}`** — CLD must call the tool you name. This is your extraction setting: one schema, guaranteed invocation.

Think of `tool_choice` as a dial between CLD's discretion and your determinism. Your reminder assistant wants `auto`, because most messages need no tool. Your extraction endpoint wants the named-tool mode, because every response has to arrive in shape.

## Implementation Example

Say you want a title, an author, and key insights pulled from an article. Start with the schema:

```python
article_summary_schema = {
    "name": "article_summary",
    "description": "Pull the summary fields out of an article.",
    "input_schema": {
        "type": "object",
        "properties": {
            "title": {"type": "string", "description": "Headline of the piece"},
            "author": {"type": "string", "description": "Who wrote it"},
            "key_insights": {
                "type": "array",
                "items": {"type": "string"},
                "description": "Main points, one per item",
            },
        },
        "required": ["title", "author", "key_insights"],
    },
}
```

Your field descriptions still matter. They tell CLD what belongs in each slot, just as argument descriptions did for real tools. Marking a field `required` tells CLD the extraction is incomplete without it.

Design the schema the way you want to consume the data. Type numbers as `integer` or `number`, not strings you must convert later. Make lists arrays with typed items, and give closed categories an `enum` of allowed values. Describe any ambiguous field — "balance" could mean opening, closing, or available, and your description is where you settle it. And be honest about required versus optional: if a field may legitimately be missing from the source, leave it optional, so CLD omits it instead of inventing a value to satisfy you. Keep one schema per extraction task; a schema stretched across every document type extracts none of them well.

Next, teach your `chat` helper to forward `tool_choice`. Add the parameter, and pass it through when it is set:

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

Select the block by type rather than by index, as you did in Lesson 25. A forced call usually puts the block first, but your code should not depend on layout. What you get back is a plain dictionary you can store, check, or pass downstream — no JSON parsing, no fence-stripping, no repair heuristics.

Validate it anyway. Tool-based extraction is far more reliable than prompt-based formatting, but reliable is not infallible. Check required fields, ranges, and enums in your code, and treat failures as retryable.

## When to Use Each Approach

Choose prompt-based output — prefills and stop sequences — when you need something quick: a prototype, a one-off script, a format too loose to schema. Choose tools when the data feeds code that must not break: extraction pipelines, classification, form filling, integrations, anything at volume.

Both techniques earn a place in your toolkit. Your decision turns on one question: how much does a malformed response cost you? If the answer is "a crashed job," force the tool and pay the setup cost gladly.

## Key takeaways

- A tool schema can serve as a mold for structured data: CLD fills the arguments, you read `input`.
- `tool_choice` modes: `auto` (model decides), `any` (must call some tool), `tool` with a name (must call that tool — the extraction setting).
- No execution and no follow-up: the tool call itself is the deliverable.
- Type fields as consumed, describe ambiguous ones, keep required honest, and validate the result in code.
- Prompt-based formatting for speed; tool-based extraction for reliability.

---

**Previous:** [Lesson 30: The Batch Tool](../30-the-batch-tool/README.md) · **Next:** [Lesson 32: The Text Edit Tool](../32-the-text-edit-tool/README.md) · [Back to Module 12 index](../../README.md)
