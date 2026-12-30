# Rules of Prompt Caching

> **Source:** [Rules of prompt caching on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/rules-of-prompt-caching) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Place cache breakpoints with `cache_control` and explain what gets cached relative to a breakpoint.
- State the identity rule: cached content is reused only when everything up to the breakpoint is byte-for-byte identical.
- Cache across messages, and on system prompts, tool definitions, images, and tool blocks.
- Use the processing order (tools → system → messages) and up to four breakpoints strategically.
- Know the minimum cacheable length and how to verify caching via usage fields.

Prompt caching in CLD works by storing the computational work done on your messages so it can be reused in follow-up requests. This makes subsequent requests both faster and cheaper to execute, but only when you're repeatedly sending identical content.

The process is straightforward: your initial request writes processing work to the cache, and follow-up requests can read from that cache instead of reprocessing the same content. By default, the cache lives for 5 minutes, so this feature is only useful if you're repeatedly sending the same content within that timeframe. Many applications do this. If you need longer, a 1-hour cache duration is also available at a higher cache-write price.

## Cache Breakpoints

Caching isn't enabled automatically — you need to manually add cache breakpoints to specific blocks in your messages. Here's how it works:

- Work done on messages is **not cached automatically**
- You must manually add a 'cache breakpoint' to a block
- Work done for everything **before** the breakpoint will be cached
- Cache will only be used on follow-up requests if the content up to and including the breakpoint is identical

To add a cache breakpoint, you need to use the longhand form for writing text blocks instead of the shorthand:

```python
# Shorthand: no place for cache_control
{"role": "user", "content": "Hi there!"}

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

The shorthand form doesn't provide a place to add the cache control field, so you must use the expanded format with the `cache_control` field set to `{"type": "ephemeral"}`. "Ephemeral" is the short-lived cache from the previous lesson — 5 minutes by default, refreshed on use, with a 1-hour variant available at higher write cost (check the docs for the exact TTL field for your API version).

## How Cache Breakpoints Work

When you place a cache breakpoint in a message, CLD caches all the processing work up to and including that breakpoint. Content after the breakpoint is processed normally without caching.

So if your message is a long "Summarize this" block with the breakpoint on it, followed by a "Focus on..." instruction, the work of processing the long block is cached while the later instruction is not. The question after the breakpoint can change freely from request to request.

For the cache to be useful in follow-up requests, the content must be identical up to the breakpoint. Even small changes like adding the word "please" will invalidate the cache and force CLD to reprocess everything. Identical means identical: changing whitespace, reordering tool definitions, or regenerating a timestamp inside the system prompt all produce a different prefix, miss the cache, and force full reprocessing plus a new cache write.

This has a direct design consequence: **anything volatile must live after the breakpoint, and everything before it must be frozen.** Common cache-killers hiding in supposedly stable prefixes:

- Timestamps, dates, or "current time" injected into the system prompt
- User names, session IDs, or per-request metadata interpolated into instructions
- Tool definitions generated in nondeterministic order (for example, from a dict or set iteration)
- Conversation history that gets edited, summarized, or truncated differently each turn

If your cache read rate is mysteriously zero, diff the exact prefix bytes of two consecutive requests; the culprit is almost always in that list.

## Cross-Message Caching

Cache breakpoints can span across multiple messages and message types. If you place a breakpoint in a later message, all previous messages (user, assistant, etc.) will be included in the cached content.

This is particularly useful for conversations where you want to cache the entire context up to a certain point. Put the breakpoint at the end of the history-so-far, and each new turn reuses the processing of all previous turns, paying full price only for the newest message. As the conversation grows, move the breakpoint forward to the latest stable point.

## System Prompts and Tools

You're not limited to text blocks — cache breakpoints can be added to:

- **System prompts** — usually identical across every request your application makes
- **Tool definitions** — likewise stable, and often thousands of tokens across a full tool set; put the breakpoint on the last tool to cache the whole set
- **Image blocks** — a repeatedly referenced image's processing can be cached
- **Tool use and tool result blocks** — useful in agent loops where earlier tool exchanges form a stable prefix

System prompts and tool definitions are excellent candidates for caching since they rarely change between requests. They are present in *every* request, and together they are frequently the largest stable prefix an application has. This is often where you'll get the most benefit from prompt caching — for many agent-style workloads, caching just those two is most of the available win.

## Cache Ordering

Behind the scenes, CLD processes your request components in a specific order: tools first, then system prompt, then messages. Understanding this order helps you place breakpoints effectively. The cached prefix is defined over that order, not over the order fields appear in your JSON, which has two implications:

- A breakpoint on the system prompt also covers the tools before it. A breakpoint on the last tool caches tools only.
- Changing a tool definition invalidates everything downstream — system prompt and messages included — because the prefix no longer matches. Changing a late message invalidates only from that point on.

So stability should increase as you move earlier in the order: tools most frozen, then system, then early history, then the volatile tail.

You can add up to four cache breakpoints total. For example, you might cache your tools, then add another breakpoint partway through your conversation history. This gives you flexibility in what gets cached when different parts of your request change: if the conversation segment expires or changes, the tools segment can still hit. A typical allocation for an agent application:

1. End of tool definitions — shared by every request.
2. End of system prompt — shared by every request with the same instructions.
3. End of a large reference document — shared across questions about it.
4. End of conversation history — per-session, moves forward each turn.

## Minimum Content Length

There's a minimum length for caching, and it depends on the model. For CLD Haiku 4.5, the model this course uses, content must be at least 4,096 tokens long to be cached. This is the sum of all messages and blocks you're trying to cache, not individual blocks — the count is cumulative over everything before the breakpoint.

A message like "Hi there!" is far too short to be cached, but a genuinely long prompt reaches the minimum. Content under the minimum is simply processed without caching, and no error comes back. To tell, look at the response's usage: `cache_creation_input_tokens` and `cache_read_input_tokens` will both be 0.

Because failure is silent, verify with those usage fields:

- `cache_creation_input_tokens` — tokens written to cache by this request. Non-zero on the first request with a new prefix.
- `cache_read_input_tokens` — tokens read from cache. Non-zero on subsequent matching requests; this is the number that represents your savings.
- Both zero means caching did not engage: prefix too short, breakpoint missing, or content not identical.

Build these two numbers into your logging from day one. Cache performance is invisible otherwise, and a silent regression — a template change that starts injecting timestamps, say — will otherwise present only as a mysteriously larger bill.

The key to effective prompt caching is identifying which parts of your requests stay consistent across multiple calls and placing breakpoints strategically to maximize reuse while minimizing cache invalidation. Effective caching is mostly prompt architecture: order stable content first (respecting tools → system → messages), freeze it byte-for-byte, place breakpoints at segment boundaries, keep volatile content after the last breakpoint, and watch the usage fields to confirm reads are happening. The next lesson puts this into practice end to end.

## Key takeaways

- Caching is opt-in via `cache_control: {"type": "ephemeral"}` breakpoints on blocks; everything up to the breakpoint is cached.
- Reuse requires the prefix to be identical — one changed word invalidates it. Keep timestamps and per-request data out of the cached region.
- Breakpoints span messages and can sit on system prompts, tool definitions, text, images, and tool blocks.
- Processing order is tools → system → messages; earlier segments must be the most stable. Up to four breakpoints per request.
- Minimum cacheable prefix is model-dependent (4,096 tokens for Haiku 4.5); below it, caching silently does nothing.
- Verify with `cache_creation_input_tokens` and `cache_read_input_tokens` in usage — log them always.

---

**Previous:** [Lesson 43: Prompt caching](../43-prompt-caching/README.md) · **Next:** [Lesson 45: Prompt caching in action](../45-prompt-caching-in-action/README.md) · [Back to module overview](../../README.md)
