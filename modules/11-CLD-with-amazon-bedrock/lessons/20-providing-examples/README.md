# Lesson 20: Providing examples

**Source:** [Providing examples — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/providing-examples)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain one-shot and multi-shot prompting and when each is appropriate.
- Structure examples with XML tags so CLD can tell sample from task.
- Use examples to teach corner cases that prose instructions handle badly.
- Mine your evaluation report for high-scoring outputs to reuse as examples.
- Annotate examples with why they are good.

## Showing beats telling

Some requirements are easy to demonstrate and painful to describe. Exact output formats, tone, classification boundaries, handling of sarcasm — a paragraph of specification gestures at these, while one concrete input/output pair pins them down. Providing examples, called **one-shot prompting** with a single example and **multi-shot prompting** with several, is among the most effective techniques in this section precisely because it replaces interpretation with imitation.

Consider sentiment classification: label a short post "Positive" or "Negative." Most posts are easy. The hard ones are sarcastic — praise-shaped sentences whose meaning is the opposite, like celebrating a flight delay. An instruction saying "watch out for sarcasm" helps a little; CLD still has to guess where you draw the line. An example draws the line for you:

```text
Be especially careful with posts that contain sarcasm.

For example:

<sample_input>
Oh yeah, I really needed a flight delay tonight. Excellent!
</sample_input>

<ideal_output>
Negative
</ideal_output>
```

Now the boundary is concrete: surface-positive wording plus an obviously bad event equals Negative. CLD generalizes from the demonstrated judgment far more reliably than from the abstract warning.

## Anatomy of a good example block

Three elements make examples work:

1. **A clear introduction.** Say what you are showing: that this is a sample input with its ideal response. Without the framing, CLD may treat the example as part of the task — answering the sample instead of the real input.
2. **XML structure.** `<sample_input>` and `<ideal_output>` tags delimit the pair, applying the previous lesson. With several examples, wrap them in an outer `<examples>` block so the whole set reads as reference material.
3. **A representative, correct pair.** The output must be exactly what you would want for that input, in the exact format you want it. CLD imitates format faithfully — including your mistakes. A sloppy example teaches sloppiness with great reliability.

Then present the real input, clearly separated, after the examples. Order matters: examples first establish the pattern; the task last is what CLD acts on.

## Corner cases are the point

If examples only covered easy cases, they would add little — CLD already handles those. Their value concentrates at the edges:

- **Ambiguous classifications** (sarcasm, mixed sentiment, borderline categories).
- **Complex output formats** (nested JSON, specific report layouts, exact label vocabularies).
- **Judgment calls** (what counts as "urgent," how much detail is enough).

Choose examples that cover your most important use cases *and* the cases your evaluation shows CLD getting wrong. That second source is the systematic one: every recurring failure in the report is a candidate example. One example per failure mode is usually enough; ten near-identical examples mostly burn tokens. Multi-shot earns its cost when the boundary is genuinely multi-dimensional — say, sarcasm, understatement, and mixed reviews each need their own demonstration.

## Mining examples from your evaluation

You do not have to author examples from scratch. Your evaluation report already contains outputs your grader scored. Find the highest-scoring ones — ideally a 10, or whatever your best is — and promote that input/output pair into the prompt as an example. This closes a satisfying loop: evaluation discovers what good looks like, and examples teach the prompt to reproduce it.

Two cautions. First, verify the promoted output yourself; a grader can occasionally award a high score to a flawed output, and baking that flaw into every future prompt is worse than no example. Second, remember the example now lives in the prompt for every call, costing input tokens each time. One excellent example is cheap insurance; five long ones need to justify their rent in the evaluation score.

## Explaining why the example is good

An example shows *what*; a short annotation adds *why*, and the why helps CLD generalize to inputs that differ from the sample:

```text
<ideal_output>
[the example meal plan]
</ideal_output>

This plan is a good example because it is clearly structured by meal,
gives exact foods and quantities, and matches the athlete's goal and
restrictions without including any restricted food.
```

Keep annotations brief and focused on the properties you care about — the same properties your guidelines and criteria name. You are effectively telling CLD which features of the example are the lesson and which are incidental. Without that guidance, CLD might imitate an incidental feature (the specific foods, say) instead of the structural ones (portions, timing, restriction compliance).

## Examples in the meal-plan prompt

Assembled, the running prompt now stacks all four techniques: a clear direct commission, specific guidelines, tagged input, and a worked example drawn from a top-scoring evaluation output:

```python
def run_prompt(prompt_inputs):
    prompt = f"""
    Generate a one-day meal plan for an athlete that meets their dietary restrictions.

    <athlete_information>
    - Height: {prompt_inputs["height"]}
    - Weight: {prompt_inputs["weight"]}
    - Goal: {prompt_inputs["goal"]}
    - Dietary restrictions: {prompt_inputs["restrictions"]}
    </athlete_information>

    Guidelines:
    1. Include an accurate daily calorie amount.
    2. Show protein, fat, and carbohydrate amounts.
    3. Specify when to eat each meal.
    4. Use only foods that fit the restrictions.
    5. List all portion sizes in grams.
    6. Keep it budget-friendly if the inputs mention a budget.

    Here is an example of a well-structured plan for a different athlete:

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

Note the example athlete differs from any test case. Examples should teach the pattern, not leak an answer.

## Best practices

- Structure examples with XML tags and introduce them explicitly.
- Choose representative examples plus corner cases from your failure analysis.
- Promote verified top-scoring evaluation outputs instead of inventing examples.
- Annotate why each example is good, naming the properties that matter.
- Re-measure after adding examples; keep only what the score justifies, since examples cost tokens on every call.

## Key takeaways

- One-shot and multi-shot prompting teach by demonstration; imitation beats interpretation.
- Examples shine on corner cases, complex formats, and judgment boundaries.
- Frame and tag examples so they are never confused with the real task.
- Mine your evaluation report for examples, verify them, and explain why they are good.

---

[← Previous: Structure with XML tags](../19-structure-with-xml-tags/README.md) · [Module index](../../README.md) · [Next: Introducing tool use →](../21-introducing-tool-use/README.md)
