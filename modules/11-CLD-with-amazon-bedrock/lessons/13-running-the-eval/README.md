# Lesson 13: Running the eval

**Source:** [Running the eval — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/running-the-eval)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Build the three-function eval pipeline: `run_prompt`, `run_test_case`, `run_eval`.
- Use a placeholder score to validate orchestration before grading exists.
- Load the saved dataset, execute the run, and inspect structured results.

## From workflow diagram to code

Lesson 11 described the loop; Lesson 12 produced `dataset.json`. This lesson builds the machinery that runs cases through the prompt: merge each test case into the template, send it to CLD, collect outputs in a structured results list. Grading is intentionally stubbed — first prove the plumbing, then add judgment.

The pipeline separates into three functions with one responsibility each. That separation is what lets grading, parallelism, and reporting be added later without rewiring everything.

## `run_prompt`: one case in, one output out

```python
def run_prompt(test_case: dict) -> str:
    """Merge the prompt template with one test case and return CLD's output."""
    prompt = f"""
Please solve the following task:

{test_case["task"]}
"""
    messages = []
    add_user_message(messages, prompt)
    return chat(messages)
```

The template is still the plain v1 from Lesson 12 — no formatting instructions — so outputs will tend to be verbose, wrapped in explanations the goal forbids. That is expected and even useful: the baseline run shows you exactly what the unaided prompt does, which is what later iterations must beat.

## `run_test_case`: run plus grade, packaged

```python
def run_test_case(test_case: dict) -> dict:
    """Run one case, grade it, and package everything together."""
    output = run_prompt(test_case)

    score = 10  # TODO: real grading (Lessons 14-15)

    return {
        "output": output,
        "test_case": test_case,
        "score": score,
    }
```

The hardcoded score of 10 is a placeholder with a purpose: it lets the full pipeline execute end to end before any grader exists, so orchestration bugs surface separately from grading bugs. The returned dictionary is the unit of record — output, the case that produced it, and its score travel together, which is what makes later failure analysis possible. Never store scores detached from the inputs and outputs that earned them.

## `run_eval`: the orchestrator

```python
def run_eval(dataset: list[dict]) -> list[dict]:
    """Run every test case and collect the results."""
    results = []
    for test_case in dataset:
        results.append(run_test_case(test_case))
    return results
```

Deliberately boring: a loop, an accumulator. Boring is good — the sophistication of an eval system lives in dataset quality and grading logic, not in orchestration cleverness.

## Executing and inspecting

```python
import json

with open("dataset.json") as f:
    dataset = json.load(f)

results = run_eval(dataset)
print(json.dumps(results, indent=2))
```

Set expectations on runtime: even on Haiku, a full dataset run takes real time — 30+ seconds for a modest set, scaling linearly with case count since calls are sequential. (Parallelizing is an optimization for later; correctness first.) The printed results are a list of records, one per case, each showing CLD's output — typically verbose at this stage — the original test case, and the placeholder score.

Read a few outputs by eye at this point. Even before grading, eyeballing confirms the pipeline is sane: tasks are being merged correctly, outputs address the tasks, and the format violations you will soon grade are visible in the raw text.

## What exists now, and what is missing

Accomplished: dataset loading, template merging, model calls, result collection — the complete skeleton of an evaluation system, and recognizably the same skeleton production eval frameworks use. Missing: any actual judgment. A constant score of 10 measures nothing, and the next two lessons replace it — first with a model grader assessing task-following quality, then with code graders checking format and syntax, then a combination of both.

Two small robustness habits are worth adding even at this stage. First, wrap each case in error handling so one failed API call records an error result instead of aborting the whole run and losing every completed case. Second, print or log progress as cases complete; on a multi-minute run, silence is indistinguishable from a hang, and knowing case 40 of 60 finished tells you the pipeline is healthy.

Finally, keep the runner deterministic in everything except the model itself: same dataset file, same template code, same model ID, same temperature across compared runs. When a score moves, you want exactly one candidate explanation — the prompt change you made — not a tangle of incidental differences. Version-controlling the dataset and the eval code alongside the prompt makes that discipline automatic rather than aspirational.
 That discipline also makes eval results reviewable by teammates who were not present for the run.

## Common mistakes

- **Building grading before plumbing**, then debugging both at once.
- **Detaching scores from cases/outputs**, making failures uninspectable.
- **Regenerating or editing the dataset mid-iteration** (see Lesson 12) and corrupting comparisons.
- **Being surprised by runtime** — sequential API calls add up; budget time and cost per run, especially as datasets grow.
- **Skipping the eyeball check** of raw outputs before trusting aggregate numbers.

## Key takeaways

- Three functions, three jobs: `run_prompt` executes, `run_test_case` runs + grades + packages, `run_eval` orchestrates.
- A placeholder score validates orchestration independently of grading.
- Results records keep output, test case, and score together for failure analysis.
- The skeleton is the easy part; grading quality is where eval systems earn their keep.

---

[Module index](../../README.md) · Previous: [Lesson 12: Generating test datasets](../12-generating-test-datasets/README.md) · Next: [Lesson 14: Model-based grading](../14-model-based-grading/README.md)

Small pipeline, lasting habits: that is the real deliverable of this lesson.
