# Lesson 20: Providing examples

**Source:** [Providing examples — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/providing-examples)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain one-shot and multi-shot prompting and when each is appropriate.
- Structure examples with XML tags so CLD can tell sample from task.
- Use examples to teach corner cases that prose instructions handle badly.
- Mine your evaluation report for high-scoring outputs to reuse as examples.
- Annotate examples with why they are good.

In this lesson, you will learn one of the most effective prompt engineering techniques you will use: providing examples. The approach is called **one-shot prompting** when you give CLD a single sample and **multi-shot prompting** when you give it several. Either way, you show CLD sample input and output pairs to guide its responses.

Some requirements are easy to demonstrate and painful to describe: exact formats, tone, classification boundaries, sarcasm. A paragraph of specification only gestures at these, while one concrete input/output pair pins them down, replacing interpretation with imitation.

## How Examples Work

Let's look at a sentiment analysis example. Say you want CLD to categorize whether a short post is positive or negative, answering with the label "Positive" or "Negative." Most posts are easy. The challenge is sarcasm. A post that praises a famously terrible film as the finest the author has seen in ages looks positive on the surface, but it is actually sarcastic and negative.

Telling CLD to watch out for sarcasm helps a little, but it still has to guess where you draw the line. An example draws it for you, and CLD generalizes from a demonstrated judgment far more reliably than from an abstract warning.

## Adding Examples to Your Prompt

To handle cases like that, add examples that show CLD exactly how you want it to respond: a clearly positive post labelled "Positive," and a sarcastic one labelled "Negative." Notice the key elements that make an example block work:

1. **A clear introduction.** Tell CLD what you are showing it, for example that what follows is a sample input together with an ideal response. Without that framing, CLD may treat the example as part of the task and answer the sample instead of the real input.
2. **XML tags for structure.** Wrap the pair in `<sample_input>` and `<ideal_output>` tags, applying the previous lesson, so CLD can tell sample from task. With several examples, put them inside an outer `<examples>` block so the whole set reads as reference material.
3. **A concrete, correct pair.** The sample output must be exactly what you would want for that input, in the exact format you want it. CLD imitates format faithfully, including your mistakes, so a sloppy example teaches sloppiness with great reliability.

Then present the real input, clearly separated, after the examples. Order matters: examples first establish the pattern, and the task last is what CLD acts on.

## Handling Corner Cases

For tricky scenarios like sarcasm, you can provide multiple examples, which is multi-shot prompting, and add context that highlights what CLD should watch for:

```text
Pay particular attention to posts that use sarcasm.

Here is an example:

<sample_input>
Oh, wonderful, a flight delay is exactly what I needed tonight!
</sample_input>

<ideal_output>
Negative
</ideal_output>
```

Now the boundary is concrete: surface-positive wording attached to an obviously bad event counts as Negative.

Notice where the value concentrates. Examples covering only easy cases add little, because CLD already handles those; they earn their keep at the edges: ambiguous classifications (sarcasm, mixed sentiment, borderline categories), complex formats (nested JSON, report layouts, exact label vocabularies), and judgment calls such as what counts as "urgent."

Choose examples covering your most important use cases *and* the cases your evaluation shows CLD getting wrong; every recurring failure is a candidate. One example per failure mode is usually enough, while ten near-identical ones mostly burn tokens. Multi-shot earns its cost when the boundary is multi-dimensional, so sarcasm, understatement, and mixed reviews each need a demonstration.

## When to Use Examples

Examples are particularly useful for:

- **Capturing corner cases** or edge scenarios that prose handles badly.
- **Defining complex output formats**, such as a specific JSON structure.
- **Showing CLD exactly what good output looks like**, rather than describing it and hoping.

## Finding Good Examples from Evaluations

You do not have to author examples from scratch. Look through your evaluation HTML report for the highest-scoring outputs, ideally a 10 or your best score, and promote that input/output pair into the prompt. Evaluation discovers what good looks like; examples teach the prompt to reproduce it.

Two cautions. First, verify the output yourself: a grader can occasionally score a flawed output highly, and baking that flaw into every future prompt is worse than no example. Second, the example now costs input tokens on every call. One excellent example is cheap insurance; five long ones must justify their rent in the score.

## Adding Context to Examples

You can make an example even more effective by explaining why it is good. After the example output, add a brief explanation:

```text
<ideal_output>
[the example meal plan]
</ideal_output>

This plan works well because it is organized clearly by meal, gives
exact foods and quantities, and fits the athlete's goal and
restrictions without including any restricted food.
```

An example shows *what*; the annotation adds *why*, helping CLD generalize to inputs that differ from the sample. Keep it brief and focused on the properties your guidelines and criteria name. You are marking which features are the lesson and which are incidental; without that, CLD might imitate the specific foods instead of portions, timing, and restriction compliance.

Let's assemble the running prompt with all four techniques stacked together: a clear, direct commission, specific guidelines, tagged input, and a worked example drawn from a top-scoring evaluation output.

```python
def run_prompt(prompt_inputs):
    prompt = f"""
    Generate a one-day meal plan for an athlete that respects their dietary restrictions.

    <athlete_information>
    - Height: {prompt_inputs["height"]}
    - Weight: {prompt_inputs["weight"]}
    - Goal: {prompt_inputs["goal"]}
    - Dietary restrictions: {prompt_inputs["restrictions"]}
    </athlete_information>

    Guidelines:
    1. State an accurate calorie total for the day.
    2. Show the amounts of protein, fat, and carbohydrates.
    3. Say what time each meal should be eaten.
    4. Choose only foods that fit the restrictions.
    5. Give every portion size in grams.
    6. Keep costs down if the inputs mention a budget.

    Here is a sample input with an ideal response, for a different athlete:

    <sample_input>
    Height: 178 cm, Weight: 82 kg, Goal: build muscle,
    Dietary restrictions: vegetarian
    </sample_input>

    <ideal_output>
    Daily total: 2,950 kcal — Protein 165 g, Fat 90 g, Carbs 380 g
    07:00 Breakfast: oats 90 g, Greek yogurt 200 g, banana 120 g, walnuts 30 g
    ...
    </ideal_output>

    This example is good because it states totals up front, gives exact
    portions and times, and contains no meat.
    """
    messages = []
    add_user_message(messages, prompt)
    return chat(messages)
```

Notice that the example athlete differs from any test case. Examples should teach the pattern, not leak an answer.

## Best Practices

- **Use XML tags** to structure your examples clearly, and introduce them explicitly so CLD knows what you are showing it.
- **Choose representative examples** that cover your most important use cases.
- **Include corner cases** that might trip up the model, drawn from your failure analysis.
- **Promote verified top-scoring evaluation outputs** instead of inventing examples from scratch.
- **Explain why examples are good** when it is not obvious, naming the properties that matter.
- **Re-measure after adding examples**, and keep only what the score justifies, since examples cost tokens on every call.

One-shot and multi-shot prompting will quickly become essential tools in your prompt engineering toolkit, especially when you need consistent, well-formatted outputs or want to handle tricky edge cases reliably.

## Key takeaways

- One-shot and multi-shot prompting teach by demonstration; imitation beats interpretation.
- Examples shine on corner cases, complex formats, and judgment boundaries.
- Frame and tag examples so they are never confused with the real task.
- Mine your evaluation report for examples, verify them, and explain why they are good.

---

[← Previous: Structure with XML tags](../19-structure-with-xml-tags/README.md) · [Module index](../../README.md) · [Next: Introducing tool use →](../21-introducing-tool-use/README.md)
