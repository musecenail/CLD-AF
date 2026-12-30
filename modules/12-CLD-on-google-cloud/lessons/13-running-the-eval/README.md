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

## From workflow to code

The previous lessons produced the ingredients: a baseline prompt template and a saved dataset of AWS tasks. This lesson builds the machine that runs them: for each test case, merge it into the template, send it to CLD, collect the output, and (soon) grade it. The design separates three concerns into three functions, because each will evolve independently — the prompt will be revised, the grader will be built, and the runner will be optimized.

## `run_prompt`: one test case in, one output out

The innermost function owns the prompt template. It takes a test-case record, substitutes its fields, and returns CLD's response:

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

Keeping the template inside this function means prompt iteration happens in exactly one place. When you later add format instructions — and you will, because this baseline has none — every test case picks up the change automatically, which is what makes version comparisons clean.

Expect the baseline's outputs to be verbose: explanations, headers, markdown fences around the code or JSON. That is not a bug in the pipeline; it is the measured behavior of a prompt that never asked for clean output. Seeing the failure in structured results, rather than suspecting it, is the evaluation doing its job.

## `run_test_case`: run, then grade

The middle function orchestrates a single case end to end: produce the output, grade it, and bundle everything into a result record.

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

The hardcoded score of 10 is deliberate scaffolding. It lets you verify the entire pipeline — dataset loading, template merging, API calls, result collection — before investing in grading logic. If something is broken, you want to learn that from a three-case run with a fake score, not after building a sophisticated grader on top of a broken runner. The result record's shape is the real deliverable here: output, the originating test case, and score travel together, so analysis never has to re-join data from separate lists.

## `run_eval`: the whole dataset

The outer function is a loop:

```python
def run_eval(dataset: list[dict]) -> list[dict]:
    """Run every test case in the dataset and collect results."""
    results = []
    for test_case in dataset:
        results.append(run_test_case(test_case))
    return results
```

Sequential execution is fine for a handful of cases. It will not stay fine: each case is a network round trip plus generation time, and even with a fast model like Haiku a full dataset run takes on the order of thirty seconds — and that grows linearly with dataset size and output length. The course addresses speed later with concurrency; the important design point now is that `run_test_case` is a self-contained unit of work, which is exactly what parallel execution needs.

## Executing and inspecting

Load the saved dataset and run:

```python
import json

with open("dataset.json") as f:
    dataset = json.load(f)

results = run_eval(dataset)
print(json.dumps(results, indent=2))
```

The output is a JSON array with one object per case: the full response text, the test case that produced it, and the (placeholder) score. Read a few outputs closely at this stage. You are checking two things: that the pipeline mechanics are correct — right task in, corresponding answer out — and what the baseline prompt's actual behavior looks like across cases. The verbosity pattern, fences and explanations around otherwise-correct code, should be obvious, and it sets up both the grading criteria (penalize extra formatting) and the prompt revisions (demand clean output) that follow.

A few operational habits worth adopting now:

- **Save results, not just print them.** Writing each run's results to a timestamped file lets you diff prompt versions case by case, not just by average score.
- **Record the configuration.** Model, temperature, and prompt version belong with the results; a score without its configuration cannot be reproduced or compared.
- **Fail loudly per case.** If one API call errors, capture the error in that case's result rather than crashing the whole run — with larger datasets, one transient failure should not discard an otherwise complete evaluation. (Retries and rate-limit handling belong in the runner as it matures.)

## What is built and what is missing

At this point the pipeline does everything except judge. Dataset in, structured results out, with a clean seam where grading plugs in. That is genuinely most of an evaluation system: the remaining work — model-based and code-based graders, prompt refinement, concurrency — improves the parts, but the skeleton does not change. The next two lessons replace the hardcoded 10 with real measurement.

## Key takeaways

- Three functions, three responsibilities: `run_prompt` (template + call), `run_test_case` (run + grade + bundle), `run_eval` (loop the dataset).
- The prompt template lives in one place so every case sees the same version.
- A placeholder score validates the pipeline before grading exists.
- Results bundle output, test case, and score together; save them with their configuration.
- Baseline verbosity is expected and measurable — it is the failure the rest of the section fixes.
- Sequential runs are slow; self-contained test cases are the unit you will parallelize later.

---

**Previous:** [Lesson 12: Generating test datasets](../12-generating-test-datasets/README.md) · **Next:** [Lesson 14: Model-based grading](../14-model-based-grading/README.md) · [Back to Module 12 index](../../README.md)
