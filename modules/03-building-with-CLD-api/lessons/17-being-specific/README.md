# Being Specific

> **Source:** [Being specific on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/being-specific) — Building with the CLD API, Section 3.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- See how an underspecified prompt leaves length, structure, content, and tone to chance.
- Distinguish the two kinds of specificity: guidelines describing the output, and steps describing the process.
- Know when each kind earns its place, and how to combine them in one prompt.
- Apply output guidelines to the running meal-plan prompt and register the measured improvement.

## The cost of leaving things open

A clear, direct opening line tells CLD what to produce. It does not, by itself, tell CLD what a *good* version of that thing looks like for your purposes. Every property you do not specify is a property the model chooses for you, and it will not choose consistently.

Take a creative request: write a short story about someone who discovers a hidden talent. That instruction is clear and direct, yet it pins down almost nothing. The result might run to two hundred words or two thousand. It might follow one character closely or spread across an ensemble. The talent might surface in a quiet private moment or a public triumph, in any genre, at any reading level. None of those outcomes is wrong — the prompt genuinely permits all of them — but if your application needs, say, a five-minute read with a small cast, most of those outcomes are unusable, and which one you get on a given run is luck.

Specificity is how you shrink that space of acceptable outputs until it matches the space of outputs you actually want. Done well, it raises quality and consistency together: quality, because the model aims at a defined target instead of a generic one; consistency, because the target stops moving between runs. The lesson separates specificity into two tools, and professional prompts usually use both.

## Tool one: output quality guidelines

The first tool is a list of properties the finished output must have. Think of it as a specification for the artefact. Guidelines typically control:

- **Length** — a word count, a number of items, one page, three paragraphs.
- **Structure and format** — sections, ordering, a table, headings, a particular layout.
- **Required elements** — attributes or content that must appear, and by implication what must not.
- **Tone and style** — formal or conversational, reading level, voice, point of view.

Returning to the story: guidelines might require it to stay under a thousand words, to include a concrete scene in which the talent is revealed through action rather than narration, and to give the protagonist at least one supporting character who reacts to the discovery. None of that dictates the story's content — the model still invents the character, the talent, and the scene — but every output now satisfies the properties your use case depends on. That is the right division of labour: you specify the properties you care about, and leave the model free everywhere else. Over-specifying properties you do not care about only adds tokens and rigidity.

Write guidelines as checkable statements — "under 1,000 words", not "not too long" — and align them with your evaluation criteria, so the model is never marked down for omitting something it was never asked for.

## Tool two: process steps

The second tool specifies not the destination but the route: a sequence of steps CLD should work through before or while producing the answer. Instead of asking for the story in one leap, you might direct the model to first brainstorm several candidate talents that would create dramatic tension, then choose the most promising one, then sketch the pivotal scene that reveals it, then consider what kinds of supporting characters would heighten that scene — and only then write.

Process steps buy you deliberation. A model generating in one pass tends to commit to the first plausible idea and build on it; forcing it to generate alternatives and choose among them, or to examine a problem from several named angles before concluding, produces noticeably better-reasoned results on tasks where the first idea is often not the best. You are, in effect, scripting the thinking you would want a careful human to do.

The cost is tokens and latency, so deploy steps where thinking quality is the bottleneck, not as garnish on every prompt.

## The meal plan, with guidelines added

The running example shows what output guidelines alone can do. The prompt already opens with a clear instruction to generate a one-day meal plan respecting the athlete's restrictions. Now it gains a numbered list of requirements, along these lines:

```text
Guidelines:
1. State an accurate total calorie figure for the day.
2. Give protein, fat, and carbohydrate amounts.
3. Say at what time each meal is eaten.
4. Use only foods compatible with the athlete's restrictions.
5. Express every portion size in grams.
6. If the athlete mentions a budget, keep the plan affordable.
```

Notice how each guideline maps to a grading criterion or a real-world need: calories and macros make the plan checkable against the athlete's goal; meal times and gram portions make it actionable; the restriction rule is restated as an explicit requirement rather than left implied by the opening line; and the budget guideline is conditional, applying only when the input raises it — a pattern worth copying whenever a requirement depends on the input. Numbering the list makes the requirements easy for the model to track and easy for you to edit later; when an evaluation failure traces to one guideline, you know exactly which line to strengthen.

The measured effect was large: the score rose from about 3.92 to about 7.86 out of 10, roughly doubling, from adding six lines that mostly restate what the grader was already looking for. That is the central insight of this lesson. Much of what looks like model underperformance is actually an unstated specification. The model could produce calorie totals, macros, timings, and gram portions all along; it simply had no way to know you wanted them.

## When to use which

The lesson's guidance is simple enough to use as a default policy:

- **Output guidelines: almost always.** Include them in essentially every prompt you engineer. They are cheap, they stabilise format and content, and they are your safety net for consistent, usable results. If you write a prompt with no guidelines, that should be a deliberate choice, not an oversight.
- **Process steps: for genuinely complex work.** Reach for them when the task involves troubleshooting a tangled problem, making a decision among options, critical analysis, or any situation where several perspectives or causes must be weighed before answering. The more ways the task can go wrong by fixating on one angle, the more steps help.

A business example makes the second case concrete. Suppose a sales team's results have dropped by thirty percent and you want a one-page decision report on why. Asked baldly, the model might seize on the most obvious explanation and build the whole report around it. With process steps, you direct it to examine, in turn, market-level metrics, shifts in the wider industry, changes inside the team, organisational changes around the team, and customer feedback — and only then to write the report. The steps do not supply the answer; they guarantee breadth of consideration before commitment. The output guidelines, meanwhile, still govern the artefact itself: one page, decision-oriented, presumably with a recommendation.

## Combining both

In production prompts the two tools are usually layered. Guidelines define the contract for the final artefact — its length, structure, required elements, and tone. Steps define the thinking that should happen before that artefact is produced. The combination gives you both halves of reliability: confidence that the model considered the right factors, and consistency in what it hands back.

A practical ordering: clear direct opening, process steps if complex, output guidelines, then input data. Later lessons' XML structure and examples slot into the same skeleton; each technique addresses a different source of variance, so they compound rather than substitute.

One caution applies to both tools: specificity must be *true* specificity. Guidelines that contradict each other, steps that demand analysis the input cannot support, or requirements copied from a different task will degrade output just as surely as vagueness does, and the evaluation loop is how you catch it. Add guidelines that correspond to real criteria, then measure.

## Key takeaways

- Every property you do not specify is chosen by the model, inconsistently; specificity shrinks the output space to the one you actually want.
- Output quality guidelines specify the artefact: length, structure and format, required elements, tone and style. Include them in nearly every prompt.
- Process steps specify the route: brainstorm, compare, examine named angles, then conclude. Use them for troubleshooting, decisions, and critical-thinking tasks.
- Write guidelines as checkable statements, and align them with your evaluation criteria so the model is asked for everything it is graded on.
- Conditional guidelines ("if a budget is mentioned, keep it affordable") handle requirements that depend on the input.
- On the meal-plan example, adding six guidelines lifted the score from roughly 3.92 to 7.86 — most apparent underperformance is an unstated specification.

---

[← Previous: Being clear and direct](../16-being-clear-and-direct/README.md) · [Back to module index](../../README.md) · [Next: Structure with XML tags](../18-structure-with-xml-tags/README.md)
