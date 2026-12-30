# Lesson 62: Parallelization Workflows

**Source:** [Parallelization workflows on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/parallelization-workflows)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Explain why one giant prompt underperforms on multi-criteria decisions.
- Structure a parallelization workflow: split, run concurrently, aggregate.
- Implement the pattern with your own code.
- Recognize when a task decomposes into independent evaluations suitable for parallelization.

## The problem with complex single prompts

Consider a material-designer application: a user uploads an image of a part, and the app recommends which material to make it from — metal, polymer, ceramic, composite, elastomer, or wood. The naive implementation sends the image with a prompt asking CLD to pick one.

That might work after a fashion, but you are asking for a lot of heavy lifting in a single request, with no explicit criteria for what makes each material appropriate. The obvious fix — stuff detailed criteria for every material into one massive prompt — creates a different problem: CLD must juggle all of those considerations simultaneously, in one context, in one pass. Criteria blur together, some get underweighted, and the result is less reliable than the effort suggests.

This failure mode is general. Whenever a decision involves several distinct bodies of criteria, a single prompt forces the model to be a committee of specialists and the chairperson at the same time. Parallelization separates those roles.

## The parallelization approach

Instead of one overloaded request, split the task into multiple parallel requests, each focused on a single slice with its own specialized criteria:

1. Send the same input (here, the part image) to CLD several times **simultaneously**.
2. Each request carries specialized criteria for one option — metal criteria in one call, polymer criteria in another, ceramic, composite, and so on.
3. CLD evaluates suitability for that one material independently, with its full attention on a single question.
4. **Aggregate**: collect all the individual analyses and send them to a final CLD call that compares them and makes the overall recommendation.

The aggregator's job is much easier than the original problem. It no longer evaluates raw criteria; it weighs finished, focused analyses against each other and explains the trade-offs. You have turned one hard judgment into several easy ones plus a comparison.

## Structure of the pattern

Generalized, parallelization workflows have four elements:

- **Split** a single task into multiple sub-tasks — focused, specialized evaluations.
- **Run** the sub-tasks in parallel, so total latency is roughly the slowest single call rather than the sum.
- **Aggregate** the results into a final decision, typically with one more model call (though deterministic aggregation in code works when the sub-results are structured scores).
- **Sub-tasks need not be identical.** Each can have its own prompt, criteria, tools, or even model. In the material example they differ only in criteria, but nothing requires that symmetry — one branch might search the web while another queries a database.

## Implementing it

With the Python SDK and `asyncio`, the fan-out is straightforward. This is an original sketch of the material example:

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

Two practical notes. First, handle partial failure: if one branch errors, decide whether the aggregator proceeds with the rest or the whole request retries — silently dropping an option can bias the recommendation. Second, mind cost: parallelization multiplies calls. It buys quality and latency, not savings, so reserve it for decisions where the quality difference matters.

## Benefits

- **Focused attention.** Each call concentrates on one aspect instead of balancing competing considerations, producing more thorough analysis per option.
- **Easier optimization.** Each sub-prompt can be evaluated and improved independently — the prompt-evaluation workflow from earlier in this course applies per branch. A weak metal analysis is fixed in the metal prompt without touching the others.
- **Scalability.** Adding a new material is adding one more parallel request. No existing prompt is rewritten, and new criteria cannot interfere with old ones.
- **Reliability.** Lower cognitive load per call means more consistent results, and independent branches cannot contaminate each other's reasoning.

## When to use it

Reach for parallelization when a complex decision decomposes into **independent** evaluations: multiple criteria sets, several options to compare, or distinct domains of expertise. The independence is the key requirement — each sub-task must be able to operate on its own and contribute a distinct piece of analysis to the final decision. If sub-tasks need each other's intermediate results, they are not parallel; that is chaining, the next lesson's pattern.

## Key takeaways

- One mega-prompt forces CLD to juggle competing criteria; splitting gives each criterion set a dedicated, focused call.
- Pattern: split → run in parallel → aggregate. Branches can differ in prompt, tools, and criteria.
- Benefits: focus, independent optimization, easy scaling, reliability — at the cost of more API calls.
- Use it for independent evaluations; dependent steps belong in a chain.

---

**Previous:** [Lesson 61: Agents and Workflows](../61-agents-and-workflows/README.md) · **Next:** [Lesson 63: Chaining Workflows](../63-chaining-workflows/README.md) · [Back to Module 3 index](../../README.md)
