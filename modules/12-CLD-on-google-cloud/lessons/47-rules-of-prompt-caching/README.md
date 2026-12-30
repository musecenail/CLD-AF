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

Prompt caching works by storing the computational work CLD does on your messages so later requests can reuse it, which makes those requests both cheaper and faster to run.

The rhythm is simple: your first request writes to the cache, and follow-ups read from it. Entries live for about five minutes, so the feature only helps when you keep sending the same content — which, in real applications, happens all the time.

## Cache Breakpoints

Nothing gets cached on its own. You opt in by adding a **cache breakpoint** to a block by hand. Everything before that breakpoint becomes eligible for caching, and a later request can only use the entry if the content up to and including the breakpoint is identical.

Attaching a breakpoint means writing your text blocks in longhand. The shorthand string form has nowhere to put the extra field:

```python
# Shorthand — no place for a breakpoint
user_message = {"role": "user", "content": "Hi there!"}

# Longhand — breakpoint attached to the text block
user_message = {
    "role": "user",
    "content": [
        {
            "type": "text",
            "text": "Hi there!",
            "cache_control": {"type": "ephemeral"},
        }
    ],
}
```

The `"ephemeral"` type marks the entry as short-lived, matching that roughly five-minute lifespan.

## How Cache Breakpoints Work

A breakpoint isn't scoped to its own message — it spans the request, and assistant messages can carry one too. Wherever you place it, everything up to that point is what gets cached. And the rule bears repeating: the content has to be identical for the cache to be used.

So put a breakpoint at the end of a long first user message, and a follow-up that repeats that message and adds more will read the cached work for the repeated part and process only the new tail. Marking the end of a stable conversation history works the same way, letting each turn reuse everything before the newest exchange.

## Breakpoint Location

Text blocks aren't your only option. System prompts and tool definitions accept breakpoints as well, and they're usually your best candidates — large, and almost never changing between requests:

```python
# Breakpoint on the last tool definition
tools = [
    add_duration_to_datetime_schema,
    get_current_datetime_schema,
    {
        "name": "set_reminder",
        "description": "Schedule a reminder for the user.",
        "input_schema": {"type": "object", "properties": {}},
        "cache_control": {"type": "ephemeral"},
    },
]

# Breakpoint on the system prompt
system = [
    {
        "type": "text",
        "text": "You are a senior software engineer...",
        "cache_control": {"type": "ephemeral"},
    }
]
```

Notice the marker sits on the final tool. Since a breakpoint caches everything up to it, that placement covers your whole tool list; marking the first tool would cache only that one.

## Cache Ordering

Behind the scenes, your request is assembled in a fixed order — **tool definitions first, then the system prompt, then the messages** — no matter how the keys are arranged in your JSON. Prefix logic follows that assembly order, and it shapes what each breakpoint actually buys you.

You can place up to **four breakpoints** in a request, creating several cached prefixes of increasing length, so a later request reuses the longest one that still matches. That's valuable when parts of your prefix change at different rates, and it gives you fine-grained control over what gets cached based on what actually changes in your application:

- A breakpoint on your last tool caches the tools only; system and messages are processed fresh. That's the right granularity if your system prompt varies per user but your tools are global.
- A breakpoint on the system prompt caches tools *and* system together, because tools precede it in the assembled prefix. Change the tools and the system entry stops matching too.
- A breakpoint late in the messages caches everything before it — maximum reuse, and the most fragile, since any earlier change invalidates the match.

Design from most stable to least stable along that order, and remember that a change anywhere in a prefix breaks every breakpoint at or after it. It's also why dynamic values — timestamps, user names, session IDs — must never be interpolated into early, cached content. One varying character poisons the whole prefix.

## Minimum Content Length

Short prefixes aren't cached at all. The threshold depends on the model; for CLD Haiku 4.5, the model this course uses, the content must reach at least **4,096 tokens**. That count covers the whole prefix up to your breakpoint — the sum of everything you're trying to cache — not each block individually.

A message like "Hi there!" falls far short, and the failure is silent: no error comes back, and the request simply processes normally. So verification is your job. Check the response's usage object, where `cache_creation_input_tokens` reports tokens written to the cache on this request and `cache_read_input_tokens` reports tokens served from it. Both at zero means nothing was cached or reused — your prefix was too short, changed, or expired. Log these fields from day one; caching you can't observe is caching you can't tune.

Effective prompt caching is mostly request hygiene: stable content first, breakpoints at stability boundaries (end of tools, end of system, end of a shared document or history), dynamic content last and uncached, prefixes long enough to clear the minimum, and usage logging to prove hits are happening. The next lesson wires this into a chat function so it happens by default.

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
