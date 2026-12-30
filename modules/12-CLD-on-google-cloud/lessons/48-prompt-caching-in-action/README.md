# Lesson 48: Prompt Caching in Action

> **Source:** [Prompt caching in action — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/prompt-caching-in-action)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Add cache breakpoints to tool schemas and system prompts inside a chat helper.
- Avoid mutating your original tool definitions when marking them for caching.
- Read cache creation vs. cache read tokens and explain partial hits.
- Explain cache invalidation and choose what is worth caching.

The notebooks for this course aren't available with this lesson.

Prompt caching is a powerful optimization: when you keep sending CLD the same content, your requests get cheaper and faster. The first request writes to the cache, follow-ups read from it, and entries live for about five minutes. That window is plenty, because real applications resend identical tool schemas, system prompts, and message histories again and again.

## How Prompt Caching Works

When you mark content for caching, CLD processes it once and stores the result. A later request carrying the exact same content can skip that processing and read straight from the cache. The match has to be exact — a single changed character invalidates the entry.

You can set several breakpoints in one request, and they follow the assembly sequence you already know:

- Tool schemas
- System prompt
- Message history

This lesson turns those mechanics into infrastructure: caching built into your chat function itself, so every call benefits without each call site having to remember. The two placements that matter most are the tool schemas and the system prompt — typically large, stable, and resent verbatim, which is the ideal cache profile.

## Setting Up Tool Schema Caching

To cache your tool schemas, add a `cache_control` field to the last tool in the list, which marks the whole list as a cacheable prefix. Do it on copies, so your original definitions stay untouched:

```python
if tools:
    tools_clone = tools.copy()
    last_tool = tools_clone[-1].copy()
    last_tool["cache_control"] = {"type": "ephemeral"}
    tools_clone[-1] = last_tool
    params["tools"] = tools_clone
```

Copying costs nothing and keeps marking a pure, per-request decision. Your schemas are probably module-level constants, reused and maybe reordered per feature flag; mutating the original would let the breakpoint travel with whichever schema was once last, caching an unintended prefix.

## System Prompt Caching

A system prompt passed as a plain string has nowhere to hang the marker, so structure the `system` parameter as a list holding one text block with the cache control field attached:

```python
if system:
    params["system"] = [
        {
            "type": "text",
            "text": system,
            "cache_control": {"type": "ephemeral"},
        }
    ]
```

Recall the ordering consequence: because tools assemble before the system prompt, the system breakpoint's prefix includes the tools. Two breakpoints — end of tools, end of system — give you two reusable prefix lengths, so a changed system prompt can still hit the tools-only cache. That layering is the standard configuration for agent-style applications.

Assembled into the helper, it looks like this:

```python
def chat(messages, system=None, tools=None, max_tokens=2048):
    params = {"model": MODEL_ID, "max_tokens": max_tokens,
              "messages": messages}
    if tools:
        tools_clone = tools.copy()
        last_tool = tools_clone[-1].copy()
        last_tool["cache_control"] = {"type": "ephemeral"}
        tools_clone[-1] = last_tool
        params["tools"] = tools_clone
    if system:
        params["system"] = [{
            "type": "text",
            "text": system,
            "cache_control": {"type": "ephemeral"},
        }]
    return client.messages.create(**params)
```

## Understanding Cache Behavior

The response's usage field tells you what the cache did. On your first request with cacheable content, you'll see `cache_creation_input_tokens` — the tokens CLD processed and wrote to the cache. On follow-ups with identical content inside the lifespan, you'll see `cache_read_input_tokens` instead: tokens served from the cache.

Both can be non-zero in a single response, and that's the interesting case. Keep the same tool schemas but change the system prompt, and the request reads the tools prefix from cache while writing the new tools-plus-system prefix. Partial hits like this are the payoff for placing breakpoints at stability boundaries instead of one breakpoint at the very end.

One subtlety governs them: you only get that partial read when the tools alone clear the model's minimum length. A breakpoint whose prefix falls under the minimum writes nothing, so a later system-prompt change reprocesses everything despite the breakpoint existing. When expected hits don't materialize, check your prefix sizes before suspecting the mechanism.

## Cache Invalidation

The cache key is the content itself, so invalidation is brutally literal. Change one character in a tool description or a system-prompt sentence and that prefix counts as brand-new content, processed and cached afresh. There's no fuzzy matching and no partial credit within a prefix.

That sensitivity should guide what you choose to cache:

- **Freeze what you cache.** Tool schemas and system prompts that stay stable across many requests are ideal. Generate them deterministically, and keep timestamps, request IDs, and per-user values out of them — personalization belongs in later, uncached messages.
- **Version consciously.** Deploying a tweaked system prompt cold-starts its cache for everyone. That's a small, one-time cost; just don't be surprised by a creation-token spike after a prompt change.
- **Skip the volatile.** Content that changes on every request gains nothing and can crowd out useful entries, so leave breakpoints off it.

## Practical Implementation

In practice, build caching into your chat functions by default. Most applications reuse the same tool schemas and system prompts across many requests, which makes them perfect candidates, and the cost and latency benefits add up quickly at volume. Add usage logging alongside it, watch the read-to-creation ratio in production, and treat a collapsing hit rate as a signal that something in your prefix started changing unexpectedly — the same reasoning that put retries and logging in the shared helper.

Caching earns its keep precisely when you resend the same content repeatedly, and that happens constantly in real applications, especially with tool schemas and system prompts. Implementing it early will pay dividends as your application scales.

That closes the features section. Next comes the Model Context Protocol, standardizing how CLD connects to external tools and data.

## Key takeaways

- Build caching into the chat helper: breakpoint on the last tool, breakpoint on the system prompt block.
- Copy the tool list and final schema before marking; never mutate shared originals.
- `cache_creation_input_tokens` marks writes; `cache_read_input_tokens` marks reuse; both can appear together on partial hits.
- Partial hits require each breakpoint's prefix to clear the minimum length on its own.
- Any character change invalidates a prefix — keep cached content deterministic and free of per-request values.
- Log usage and monitor hit rate; a sudden drop means your prefix started changing.

---

**Previous:** [Lesson 47: Rules of Prompt Caching](../47-rules-of-prompt-caching/README.md) · **Next:** [Lesson 49: Introducing MCP](../49-introducing-mcp/README.md) · [Back to Module 12 index](../../README.md)
