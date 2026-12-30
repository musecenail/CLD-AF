# Lesson 47: Rules of prompt caching

**Source:** [Rules of prompt caching — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/rules-of-prompt-caching)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Add cache points to messages, system prompts, and tool definitions.
- Explain the prefix rule: everything before a cache point is cached, nothing after.
- Explain why cached content must match byte-for-byte to be reused.
- State the minimum cacheable length and what happens below it.

You know the bargain from the previous lesson: CLD stores its message-processing work so follow-ups repeating the same content run cheaper and faster. Your initial request writes the cache, follow-ups read it, and it lives only 5 minutes — a tool for repeated requests in a short window. Now for the rules deciding what gets cached.

## Cache Points

Caching does not switch itself on. You opt in by inserting a **cache point** — a content part shaped like `{"cachePoint": {"type": "default"}}` — wherever you want the boundary to fall. That marker tells CLD: cache the processing work for everything before this point.

Here is how you add one to a user message:

```python
user_message = {
    "role": "user",
    "content": [
        {"text": "Summarize this long text: <... thousands of tokens ...>"},
        {"cachePoint": {"type": "default"}},
    ],
}
```

Hold on to the key rule: everything **before** the cache point gets cached, anything **after** it does not. Place that boundary so expensive, stable material falls before it and per-request material after.

## How Cache Points Work

On your initial request, CLD processes everything and stores the work up to the cache point. If you ask it to summarize a long text and put a focus instruction after the point, the summarization material is cached; the focus instruction is not.

On your follow-up, if the content before the point is identical, CLD reads the stored work instead of reprocessing it, processing only what follows the point fresh. That is where your savings come from.

Notice the condition: *identical*. Caching is prefix-based and exact — the stored work belongs to one specific sequence up to the cache point, reused only on a complete match. Even adding "Please" to the start breaks it, forcing CLD to process everything from scratch and write a new entry. Swapping a date, reordering tools, or letting a timestamp or user ID into your system prompt does the same.

That exactness should dictate how you structure every request: **stable content first, variable content last**.

1. System prompt — stable across requests.
2. Tool definitions — stable.
3. Reference material: documents, examples, conversation history — stable within a session.
4. The current question or input — variable, so it goes after the cache point.

Anything changing per request — timestamps, request IDs, the user's name, today's date — must live after the cache point, or it poisons the prefix. One volatile token near the top silently defeats the strategy, invisible except in your bill and latency. When caching "doesn't seem to work," suspect a mutated prefix first and diff consecutive requests byte for byte.

## Caching Across Messages

A cache point is not confined to a single message. You can place one at the end of a later message, and everything before it — earlier user messages, assistant responses, the whole conversation thread up to that point — gets cached as one prefix.

Picture a summary request, CLD's reply, then another user message ending in a cache point: work for that entire thread is stored for reuse. So each turn, put the point after the latest exchange; your next turn reuses the full history and processes only the newest message. As the conversation grows, the cached prefix and savings grow with it.

## Minimum Content Length

There is a floor below which caching simply does not engage, and it depends on the model. For CLD Haiku 4.5, the model this course uses, the content before your cache point must reach at least **4,096 tokens** — counted as the sum of everything you are caching before that point, across system prompt, tools, and messages combined.

"Hi there!" is nowhere near cacheable; a long system prompt plus tools plus a document clears the bar easily. Fall short and nothing breaks — content is processed uncached, the request succeeds, and no error warns you. Check your model's minimum first: a prefix just under it yields zero benefit while looking correctly configured.

## Cache Point Locations

You are not restricted to user messages. Cache points can also go in your tool definitions and system prompts, and those are actually your most common caching opportunities, because that content changes least between requests.

For tool definitions, append the cache point after the tool list, so schemas that may run to thousands of tokens in a tool-rich agent get processed once:

```python
tool_config = {
    "tools": [
        {"toolSpec": add_duration_schema},
        {"toolSpec": get_current_datetime_schema},
        {"cachePoint": {"type": "default"}},
    ]
}
```

For system prompts, do the same after your instructions:

```python
system = [
    {"text": "You are a senior software engineer... <long instructions>"},
    {"cachePoint": {"type": "default"}},
]
```

These earn their keep because system prompts and tool lists rarely change. Messages are the third location, for documents, few-shot examples, and history.

In a full request you can combine all three. Here is the shape on Bedrock, with a cache point after the system prompt and another after the document, leaving only your question uncached:

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

def ask(system_text, document_text, question):
    return bedrock.converse(
        modelId="anthropic.CLD-haiku-4-5-20251001-v1:0",
        system=[
            {"text": system_text},
            {"cachePoint": {"type": "default"}},
        ],
        messages=[{
            "role": "user",
            "content": [
                {"text": f"<document>\n{document_text}\n</document>"},
                {"cachePoint": {"type": "default"}},
                {"text": question},          # variable part: after the point
            ],
        }],
        inferenceConfig={"maxTokens": 1024},
    )
```

Each point marks a reusable boundary: change only the final question and you reuse everything; change the document and you still reuse the system-and-tools prefix. A few well-placed points cover realistic cases, though requests have a limit. Call `ask` with different questions within five minutes and only the first call pays full preprocessing; verify hits via the cache read/write counts in the response usage data.

## Key takeaways

- Caching is opt-in: insert `{"cachePoint": {"type": "default"}}` to cache everything before it, nothing after.
- Reuse requires a byte-identical prefix; volatile content (timestamps, IDs) must go after the cache point.
- Design prompts stable-first, variable-last; a mutated prefix is the usual reason caching silently fails.
- Cache points span messages (whole conversation history) and belong in system prompts and tool definitions too.
- Minimum cacheable prefix is model-dependent — 4,096 tokens on Haiku 4.5; below it, requests succeed uncached.
- Verify with cache read/write usage fields, not hope.

---

[← Previous: Lesson 46 — Prompt caching](../46-prompt-caching/README.md) · [Module index](../../README.md) · [Next: Lesson 48 — Introducing MCP →](../48-introducing-mcp/README.md)
