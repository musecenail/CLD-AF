# Lesson 18: Being specific

**Source:** [Being specific — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/being-specific)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain why underspecified prompts produce high-variance output.
- Distinguish quality guidelines (what the output should be) from process steps (how to produce it).
- Add guidelines to the meal-plan prompt and measure the improvement.
- Decide when a task deserves process steps instead of, or in addition to, guidelines.

In this lesson, you will see one of the most effective ways to improve your results: be specific about what you want. Instead of leaving everything to CLD's interpretation, you give clear guidelines or steps that steer it toward the kind of output you are looking for.

Think about it this way. Suppose you ask CLD to write a short story about a character who discovers a hidden talent. Almost everything is undecided. The story might run 200 words or 2,000. It might focus on one character or introduce five. Its structure could vary wildly. CLD will choose, fluently and confidently, and its choices will differ from run to run. In a chat, that variety can be charming. In an application, it is variance, and variance is what makes outputs fail your criteria in ways you cannot predict.

Being specific means making those choices yourself, in the prompt, so CLD spends its effort on execution rather than on guessing your intent. Add specific guidelines, and you shape the output to match your needs much more closely.

## Two Types of Guidelines

There are two main approaches to being specific, and you will often see both used together in professional applications. Let's take them one at a time.

### Quality Guidelines

The first type lists qualities the finished output should have. For the story, your guidelines might control:

- **Length:** keep the story under 1,000 words.
- **Structure:** include a clear action that reveals the character's talent.
- **Content:** include at least one supporting character.

Notice that each guideline pins down one dimension that used to be a coin flip: length, structure, cast. Guidelines are declarative. They describe the destination, not the route, and CLD stays free to decide how to get there. That is usually what you want, because the model is good at routes, and over-constraining its process can crowd out better ideas.

Good guidelines share three traits. They are **checkable**, so you could verify compliance by reading the output, which also means your grader can. They are **concrete**, so "under 1,000 words" beats "not too long." And they are **complete with respect to your criteria**: if your evaluation checks for something, your guidelines should ask for it. A criterion with no corresponding guideline is a trap you set for your own prompt.

### Process Steps

The second type gives CLD specific steps to follow, so it works through the problem systematically. For the same story, you might say:

1. Brainstorm three talents that would create dramatic tension.
2. Choose the most interesting talent.
3. Outline a pivotal scene in which the talent is revealed.
4. Brainstorm three types of supporting character who could raise the stakes of the discovery.

Nothing here describes the final story's properties directly. Instead, the steps force a wider search before commitment: generate options, compare them, then build. This is the prompt equivalent of showing your work. It changes the computation, not just the formatting.

Here is the distinction worth memorizing: **quality guidelines control what the output looks like, while process steps control how CLD arrives at that output.**

## Real-World Testing

Let's see how this works in practice on the meal-plan prompt. The clear-and-direct version scored about 3.92. Now add guidelines that mirror the grading criteria:

```python
def run_prompt(prompt_inputs):
    prompt = f"""
    Generate a one-day meal plan for an athlete that respects their dietary restrictions.

    - Height: {prompt_inputs["height"]}
    - Weight: {prompt_inputs["weight"]}
    - Goal: {prompt_inputs["goal"]}
    - Dietary restrictions: {prompt_inputs["restrictions"]}

    Guidelines:
    1. State an accurate calorie total for the day.
    2. Show the amounts of protein, fat, and carbohydrates.
    3. Say what time each meal should be eaten.
    4. Choose only foods that fit the restrictions.
    5. Give every portion size in grams.
    6. Keep costs down if the inputs mention a budget.
    """
    messages = []
    add_user_message(messages, prompt)
    return chat(messages)
```

When this was tested against the version without guidelines, the evaluation score improved from 3.92 to about 7.86, more than doubling. That should not surprise you. Most of the earlier failures were omissions, such as no calorie total, no macros, and vague portions, and each guideline directly removes one omission. Specificity is unglamorous, and it is where most of the score lives.

The process-steps variant was tested too: tell CLD to work out the calorie target first, then derive the macros, then plan the meal timing, then choose the foods. That also improved things a great deal, scoring about 7.3, slightly behind guidelines on this task. Notice the lesson in that comparison. Both techniques work, guidelines are the better default for output-shaped tasks, and your evaluation, not folklore, should arbitrate on your task.

## When to Provide Steps

Quality guidelines work well for most prompts, but consider adding process steps when you are dealing with:

- **Troubleshooting hard problems**, where jumping to the first plausible cause is the failure mode.
- **Decision making**, where options need to be generated and compared before you choose.
- **Critical thinking**, where CLD should attack its own conclusion.
- **Any situation where you want to force a wider view** before narrowing, such as analysis, diagnosis, or strategy.

For example, suppose you ask CLD for a one-page decision report on why a sales team's numbers dropped 30% last quarter. A bare prompt invites it to seize on one explanation. Process steps can force breadth first, so it considers market conditions, individual performance, organizational changes, and customer feedback, then weighs the evidence, then recommends. The steps do not guarantee the right answer, but they prevent the most common wrong one: the first answer.

Here is a practical rule. If your failures look like *missing pieces*, add guidelines. If they look like *premature conclusions*, add steps. If you see both, add both: guidelines for the shape of the deliverable, steps for the thinking that fills it.

As you write guidelines, keep a few habits in mind. Mirror your criteria, so every graded property appears as a guideline in similar words. Use numbers, because lengths, counts, units, and ranges beat adjectives. State constraints positively where you can; "choose only foods that fit the restrictions" is easier to comply with than a list of prohibitions. Keep the list scannable, numbered with one requirement per line, since a paragraph of requirements hides items from CLD and from you. And do not over-specify: twenty guidelines start to conflict and dilute each other, and if everything is mandatory, nothing is prioritized. Add guidelines in response to observed failures, measured one batch at a time. Guidelines earned from evidence beat guidelines imagined in advance.

The key insight is that being specific gives you consistent, high-quality results instead of leaving everything to chance. Whether you use quality guidelines, process steps, or both, you are giving CLD a clear framework to work within.

## Key takeaways

- Underspecification is variance; specificity is how you remove coin flips.
- Quality guidelines describe the output; process steps describe the route.
- Guidelines are the default and doubled the example score (3.92 → ~7.86); steps also helped (~7.3).
- Use steps for hard problems, decisions, and critical thinking — anywhere premature conclusions are the risk.
- Make guidelines checkable, numeric, and aligned with your grading criteria.

---

[← Previous: Being clear and direct](../17-being-clear-and-direct/README.md) · [Module index](../../README.md) · [Next: Structure with XML tags →](../19-structure-with-xml-tags/README.md)
