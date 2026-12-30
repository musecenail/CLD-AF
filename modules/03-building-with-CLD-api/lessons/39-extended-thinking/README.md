# Extended Thinking

> **Source:** [Extended thinking on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/extended-thinking) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson (`001_thinking.ipynb`); the lesson notes it needs an older Anthropic Python SDK (`anthropic<1`) with a kernel restart after installing.

## Objectives

- Explain what extended thinking is: dedicated reasoning tokens before the final answer.
- Describe the changed response structure — thinking blocks plus text blocks — and handle both in code.
- Enable thinking via the API with a token budget, respecting the minimum budget and the `max_tokens` relationship.
- Explain thinking-block signatures and redacted thinking blocks, and what your code must do with each.
- Decide when thinking is worth its cost and latency, using evaluations rather than intuition.

## Scratch paper for the model

By default, CLD composes its reply directly. For hard problems — multi-step mathematics, intricate debugging, planning under many constraints, careful analysis of a long document — answering immediately means the first token of the answer is committed before the problem has been fully worked through. Humans solve this with scratch paper: work the problem privately, then present the result.

**Extended thinking** gives CLD that scratch paper. When enabled, CLD first generates internal reasoning — exploring approaches, checking intermediate results, backtracking — and only then produces the final response. The reasoning is returned to you as part of the response, which buys three things: stronger reasoning on complex tasks, higher accuracy where the extra deliberation matters, and transparency into how the answer was reached, which is invaluable when debugging why a response went wrong.

The trade-offs are equally concrete:

- **Cost.** Thinking tokens are billed like output tokens. A generous budget on every request can multiply your spend.
- **Latency.** Reasoning takes wall-clock time before (and while) the answer streams. Interactive features feel this.
- **Response-handling complexity.** Your code must now deal with a structured, multi-block response instead of a single text block, including block types you must preserve verbatim.

## Response structure

With thinking enabled, the assistant message contains a sequence of content blocks. Typically a `thinking` block comes first, holding the reasoning text, followed by a `text` block with the final answer:

```json
{
  "role": "assistant",
  "content": [
    {"type": "thinking", "thinking": "Let me work through this step by step...", "signature": "..."},
    {"type": "text", "text": "Here is the final answer..."}
  ]
}
```

Code that assumed `content[0].text` breaks. Iterate the blocks and branch on type: collect text blocks for display, and keep thinking blocks intact for the conversation history (below). With tool use, thinking blocks can also appear interleaved with tool calls; the same iterate-and-branch discipline applies.

## Signatures: thinking you cannot edit

Each thinking block carries a **signature**: a cryptographic token computed over the thinking content. Its purpose is integrity. When you send conversation history back to the API in later turns, CLD can verify that the thinking blocks are exactly what it originally produced. Without this, a developer could fabricate or alter "reasoning" and feed it back to steer the model — putting words in its mouth in a way that could bypass safety behaviour. The signature makes that tampering detectable.

The practical rules for your code:

- **Preserve thinking blocks verbatim** in message history, signature included. Do not trim, reformat, or summarize them.
- **Never synthesize** a thinking block of your own; it will fail verification.
- If you do not need multi-turn continuity of reasoning, you may drop thinking blocks from history entirely — but never modify and keep them.

## Redacted thinking

Occasionally, instead of a readable thinking block you receive a **redacted thinking block** (`type: "redacted_thinking"` with an opaque `data` field). This happens when internal safety systems flag the reasoning content. The actual thinking is present in encrypted form, so you can — and should — pass the block back unchanged in subsequent turns; CLD can still use it for continuity even though you cannot read it.

Your response handling must therefore treat redacted blocks as first-class: don't crash on the unfamiliar type, don't try to display the data, and preserve the block in history exactly as received. The lesson's notebook includes a way to force a redacted block with a special trigger string, precisely so you can test this path before production traffic finds it for you. (The trigger itself is a testing affordance documented in Anthropic's materials; what matters for your code is that the redacted shape is handled gracefully whenever it appears.)

## Enabling thinking in the API

Two request parameters control the feature: a `thinking` object that switches it on with a token budget, and a `max_tokens` that must exceed that budget, since the budget is spent *within* the overall output allowance and room must remain for the actual answer.

- `thinking: {"type": "enabled", "budget_tokens": N}` — N is the maximum tokens CLD may spend reasoning. The minimum budget is **1024** tokens.
- `max_tokens` must be **greater than** `budget_tokens`. A common pattern is budget plus a margin for the visible reply.

Wired into the course's `chat` helper, it looks like this:

```python
def chat(messages, system=None, temperature=1.0, stop_sequences=None,
         tools=None, thinking=False, thinking_budget=1024):
    params = {
        "model": MODEL,
        "max_tokens": 1000,
        "messages": messages,
        "temperature": temperature,
    }
    if system:
        params["system"] = system
    if stop_sequences:
        params["stop_sequences"] = stop_sequences
    if tools:
        params["tools"] = tools
    if thinking:
        # Reasoning is spent inside max_tokens; leave room for the answer.
        params["max_tokens"] = thinking_budget + 1000
        params["thinking"] = {
            "type": "enabled",
            "budget_tokens": thinking_budget,
        }
    return client.messages.create(**params)

response = chat(messages, thinking=True, thinking_budget=4096)

for block in response.content:
    if block.type == "thinking":
        print("[thinking]", block.thinking[:200], "...")
    elif block.type == "redacted_thinking":
        print("[thinking redacted]")
    elif block.type == "text":
        print(block.text)
```

The budget is a ceiling, not a target: CLD may reason for fewer tokens on easier problems. Raising the budget helps only when the model is actually being cut off mid-reasoning on hard ones — which is measurable, via the usage fields and by inspecting whether thinking ends abruptly.

## When to turn it on

The lesson's guidance is deliberately empirical: **let your evaluations decide**. The workflow from Section 2 applies directly:

1. Build the prompt as well as you can without thinking, and measure accuracy on your eval set.
2. If accuracy meets requirements, stop — thinking would only add cost and latency.
3. If it falls short despite prompt optimization, enable thinking and re-measure. Keep it only if the accuracy gain justifies the price and delay for your use case.

This ordering matters because thinking is the most expensive lever in the toolbox. Prompt improvements are free at inference time; thinking charges you on every request forever. It is also not universally beneficial: for extraction, classification, and other well-specified tasks, extra deliberation adds variance and cost without adding correctness. Reserve it for genuinely hard reasoning — complex analysis, difficult code, multi-constraint planning — where working the problem through demonstrably changes outcomes.

## Key takeaways

- Extended thinking gives CLD dedicated reasoning tokens before the answer: better hard-problem accuracy and transparency, at higher cost and latency.
- Responses become multi-block: thinking (or redacted thinking) blocks plus text blocks. Iterate and branch on block type.
- Thinking blocks carry cryptographic signatures; preserve them verbatim in history or drop them — never edit or fabricate them.
- Redacted thinking blocks contain encrypted reasoning flagged by safety systems; pass them back unchanged and never display them.
- Enable with `thinking: {"type": "enabled", "budget_tokens": N}` (minimum 1024) and set `max_tokens` above the budget.
- Decide with evaluations: optimize the prompt first, add thinking only when measured accuracy demands it.

---

**Previous:** [Lesson 38: A multi-index RAG pipeline](../38-a-multi-index-rag-pipeline/README.md) · **Next:** [Lesson 40: Image support](../40-image-support/README.md) · [Back to module overview](../../README.md)
