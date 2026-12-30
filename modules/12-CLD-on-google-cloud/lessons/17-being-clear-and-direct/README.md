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

## The first line does the heavy lifting

Every prompt has a moment where the model decides what kind of task this is. That decision is driven overwhelmingly by the opening line. If the first line names a concrete deliverable, everything after it — inputs, constraints, data — gets interpreted in service of that deliverable. If the first line is vague or conversational, the model spends the rest of the prompt guessing at the assignment, and different test cases trigger different guesses.

This is why the first technique in the section is also the cheapest: rewrite the opening line. No extra context, no examples, no structure — just a better first sentence. In the meal-planning evaluation, that single change moved the score from about 2.3 to about 3.9 out of 10. Nothing else in the prompt changed.

## Clarity: say the thing plainly

A clear prompt uses simple language and states exactly what is wanted, leading with a straightforward statement of the task. The failure mode is the prompt that circles the request: hedging, narrating how you arrived at the question, describing the thing instead of naming it.

Compare the shapes:

- Vague: a rambling request about "those things people put on their roofs that use the sun — solar panel things, I think they're called," which never actually says what output is wanted.
- Clear: "Write three paragraphs about how solar panels work."

The clear version specifies the action (write), the deliverable (three paragraphs), and the topic (how solar panels work). There is nothing left to interpret. A useful test: could a competent colleague, reading only your first line, start working without asking a follow-up question? If they would have to ask "so what exactly do you want?", the line is not clear yet.

Clarity also means naming things by their real names. If you mean a meal plan, say meal plan — not "food suggestions" or "what should this person eat." The model's output tends to mirror the specificity of the request: ask for suggestions and you get a loose list; ask for a plan and you get a structured day.

## Directness: instructions, not questions

Directness is about grammatical form. Two rules cover most of it:

- **Use instructions, not questions.** A question invites a conversational answer; an instruction assigns a task with a deliverable.
- **Start with an action verb.** Write, generate, create, identify, classify, extract, summarize — the verb announces the operation before anything else can blur it.

Again compare shapes:

- Indirect: "I was reading about renewable energy and geothermal sounds neat. What countries use it?" — the actual request is buried at the end, and its scope is undefined.
- Direct: "Identify three countries that use geothermal energy. Include generation statistics for each." — verb first, quantity specified, required content named.

Notice the direct version also smuggles in two small specifications (three countries; statistics for each). That is fine — directness and specificity are allies — but the core move is the instruction form. Questions are not forbidden in prompts; they are just weak openers for tasks where you want a produced artifact rather than a chat reply.

## Applying it to the meal plan

The baseline prompt opened with a question: "What should this person eat?" — followed by the athlete's details. The rewrite replaces that line with an instruction:

```text
Generate a one-day meal plan for an athlete that meets their dietary restrictions.

- Height: {height}
- Weight: {weight}
- Goal: {goal}
- Dietary restrictions: {restrictions}
```

Read what the new first line communicates before the model even reaches the inputs:

- **Action:** generate — produce an artifact, don't discuss.
- **Deliverable:** a meal plan — a structured schedule of meals, not advice.
- **Scope:** one day — bounded, not a week or a lifestyle essay.
- **Subject:** an athlete — portions and calories should reflect training demands.
- **Constraint:** dietary restrictions must be met — flagged up front, before the details arrive.

Every one of those signals was absent or implicit in the question version. The inputs did not change at all; only the framing did.

In code, this is a one-line change to the template, which is exactly why it is worth doing first — the cheapest edit in the whole section:

```python
def meal_plan_prompt(inputs: dict) -> str:
    return f"""Generate a one-day meal plan for an athlete that meets their dietary restrictions.

- Height: {inputs["height"]}
- Weight: {inputs["weight"]}
- Goal: {inputs["goal"]}
- Dietary restrictions: {inputs["restrictions"]}
"""
```

## Why such a small change moves the score

The evaluation jump — roughly 2.32 to 3.92 — comes from consistency as much as quality. With a clear task statement, all fifty test cases now produce the same *kind* of output: a day plan. The grader's criteria (calories, macros, portions, timing) are still often unmet, which is why the score is 3.9 and not 8, but the outputs are at least aimed at the target. Subsequent techniques then fix the remaining omissions, and they can only do that once the output type is stable.

There is a general principle here worth internalizing: prompt failures layer. A vague opener causes variance; variance hides the effect of every other improvement. Fix the framing first, and the evaluation starts telling you the truth about everything else.

## A quick self-check for your own prompts

Before sending a prompt to production, read only its first line and ask:

1. Does it start with an action verb?
2. Does it name the deliverable as a noun — plan, report, classification, extraction?
3. Does it state the scope — how much, how long, how many?
4. Does it flag the hard constraints, even if details come later?
5. Would a colleague know what to produce without asking anything?

If any answer is no, rewrite the line before reaching for fancier techniques. Clarity and directness are not glamorous, but they are the foundation the rest of this section builds on — guidelines, structure, and examples all assume the model already knows what it is making.

## Key takeaways

- The first line sets the task; make it a clear, direct instruction with an action verb and a named deliverable.
- Clear means plain language, exact request, no circling. Direct means instructions instead of questions.
- "Generate a one-day meal plan for an athlete that meets their dietary restrictions" beat "What should this person eat?" by ~1.6 points on a 10-point eval, with no other change.
- Fix framing before other techniques: a stable output type makes every later improvement measurable.

---

**Previous:** [Lesson 16: Prompt Engineering](../16-prompt-engineering/README.md) · **Next:** [Lesson 18: Being Specific](../18-being-specific/README.md) · [Back to Module 12 index](../../README.md)
