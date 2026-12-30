# Providing Examples

> **Source:** [Providing examples on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/providing-examples) — Building with the CLD API, Section 3.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Understand one-shot and multi-shot prompting: teaching by demonstration with sample input/output pairs.
- Use examples to handle corner cases that instructions alone describe poorly, such as sarcasm.
- Structure examples with XML tags and explain why each example output is ideal.
- Source high-quality examples from your own evaluation results.
- Recognise the situations where examples outperform additional instruction-writing.

Providing examples is one of the most effective prompt engineering techniques you will use. Every technique so far improved your *instructions*: a clearer opening, specific guidelines, tagged structure. This one adds a different kind of information altogether — demonstrations.

You include one or more sample inputs together with the output you would want for each, and CLD generalises the pattern to the real input that follows. This approach is known as **one-shot** or **multi-shot** prompting, depending on how many sample input/output pairs you give it.

Examples are powerful because some requirements are easier to show than to state. Tone, format, detail level, the exact boundary between categories — prose descriptions take paragraphs and still leave room for interpretation, while one well-chosen example pins them down.

CLD infers the mapping from your pairs, including subtleties you never articulated. That inference is also the risk: it generalises whatever pattern your examples actually exhibit, including accidental ones.

## How Examples Work

Take a sentiment analysis task. You want CLD to categorise whether a short social-media post is positive or negative, and you wrap the post in tags and ask for one of the two labels.

A plain instruction seems sufficient — until sarcasm arrives. Imagine a post praising a film as the finest the author has seen since some notoriously terrible movie. On the surface it glows; in intent, it is a pan.

Surface vocabulary says positive. Meaning says negative. A model following your literal instruction may well choose wrong, because nothing in that instruction told it how to weigh irony against wording.

You could patch this with more instructions: watch out for sarcasm, consider whether praise might be ironic, beware references to famously bad things. Each clause helps a little and invites new edge cases. Examples cut through it.

## Adding Examples to Handle Corner Cases

Add demonstrations that exhibit the tricky pattern, and CLD can see how you want such cases handled:

```text
Classify the post in <input_post> as "Positive" or "Negative".
Be careful: some posts use sarcasm, where the words sound pleased
but the meaning is the opposite.

<example>
<sample_input>What a match — best game I have watched all season!</sample_input>
<ideal_output>Positive</ideal_output>
</example>

<example>
<sample_input>Oh, wonderful, another two-hour delay. Exactly how I wanted to spend my evening.</sample_input>
<ideal_output>Negative</ideal_output>
</example>

<input_post>{post}</input_post>
```

Your first example anchors the straightforward case: genuine enthusiasm is positive. Your second exhibits the failure mode directly — cheerful words, hostile meaning, labelled negative. And your brief note about sarcasm tells CLD which feature of that example to attend to.

Together, the pair defines the category boundary far more precisely than the instruction alone did.

Notice the structure, too. Each example is wrapped in its own tags, with `<sample_input>` and `<ideal_output>` distinguishing the two halves. The real input sits in a differently named tag, so it cannot be confused with a demonstration.

This is the previous lesson's XML technique doing essential work. In a prompt full of examples, clear delimiters keep "things to imitate" separate from "the thing to process".

## When to Use Examples

Reach for examples when:

- **Corner cases and edge scenarios** decide correctness — sarcasm, ambiguous phrasing, inputs that look like one category but belong to another. Examples drawn from your actual failure cases are the highest-value kind.
- **The output format is complex**, such as a particular JSON structure with specific fields, nesting, and value conventions. One concrete instance communicates the schema more reliably than a prose description of it.
- **Style or tone matters** and is hard to name — the exact register of a support reply, the density of a summary, how much hedging is acceptable. Demonstration captures the gestalt.
- **Inputs are ambiguous** and you have a policy for resolving them. The example silently encodes your policy: this kind of input gets that kind of answer.

If your task is unambiguous and the format trivial, examples add tokens without information. Let evaluation failures show where they are needed.

## One-Shot vs Multi-Shot

**One-shot:** you provide a single example to establish the pattern — the format, the style, the mapping's general shape. That is often enough when your task is uniform.

**Multi-shot:** you provide multiple examples to cover different scenarios. They earn their cost when your input space has distinct regions: several categories to distinguish, several edge cases to cover, or several legitimately different shapes of valid response that you want CLD to know are all acceptable.

Your sentiment classifier needs at least one straightforward case and one sarcastic case. Add a neutral category, and you need that shown too, or CLD may never predict it.

Balance matters in a multi-shot set. If three of your four examples are positive, you have implicitly taught a prior that most inputs are positive, and borderline cases will tilt that way. Cover categories and difficulty levels in proportions that reflect the judgement you want, not merely the examples you happened to have lying around.

And keep examples relevant. A demonstration from a different task or domain teaches patterns you do not want generalised.

## Finding Good Examples from Evaluations

Where do good examples come from? Your evaluation loop is a ready-made source.

Its report contains, for every test case, the input, the output your prompt produced, and a score with reasoning. Sort by score and take the best. Outputs that earned a 10, or your highest available marks, are verified demonstrations of exactly what you want, on inputs from exactly your distribution.

Pair such an output with its input, and insert it into your prompt as an example. CLD then sees what "perfect" output looks like for your specific use case.

This closes a loop. Evaluation exposes weaknesses, techniques fix the common ones, then your best outputs become examples teaching the target directly. Harvested examples also guarantee realism: genuine length and texture, rather than a hand-written ideal in a style CLD finds unnatural to reproduce.

Two cautions. First, verify a harvested example before enshrining it. A high score from a model grader is strong evidence, not proof, and a subtle flaw in the example will be faithfully imitated. Second, refresh your examples when the task changes. A demonstration of last month's format actively teaches the wrong pattern after a redesign.

## Adding Context to Examples

Do not just provide the input/output pair. Explain why the output is good:

```text
<ideal_output>
{the harvested meal plan}
</ideal_output>

This output is ideal because it states the day's calorie total,
breaks down the macronutrients, gives gram portions and meal times,
and uses only foods compatible with the athlete's restrictions.
```

Without that note, CLD must guess which properties of your example are the essential ones. It might imitate the surface layout while missing the restriction compliance that actually earned the score.

Your explanation converts the example from a pattern to copy into a standard to meet. It helps CLD understand the reasoning behind good responses, not just the format, and it echoes your guidelines, reinforcing them from a second direction.

The same applies to the sarcasm case. Naming sarcasm as the thing to watch for is what makes your negative example instructive rather than merely confusing.

## Best Practices

Keep these in mind as you add examples to your prompts:

- **Always use XML tags** to structure your examples clearly, separating sample input from ideal output, and both from the real input.
- **Be explicit about what you are showing.** Announce that an example input with an ideal response follows, so CLD treats it as a demonstration rather than material to process.
- **Include examples that address your most common failure cases.** Choose them to fix observed errors, not to decorate the prompt.
- **Explain why your example outputs are considered ideal**, naming the properties to generalise.
- **Keep examples relevant to your specific task**, and balanced across categories and difficulty, in proportion to the behaviour you want.
- **Harvest from evaluation reports** where possible, verify before use, and retire examples when the task changes.

Examples are especially powerful because they show rather than tell. Instructions state rules; examples exhibit judgement. When a requirement resists being stated — a tone, a boundary, a format, a way of handling the ambiguous case — stop writing longer instructions and demonstrate what you mean.

Your evaluation loop will confirm the gain.

## Key takeaways

- One-shot prompting supplies a single input/output demonstration; multi-shot supplies several to cover categories and edge cases.
- Examples show rather than tell, capturing tone, format, and category boundaries that prose instructions describe poorly.
- Corner cases like sarcasm are the canonical use: pair a straightforward example with one exhibiting the tricky pattern, and name the feature to attend to.
- Wrap examples in XML tags — `<sample_input>`, `<ideal_output>` — and keep the real input in a distinct tag.
- Harvest examples from your highest-scoring evaluation outputs, verify them, and keep the set balanced and relevant.
- Always explain why an ideal output is ideal, so the model generalises the right properties.

---

[← Previous: Structure with XML tags](../18-structure-with-xml-tags/README.md) · [Back to module index](../../README.md) · [Next: Introducing tool use](../20-introducing-tool-use/README.md)
