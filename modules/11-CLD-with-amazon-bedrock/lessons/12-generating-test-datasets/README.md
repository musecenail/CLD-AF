# Lesson 12: Generating test datasets

**Source:** [Generating test datasets — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/generating-test-datasets)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Define a concrete eval goal with explicit output requirements.
- Generate test cases with CLD and extract them as clean JSON.
- Save the dataset to disk so runs are repeatable and comparable.

In this lesson, you'll define what success looks like for a real example and have CLD generate test cases for it. Then you'll save those cases, so every run uses the same inputs.

## Setting Up the Goal

Here's your running example: a feature that helps users write AWS-specific artifacts. Given a task description, it returns exactly one of a Python function, a JSON configuration, or a regular expression — with **no** explanations, headers, or extra formatting.

That last requirement makes the example instructive. "Only the code" is a crisp, checkable criterion, and crisp criteria are what your graders (Lessons 14–15) feed on.

Before you generate any data, pin down three things:

- **Input shape:** a natural-language task description.
- **Output types:** Python, JSON, or regex.
- **Format contract:** the artifact alone, with nothing around it.

Your baseline prompt is deliberately plain — it just asks for a solution:

```python
def build_prompt(task: str) -> str:
    return f"Please provide a solution to the following task: {task}"
```

That's the point: your eval measures how far plain gets you.

## Creating Evaluation Datasets

An evaluation dataset is a list of input records you'll merge into the template one at a time. You can:

- **Write cases by hand** — full control, but slow and subject to your blind spots (Lesson 10).
- **Generate them with CLD** — fast, varied, and surprisingly realistic, if you review what it invents.

Generation is the pragmatic default for bootstrapping. Use a fast, cheap model like Haiku: you're manufacturing inputs in bulk, not solving hard problems, and that's Haiku's home turf (Lesson 1). Mix in hand-written and production-harvested cases later as real failures appear.

## Generating Test Data with Code

Here's the generator. It asks CLD for tasks in a strict JSON shape, using prefill plus stop sequence (Lesson 9) for parseable output:

```python
import json

def generate_dataset(count: int = 3) -> list[dict]:
    prompt = f"""
Generate {count} AWS-related tasks that require Python, JSON, or Regex solutions.
Focus on tasks solvable by a single Python function, a single JSON object,
or a short regular expression.

Respond with a JSON array of objects, each shaped like:
[{{"task": "Description of the task"}}]
"""
    messages = []
    add_user_message(messages, prompt)
    add_assistant_message(messages, "```json")
    text = chat(messages, stop_sequences=["```"])
    return json.loads(text.strip())
```

Notice the pieces assembling: message helpers (Lesson 4), the `chat` wrapper, prefill and stop sequence (Lessons 8–9), defensive parsing. The example shape anchors the schema; the fence trick guarantees the reply is the JSON array and nothing else.

Generated tasks look like real work: extract an AWS account ID from an ARN, write a JSON schema/policy for an EC2 configuration, craft a regex validating S3 bucket names. That realism is the point — your dataset should stress the prompt the way users will.

## Saving Your Dataset

Save your cases to a file immediately:

```python
dataset = generate_dataset()

with open("dataset.json", "w") as f:
    json.dump(dataset, f, indent=2)
```

This isn't housekeeping; it's methodology. Comparing versions requires the *same* cases every run (Lesson 11). Regenerating between runs injects noise that masquerades as improvement or regression. A saved `dataset.json` is also reviewable: teammates can inspect coverage, add production-bug cases, and version it with the prompt.

Three cases suffice to build and debug the pipeline, not to make decisions. Production-grade evaluation wants many more, with deliberate variety: each output type represented, easy and hard tasks, terse and verbose phrasings, edge cases like ambiguous tasks. Review generated cases before trusting them — duplicates, impossible tasks, or debatable output types corrupt every score. And remember, your dataset defines "good" operationally: if a real input category is absent, your eval can't warn you about it.

Do a quick diversity audit before first use: count cases per output type, skim for near-duplicates, check difficulty varies. Fifteen versions of one easy task yield comforting scores that say nothing about real usage's hard tail. Regenerate with explicit variety instructions or hand-add missing categories.

Watch out for these mistakes:

- **Regenerating the dataset between prompt versions.** This destroys your ability to compare.
- **Never reading the generated cases.** Duplicates or nonsense will set your quality bar.
- **Using an expensive model for bulk generation.** Haiku-class speed and cost fit this job better.
- **Skipping the format contract in your goal.** Your graders will have nothing crisp to check.
- **Treating three cases as evidence.** They're scaffolding, not proof.

## Key takeaways

- Define the goal first: input shape, output types, and an explicit format contract.
- Generate bootstrap datasets with a fast model; extract clean JSON via prefill + stop sequence.
- Save the dataset to disk and reuse it unchanged across prompt versions.
- Review generated cases, and grow variety and count before trusting scores for decisions.

---

[Module index](../../README.md) · Previous: [Lesson 11: A typical eval workflow](../11-a-typical-eval-workflow/README.md) · Next: [Lesson 13: Running the eval](../13-running-the-eval/README.md)
