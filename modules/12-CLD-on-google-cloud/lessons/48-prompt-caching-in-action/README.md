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

## From rules to a default

You know the mechanics: breakpoints mark cacheable prefixes, assembly order is tools → system → messages, entries live about five minutes, and identical content is required. This lesson turns that knowledge into infrastructure — caching built into the chat function itself, so every call benefits without each call site remembering to ask.

The two placements that matter most are the ones that repeat on nearly every request in real applications: the **tool schemas** and the **system prompt**. Both are typically large, stable, and resent verbatim — the ideal cache profile.

## Caching tool schemas without side effects

Marking the last tool definition caches the whole tool list. Do it on copies, not on your originals:

```python
def with_tool_cache(tools):
    if not tools:
        return tools
    cloned = list(tools)
    last = dict(cloned[-1])
    last["cache_control"] = {"type": "ephemeral"}
    cloned[-1] = last
    return cloned
```

Why the ceremony? Your schema dictionaries are probably module-level constants reused across requests, tests, and maybe reordered per feature flag. Writing `cache_control` into the original mutates shared state: reorder the tools later and the breakpoint travels with whichever schema happened to be last during some earlier call, caching a prefix you did not intend. Copying the list and the final dict costs nothing and keeps the marking a pure, per-request decision.

## Caching the system prompt

A system prompt passed as a plain string has nowhere to hang the marker, so convert it to the block-list form:

```python
def with_system_cache(system_text):
    if not system_text:
        return None
    return [{
        "type": "text",
        "text": system_text,
        "cache_control": {"type": "ephemeral"},
    }]
```

Recall the ordering consequence: because tools assemble before the system prompt, the system breakpoint's prefix includes the tools. Two breakpoints — end of tools, end of system — give you two reusable prefix lengths, so a changed system prompt can still hit the tools-only cache. That layering is the standard configuration for agent-style applications.

Assembled into the helper:

```python
def chat(messages, system=None, tools=None, max_tokens=2048):
    params = {"model": MODEL_ID, "max_tokens": max_tokens,
              "messages": messages}
    if tools:
        params["tools"] = with_tool_cache(tools)
    if system:
        params["system"] = with_system_cache(system)
    return client.messages.create(**params)
```

## Reading the usage fields

The response tells you what the cache did:

- **`cache_creation_input_tokens`** — tokens processed and *written* to cache on this request. Expect this on the first call with a new prefix.
- **`cache_read_input_tokens`** — tokens *served from* cache. Expect this on follow-ups with identical prefixes inside the lifespan.

Both can be non-zero in one response, and that is the interesting case: keep the same tools but change the system prompt, and the request reads the tools prefix from cache while writing the new tools-plus-system prefix. Partial hits like this are the payoff for placing breakpoints at stability boundaries instead of one breakpoint at the very end.

One subtlety governs partial hits: a breakpoint only writes if the prefix up to it clears the model's minimum length. If your tools alone are under the threshold, the tools breakpoint writes nothing, and a later system-prompt change reprocesses everything — no partial read, despite the breakpoint existing. When expected hits do not materialize, check prefix sizes before suspecting the mechanism.

## Invalidation: exact means exact

The cache key is the content itself, so invalidation is brutally literal: change one character in a tool description or a system-prompt sentence and that prefix is new content, processed and cached afresh. There is no fuzzy matching and no partial credit within a prefix.

Design implications:

- **Freeze what you cache.** Generate tool schemas and system prompts deterministically; avoid embedding timestamps, request IDs, or per-user values in them. Personalization belongs in later, uncached messages.
- **Version consciously.** Deploying a tweaked system prompt cold-starts its cache for everyone. That is a small, one-time cost — just do not be surprised by a creation-token spike after a prompt change.
- **Do not cache the volatile.** Content that changes every request gains nothing and can crowd out useful entries; leave breakpoints off it.

## Making it the default

Because stable tools and system prompts are the overwhelmingly common case, caching belongs in the shared chat helper rather than at individual call sites — the same reasoning that put retries and logging there. Add usage logging alongside it, watch the read-to-creation ratio in production, and treat a collapsing hit rate as a signal that something in your prefix started changing unexpectedly.

That closes the features section: deeper reasoning when evaluations demand it, images with disciplined prompting, citations for verifiable answers, and caching so repeated context stops costing full price. The next section leaves single-model features behind and takes up the Model Context Protocol — standardizing how CLD connects to external tools and data.

## Key takeaways

- Build caching into the chat helper: breakpoint on the last tool, breakpoint on the system prompt block.
- Copy the tool list and final schema before marking; never mutate shared originals.
- `cache_creation_input_tokens` marks writes; `cache_read_input_tokens` marks reuse; both can appear together on partial hits.
- Partial hits require each breakpoint's prefix to clear the minimum length on its own.
- Any character change invalidates a prefix — keep cached content deterministic and free of per-request values.
- Log usage and monitor hit rate; a sudden drop means your prefix started changing.

---

**Previous:** [Lesson 47: Rules of Prompt Caching](../47-rules-of-prompt-caching/README.md) · **Next:** [Lesson 49: Introducing MCP](../49-introducing-mcp/README.md) · [Back to Module 12 index](../../README.md)
