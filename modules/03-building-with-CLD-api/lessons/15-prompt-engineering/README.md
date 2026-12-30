# Prompt Engineering

> **Source:** [Prompt engineering on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/prompt-engineering) — Building with the CLD API, Section 3.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Understand prompt engineering as a measured, repeating improvement loop rather than a one-off act of clever wording.
- Set up the lesson notebook and the evaluation helper it relies on.
- Generate a small synthetic dataset of test inputs for a running example: one-day meal plans for athletes.
- Write a deliberately plain first prompt so there is a baseline to measure against.
- Add task-specific grading criteria and read the resulting score and report.
- Know how the techniques in the following lessons plug into this loop, one change at a time.

## What prompt engineering actually is

A first-draft prompt is rarely the prompt you ship. Prompt engineering is the disciplined work of taking that draft and making its output more dependable and better matched to what your application needs. The emphasis is on *dependable*: not a single impressive reply you happened to see once, but behaviour that holds up across many different inputs, including awkward ones.

That is why this section starts with measurement, not tricks. The evaluation material from the previous section — generating test cases, running a prompt against them, grading the results — becomes the instrument panel. Each later technique is a change you can score before and after; without that, you are guessing whether a rewrite helped or merely changed the flavour.

## The improvement loop

The workflow has five stages, and the last two repeat:

1. **Decide what success looks like.** Name the job the prompt must do and, at least roughly, what a good result contains. A vague goal produces vague grading.
2. **Draft a first prompt.** Keep it simple. This version exists to be measured, not to impress.
3. **Evaluate it.** Run it over a set of test inputs and grade every output, so you get a score plus per-case detail.
4. **Apply one engineering technique.** Change the prompt in a deliberate way aimed at a weakness the evaluation exposed.
5. **Evaluate again.** Confirm the change actually moved the score, and check it did not break cases that were previously fine.

Then loop back to step 4, cycling until performance is good enough or further changes stop paying for themselves. Change one thing at a time: if you rewrite the opening, add guidelines, and insert examples at once, a better score tells you nothing about which edit earned it.

## Setting up the notebook

From the downloads at the end of the lesson page, unpack the notebooks archive. Put `001_prompting.ipynb` beside your `.env` file so it can find your API key, and fill in its final three cells as you go — those hold the prompt under development.

One environment detail matters: the notebook expects an older major version of the Anthropic Python SDK. Install it, along with the dotenv helper, from inside the notebook, then restart the kernel so the new packages are actually loaded:

```python
%pip install "anthropic<1" python-dotenv
# then restart the kernel before running the other cells
```


## The running example: athlete meal plans

The section develops one prompt throughout: given an athlete's height, weight, training goal, and dietary restrictions, produce a one-day meal plan. It is a good teaching example because checkable requirements hide inside an open-ended writing task — a sensible calorie total, restrictions respected absolutely, concrete detail. A fluent but vague plan, or one including a forbidden food, should score poorly. That mix of open-ended generation and hard constraints is what evaluation can grip.

## Building the evaluator

The notebook provides a `PromptEvaluator` class that bundles the chores from the evaluation section: inventing test inputs, running your prompt function over them, grading outputs with a model, and producing a report. When you construct it, you can cap how many cases run in parallel:

```python
evaluator = PromptEvaluator(max_concurrent_tasks=3)
```

Start with a small concurrency value, around three: every parallel case is another simultaneous API request, and rate limits are easy to trip while experimenting. Raise the cap later, once your quota allows. A slower run that finishes beats a fast one that dies halfway.

## Generating the test dataset

Rather than hand-writing athlete profiles, you describe the task and its inputs and let the evaluator invent cases:

```python
cases = evaluator.generate_dataset(
    task_description="Create a concise one-day eating plan for one athlete",
    prompt_inputs_spec={
        "height": "Height of the athlete, in centimetres",
        "weight": "Weight of the athlete, in kilograms",
        "goal": "What the athlete is training toward",
        "restrictions": "Foods or ingredients the athlete must avoid",
    },
    output_file="dataset.json",
    num_cases=3,
)
```

The `task_description` tells the generator what scenario to invent, so phrase it as the real task. The `prompt_inputs_spec` is a contract: each key names a variable your prompt will receive, each value explains it, guiding the generator to plausible values in the right units. Keep `num_cases` small — two or three — while iterating; every case costs time and tokens on every run, and a handful reveals gross weaknesses. Save larger datasets for final validation. Cases land in `dataset.json` for reuse; holding the test set fixed makes scores comparable across prompt versions.

## The baseline prompt

With data ready, write the simplest prompt that could plausibly work. The lesson's starting point is intentionally naive — essentially asking what the person should eat, with the four inputs listed underneath:

```python
def run_prompt(inputs):
    prompt = f"""
    What should this athlete eat today?

    Height: {inputs["height"]}
    Weight: {inputs["weight"]}
    Goal: {inputs["goal"]}
    Restrictions: {inputs["restrictions"]}
    """
    messages = []
    add_user_message(messages, prompt)
    return chat(messages)
```

The shape matters more than the wording: the prompt lives in a function taking one case's inputs and returning the reply, using the same message helpers as earlier lessons. The evaluator calls that function repeatedly, so later changes happen inside it and the harness never changes. Expect mediocrity — with no output requirements stated, CLD guesses at detail and organisation, differently each run. That is the point: it sets a floor every technique must beat on the same dataset.

## Telling the grader what matters

A generic grader can judge fluency, but only you know what your application actually needs. When you run the evaluation, you can pass extra criteria describing the contents a good answer must have. For the meal plan, the lesson requires three things: a total calorie figure for the day, a breakdown of macronutrients, and meals specified with concrete foods, portion sizes, and times. In your own code that looks like:

```python
results = evaluator.run_evaluation(
    run_prompt_function=run_prompt,
    dataset_file="dataset.json",
    extra_criteria="""
    A good plan states the day's total calories, breaks down protein,
    fat, and carbohydrate, and lists each meal with specific foods,
    portion amounts, and the time it is eaten.
    """,
)
```

Write criteria as observable properties, not hopes: "includes a calorie total" can be checked, "is helpful" cannot. They also define your prompt's eventual specification — if the grader demands portions and times, the prompt must soon ask for them.

## Reading the results

An evaluation run returns two things: an aggregate numerical score and a detailed HTML report. The report is where the learning is. For each test case it shows the inputs, the prompt's output, the score, and the grading model's reasoning, so you can see *why* a case lost marks rather than merely knowing that it did.

Do not be alarmed by the first number: a baseline around 2.3 out of 10, with a zero pass rate, is normal for an unengineered prompt judged against explicit criteria. It measures how much the prompt left unspecified, not the model. Treat the report as a defect list — omitted calorie totals point to specificity, violated restrictions to a constraint needing forceful or structural statement.

## Where this leads

The following lessons each add one technique to this prompt — clear direct opening, specific guidelines, XML structure, examples — and re-run the same evaluation, so each score change is attributable to the technique just applied. The repeatable method matters more than the prompt: define success, draft plainly, measure, change one thing, measure again.

## Key takeaways

- Prompt engineering is an iterative loop — goal, draft, evaluate, apply a technique, re-evaluate — not a search for one magic phrasing.
- Change one thing at a time so score movements can be attributed to a specific edit.
- Keep development datasets tiny (two or three cases) and concurrency low (around three) for fast, rate-limit-safe iteration; scale both up for final validation.
- A deliberately naive baseline prompt is valuable: it sets the floor every improvement must beat.
- Extra grading criteria should name observable output properties, turning your real requirements into something the grader can check.
- Low initial scores are expected; the per-case report, with the grader's reasoning, is a defect list that tells you which technique to apply next.

---

[← Previous: Code-based grading](../14-code-based-grading/README.md) · [Back to module index](../../README.md) · [Next: Being clear and direct](../16-being-clear-and-direct/README.md)
