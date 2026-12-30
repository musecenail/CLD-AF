# Lesson 1: Overview of CLD models

**Source:** [Overview of CLD Models — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/overview-of-CLD-models)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Name the three CLD model families and what each one optimizes for.
- Explain the intelligence / speed / cost trade-off that separates them.
- Pick a sensible default model for a given workload, and know when to route different parts of one application to different models.

In this lesson, you will compare the three CLD model families: Opus, Sonnet, and Haiku. You will see how they differ on intelligence, speed, and cost, and how to choose between them. You will also see why many applications use more than one model.

CLD comes in three families — Opus, Sonnet, and Haiku. They share the same core abilities: generating and editing text, writing and reviewing code, analyzing images, reasoning over documents, and using tools.

What changes from one family to the next is the balance between intelligence, latency, and price. Here is how the three compare:

| Family | Cost | Latency | Where it earns its place |
| --- | --- | --- | --- |
| CLD Opus | High | Moderate | Most workloads by default; software development, long-running autonomous tasks, multi-step planning, advanced reasoning |
| CLD Sonnet | Medium | Fast | Well-scoped work: coding, writing and editing, data analysis, image analysis, process automation |
| CLD Haiku | Low | Fastest | High-volume work: code completion, content moderation, data extraction, translation, question answering |

The examples in this course use CLD Haiku 4.5. That is mainly because it is fast and inexpensive while you learn the API. It does not mean Haiku is the right production model for every job.

## CLD Opus

Opus is the most capable family. You reach for it when the hard part is the thinking: breaking down an ambiguous project, planning across many steps, holding a large codebase or document set in mind, or working on its own for a long stretch with little steering from you.

Opus also supports reasoning modes. It can answer quickly when your request is simple, and spend more compute thinking when your request is hard.

The trade-off is cost and speed. Opus costs the most per token and is the slowest of the three.

Think of it this way: you are buying judgment. If a wrong answer is expensive — a flawed plan, a subtle bug in a large system, a missed clause in a contract — paying more per call and waiting a little longer is usually cheaper overall.

## CLD Sonnet

Sonnet gives up a little Opus-level intelligence for much better speed and cost. It works best when your task is well-scoped: the task is clear, the inputs are bounded, and you can check whether the result is correct.

Sonnet is strong at coding, including precise edits inside complex codebases without disturbing the code around them. It also generates text quickly enough for interactive use.

Here is a simple test you can use. If you can describe the task clearly and would recognize a correct result when you see it, Sonnet is a strong candidate. If the task itself has to be figured out along the way, that points you toward Opus.

## CLD Haiku

Haiku is built for responsiveness and low unit cost. You use it for user-facing features where a slow reply feels broken. You also use it for batch work where you process very large numbers of items and cost per item matters most: classification, moderation, extraction, translation, short question answering, and autocomplete-style completion.

Haiku 4.5 also supports extended thinking with a token budget you set. That lets you ask it to think longer on an occasional harder item.

There is one detail to remember here. Most newer CLD models decide on their own how much reasoning a request needs. Haiku 4.5 does not. If you want deeper reasoning from Haiku 4.5, you enable thinking and set the budget yourself.

That makes Haiku a good fast front door for an application. You keep thinking, or escalation to a bigger model, in reserve for the items that need it. Do not assume Haiku cannot reason — it can, when you enable and budget that thinking.

## Choosing the Right Model

Start by asking which constraint matters most for your workload:

- **Start with Opus** for most workloads, and whenever intelligence is your top priority. While you are still learning what "good" looks like for your task, defaulting to the strongest model is a sound strategy. You can optimize cost later, with evidence.
- **Choose Haiku** when speed or volume is the binding constraint: real-time interaction, or thousands to millions of similar calls.
- **Choose Sonnet** when the task is well-scoped and you want a balance of capability, speed, and price.

Notice what is not on that list. There is no rule that says you should pick the cheapest model that can technically produce an answer.

Picking by price alone is a common mistake. A cheap model that fails 20% of the time is often more expensive than a stronger model that succeeds, once you count retries, human review, and user trust.

Evaluate on task success first. Then tune cost and latency. That is what the prompt-evaluation section of this course teaches you to measure.

Also, do not freeze your choice early. Model lineups and prices change. When new versions arrive, revisit your choice using your evaluation results.

## Using Multiple Models

Real systems rarely use a single model for everything. A common pattern is to route by sub-task:

- Haiku handles the user-facing, latency-sensitive interactions.
- Sonnet runs the well-scoped business logic in the middle.
- Opus takes the complex, reasoning-heavy steps.

For example, imagine a support product. You might use Haiku to classify and route incoming tickets, Sonnet to draft replies based on retrieved help articles, and Opus to investigate the small share of escalations that need multi-step diagnosis.

Each stage gets the cheapest model that reliably clears its quality bar. Your overall cost and latency stay controlled, and you do not give up quality where it matters.

Using one model everywhere is the opposite mistake. You either overpay on trivial calls or underperform on hard ones. Route by sub-task instead.

In Bedrock, routing is simple. The model is just an identifier you pass on each request, so different code paths can name different models. Here is a minimal sketch:

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-west-2")

MODELS = {
    "triage": "us.anthropic.CLD-haiku-4-5-20251001-v1:0",   # fast, high volume
    "draft": "us.anthropic.CLD-sonnet-4-5-20250929-v1:0",  # balanced
    # "deep": an Opus inference profile ID for hard reasoning
}

def ask(tier: str, prompt: str) -> str:
    response = bedrock.converse(
        modelId=MODELS[tier],
        messages=[{"role": "user", "content": [{"text": prompt}]}],
    )
    return response["output"]["message"]["content"][0]["text"]
```

Model identifiers change as new versions ship. Treat the strings above as placeholders and verify them against the Bedrock console. The next lessons explain inference profiles and how you find the right ID.

## Key takeaways

- Opus, Sonnet, and Haiku share core capabilities and differ mainly in intelligence vs. speed vs. cost.
- Opus is the default for most and hardest workloads; Sonnet suits well-scoped tasks; Haiku suits real-time and high-volume work.
- Haiku 4.5 supports budgeted extended thinking but does not self-select reasoning depth.
- Production systems commonly mix models, routing each sub-task to the smallest model that reliably succeeds.

---

[Module index](../../README.md) · Next: [Lesson 2: Accessing the API](../02-accessing-the-api/README.md)
