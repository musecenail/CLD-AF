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

Providing examples is one of the most effective prompt engineering techniques you will use.

You give CLD sample input/output pairs and let it generalize the pattern. One example is one-shot prompting. Several examples are multi-shot prompting.

In the last few lessons you told CLD what to do: a clear instruction, specific guidelines, structured inputs. Now you take the complementary approach and show it.

Reach for examples when the behavior you want is easier to recognize than to describe.

## How Examples Work

Start with sentiment analysis. You want CLD to categorize whether a tweet is positive or negative, with the tweet wrapped in tags and the answer constrained to one word.

That sounds straightforward, until sarcasm arrives. A tweet praising a film as the best since a famously terrible one looks glowing on the surface. In intent, it is a pan.

You could add a guideline telling CLD to watch out for sarcasm. That helps a little. Show CLD a sarcastic tweet labeled Negative and you teach the pattern directly.

## Adding Examples to Your Prompt

Build each example from three parts: a brief introduction saying what follows, the sample input in tags, and the ideal output in tags.

```text
Here is an example input with an ideal response:

<sample_input>
Great game tonight, best seats we've ever had!
</sample_input>

<ideal_output>
Positive
</ideal_output>
```

Your introduction frames the block, so CLD does not mistake your sample for the real input.

Your tags — building on the last lesson — separate input from output cleanly. That matters most when either side is long or structured.

And your ideal output is exactly what you want produced for real inputs: same format, same length, same style.

Expect CLD to imitate your example output, including its quirks. So make that output flawless.

Add a second example with the opposite label and your classification boundary sharpens. That is multi-shot prompting: a small, curated set of demonstrations that collectively define your task.

## Handling Corner Cases

Spend your examples where CLD is most likely to err. For sentiment, that means sarcasm, so call it out explicitly and demonstrate it:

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

Generalize that pattern. Find the inputs your evaluation shows CLD fumbling — ambiguous cases, boundary conditions, unusual formats, domain-specific conventions — and put your examples there.

Ten examples of easy cases teach less than three examples of hard ones. Each additional example should cover a different failure mode, not repeat the same lesson.

That is where multi-shot prompting earns its name.

## Complex Output Formats

The harder your output format is to describe, the more examples help you.

Think of a JSON object with nested fields. A report with a particular section order and tone. A meal plan with calories, macros, gram portions, and timing.

Describing all of that in guidelines takes a paragraph and still leaves ambiguity. One ideal specimen settles format, ordering, units, and style in a single glance.

Use examples to complement your guidelines, not to replace them. Your guidelines state the rules. Your example shows a result that satisfies all of them at once.

Keep the two consistent. If a guideline says portions in grams and your example shows cups, you give CLD contradictory signals. Write your guidelines first, then make sure your example is a perfect citizen of them.

## Finding Good Examples from Evaluations

You do not have to invent your examples from scratch. Your evaluation pipeline has already generated hundreds of outputs and scored them.

Open the HTML report. Find your highest-scoring outputs — the 10s, or the best you have — and lift those input/output pairs into your prompt as examples.

This loop is quietly powerful. Your evaluation identifies what "perfect" looks like for your specific task, with your specific criteria. Your example then teaches CLD to reproduce that standard on new inputs.

It also guarantees your example is realistic: a real input shape with a genuinely achievable output, rather than an idealized specimen CLD cannot match.

Take two cautions when you mine. First, read the output before you promote it. A high score means it satisfied your grader; confirm it also satisfies you.

Second, do not mine from the same cases you will later evaluate on and then celebrate the score. That is teaching to the test. Hold out fresh cases for measurement.

## Adding Context to Examples

Your example shows what good looks like. Add a sentence of reasoning after it and you explain why. Together, the two are stronger than either alone:

```text
</ideal_output>

This meal plan is well-structured, gives exact foods and quantities,
and fits the athlete's goal and restrictions.
```

Your annotation directs CLD's attention to the qualities that matter — structure, quantification, constraint compliance — instead of leaving it to infer which features of your example are essential and which are incidental.

Keep your annotations short and focused on your graded properties. You are highlighting a pattern, not writing an essay.

Now assemble everything from this section into your meal-plan prompt: clear instruction, tagged athlete information, numbered guidelines, and one ideal meal plan as an example with a brief annotation.

In code, your example is just a constant string in your template:

```python
EXAMPLE_BLOCK = """Here is an example input with an ideal response:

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


def with_example(prompt: str) -> str:
    return f"{prompt}\n{EXAMPLE_BLOCK}"
```

Notice that your example input differs from any real test case — a different athlete, a different restriction. CLD learns the pattern rather than memorizing an answer.

## Best Practices

Collect the rules before you move on:

- **Structure with XML tags** — `<sample_input>` and `<ideal_output>`, introduced in plain words.
- **Start with one shot**, evaluate, and add examples only where failures persist.
- **Spend examples on edge cases**, each covering a distinct failure mode.
- **Mine top-scoring evaluation outputs** for realistic examples; verify them yourself; keep test data held out.
- **Annotate why the example is ideal**, briefly, tied to your criteria.
- **Keep examples consistent with your guidelines** — contradictions confuse more than they teach.
- **Iterate.** Examples are prompt code, so measure their effect like any other change, and watch your token cost, because examples ride along on every request.

You are showing rather than telling. Instead of describing every nuance of what you want, you demonstrate it directly, and your prompts become more reliable for it.

## Key takeaways

- Examples demonstrate behavior that is hard to describe; one-shot for format, multi-shot for boundaries and corner cases.
- Tag sample inputs and ideal outputs, introduce them clearly, and make the ideal output flawless — the model will imitate it.
- Target examples at observed failures, especially edge cases like sarcasm.
- Your evaluation report is an example mine: promote verified top scorers, but never grade on cases you taught from.
- A short note on why an example is ideal reinforces the qualities that matter.

---

**Previous:** [Lesson 19: Structure with XML Tags](../19-structure-with-xml-tags/README.md) · **Next:** [Lesson 21: Introducing Tool Use](../21-introducing-tool-use/README.md) · [Back to Module 12 index](../../README.md)
