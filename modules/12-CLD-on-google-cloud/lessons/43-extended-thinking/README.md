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

## Reasoning before answering

Extended thinking gives CLD a dedicated phase to work through a problem before producing its reply — exploring approaches, checking intermediate steps, catching its own errors — and exposes that reasoning to you as part of the response. On hard, multi-step tasks (complex code, tangled analysis, problems with many constraints) the accuracy gain can be substantial.

It is not free. Thinking tokens are billed like output tokens, and the reasoning phase adds latency before the answer begins. So the feature is a dial, not a default: you are buying accuracy with money and time, and the purchase only makes sense where accuracy is actually the bottleneck.

## Decide with evaluations, not enthusiasm

The disciplined sequence:

1. Write the prompt and test it **without** thinking.
2. Measure accuracy on an evaluation set — you built this machinery earlier in the module.
3. Optimize the prompt first: clarity, examples, structure. Prompt fixes are free at inference time; thinking is not.
4. If accuracy still falls short after prompt work, enable thinking and re-measure. Keep it only if the gain justifies the cost and latency for that task.

This ordering prevents the common failure of paying reasoning prices to compensate for a vague prompt. It also gives you a number to defend the decision with.

## How the response shape changes

Without thinking, an assistant message contains a text block. With thinking enabled, it contains two blocks in order:

- a **`thinking` block** with the reasoning text, and
- a **`text` block** with the final answer.

Code that assumed `response.content[0]` is the answer breaks; extract text by block type, as you learned to do with tool-use blocks. Decide deliberately what your application does with the thinking text — show it, log it for debugging, or discard it from the UI — rather than letting it leak into user-facing output by accident.

## Signatures: thinking you must not edit

Each thinking block carries a cryptographic **signature**. Its purpose: when you send conversation history back in later turns, CLD verifies the thinking text is exactly what it produced. This matters because the model leans on its prior reasoning; silently altered reasoning could steer behavior in ways neither you nor the safety systems intended. Practical rules:

- Pass thinking blocks back **verbatim**, signature included, when continuing a conversation.
- Never trim, summarize, or "clean up" thinking text in stored history — validation will fail.
- If you do not want to keep thinking in history, test that your use case still behaves; do not mutate blocks and hope.

## Redacted thinking

Occasionally the reasoning trips internal safety checks. In that case you receive a **`redacted_thinking` block** instead: the thinking is present but encrypted in a `data` field you cannot read. Your obligations are simple — treat it as opaque, keep it in history when continuing the conversation so CLD retains its context, and make sure your rendering and logging code does not crash on a block type it did not expect. Redaction is rare; unhandled-block crashes are forever. Build for the rare case once.

## Enabling it in code

Extend your chat helper with a switch and a budget:

```python
def chat(messages, system=None, tools=None,
         thinking=False, thinking_budget=2048, max_tokens=4096):
    params = {
        "model": MODEL_ID,
        "max_tokens": max_tokens,
        "messages": messages,
    }
    if system:
        params["system"] = system
    if tools:
        params["tools"] = tools
    if thinking:
        # max_tokens must cover thinking PLUS the answer
        params["max_tokens"] = thinking_budget + 3000
        params["thinking"] = {
            "type": "enabled",
            "budget_tokens": thinking_budget,
        }
    return client.messages.create(**params)
```

The arithmetic is the trap: `budget_tokens` is the ceiling on reasoning, and `max_tokens` caps thinking *plus* visible answer combined. The budget has a minimum of 1024 tokens, and `max_tokens` must exceed the budget — a budget of 1024 with `max_tokens` of 1024 leaves zero room to answer and is rejected. In practice, give the answer generous headroom beyond the budget (the sketch adds 3000) so a long reasoning phase cannot starve the reply.

Budget size is itself a tuning knob: larger budgets allow deeper reasoning on the hardest problems and cost more when used. Start modest, evaluate, and raise only where the data says reasoning depth is the constraint.

## Testing your handling of redacted blocks

You cannot easily force a genuine redaction, but you can verify your code tolerates the block type by inserting a synthetic one into a real response and running your text-extraction path:

```python
from anthropic.types import RedactedThinkingBlock

response = chat(
    [{"role": "user", "content": "Write a one-paragraph guide to recursion."}],
    thinking=True,
)
response.content.insert(
    0, RedactedThinkingBlock(type="redacted_thinking", data="test")
)
print(extract_text(response))  # should print the answer, not crash
```

The synthetic `data` is fabricated — use it only for local handling tests, never send it back to the API.

## Key takeaways

- Extended thinking adds a visible reasoning phase before the answer, improving hard-task accuracy at token and latency cost.
- Enable it only after prompt optimization and evaluation show accuracy is still short — measure the gain.
- Responses gain a `thinking` block before the `text` block; extract answer text by type.
- Thinking blocks are signed: pass them back verbatim in history, never edited.
- `redacted_thinking` blocks are encrypted and opaque — preserve them in history and handle them without crashing.
- `budget_tokens` (minimum 1024) caps reasoning; `max_tokens` must exceed it by enough room for the answer.

---

**Previous:** [Lesson 42: Contextual Retrieval](../42-contextual-retrieval/README.md) · **Next:** [Lesson 44: Image Support](../44-image-support/README.md) · [Back to Module 12 index](../../README.md)
