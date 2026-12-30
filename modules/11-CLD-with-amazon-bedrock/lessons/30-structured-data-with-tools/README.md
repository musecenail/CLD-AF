# Lesson 30: Structured data with tools

**Source:** [Structured data with tools — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/structured-data-with-tools)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Compare prompt-based structured output with tool-based extraction.
- Build an extraction tool whose input schema is the data structure you want.
- Force the tool with `toolChoice` and read the data from its arguments.
- Decide when the extra setup is worth the reliability.

Earlier in this course, you got structured output from CLD with message pre-fills and stop sequences: prefill the assistant's reply with an opening brace, add a stop sequence, and parse what comes back. That approach works well and is easy to set up. In this lesson you learn the stronger method — tools. It takes more work to implement, but it gives you far more reliable output when you extract structured data such as JSON.

## Why Learn Both Approaches?

You might wonder why you did not start with tools, if they are more reliable. The answer is simple: tools require significantly more setup and complexity. You write a detailed schema and you handle tool responses, where the prompt approach needs neither. Keeping both techniques gives you flexibility. Sometimes you want the quick prompt-based approach for a throwaway script; other times, when downstream code parses the result unattended, you need the reliability tools provide, because the structure is enforced by the tool-calling machinery itself.

## How Tool-Based Structured Output Works

The core concept is straightforward, and it inverts normal tool use. Normally CLD calls a tool to *get* something, and your function runs. Here, instead of asking CLD to format its response as JSON, you create a tool whose input parameters match the exact structure of the data you want to extract. CLD then "calls" that tool to *give* you the data, with the extracted values as arguments — and no function needs to run at all. The tool is a form; CLD fills it in; you read the form.

Picture, for example, a financial-analysis tool whose schema requires an integer `balance` and an array of `key_insights`. Your server sends CLD a prompt asking it to analyze a financial statement and call that tool, plus the tool's schema. CLD replies with a tool-use message carrying the extracted data, and you simply take it and end the conversation.

Your process, step by step:

1. Write a JSON schema describing the structure of data you want.
2. Create a tool with that schema as its input specification.
3. Send your data and the tool schema to CLD.
4. Force CLD to use the tool with the `toolChoice` parameter.
5. Extract the structured data from the tool call arguments.

Step 5 surprises people: you deliberately stop the cycle halfway. There is no tool result to send back and no follow-up turn, because the arguments were the payload. Your code takes them and moves on.

## Controlling Tool Usage

When you extract with tools, you want to guarantee CLD uses your extraction tool. The `toolChoice` parameter, nested inside `toolConfig` in Bedrock Converse format, gives you three options:

```python
{"toolChoice": {"auto": {}}}                      # CLD decides (default)
{"toolChoice": {"any": {}}}                       # must call some tool
{"toolChoice": {"tool": {"name": "article_details"}}}  # must call this one
```

- `auto` — the model decides whether it needs a tool. This risks CLD answering you in prose.
- `any` — the model must use a tool, but it chooses which one. This risks it picking a different tool when you offer several.
- `tool` with a name — the model must use the specified tool.

For structured output, you will almost always want the third option. Forcing the named tool removes the decision entirely, which is exactly what you want when the tool call is the product.

## Practical Example

Say you want to extract the title, author, and key topics from an article. First, create your tool schema. Note that your tool description and property descriptions still matter, because they tell CLD what each field means:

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

Next, give your `chat` function a `tool_choice="auto"` argument, and add this block inside it, just before the `client.converse` call, so it builds the nested `toolChoice` object for you:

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

Now call CLD with your data, forcing the tool by passing its name as `tool_choice`. Tag the article text so your data and your instruction stay separate:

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

CLD responds with a tool-use message containing your extracted data in the exact format you specified. The arguments arrive as a Python dictionary already shaped like your schema — no JSON parsing, no brace hunting, no stripping markdown fences.
Give your extraction schema the same care you give any tool schema, plus a few extraction-specific habits. Describe fields semantically: "The author's name" beats a bare string type, and for ambiguous fields you should say what to do when the information is absent — but remember that `required` forces a value, so for genuinely optional data, leave the field out of `required` or allow an explicit empty value and document it. Use enums for fixed vocabularies, so CLD cannot invent creative synonyms your downstream code cannot handle. Nest deliberately: objects inside objects and arrays of objects are fine, and often clearer than flattened fields. And validate anyway. Schema-shaped is not the same as true; CLD can fill your form with plausible wrong values, so range checks, cross-field consistency, and spot-checking against the source remain your job.

## Key Benefits

- More reliable than prompt-based extraction.
- Guaranteed structure matching your schema, with types, required fields, and nesting enforced by the same contract that makes tool use reliable.
- No need for message pre-fills or stop sequences, and none of their fragility.
- Built-in validation through the tool schema, with arguments delivered as data rather than text.

Your tradeoff is complexity: detailed schemas to maintain, tool plumbing in your chat helper, and slower iteration, since every field change is a schema change. The next lesson's flexible variant trades some reliability for faster iteration. But when you need consistent, reliable structured output, tools are the way to go.

## Key takeaways

- Extraction inverts tool use: the call arguments are the payload; no function runs.
- Force the named tool with `toolChoice` so CLD cannot answer in prose.
- Read data from the `toolUse` part's `input` — already parsed and schema-shaped.
- Field descriptions and enums carry the semantics; validate values anyway.
- Choose tools over prompt tricks when unattended code consumes the output.

---

[← Previous: Batch tool use](../29-batch-tool-use/README.md) · [Module index](../../README.md) · [Next: Flexible tool extraction →](../31-flexible-tool-extraction/README.md)
