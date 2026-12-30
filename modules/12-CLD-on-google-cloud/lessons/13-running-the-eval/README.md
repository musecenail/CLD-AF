# Lesson 13: Running the Eval

> **Source:** [Running the eval — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/running-the-eval)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Structure an evaluation pipeline as three functions with separate responsibilities: run one prompt, run one test case, run the dataset.
- Merge a dataset record into a prompt template and capture the output.
- Use a placeholder score to validate the pipeline end to end before building real grading.
- Load a saved dataset, execute the run, and inspect structured results.
- Explain why the baseline prompt's verbose output is expected, and what will fix it.

Your dataset is ready, so now you build the pipeline that runs it. For each test case, you merge it with your prompt, send it to CLD, and grade what comes back.

The workflow is simple to state: dataset in, each case combined with the template, CLD processes it, and a grader evaluates the output. You split that workflow into three functions, because each part will evolve on its own — you will revise the prompt, build the grader, and optimize the runner.

## Building the Core Functions

You build three functions, each with one responsibility. You start with the smallest: the one that handles a single prompt.

## The run_prompt Function

This function takes a test case, merges it into your template, and returns CLD's response:

```python
def run_prompt(test_case: dict) -> str:
    """Merge the prompt template with one test case and return the output."""
    prompt = f"""Please solve the following task:

{test_case["task"]}
"""

    history = []
    add_user_turn(history, prompt)
    return send(history, temperature=0.0)
```

You keep the template inside this function so prompt iteration happens in exactly one place. When you later add format instructions — and you will, because this baseline has none — every test case picks up the change automatically. That is what makes your version comparisons clean.

Expect verbose output for now: explanations, headers, markdown fences around the code or JSON. That is not a pipeline bug. It is the measured behavior of a prompt that never asked for clean output, and seeing the failure in structured results is your evaluation doing its job.

## The run_test_case Function

This function runs one case end to end. You produce the output, grade it, and bundle everything into a result record:

```python
def run_test_case(test_case: dict) -> dict:
    """Run one test case and grade the result."""
    output = run_prompt(test_case)

    # TODO: real grading (next lessons)
    score = 10

    return {
        "output": output,
        "test_case": test_case,
        "score": score,
    }
```

Your hardcoded score of 10 is deliberate scaffolding. It lets you verify the whole pipeline — dataset loading, template merging, API calls, result collection — before you invest in grading logic.

If something is broken, you want to learn that from a three-case run with a fake score, not after building a sophisticated grader on top of a broken runner.

The result record's shape is the real deliverable here. Output, originating test case, and score travel together, so your analysis never has to re-join data from separate lists.

## The run_eval Function

This function coordinates the full run. You loop over the dataset and collect every result:

```python
def run_eval(dataset: list[dict]) -> list[dict]:
    """Run every test case in the dataset and collect results."""
    results = []
    for test_case in dataset:
        results.append(run_test_case(test_case))
    return results
```

Sequential execution is fine for a handful of cases. It will not stay fine: each case is a network round trip plus generation time, and even with a fast model like Haiku a full run takes on the order of thirty seconds. That grows linearly with dataset size and output length.

You address speed later with concurrency. The design point that matters now is that `run_test_case` is a self-contained unit of work — exactly what parallel execution needs.

## Running the Evaluation

You load your saved dataset and run it through the pipeline:

```python
import json

with open("dataset.json") as f:
    dataset = json.load(f)

results = run_eval(dataset)
```

Give the first run some time. Even with Haiku, processing a full dataset can take around 30 seconds, and you cover optimization techniques later.

## Examining the Results

You get back a structured JSON array, one object per test case:

```python
print(json.dumps(results, indent=2))
```

Each result carries three pieces of information:

- **output** — CLD's complete response
- **test_case** — the original case that produced it
- **score** — the evaluation score, still hardcoded for now

Read a few outputs closely. You check two things: that the mechanics are correct (right task in, corresponding answer out), and what the baseline prompt actually does across cases.

You should see the verbosity pattern clearly — fences and explanations around otherwise-correct code. That pattern sets up both your grading criteria, which will penalize extra formatting, and your prompt revisions, which will demand clean output.

Adopt a few operational habits now:

- **Save results, not just print them.** A timestamped file per run lets you diff prompt versions case by case, not just by average score.
- **Record the configuration.** Model, temperature, and prompt version belong with the results; a score without its configuration cannot be reproduced or compared.
- **Fail loudly per case.** If one API call errors, capture the error in that case's result instead of crashing the whole run. With larger datasets, one transient failure should not discard a complete evaluation. Retries and rate-limit handling belong in the runner as it matures.

## What We've Accomplished

You now have the core pipeline. You can take a dataset, process it through CLD on Vertex, and collect structured results. The major missing piece is grading: that hardcoded 10 needs to become real measurement.

This skeleton is the foundation of most Al evaluation systems. It may look simple, but you have built most of what an eval pipeline actually does. The complexity lives in the details — better prompts, sophisticated grading, performance optimizations.

Next, you replace the placeholder with graders and turn those scores into meaningful evaluations.

## Key takeaways

- Three functions, three responsibilities: `run_prompt` (template + call), `run_test_case` (run + grade + bundle), `run_eval` (loop the dataset).
- The prompt template lives in one place so every case sees the same version.
- A placeholder score validates the pipeline before grading exists.
- Results bundle output, test case, and score together; save them with their configuration.
- Baseline verbosity is expected and measurable — it is the failure the rest of the section fixes.
- Sequential runs are slow; self-contained test cases are the unit you will parallelize later.

---

**Previous:** [Lesson 12: Generating test datasets](../12-generating-test-datasets/README.md) · **Next:** [Lesson 14: Model-based grading](../14-model-based-grading/README.md) · [Back to Module 12 index](../../README.md)
