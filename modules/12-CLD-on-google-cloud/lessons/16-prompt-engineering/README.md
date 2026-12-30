# Lesson 16: Prompt Engineering

> **Source:** [Prompt engineering — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/prompt-engineering)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Describe prompt engineering as an iterative, measured improvement loop rather than a bag of tricks.
- Set up the running example used across this section: a one-day meal plan for an athlete.
- Write a deliberately basic first prompt and treat it as a baseline.
- Define evaluation criteria concrete enough for an automated grader to score against.
- Read an evaluation report for patterns, and decide what to change next — one change at a time.

## Where this section fits

The previous section built the measuring instrument: test datasets, automated scoring, model-based and code-based grading. This section is about what you do with the measurements. Prompt engineering, in the sense used here, is the discipline of taking a prompt that already exists, finding out exactly how it falls short, and improving it with specific techniques — then proving, with the same evaluation, that the change actually helped.

That ordering matters. Without an evaluation, "improving" a prompt is guesswork: you tweak wording, eyeball two or three outputs, and convince yourself things got better. With an evaluation, every technique in the next four lessons becomes an experiment with a number attached. You will see scores move as each technique is applied, which is the real lesson: the techniques are simple, but knowing whether they worked on *your* task is the engineering.

## The improvement loop

The process has five steps, and the last two repeat:

1. **Set a goal.** State what the prompt must accomplish, for whom, and what a good result looks like. A vague goal produces a vague evaluation, which produces vague improvements.
2. **Write an initial prompt.** A plain first attempt, without any special technique. Resist the urge to make it clever; you want a clean baseline.
3. **Evaluate.** Run the prompt over your test dataset and score the outputs against your criteria. Record the score.
4. **Apply one technique.** Pick a specific method — clearer instruction, added guidelines, XML structure, examples — aimed at a weakness the evaluation exposed.
5. **Re-evaluate.** Run the same dataset and criteria again. Keep the change only if the score improves.

Then loop back to step 4. Each pass should show measurable movement. If a change does not move the score, revert it and try something else; prompt changes that feel better but measure the same are usually just longer prompts.

Two habits make the loop work. First, change one thing at a time, so you can attribute any score movement to a cause. Second, keep the dataset and criteria fixed while you iterate — if the yardstick changes every round, the numbers stop being comparable.

## The running example: an athlete's meal plan

The section's worked example generates a one-day meal plan for an athlete. The inputs describe the person:

- Height (for example, 180 cm)
- Weight (for example, 75 kg)
- Goal (for example, maintain weight while improving power)
- Dietary restrictions (for example, lactose intolerance)

The desired output is a complete plan for the day: meals with specific foods, portion sizes, and timing, plus a daily caloric total and a macronutrient breakdown. It is a good teaching example because the output has many checkable properties — calories present or absent, macros shown or missing, restrictions respected or violated, portions quantified or hand-waved — so an evaluation can score it objectively instead of relying on taste.

In code, the prompt is a template with the inputs interpolated. On Vertex, the call itself is the same Messages API shape you have used all course; only the client construction differs:

```python
from anthropic import AnthropicVertex

client = AnthropicVertex(project_id="my-gcp-project", region="us-east5")

def meal_plan_prompt(inputs: dict) -> str:
    return f"""What should this person eat?

- Height: {inputs["height"]}
- Weight: {inputs["weight"]}
- Goal: {inputs["goal"]}
- Dietary restrictions: {inputs["restrictions"]}
"""

response = client.messages.create(
    model="CLD-sonnet-4-5@20250929",  # illustrative Vertex model ID
    max_tokens=1500,
    messages=[{"role": "user", "content": meal_plan_prompt(sample_athlete)}],
)
```

## The evaluation setup

Before touching the prompt, the lesson assembles the framework from the previous section:

- **A generated dataset** of test cases spanning realistic athletes — different sizes, goals, and restrictions — so improvements generalize instead of overfitting one person.
- **Automated scoring** against fixed criteria, using a grader model, so fifty outputs can be judged consistently in minutes.
- **Score tracking across iterations**, so each version of the prompt has a number you can compare.

One operational warning carries over from the evaluation section: mind Vertex rate limits and quota. Start with low concurrency — one to three simultaneous requests — and raise it only if you are not seeing throttling errors. An evaluation that fails halfway with rate-limit errors gives you a biased, partial score, which is worse than a slower complete one.

## Start basic on purpose

The initial prompt above is intentionally weak. It asks a loose question and dumps the inputs underneath. It says nothing about calories, macros, portions, or timing, so the model has to guess what a good answer contains — and it will guess differently for every test case.

That weakness is the point. A baseline prompt shows you what the model does with no guidance, which tells you which failures are the prompt's fault. If you start with a heavily engineered prompt and it scores poorly, you cannot tell which of your ten techniques is hurting. Start plain, measure, then add.

## Criteria before technique

The evaluation criteria for the meal plan are stated as properties of the output:

- A daily caloric total is included.
- A macronutrient breakdown (protein, fat, carbohydrate) is shown.
- Meals name exact foods, portion sizes, and eating times.

Notice what these criteria do for the loop. They turn "the plan feels thin" into three testable claims, and each failing claim points at a specific prompt change. If calories are missing, the prompt never asked for them — that is a clarity problem. If portions are vague, the prompt needs a guideline about units. Criteria are not just for grading; they are a diagnostic checklist for the prompt itself.

Write criteria at this level of concreteness for your own tasks. "High quality" cannot be graded or debugged. "Includes X, Y, and Z, in this format, within these constraints" can.

## Reading the baseline report

Run against fifty test cases, the basic prompt scores about **2.3 out of 10**, with essentially no test case passing outright. That sounds bad and is actually ideal: a low baseline leaves room to see each technique's contribution, and the failures are systematic rather than marginal.

The evaluation report gives you three layers of information:

- **Per-case results** — the actual output for each athlete, so you can see what the model produced.
- **Score breakdowns** — how each criterion fared, so you know whether the problem is missing calories, missing macros, or missing structure.
- **Grader reasoning** — why points were deducted, in words, which often names the exact omission.

Read for patterns, not anecdotes. One strange output is noise; forty outputs missing portion sizes is a prompt defect with a known fix. The next four lessons each take one systematic weakness — an unclear opening line, missing guidelines, unstructured inputs, no examples — and fix it, watching the score climb each time.

## Key takeaways

- Prompt engineering here means measured iteration: goal, baseline prompt, evaluate, apply one technique, re-evaluate, repeat.
- The evaluation comes first. Without a fixed dataset and criteria, you cannot tell improvement from noise.
- Start with a deliberately basic prompt; a low baseline score (2.3/10 in the example) is information, not failure.
- Criteria should be concrete output properties; each failing criterion points at a specific prompt fix.
- Change one thing at a time and keep the yardstick fixed, or the scores stop meaning anything.
- Keep evaluation concurrency low (1–3) until you know your Vertex quota headroom.

---

**Previous:** [Lesson 15: Code-Based Grading](../15-code-based-grading/README.md) · **Next:** [Lesson 17: Being Clear and Direct](../17-being-clear-and-direct/README.md) · [Back to Module 12 index](../../README.md)
