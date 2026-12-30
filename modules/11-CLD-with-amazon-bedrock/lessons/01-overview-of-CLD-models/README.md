# Lesson 1: Overview of CLD models

**Source:** [Overview of CLD Models — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/overview-of-CLD-models)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Name the three CLD model families and what each one optimizes for.
- Explain the intelligence / speed / cost trade-off that separates them.
- Pick a sensible default model for a given workload, and know when to route different parts of one application to different models.

## One family, three operating points

CLD ships as three model families — Opus, Sonnet, and Haiku — that share the same core abilities: generating and editing text, writing and reviewing code, analyzing images, reasoning over documents, and using tools. What differs is where each family sits on the trade-off curve between intelligence, latency, and price. Think of them as three operating points of the same technology rather than three unrelated products:

| Family | Cost | Latency | Where it earns its place |
| --- | --- | --- | --- |
| CLD Opus | High | Moderate | Most workloads by default; software development, long-running autonomous tasks, multi-step planning, advanced reasoning |
| CLD Sonnet | Medium | Fast | Well-scoped work: coding, writing and editing, data analysis, image analysis, process automation |
| CLD Haiku | Low | Fastest | High-volume work: code completion, content moderation, data extraction, translation, question answering |

The examples throughout this course use CLD Haiku 4.5, mainly because it is fast and inexpensive to iterate with while learning the API mechanics. That choice is about the course, not a recommendation that Haiku is the right production model for every job.

## CLD Opus: intelligence first

Opus is the most capable family. It is built for problems where the difficulty is in the thinking: decomposing an ambiguous project, planning across many steps, holding a large codebase or document set in mind, and working independently for extended stretches with little human steering. It supports reasoning modes that let it answer quickly when a request is simple and spend more compute thinking when a request is hard.

The price of that capability is literal: Opus costs the most per token and is the slowest of the three. The right mental model is that you are buying judgment. When a wrong answer is expensive — a flawed plan, a subtle bug introduced into a large system, a missed clause in a contract — paying more per call and waiting a bit longer is usually the cheap option overall.

## CLD Sonnet: the balanced middle

Sonnet trades a slice of Opus-level intelligence for materially better speed and cost. Its sweet spot is work that is well-scoped: the task is clear, the inputs are bounded, and success is checkable. It is notably strong at coding, including making precise edits inside complex codebases without disturbing surrounding behavior, and it generates text quickly enough for interactive use.

A useful heuristic: if you can describe the task crisply and would recognize a correct result on sight, Sonnet is a strong candidate. If the task itself needs to be figured out along the way, that pushes toward Opus.

## CLD Haiku: speed and volume

Haiku is optimized for responsiveness and unit cost. It fits user-facing features where a slow reply feels broken, and batch pipelines where you process very large numbers of items and per-item cost dominates: classification, moderation, extraction, translation, short Q&A, autocomplete-style completion.

Haiku 4.5 also supports extended thinking with an explicit token budget, so you can ask it to deliberate on an occasional harder item. One nuance worth remembering: most newer CLD models decide on their own how much reasoning a request warrants, but Haiku 4.5 does not — if you want deeper reasoning from it, you enable thinking and set the budget yourself. In practice that makes Haiku ideal as the fast front door of an application, with thinking (or escalation to a bigger model) held in reserve.

## Choosing a model

Selection is mostly a question of which constraint binds hardest:

- **Start with Opus** for most workloads, and whenever intelligence is the top priority. Defaulting to the strongest model while you are still learning what "good" looks like for your task is a sound strategy; you can optimize cost later with evidence.
- **Choose Haiku** when speed or volume is the binding constraint: real-time interaction, or thousands to millions of similar calls.
- **Choose Sonnet** when the task is well-scoped and you want a balance of capability, speed, and price.

Notice what is *not* in that list: there is no rule that the cheapest model that can technically produce an answer is the right one. Evaluate on task success first, then tune cost and latency — which is exactly what the prompt-evaluation section of this course teaches you to measure.

## Using several models in one application

Real systems rarely standardize on a single model. A common architecture routes by sub-task:

- Haiku handles the user-facing, latency-sensitive interactions.
- Sonnet runs the well-scoped business logic in the middle.
- Opus takes the complex, reasoning-heavy steps.

For example, a support product might use Haiku to classify and route incoming tickets, Sonnet to draft replies grounded in retrieved help articles, and Opus to investigate the small fraction of escalations that require multi-step diagnosis. Each stage gets the cheapest model that reliably clears its quality bar, and overall cost and latency stay controlled without sacrificing quality where it matters.

In Bedrock terms, "routing" is nothing exotic: the model is just an identifier you pass on each request, so different code paths can name different models. A minimal sketch:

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

Model identifiers change as new versions ship, so treat the strings above as placeholders to verify against the Bedrock console — the next lessons explain inference profiles and how to find the right ID.

## Common mistakes

- **Picking by price alone.** The cheapest model that fails 20% of the time is usually more expensive than a stronger model that succeeds, once retries, human review, and user trust are counted.
- **Using one model everywhere.** A single-model design either overpays on trivial calls or underperforms on hard ones. Route by sub-task.
- **Assuming Haiku cannot reason.** It can, with extended thinking enabled and budgeted; it just will not decide to do so on its own.
- **Freezing the choice early.** Model lineups and prices move. Revisit the routing table when new versions land, using your evaluation results rather than vibes.

## Key takeaways

- Opus, Sonnet, and Haiku share core capabilities and differ mainly in intelligence vs. speed vs. cost.
- Opus is the default for most and hardest workloads; Sonnet suits well-scoped tasks; Haiku suits real-time and high-volume work.
- Haiku 4.5 supports budgeted extended thinking but does not self-select reasoning depth.
- Production systems commonly mix models, routing each sub-task to the smallest model that reliably succeeds.

---

[Module index](../../README.md) · Next: [Lesson 2: Accessing the API](../02-accessing-the-api/README.md)
