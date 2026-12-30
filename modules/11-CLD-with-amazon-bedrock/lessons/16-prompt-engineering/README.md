# Lesson 16: Prompt engineering

**Source:** [Prompt engineering — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/prompt-engineering)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Describe prompt engineering as a measured iteration loop rather than guesswork.
- Set up an evaluation pipeline you can rerun after every prompt change.
- Build a baseline prompt and score it before applying any technique.
- Read an evaluation report and use it to decide what to fix next.

In this lesson, you will take a prompt that only sort of works and improve it in a disciplined way, so the outputs become more reliable and consistently higher in quality. Notice that word *engineering* in the title. You are not going to glance at two replies, adjust a phrase because the new version feels nicer, and then ship it. Instead, you will write a first version, score it against a fixed set of cases and explicit criteria, change one thing, and score it again.

That is why this section sits after prompt evaluation. Evaluation gave you the measuring instrument; now you will learn what to do with the readings. If the score moves, you have learned something. If it does not move, you have learned something too, and you found out cheaply rather than in production.

## The Iterative Improvement Process

Let's walk through the cycle you will repeat for the rest of this section:

1. **Set a goal.** Decide what a good output needs to contain before you write anything. A vague goal leads to a vague prompt, and vague outputs are almost impossible to grade.
2. **Write an initial prompt.** Keep it deliberately simple. This is your baseline, not your masterpiece.
3. **Evaluate it.** Run it across your dataset and grade every output against your criteria.
4. **Apply one technique.** In the next four lessons those techniques are being clear and direct, being specific, structuring with XML tags, and providing examples.
5. **Re-evaluate.** Use the same dataset and the same criteria, then compare the scores.
6. **Repeat** the last two steps until the score levels off or clears the bar you set.

Changing one thing at a time is what makes each comparison meaningful. If you rewrite the whole prompt at once and the score jumps, you cannot tell which edit helped, which one hurt, and which made no difference, so you cannot reuse what you learned on the next prompt.

For the running example in this section, you will build a prompt that produces a one-day meal plan for an athlete from four inputs: height, weight, physical goal (building muscle or losing fat, for example), and dietary restrictions. This is a useful practice task because quality is checkable. A strong plan gives a daily calorie total, breaks out protein, fat, and carbohydrates, names exact foods with portions and meal timing, and respects the restrictions. A weak plan waves at all of that. Those checkable qualities will become your grading criteria.

Notice what this teaches you about choosing tasks in your own work. Pick something where "good" can be written down as a list. If you cannot write that list yet, your first job is not prompt engineering at all; it is deciding what you actually want.

## Setting Up the Evaluation Pipeline

Running dozens of cases by hand is slow and inconsistent, so let's use the improved evaluation pipeline from the earlier modules. It is wrapped in a `PromptEvaluator` class that takes care of generating a dataset and grading outputs with a model. It also lets you run cases concurrently, which matters because evaluation is mostly time spent waiting on API calls:

```python
evaluator = PromptEvaluator(max_concurrent_tasks=5)
```

Treat concurrency as a dial, not a virtue. Start low, around 3 concurrent tasks, because every parallel call counts against your Bedrock quota. A wall of throttling errors tells you nothing about your prompt. Raise the value only as far as your account limits comfortably allow; the right setting depends on your quota, your model, and whether anything else is using the same account.

## Generating Test Data

Next, let's have the evaluator create your test cases. The `generate_dataset` method needs three things from you: a description of the task your prompt should perform, a specification of the inputs your prompt consumes, and the number of cases you want.

For the meal-plan example, that looks like this:

```python
dataset = evaluator.generate_dataset(
    task_description="Create a compact one-day meal plan for an individual athlete",
    prompt_inputs_spec={
        "height": "Athlete height, in centimetres",
        "weight": "Athlete weight, in kilograms",
        "goal": "What the athlete is training toward",
        "restrictions": "Foods or ingredients the athlete must avoid",
    },
    num_cases=3,
)
```

Notice three things here. First, the task description is a specification for the dataset generator, not a prompt you send to CLD; it tells the generator what kind of cases to invent. Second, each input gets a plain-language description that includes its units. If you just wrote "height," you might get a mix of centimetres, inches, and feet, and your cases would be inconsistent for reasons that have nothing to do with prompt quality. Third, `num_cases=3` is only a smoke test. A handful of cases checks that the pipeline runs end to end, but for decisions you trust, you want enough cases that one odd output cannot swing the average. The report shown in this lesson uses 50 cases, which is a much more serious sample.

Keep in mind that generated data is a starting point, not a substitute for real inputs. Synthetic cases tend to be cleaner and more uniform than production traffic. Once your loop works, mix in real or deliberately awkward cases, such as missing restrictions, extreme goals, or contradictory inputs, so the score means more.

## Writing Your Initial Prompt

Now write a first prompt that is naive on purpose. Your `run_prompt` function receives one test case's inputs and returns the model's response as text. For the baseline, you might essentially ask what this person should eat, and then list the four inputs:

```python
def run_prompt(prompt_inputs):
    prompt = f"""
    What should this person be eating?

    - Height: {prompt_inputs["height"]}
    - Weight: {prompt_inputs["weight"]}
    - Goal: {prompt_inputs["goal"]}
    - Dietary restrictions: {prompt_inputs["restrictions"]}
    """
    messages = []
    add_user_message(messages, prompt)
    return chat(messages)
```

The shape of this code matters more than the exact wording. The function boundary is the contract the evaluator relies on: everything you improve later happens inside `run_prompt`, and the evaluator neither knows nor cares how the prompt is built. Keeping the prompt behind that boundary lets you iterate without touching your measurement code. The instrument stays fixed while the experiment changes.

Under the hood, `chat` is the Bedrock Converse helper you built in earlier lessons. Here is an equivalent version:

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")
MODEL_ID = "anthropic.CLD-sonnet-4-5-20250929-v1:0"  # pin your version

def chat(messages, system=None, temperature=1.0):
    request = {
        "modelId": MODEL_ID,
        "messages": messages,
        "inferenceConfig": {"temperature": temperature, "maxTokens": 2048},
    }
    if system:
        request["system"] = [{"text": system}]
    reply = bedrock.converse(**request)
    blocks = reply["output"]["message"]["content"]
    return "\n".join(block["text"] for block in blocks if "text" in block)
```

## Running the Evaluation

With a dataset and a `run_prompt` function in hand, one call runs the whole evaluation. Pay attention to `extra_criteria`: that is the checklist the grader applies to every output.

```python
results = evaluator.run_evaluation(
    run_prompt_function=run_prompt,
    dataset_file="dataset.json",
    extra_criteria="""
    Each output must contain:
    - A total for daily calories
    - A breakdown of macronutrients
    - Meals naming exact foods, portion sizes, and times
    """,
)
```

Write your criteria as observable properties of the output, not as vibes. "Contains a daily calorie total" can be checked. "Is helpful and high quality" cannot, and a grader asked to check it will invent its own standard, possibly a different one for each case. Notice, too, that every criterion is a hint about what your prompt should eventually request explicitly. If the grader checks for portion sizes and your prompt never mentions portions, you have found your first fix before you even see a score.

## Analyzing Results

The evaluation writes an `output.html` report that you open in your browser. It shows the aggregate score and pass rate first, then one row per test case with the inputs, CLD's output, the grade, and the grader's reasoning. Read it in that order: the aggregate tells you where you stand, and the individual rows tell you why. The reasoning is the most valuable part, because it shows which criterion failed and how, which is exactly what your next prompt revision needs.

Do not be discouraged when your first score is low; that is expected. In this lesson's run, the naive meal-plan prompt averaged about 2.3 out of 10 with a 0% pass rate across its 50 cases. That is not the process failing; that is the process working. A low baseline is headroom, and now every improvement shows up as a number going up instead of a feeling. If your very first prompt scores 9 out of 10, be suspicious of your criteria before you celebrate your prompt.

## What's Next

With your baseline established, you can now apply techniques one at a time to this same meal-plan prompt and watch the score respond: being clear and direct, being specific, adding structure with XML tags, and providing examples. Each technique should move the evaluation score, giving you measurable progress toward your goal.

While you do that, keep the dataset and criteria frozen. The temptation to "improve" your test cases in the middle of the experiment is how teams end up comparing numbers that were never measuring the same thing.

## Key takeaways

- Prompt engineering is a loop: goal, baseline prompt, evaluate, apply one technique, re-evaluate.
- Fix the dataset and grading criteria while you iterate; change only the prompt.
- Write criteria as observable properties of the output.
- Keep the prompt behind a `run_prompt(inputs) -> text` function so the measurement code never changes.
- Start concurrency low to avoid throttling; scale to your quota.
- A low baseline score is expected and useful — it is the yardstick every technique is measured against.

---

[← Previous: Code-based grading](../15-code-based-grading/README.md) · [Module index](../../README.md) · [Next: Being clear and direct →](../17-being-clear-and-direct/README.md)
