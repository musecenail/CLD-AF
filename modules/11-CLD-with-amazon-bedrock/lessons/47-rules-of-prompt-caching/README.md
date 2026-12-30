# Lesson 47: Rules of prompt caching

**Source:** [Rules of prompt caching — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/rules-of-prompt-caching)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Add cache points to messages, system prompts, and tool definitions.
- Explain the prefix rule: everything before a cache point is cached, nothing after.
- Explain why cached content must match byte-for-byte to be reused.
- State the minimum cacheable length and what happens below it.

## Caching is opt-in, via cache points

Prompt caching does not happen automatically. You declare what to cache by inserting a **cache point** — a content part of the form `{"cachePoint": {"type": "default"}}` — into your request. The cache point is a boundary marker: CLD caches the preprocessing work for **everything before it**, and nothing after it. On a later request, if the content before the cache point is identical, CLD reads the stored work instead of reprocessing; only the content after the point is processed fresh.

The two-phase rhythm from the previous lesson applies: the first request with a given prefix writes the cache, follow-ups within the 5-minute lifetime read it. Your job as the developer is placing cache points so that the expensive, stable material falls before them and the per-request material falls after.

```python
user_message = {
    "role": "user",
    "content": [
        {"text": "Summarize this long text: <... thousands of tokens ...>"},
        {"cachePoint": {"type": "default"}},
    ],
}
```

## The prefix rule and exact matching

Caching is prefix-based and exact. The cached work corresponds to a specific sequence of content from the start of the request up to the cache point. A follow-up request reuses it only if its content up to that point is **completely identical**. Change anything in the prefix — add the word "Please" to the beginning, swap a date, reorder tool definitions, let a timestamp or a user ID slip into the system prompt — and the match fails. CLD then processes everything from scratch (and writes a new cache entry for the new prefix).

This exactness dictates prompt architecture. Structure every request as **stable content first, variable content last**:

1. System prompt (stable across requests)
2. Tool definitions (stable)
3. Reference material: documents, examples, conversation history (stable within a session)
4. The current question or input (variable) — after the cache point

Anything that changes per request — timestamps, request IDs, the user's name, today's date — must live after the cache point, or it poisons the prefix for every subsequent request. A single volatile token near the top silently defeats the entire caching strategy, and the failure is invisible except in your bill and latency. When caching "doesn't seem to work," a mutated prefix is the first suspect; diff the exact bytes of consecutive requests before blaming the feature.

## Caching across messages

A cache point is not confined to one message. It can sit at the end of a later message, in which case everything before it — earlier user messages, assistant responses, the whole conversation thread up to that point — is cached as one prefix. That is the conversational pattern: each turn, place the cache point after the latest exchange, so the next turn reuses the entire history's processing and only processes the newest message. As the conversation grows, the cached prefix grows with it, and the savings compound.

## Minimum length

Caching has a floor: the content before the cache point must reach a model-dependent minimum, or it is simply processed without caching (the request still succeeds — no error, just no cache). For CLD Haiku 4.5, the model this course uses, the minimum is **4,096 tokens**, counted across everything before the cache point — system prompt, tools, and messages combined. A greeting like "Hi there!" is nowhere near cacheable; a long system prompt plus tool definitions plus a document clears the bar easily. Check the minimum for your target model before designing around caching, because a prefix just under the threshold yields zero benefit while looking correctly configured.

## Where cache points go

Cache points can appear in three places, and the first two are usually the most valuable because their content changes least:

**System prompts.** A long, stable system prompt is the canonical cache candidate:

```python
system = [
    {"text": "You are a senior software engineer... <long instructions>"},
    {"cachePoint": {"type": "default"}},
]
```

**Tool definitions.** Append a cache point after the tool list so the schemas — often thousands of tokens in a tool-rich agent — are processed once:

```python
tool_config = {
    "tools": [
        {"toolSpec": add_duration_schema},
        {"toolSpec": get_current_datetime_schema},
        {"cachePoint": {"type": "default"}},
    ]
}
```

**Messages.** Documents, few-shot examples, and conversation history, as shown above.

In a full request you can combine these: cache point after the system prompt, another after the tools, another after the document or history. Each marks a reusable prefix boundary, so a request that changes only the final question reuses everything, while one that changes the document still reuses the system-and-tools prefix. (There is a limit on how many cache points a request may contain; a few well-placed ones cover the realistic cases.)

## Putting it together on Bedrock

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

Call this repeatedly with different questions about the same document within five minutes and only the first call pays full preprocessing for the system prompt and document. The response's usage data reports cache read and write tokens, which is how you verify hits in practice — monitor those fields rather than assuming.

## Key takeaways

- Caching is opt-in: insert `{"cachePoint": {"type": "default"}}` to cache everything before it, nothing after.
- Reuse requires a byte-identical prefix; volatile content (timestamps, IDs) must go after the cache point.
- Design prompts stable-first, variable-last; a mutated prefix is the usual reason caching silently fails.
- Cache points span messages (whole conversation history) and belong in system prompts and tool definitions too.
- Minimum cacheable prefix is model-dependent — 4,096 tokens on Haiku 4.5; below it, requests succeed uncached.
- Verify with cache read/write usage fields, not hope.

---

[← Previous: Lesson 46 — Prompt caching](../46-prompt-caching/README.md) · [Module index](../../README.md) · [Next: Lesson 48 — Introducing MCP →](../48-introducing-mcp/README.md)
