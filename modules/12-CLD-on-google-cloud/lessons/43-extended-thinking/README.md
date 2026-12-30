# Lesson 43: Extended Thinking

> **Source:** [Extended thinking — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/extended-thinking)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain what extended thinking changes about a response's structure.
- Decide, using evaluations, when thinking is worth enabling.
- Configure a thinking budget and size `max_tokens` correctly.
- Handle thinking signatures and redacted thinking blocks safely.

Extended thinking is CLD's advanced reasoning feature. Turn it on, and CLD gets time to work through a complex problem before it generates its response — exploring approaches, checking intermediate steps, catching its own errors. That reasoning comes back visible, so you can examine how CLD approached your query.

On hard, multi-step tasks the accuracy gain can be substantial, but you pay for every thinking token and wait longer for the reply. Treat it as a dial, not a default: buy accuracy only where accuracy is your bottleneck.

## When to Use Extended Thinking

Let your prompt evaluations drive this decision. Here is the sequence to follow:

- Write and test your prompt without extended thinking first
- Run evaluations to measure accuracy — you built that machinery earlier in this module
- Optimize the prompt: clarity, examples, structure
- If accuracy still falls short after that prompt work, then consider enabling extended thinking

Prompt fixes are free at inference time; thinking is not. This ordering stops you paying reasoning prices for a vague prompt. Enable, re-measure, and keep it only if the gain justifies cost and latency.

## How Extended Thinking Changes Responses

Without extended thinking, the flow is the one you already know. You send a user message with a text block, and you get an assistant message with a text block back — say you asked for a short guide on recursion, and the reply simply begins.

With extended thinking enabled, the structure of that reply changes. Your assistant message now contains two distinct blocks, in order:

- A `thinking` block holding CLD's reasoning process
- A `text` block holding the final response

Code that assumed `response.content[0]` is the answer will break. Extract your text by block type instead, the way you learned to do with tool-use blocks.

Decide deliberately what your application does with the thinking text — show it, log it for debugging, or keep it out of the interface. Do not let it leak into user-facing output by accident.

## The Signature System

Each thinking block carries a cryptographic signature, and it serves an important security purpose: it proves the thinking text has not been modified when you include that message in later conversation turns.

CLD leans on its prior reasoning, so tampering could steer it in unintended ways. Modify the text and signature validation fails.

That gives you a few practical rules:

- Pass thinking blocks back verbatim, signature included, when you continue a conversation.
- Never trim, summarize, or "clean up" thinking text in stored history.
- If you would rather not keep thinking in history at all, test that your use case still behaves — do not mutate blocks and hope.

## Redacted Thinking

Sometimes CLD's thinking trips internal safety systems. When that happens, you receive a `redacted_thinking` block in place of the raw thinking text.

Its `data` field holds the thinking encrypted. Treat it as opaque, but include it in future turns so CLD keeps its context — and make rendering and logging tolerate the unexpected block type. Redaction is rare; unhandled-block crashes are forever.

## Implementation

To enable extended thinking, you extend your chat function with two new parameters:

```python
def chat(
    messages,
    system=None,
    temperature=1.0,
    stop_sequences=None,
    tools=None,
    tool_choice=None,
    thinking=False,
    thinking_budget=1024,
    max_tokens=4096,
):
    params = {
        "model": MODEL_ID,
        "max_tokens": max_tokens,
        "messages": messages,
        "temperature": temperature,
    }
    if system:
        params["system"] = system
    if stop_sequences:
        params["stop_sequences"] = stop_sequences
    if tools:
        params["tools"] = tools
    if tool_choice:
        params["tool_choice"] = tool_choice
    if thinking:
        params["max_tokens"] = thinking_budget + 3000
        params["thinking"] = {
            "type": "enabled",
            "budget_tokens": thinking_budget,
        }
    return client.messages.create(**params)
```

The thinking budget is the maximum number of tokens CLD may spend reasoning, and the minimum allowed value is 1024.

Watch the arithmetic, because it is the trap in this feature. Your `max_tokens` must exceed your thinking budget: with a budget of 1024, `max_tokens` has to be at least 1025. A budget equal to `max_tokens` leaves zero room to answer and is rejected, since `max_tokens` caps thinking plus the visible answer combined.

In practice, you want a much larger buffer than one token. With a budget of 1024 and `max_tokens` of 4000, CLD can use up to 1024 tokens thinking and up to 2976 tokens on the response itself. The sketch above builds that headroom in by adding 3000 to the budget, so a long reasoning phase cannot starve the reply.

Larger budgets allow deeper reasoning and cost more when used. Start modest and raise only where data says depth is the constraint.

## Testing Redacted Responses

During development, you will want to check how your application handles redacted thinking blocks — but you cannot easily force a genuine redaction. Instead, you add a sample redacted block to a real response and confirm your code still runs:

```python
from anthropic.types import RedactedThinkingBlock

messages = []
add_user_message(messages, "Write a one paragraph guide to recursion")

response = chat(messages, thinking=True)
response.content.insert(
    0, RedactedThinkingBlock(type="redacted_thinking", data="test")
)

print(text_from_message(response))  # should print the answer, not crash
```

One warning: that block's `data` is made up. Use it only for local handling tests, and never send the doctored response back to CLD.

## Key takeaways

- Extended thinking adds a visible reasoning phase before the answer, improving hard-task accuracy at token and latency cost.
- Enable it only after prompt optimization and evaluation show accuracy is still short — measure the gain.
- Responses gain a `thinking` block before the `text` block; extract answer text by type.
- Thinking blocks are signed: pass them back verbatim in history, never edited.
- `redacted_thinking` blocks are encrypted and opaque — preserve them in history and handle them without crashing.
- `budget_tokens` (minimum 1024) caps reasoning; `max_tokens` must exceed it by enough room for the answer.

---

**Previous:** [Lesson 42: Contextual Retrieval](../42-contextual-retrieval/README.md) · **Next:** [Lesson 44: Image Support](../44-image-support/README.md) · [Back to Module 12 index](../../README.md)
