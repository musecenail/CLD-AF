# Lesson 16: Prompt engineering

**Source:** [Prompt engineering — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/prompt-engineering)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Describe prompt engineering as a measured iteration loop rather than guesswork.
- Set up an evaluation pipeline you can rerun after every prompt change.
- Build a baseline prompt and score it before applying any technique.
- Read an evaluation report and use it to decide what to fix next.

## Engineering means measuring

Prompt engineering is the discipline of taking a prompt that sort of works and making it reliably good. The word "engineering" is doing real work in that sentence: you do not eyeball a couple of outputs, tweak a phrase because it feels better, and ship. You write a prompt, score it against a fixed set of test cases with explicit criteria, change one thing, and score it again. If the number moves, you learned something. If it does not, you also learned something — and you found out cheaply instead of in production.

That is why this section of the course comes after the prompt evaluation section. Evaluation gives you the instrument; engineering is what you do with the readings. The loop looks like this:

1. **Set a goal.** Decide what a good output contains before you write anything. Vague goals produce vague prompts and ungradeable outputs.
2. **Write an initial prompt.** Deliberately simple. This is your baseline, not your masterpiece.
3. **Evaluate it.** Run it over your dataset and grade every output against your criteria.
4. **Apply one technique.** Clearer instructions, more specificity, structure, examples — the techniques in the next four lessons.
5. **Re-evaluate.** Same dataset, same criteria. Compare scores.
6. **Repeat** steps 4–5 until the score plateaus or clears your bar.

Changing one thing at a time is what makes the comparison meaningful. If you rewrite the whole prompt and the score jumps, you cannot tell which change helped, which hurt, and which did nothing — so you cannot reuse the lesson on the next prompt.

## The running example: athlete meal plans

The section uses one concrete task throughout: generate a one-day meal plan for an athlete, given four inputs — height, weight, goal (for example building muscle or losing fat), and dietary restrictions. It is a good test task because quality is checkable. A good plan states a daily calorie total, breaks down protein, fat, and carbohydrates, names exact foods with portions and meal timing, and respects the restrictions. A bad plan hand-waves all of that. Those checkable qualities become the grading criteria.

Notice what the example teaches about task selection for your own work: pick a task where "good" can be written down as a list. If you cannot write the list, your first job is not prompt engineering — it is deciding what you actually want.

## The evaluation pipeline

Running dozens of cases by hand is slow and inconsistent, so the course wraps the earlier evaluation code in a `PromptEvaluator` class. It handles two jobs: generating a dataset of test inputs, and running your prompt over that dataset with model-based grading. It also supports concurrency, because evaluation is mostly waiting on API calls:

```python
evaluator = PromptEvaluator(max_concurrent_tasks=5)
```

Concurrency is a dial, not a virtue. Start low — around 3 concurrent tasks — because every parallel call counts against your Bedrock quota, and a wall of throttling errors tells you nothing about your prompt. Raise it only as far as your account limits comfortably allow. The right value depends on your quota, your model, and whether anything else is using the same account.

## Generating test data

The evaluator can synthesize test cases from a description of the task and a specification of the inputs your prompt consumes:

```python
dataset = evaluator.generate_dataset(
    task_description="Write a compact, concise one-day meal plan for a single athlete",
    prompt_inputs_spec={
        "height": "Athlete's height in cm",
        "weight": "Athlete's weight in kg",
        "goal": "Goal of the athlete",
        "restrictions": "Dietary restrictions of the athlete",
    },
    num_cases=3,
)
```

Three things to notice. First, the task description is a specification, not a prompt — it tells the dataset generator what kind of cases to invent. Second, each input gets a plain-language description including units; "height" alone invites a mix of centimeters, inches, and feet, which would make your test cases inconsistent in a way that has nothing to do with prompt quality. Third, `num_cases=3` is for a smoke test. A handful of cases is enough to check the pipeline runs end to end; for decisions you trust, you want enough cases that one odd output cannot swing the average. The report screenshot in the lesson shows a 50-case run, which is a more serious sample.

Generated data is a starting point, not a substitute for real inputs. Synthetic cases tend to be cleaner and more uniform than production traffic. Once the loop works, mixing in real or deliberately awkward cases — missing restrictions, extreme goals, contradictory inputs — makes the score mean more.

## The baseline prompt

Your first prompt should be naive on purpose. The course's baseline essentially asks "what should this person eat?" and lists the four inputs:

```python
def run_prompt(prompt_inputs):
    prompt = f"""
    What should this person eat?

    - Height: {prompt_inputs["height"]}
    - Weight: {prompt_inputs["weight"]}
    - Goal: {prompt_inputs["goal"]}
    - Dietary restrictions: {prompt_inputs["restrictions"]}
    """
    messages = []
    add_user_message(messages, prompt)
    return chat(messages)
```

The shape matters more than the wording. `run_prompt` is a function that takes one test case's inputs and returns the model's response as text. That interface is the contract the evaluator relies on: whatever prompt engineering you do later happens inside this function, and the evaluator neither knows nor cares. Keeping the prompt behind a function boundary is what lets you iterate without touching the measurement code — the instrument stays fixed while the experiment changes.

Under the hood, `chat` is the Bedrock Converse helper from earlier lessons:

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="us-east-1")
MODEL_ID = "anthropic.CLD-sonnet-4-5-20250929-v1:0"  # pin your version

def chat(messages, system=None, temperature=1.0):
    params = {
        "modelId": MODEL_ID,
        "messages": messages,
        "inferenceConfig": {"temperature": temperature, "maxTokens": 2048},
    }
    if system:
        params["system"] = [{"text": system}]
    response = client.converse(**params)
    parts = response["output"]["message"]["content"]
    return "\n".join(p["text"] for p in parts if "text" in p)
```

## Running the evaluation

With a dataset and a `run_prompt`, one call runs the whole evaluation. The key argument is `extra_criteria`: the checklist the grader applies to every output.

```python
results = evaluator.run_evaluation(
    run_prompt_function=run_prompt,
    dataset_file="dataset.json",
    extra_criteria="""
    The output should include:
    - Daily caloric total
    - Macronutrient breakdown
    - Meals with exact foods, portions, and timing
    """,
)
```

Write criteria as observable properties of the output, not as vibes. "Include a daily caloric total" can be checked; "be helpful and high quality" cannot, and a grader asked to check it will invent its own standard — possibly a different one per case. Every criterion you write is also a hint about what your prompt should eventually ask for explicitly. If the grader checks for portion sizes and your prompt never mentions portions, you have found your first fix before you even see the score.

## Reading the report

The evaluation writes an `output.html` report you open in a browser. It shows the aggregate score and pass rate, then one row per test case with the inputs, the model's output, the grade, and the grader's reasoning. Read it in that order: aggregate first to know where you stand, then individual rows to understand why. The reasoning column is the most valuable part — it tells you which criterion failed and how, which is exactly the information the next prompt revision needs.

Expect the baseline to score badly. In the lesson's run, the naive meal-plan prompt averaged about 2.3 out of 10 with a 0% pass rate. That is not a failure of the process; it is the process working. A low baseline is headroom, and now every improvement is visible as a number going up rather than a feeling. If your first prompt scores 9 out of 10, be suspicious of your criteria before you celebrate your prompt.

## What comes next

With the loop in place, the following lessons apply one technique at a time to this same meal-plan prompt and watch the score respond: being clear and direct, being specific, structuring with XML tags, and providing examples. Keep the dataset and criteria frozen while you do this. The temptation to "improve" the test cases mid-experiment is how teams end up comparing numbers that were never measuring the same thing.

## Key takeaways

- Prompt engineering is a loop: goal, baseline prompt, evaluate, apply one technique, re-evaluate.
- Fix the dataset and grading criteria while you iterate; change only the prompt.
- Write criteria as observable properties of the output.
- Keep the prompt behind a `run_prompt(inputs) -> text` function so the measurement code never changes.
- Start concurrency low to avoid throttling; scale to your quota.
- A low baseline score is expected and useful — it is the yardstick every technique is measured against.

---

[← Previous: Code-based grading](../15-code-based-grading/README.md) · [Module index](../../README.md) · [Next: Being clear and direct →](../17-being-clear-and-direct/README.md)
