# Running the eval

> **Source:** [Running the eval on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/running-the-eval) — Building with the CLD API, Section 2: Prompt evaluation.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- Building the core evaluation pipeline from three functions with distinct responsibilities
- `run_prompt`: merging a test case into the prompt template and calling CLD
- `run_test_case`: orchestrating one case end to end, with grading stubbed out for now
- `run_eval`: driving the whole dataset and collecting structured results
- Loading `dataset.json`, running the pipeline, and reading the results — including why the first outputs are too verbose

## The pipeline in outline

With a frozen dataset in hand, evaluation is a loop: take each test case, merge it into the prompt template, send it to CLD, grade the output, and collect the result. The lesson builds that loop as three nested functions, each with one job. The decomposition is worth copying even in larger systems, because it separates the three things that change independently: the prompt, the grading logic, and the orchestration.

## `run_prompt`: one case through CLD

The innermost function owns the prompt template. It takes a test case, interpolates the task, and returns CLD's raw output:

```python
def run_prompt(test_case):
    """Merge the prompt template with one test case and return CLD's reply."""
    prompt = f"""
    Please solve the following task:
    {test_case["task"]}
    """
    messages = []
    add_user_message(messages, prompt)
    return chat(messages)
```

Note that the template still contains no formatting instructions — nothing about returning only code, JSON, or a regex, and nothing forbidding explanation. CLD will therefore answer verbosely, wrapping artifacts in commentary. That is expected at this stage: the pipeline is being built and verified first, and prompt refinement comes after measurement exists to judge it. Keeping the prompt inside `run_prompt` means later iterations edit exactly one place.

## `run_test_case`: one case, graded

The middle function runs a single case and packages the outcome:

```python
def run_test_case(test_case):
    """Run one test case and grade the result."""
    output = run_prompt(test_case)

    # TODO: real grading goes here
    score = 10

    return {
        "output": output,
        "test_case": test_case,
        "score": score,
    }
```

The score is a hardcoded 10 — a placeholder, openly marked. This is a deliberate construction technique: stub the part you have not designed yet (grading, the subject of the next two lessons) so the rest of the pipeline can be exercised end to end today. The return shape, however, is final: every result carries the model's `output`, the original `test_case` that produced it, and a `score`. Keeping input and output together in one record is what makes later failure analysis possible; a bare list of scores would tell you the prompt is weak but not where.

## `run_eval`: the whole dataset

The outer function is a simple driver:

```python
def run_eval(dataset):
    """Run every test case in the dataset and collect the results."""
    results = []
    for test_case in dataset:
        result = run_test_case(test_case)
        results.append(result)
    return results
```

Sequential, synchronous, and obvious — the right starting point. Each case waits for its API call before the next begins, which is slow but simple and debuggable. Parallelism and other optimizations come later, once correctness is established; optimizing a pipeline whose outputs you have not yet inspected is wasted effort.

## Running it

Load the frozen dataset and execute:

```python
with open("dataset.json", "r") as f:
    dataset = json.load(f)

results = run_eval(dataset)
print(json.dumps(results, indent=2))
```

Expect the run to take a while — on the order of 30 seconds for a full dataset even on a fast model like Haiku, because each case is a separate request/response cycle. That latency is a real cost of evaluation and a reason dataset size is a deliberate choice, not an afterthought: more cases mean better statistics and slower, pricier iteration.

## Reading the results

The output is a JSON array with one object per case, each holding `output`, `test_case`, and `score`. Two observations stand out on the first run. First, the outputs are verbose: explanations and formatting surround the code, JSON, and regexes, exactly as the unadorned prompt invites. Against the application's requirement — artifact only, no commentary — these outputs would fail, and now that failure is visible in structured records rather than anecdote. Second, every score reads 10, which is meaningless until real grading replaces the stub. The pipeline faithfully transports data; it does not yet judge it.

That combination is precisely the intended state. The majority of what an evaluation system does — dataset handling, template merging, model calls, result collection — is now built and working. What remains is where the real design effort lives: better prompts, credible grading, and performance. The next lessons replace the hardcoded score, first with model-based grading and then with code-based grading.

A final structural point: because each function has one responsibility, each can be tested and replaced independently. You can unit-test `run_prompt`'s template merging without grading, swap graders without touching generation, and later parallelize `run_eval` without changing either inner function. That separability is what lets this notebook-scale pipeline grow into a production evaluation system instead of being rewritten.

## Key takeaways

- Structure the pipeline as three functions: `run_prompt` (template + call), `run_test_case` (one case + grade), `run_eval` (dataset driver).
- Stub grading with a placeholder score to verify the pipeline end to end before designing the grader.
- Each result record keeps output, test case, and score together for later failure analysis.
- Load the frozen `dataset.json` so runs are comparable; expect sequential runs to take tens of seconds.
- Verbose first outputs are the baseline problem the prompt iterations will fix — once grading can measure them.

---

Previous: [Generating test datasets](../11-generating-test-datasets/README.md) · [Back to module index](../../README.md) · Next: [Model-based grading](../13-model-based-grading/README.md)
