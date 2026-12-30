# Lesson 14: Model-based grading

**Source:** [Model based grading — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/model-based-grading)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Compare code, model, and human graders and what each is good at.
- Define explicit evaluation criteria and assign each to the right grader type.
- Implement a model grader returning structured strengths/weaknesses/reasoning/score.
- Integrate it into `run_test_case` and compute the average score.

Your pipeline runs, but the score is still a placeholder. Now you'll replace it with a model grader, and see where code and human graders fit so each criterion goes to the right one.

## Types of Graders

A grader takes a test case and the model's output and returns measurable feedback, usually a score from 1 to 10 (10 excellent, 1 poor). Here's what each family is good at.

### Code Graders

Code graders are checks you write: output length, presence or absence of words, syntax validation for JSON/Python/regex, readability metrics. They're deterministic and free to run, but limited to what code can verify — you need a measurable signal.

### Model Graders

Model graders use a second model call to assess the first output: overall quality, instruction following, completeness, helpfulness, safety. They're flexible and semantic, at the cost of an extra API call and some inconsistency.

### Human Graders

Human graders are people scoring by hand, with maximum flexibility and judgment on quality, comprehensiveness, depth, conciseness, and relevance — but slow, tedious, and expensive at scale. Reserve them for calibrating the other two.

Mature systems mix all three: code for what's checkable, models for what needs judgment, humans to audit both. Model and human graders can also work comparatively — two versions' outputs, which is better? — though this lesson uses absolute scoring.

## Defining Evaluation Criteria

Before writing grading code, write down your criteria; grading without them gives numbers without meaning. For the code-generation example, three criteria cover the goal:

- **Format** — only Python, JSON, or regex, with no explanation or wrapping.
- **Valid syntax** — the artifact parses or compiles.
- **Task following** — the artifact actually solves the user's task, accurately.

Here's the assignment: format and syntax are mechanically checkable, so they belong to a code grader (Lesson 15). Task following needs understanding of intent and correctness, so it's model grader territory. Splitting criteria this way keeps each grader doing what it's reliable at — you don't ask a model to count characters or regex to judge quality.

## Implementing a Model Grader

Your grader is itself a prompt, engineered like any other, plus structured output extraction:

```python
import json

def grade_by_model(test_case: dict, output: str) -> dict:
    eval_prompt = f"""
You are an expert code reviewer. Evaluate this Al-generated solution.

Task: {test_case["task"]}

Solution:
{output}

Respond with a JSON object containing:
- "strengths": array of 1-3 key strengths
- "weaknesses": array of 1-3 key areas for improvement
- "reasoning": a concise explanation of your assessment
- "score": a number from 1 to 10
"""
    messages = []
    add_user_message(messages, eval_prompt)
    add_assistant_message(messages, "```json")
    eval_text = chat(messages, stop_sequences=["```"])
    return json.loads(eval_text.strip())
```

Here's the load-bearing detail: ask for **strengths, weaknesses, and reasoning alongside the score**. A bare number tends to cluster around a noncommittal 6; articulating what's good and bad first — reasoning before verdict — spreads scores out and tracks real quality better. The reasoning also doubles as debugging output when a score surprises you.

The prefill-plus-stop extraction (Lesson 9) makes the reply parseable JSON, not prose about JSON.

## Integrating the Grader

Now wire it in, replacing Lesson 13's placeholder inside `run_test_case`:

```python
def run_test_case(test_case: dict) -> dict:
    output = run_prompt(test_case)
    model_grade = grade_by_model(test_case, output)
    return {
        "output": output,
        "test_case": test_case,
        "score": model_grade["score"],
        "reasoning": model_grade["reasoning"],
    }
```

Keep `reasoning` in the result record, so "why did this case score 4?" is answered in your data, not lost.

## Calculating Average Scores

Finally, aggregate in `run_eval`:

```python
from statistics import mean

def run_eval(dataset: list[dict]) -> list[dict]:
    results = [run_test_case(case) for case in dataset]
    average = mean(r["score"] for r in results)
    print(f"Average score: {average:.2f}")
    return results
```

That average is your headline metric for comparing versions (Lesson 11). Track it across iterations: a rising average on a fixed dataset with a fixed grader is real progress.

Be honest about limits. Model graders are somewhat inconsistent — the same output can score differently across runs — and bring biases like favoring verbosity or a style. Mitigate with low grading temperature, explicit criteria and score anchors, reasoning-before-score, and periodic human spot-checks. None of this disqualifies the approach: an imperfect signal applied uniformly beats unaided intuition. Just treat scores as measurements with error bars, especially small differences on small datasets.

Cost matters too: grading doubles your API calls, one to generate and one to judge. Use a fast grading model where quality allows and reserve human review for samples, keeping the loop affordable enough to run often — an eval you run often beats a perfect one you run rarely.

Watch out for these common mistakes:

- **Asking for a bare score.** You'll get a pile of 6s. Require strengths, weaknesses, and reasoning first.
- **Grading without written criteria.** The model will invent its own standards on each call.
- **Assigning mechanical checks to the model grader, or semantic judgment to code.** Split criteria by grader strength instead.
- **Discarding the reasoning.** You lose the explanation when scores look wrong.
- **Over-trusting small deltas.** On tiny datasets, grader variance can swamp real differences.

## Key takeaways

- Code, model, and human graders complement each other; assign criteria to the grader that can actually verify them.
- For code generation: format + syntax → code grader; task following → model grader.
- Elicit strengths, weaknesses, and reasoning before the score to avoid middling-score collapse.
- Integrate into `run_test_case`, average across the dataset, and compare versions on that metric.

---

[Module index](../../README.md) · Previous: [Lesson 13: Running the eval](../13-running-the-eval/README.md) · Next: [Lesson 15: Code-based grading](../15-code-based-grading/README.md)
