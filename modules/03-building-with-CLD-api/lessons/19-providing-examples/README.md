# Providing Examples

> **Source:** [Providing examples on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/providing-examples) — Building with the CLD API, Section 3.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Understand one-shot and multi-shot prompting: teaching by demonstration with sample input/output pairs.
- Use examples to handle corner cases that instructions alone describe poorly, such as sarcasm.
- Structure examples with XML tags and explain why each example output is ideal.
- Source high-quality examples from your own evaluation results.
- Recognise the situations where examples outperform additional instruction-writing.

## Showing beats telling

Every technique so far has improved the *instructions*: clearer opening, specific guidelines, tagged structure. This lesson adds a different kind of information altogether — demonstrations. You include one or more sample inputs together with the output you would want for each, and CLD generalises the pattern to the real input that follows. Supplying a single demonstration is called **one-shot** prompting; supplying several is **multi-shot** prompting.

Examples are powerful because some requirements are easier to show than state. Tone, format, detail level, the exact boundary between categories — prose descriptions take paragraphs and still leave room for interpretation, while one well-chosen example pins them down. The model infers the mapping from the pairs, including subtleties you never articulated. That inference is also the risk: it generalises whatever pattern your examples actually exhibit, including accidental ones.

## A corner case: sarcasm in sentiment analysis

Consider classifying short social-media posts as positive or negative. A plain instruction seems sufficient — read the post, answer with one of the two labels — until sarcasm arrives. A post praising a film as the finest the author has seen since some notoriously terrible movie is, on the surface, glowing; in intent, it is a pan. Surface vocabulary says positive, meaning says negative, and a model following the literal instruction may well choose wrong, because nothing in the instruction told it how to weigh irony against wording.

You could try to patch this with more instructions: "watch out for sarcasm, consider whether praise might be ironic, beware references to famously bad things…" Each clause helps a little and invites new edge cases. Examples cut through it. Add demonstrations that exhibit the tricky pattern:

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

The first example anchors the straightforward case: genuine enthusiasm is positive. The second exhibits the failure mode directly — cheerful words, hostile meaning, labelled negative — and the brief note about sarcasm tells the model which feature of that example to attend to. Together they define the category boundary far more precisely than the instruction alone did. Notice also the structure: each example is wrapped in its own tags, with `<sample_input>` and `<ideal_output>` distinguishing the two halves, and the real input sits in a differently named tag so it cannot be confused with a demonstration. This is the previous lesson's XML technique doing essential work — in a prompt full of examples, clear delimiters are what keep "things to imitate" separate from "the thing to process".

## When examples help most

Reach for examples when:

- **Corner cases and edge scenarios** decide correctness — sarcasm, ambiguous phrasing, inputs that look like one category but belong to another. Examples drawn from your actual failure cases are the highest-value kind.
- **The output format is complex**, such as a particular JSON structure with specific fields, nesting, and value conventions. One concrete instance communicates the schema more reliably than a prose description of it.
- **Style or tone matters** and is hard to name — the exact register of a support reply, the density of a summary, how much hedging is acceptable. Demonstration captures the gestalt.
- **Inputs are ambiguous** and you have a policy for resolving them. The example silently encodes the policy: this kind of input gets that kind of answer.

Conversely, if the task is unambiguous and the format trivial, examples add tokens without information. Let evaluation failures tell you where they are needed.

## One-shot versus multi-shot

One example establishes the basic pattern: the format, the style, the mapping's general shape. That is often enough when the task is uniform. Multiple examples earn their cost when the input space has distinct regions — several categories to distinguish, several edge cases to cover, or several legitimately different shapes of valid response that you want the model to know are all acceptable. A sentiment classifier with both straightforward and sarcastic cases needs at least one of each; a classifier with a neutral category needs that shown too, or the model may never predict it.

Balance matters in multi-shot sets. If three of your four examples are positive, you have implicitly taught a prior that most inputs are positive, and borderline cases will tilt that way. Cover the categories and difficulty levels in proportions that reflect the judgement you want, not merely the examples you happened to have lying around. And keep examples relevant: a demonstration from a different task or domain teaches patterns you do not want generalised.

## Mining examples from evaluations

Where do good examples come from? The evaluation loop you have been running is a ready-made source. Its report contains, for every test case, the input, the output your prompt produced, and a score with reasoning. Sort by score and take the best: outputs that earned a 10, or the highest available marks, are verified demonstrations of exactly what you want, on inputs from exactly your distribution. Pair such an output with its input and insert it into the prompt as an example.

This closes a loop: evaluation exposes weaknesses, techniques fix the common ones, then the best outputs become examples teaching the target directly. Harvested examples also guarantee realism — genuine length and texture, rather than a hand-written ideal in a style the model finds unnatural to reproduce.

Two cautions. First, verify a harvested example before enshrining it: a high score from a model grader is strong evidence, not proof, and a subtle flaw in the example will be faithfully imitated. Second, refresh examples when the task changes; a demonstration of last month's format actively teaches the wrong pattern after a redesign.

## Explain why the example is good

Do not drop an input/output pair into the prompt without comment. A short note after the ideal output, saying what makes it exemplary, directs the model's generalisation toward the features you care about:

```text
<ideal_output>
{the harvested meal plan}
</ideal_output>

This output is ideal because it states the day's calorie total,
breaks down the macronutrients, gives gram portions and meal times,
and uses only foods compatible with the athlete's restrictions.
```

Without the note, the model must guess which properties of the example are the essential ones — it might imitate the surface layout while missing the restriction compliance that actually earned the score. The explanation converts the example from a pattern to copy into a standard to meet, and it echoes your guidelines, reinforcing them from a second direction. The same applies to the sarcasm case: naming sarcasm as the thing to watch for is what makes the negative example instructive rather than merely confusing.

## Best practices, gathered

- **Structure examples with XML tags**, separating sample input from ideal output, and both from the real input.
- **Announce what you are showing** — a line making clear that an example input with an ideal response follows, so the model treats it as a demonstration rather than as material to process.
- **Target your common failure cases.** Examples should be chosen to fix observed errors, not to decorate the prompt.
- **Explain why each ideal output is ideal**, naming the properties to generalise.
- **Keep examples relevant and balanced** across categories and difficulty, in proportion to the behaviour you want.
- **Harvest from evaluation reports** where possible, verify before use, and retire examples when the task changes.

The through-line of this lesson is that demonstration is a distinct channel of information from instruction. Instructions state rules; examples exhibit judgement. When a requirement resists being stated — a tone, a boundary, a format, a way of handling the ambiguous case — stop writing longer instructions and show CLD what you mean. It is often the single most effective change you can make, and the evaluation loop will confirm it.

## Key takeaways

- One-shot prompting supplies a single input/output demonstration; multi-shot supplies several to cover categories and edge cases.
- Examples show rather than tell, capturing tone, format, and category boundaries that prose instructions describe poorly.
- Corner cases like sarcasm are the canonical use: pair a straightforward example with one exhibiting the tricky pattern, and name the feature to attend to.
- Wrap examples in XML tags — `<sample_input>`, `<ideal_output>` — and keep the real input in a distinct tag.
- Harvest examples from your highest-scoring evaluation outputs, verify them, and keep the set balanced and relevant.
- Always explain why an ideal output is ideal, so the model generalises the right properties.

---

[← Previous: Structure with XML tags](../18-structure-with-xml-tags/README.md) · [Back to module index](../../README.md) · [Next: Introducing tool use](../20-introducing-tool-use/README.md)
