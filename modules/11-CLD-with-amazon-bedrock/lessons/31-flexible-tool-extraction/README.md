# Lesson 31: Flexible tool extraction

**Source:** [Flexible tool extraction — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/flexible-tool-extraction)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Build one generic `to_json` tool that accepts any object structure.
- Specify the desired structure in the prompt instead of a schema.
- Change the extraction shape by editing one prompt line.
- Choose between flexible and dedicated schemas based on stakes and stability.

## The schema-authoring tax

The previous lesson's extraction is reliable, but every new data shape demands a new detailed JSON schema: properties, types, descriptions, required lists, nesting. While you are prototyping — when the shape changes daily as you learn what you actually need — that tax dominates. You spend more time maintaining schemas than evaluating whether the extraction is any good.

Flexible extraction removes the tax with a neat inversion: instead of describing the structure in the schema, describe it in the prompt, and give CLD one generic tool that accepts whatever object it produces. You keep the tool-calling machinery (forced call, arguments as data) and drop the per-shape schema work.

## The generic to_json tool

The trick is an input schema that accepts any object: type `object` with `additionalProperties` allowed, and no fixed properties:

```python
to_json_schema = {
    "toolSpec": {
        "name": "to_json",
        "description": (
            "Records structured data extracted from the input. Call this tool "
            "with exactly the structure specified in the prompt."
        ),
        "inputSchema": {"json": {
            "type": "object",
            "additionalProperties": True,
        }},
    }
}
```

One schema, written once, reused for every extraction task in your application. Because there are no declared properties, nothing constrains the argument shape — which is precisely the point, and precisely the risk discussed below.

## Specifying structure in the prompt

The structure specification moves into the prompt, written as a small typed sketch with comments:

```python
messages = []
add_user_message(messages, f"""
Analyze the article below and extract key data. Then call the to_json tool.

<article_text>
{article_text}
</article_text>

When you call to_json, pass in the following structure:

{{
    "title": str,        # title of the article
    "author": str,       # author of the article
    "topics": list[str], # list of topics mentioned in the article
}}
""")

result = chat(messages, tools=[to_json_schema], tool_choice="to_json")
tool_part = next(p for p in result["parts"] if "toolUse" in p)
extracted = tool_part["toolUse"]["input"]
```

Several details to notice. The article is still XML-tagged, keeping data and instruction separate. The structure sketch uses Python-ish type annotations (`str`, `list[str]`) with a comment per field — CLD reads this fluently, and the comments carry the same semantic guidance that property descriptions carried in the dedicated schema. The doubled braces are f-string escaping, the one syntactic annoyance of embedding a literal structure in a formatted prompt; building the prompt with concatenation or a template avoids it if it bites.

Forcing still matters: `tool_choice="to_json"` guarantees the call happens and the data arrives as arguments rather than prose. Flexible refers to the shape, not to whether CLD may decline.

## Changing shape is a one-line edit

The payoff shows when requirements move. Want a topic count added? Add one line to the sketch:

```text
"num_topics": int,  # number of topics mentioned
```

No schema edit, no redeploy of tool definitions, no keeping two artifacts in sync. During exploration — trying fields, dropping them, renaming them — this iteration speed is the difference between testing five shapes in an afternoon and testing one. It also lowers the barrier for teammates who can write a prompt sketch but balk at JSON Schema.

## What you give up

Honesty about the trade: results are somewhat less reliable than a dedicated schema. The schema no longer enforces types, required fields, or enums, so CLD can omit a field, return a string where you wanted an int, or invent an extra key. Your code must therefore validate the extracted dictionary defensively — check presence and types before use, and decide what a malformed extraction means for your pipeline (retry, default, or fail loudly).

The course's rule of thumb: flexible extraction delivers roughly 90% of the quality for 10% of the setup. Treat that as a directional claim to verify on your task with an evaluation, not a guarantee — but the shape of the trade is real.

## Choosing between the approaches

Use **flexible extraction** when:

- Prototyping or experimenting; the shape is still moving.
- The extraction is simple and flat.
- Requirements change frequently and schema maintenance is the bottleneck.
- A human reviews outputs, so occasional shape drift is caught cheaply.

Use a **dedicated schema** when:

- The extraction feeds critical production systems unattended.
- The structure is complex or deeply nested.
- You need maximum accuracy and enforced vocabularies (enums, ranges).
- The shape has stabilized — at which point the schema tax is paid once and amortized.

A natural lifecycle combines both: prototype flexibly, evaluate, and once the shape settles and the stakes rise, promote it to a dedicated schema. The prompt sketch you iterated on translates directly into schema properties, so little work is wasted.

## Key takeaways

- One generic `to_json` tool with `additionalProperties` accepts any structure.
- Specify the shape in the prompt as a typed, commented sketch; force the call.
- Shape changes become one-line prompt edits — ideal while prototyping.
- You trade schema enforcement for speed; validate extracted data defensively.
- Promote stable, high-stakes extractions to dedicated schemas.

---

[← Previous: Structured data with tools](../30-structured-data-with-tools/README.md) · [Module index](../../README.md) · [Next: The text editor tool →](../32-the-text-editor-tool/README.md)
