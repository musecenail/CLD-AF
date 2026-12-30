# Generating test datasets

> **Source:** [Generating test datasets on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/generating-test-datasets) — Building with the CLD API, Section 2: Prompt evaluation.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- Setting up the running example: a prompt that produces AWS Python code, JSON configuration, or regular expressions with no extra commentary
- The shape of an evaluation dataset — a JSON array of task objects
- Using CLD itself, on a fast model, to generate the dataset
- The `generate_dataset()` function: a meta-prompt with an example output format, plus prefill and stop sequence to get parseable JSON
- Saving the dataset to `dataset.json` for the evaluation run

## Setup note

The lesson works in a Jupyter notebook (`001_prompt_evals.ipynb` from the course downloads) placed beside your `.env` file, with the pinned SDK installed (`anthropic<1` plus `python-dotenv`) and the kernel restarted afterward. The helpers from Section 1 — `add_user_message`, `add_assistant_message`, and `chat` with system, temperature, and stop-sequence support — are reused as-is.

## The goal: clean AWS code output

The example application helps users write AWS-specific artifacts in three formats:

- **Python code** — for example, a function that pulls the account ID out of an ARN
- **JSON configuration files** — policies, rules, and similar structured documents
- **Regular expressions** — patterns for matching AWS identifiers and log lines

The defining requirement is cleanliness: the reply must be *only* the code, JSON, or regex — no explanations, headers, or footers — because the output is meant to be copied or consumed directly. That requirement is what makes this a good evaluation subject: "did it return only the artifact?" is checkable, and failures are obvious.

The starting prompt, version 1, is deliberately plain:

```python
prompt = f"""
Please provide a solution to the following task:
{task}
"""
```

It says nothing about format or commentary, so it will likely score poorly on the cleanliness requirement. That is fine — its job is to be the measured baseline that later versions improve on.

## What an eval dataset looks like

The dataset is a list of inputs to feed the prompt template. Here it is a JSON array of objects, each with a single `task` property describing something CLD should accomplish:

```json
[
  {"task": "Write a Python function that extracts the account ID from an AWS ARN"},
  {"task": "Create a JSON IAM policy that allows read-only access to one S3 bucket"},
  {"task": "Write a regex that matches an EC2 instance ID"}
]
```

Each record, merged into the prompt template, becomes one evaluation case whose output will be graded. You can write these records by hand — best when you have real production inputs — or generate them automatically. Generation is faster and often more diverse than what one developer brainstorms, and since dataset creation is bulk work with modest quality demands, it is a perfect job for a fast, inexpensive model such as Haiku rather than the full-strength model you evaluate with.

## Generating the dataset with CLD

The generation function sends CLD a meta-prompt: a prompt whose output is test data for another prompt. A well-formed meta-prompt specifies the domain (AWS tasks), the output types (Python, JSON, or regex), the exact JSON shape with an example, and constraints that keep cases gradeable — each task solvable by a single function, a single JSON object, or a single regex, without requiring much code. It also states how many objects to produce; the lesson generates three to keep the example quick and cheap.

```python
import json

def generate_dataset():
    prompt = """
    Create test cases for evaluating a prompt that produces Python, JSON,
    or regular expressions for AWS-related tasks.

    Return a JSON array of objects, each with one "task" field describing
    something that can be completed with a single Python function, a single
    JSON object, or a single regex. Keep each task small.

    Example shape:
    [
      {"task": "Description of the task"}
    ]

    Generate 3 objects.
    """

    messages = []
    add_user_message(messages, prompt)
    add_assistant_message(messages, "```json")
    text = chat(messages, stop_sequences=["```"])
    return json.loads(text)
```

Note the reuse of the structured-data technique from Section 1: prefilling the assistant turn with an opening ```` ```json ```` fence and stopping on the closing fence yields bare JSON that `json.loads` can parse directly. Evaluation infrastructure is itself an application of the same prompting mechanics — a good sign the techniques compose.

Running it returns three task objects spanning the target formats — a Python function task, a JSON configuration task, and a regex task, all AWS-flavored. Before trusting a generated dataset, read it: check that tasks are in scope, solvable as specified, and varied rather than three rewordings of one idea. Generation is a draft, and a quick human pass is cheap insurance against evaluating on nonsense. For a production dataset you would also scale up the count — three cases demonstrate the pipeline; dozens to hundreds make scores meaningful — and consider seeding generation with categories or difficulty levels so coverage is deliberate rather than accidental.

## Saving the dataset

Persist the dataset to disk so every evaluation run uses identical cases:

```python
with open("dataset.json", "w") as f:
    json.dump(dataset, f, indent=2)
```

Saving is not bookkeeping trivia; it is what makes scores comparable. If the dataset were regenerated for each prompt version, score changes could reflect easier or harder cases rather than a better prompt. A frozen `dataset.json`, versioned alongside the prompt, turns evaluation into a controlled experiment. When you later expand the dataset, do it explicitly and re-baseline, rather than letting it drift silently.

## Key takeaways

- The running example: AWS Python/JSON/regex generation where output must contain the artifact and nothing else; prompt v1 is the naive baseline.
- A dataset is a JSON array of task objects, one evaluation case each.
- CLD on a fast model can generate the dataset from a meta-prompt that specifies domain, formats, shape, constraints, and count.
- Prefill plus stop sequence makes the generated dataset parseable JSON.
- Review generated cases, then freeze them in `dataset.json` so prompt versions are compared on identical tests.

---

Previous: [A typical eval workflow](../10-a-typical-eval-workflow/README.md) · [Back to module index](../../README.md) · Next: [Running the eval](../12-running-the-eval/README.md)
