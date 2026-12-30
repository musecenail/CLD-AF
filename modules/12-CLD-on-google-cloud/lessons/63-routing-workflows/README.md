# Lesson 63: Routing Workflows

> **Source:** [Routing workflows on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/routing-workflows), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain the routing pattern: categorize first, then process with a specialized pipeline.
- Define a useful category set and write per-category prompts.
- Implement the two-step categorize-then-generate flow.
- Judge when routing beats a single generic prompt.

## The one-size-fits-all problem

Different kinds of requests deserve different treatment, and a single generic prompt serves all of them mediocrely. Take the social-media script generator from the chaining lesson. A user topic of "programming" calls for an educational script: clear definitions, worked examples, structured explanation. A topic of "surfing" calls for entertainment: hooks, energy, contemporary language, no technical definitions. One prompt stretched across both produces scripts that are neither rigorous nor fun — the prompt's instructions average out, and so does the output.

The fix is not a cleverer mega-prompt. It is recognizing that the application handles several distinct jobs and giving each job its own pipeline, with a router deciding which job a given input is.

## Categories and specialized prompts

Start by enumerating the kinds of content your application actually handles. For video scripts, a workable set might be: entertainment, educational, comedy, personal vlog, reviews, storytelling. Two properties make a category set good: the categories are **meaningfully different** in how they should be processed, and the set is **small enough to maintain** — roughly three to ten. Fewer and you are back to generic; more and prompts proliferate faster than you can evaluate them.

For each category, write a prompt that captures its tone and structure. In your own words, the contrast looks like:

- **Educational:** build a clear script that turns a complex topic into digestible insights, using relatable examples and questions that make the viewer think.
- **Entertainment:** build a high-energy script with strong opening hooks and current cultural references, balancing fun with genuine insider knowledge.

These prompts can differ in more than wording. Each pipeline may use different tools, different data sources, different output formats, even different models — a cheap fast model for simple categories, a stronger one where quality matters most.

## The two-step flow

Routing runs in two calls:

1. **Categorize.** Send the user's input to CLD with a classification prompt listing your categories and asking for exactly one. "Python functions" comes back as *Educational*. Make this call cheap and constrained: structured output or a forced choice among the category names, so your code can branch on it reliably. Include a fallback category for inputs that fit nothing, and decide what happens then — a generic pipeline, or a clarifying question to the user.
2. **Process.** Forward the input to the selected category's pipeline — its specialized prompt, tools, and steps — and generate the actual content.

Architecturally: user input enters, the router categorizes, the input goes to **exactly one** specialized pipeline, and each pipeline is a self-contained workflow. That "exactly one" is what distinguishes routing from parallelization, where every branch runs. Routing spends compute only on the path taken.

```python
category = await categorize(topic)          # one constrained call
pipeline = PIPELINES.get(category, PIPELINES["general"])
script = await pipeline.generate(topic)     # specialized prompt/tools
```

## Benefits

- **Output quality.** Each category's prompt is designed for that job alone, with no compromises for other categories.
- **Specialized tooling.** Pipelines can call different APIs, query different databases, or run different validation.
- **Scalable design.** Adding a category means adding a pipeline and a router label; existing pipelines are untouched.
- **Cost efficiency.** Only the needed processing runs, and the router call itself can use a small, fast model.

## Costs and failure modes

The router is a new point of failure: misclassification sends work down the wrong pipeline, producing confidently wrong-flavored output. Mitigate by evaluating the classifier on representative inputs, making category definitions crisp with examples, and logging routing decisions so errors are visible. Ambiguous inputs are inevitable — decide whether your product prefers a best guess, a fallback pipeline, or asking the user. Also count maintenance honestly: six pipelines are six prompts to evaluate whenever models change. Routing pays when categories are genuinely distinct and traffic justifies the upkeep.

## When to use routing

Choose it when your application handles distinctly different request types, those types need different processing, you can define a handful of meaningful categories, and quality matters more than implementation simplicity. Support-ticket triage, document processing by type, and content generation by genre are canonical fits. If every request is fundamentally the same job with different parameters, a single well-built prompt — possibly chained — is the better tool.

## Key takeaways

- Routing categorizes input first, then sends it to exactly one specialized pipeline.
- Define three to ten meaningfully different categories; write a dedicated prompt (and possibly tools/model) per category.
- Implement as two calls: constrained classification, then specialized generation, with a fallback for misfits.
- Benefits are quality, specialization, scalability, and cost; the price is router accuracy and per-pipeline maintenance.

## Routing beyond prompts

Although this lesson routes to different prompts, the same architecture routes to different everything: models, tools, data sources, latency budgets, and human-review queues. A support system might route billing questions to a pipeline with account tools, technical questions to one with documentation search, and angry customers to a human. The router's job is unchanged — classify, then dispatch to exactly one path — but the value compounds as pipelines diverge in capability, not just wording. When you design categories, ask what each pipeline would do differently in tools and data, not only in tone.

---

[← Previous: Chaining workflows](../62-chaining-workflows/README.md) · [Module index](../../README.md) · [Next: Agents and tools →](../64-agents-and-tools/README.md)
