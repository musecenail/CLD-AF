# Lesson 42: Extended thinking

**Source:** [Extended thinking — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/extended-thinking)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Explain what extended thinking adds to a response and when it is worth its cost.
- Distinguish adaptive thinking (current models) from manual token budgets (CLD 4.5 and earlier).
- Enable thinking through Bedrock's Converse API and parse reasoning content.
- Handle signatures and redacted thinking correctly in multi-turn conversations.

Extended thinking gives CLD time to reason through a complex problem before generating your final response — an internal monologue you can inspect step by step. For multi-step analysis and hard coding problems, that deliberation measurably improves accuracy.

## How Extended Thinking Works

When you enable extended thinking, CLD's response includes two parts instead of one:

- **Reasoning Content Part** — CLD's internal thinking process
- **Text Part** — the final response you actually wanted

Your reasoning content summarizes how CLD breaks down your problem and reaches its answer. That transparency helps you debug: when a task goes wrong, it usually shows whether you are missing information, CLD misread your instruction, or it made a reasoning slip — three different fixes that look identical from the final answer alone.

## Trade-offs to Consider

You get clear benefits, and you pay clear costs:

- **Better accuracy** on complex tasks
- **Higher cost** — you pay for all thinking tokens, billed like output tokens, and a hard problem can spend many thousands of them
- **Increased latency** — thinking takes wall-clock time before your answer starts

Your decision point is simple: use your evaluations. Optimize your prompt, run your evals, and only consider thinking when accuracy still falls short. If you cannot state the accuracy you require, you cannot tell whether it earns its cost. Decide what good looks like, then let your eval judge.

## The Signature System

You will notice a cryptographic signature attached to your reasoning content. It ensures you cannot modify the thinking text: when you include previous reasoning in a follow-up — which you should, especially around tool use — the signature verifies it was not tampered with. Treat reasoning blocks as opaque, store them, and pass them back verbatim; editing or truncating invalidates the signature.

## Redacted Content

Sometimes safety systems flag CLD's thinking, and you receive a `redactedContent` field instead of readable text. It is encrypted, so you cannot read it, but it still works: pass it back in future conversations like normal reasoning and you lose no context. Your parser must handle both shapes without crashing.

## Implementation

On current CLD models, such as CLD Opus 5 and CLD Sonnet 5, thinking runs as **adaptive thinking** and is on by default: CLD decides how much reasoning each of your requests needs, with no token budget for you to manage. These models omit the reasoning text unless you ask for it, so set `display` to `summarized` to see it:

```python
additional_model_fields["thinking"] = {
    "type": "adaptive",
    "display": "summarized",
}
```

Your simple questions then come back quickly while harder ones get more reasoning. To guide allocation, combine adaptive thinking with the `effort` parameter — soft guidance that replaces the manual budget.

Note that manual configuration is being phased out: `thinking.type: "enabled"` with `budget_tokens` is deprecated on CLD Opus 4.6 and Sonnet 4.6, and Opus 4.7 and later, including Opus 5 and Sonnet 5, reject it with a 400 error. Use `"adaptive"` with `effort` instead.

### Models without adaptive thinking

The CLD 4.5 models (CLD Haiku 4.5, CLD Sonnet 4.5, and CLD Opus 4.5) and earlier do not support adaptive thinking. Since this course runs on Haiku 4.5, its code uses the manual form: you enable thinking with a token budget:

```python
additional_model_fields["thinking"] = {
    "type": "enabled",
    "budget_tokens": thinking_budget,  # minimum 1024
}
```

Your `thinking_budget` (minimum 1024) caps reasoning tokens; use evaluations to size it.

On Bedrock, thinking settings travel in `additionalModelRequestFields`, because they are model-specific rather than part of the uniform Converse schema. Here is a chat helper with a thinking switch, calling Converse through boto3:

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
        # CLD 4.5: manual budget. Current models: adaptive, above.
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

Watch your parsing: with thinking on, your first part is reasoning, not text, so delete any `content[0]["text"]` assumption and iterate parts by type. Size `max_tokens` for thinking plus answer.

## Testing Your Implementation

Test both shapes your code will meet: normal reasoning content and redacted content. A special test string exists that forces CLD to return redacted content, so use it to verify your handling rather than discovering that case in production.

Keep your decision data-driven: evaluate, optimize prompts, and only then add thinking if you need the accuracy.

## Practice: run adaptive thinking yourself

Watch adaptive thinking decide for yourself. Haiku 4.5 does not support it, so on Haiku keep the manual budget; on a supporting model, swap in the adaptive setting above. Then send two requests through that configuration: a quick factual question you know the answer to, and a genuinely hard multi-step problem from your own work (with manual `budget_tokens` if your model lacks adaptive).

### Check what the thinking did

Setting the flag only proves your request was accepted. Check what the thinking actually did:

1. **Confirm thinking engaged** — reasoning plus text, not text alone (or `redactedContent`, which also proves it ran).
2. **Read the reasoning** — it should genuinely work on your question, not restate it.
3. **Compare requests** — the simple one returns fast with little reasoning; the hard one deliberates more. That is adaptive allocation.
4. **Weigh the cost** — compare against a no-thinking run; your evaluations, not the sight of reasoning text, judge whether it is better.

Keep this habit: whenever you enable extended thinking on a new task, read the reasoning on a few representative requests and re-run your evaluations before deciding the setting stays.

## Key takeaways

- Extended thinking adds a reasoning phase before the answer: better accuracy on complex tasks, paid for in tokens and latency.
- Current models use adaptive thinking (on by default, `display: "summarized"` to see it, `effort` to guide it); CLD 4.5 and earlier use manual `budget_tokens` (min 1024), which newer models reject.
- On Bedrock Converse, thinking config goes in `additionalModelRequestFields`; parse response parts by type, never by index.
- Reasoning blocks are signed and must be passed back verbatim; redacted content is encrypted but equally pass-back-able.
- Enable thinking based on evaluation results, not by default on every task.

---

[← Previous: Lesson 41 — Contextual retrieval](../41-contextual-retrieval/README.md) · [Module index](../../README.md) · [Next: Lesson 43 — Image support →](../43-image-support/README.md)
