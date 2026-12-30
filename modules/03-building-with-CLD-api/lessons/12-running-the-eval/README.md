# Running the eval

> **Source:** [Running the eval on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/running-the-eval) — Building with the CLD API, Section 2: Prompt evaluation.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- Building the core evaluation pipeline from three functions with distinct responsibilities
- `run_prompt`: merging a test case into the prompt template and calling CLD
- `run_test_case`: orchestrating one case end to end, with grading stubbed out for now
- `run_eval`: driving the whole dataset and collecting structured results
- Loading `dataset.json`, running the pipeline, and reading the results — including why the first outputs are too verbose

Your evaluation dataset is ready, so now you build the pipeline that runs it. For each test case, you'll merge it with your prompt, send it to CLD, and grade what comes back.

The workflow is simple to state: take your dataset of test cases, combine each one with your prompt template, send it to CLD for processing, then evaluate the output with a grader. The rest of this lesson turns that sentence into code.

## Building the core functions

Your pipeline is three functions, each with one specific responsibility. That decomposition is worth copying even in larger systems, because it separates the three things that change independently: your prompt, your grading logic, and your orchestration.

Start with the simplest one — the function that handles an individual prompt.

## The `run_prompt` function

This function takes a test case and merges it into your prompt template:

```python
def run_prompt(test_case):
    """Merge the prompt template with one test case; return CLD's reply."""
    prompt = f"""
    Please solve the following task:
    {test_case["task"]}
    """
    messages = []
    add_user_message(messages, prompt)
    output = chat(messages)
    return output
```

Notice how simple you're keeping the prompt. There are no formatting instructions at all — nothing about returning only code, JSON, or a regex, and nothing forbidding explanation. So expect CLD to return more verbose output than you need, wrapping artifacts in commentary.

That's expected at this stage. You're building and verifying the pipeline first; prompt refinement comes once you have measurement to judge it by. And because the template lives inside `run_prompt`, later iterations edit exactly one place.

## The `run_test_case` function

Next, the function that runs a single test case and grades the result:

```python
def run_test_case(test_case):
    """Run one test case through the prompt, then grade it."""
    output = run_prompt(test_case)

    # TODO: real grading goes here
    score = 10

    return {
        "output": output,
        "test_case": test_case,
        "score": score,
    }
```

For now your score is a hardcoded 10 — a placeholder, openly marked. Grading is where you'll spend significant time in the next lessons, but stubbing it lets you exercise the whole pipeline end to end today. Don't design the grader before you know the plumbing works.

The return shape, though, is final. Every result carries the model's `output`, the original `test_case` that produced it, and a `score`. Keeping input and output together in one record is what makes failure analysis possible later; a bare list of scores would tell you your prompt is weak, but not where.

## The `run_eval` function

Finally, the function that coordinates the entire evaluation:

```python
def run_eval(dataset):
    """Run every test case in the dataset and collect the results."""
    results = []
    for test_case in dataset:
        result = run_test_case(test_case)
        results.append(result)
    return results
```

It processes every test case in your dataset and collects the results into a single list. Sequential, synchronous, and obvious — exactly the right starting point. Each case waits for its API call before the next begins, which is slow but simple and debuggable. Parallelism comes later, once correctness is established; optimizing a pipeline whose outputs you haven't inspected yet is wasted effort.

## Running the evaluation

To execute your pipeline, load your frozen dataset and run it through your functions:

```python
with open("dataset.json", "r") as f:
    dataset = json.load(f)

results = run_eval(dataset)
```

The first time you run this, expect it to take some time. Even with CLD Haiku, a full dataset can take around 30 seconds, because each case is a separate request/response cycle. That latency is a real cost of evaluation, and it's why dataset size is a deliberate choice: more cases mean better statistics and slower, pricier iteration. You'll cover optimization techniques later.

## Examining the results

Your evaluation returns a structured JSON array, one object per test case. Print it to inspect what you got:

```python
print(json.dumps(results, indent=2))
```

Each result holds three pieces of information:

- **output** — CLD's complete response
- **test_case** — the original test case that was processed
- **score** — the evaluation score, currently hardcoded

Look at the outputs and you'll see the problem right away: CLD's responses are quite verbose, with explanations and formatting surrounding the code, JSON, and regexes. Since you gave no formatting instructions, that's exactly the behavior your prompt invites — and against your application's requirement of artifact only, no commentary, these outputs would fail. Now that failure is visible in structured records instead of anecdote.

Meanwhile every score reads 10, which means nothing until real grading replaces the stub. Your pipeline faithfully transports data; it doesn't judge it yet.

## What you've accomplished

At this point you've built the core evaluation pipeline. You can take your dataset, process it through CLD, and collect structured results. The major missing piece is grading — that hardcoded 10 needs to become actual evaluation logic.

This pipeline is the foundation of most Al evaluation systems. It may look simple, but you've just built the majority of what an eval pipeline actually does. The complexity lives in the details: better prompts, sophisticated grading, and performance optimizations.

One structural payoff to notice: because each function has one responsibility, you can test and replace each independently. Unit-test `run_prompt`'s template merging without grading, swap graders without touching generation, and later parallelize `run_eval` without changing either inner function. That's what lets this notebook-scale pipeline grow into a production system instead of being rewritten.

Next, you dive into graders, which transform your hardcoded scores into meaningful evaluations of CLD's performance.

## Key takeaways

- Structure the pipeline as three functions: `run_prompt` (template + call), `run_test_case` (one case + grade), `run_eval` (dataset driver).
- Stub grading with a placeholder score to verify the pipeline end to end before designing the grader.
- Each result record keeps output, test case, and score together for later failure analysis.
- Load the frozen `dataset.json` so runs are comparable; expect sequential runs to take tens of seconds.
- Verbose first outputs are the baseline problem the prompt iterations will fix — once grading can measure them.

---

Previous: [Generating test datasets](../11-generating-test-datasets/README.md) · [Back to module index](../../README.md) · Next: [Model-based grading](../13-model-based-grading/README.md)
