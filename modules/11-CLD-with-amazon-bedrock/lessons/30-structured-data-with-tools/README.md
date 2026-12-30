# Lesson 30: Structured data with tools

**Source:** [Structured data with tools — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/structured-data-with-tools)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Compare prompt-based structured output with tool-based extraction.
- Build an extraction tool whose input schema is the data structure you want.
- Force the tool with `toolChoice` and read the data from its arguments.
- Decide when the extra setup is worth the reliability.

## Two ways to get JSON out of CLD

Earlier in the course, structured output meant prompt craft: prefill the assistant's reply with an opening brace, add a stop sequence, and parse what comes back. That works and is quick to set up. This lesson presents the stronger method: define a tool whose input parameters *are* the structure you want extracted, force CLD to call it, and read your data out of the call arguments.

Why keep both? Trade-offs. The prompt approach needs no schema and no tool plumbing — ideal for a quick script. The tool approach needs a detailed schema and response handling, but in exchange the structure is enforced by the tool-calling machinery itself: CLD must produce arguments matching your schema, with types, required fields, and nesting validated by the same contract that makes tool use reliable. When downstream code parses the result unattended, that reliability is usually worth the setup.

## The core inversion

Normal tool use: CLD calls a tool to *get* something, and your function runs. Extraction inverts it: CLD calls the tool to *give* you something, and no function needs to run at all. The tool is a form; CLD fills it in; you read the form.

The process:

1. Write a JSON schema describing the data structure you want.
2. Create a tool with that schema as its input specification.
3. Send your source data plus the tool schema.
4. Force CLD to use the tool via `toolChoice`.
5. Extract the structured data from the tool call's `input` and end the conversation — no tool result, no follow-up turn.

Step 5 surprises people: the cycle deliberately stops halfway. There is no result to send back because the arguments were the payload. Your code takes them and moves on.

## Forcing the call with toolChoice

Lesson 24 introduced the three modes; extraction lives on the third. In Bedrock Converse format, the setting nests inside `toolConfig`:

```python
{"toolChoice": {"auto": {}}}                      # CLD decides (default)
{"toolChoice": {"any": {}}}                       # must call some tool
{"toolChoice": {"tool": {"name": "article_details"}}}  # must call this one
```

For extraction, force the named tool. `auto` risks CLD answering in prose; `any` risks it choosing a different tool if several are offered. Forcing removes the decision entirely, which is what you want when the tool call is the product.

## Worked example: article metadata

Goal: extract title, author, and key topics from an article. First the schema — note that the tool description and property descriptions still matter, because they tell CLD what each field means:

```python
article_details_schema = {
    "toolSpec": {
        "name": "article_details",
        "description": "Extracts key information from an article. Call this with "
                       "the article's title, author, and main topics.",
        "inputSchema": {"json": {
            "type": "object",
            "properties": {
                "title": {
                    "type": "string",
                    "description": "The title of the article",
                },
                "author": {
                    "type": "string",
                    "description": "The author's name",
                },
                "topics": {
                    "type": "array",
                    "items": {"type": "string"},
                    "description": "List of key topics mentioned",
                },
            },
            "required": ["title", "author", "topics"],
        }},
    }
}
```

Next, teach `chat` to accept a `tool_choice` argument and translate it into the nested Bedrock shape:

```python
def chat(messages, system=None, temperature=1.0, stop_sequences=None,
         tools=None, tool_choice="auto"):
    params = {
        "modelId": MODEL_ID,
        "messages": messages,
        "inferenceConfig": {"temperature": temperature, "maxTokens": 2048},
    }
    if system:
        params["system"] = [{"text": system}]
    if stop_sequences:
        params["inferenceConfig"]["stopSequences"] = stop_sequences
    if tools:
        params["toolConfig"] = {"tools": tools}
        if tool_choice == "any":
            params["toolConfig"]["toolChoice"] = {"any": {}}
        elif tool_choice != "auto":
            params["toolConfig"]["toolChoice"] = {"tool": {"name": tool_choice}}

    response = client.converse(**params)
    parts = response["output"]["message"]["content"]
    return {
        "parts": parts,
        "stop_reason": response["stopReason"],
        "text": "\n".join(p["text"] for p in parts if "text" in p),
    }
```

Then make the call. Tag the article text (Lesson 19) so data and instruction stay separate, and force the tool by name:

```python
messages = []
add_user_message(messages, f"""
Analyze the article below and extract key data. Then call the article_details tool.

<article_text>
{article_text}
</article_text>
""")

result = chat(messages, tools=[article_details_schema],
              tool_choice="article_details")

tool_part = next(p for p in result["parts"] if "toolUse" in p)
extracted = tool_part["toolUse"]["input"]
# extracted == {"title": ..., "author": ..., "topics": [...]}
```

The arguments arrive as a Python dictionary already shaped like your schema — no JSON parsing, no brace hunting, no stripping markdown fences. That is the reliability dividend in concrete form.

## Schema design for extraction

Extraction schemas deserve the same care as tool schemas, plus a few extraction-specific habits:

- **Describe fields semantically.** "The author's name" beats a bare string type; for ambiguous fields, say what to do when the information is absent — but note `required` forces a value, so for genuinely optional data, leave the field out of `required` or allow an explicit empty value and document it.
- **Use enums for vocabularies.** If topics must come from a fixed taxonomy, an `enum` prevents creative synonyms your downstream code cannot handle.
- **Nest deliberately.** Objects inside objects and arrays of objects are fine and often clearer than flattened fields — a financial statement extraction might require an integer `balance` and an array of `key_insights` strings, for example.
- **Validate anyway.** Schema-shaped is not the same as true. CLD can fill a form with plausible wrong values. Range checks, cross-field consistency, and spot-checking against the source remain your job.

## Benefits and costs, honestly

Benefits: structure guaranteed to match the schema, no prefill/stop-sequence fragility, built-in type validation, arguments delivered as data rather than text. Costs: schema authoring and maintenance, tool plumbing in your chat helper, and a less flexible iteration cycle — every field change is a schema change. The next lesson shows a flexible variant that trades some reliability for much faster iteration, which is often the right trade while a data model is still settling.

## Key takeaways

- Extraction inverts tool use: the call arguments are the payload; no function runs.
- Force the named tool with `toolChoice` so CLD cannot answer in prose.
- Read data from the `toolUse` part's `input` — already parsed and schema-shaped.
- Field descriptions and enums carry the semantics; validate values anyway.
- Choose tools over prompt tricks when unattended code consumes the output.

---

[← Previous: Batch tool use](../29-batch-tool-use/README.md) · [Module index](../../README.md) · [Next: Flexible tool extraction →](../31-flexible-tool-extraction/README.md)
