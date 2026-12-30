# Being Specific

> **Source:** [Being specific on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/being-specific) — Building with the CLD API, Section 3.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- See how an underspecified prompt leaves length, structure, content, and tone to chance.
- Distinguish the two kinds of specificity: guidelines describing the output, and steps describing the process.
- Know when each kind earns its place, and how to combine them in one prompt.
- Apply output guidelines to the running meal-plan prompt and register the measured improvement.

One of the most effective ways to improve your results is to be specific about what you want. Instead of leaving everything to CLD's interpretation, you give it clear guidelines or steps that steer it toward the output you are looking for.

Think about a creative request: write a short story about a character who discovers a hidden talent. That instruction is clear and direct, yet it pins down almost nothing.

Your story might run to 200 words or 2,000. It might follow one character closely or spread across an ensemble of five. The talent might surface in a quiet private moment or a public triumph, in any genre, at any reading level.

None of those outcomes is wrong — your prompt genuinely permits all of them. But if your application needs a five-minute read with a small cast, most of those outcomes are unusable, and which one you get on a given run is luck.

Specificity is how you shrink that space of acceptable outputs until it matches the outputs you actually want. Give CLD a clearer target and you improve consistency and quality together: quality, because CLD aims at a defined target instead of a generic one; consistency, because the target stops moving between runs.

## Two Types of Guidelines

You have two main approaches to being specific, and you will often use them together in professional applications. One describes the output. The other describes the process.

## Output Quality Guidelines

The first type lists qualities your finished output should have. Think of it as a specification for the artefact. Use these guidelines to control:

- **Length** — a word count, a number of items, one page, three paragraphs.
- **Structure and format** — sections, ordering, a table, headings, a particular layout.
- **Required elements** — attributes or content that must appear, and by implication what must not.
- **Tone and style** — formal or conversational, reading level, voice, point of view.

Return to your story. You might require it to stay under 1,000 words, to include a concrete action that reveals the character's talent rather than narration about it, and to feature at least one supporting character who reacts to the discovery.

Notice what you have not dictated: the story's content. CLD still invents the character, the talent, and the scene. But every output now satisfies the properties your use case depends on.

That is the right division of labour. You specify the properties you care about, and leave CLD free everywhere else. Over-specifying properties you do not care about only adds tokens and rigidity.

Write guidelines as checkable statements — "under 1,000 words", not "not too long". And align them with your evaluation criteria, so CLD is never marked down for omitting something it was never asked for.

## Process Steps

The second type gives CLD specific steps to follow. You specify not the destination but the route: a sequence to work through before or while producing the answer.

Instead of asking for the story in one leap, direct CLD to:

1. Brainstorm several candidate talents that would create dramatic tension.
2. Pick the most promising one.
3. Sketch the pivotal scene that reveals it.
4. Consider what kinds of supporting characters would heighten that scene.

Only then should it write.

Process steps buy you deliberation. Generating in one pass, CLD tends to commit to the first plausible idea and build on it. Forcing it to generate alternatives and choose among them, or to examine a problem from several named angles before concluding, gives you better-reasoned results on tasks where the first idea is often not the best.

In effect, you are scripting the thinking you would want a careful human to do. The cost is tokens and latency, so deploy steps where thinking quality is the bottleneck, not as garnish on every prompt.

## Real-World Impact

Watch what specificity does to the running meal-plan prompt. It already opens with a clear instruction to generate a one-day meal plan respecting the athlete's restrictions. Now add a numbered list of requirements:

```text
Guidelines:
1. State an accurate total calorie figure for the day.
2. Give protein, fat, and carbohydrate amounts.
3. Say at what time each meal is eaten.
4. Use only foods compatible with the athlete's restrictions.
5. Express every portion size in grams.
6. If the athlete mentions a budget, keep the plan affordable.
```

See how each guideline maps to a grading criterion or a real-world need. Calories and macros make the plan checkable against the athlete's goal. Meal times and gram portions make it actionable.

The restriction rule is restated as an explicit requirement rather than left implied by the opening line. And the budget guideline is conditional, applying only when the input raises it — a pattern worth copying whenever a requirement depends on the input.

Numbering the list helps twice over. CLD can track the requirements easily, and you can edit them easily: when an evaluation failure traces to one guideline, you know exactly which line to strengthen.

The measured effect is dramatic. Your score rises from about 3.92 to about 7.86 out of 10 — roughly doubling — from six lines that mostly restate what the grader was already looking for.

That is the central insight of this lesson. Much of what looks like model underperformance is actually an unstated specification. CLD could produce calorie totals, macros, timings, and gram portions all along. It simply had no way to know you wanted them.

## When to Use Each Approach

Here is a practical policy you can use as a default.

## Always Use Output Guidelines

Include quality guidelines in almost every prompt you write. They are cheap, they stabilise format and content, and they are your safety net for consistent, usable results.

If you write a prompt with no guidelines, make that a deliberate choice, not an oversight.

## Use Process Steps For Complex Problems

Add step-by-step instructions when you are dealing with:

- Troubleshooting a tangled problem.
- Decision-making among options.
- Critical-thinking tasks.
- Any situation where several perspectives or causes must be weighed before answering.

The more ways a task can go wrong by fixating on one angle, the more steps help.

Consider a business example. A sales team's results have dropped by thirty percent, and you want a one-page decision report on why. Asked baldly, CLD might seize on the most obvious explanation and build the whole report around it.

With process steps, you direct it to examine, in turn, market-level metrics, shifts in the wider industry, changes inside the team, organisational changes around the team, and customer feedback — and only then to write the report.

The steps do not supply the answer. They guarantee breadth of consideration before commitment. Meanwhile your output guidelines still govern the artefact itself: one page, decision-oriented, presumably with a recommendation.

## Combining Both Approaches

In professional prompting you will usually layer the two together. Your guidelines define the contract for the final artefact: its length, structure, required elements, and tone. Your steps define the thinking that should happen before that artefact is produced.

That combination gives you both halves of reliability: confidence that CLD considered the right factors, and consistency in what it hands back.

A practical ordering: clear direct opening, process steps if the task is complex, output guidelines, then input data. The XML structure and examples from the next lessons slot into the same skeleton. Each technique addresses a different source of variance, so they compound rather than substitute for one another.

One caution applies to both tools. Your specificity must be *true* specificity. Guidelines that contradict each other, steps that demand analysis the input cannot support, or requirements copied from a different task will degrade your output just as surely as vagueness does. Add guidelines that correspond to real criteria, then measure.

## Key takeaways

- Every property you do not specify is chosen by the model, inconsistently; specificity shrinks the output space to the one you actually want.
- Output quality guidelines specify the artefact: length, structure and format, required elements, tone and style. Include them in nearly every prompt.
- Process steps specify the route: brainstorm, compare, examine named angles, then conclude. Use them for troubleshooting, decisions, and critical-thinking tasks.
- Write guidelines as checkable statements, and align them with your evaluation criteria so the model is asked for everything it is graded on.
- Conditional guidelines ("if a budget is mentioned, keep it affordable") handle requirements that depend on the input.
- On the meal-plan example, adding six guidelines lifted the score from roughly 3.92 to 7.86 — most apparent underperformance is an unstated specification.

---

[← Previous: Being clear and direct](../16-being-clear-and-direct/README.md) · [Back to module index](../../README.md) · [Next: Structure with XML tags](../18-structure-with-xml-tags/README.md)
