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

Before you start, grab `notebooks.zip` from the Downloads section at the end of the lesson and unzip it. Put `001_prompting.ipynb` in the same folder as your `.env` file, and fill in the notebook's last three cells as you work through this lesson.

One setup detail matters. The notebook expects an older major version of the Anthropic Python SDK, so install that version together with the dotenv helper, then restart the kernel so the new packages actually load:

```python
%pip install "anthropic<1" python-dotenv
# then restart the kernel before running the other cells
```

Now to the idea itself. You have written a prompt; prompt engineering is how you improve it until its outputs are reliable and good enough for your application. Notice the emphasis on *reliable*. You are not chasing one impressive reply you happened to see once. You want behaviour that holds up across many different inputs, including awkward ones.

You get there by refining in rounds: draft something basic, measure how it performs, apply a technique, and measure again. That is why this section starts with measurement rather than tricks. The evaluation work from the previous section — generating test cases, running a prompt against them, grading the results — becomes your instrument panel.

## The Iterative Improvement Process

Follow this cycle, and keep going around it until the results satisfy you:

1. **Set a goal.** Decide what the prompt has to accomplish, and at least roughly what a good result contains. A vague goal produces vague grading.
2. **Write an initial prompt.** Keep your first attempt basic. It exists to be measured, not to impress.
3. **Evaluate the prompt.** Run it over a set of test inputs and grade every output, so you get a score plus per-case detail.
4. **Apply prompt engineering techniques.** Change the prompt in a deliberate way, aimed at a weakness the evaluation exposed.
5. **Re-evaluate.** Check that the change really helped, and that it did not break cases that were previously fine.

You repeat steps 4 and 5. Each round should show measurable movement in your scores; if it does not, you have learned something too.

Change one thing at a time. If you rewrite the opening, add guidelines, and insert examples all at once, a better score tells you nothing about which edit earned it. One change per round keeps every result attributable.

## Setting Up Your Evaluation Pipeline

You will develop one prompt through this whole section: given an athlete's height, weight, training goal, and dietary restrictions, produce a one-day meal plan.

It is a good teaching example. Checkable requirements hide inside an open-ended writing task: a sensible calorie total, restrictions respected absolutely, concrete detail. A fluent but vague plan, or one that includes a forbidden food, should score poorly. That mix of open-ended generation and hard constraints is exactly what evaluation can grip.

The notebook gives you a `PromptEvaluator` class that bundles the chores from the evaluation section: inventing test inputs, running your prompt function over them, grading outputs with a model, and producing a report.

When you create the evaluator, you control how many cases run in parallel:

```python
evaluator = PromptEvaluator(max_concurrent_tasks=3)
```

Start low, around three. Every parallel case is another simultaneous API request, and rate limits are easy to trip while you are experimenting. Raise the cap later if your quota allows it. A slower run that finishes beats a fast one that dies halfway.

## Generating Test Data

You do not need to hand-write athlete profiles. Describe the task and its inputs, and let the evaluator invent the cases for you:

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

Phrase `task_description` as the real task, because it tells the generator what scenario to invent.

Treat `prompt_inputs_spec` as a contract. Each key names a variable your prompt will receive, and each value explains it, which guides the generator toward plausible values in the right units.

Keep `num_cases` small — two or three — while you iterate. Every case costs time and tokens on every run, and a handful already reveals gross weaknesses. Save larger datasets for final validation.

Your cases land in `dataset.json` for reuse. Holding the test set fixed is what makes scores comparable across prompt versions, so do not regenerate it between rounds.

## Writing Your Initial Prompt

Now write the simplest prompt that could plausibly work. Make it deliberately naive: ask what the person should eat, and list the four inputs underneath.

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

The shape matters more than the wording. Your prompt lives in a function that takes one case's inputs and returns the reply, using the same message helpers as earlier lessons. The evaluator calls that function repeatedly, so later changes happen inside it and the harness never changes.

Expect mediocrity. With no output requirements stated, CLD guesses at detail and organisation, differently each run. That is the point: you are setting a floor that every technique must beat on the same dataset.

## Adding Evaluation Criteria

A generic grader can judge fluency, but only you know what your application actually needs. So when you run the evaluation, pass extra criteria describing what a good answer must contain.

For the meal plan, require three things: a total calorie figure for the day, a breakdown of macronutrients, and meals specified with concrete foods, portion sizes, and times.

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

Write criteria as observable properties, not hopes. "Includes a calorie total" can be checked; "is helpful" cannot.

Notice that these criteria also define your prompt's eventual specification. If the grader demands portions and times, your prompt must soon ask for them. Keep the two in step as you iterate, or you will mark the model down for omitting things it was never told to produce.

## Analyzing Results

Each run gives you two things: an aggregate numerical score, and a detailed HTML report.

The report is where the learning is. For each test case it shows the inputs, the prompt's output, the score, and the grading model's reasoning. You can see *why* a case lost marks, not merely that it did.

Do not be discouraged by the first number. A baseline around 2.3 out of 10, with a zero pass rate, is normal for an unengineered prompt judged against explicit criteria. It measures how much the prompt left unspecified, not the model.

Read the report as a defect list. Omitted calorie totals point you toward specificity. Violated restrictions point to a constraint that needs stating more forcefully, or structurally. Let the failures choose your next technique.

## Next Steps

With your baseline in place, you are ready to apply techniques one at a time. The following lessons each add one to this same prompt — a clear direct opening, specific guidelines, XML structure, examples — and re-run the same evaluation.

Watch the score after each change. Gradually, your basic prompt becomes a reliable, high-performing tool, and you can point to the edit responsible for each gain.

Remember the rhythm: one change, evaluate the impact, build on what works. The repeatable method matters more than this particular prompt, because you will run the same loop on every prompt you engineer from here on.

## Downloads

You will find `notebooks.zip` at the end of the lesson page. It contains `001_prompting.ipynb`, the notebook you fill in during this lesson, plus a completed version you can compare against.

## Key takeaways

- Prompt engineering is an iterative loop — goal, draft, evaluate, apply a technique, re-evaluate — not a search for one magic phrasing.
- Change one thing at a time so score movements can be attributed to a specific edit.
- Keep development datasets tiny (two or three cases) and concurrency low (around three) for fast, rate-limit-safe iteration; scale both up for final validation.
- A deliberately naive baseline prompt is valuable: it sets the floor every improvement must beat.
- Extra grading criteria should name observable output properties, turning your real requirements into something the grader can check.
- Low initial scores are expected; the per-case report, with the grader's reasoning, is a defect list that tells you which technique to apply next.

---

[← Previous: Code-based grading](../14-code-based-grading/README.md) · [Back to module index](../../README.md) · [Next: Being clear and direct](../16-being-clear-and-direct/README.md)
