# Lesson 42: Extended thinking

**Source:** [Extended thinking — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/extended-thinking)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Explain what extended thinking adds to a response and when it is worth its cost.
- Distinguish adaptive thinking (current models) from manual token budgets (CLD 4.5 and earlier).
- Enable thinking through Bedrock's Converse API and parse reasoning content.
- Handle signatures and redacted thinking correctly in multi-turn conversations.

## Reasoning before answering

Extended thinking gives CLD a dedicated phase to work through a problem before producing its final answer — an internal monologue in which it decomposes the task, considers approaches, checks intermediate results, and only then writes the response. For multi-step analysis, hard coding problems, and questions where the first plausible answer is often wrong, that deliberation measurably improves accuracy.

With thinking enabled, a response contains two kinds of content instead of one:

- **Reasoning content** — a summary of how CLD approached the problem: what it broke down, what it weighed, how it reached its conclusion.
- **Text content** — the final answer itself.

The reasoning summary is genuinely useful beyond the accuracy gain. When a complex task goes wrong, reading how CLD framed the problem usually tells you whether the failure was missing information, a misread instruction, or a reasoning slip — three different fixes that look identical if you only see the final answer.

## The trade-offs

Thinking is not free, in either sense:

- **Accuracy** improves on complex tasks — the reason to use it.
- **Cost** rises because thinking tokens are billed like output tokens, and a hard problem can spend many thousands of them.
- **Latency** rises because deliberation takes wall-clock time before the answer starts.

The decision rule is the same discipline the evaluation section taught: measure first. Optimize the prompt, run your evaluations, and only reach for extended thinking when accuracy is still short of what the task needs. If you cannot state the accuracy you require, you cannot tell whether thinking earns its cost — you are buying capability on vibes. Decide what good looks like, then let the eval judge.

## Adaptive vs. manual thinking, by model generation

How you configure thinking depends on the model:

**Current models (CLD Opus 5, CLD Sonnet 5, and the 4.7+ generation)** use **adaptive thinking**, on by default: CLD decides per request how much reasoning the problem warrants. Simple questions return quickly with little deliberation; hard ones get more. There is no token budget to manage. Two controls matter:

- `display: "summarized"` — these models omit reasoning text unless asked; set this to receive the summary.
- The **`effort`** parameter — soft guidance on how much thinking to allocate, replacing the old manual budget as the tuning knob.

**CLD 4.5 models (Haiku 4.5, Sonnet 4.5, Opus 4.5) and earlier** do not support adaptive thinking. On them you enable thinking manually with a token budget: `{"type": "enabled", "budget_tokens": N}`, minimum 1024. Since this course's examples run on Haiku 4.5, the manual form is what the course code uses. Note the migration direction: manual budgets are deprecated on Opus 4.6 / Sonnet 4.6 and rejected with a 400 error on Opus 4.7 and later, including Opus 5 and Sonnet 5. New code targeting current models should use adaptive thinking with effort; manual budgets are legacy configuration for the 4.5 generation.

## Implementation on Bedrock

With the Converse API, thinking settings travel in `additionalModelRequestFields`, since they are model-specific rather than part of the uniform Converse schema. My version of the course's chat helper, extended with a thinking switch:

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

def chat(messages, model_id, thinking=False, thinking_budget=2048,
         max_tokens=4096):
    params = {
        "modelId": model_id,
        "messages": messages,
        "inferenceConfig": {"maxTokens": max_tokens, "temperature": 1.0},
    }
    if thinking:
        # CLD 4.5 generation: manual budget.
        # Current models: {"type": "adaptive", "display": "summarized"}
        params["additionalModelRequestFields"] = {
            "thinking": {"type": "enabled",
                         "budget_tokens": thinking_budget}
        }
    response = bedrock.converse(**params)
    return response["output"]["message"]["content"]

parts = chat(
    [{"role": "user", "content": [{"text": "Write a short guide on recursion."}]}],
    model_id="anthropic.CLD-haiku-4-5-20251001-v1:0",
    thinking=True,
)
for part in parts:
    if "reasoningContent" in part:
        print("THINKING:", part["reasoningContent"]["reasoningText"]["text"])
    if "text" in part:
        print("ANSWER:", part["text"])
```

The parsing change is the part that bites: code written for plain responses often assumes `content[0]` is the text. With thinking on, the first part is reasoning. Iterate the parts and dispatch on their type, as above, rather than indexing blindly. Also size `max_tokens` to cover thinking plus answer — the budget is spent inside the same output allowance.

## Signatures and redacted thinking

Two details of reasoning content matter for multi-turn work:

**Signatures.** Reasoning text carries a cryptographic signature. If you pass CLD's previous reasoning back in a follow-up turn — which you should, so it keeps its train of thought, especially around tool use — the signature proves the thinking was not edited in between. Treat reasoning blocks as opaque: store them and return them verbatim. Rewriting, truncating, or "cleaning up" thinking text invalidates the signature and the request.

**Redacted content.** Occasionally safety systems flag the thinking itself. Instead of readable reasoning you receive a `redactedContent` field: encrypted bytes you cannot read but can pass back in later turns exactly like normal reasoning, preserving continuity. Your parser must handle both shapes — readable reasoning text with a signature, and redacted content — without crashing on either. The lesson notes a special test string exists that forces redacted output so you can verify your handling; use it in tests rather than discovering the case in production.

## Practice: watch adaptive thinking decide

The lesson's exercise: on a model that supports adaptive thinking, configure `{"type": "adaptive", "display": "summarized"}` (on Haiku 4.5, keep the manual budget) and send two requests through the identical configuration — a quick factual question whose answer you know, and a genuinely hard multi-step problem from your own work. Then check four things:

1. **Thinking engaged** — each response carries reasoning content plus text (or redacted content, which also proves thinking ran).
2. **The reasoning is real** — it works on your question rather than restating it; this is the transparency you will debug with later.
3. **Allocation differs** — the simple question returns fast with little reasoning; the hard one deliberates noticeably more. That contrast is adaptive thinking earning its name.
4. **Cost is justified** — compare the hard answer against a no-thinking run. Seeing reasoning text appear proves nothing; your evaluations decide whether the setting stays.

The habit to keep: whenever you enable thinking on a new task, read the reasoning on a few representative requests and re-run evals before committing to it.

## Key takeaways

- Extended thinking adds a reasoning phase before the answer: better accuracy on complex tasks, paid for in tokens and latency.
- Current models use adaptive thinking (on by default, `display: "summarized"` to see it, `effort` to guide it); CLD 4.5 and earlier use manual `budget_tokens` (min 1024), which newer models reject.
- On Bedrock Converse, thinking config goes in `additionalModelRequestFields`; parse response parts by type, never by index.
- Reasoning blocks are signed and must be passed back verbatim; redacted content is encrypted but equally pass-back-able.
- Enable thinking based on evaluation results, not by default on every task.

---

[← Previous: Lesson 41 — Contextual retrieval](../41-contextual-retrieval/README.md) · [Module index](../../README.md) · [Next: Lesson 43 — Image support →](../43-image-support/README.md)
