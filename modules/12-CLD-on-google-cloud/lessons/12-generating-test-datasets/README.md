# Lesson 12: Generating Test Datasets

> **Source:** [Generating test datasets — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/generating-test-datasets)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Define an evaluation goal precisely enough to generate test cases against it.
- Design a dataset record shape that matches your prompt template's inputs.
- Use CLD itself to generate a dataset, with a generation prompt that constrains scope and format.
- Extract clean JSON from the generation call using the prefill-plus-stop-sequence bracket.
- Save the dataset to a file so evaluation runs are repeatable and comparable.

## The running example: an AWS code assistant

This section builds a real evaluation around a concrete prompt. The product idea: a helper that writes AWS-specific artifacts for users. It must produce three kinds of output —

- **Python code** (for example, a function that parses an ARN),
- **JSON configuration** (for example, a Lambda function configuration),
- **regular expressions** (for example, validating an S3 bucket name),

—and the key requirement is that the output be **clean**: just the code, JSON, or regex, with no explanations, headers, or footers. That requirement is what makes the prompt evaluable: format compliance is checkable, and it is exactly the kind of thing that breaks silently in production.

The baseline prompt (v1) is intentionally naive:

```python
def build_prompt(task: str) -> str:
    return f"""Please provide a solution to the following task:

{task}
"""
```

It says nothing about format, so CLD will happily wrap answers in prose. The evaluation exists to measure that failure and drive the prompt improvements that fix it.

## Dataset shape follows the template

An evaluation dataset is a list of records, one per test case, whose fields fill the prompt template's slots. This template has one slot, `task`, so each record is an object with a `task` property:

```json
[
  {"task": "Create a Python function to extract the AWS region from an ARN"},
  {"task": "Write a JSON configuration for an AWS Lambda function"},
  {"task": "Develop a regular expression to validate an AWS S3 bucket name"}
]
```

Designing the record shape first matters: the runner (next lesson) will merge records into the template mechanically, and the grader will read the same fields. If a future prompt version needs more inputs — say, a difficulty level or an expected format field — the dataset schema grows with it.

## Manual vs. generated datasets

Two ways to obtain records:

- **Assemble manually.** Highest fidelity: real user requests, known edge cases, cases derived from past failures. Slow to scale, and limited by what you think to include.
- **Generate with CLD.** Fast and broad: ask the model to invent tasks matching your specification. The risk is that generated cases reflect the model's idea of your domain, which may miss how real users actually phrase things.

In practice, generated datasets are an excellent starting point and a good way to bulk up coverage; real and hand-written cases should be mixed in as they become available, especially every production failure, which becomes a permanent regression case. For generation itself, a faster, cheaper model such as Haiku is the sensible choice — you are producing test inputs, not production output, and you may generate many.

## The generation prompt

Generating a usable dataset is itself a prompting task. The generation prompt must specify: what the dataset is for, the exact output shape, an example of that shape, scope constraints, and how many records to produce. In original wording, the structure is:

```python
GENERATION_PROMPT = """
Generate an evaluation dataset for prompt evaluation. The dataset will
test prompts that produce Python, JSON, or regular expressions for
AWS-related tasks. Produce an array of objects, each describing one
task that requires Python, JSON, or a regex to complete.

Example output:
```json
[
    {"task": "Description of task"}
]
```

Constraints:
- Each task must be solvable with a single Python function, a single
  JSON object, or a single regex.
- Tasks should not require writing much code.
- Cover a mix of Python, JSON, and regex tasks.

Generate 3 objects.
"""
```

Every element earns its place. The purpose statement orients the model; the example output pins the schema far more reliably than prose alone; the constraints keep cases small enough to grade and realistic for the product; the count controls dataset size. The scope constraints deserve emphasis: without "single function / single object / single regex," generated tasks balloon into multi-file projects whose outputs are hard to grade and unrepresentative of the feature.

Note the count: the lesson generates 3 records to learn the mechanics cheaply. For a score you intend to trust, generate more — dozens at minimum — and expect to spend a little time reviewing what came back.

## Extracting clean JSON from the generation call

The generation call uses the bracket technique from Lesson 9: prefill the opening JSON fence, stop at the closing fence, parse the result.

```python
import json

def generate_dataset(count: int = 3) -> list[dict]:
    history = []
    add_user_turn(history, GENERATION_PROMPT.replace("3 objects", f"{count} objects"))
    add_assistant_turn(history, "```json")

    text = send(history, stop_sequences=["```"])
    return json.loads(text.strip())
```

This is the structured-data pattern applied to your own tooling: the dataset generator is just another CLD call whose output must be machine-readable. Parsing with `json.loads` validates the shape immediately; if generation occasionally produces malformed JSON, the failure is loud and local, and you can retry.

Typical output looks like the three example tasks above — an ARN-parsing function, a Lambda configuration, an S3 bucket-name regex with its constraints spelled out. Read generated cases before trusting them: discard duplicates, fix tasks that are ambiguous or out of scope, and check the mix across your output types. A dataset skewed entirely to Python tasks would leave JSON and regex behavior unmeasured.

## Saving the dataset

Persist the dataset to a file rather than regenerating it per run:

```python
dataset = generate_dataset()

with open("dataset.json", "w") as f:
    json.dump(dataset, f, indent=2)
```

A saved, versioned dataset is what makes scores comparable across prompt versions: same inputs, same grader, only the prompt changes. Regenerating fresh cases each run would confound prompt improvements with dataset differences. Treat `dataset.json` as test infrastructure — commit it, review changes to it, and grow it deliberately as you learn where the prompt fails.

## Key takeaways

- Define the evaluation goal first, including format requirements like "clean output only"; that is what the dataset must stress.
- Dataset records mirror the prompt template's inputs — here, one `task` field per record.
- Generate cases with a fast model for breadth, then review, deduplicate, and mix in real cases over time.
- The generation prompt needs purpose, example output, scope constraints, and a count.
- Extract with the prefill/stop bracket, validate by parsing, and save the dataset so runs stay comparable.

---

**Previous:** [Lesson 11: A typical eval workflow](../11-a-typical-eval-workflow/README.md) · **Next:** [Lesson 13: Running the eval](../13-running-the-eval/README.md) · [Back to Module 12 index](../../README.md)
