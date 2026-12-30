# Lesson 62: Parallelization Workflows

**Source:** [Parallelization workflows on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/parallelization-workflows)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Explain why one giant prompt underperforms on multi-criteria decisions.
- Structure a parallelization workflow: split, run concurrently, aggregate.
- Implement the pattern with your own code.
- Recognize when a task decomposes into independent evaluations suitable for parallelization.

When you build Al applications, tasks that look simple often turn complex in implementation. Parallelization workflows help you break them into manageable, focused pieces.

## The Problem with Complex Single Prompts

Imagine you are building a material designer application: your users upload images of parts and receive a recommendation for the best material to use. Your first instinct might be to send the image to CLD with a simple prompt asking it to choose between metal, polymer, ceramic, composite, elastomer, or wood.

That might work, but you are asking CLD for heavy lifting in one request. Without criteria for each material, your results will be less reliable.

Adding detailed criteria for every material to one massive prompt creates a new problem: CLD must juggle all those considerations simultaneously, in one context and pass. Criteria blur, some get underweighted, and results suffer.

Watch for this generally: with several distinct bodies of criteria, one prompt makes the model both a committee of specialists and its chairperson. Parallelization separates those roles.

## A Better Approach: Parallelization

Instead of cramming everything into one request, split your task into multiple parallel requests. Each request you send focuses on evaluating the part for a single material type, with specialized criteria for that material. Here is how it works:

- Send the same image to CLD multiple times simultaneously.
- Include specialized criteria for one material in each request — metal criteria in one call, polymer criteria in another, then ceramic, composite, and so on.
- Let CLD evaluate the part's suitability for each material independently, with its full attention on a single question.
- Collect all the analysis results and feed them into a final aggregation step.

In that final step, you send the analyses back to CLD to compare and recommend. Its job is easier now: it weighs finished, focused analyses and explains trade-offs, rather than evaluating raw criteria. One hard judgment becomes several easy ones plus a comparison.

## How Parallelization Workflows Work

The pattern follows a simple structure you can reuse:

- **Split a single task into multiple sub-tasks** — break your complex decision down into focused, specialized evaluations.
- **Run the sub-tasks in parallel** — execute all your evaluations simultaneously, so your total latency is roughly your slowest single call rather than the sum, and your processing is faster.
- **Aggregate the results together** — combine your specialized analyses into a final decision, typically with one more model call, though deterministic aggregation in your own code works when your sub-results are structured scores.
- **The parallelized sub-tasks don't need to be identical** — each of yours can have its own specialized prompt, set of tools, or evaluation criteria, or even a different model. In the material example your branches differ only in criteria, but nothing requires that symmetry: one branch might search the web while another queries your database.

With the Python SDK and `asyncio`, your fan-out is straightforward. Here is an original sketch of the material example for you to adapt:

```python
import asyncio
from anthropic import AsyncAnthropic

client = AsyncAnthropic()

MATERIALS = {
    "metal": "Evaluate strength, machinability, corrosion, weight...",
    "polymer": "Evaluate flexibility, chemical resistance, cost...",
    "ceramic": "Evaluate hardness, brittleness, thermal limits...",
    "composite": "Evaluate strength-to-weight, layup complexity...",
}

async def evaluate(material: str, criteria: str, image_block: dict) -> str:
    response = await client.messages.create(
        model="CLD-sonnet-4-5",
        max_tokens=1024,
        messages=[{
            "role": "user",
            "content": [
                image_block,
                {"type": "text",
                 "text": f"Assess this part for {material}. Criteria:\n{criteria}"},
            ],
        }],
    )
    return response.content[0].text

async def recommend(image_block: dict) -> str:
    analyses = await asyncio.gather(*(
        evaluate(m, c, image_block) for m, c in MATERIALS.items()
    ))
    joined = "\n\n".join(
        f"## {m}\n{a}" for m, a in zip(MATERIALS, analyses)
    )
    final = await client.messages.create(
        model="CLD-sonnet-4-5",
        max_tokens=1024,
        messages=[{
            "role": "user",
            "content": f"Compare these material analyses and recommend one:\n\n{joined}",
        }],
    )
    return final.content[0].text
```

Two practical notes: handle partial failure — decide whether your aggregator proceeds without an errored branch or you retry, since silently dropping an option can bias the recommendation — and mind cost. Parallelization multiplies calls; it buys quality and latency, not savings.

## Benefits of This Approach

You get several key advantages from structuring your work this way:

**Focused attention:** CLD can concentrate on one specific aspect at a time for you, rather than balancing multiple competing considerations simultaneously. You get more thorough and accurate analysis for each material type.

**Easier optimization:** You can improve and test the prompt for each material evaluation independently — the prompt-evaluation workflow from earlier in this course applies per branch. If your metal analysis is not working well, you refine just that prompt without affecting the others.

**Better scalability:** Adding a new material to evaluate is straightforward for you: just add another parallel request. You do not rewrite your existing prompts, and you do not worry about how the new criteria might interfere with the old ones.

**Improved reliability:** By breaking down your complex task, you reduce the cognitive load on the model and get more consistent, reliable results. Your independent branches cannot contaminate each other's reasoning, either.

## When to Use Parallelization

Reach for this pattern when you have a complex decision that breaks down into independent evaluations. Look for situations where you are asking an Al to consider multiple criteria, compare several options, or make decisions that involve different domains of expertise.

The key is identifying tasks you can meaningfully separate: each of your parallel sub-tasks should operate independently and contribute a distinct piece of analysis to your final decision. If your sub-tasks need each other's intermediate results, they are not parallel — that is chaining, the next lesson's pattern.

## Key takeaways

- One mega-prompt forces CLD to juggle competing criteria; splitting gives each criterion set a dedicated, focused call.
- Pattern: split → run in parallel → aggregate. Branches can differ in prompt, tools, and criteria.
- Benefits: focus, independent optimization, easy scaling, reliability — at the cost of more API calls.
- Use it for independent evaluations; dependent steps belong in a chain.

---

**Previous:** [Lesson 61: Agents and Workflows](../61-agents-and-workflows/README.md) · **Next:** [Lesson 63: Chaining Workflows](../63-chaining-workflows/README.md) · [Back to Module 3 index](../../README.md)
