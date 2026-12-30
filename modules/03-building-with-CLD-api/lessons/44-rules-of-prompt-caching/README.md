# Rules of Prompt Caching

> **Source:** [Rules of prompt caching on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/rules-of-prompt-caching) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Place cache breakpoints with `cache_control` and explain what gets cached relative to a breakpoint.
- State the identity rule: cached content is reused only when everything up to the breakpoint is byte-for-byte identical.
- Cache across messages, and on system prompts, tool definitions, images, and tool blocks.
- Use the processing order (tools → system → messages) and up to four breakpoints strategically.
- Know the minimum cacheable length and how to verify caching via usage fields.

## Breakpoints: caching is opt-in

Prompt caching does not happen automatically. You mark specific content blocks with a **cache breakpoint**; CLD then caches the processing work for everything up to and including that block. Content after the breakpoint is processed normally, uncached.

Marking a block requires the longhand block form, because the shorthand string form of a message has nowhere to put the marker:

```python
# Shorthand: no place for cache_control
{"role": "user", "content": "Summarize this long document: ..."}

# Longhand: breakpoint on the text block
{
    "role": "user",
    "content": [
        {
            "type": "text",
            "text": "Summarize this long document: ...",
            "cache_control": {"type": "ephemeral"},
        }
    ],
}
```

`"ephemeral"` is the cache type — the short-lived cache from Lesson 43 (5 minutes by default, refreshed on use; a 1-hour variant exists at higher write cost, requested by adding a TTL to the cache control object — check the docs for the exact field for your API version).

## The identity rule

A cache entry is reused only when the new request's content **up to and including the breakpoint is identical** to the content that was cached. Identical means identical: inserting a single word like "please" into the cached region, changing whitespace, reordering tool definitions, or regenerating a timestamp inside the system prompt all produce a different prefix, miss the cache, and force full reprocessing (plus a new cache write).

This has a direct design consequence: **anything volatile must live after the breakpoint, and everything before it must be frozen.** Common cache-killers hiding in supposedly stable prefixes:

- Timestamps, dates, or "current time" injected into the system prompt.
- User names, session IDs, or per-request metadata interpolated into instructions.
- Tool definitions generated in nondeterministic order (for example, from a dict or set iteration).
- Conversation history that gets edited, summarized, or truncated differently each turn.

If your cache read rate is mysteriously zero, diff the exact prefix bytes of two consecutive requests; the culprit is almost always in that list.

## Caching spans messages

A breakpoint is not confined to one message. Place it on a block in a later message and everything before it — earlier user turns, assistant turns, tool results — is included in the cached prefix. This is exactly what multi-turn conversation wants: put the breakpoint at the end of the history-so-far, and each new turn reuses the processing of all previous turns, paying full price only for the newest message. As the conversation grows, move the breakpoint forward to the latest stable point.

The same applies within a single request's structure: a breakpoint on the last block of a big document caches the document; the question after it can change freely.

## What can carry a breakpoint

Breakpoints can be attached to most block types:

- **System prompt blocks** — usually identical across every request your application makes. Prime caching candidate.
- **Tool definitions** — likewise stable, and often thousands of tokens across a full tool set. Put the breakpoint on the last tool to cache the whole set.
- **Text blocks** in messages — documents, reference material, long instructions.
- **Image blocks** — a repeatedly referenced image's processing can be cached.
- **Tool use and tool result blocks** — useful in agent loops where earlier tool exchanges form a stable prefix.

System prompts and tools deserve emphasis: they are present in *every* request, they rarely change, and together they are frequently the largest stable prefix an application has. For many agent-style workloads, caching just those two is most of the available win.

## Processing order and multiple breakpoints

Internally, CLD processes a request in a fixed order: **tools first, then the system prompt, then messages**. The cached prefix is defined over that order, not over the order fields appear in your JSON. Two implications:

- A breakpoint on the system prompt also covers the tools before it. A breakpoint on the last tool caches tools only.
- Changing a tool definition invalidates everything downstream — system prompt and messages included — because the prefix no longer matches. Changing a late message invalidates only from that point on. Stability should therefore increase as you move earlier in the order: tools most frozen, then system, then early history, then the volatile tail.

You may place **up to four breakpoints** in one request. Multiple breakpoints let different segments have independent cache lives: for example, one on the last tool (tools cached across all users and sessions), one on the system prompt, and one partway through a conversation history. If the conversation segment expires or changes, the tools segment can still hit. A typical allocation for an agent application:

1. End of tool definitions — shared by every request.
2. End of system prompt — shared by every request with the same instructions.
3. End of a large reference document — shared across questions about it.
4. End of conversation history — per-session, moves forward each turn.

## Minimum length, and verifying it works

There is a **minimum cacheable prefix length**, and it depends on the model. For CLD Haiku 4.5, the model this course uses, the content up to a breakpoint must total at least **4,096 tokens** to be cached. The count is cumulative over everything before the breakpoint, not per block. Below the minimum, nothing is cached and no error is raised — the request simply processes normally. A short greeting will never cache; a long document or a fat tool set will.

Because failure is silent, verify with the response's usage fields:

- `cache_creation_input_tokens` — tokens written to cache by this request. Non-zero on the first request with a new prefix.
- `cache_read_input_tokens` — tokens read from cache. Non-zero on subsequent matching requests; this is the number that represents your savings.
- Both zero means caching did not engage: prefix too short, breakpoint missing, or content not identical.

Build these two numbers into your logging from day one. Cache performance is invisible otherwise, and a silent regression — a template change that starts injecting timestamps, say — will otherwise present only as a mysteriously larger bill.

## Putting the rules together

Effective prompt caching is mostly prompt architecture: identify what is stable across requests, order it first (respecting tools → system → messages), freeze it byte-for-byte, place breakpoints at segment boundaries, keep volatile content after the last breakpoint, and watch the usage fields to confirm reads are happening. The next lesson puts this into practice end to end.

## Key takeaways

- Caching is opt-in via `cache_control: {"type": "ephemeral"}` breakpoints on blocks; everything up to the breakpoint is cached.
- Reuse requires the prefix to be identical — one changed word invalidates it. Keep timestamps and per-request data out of the cached region.
- Breakpoints span messages and can sit on system prompts, tool definitions, text, images, and tool blocks.
- Processing order is tools → system → messages; earlier segments must be the most stable. Up to four breakpoints per request.
- Minimum cacheable prefix is model-dependent (4,096 tokens for Haiku 4.5); below it, caching silently does nothing.
- Verify with `cache_creation_input_tokens` and `cache_read_input_tokens` in usage — log them always.

---

**Previous:** [Lesson 43: Prompt caching](../43-prompt-caching/README.md) · **Next:** [Lesson 45: Prompt caching in action](../45-prompt-caching-in-action/README.md) · [Back to module overview](../../README.md)
