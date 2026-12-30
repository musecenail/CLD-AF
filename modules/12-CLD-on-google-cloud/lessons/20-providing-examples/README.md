# Lesson 20: Providing Examples

> **Source:** [Providing examples — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/providing-examples)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain one-shot and multi-shot prompting and when each is appropriate.
- Structure examples with XML tags so input/output pairs are unambiguous.
- Target examples at corner cases the model would otherwise get wrong.
- Mine your evaluation reports for high-scoring outputs to use as examples.
- Annotate examples with reasoning about why they are ideal.

## Show, don't just tell

The previous lessons told CLD what to do: clear instruction, specific guidelines, structured inputs. Examples take the complementary approach — demonstrate the desired behavior with sample input/output pairs and let the model generalize the pattern. One example is *one-shot* prompting; several are *multi-shot*. It is among the most effective techniques in this section, particularly for behavior that is easier to recognize than to describe.

Consider sentiment classification. The prompt asks whether a tweet is positive or negative, with the tweet wrapped in tags and the answer constrained to one word. Straightforward — until sarcasm arrives. A tweet praising a film as the best since a famously terrible one is, on its surface, glowing; in intent, it is a pan. A guideline like "watch out for sarcasm" helps a little. An example of sarcastic text labeled Negative teaches the pattern directly.

## Anatomy of an example block

A well-formed example has three parts: a brief introduction saying what follows, the sample input in tags, and the ideal output in tags.

```text
Here is an example input with an ideal response:

<sample_input>
Great game tonight, best seats we've ever had!
</sample_input>

<ideal_output>
Positive
</ideal_output>
```

The introduction frames what the block is, so the model does not mistake the sample for the real input. The tags — building on the previous lesson — separate input from output cleanly, which matters most when either side is long or structured. And the output is exactly what you want produced for real inputs: same format, same length, same style. Whatever your example output looks like, expect the model's real outputs to imitate it, including its quirks. Make the example output flawless.

Add a second example with the opposite label and the classification boundary sharpens. That is multi-shot prompting: a small, curated set of demonstrations that collectively define the task.

## Aim examples at corner cases

Examples are most valuable where the model is most likely to err. For sentiment, that is sarcasm, so the prompt calls it out explicitly and demonstrates it:

```text
Be especially careful with tweets that contain sarcasm.

For example:

<sample_input>
Oh yeah, I really needed a flight delay tonight. Excellent!
</sample_input>

<ideal_output>
Negative
</ideal_output>
```

The pattern generalizes: find the inputs your evaluation shows the model fumbling — ambiguous cases, boundary conditions, unusual formats, domain-specific conventions — and spend your examples there. Ten examples of easy cases teach less than three examples of hard ones. This is also where multi-shot earns its name: each additional example should cover a *different* failure mode, not repeat the same lesson.

## Examples for complex formats

The harder your output format is to describe, the more examples help. A JSON object with nested fields, a report with a particular section order and tone, a meal plan with calories, macros, gram portions, and timing — describing all of that in guidelines takes a paragraph and still leaves ambiguity. One ideal specimen settles format, ordering, units, and style in a single glance.

This complements rather than replaces guidelines. Guidelines state the rules; the example shows a result that satisfies all of them at once. When the two conflict — a guideline says portions in grams, the example shows cups — the model gets contradictory signals, so keep them consistent. In practice, write the guidelines first, then make sure your example is a perfect citizen of them.

## Mining examples from your evaluations

You do not have to invent examples from scratch. Your evaluation pipeline has already generated hundreds of outputs and scored them. Open the report, find the highest-scoring outputs — the 10s, or the best available — and lift those input/output pairs into the prompt as examples.

This is a quietly powerful loop. The evaluation identifies what "perfect" looks like for your specific task, with your specific criteria; the example then teaches the model to reproduce that standard on new inputs. It also guarantees the example is realistic — a real input shape with a genuinely achievable output — rather than an idealized specimen the model cannot match.

Two cautions when mining. First, read the output before promoting it; a high score means it satisfied the grader, and you should confirm it also satisfies you. Second, do not mine from the same cases you will later evaluate on and then celebrate the score — that is teaching to the test. Hold out fresh cases for measurement.

## Explain why the example is ideal

An example shows *what* good looks like. A sentence of reasoning after it explains *why*, and the combination is stronger than either alone:

```text
</ideal_output>

This meal plan is well-structured, gives exact foods and quantities,
and fits the athlete's goal and restrictions.
```

The annotation directs the model's attention to the qualities that matter — structure, quantification, constraint compliance — instead of leaving it to infer which features of the example are essential and which are incidental. Keep annotations short and focused on the graded properties; you are highlighting the pattern, not writing an essay.

## Putting it into the meal-plan prompt

Assembled with everything from this section, the prompt now reads: clear instruction, tagged athlete information, numbered guidelines, and one ideal meal plan as an example with a brief annotation. In code, the example is just a constant string in the template:

```python
EXAMPLE = """Here is an example input with an ideal response:

<sample_input>
- Height: 172 cm
- Weight: 64 kg
- Goal: build endurance
- Dietary restrictions: vegetarian
</sample_input>

<ideal_output>
Daily total: 2,850 kcal — Protein 128 g, Fat 86 g, Carbohydrate 398 g
07:00 Breakfast: 90 g oats, 250 g Greek yogurt, 120 g berries
...
</ideal_output>

This plan states the daily calorie total and macros up front, quantifies
every portion in grams, times each meal, and respects the restriction.
"""
```

Note the example input differs from any real test case — different athlete, different restriction — so the model learns the pattern rather than memorizing an answer.

## Best practices, collected

- **Structure with XML tags** — `<sample_input>` and `<ideal_output>`, introduced in plain words.
- **Start with one shot**, evaluate, and add examples only where failures persist.
- **Spend examples on edge cases**, each covering a distinct failure mode.
- **Mine top-scoring evaluation outputs** for realistic examples; verify them yourself; keep test data held out.
- **Annotate why the example is ideal**, briefly, tied to your criteria.
- **Keep examples consistent with your guidelines** — contradictions confuse more than they teach.
- **Iterate**: examples are prompt code; measure their effect like any other change, and watch token cost, since examples ride along on every request.

## Key takeaways

- Examples demonstrate behavior that is hard to describe; one-shot for format, multi-shot for boundaries and corner cases.
- Tag sample inputs and ideal outputs, introduce them clearly, and make the ideal output flawless — the model will imitate it.
- Target examples at observed failures, especially edge cases like sarcasm.
- Your evaluation report is an example mine: promote verified top scorers, but never grade on cases you taught from.
- A short note on why an example is ideal reinforces the qualities that matter.

---

**Previous:** [Lesson 19: Structure with XML Tags](../19-structure-with-xml-tags/README.md) · **Next:** [Lesson 21: Introducing Tool Use](../21-introducing-tool-use/README.md) · [Back to Module 12 index](../../README.md)
