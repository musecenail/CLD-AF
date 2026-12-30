# Lesson 18: Being specific

**Source:** [Being specific — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/being-specific)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain why underspecified prompts produce high-variance output.
- Distinguish quality guidelines (what the output should be) from process steps (how to produce it).
- Add guidelines to the meal-plan prompt and measure the improvement.
- Decide when a task deserves process steps instead of, or in addition to, guidelines.

## Specificity removes coin flips

Ask CLD to "write a short story about a character who discovers a hidden talent" and almost everything is undecided: 200 words or 2,000, one character or five, which structure, what tone. CLD will choose, fluently and confidently, and its choices will differ run to run. In a chat that variety can be charming. In an application it is variance, and variance is what makes outputs fail your criteria in ways you cannot predict.

Being specific means making those choices yourself, in the prompt, so the model spends its effort on execution rather than on guessing your intent. There are two distinct ways to do it, and professional prompts often use both.

## Quality guidelines: specify the output

Quality guidelines list properties the finished output must have. For the story, that might be:

- Keep it under 1,000 words.
- Include a clear action that reveals the character's talent.
- Include at least one supporting character.

Each guideline pins down one dimension that was previously a coin flip: length, structure, cast. Guidelines are declarative — they describe the destination, not the route. CLD remains free to decide how to get there, which is usually what you want: the model is good at routes, and over-constraining its process can crowd out better ideas.

Good guidelines share three traits. They are **checkable** — you could verify compliance by reading the output, which also means your grader can. They are **concrete** — "under 1,000 words" beats "not too long." And they are **complete with respect to your criteria** — if your evaluation checks for something, your guidelines should ask for it. A criterion with no corresponding guideline is a trap you set for your own prompt.

## Process steps: specify the route

Process steps tell CLD how to work through the problem, in order. For the same story:

1. Brainstorm three talents that would create dramatic tension.
2. Pick the most interesting one.
3. Outline a pivotal scene that reveals the talent.
4. Brainstorm three supporting-character types that raise the stakes of the discovery.

Nothing here describes the final story's properties directly. Instead, the steps force a wider search before commitment: generate options, compare, then build. This is the prompt equivalent of "show your work" — it changes the computation, not just the formatting. The summary distinction is worth memorizing: **quality guidelines control what the output looks like; process steps control how CLD arrives at it.**

## Testing guidelines on the meal plan

Back to the running example. The clear-and-direct prompt scored about 3.92. Now add guidelines that mirror the grading criteria:

```python
def run_prompt(prompt_inputs):
    prompt = f"""
    Generate a one-day meal plan for an athlete that meets their dietary restrictions.

    - Height: {prompt_inputs["height"]}
    - Weight: {prompt_inputs["weight"]}
    - Goal: {prompt_inputs["goal"]}
    - Dietary restrictions: {prompt_inputs["restrictions"]}

    Guidelines:
    1. Include an accurate daily calorie amount.
    2. Show protein, fat, and carbohydrate amounts.
    3. Specify when to eat each meal.
    4. Use only foods that fit the restrictions.
    5. List all portion sizes in grams.
    6. Keep it budget-friendly if the inputs mention a budget.
    """
    messages = []
    add_user_message(messages, prompt)
    return chat(messages)
```

Re-running the same evaluation lifted the average score from 3.92 to about 7.86 — roughly doubling it. That should not surprise: most of the earlier failures were omissions (no calorie total, no macros, vague portions), and each guideline directly removes one omission. Specificity is unglamorous, and it is where most of the score lives.

The process-steps variant was also tested: instruct CLD to first calculate the calorie target, then derive macros, then plan meal timing, then choose foods. That scored about 7.3 — also a large improvement over 3.92, slightly behind guidelines on this task. The comparison teaches the right lesson: both techniques work, guidelines are the better default for output-shaped tasks, and your evaluation, not folklore, should arbitrate on your task.

## When process steps earn their place

Reach for process steps when the risk is not omission but shallow reasoning:

- **Troubleshooting hard problems**, where jumping to the first plausible cause is the failure mode.
- **Decision making**, where options must be generated and compared before choosing.
- **Critical thinking**, where the model should attack its own conclusion.
- **Any task where you want a wider view** before narrowing — analysis, diagnosis, strategy.

The lesson's example: a one-page decision report on why a sales team's numbers dropped 30% last quarter. A bare prompt invites CLD to seize on one explanation. Process steps can force breadth first — consider market conditions, individual performance, organizational changes, and customer feedback — then weigh evidence, then recommend. The steps do not guarantee the right answer, but they prevent the most common wrong one: the first answer.

A practical rule: if failures look like *missing pieces*, add guidelines. If failures look like *premature conclusions*, add steps. If both, add both — guidelines for the deliverable's shape, steps for the thinking that fills it.

## Writing guidelines that work

- **Mirror your criteria.** Every graded property should appear as a guideline, in similar words.
- **Use numbers.** Lengths, counts, units, and ranges beat adjectives.
- **State constraints positively where possible.** "Use only foods that fit the restrictions" is easier to comply with than a list of prohibitions.
- **Keep the list scannable.** Numbered, one requirement per line. A paragraph of requirements hides items from both CLD and you.
- **Do not over-specify.** Twenty guidelines start to conflict and dilute each other. If everything is mandatory, nothing is prioritized. Add guidelines in response to observed failures, measured one batch at a time.

That last point connects back to the iteration loop: read the evaluation report, find the recurring failure, add the guideline that addresses it, re-measure. Guidelines earned from evidence beat guidelines imagined in advance.

## Key takeaways

- Underspecification is variance; specificity is how you remove coin flips.
- Quality guidelines describe the output; process steps describe the route.
- Guidelines are the default and doubled the example score (3.92 → ~7.86); steps also helped (~7.3).
- Use steps for hard problems, decisions, and critical thinking — anywhere premature conclusions are the risk.
- Make guidelines checkable, numeric, and aligned with your grading criteria.

---

[← Previous: Being clear and direct](../17-being-clear-and-direct/README.md) · [Module index](../../README.md) · [Next: Structure with XML tags →](../19-structure-with-xml-tags/README.md)
