# Lesson 62: Chaining Workflows

> **Source:** [Chaining workflows on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/chaining-workflows), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Define chaining and distinguish it from parallelization.
- Decompose a multi-step product flow into a chain mixing model and non-model steps.
- Use a generate-then-revise chain to fix persistent constraint violations.
- Recognize when chaining is the right pattern.

## What chaining is

Chaining breaks one large task into smaller subtasks executed **sequentially**, each step's output feeding the next. Where parallelization splits independent work across concurrent calls, chaining respects dependencies: step two cannot start until step one has produced something to work on. It looks almost too obvious to name, yet it is one of the most useful patterns in practice — especially when a task is complex or CLD is not reliably honoring every constraint in a single pass.

Consider a social-media tool that creates and posts short videos. As a chain:

1. Find currently trending topics (data fetch, no model needed).
2. Select the most promising topic (CLD).
3. Research the topic (CLD, possibly with tools).
4. Write a short-form video script (CLD).
5. Render the video with an avatar and text-to-speech service (external APIs).
6. Post it (platform API).

Three properties make this a chain rather than a mega-prompt. The subtasks are **non-parallelizable** — you cannot write the script before choosing the topic. **Non-LLM processing** slots naturally between model steps — fetching, rendering, posting are ordinary code. And each CLD call is **focused** on one aspect, with a prompt written for that aspect alone, instead of one prompt trying to govern the whole pipeline.

## The constraint-violation problem

Chaining's less obvious superpower appears when a single prompt keeps failing. Suppose CLD writes technical articles for you. The first outputs have flaws — it refers to itself as an Al, sprinkles emojis, adopts a hypey tone — so you add constraints. Then more constraints. The prompt grows into a long list of prohibitions, yet violations persist intermittently: an emoji slips through, the tone drifts, the self-reference returns.

This is a focus problem, not a capability problem. In one pass CLD must simultaneously research, structure, write well, *and* police a dozen negative constraints. Attention spent on content is attention not spent on compliance, and negative instructions are notoriously easy to violate while generating fluent text.

## The generate-then-revise chain

Split the work into two focused requests:

1. **Generate.** Send the original prompt with its constraints and accept an imperfect draft.
2. **Revise.** Send the draft back with a short, specific revision brief — in your own words, something like: rewrite the article below, removing any place where the author identifies as an Al, deleting all emojis, and replacing hype-driven phrasing with the register of a professional technical writer.

The revision pass works because its entire attention budget goes to compliance. CLD is no longer composing; it is auditing and repairing against a short checklist, a much easier task to perform reliably. The same shape generalizes: generate then fact-check, draft then compress, write then localize, code then review for a specific bug class. Each additional pass should have one clear job.

You can also insert **programmatic checks** between chain steps — your code verifies length, scans for banned terms, validates JSON against a schema — and only spends a revision call when a check fails, or routes the output back with the specific failures attached. Code checks are free and deterministic; use them for everything checkable without judgment, and reserve model passes for what needs judgment.

## Designing good chains

- **One job per step.** If a step's prompt needs the word "and" to describe it, consider splitting it.
- **Make handoffs explicit.** Each step should produce output in a shape the next step consumes cleanly — structured data where possible, clearly delimited text otherwise.
- **Validate between steps.** Cheap deterministic checks catch failures early, before downstream steps build on bad output.
- **Keep steps independently evaluable.** You should be able to test the script-writing step with fixed inputs, without running the whole pipeline.
- **Watch total latency and cost.** Chains are sequential, so steps add up. Merge steps that do not benefit from separation; split only where focus or validation pays.

## When to use chaining

Reach for it when the task is complex with many constraints, when CLD inconsistently follows requirements in one pass, when you want to process or validate outputs between stages, or when different aspects of the work need different prompts, tools, or even models. It costs extra calls, but reliability usually improves by more than the cost — which is why experienced builders reach for this pattern constantly.

## Key takeaways

- Chaining sequences focused subtasks where each output feeds the next; non-LLM steps slot between model steps.
- It solves persistent constraint violations via generate-then-revise: the second pass spends all its attention on compliance.
- Insert deterministic checks between steps and only spend model calls where judgment is needed.
- One job per step, explicit handoffs, independently testable stages.

## Chaining versus one long conversation

A chain is not the same as continuing one conversation with follow-up messages, though the revise step resembles it. In a chain, each step is a fresh, purpose-built request whose prompt you control completely; intermediate results pass through your code, where they can be checked, transformed, logged, or discarded. That control is the point. It also means each step can use a different model, temperature, or tool set — a cheap model for classification, a strong one for writing, none at all for validation. Design chains as pipelines in code, not as transcripts you hope stay on track.

---

[← Previous: Parallelization workflows](../61-parallelization-workflows/README.md) · [Module index](../../README.md) · [Next: Routing workflows →](../63-routing-workflows/README.md)
