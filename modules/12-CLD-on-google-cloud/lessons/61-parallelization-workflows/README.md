# Lesson 61: Parallelization Workflows

> **Source:** [Parallelization workflows on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/parallelization-workflows), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain why one giant request often underperforms several focused ones.
- Describe the split–run–aggregate structure of parallelization.
- Design specialized sub-task prompts and an aggregator step.
- Identify tasks that suit this pattern and its main benefits and costs.

When you build Al applications, you will often meet tasks that look straightforward until you try to handle everything in a single request. Let's explore a workflow pattern that helps you break complex tasks down and get better results from CLD.

## The Problem with Complex Single Requests

Imagine you are building a material designer application. Users upload an image of a part, and the app recommends the best material family to manufacture it from. Your first instinct might be to send the image to CLD with a simple prompt asking it to choose between metal, polymer, ceramic, composite, elastomer, or wood.

That basic approach might work, but you are asking CLD to do a lot of analysis without proper guidance. A natural improvement is to expand the prompt with detailed evaluation criteria for each material type.

That creates a new problem: an enormous prompt — pages of criteria for six materials — that can confuse CLD, which must juggle multiple analyses while examining the image and comparing trade-offs. Each option gets shallower analysis than it should. The failure is not capability; it is focus.

## A Better Approach: Parallelization

Instead of cramming everything into one request, split the task into multiple specialized requests that run in parallel.

Send the same image to CLD multiple times, each time with a different specialized prompt. Every request focuses on evaluating the part for just one material type:

- One request analyzes suitability for metal
- Another evaluates polymer options
- A third considers ceramic materials
- And so on for each material type

Each prompt can be highly specialized for its material, carrying only the criteria that matter for it — strength requirements, temperature resistance, weight, cost, or manufacturing constraints. The criteria that matter for metal are not the ones that matter for ceramic, and no single call has to hold all of them in mind. Each CLD call gives its full attention to one analysis.

## Aggregating the Results

Once you have all the individual analysis results, make a final request to CLD that acts as an aggregator. That request takes the specialized analyses and asks CLD to compare them and make a final recommendation, explaining the trade-offs.

Now CLD does not need to compare materials from scratch. It can focus on evaluating the finished analysis results and identifying the most promising option based on the detailed evaluations you have already gathered.

Design the aggregator carefully: branch outputs should share a structure — verdict, strengths, weaknesses, key numbers — so comparison is mechanical. Handle partial failure too; if a branch errors, the aggregator should know an option is missing.

## The Parallelization Pattern

This approach follows a general pattern, the parallelization workflow:

1. **Split** a single complex task into multiple specialized sub-tasks.
2. **Run** the sub-tasks in parallel, simultaneously.
3. **Aggregate** the results together in a final step.

The key insight is that the parallel sub-tasks do not need to be identical. Each can have a specialized prompt, different tools, or a unique approach tailored to its purpose — one branch might consult a database while another reasons from the image alone. Parallelization is a shape, not a requirement that branches be clones. Running the *same* prompt several times and voting is a related variant, useful for reliability, but the specialized-branch form is the one this lesson develops.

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

## Benefits of Parallelization

This workflow pattern offers several advantages:

- **Focused attention** — CLD can concentrate on one specific analysis at a time instead of juggling multiple complex considerations. Specialized criteria stop competing with each other inside a single context.
- **Easier optimization** — you can improve and test the prompt for each sub-task independently, and measure each branch's quality separately. The prompt-evaluation discipline from earlier in the course applies per branch.
- **Better scalability** — adding new material types or criteria does not complicate the existing sub-tasks. A seventh material is a new branch, not a bigger unwieldy prompt, and removing one is equally clean.
- **Faster execution** — since the sub-tasks run in parallel, total time is roughly the slowest branch plus aggregation, often less than a sequential approach despite making more calls.

The trade-off is cost. Parallelization spends tokens for quality and speed: six analyses plus an aggregator cost more than one big call. Use evaluations to decide whether the quality gain justifies it for your task.

Note the input cost: each branch receives the same image, so its tokens are paid per call — often the right trade for focus. A shared upstream description or prompt caching could cut that cost; decide with evaluation data, not assumptions.

## When to Use This Pattern

Parallelization works well when a complex task can be broken into independent sub-problems. Look for situations where you are asking CLD to consider multiple options, perform several types of analysis, or handle different aspects of the same problem simultaneously: evaluating candidates against criteria, reviewing a document for security, performance, and clarity, or generating options from several angles before choosing.

The pattern is especially useful when each sub-task benefits from specialized prompting, or when you want thorough coverage of different possibilities without overwhelming the model with too much complexity at once. The signal is independence. If the sub-problems do not need each other's answers, they can run in parallel. If they do depend on each other, you want chaining instead, which is the next lesson.

## Key takeaways

- One giant prompt dilutes attention; specialized parallel branches each get full focus.
- The pattern is split, run concurrently, aggregate — branches may differ in prompt, tools, and approach.
- Benefits: focus, per-branch optimization, easy scaling, lower latency. Costs: more tokens, aggregator design, partial-failure handling.
- Use it when sub-problems are independent; use chaining when they depend on each other.

---

[← Previous: Agents and workflows](../60-agents-and-workflows/README.md) · [Module index](../../README.md) · [Next: Chaining workflows →](../62-chaining-workflows/README.md)
