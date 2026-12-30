# Lesson 31: Flexible tool extraction

**Source:** [Flexible tool extraction — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/flexible-tool-extraction)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Build one generic `to_json` tool that accepts any object structure.
- Specify the desired structure in the prompt instead of a schema.
- Change the extraction shape by editing one prompt line.
- Choose between flexible and dedicated schemas based on stakes and stability.

Writing detailed JSON schemas for structured data extraction can be a real pain point. Every new data shape demands a new schema — properties, types, descriptions, required lists, nesting — and while you are prototyping, when the shape changes daily as you learn what you actually need, that tax dominates. You spend more time maintaining schemas than evaluating whether your extraction is any good.

There is a clever workaround: specify your desired data structure directly in your prompt instead of creating complex schemas.

## The Flexible Schema Approach

Instead of writing a detailed schema for every extraction task, you create one generic tool called `to_json` that accepts any object structure. The key is setting its input schema to allow additional properties, with no fixed properties of its own:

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

Because you declare no properties, nothing constrains the shape CLD passes — precisely the point, and precisely the risk below.

This removes a major pain point: constantly writing and managing large JSON schemas. Your results will not be quite as good as with a dedicated schema, but you still get high-quality JSON output with much less setup work. You keep the tool-calling machinery — the forced call, the arguments as data — and drop the per-shape schema work.

## How It Works

Your process is straightforward:

- Create a single flexible schema that accepts any object structure.
- In your prompt, specify exactly what data structure you want.
- Tell CLD to call the `to_json` tool with your specified structure.
- Use `tool_choice` to force CLD to use your tool.

## Setting Up the Prompt

When you write your prompt, be very explicit about the structure you want. Here is how you structure the request, extracting the same article details as the previous lesson:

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
```

Notice the details. You still tag the article with XML, keeping your data and your instruction separate. You write the structure as a small typed sketch, using Python-ish annotations (`str`, `list[str]`) with a comment per field; CLD reads this fluently, and your comments carry the same semantic guidance that property descriptions carried in the dedicated schema. The doubled braces are f-string escaping — the one syntactic annoyance of embedding a literal structure in a formatted prompt. If it bites, build your prompt with concatenation or a template instead.

## Making the API Call

Your API call uses the flexible schema and forces tool usage, then reads the data from the arguments exactly as before:

```python
result = chat(messages, tools=[to_json_schema], tool_choice="to_json")
tool_part = next(p for p in result["parts"] if "toolUse" in p)
extracted = tool_part["toolUse"]["input"]
```

Forcing still matters: `tool_choice="to_json"` guarantees the call happens and your data arrives as arguments rather than prose. Flexible describes the shape, not whether CLD may decline.

## Easy Structure Changes

The real advantage becomes clear when you need to modify your data structure. Instead of rewriting an entire schema, you simply update your prompt. Want to add a field for the number of topics? Add one line to your sketch:

```text
"num_topics": int,  # number of topics mentioned
```

That is it — no schema changes, no redeploy, nothing to keep in sync. During exploration, when you are trying fields, dropping them, and renaming them, this iteration speed is the difference between testing five shapes in an afternoon and testing one. It also lowers the barrier for teammates who can write a prompt sketch but balk at JSON Schema.

Be honest with yourself about what you give up. Your results are somewhat less reliable than with a dedicated schema, because nothing now enforces types, required fields, or enums: CLD can omit a field, return a string where you wanted an int, or invent an extra key. So validate your extracted dictionary defensively — check presence and types before you use it, and decide what a malformed extraction means for your pipeline: retry, default, or fail loudly.

## When to Use Each Approach

The flexible schema approach works great for:

- Rapid prototyping and experimentation, while your shape is still moving.
- Simple, flat data extraction tasks.
- Situations where you frequently change your data requirements and schema maintenance is the bottleneck.
- Extractions a human reviews, so occasional shape drift is caught cheaply.

Stick with dedicated schemas for:

- Critical production data extraction that feeds systems unattended.
- Complex, deeply nested data structures.
- When you need the highest possible accuracy and enforced vocabularies, such as enums and ranges.
- Shapes that have stabilized, where you pay the schema tax once and amortize it.

Combine both over time: prototype flexibly, then promote a settled, high-stakes shape to a dedicated schema; your sketch translates directly into its properties.

The flexible approach gives you about 90% of the quality with 10% of the setup work, making it perfect for most cases where you need structured data extraction without the schema management overhead. Treat that ratio as a directional claim to verify on your own task with an evaluation, not a guarantee — but the shape of the trade is real.

## Key takeaways

- One generic `to_json` tool with `additionalProperties` accepts any structure.
- Specify the shape in the prompt as a typed, commented sketch; force the call.
- Shape changes become one-line prompt edits — ideal while prototyping.
- You trade schema enforcement for speed; validate extracted data defensively.
- Promote stable, high-stakes extractions to dedicated schemas.

---

[← Previous: Structured data with tools](../30-structured-data-with-tools/README.md) · [Module index](../../README.md) · [Next: The text editor tool →](../32-the-text-editor-tool/README.md)
