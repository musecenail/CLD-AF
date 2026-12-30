# Lesson 61: Parallelization Workflows

> **Source:** [Parallelization workflows on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/parallelization-workflows), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain why one giant request often underperforms several focused ones.
- Describe the split–run–aggregate structure of parallelization.
- Design specialized sub-task prompts and an aggregator step.
- Identify tasks that suit this pattern and its main benefits and costs.

## The problem with one complex request

Imagine a material-designer application: a user uploads an image of a part, and the app recommends which material family to manufacture it from — metal, polymer, ceramic, composite, elastomer, or wood. The naive implementation sends the image with a prompt asking CLD to choose. That might work, but it asks for a great deal of unguided analysis in one shot.

The natural improvement — expanding the prompt with detailed evaluation criteria for every material — creates a different problem. The prompt balloons: pages of criteria for six materials, all of which CLD must hold in mind simultaneously while also examining the image and comparing trade-offs. Attention dilutes across competing considerations, and the analysis of each option gets shallower than it should be. The failure mode is not lack of capability; it is lack of focus.

## The parallelization pattern

Split the task into independent, specialized sub-tasks; run them concurrently; aggregate the results in a final step.

Applied to the material designer:

1. **Split.** Create one sub-task per material family. Each receives the same image but a prompt specialized for its material — the strength, temperature, weight, cost, and manufacturing criteria that matter for metal are not the ones that matter for ceramic, and each prompt carries only its own.
2. **Run in parallel.** Fire the sub-task requests concurrently. Each CLD call gives its full attention to one analysis.
3. **Aggregate.** Send the collected analyses to a final CLD call whose job is comparison and recommendation. It no longer analyzes from scratch; it weighs finished evaluations against each other and picks the most promising option, explaining the trade-offs.

The crucial insight is that the parallel branches need not be identical. They can differ in prompt, in tools available, even in approach — one branch might consult a database while another reasons from the image alone. Parallelization is a shape, not a requirement that branches be clones. (Running the *same* prompt several times and voting is a related variant, useful for reliability, but the specialized-branch form is the one this lesson develops.)

A sketch of the orchestration:

```python
async def recommend_material(image):
    analyses = await asyncio.gather(*[
        evaluate_material(image, material, criteria[material])
        for material in MATERIALS
    ])
    return await aggregate(image, analyses)
```

Your code owns the fan-out and fan-in; CLD owns each analysis and the final judgment.

## Why it works

- **Focused attention.** Each call considers one option deeply instead of six shallowly. Specialized criteria stop competing with each other inside a single context.
- **Independent optimization.** You can evaluate and improve the metal prompt without touching the ceramic one, and measure each branch's quality separately — the prompt-evaluation discipline from earlier in the course applies per branch.
- **Scalability of scope.** Adding a seventh material is adding a branch, not enlarging an already unwieldy prompt. Removing one is equally clean.
- **Latency.** Branches run concurrently, so wall-clock time is roughly the slowest branch plus aggregation, not the sum of all branches — often faster than a sequential design despite making more calls.

## Costs and cautions

Parallelization trades tokens for quality and speed: six analyses plus an aggregator cost more than one big call. Decide with evaluations whether the quality gain justifies it for your task. Also design the aggregator carefully — it can only compare what the branches give it, so branch outputs should follow a common structure (verdict, strengths, weaknesses, key numbers) that makes comparison mechanical rather than interpretive. Finally, handle partial failure: if one branch errors or times out, the aggregator should know an option is missing rather than silently recommending among the survivors as if the field were complete.

## When to reach for it

Look for tasks where CLD must consider multiple options, perform several distinct analyses, or cover different aspects of one problem at once: evaluating candidates against criteria, reviewing a document for security, performance, and clarity, generating options from several angles before choosing. The signal is independence — if the sub-problems do not need each other's answers, they can run in parallel. If they do depend on each other, you want chaining instead, which is the next lesson.

## Key takeaways

- One giant prompt dilutes attention; specialized parallel branches each get full focus.
- The pattern is split, run concurrently, aggregate — branches may differ in prompt, tools, and approach.
- Benefits: focus, per-branch optimization, easy scaling, lower latency. Costs: more tokens, aggregator design, partial-failure handling.
- Use it when sub-problems are independent; use chaining when they depend on each other.

## A note on branch inputs

Each branch receives the same image in this example, which means the image tokens are paid for in every parallel call. That is often the right trade — focus is what you are buying — but it is worth measuring. If branches can work from a shared textual description produced once upstream, costs drop, at the risk of the description omitting details a branch would have caught. Prompt caching can also soften repeated-input costs when the shared prefix is large. Treat these as optimization decisions to make with evaluation data, not assumptions to bake in before measuring quality.

---

[← Previous: Agents and workflows](../60-agents-and-workflows/README.md) · [Module index](../../README.md) · [Next: Chaining workflows →](../62-chaining-workflows/README.md)
