# Lesson 47: Rules of Prompt Caching

> **Source:** [Rules of prompt caching — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/rules-of-prompt-caching)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Place cache breakpoints with `cache_control` on message, system, and tool blocks.
- Explain that a breakpoint caches everything up to and including it.
- Account for the tools → system → messages ordering when placing breakpoints.
- Apply the minimum-length rule and verify caching via usage fields.

## Breakpoints: caching is opt-in, per block

Nothing is cached automatically. You mark where caching should happen by attaching a **cache breakpoint** — a `cache_control` field — to a content block. The semantics are prefix-based: everything up to and including that block is eligible for caching, and a later request reuses it only if that entire prefix is **identical**.

Attaching the marker requires the longhand block form. A shorthand string message has nowhere to put the field:

```python
# Shorthand: no place for cache_control
{"role": "user", "content": "Summarize the attached report."}

# Longhand: breakpoint attached to the text block
{
    "role": "user",
    "content": [
        {
            "type": "text",
            "text": "Summarize the attached report. ...",
            "cache_control": {"type": "ephemeral"},
        }
    ],
}
```

`"ephemeral"` is the cache type: short-lived, matching the roughly five-minute lifespan from the previous lesson.

## Breakpoints span the whole request

A breakpoint is not scoped to its message. Place one on the last block of a long first user message, and the cached prefix covers that message; in a follow-up request that repeats the message and adds more, CLD reads the cached work for the repeated part and processes only the new tail. Assistant messages can carry breakpoints too, which is how a growing conversation history gets cached incrementally: mark the end of the stable history, and each turn reuses everything before the newest exchange.

You may place up to **four breakpoints** in one request. Multiple breakpoints create multiple cached prefixes of increasing length, so a later request can reuse the longest one that still matches — valuable when parts of your prefix change at different rates.

## The best candidates: tools and system prompts

Breakpoints are not limited to messages. Tool definitions and system prompts accept them, and these are usually the highest-value placements because they are large and almost never change between requests:

```python
tools = [
    lookup_order_schema,
    issue_refund_schema,
    {
        "name": "set_reminder",
        "description": "Schedule a reminder for the user.",
        "input_schema": {"type": "object", "properties": {}},
        "cache_control": {"type": "ephemeral"},   # on the LAST tool
    },
]

system = [
    {
        "type": "text",
        "text": "You are a support specialist for ...",
        "cache_control": {"type": "ephemeral"},
    }
]
```

Note the placement on the last tool: since a breakpoint caches everything up to it, marking the final tool definition caches the entire tool list. Marking the first would cache only that one.

## Ordering: tools, then system, then messages

Behind the scenes, the request is assembled in a fixed order — **tool definitions first, then the system prompt, then the messages** — regardless of the order of keys in your JSON. Prefix logic follows that assembly order, with consequences worth internalizing:

- A breakpoint on the last tool caches tools only; system and messages are processed fresh. That is the right granularity if your system prompt changes per user but tools are global.
- A breakpoint on the system prompt caches tools *and* system together, because tools precede it in the assembled prefix. If tools change, the system cache entry no longer matches either.
- A breakpoint late in the messages caches everything before it — the maximum reuse, and the most fragile, since any earlier change invalidates the match.

Design breakpoints from most-stable to least-stable along that order, and remember that a change anywhere in a prefix breaks every breakpoint at or after it. This is also why dynamic values — timestamps, user names, session IDs — must never be interpolated into early, cached content; one varying character poisons the whole prefix.

## The minimum-length rule

Short prefixes are not cached at all. The threshold depends on the model; for the Haiku-class model used in this course it is **4,096 tokens**, counted over the whole prefix up to the breakpoint, not per block. A breakpoint after "Hi there!" caches nothing — silently. No error is returned; the request simply processes normally.

Silence makes verification your job. The response's usage object reports `cache_creation_input_tokens` (tokens written to cache on this request) and `cache_read_input_tokens` (tokens served from cache). Both at zero means nothing was cached or reused — your prefix is too short, changed, or expired. Log these fields from day one; caching you cannot observe is caching you cannot tune.

## Putting the rules together

Effective prompt caching is mostly request hygiene: stable content first, breakpoints at stability boundaries (end of tools, end of system, end of shared document or history), dynamic content last and uncached, prefixes long enough to clear the minimum, and usage logging to prove hits are happening. The next lesson wires this into a chat function so it happens by default.

## Key takeaways

- Caching is opt-in via `cache_control: {"type": "ephemeral"}` breakpoints on blocks; longhand form required.
- A breakpoint caches the entire prefix up to and including it; reuse requires that prefix to be identical.
- Up to four breakpoints per request, enabling several cached prefix lengths.
- Assembly order is tools → system → messages; a change breaks every breakpoint at or after it.
- Tools and system prompts are the prime candidates; mark the last tool to cache the whole list.
- Prefixes below the model minimum (4,096 tokens for the course model) are silently not cached.
- Verify with `cache_creation_input_tokens` and `cache_read_input_tokens` in usage.

---

**Previous:** [Lesson 46: Prompt Caching](../46-prompt-caching/README.md) · **Next:** [Lesson 48: Prompt Caching in Action](../48-prompt-caching-in-action/README.md) · [Back to Module 12 index](../../README.md)
