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

When you want better results from CLD, be specific about what you want. Do not leave the important decisions to the model's interpretation.

Give CLD clear guidelines, or give it steps to follow. Either way, you steer it toward the kind of output you actually need.

Try the underspecified version first. Ask CLD to write a short story about a character who discovers a hidden talent, and say nothing else.

You might get 200 words or 2,000. One character or five. Comedy or drama. A revelation scene or a slow build.

None of those choices is wrong. You simply never made them, so CLD makes them for you, differently on every run. You are rolling the dice on what you get back.

That variance is the enemy of a reliable application. In a chat, variety is charming. In a product, the same input shape should produce the same output shape every time, so your downstream code and your users know what to expect.

Being specific means you move decisions out of CLD's discretion and into your prompt, where you make them once, deliberately.

In the last lesson you fixed what the deliverable is. In this lesson you fix what it must contain and how it should be produced.

## Two Types of Guidelines

You have two main ways to be specific, and you will often use them together in professional applications.

One describes the finished output. The other describes how CLD should think before it answers. Learn both, because they solve different problems.

### Quality Guidelines

Start with quality guidelines. These list the attributes your finished output must have. You describe the destination, not the route.

For your short story, you might write guidelines like these:

- Keep the story under 1,000 words.
- Include a clear action that reveals the character's talent.
- Include at least one supporting character.

Each guideline removes one degree of freedom: length, structure, cast. In general, your guidelines will cover length limits, required sections or fields, format, tone, units, and content that must or must not appear.

You will usually find these easy to write, because they come straight from your evaluation criteria. If your grader checks for it, your prompt should ask for it.

Treat quality guidelines as your baseline technique. They help on almost any prompt, they cost you few tokens, and they attack the most common failure mode, which is omission.

When an output is missing something you wanted, ask yourself whether your prompt ever requested it. Usually it did not.

### Process Steps

Now look at the second type. Process steps tell CLD how to think before it produces the final answer. You describe a procedure instead of describing the output:

1. Brainstorm three talents that would create dramatic tension.
2. Pick the most interesting one.
3. Outline a pivotal scene that reveals the talent.
4. Brainstorm three supporting character types who could raise the stakes.

This is not bureaucracy. Left alone, CLD commits to the first plausible idea and elaborates it.

Force it through steps and it generates alternatives, compares them, and only then writes. On tasks where the first idea is rarely the best one, that reliably gives you a better-considered result.

You can also combine the two types. Use process steps to guide the thinking, and quality guidelines to constrain the result. Many production prompts do exactly that.

## Real-World Results

Now watch what specificity does to a real prompt. Take your meal-planning prompt and add guidelines, each one lifted from your evaluation criteria and from the failure patterns in your report:

```python
def build_meal_prompt(athlete: dict) -> str:
    lines = [
        "Generate a one-day meal plan for an athlete "
        "that meets their dietary restrictions.",
        "",
        f"- Height: {athlete['height']}",
        f"- Weight: {athlete['weight']}",
        f"- Goal: {athlete['goal']}",
        f"- Dietary restrictions: {athlete['restrictions']}",
        "",
        "Guidelines:",
        "1. Include an accurate daily calorie total.",
        "2. Show protein, fat, and carbohydrate amounts.",
        "3. Specify when to eat each meal.",
        "4. Use only foods that fit the restrictions.",
        "5. List all portion sizes in grams.",
        "6. Keep it budget-friendly if the inputs mention a budget.",
    ]
    return "\n".join(lines) + "\n"
```

Read those six lines as a contract. Calorie total: required. Macros: required, all three. Timing: required.

Restrictions: a hard constraint, restated as a rule rather than left sitting in your data. Portions: quantified, in a named unit, so "a bowl of rice" becomes "180 g cooked rice." Budget: conditional, handled if it is present.

Your evaluation score more than doubled, from 3.92 to 7.86 out of 10. That is the largest single jump in this section, and you got it from six lines.

The reason is mundane, and it matters. Most of your earlier failures were omissions, and omissions are exactly what guidelines eliminate.

CLD could produce calories, macros, and gram portions all along. Nobody had asked.

A few rules will help you write guidelines that work:

- **Derive them from your criteria.** Every graded property belongs in your prompt as an explicit requirement. If it lives only in your grader, you are testing telepathy.
- **Make each one checkable.** "Portions in grams" can be verified. "Reasonable portions" cannot. Prefer numbers, units, and named sections.
- **Put one requirement on each numbered line.** A numbered list is easy for CLD to follow and easy for you to diff when a guideline changes.
- **State hard constraints as rules, not just data.** Your restrictions appear in the inputs and again as guideline 4. Restating a constraint as an instruction improves compliance.
- **Keep the list short enough to obey.** Six guidelines work. Thirty compete with each other and get partially ignored. If everything is required, nothing is prioritized.

Apply parallel rules to your process steps. Sequence matters, so generate options before you choose. Each step should produce something the next step uses. And your final step should name the deliverable, so the thinking lands in the artifact you wanted.

## When to Use Each Approach

Reach for quality guidelines on almost any prompt you write. They are your baseline for consistent, useful output.

Save process steps for the tasks where they earn their keep:

- **Troubleshooting** complex problems, where you need several causes weighed.
- **Decision-making**, where options and trade-offs need explicit comparison.
- **Critical-thinking tasks**, where a single-pass answer tends to be shallow.
- **Multi-perspective analysis**, where CLD might otherwise explore only the most obvious angle.

Say you ask CLD why a sales team's performance dropped 30% last quarter. Unprompted, it might fixate on one cause.

Give it steps instead. Direct it to examine market conditions, individual performance, organizational changes, and customer feedback before it writes a one-page decision report.

Now your analysis covers ground it would otherwise skip. You are not micromanaging. You are supplying the checklist a good analyst would use anyway.

Do not hear "be specific" as "control every word." It is the opposite. You specify the properties that matter — the ones your evaluation grades and your users depend on — and you leave everything else to CLD.

Your meal plan's foods, ordering, and phrasing remain CLD's choice. Its calories, macros, timing, and units do not. Decide which degrees of freedom are yours, pin those, and let the model be good at the rest.

## Key takeaways

- Underspecified prompts delegate decisions to chance; specificity moves them into the prompt.
- Quality guidelines describe the output's required attributes — length, structure, content, units — and fix omission failures. Use them on nearly every prompt.
- Process steps prescribe thinking before answering; use them for troubleshooting, decisions, and multi-perspective analysis.
- Six guidelines took the meal-plan eval from ~3.92 to ~7.86 — the biggest jump in the section.
- Derive guidelines from evaluation criteria, make them checkable, number them, and restate hard constraints as rules.

---

**Previous:** [Lesson 17: Being Clear and Direct](../17-being-clear-and-direct/README.md) · **Next:** [Lesson 19: Structure with XML Tags](../19-structure-with-xml-tags/README.md) · [Back to Module 12 index](../../README.md)
