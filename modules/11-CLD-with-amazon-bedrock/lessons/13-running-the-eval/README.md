# Lesson 13: Running the eval

**Source:** [Running the eval — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/running-the-eval)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Build the three-function eval pipeline: `run_prompt`, `run_test_case`, `run_eval`.
- Use a placeholder score to validate orchestration before grading exists.
- Load the saved dataset, execute the run, and inspect structured results.

You have the workflow from Lesson 11 and `dataset.json` from Lesson 12. Now you'll build the code that runs cases through the prompt, with grading stubbed so you prove the plumbing first.

## Building the Core Functions

Here's the job: merge each case into the template, send it to CLD, and collect outputs in a structured list. You'll split it into three functions, one responsibility each, so grading, parallelism, and reporting can be added later without rewiring.

## The run_prompt Function

Here's the function that runs one case:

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

This is still the plain v1 prompt from Lesson 12, with no formatting instructions, so expect verbose outputs wrapped in forbidden explanations. That's useful: the baseline shows what the unaided prompt does, which later versions must beat.

## The run_test_case Function

Next, wrap that call with grading and packaging:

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

The hardcoded 10 is a purposeful placeholder: it lets the pipeline run end to end before any grader exists, so orchestration bugs surface separately from grading bugs. The returned dictionary is your unit of record — output, case, and score travel together, enabling later failure analysis. Never store scores detached from what earned them.

## The run_eval Function

Finally, the orchestrator:

```python
def run_eval(dataset: list[dict]) -> list[dict]:
    """Run every test case and collect the results."""
    results = []
    for test_case in dataset:
        results.append(run_test_case(test_case))
    return results
```

Deliberately boring: a loop and an accumulator. Boring is good — sophistication lives in dataset quality and grading, not orchestration cleverness.

## Running the Evaluation

Load the dataset and run it:

```python
import json

with open("dataset.json") as f:
    dataset = json.load(f)

results = run_eval(dataset)
print(json.dumps(results, indent=2))
```

Expect real runtime: even on Haiku, 30+ seconds for a modest set, scaling linearly since calls are sequential. Parallelize later; correctness first.

## Examining the Results

You get a list of records, one per case: CLD's output (typically verbose now), the test case, and the placeholder score.

Read a few by eye. Before grading, this confirms the pipeline is sane: tasks merge correctly, outputs address them, and the format violations you'll soon grade are visible in the raw text.

## What We've Accomplished

Here's what you have: dataset loading, template merging, model calls, result collection — the complete skeleton of an evaluation system, recognizably the one production frameworks use. What's missing is judgment; a constant 10 measures nothing. The next two lessons replace it: a model grader for task-following, code graders for format and syntax, then a combination.

Two habits are worth adding now. Wrap each case in error handling, so one failed API call records an error instead of aborting the run and losing completed cases. And log progress: on a multi-minute run, silence looks like a hang, while "case 40 of 60" tells you the pipeline is healthy.

Finally, keep everything except the model deterministic across compared runs: same dataset, template, model ID, and temperature. When a score moves, you want one candidate explanation — your prompt change. Version-controlling dataset and eval code with the prompt makes that automatic and results reviewable by absent teammates.

Watch out for these common mistakes:

- **Building grading before plumbing.** You'll end up debugging both at once.
- **Detaching scores from cases and outputs.** Your failures become impossible to inspect.
- **Regenerating or editing the dataset mid-iteration.** As you saw in Lesson 12, this corrupts your comparisons.
- **Being surprised by runtime.** Sequential API calls add up, so budget time and cost per run, especially as your dataset grows.
- **Skipping the eyeball check.** Look at raw outputs before you trust aggregate numbers.

Small pipeline, lasting habits: that is the real deliverable of this lesson.

## Key takeaways

- Three functions, three jobs: `run_prompt` executes, `run_test_case` runs + grades + packages, `run_eval` orchestrates.
- A placeholder score validates orchestration independently of grading.
- Results records keep output, test case, and score together for failure analysis.
- The skeleton is the easy part; grading quality is where eval systems earn their keep.

---

[Module index](../../README.md) · Previous: [Lesson 12: Generating test datasets](../12-generating-test-datasets/README.md) · Next: [Lesson 14: Model-based grading](../14-model-based-grading/README.md)
