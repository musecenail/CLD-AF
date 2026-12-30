# Lesson 63: Routing Workflows

> **Source:** [Routing workflows on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/routing-workflows), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain the routing pattern: categorize first, then process with a specialized pipeline.
- Define a useful category set and write per-category prompts.
- Implement the two-step categorize-then-generate flow.
- Judge when routing beats a single generic prompt.

When you build Al applications, you will quickly find that not every request deserves the same treatment. Routing handles that: sort the request first, then send it down a pipeline built for that kind of request.

## The Problem with One-Size-Fits-All Prompts

Go back to the video tool from the chaining lesson. A user types in a topic, and your app turns it into a script.

Now compare two topics. If the user enters "programming," you want a teaching script: terms defined clearly, examples worked through, ideas explained in a sensible order. If the user enters "surfing," you want almost the opposite: a strong hook, plenty of energy, current language, and no technical definitions slowing things down.

Try to serve both with one generic prompt and you get something in between. The instructions average out, and so does the output. The programming script is not rigorous enough, and the surfing script is not fun enough.

The answer is not a cleverer mega-prompt. It is to admit that your app does several distinct jobs, give each job its own pipeline, and let a router decide which job a given input belongs to.

## Setting Up Content Categories

Start by listing the kinds of content your app actually has to handle. For video scripts, a reasonable set might be:

- Entertainment
- Educational
- Comedy
- Personal vlog
- Reviews
- Storytelling

Two things make a category set work. Categories must be genuinely different in how they are handled — if two would use nearly the same prompt, they are really one. And the set must stay maintainable, around three to ten: fewer drifts back toward generic, more leaves you with prompts you cannot properly evaluate.

## Creating Specialized Prompts

Now write a prompt for each category, one that captures its tone and structure.

An educational prompt, in your own words, might ask CLD to turn a hard topic into clear, digestible points, using everyday examples and questions that get the viewer thinking. An entertainment prompt would ask instead for pace and energy, a hook in the opening seconds, recognizable references, and enough insider detail to feel credible. Side by side, they pull in opposite directions — which is why one prompt cannot do both jobs.

Prompts are only the start. Pipelines can also differ in tools, data sources, output format, and even model: a small, fast model for simple categories, a stronger one where quality matters most.

## The Two-Step Process

Routing takes two separate calls to CLD.

### Step 1: Categorization

Send the user's input to CLD with a classification prompt that lists your categories and asks for exactly one of them.

So a topic like "Python functions" comes back labeled Educational. Your code then knows where to send it.

Keep this call cheap and constrained. Ask for structured output, or force a choice among your category names, so your code can branch on the answer without parsing free text. Also plan for the input that fits nothing: add a fallback category, and decide in advance whether that means a generic pipeline or a clarifying question back to the user.

### Step 2: Specialized Processing

Take the category you got back and run the matching pipeline. That pipeline brings its own prompt, tools, and steps, and it generates the actual content.

In code, the shape is simple:

```python
category = await categorize(topic)          # one constrained call
pipeline = PIPELINES.get(category, PIPELINES["general"])
script = await pipeline.generate(topic)     # specialized prompt/tools
```

## Routing Workflow Architecture

Put together, the pattern looks like this:

1. The user provides input.
2. A router — usually CLD — categorizes the request.
3. The input goes to exactly one specialized pipeline.
4. Each pipeline has its own workflow, prompts, and tools.

That "exactly one" is what separates routing from parallelization, where every branch runs. Routing only spends compute on the path actually taken.

You are not only routing between prompts, either. You can route between models, tools, data sources, latency budgets, and human-review queues: billing questions to a pipeline with account tools, technical questions to one with documentation search, an angry customer straight to a person. The router's job stays the same, but the value grows as pipelines differ in capability, not just wording. So ask what each pipeline would do differently in tools and data, not only in tone.

Be honest about the new failure mode, though: a misclassified request produces confidently wrong-flavored output. Evaluate the classifier on representative inputs, write crisp definitions with examples, and log routing decisions so mistakes are visible. For ambiguous inputs, decide whether your product prefers a best guess, a fallback, or asking the user.

## Key Benefits

- **Better output quality** — each prompt is written for one job, with no compromises for the others.
- **Specialized tools** — pipelines can call different APIs, query different databases, or run different validation.
- **Scalable design** — adding a category means adding a pipeline and a router label; the existing pipelines stay untouched.
- **Cost efficiency** — only the processing you need actually runs, and the router itself can use a small, fast model.

Count the maintenance cost honestly, too. Six pipelines are six prompts to re-evaluate whenever models change. Routing pays when the categories are truly distinct and your traffic justifies the upkeep.

## When to Use Routing

Routing works best when:

- Your app handles request types that are clearly different from each other.
- Those types need genuinely different processing.
- You can name a handful of meaningful categories — roughly three to ten.
- Output quality matters more to you than keeping the implementation simple.

Support-ticket triage, document processing by type, and content generation by genre are all natural fits.

If every request is really the same job with different parameters, skip routing. A single well-built prompt, possibly chained, will serve you better.

Building several pipelines is more work up front, but real categories justify it.

## Key takeaways

- Routing categorizes input first, then sends it to exactly one specialized pipeline.
- Define three to ten meaningfully different categories; write a dedicated prompt (and possibly tools/model) per category.
- Implement as two calls: constrained classification, then specialized generation, with a fallback for misfits.
- Benefits are quality, specialization, scalability, and cost; the price is router accuracy and per-pipeline maintenance.

---

[← Previous: Chaining workflows](../62-chaining-workflows/README.md) · [Module index](../../README.md) · [Next: Agents and tools →](../64-agents-and-tools/README.md)
