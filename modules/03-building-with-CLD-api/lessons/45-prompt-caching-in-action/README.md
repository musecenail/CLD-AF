# Prompt Caching in Action

> **Source:** [Prompt caching in action on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/prompt-caching-in-action) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson: download `notebooks.zip` from the Downloads section at the end of the lesson, unzip it, and put `003_caching.ipynb` in the same folder as your `.env` file. The notebook needs an older version of the Anthropic Python SDK — run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the notebook's kernel. To test caching, fill in the two TODOs in the notebook's `chat` function with this lesson's code, then run `chat(messages, tools=tools, system=code_prompt)`. You need the system prompt because the tools alone are under the 4,096-token minimum for caching on CLD Haiku 4.5.

## Objectives

- Add caching to the course's `chat` helper: breakpoints on tool definitions and on the system prompt.
- Copy tool definitions before annotating them, and explain why mutating the originals is risky.
- Read usage fields across a sequence of requests: write, then reads, then a new write after a change.
- Explain partial cache hits when only part of the prefix changes, and the minimum-length condition for them.
- Apply the practical checklist: stable tools, stable system prompt, frequent similar requests.

Prompt caching is a powerful optimization feature that makes your API requests both faster and cheaper when you're repeatedly sending the same content to CLD. Let's explore how to implement it effectively in your applications.

## How Prompt Caching Works

When you enable prompt caching, the first request writes content to a cache with a 5-minute default lifetime, and each time the cached content is used, that window refreshes at no extra cost. If you need a longer window, you can opt into a 1-hour cache duration for an additional cost. Follow-up requests read from this cache instead of processing the same content again. This is particularly valuable when you're sending:

- Large system prompts (like a 6K token coding assistant prompt)
- Complex tool schemas (like detailed definitions for several tools)
- Repeated message content

The key insight is that caching only helps if you're repeatedly sending identical content — but in many applications, this happens extremely frequently. In this lesson we'll wire caching into working code, using the two most valuable targets: a set of tool schemas and a large system prompt. Both are identical on every request, both are expensive to reprocess, and together they comfortably clear the 4,096-token minimum prefix for the course's model. Note that in the notebook the tools alone do *not* clear that minimum, which is why the test call must include the system prompt for caching to engage at all — a live demonstration of the silent below-minimum behavior from the previous lesson.

## Setting Up Tool Schema Caching

To cache your tool schemas, you need to add a cache control field to the last tool in your list. Here's the proper way to do it without modifying your original tool definitions:

```python
if tools:
    tools_with_cache = [dict(tool) for tool in tools]
    tools_with_cache[-1]["cache_control"] = {"type": "ephemeral"}
    params["tools"] = tools_with_cache
```

The breakpoint goes on the **last** tool, which caches the entire tool set, since processing order puts tools first.

This approach creates copies of both the tools list and the last tool schema before adding the cache control field. While you could directly modify `tools[-1]["cache_control"]`, the copying approach prevents issues if you later reorder your tools. Your application's canonical tool definitions are probably module-level constants reused everywhere; if you mutate the last one in place, the breakpoint ends up on whichever tool happened to be last when you mutated it — possibly no longer last after a reorder, possibly present in a request where you didn't intend caching, possibly duplicated. Copying keeps the annotation local to this request's parameters. It's a small discipline that prevents a class of confusing bugs.

## System Prompt Caching

For system prompts, you need to structure them as a text block with cache control:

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

This converts your system prompt from a simple string into a structured format that supports caching. A plain string has nowhere to attach `cache_control`, so the block form is required.

Because processing order is tools → system → messages, this breakpoint's cached prefix includes the tools as well. That gives you two breakpoints with nested prefixes: tools alone, and tools-plus-system. The nesting is what makes partial hits possible, as you'll see below.

Putting both into the `chat` helper:

```python
def chat(messages, system=None, tools=None, **kwargs):
    params = {"model": MODEL, "max_tokens": 1000, "messages": messages}
    if tools:
        tools_with_cache = [dict(t) for t in tools]
        tools_with_cache[-1]["cache_control"] = {"type": "ephemeral"}
        params["tools"] = tools_with_cache
    if system:
        params["system"] = [{
            "type": "text",
            "text": system,
            "cache_control": {"type": "ephemeral"},
        }]
    params.update(kwargs)
    return client.messages.create(**params)
```

## Understanding Cache Behavior

When you run requests with caching enabled, you'll see different usage patterns in the response:

- **First request:** `cache_creation_input_tokens` shows how many tokens were written — CLD writes to cache. This request pays the write premium, and `cache_read_input_tokens` is 0.
- **Follow-up requests:** `cache_read_input_tokens` shows the same number of tokens read back — CLD reads from cache, and creation drops to 0. These requests are the cheap, fast ones — the entire point of the exercise.
- **Changed content:** New cache creation tokens appear. Edit one character in the system prompt and the old entry no longer matches, so a new one is written.

The cache is extremely sensitive — changing even a single character in your tools or system prompt invalidates the entire cache for that component.

A quick diagnostic helper makes this visible in any application:

```python
def report_usage(response):
    u = response.usage
    print(
        f"input={u.input_tokens} "
        f"cache_write={u.cache_creation_input_tokens} "
        f"cache_read={u.cache_read_input_tokens} "
        f"output={u.output_tokens}"
    )
```

If `cache_read` stays at 0 across requests that should match, work the checklist: Is the prefix at least the model minimum? Are breakpoints actually present in the serialized request? Is something in the prefix changing between calls — a timestamp, a reordered tool list, a per-user string? Diff the requests byte for byte.

## Cache Ordering and Breakpoints

You can set multiple cache breakpoints in a single request. The order matters:

1. Tools (if provided)
2. System prompt (if provided)
3. Messages

If you change your system prompt but keep the same tools, you'll see a partial cache read (for tools) and a cache write (for the new system prompt). Usage shows both a cache read and a cache creation in the same response — you paid full processing only for the part that actually changed. This granular caching means you only pay for processing the parts that actually changed.

One condition governs this: you only get that partial read when the tools alone reach the minimum length, because a cache breakpoint whose content up to that point is under the minimum doesn't write anything. In the notebook's setup, the tools alone are under 4,096 tokens, so the tools breakpoint writes nothing by itself; caching engages only at the system-prompt breakpoint, where tools-plus-system clear the minimum. The consequence is that changing the system prompt in that setup yields no partial read — the whole prefix is rewritten. If partial hits matter to your application, make sure each segment you care about is large enough to cache on its own, or accept all-or-nothing behavior for the combined prefix.

The ordering rule cuts the other way too: because tools come first, changing a tool invalidates the system-prompt cache as well, even if the system prompt itself is untouched. Freeze your earliest segments hardest.

## Practical Considerations

Prompt caching is most effective when you have:

- Consistent tool schemas across requests — same definitions, same order, generated deterministically
- Stable system prompts — no timestamps, user data, or per-request interpolation inside them; move volatile context into the messages, after the breakpoints
- Applications that make multiple requests with similar context — reuse arrives within the 5-minute window (or you've opted into the 1-hour lifetime), so writes are amortized by many reads

Remember that the default cache lasts 5 minutes (refreshed on each use), with a 1-hour option available at additional cost, so it's designed for applications with relatively frequent API usage rather than long-term storage.

When those conditions hold — agent loops, coding assistants, document Q&A, support copilots with fixed instructions — caching is close to free money: same outputs, lower latency, materially lower input cost. When they don't, the usage fields will tell you quickly, which is why instrumenting them is part of the implementation, not an afterthought.

## Key takeaways

- Put the breakpoint on the last tool to cache the tool set; copy definitions before annotating to avoid mutating shared constants.
- Convert the system prompt to block form to attach `cache_control`; its prefix includes the tools.
- First request writes (`cache_creation_input_tokens`), follow-ups read (`cache_read_input_tokens`), any prefix change writes again.
- Partial hits occur when an early segment is unchanged — but only if that segment's prefix independently meets the model's minimum length.
- Changing tools invalidates downstream caches; keep earliest segments most stable.
- Log cache usage permanently; a zero read rate is your early warning of prefix instability.

---

**Previous:** [Lesson 44: Rules of prompt caching](../44-rules-of-prompt-caching/README.md) · **Next:** [Lesson 46: Code execution and the Files API](../46-code-execution-and-the-files-api/README.md) · [Back to module overview](../../README.md)
