# Lesson 12: Generating test datasets

**Source:** [Generating test datasets — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/generating-test-datasets)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Define a concrete eval goal with explicit output requirements.
- Generate test cases with CLD and extract them as clean JSON.
- Save the dataset to disk so runs are repeatable and comparable.

## Start from a goal, not a prompt

The running example for this section is a feature that helps users write AWS-specific artifacts: given a task description, return exactly one of a Python function, a JSON configuration, or a regular expression — with **no** explanations, headers, or extra formatting. That last requirement is what makes the example instructive: "only the code" is a crisp, checkable criterion, and crisp criteria are what graders (Lessons 14–15) feed on.

Before generating data, pin down:

- **Input shape:** a natural-language task description.
- **Output types:** Python, JSON, or regex.
- **Format contract:** the artifact alone, nothing around it.

The baseline prompt (v1) is deliberately plain — a template asking for a solution to the task — because the eval's job is to measure how far plain gets you:

```python
def build_prompt(task: str) -> str:
    return f"Please provide a solution to the following task: {task}"
```

## Two ways to get test cases

An evaluation dataset is a list of input records that will be merged into the template one at a time. You can:

- **Write cases by hand** — full control, slow, and subject to the author's blind spots (Lesson 10).
- **Generate them with CLD** — fast, varied, and surprisingly realistic, at the cost of reviewing what it invents.

Generation is the pragmatic default for bootstrapping. Use a fast, cheap model such as Haiku: you are manufacturing test inputs in bulk, not solving hard problems, and per Lesson 1 that is Haiku's home turf. Hand-written and production-harvested cases can be mixed in later as real failures reveal themselves.

## Generating with code

The generator asks CLD for tasks in a strict JSON shape, using the prefill-plus-stop technique from Lesson 9 to get parseable output:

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

Notice the pieces assembling from earlier lessons: message helpers (Lesson 4), the `chat` wrapper, prefill and stop sequence (Lessons 8–9), and defensive parsing. The example output embedded in the prompt anchors the schema; the fence trick guarantees the reply is the JSON array and nothing else.

Generated tasks look like real work: extract an AWS account ID from an ARN (regex or Python), write a JSON schema/policy for an EC2 configuration, craft a regex validating S3 bucket names. That realism is the point — the dataset should stress the prompt the way users will.

## Persist the dataset

Save generated cases to a file immediately:

```python
dataset = generate_dataset()

with open("dataset.json", "w") as f:
    json.dump(dataset, f, indent=2)
```

Persistence is not housekeeping; it is methodology. Comparing prompt versions requires the *same* cases every run (Lesson 11). Regenerating data between runs injects noise that masquerades as prompt improvement or regression. A saved `dataset.json` also becomes a reviewable artifact: teammates can inspect coverage, add cases for bugs found in production, and version it alongside the prompt.

## Scale and quality notes

Three cases suffice to build and debug the pipeline. They do not suffice to make decisions: production-grade evaluation wants significantly more cases with deliberate variety — each output type well represented, easy and hard tasks, terse and verbose phrasings, edge cases like ambiguous tasks. Also review generated cases before trusting them; a generator can produce duplicates, impossible tasks, or tasks whose "correct" output type is debatable, and flawed cases corrupt every score computed from them. Finally, remember the dataset defines what "good" means operationally — if a category of real input is absent from the dataset, the eval cannot warn you about it.

Generated datasets also benefit from a quick diversity audit before first use: count cases per output type, skim for near-duplicates, and check that difficulty varies. If the generator produced fifteen variations of the same easy task, your eval will report comforting scores that say nothing about the hard tail of real usage. Regenerate with explicit variety instructions or hand-add the missing categories.

## Common mistakes

- **Regenerating the dataset between prompt versions**, destroying comparability.
- **Never reading the generated cases**, letting duplicates or nonsense set your quality bar.
- **Using an expensive model for bulk generation** when Haiku-class speed and cost fit the job.
- **Skipping the format contract** in the goal, leaving graders nothing crisp to check.
- **Treating three cases as evidence** rather than scaffolding.

## Key takeaways

- Define the goal first: input shape, output types, and an explicit format contract.
- Generate bootstrap datasets with a fast model; extract clean JSON via prefill + stop sequence.
- Save the dataset to disk and reuse it unchanged across prompt versions.
- Review generated cases, and grow variety and count before trusting scores for decisions.

---

[Module index](../../README.md) · Previous: [Lesson 11: A typical eval workflow](../11-a-typical-eval-workflow/README.md) · Next: [Lesson 13: Running the eval](../13-running-the-eval/README.md)
