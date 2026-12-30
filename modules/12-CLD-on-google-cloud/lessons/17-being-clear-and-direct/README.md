# Lesson 17: Being Clear and Direct

> **Source:** [Being clear and direct — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/being-clear-and-direct)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain why the first line of a prompt carries disproportionate weight.
- Distinguish clarity (simple, unambiguous language) from directness (instruction form, action verbs).
- Rewrite vague, question-shaped prompts into clear task statements.
- Apply the technique to the meal-planning prompt and interpret the score change.

Start with the opening line of your prompt. Nothing else you write carries as much weight, because that line tells CLD what kind of job this is before it reads anything else.

Get that line right and the rest of your prompt has a clear purpose. Get it wrong and CLD spends the whole request guessing at the assignment.

## Being Clear and Direct

You have two principles to apply to that first line: clarity and directness.

Clarity is about the words you choose. Directness is about the form you put them in. Use both, and you leave CLD very little room to misread what you want.

This is also the cheapest improvement in the section. You add no context, no examples, and no extra structure. You simply rewrite one sentence, and the results can change a lot.

## Clear Communication

When you write clearly, you do three things:

- You use plain language that anyone could follow.
- You say exactly what you want, without circling around it.
- You lead with a straightforward statement of the task.

Watch the difference. A vague prompt might wander toward "those things people put on their roofs that use the sun — solar panel things, I think they're called," and never actually name an output.

Write it clearly instead: "Write three paragraphs about how solar panels work."

That version names the action, the deliverable, and the topic. Write. Three paragraphs. How solar panels work. There is nothing left for CLD to interpret.

Here is a test you can use. Hand your first line to a competent colleague. Could they start working without asking a follow-up question?

If they would have to ask what exactly you want, your line is not clear yet. Rewrite it before you add anything else.

Name things by their real names, too. If you want a meal plan, say meal plan. Do not say "food suggestions," and do not ask what someone should eat.

CLD tends to mirror the specificity of your request. Ask for suggestions and you will get a loose list. Ask for a plan and you will get a structured day.

## Direct Instructions

Directness is about grammatical form. Two rules cover most of it.

First, give instructions instead of asking questions. A question invites a conversational reply. An instruction assigns a task with a deliverable.

Second, start with an action verb. Write, create, generate, identify, classify, extract, summarize — pick the verb that names the operation, and put it first.

Compare the two shapes again. Indirect: "I was reading about renewable energy and geothermal sounds neat. What countries use it?"

Your actual request is buried at the end there, and its scope is undefined. How many countries? With what detail?

Now write it directly: "Identify three countries that use geothermal energy. Include generation statistics for each."

Verb first. Quantity specified. Required content named. CLD knows exactly what to produce.

Notice that the direct version also adds two small specifications: three countries, and statistics for each. That is fine. Directness and specificity work well together, and you will go further with specificity in the next lesson.

Questions are not banned from your prompts. They are just weak openers when you want a produced artifact rather than a chat reply.

## Putting It Into Practice

Now try this on the meal-planning prompt you have been evaluating.

Your starting version opens with a question: "What should this person eat?" Then you list the athlete's details underneath.

Replace that opening line with an instruction, and keep everything else the same:

```text
Generate a one-day meal plan for an athlete that meets their dietary restrictions.

- Height: {height}
- Weight: {weight}
- Goal: {goal}
- Dietary restrictions: {restrictions}
```

Read what that new first line tells CLD before it even reaches your inputs:

- **Action:** generate — produce an artifact, do not discuss.
- **Deliverable:** a meal plan — a structured schedule of meals, not general advice.
- **Scope:** one day — bounded, not a week and not a lifestyle essay.
- **Subject:** an athlete — portions and calories should reflect training demands.
- **Constraint:** dietary restrictions must be met, flagged up front before the details arrive.

Every one of those signals was missing or only implied in the question version. Your inputs did not change at all. Only the framing did.

In code, you are changing one line of your template:

```python
def build_meal_prompt(athlete: dict) -> str:
    opening = (
        "Generate a one-day meal plan for an athlete "
        "that meets their dietary restrictions."
    )
    details = "\n".join(
        f"- {label}: {athlete[key]}"
        for label, key in [
            ("Height", "height"),
            ("Weight", "weight"),
            ("Goal", "goal"),
            ("Dietary restrictions", "restrictions"),
        ]
    )
    return f"{opening}\n\n{details}\n"
```

That is why you do this first. It is the cheapest edit in the whole section, and it fixes the frame every later technique builds on.

## Results Matter

Look at what that single change did to your evaluation. The score moved from 2.32 to 3.92 out of 10, with nothing else in the prompt changed.

That jump comes from consistency as much as from quality. With a clear task statement, all fifty of your test cases now produce the same kind of output: a day plan.

Your grader's criteria — calories, macros, portions, timing — are still often unmet. That is why you are at 3.9 and not at 8. But your outputs are at least aimed at the target now.

Hold onto the general principle here. Prompt failures layer on top of each other. A vague opener creates variance, and that variance hides the effect of every other improvement you try.

Fix the framing first. Then your evaluation starts telling you the truth about everything else, and the techniques that follow can fix the remaining omissions.

Before you send a prompt to production, read only its first line and ask yourself five questions:

1. Does it start with an action verb?
2. Does it name the deliverable as a noun — plan, report, classification, extraction?
3. Does it state the scope — how much, how long, how many?
4. Does it flag the hard constraints, even if the details come later?
5. Would a colleague know what to produce without asking you anything?

If you answer no to any of them, rewrite the line before you reach for fancier techniques. Guidelines, structure, and examples all assume CLD already knows what it is making.

## Key takeaways

- The first line sets the task; make it a clear, direct instruction with an action verb and a named deliverable.
- Clear means plain language, exact request, no circling. Direct means instructions instead of questions.
- "Generate a one-day meal plan for an athlete that meets their dietary restrictions" beat "What should this person eat?" by ~1.6 points on a 10-point eval, with no other change.
- Fix framing before other techniques: a stable output type makes every later improvement measurable.

---

**Previous:** [Lesson 16: Prompt Engineering](../16-prompt-engineering/README.md) · **Next:** [Lesson 18: Being Specific](../18-being-specific/README.md) · [Back to Module 12 index](../../README.md)
