# Lesson 18: Being Specific

> **Source:** [Being specific — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/being-specific)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain why underspecified prompts produce high-variance output.
- Write quality guidelines that pin down the attributes of the output.
- Write process steps that force the model to consider options before answering.
- Choose between the two — or combine them — based on the task type.
- Apply guidelines to the meal-planning prompt and interpret the score change.

## Underspecification is a dice roll

Ask CLD to write a short story about a character who discovers a hidden talent, with nothing else specified. The result could be 200 words or 2,000. One character or five. Comedy or drama. A revelation scene or a slow build. None of those choices is wrong — the prompt simply never made them, so the model makes them for you, differently every run.

That variance is the enemy of reliable applications. In a chat, variety is charming. In a product, the same input shape should produce the same output shape, every time, so downstream code and users know what to expect. Being specific means moving decisions from the model's discretion into your prompt, where they are made once, deliberately.

The previous lesson fixed *what* the deliverable is. This lesson fixes *what it must contain and how it should be produced*. There are two tools for that, and they work differently.

## Tool 1: quality guidelines

Quality guidelines list attributes the finished output must have. They describe the destination, not the route. For the short story, guidelines might say:

- Keep the story under 1,000 words.
- Include a clear action that reveals the character's talent.
- Include at least one supporting character.

Each guideline removes one degree of freedom: length, structure, cast. Guidelines typically cover things like length limits, required sections or fields, format, tone, units, and content that must (or must not) appear. They are easy to write because they usually come straight from your evaluation criteria — if the grader checks for it, the prompt should ask for it.

Quality guidelines are the baseline technique: they help on almost any prompt, they are cheap in tokens, and they directly attack the most common failure mode, which is omission. When an output is missing something you wanted, the first question to ask is whether the prompt ever requested it. Usually it did not.

## Tool 2: process steps

Process steps prescribe how the model should think before it produces the final answer. Instead of describing the output, you describe a procedure:

1. Brainstorm three talents that would create dramatic tension.
2. Pick the most interesting one.
3. Outline a pivotal scene that reveals the talent.
4. Brainstorm three supporting character types who could raise the stakes.

The point is not bureaucracy. Left alone, the model commits to the first plausible idea and elaborates it. Forced through steps, it generates alternatives, compares them, and only then writes — which reliably produces better-considered output on tasks where the first idea is rarely the best one.

Process steps earn their keep on a recognizable class of tasks:

- **Troubleshooting** complex problems, where several causes must be weighed.
- **Decision-making**, where options and trade-offs need explicit comparison.
- **Critical-thinking tasks**, where a single-pass answer tends to be shallow.
- **Multi-perspective analysis**, where the model might otherwise explore only the most obvious angle.

The lesson's example: asking why a sales team's performance dropped 30% last quarter. Unprompted, the model might fixate on one cause. With steps directing it to examine market conditions, individual performance, organizational changes, and customer feedback before writing a one-page decision report, the analysis covers ground it would otherwise skip. You are not micromanaging; you are supplying the checklist a good analyst would use anyway.

The two tools combine naturally: process steps to think, quality guidelines to constrain the result. Many production prompts use both.

## The meal plan, with guidelines

Applying quality guidelines to the meal-planning prompt — each one lifted from the evaluation criteria and the failure patterns in the report — looks like this:

```python
def meal_plan_prompt(inputs: dict) -> str:
    return f"""Generate a one-day meal plan for an athlete that meets their dietary restrictions.

- Height: {inputs["height"]}
- Weight: {inputs["weight"]}
- Goal: {inputs["goal"]}
- Dietary restrictions: {inputs["restrictions"]}

Guidelines:
1. Include an accurate daily calorie total.
2. Show protein, fat, and carbohydrate amounts.
3. Specify when to eat each meal.
4. Use only foods that fit the restrictions.
5. List all portion sizes in grams.
6. Keep it budget-friendly if the inputs mention a budget.
"""
```

Read the guidelines as a contract. Calorie total: required. Macros: required, all three. Timing: required. Restrictions: hard constraint, restated as a rule rather than left as data. Portions: quantified, in a named unit, so "a bowl of rice" becomes "180 g cooked rice." Budget: conditional, handled if present.

The evaluation score more than doubled, from about **3.92 to 7.86** out of 10. That is the largest single jump in the section, and it came from six lines. The reason is mundane and important: most of the earlier failures were omissions, and omissions are exactly what guidelines eliminate. The model was capable of producing calories, macros, and gram portions all along; nobody had asked.

## Writing guidelines that work

A few practical rules, consistent with what the example demonstrates:

- **Derive guidelines from your criteria.** Every graded property should appear in the prompt as an explicit requirement. If it is only in the grader, you are testing telepathy.
- **Make each guideline checkable.** "Portions in grams" can be verified; "reasonable portions" cannot. Prefer numbers, units, and named sections.
- **One requirement per line, numbered.** A numbered list is easy for the model to follow and easy for you to diff when a guideline changes.
- **State hard constraints as rules, not just data.** Restrictions appear in the inputs *and* as guideline 4. Restating a constraint as an instruction measurably improves compliance.
- **Keep the list short enough to obey.** Six guidelines work. Thirty guidelines compete with each other and get partially ignored; if everything is required, nothing is prioritized.

For process steps, the parallel rules: sequence matters (generate options before choosing), each step should produce something the next step uses, and the final step should name the deliverable so the thinking lands in the artifact you wanted.

## Specificity is not micromanagement

It is tempting to hear "be specific" as "control every word." It is the opposite. You are specifying the properties that matter — the ones your evaluation grades and your users depend on — and leaving everything else to the model. The meal plan's foods, ordering, and phrasing remain CLD's choice; the calories, macros, timing, and units do not. That division is the craft: decide which degrees of freedom are yours, pin those, and let the model be good at the rest.

## Key takeaways

- Underspecified prompts delegate decisions to chance; specificity moves them into the prompt.
- Quality guidelines describe the output's required attributes — length, structure, content, units — and fix omission failures. Use them on nearly every prompt.
- Process steps prescribe thinking before answering; use them for troubleshooting, decisions, and multi-perspective analysis.
- Six guidelines took the meal-plan eval from ~3.92 to ~7.86 — the biggest jump in the section.
- Derive guidelines from evaluation criteria, make them checkable, number them, and restate hard constraints as rules.

---

**Previous:** [Lesson 17: Being Clear and Direct](../17-being-clear-and-direct/README.md) · **Next:** [Lesson 19: Structure with XML Tags](../19-structure-with-xml-tags/README.md) · [Back to Module 12 index](../../README.md)
