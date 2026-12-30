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

You build a custom evaluation workflow in two moves: first you write the prompt, then you create test data that shows how it performs. Here, your prompt helps users produce AWS-specific code.

## Setting Up the Goal

Your prompt needs to handle three kinds of AWS output:

- Python code, such as a function that parses an ARN
- JSON configuration files, such as a Lambda function setup
- Regular expressions, such as one that checks an S3 bucket name

Your key requirement is clean output. When a user asks for help, you return only the code, JSON, or regex — no explanations, headers, or footers around it.

That requirement is what makes the prompt evaluable. Format compliance is checkable, and it is exactly the kind of thing that breaks silently in production.

Here is your starting template, Prompt v1. You keep it deliberately naive:

```python
def build_prompt(task: str) -> str:
    return f"""Please provide a solution to the following task:

{task}
"""
```

You say nothing about format, so CLD will happily wrap answers in prose. Your evaluation exists to measure that failure and drive the prompt improvements that fix it.

## Creating an Evaluation Dataset

Your dataset holds the inputs you feed into the prompt. Each record fills the template's slots, and this template has one slot, `task`, so each record is an object with a `task` property:

```json
[
  {"task": "Create a Python function to extract the AWS region from an ARN"},
  {"task": "Write a JSON configuration for an AWS Lambda function"},
  {"task": "Develop a regular expression to validate an AWS S3 bucket name"}
]
```

You design the record shape first for a reason. Your runner will merge records into the template mechanically, and your grader will read the same fields. If a later prompt version needs more inputs — a difficulty level, an expected format — your schema grows with it.

You can build the dataset two ways:

- **Assemble it manually.** You get the highest fidelity: real user requests, known edge cases, cases drawn from past failures. But you scale slowly, and you only cover what you think to include.
- **Generate it with CLD.** You move fast and cover a lot of ground by asking the model to invent tasks to your specification. The risk is that generated cases reflect the model's picture of your domain, which may miss how real users actually phrase things.

In practice, you treat generated data as a strong starting point and mix in real and hand-written cases as they arrive. Every production failure becomes a permanent regression case.

For generation itself, you pick a faster, cheaper model such as Haiku. You are producing test inputs, not production output, and you may generate many.

## Generating Test Data with Code

Now you write a function that asks CLD for test cases. Your generation prompt needs five things: what the dataset is for, the exact output shape, an example of that shape, scope constraints, and a count.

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

Every element earns its place. Your purpose statement orients the model. Your example output pins the schema far more reliably than prose alone. Your constraints keep cases small enough to grade and realistic for the product. Your count controls dataset size.

Pay special attention to the scope constraints. Without "single function / single object / single regex," your generated tasks balloon into multi-file projects whose outputs are hard to grade and unrepresentative of the feature.

Note the count. You generate 3 records here to learn the mechanics cheaply. For a score you intend to trust, you generate more — dozens at minimum — and you budget a little time to review what came back.

## Implementing the Generation Logic

You need clean JSON back, so you reuse the bracket technique from Lesson 9: prefill the opening JSON fence, stop at the closing fence, then parse.

```python
import json

def generate_dataset(count: int = 3) -> list[dict]:
    history = []
    add_user_turn(history, GENERATION_PROMPT.replace("3 objects", f"{count} objects"))
    add_assistant_turn(history, "```json")

    text = send(history, stop_sequences=["```"])
    return json.loads(text.strip())
```

This is the structured-data pattern applied to your own tooling. Your dataset generator is just another CLD call on Vertex whose output must be machine-readable.

Parsing with `json.loads` validates the shape immediately. If generation occasionally produces malformed JSON, the failure is loud and local, and you can retry.

## Testing and Saving the Dataset

When you run the function, you should get realistic cases back: an ARN-parsing function, a Lambda configuration, an S3 bucket-name regex with its constraints spelled out.

You read generated cases before you trust them. Discard duplicates, fix tasks that are ambiguous or out of scope, and check the mix across your output types. A dataset skewed entirely to Python tasks leaves your JSON and regex behavior unmeasured.

Then you save the dataset instead of regenerating it on every run:

```python
dataset = generate_dataset()

with open("dataset.json", "w") as f:
    json.dump(dataset, f, indent=2)
```

A saved, versioned dataset makes your scores comparable across prompt versions: same inputs, same grader, only the prompt changes. If you regenerate fresh cases each run, you confound prompt improvements with dataset differences.

Treat `dataset.json` as test infrastructure. Commit it, review changes to it, and grow it deliberately as you learn where the prompt fails. Your test cases are now ready for the next steps of the workflow.

## Key takeaways

- Define the evaluation goal first, including format requirements like "clean output only"; that is what the dataset must stress.
- Dataset records mirror the prompt template's inputs — here, one `task` field per record.
- Generate cases with a fast model for breadth, then review, deduplicate, and mix in real cases over time.
- The generation prompt needs purpose, example output, scope constraints, and a count.
- Extract with the prefill/stop bracket, validate by parsing, and save the dataset so runs stay comparable.

---

**Previous:** [Lesson 11: A typical eval workflow](../11-a-typical-eval-workflow/README.md) · **Next:** [Lesson 13: Running the eval](../13-running-the-eval/README.md) · [Back to Module 12 index](../../README.md)
