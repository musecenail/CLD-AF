# Prompt Caching in Action

> **Source:** [Prompt caching in action on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/prompt-caching-in-action) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson (`003_caching.ipynb`); needs the older Anthropic Python SDK (`anthropic<1`). The lesson notes you need the system prompt in the test call because the tools alone fall under the 4,096-token caching minimum on CLD Haiku 4.5.

## Objectives

- Add caching to the course's `chat` helper: breakpoints on tool definitions and on the system prompt.
- Copy tool definitions before annotating them, and explain why mutating the originals is risky.
- Read usage fields across a sequence of requests: write, then reads, then a new write after a change.
- Explain partial cache hits when only part of the prefix changes, and the minimum-length condition for them.
- Apply the practical checklist: stable tools, stable system prompt, frequent similar requests.

## The scenario

Lessons 43–44 covered why caching helps and the rules it follows. This lesson wires it into working code, using the two most valuable targets: a set of **tool schemas** and a large **system prompt** (the notebook uses a coding-assistant prompt of roughly 6,000 tokens — the kind of detailed instruction block real applications carry). Both are identical on every request, both are expensive to reprocess, and together they comfortably clear the 4,096-token minimum prefix for the course's model. Note that in the notebook the tools alone do *not* clear that minimum, which is why the test call must include the system prompt for caching to engage at all — a live demonstration of the silent below-minimum behaviour from Lesson 44.

Recall the lifetime rules: the first request writes the cache, follow-ups within 5 minutes read it, each read refreshes the 5-minute window free, and a 1-hour lifetime is available at a higher write price for slower reuse cadences.

## Caching tool schemas

The breakpoint goes on the **last** tool in the list, which caches the entire tool set (processing order puts tools first, Lesson 44). The careful way to add it is to copy rather than mutate:

```python
if tools:
    tools_with_cache = [dict(tool) for tool in tools]
    tools_with_cache[-1]["cache_control"] = {"type": "ephemeral"}
    params["tools"] = tools_with_cache
```

Why copy? Your application's canonical tool definitions are probably module-level constants reused everywhere. Mutating the last one in place to add `cache_control` has side effects: if you later reorder, subset, or extend the tool list, the breakpoint ends up on whichever tool happened to be last when you mutated it — possibly no longer last, possibly present in a request where you did not intend caching, possibly duplicated. Copying the list and the final dict keeps the annotation local to this request's parameters. It is a small discipline that prevents a class of confusing bugs.

## Caching the system prompt

A system prompt passed as a plain string has nowhere to attach `cache_control`. Convert it to the block form — a list containing one text block carrying the breakpoint:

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

Because processing order is tools → system → messages, this breakpoint's cached prefix includes the tools as well. That gives you two breakpoints with nested prefixes: tools alone, and tools-plus-system. The nesting is what makes partial hits possible, as shown below.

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

## Watching the cache work

Run the same call repeatedly and read `response.usage` each time:

- **First request:** `cache_creation_input_tokens` is large (the tools-plus-system prefix being written), `cache_read_input_tokens` is 0. This request pays the write premium.
- **Follow-up requests, unchanged:** `cache_read_input_tokens` now shows that same token count being read back, and creation drops to 0. These requests are the cheap, fast ones — the entire point of the exercise.
- **After changing content:** edit one character in the system prompt and creation tokens reappear: the old entry no longer matches, so a new one is written. The cache is that sensitive — identity is exact, per Lesson 44.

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

## Partial hits: paying only for what changed

Multiple breakpoints pay off when part of the prefix changes. Suppose the tools stay fixed but you revise the system prompt. The tools breakpoint still matches, so that segment reads from cache; the system segment misses and is written fresh. Usage shows both a cache read and a cache creation in the same response — you paid full processing only for the part that actually changed.

One condition governs this: **each breakpoint's prefix must independently reach the minimum length to be written at all.** In the notebook's setup, the tools alone are under 4,096 tokens, so the tools breakpoint writes nothing by itself; caching engages only at the system-prompt breakpoint, where tools-plus-system clear the minimum. The consequence is that changing the system prompt in that setup yields no partial read — the whole prefix is rewritten. If partial hits matter to your application, ensure each segment you care about is large enough to cache on its own, or accept all-or-nothing behaviour for the combined prefix.

The ordering rule cuts the other way too: because tools come first, changing a tool invalidates the system-prompt cache as well, even if the system prompt itself is untouched. Freeze earliest segments hardest.

## Practical checklist

Prompt caching delivers when three conditions hold:

- **Tool schemas are consistent** across requests — same definitions, same order, generated deterministically.
- **The system prompt is stable** — no timestamps, user data, or per-request interpolation inside it. Move volatile context into the messages, after the breakpoints.
- **Requests are frequent and similar** — reuse arrives within the 5-minute window (or you have opted into the 1-hour lifetime), so writes are amortized by many reads.

When those hold — agent loops, coding assistants, document Q&A, support copilots with fixed instructions — caching is close to free money: same outputs, lower latency, materially lower input cost. When they do not, the usage fields will tell you quickly, which is why instrumenting them is part of the implementation, not an afterthought.

## Key takeaways

- Put the breakpoint on the last tool to cache the tool set; copy definitions before annotating to avoid mutating shared constants.
- Convert the system prompt to block form to attach `cache_control`; its prefix includes the tools.
- First request writes (`cache_creation_input_tokens`), follow-ups read (`cache_read_input_tokens`), any prefix change writes again.
- Partial hits occur when an early segment is unchanged — but only if that segment's prefix independently meets the model's minimum length.
- Changing tools invalidates downstream caches; keep earliest segments most stable.
- Log cache usage permanently; a zero read rate is your early warning of prefix instability.

---

**Previous:** [Lesson 44: Rules of prompt caching](../44-rules-of-prompt-caching/README.md) · **Next:** [Lesson 46: Code execution and the Files API](../46-code-execution-and-the-files-api/README.md) · [Back to module overview](../../README.md)
