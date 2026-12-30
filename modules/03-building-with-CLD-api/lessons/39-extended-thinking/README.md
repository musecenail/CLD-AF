# Extended Thinking

> **Source:** [Extended thinking on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/extended-thinking) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson: download `notebooks.zip` from the Downloads section at the end of the lesson, unzip it, and put `001_thinking.ipynb` in the same folder as your `.env` file. The notebook needs an older version of the Anthropic Python SDK — run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the notebook's kernel. In the notebook's last cell, type a prompt between the empty quotes, then follow this lesson's Implementation section to turn on extended thinking.

## Objectives

- Explain what extended thinking is: dedicated reasoning tokens before the final answer.
- Describe the changed response structure — thinking blocks plus text blocks — and handle both in code.
- Enable thinking via the API with a token budget, respecting the minimum budget and the `max_tokens` relationship.
- Explain thinking-block signatures and redacted thinking blocks, and what your code must do with each.
- Decide when thinking is worth its cost and latency, using evaluations rather than intuition.

Extended thinking is CLD's advanced reasoning feature that gives the model time to work through complex problems before generating a final response. Think of it as CLD's "scratch paper" — you can see the reasoning process that leads to the answer, which helps with transparency and often results in better quality responses.

By default, CLD composes its reply directly. For hard problems — multi-step mathematics, intricate debugging, planning under many constraints, careful analysis of a long document — that means the first token of the answer is committed before the problem has been fully worked through. Extended thinking gives CLD the scratch paper humans reach for: it explores approaches, checks intermediate results, and backtracks, and only then produces the final response.

## How Extended Thinking Works

When extended thinking is enabled, CLD's response changes from a simple text block to a structured response containing two parts. If you ask CLD to "Write a short guide on recursion," for example, the assistant message comes back with a thinking block first, then a text block with the guide itself:

```json
{
  "role": "assistant",
  "content": [
    {"type": "thinking", "thinking": "Let me work through this step by step...", "signature": "..."},
    {"type": "text", "text": "A Guide to Recursion ..."}
  ]
}
```

With thinking enabled, you get both the reasoning process and the final answer. The key benefits include:

- Better reasoning capabilities for complex tasks
- Increased accuracy on difficult problems
- Transparency into CLD's thought process — invaluable when you're debugging why a response went wrong

However, there are important trade-offs:

- Higher costs (you pay for thinking tokens, billed like output tokens — a generous budget on every request can multiply your spend)
- Increased latency (thinking takes time, and interactive features feel it)
- More complex response handling in your code

That last one is concrete: code that assumed `content[0].text` breaks. You need to iterate the blocks and branch on type — collect text blocks for display, and keep thinking blocks intact for the conversation history. With tool use, thinking blocks can also appear interleaved with tool calls; the same iterate-and-branch discipline applies.

## When to Use Extended Thinking

The decision is straightforward: use your prompt evaluations. Run your prompts without thinking first, and if the accuracy isn't meeting your requirements after you've already optimized your prompt, then consider enabling extended thinking. It's a tool for when standard prompting isn't quite getting you there.

The workflow from the prompt evaluation section applies directly:

1. Build the prompt as well as you can without thinking, and measure accuracy on your eval set.
2. If accuracy meets your requirements, stop — thinking would only add cost and latency.
3. If it falls short despite prompt optimization, enable thinking and re-measure. Keep it only if the accuracy gain justifies the price and delay for your use case.

This ordering matters because thinking is the most expensive lever in the toolbox. Prompt improvements are free at inference time; thinking charges you on every request forever. It's also not universally beneficial: for extraction, classification, and other well-specified tasks, extra deliberation adds variance and cost without adding correctness. Reserve it for genuinely hard reasoning — complex analysis, difficult code, multi-constraint planning — where working the problem through demonstrably changes outcomes.

## Response Structure and Security

Extended thinking responses include a special signature system for security. Each thinking block carries a signature, a cryptographic token computed over the thinking content.

The signature ensures you haven't modified the thinking text. This prevents developers from tampering with CLD's reasoning process, which could potentially lead the model in unsafe directions — fabricating or altering "reasoning" and feeding it back to steer the model would put words in its mouth in a way that could bypass safety behavior. The signature makes that tampering detectable when you send conversation history back in later turns.

The practical rules for your code:

- **Preserve thinking blocks verbatim** in message history, signature included. Don't trim, reformat, or summarize them.
- **Never synthesize** a thinking block of your own; it will fail verification.
- If you don't need multi-turn continuity of reasoning, you may drop thinking blocks from history entirely — but never modify and keep them.

## Redacted Thinking

Sometimes you'll receive a redacted thinking block instead of readable reasoning text. It arrives as `type: "redacted_thinking"` with an opaque `data` field.

This happens when CLD's thinking process gets flagged by internal safety systems. The redacted content contains the actual thinking in encrypted form, allowing you to pass the complete message back to CLD in future conversations without losing context.

Your response handling must treat redacted blocks as first-class: don't crash on the unfamiliar type, don't try to display the data, and preserve the block in history exactly as received. CLD can still use it for continuity even though you can't read it.

## Implementation

To enable extended thinking in your code, you need to add two parameters to your chat function:

```python
def chat(messages, system=None, temperature=1.0, stop_sequences=None,
         tools=None, thinking=False, thinking_budget=1024):
    ...
```

The thinking budget — `budget_tokens` in the request — sets the maximum tokens CLD can use for reasoning. The minimum `budget_tokens` value is 1024, and your `max_tokens` parameter must be greater than `budget_tokens`, since the budget is spent *within* the overall output allowance and room must remain for the actual answer.

Add the `thinking` parameter to your API request — an object with `type` set to `"enabled"` and a `budget_tokens` value — and raise `max_tokens` so it's greater than `budget_tokens`:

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
```

Then call your chat function with thinking enabled:

```python
response = chat(messages, thinking=True, thinking_budget=4096)

for block in response.content:
    if block.type == "thinking":
        print("[thinking]", block.thinking[:200], "...")
    elif block.type == "redacted_thinking":
        print("[thinking redacted]")
    elif block.type == "text":
        print(block.text)
```

The budget is a ceiling, not a target: CLD may reason for fewer tokens on easier problems. Raising the budget helps only when the model is actually being cut off mid-reasoning on hard ones — which you can measure via the usage fields and by inspecting whether the thinking ends abruptly.

## Testing Redacted Responses

For testing purposes, you can force CLD to return a redacted thinking block by sending a special trigger string. This helps ensure your application handles redacted responses gracefully without crashing. The trigger itself is a testing affordance documented in Anthropic's materials; what matters for your code is that the redacted shape is handled gracefully whenever it appears, so test that path before production traffic finds it for you.

Extended thinking is a powerful feature when you need CLD to tackle complex reasoning tasks, but use it judiciously given the cost and latency implications. Start with standard prompting, optimize thoroughly, then add thinking when you need that extra reasoning capability.

## Key takeaways

- Extended thinking gives CLD dedicated reasoning tokens before the answer: better hard-problem accuracy and transparency, at higher cost and latency.
- Responses become multi-block: thinking (or redacted thinking) blocks plus text blocks. Iterate and branch on block type.
- Thinking blocks carry cryptographic signatures; preserve them verbatim in history or drop them — never edit or fabricate them.
- Redacted thinking blocks contain encrypted reasoning flagged by safety systems; pass them back unchanged and never display them.
- Enable with `thinking: {"type": "enabled", "budget_tokens": N}` (minimum 1024) and set `max_tokens` above the budget.
- Decide with evaluations: optimize the prompt first, add thinking only when measured accuracy demands it.

---

**Previous:** [Lesson 38: A multi-index RAG pipeline](../38-a-multi-index-rag-pipeline/README.md) · **Next:** [Lesson 40: Image support](../40-image-support/README.md) · [Back to module overview](../../README.md)
