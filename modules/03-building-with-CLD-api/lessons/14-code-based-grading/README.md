# Code-based grading

> **Source:** [Code-based grading on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/code-based-grading) — Building with the CLD API, Section 2: Prompt evaluation.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- Why generated code needs mechanical verification in addition to a model grader's judgment
- The division of labor: code grader for format and valid syntax, model grader for task following
- Three syntax validators — JSON, Python, and regex — that return 10 or 0
- Adding a `format` field to dataset records so the grader knows which validator to run
- Sharpening the prompt itself: explicit format instructions plus a generic code-block prefill
- Combining model and code scores into one number, and establishing a baseline

## Why judgment alone is not enough

The previous lesson's model grader can tell whether a solution addresses the task, but it is a poor tool for certifying that code is syntactically valid or that the reply contains *only* the artifact. Those are mechanical properties with exact answers, and checking them with an LLM call is slower, costlier, and less reliable than checking them with a parser. Code-based grading covers the mechanical half of the criteria:

- **Format** — the response is only the requested Python, JSON, or regex, with no explanations around it.
- **Valid syntax** — the artifact actually parses as the intended language.
- **Task following** — the solution addresses what was asked, accurately. This remains the model grader's job.

Together the two graders give a comprehensive evaluation: code verifies the artifact is well-formed and clean, the model verifies it is the right artifact.

## Syntax validators

Each validator attempts to parse the output and converts success or failure into a score — 10 for valid, 0 for invalid. Binary scoring is appropriate here: syntax is not a matter of degree.

```python
import ast
import json
import re

def validate_json(text):
    try:
        json.loads(text.strip())
        return 10
    except json.JSONDecodeError:
        return 0

def validate_python(text):
    try:
        ast.parse(text.strip())
        return 10
    except SyntaxError:
        return 0

def validate_regex(text):
    try:
        re.compile(text.strip())
        return 10
    except re.error:
        return 0
```

Three details matter. First, `text.strip()` before parsing, so stray leading or trailing whitespace — common where a code fence was stripped by a stop sequence — does not cause false failures. Second, Python is checked with `ast.parse`, which builds the abstract syntax tree without executing anything: you validate the generated code, you never run it. Running untrusted model output inside your evaluation pipeline would be a security hole; parsing is safe. Third, format checking comes for free with syntax checking: if CLD wraps JSON in explanation, `json.loads` fails on the prose, so the format criterion is enforced by the same test. Commentary around Python likewise breaks `ast.parse`. The one soft spot is regex, where almost any string compiles — a chatty reply might still be a "valid" regex — so format discipline for regex cases leans more on the prompt and the model grader.

## The dataset needs a format field

The grader cannot choose a validator unless each test case declares what format it expects. Extend the dataset records:

```json
{
  "task": "Create a Python function to validate an AWS IAM username",
  "format": "python"
}
```

Rather than editing records by hand, update the dataset-generation meta-prompt from the earlier lesson so its example output includes the `format` field; generated cases then arrive labeled. This is a general pattern: when evaluation needs metadata, bake it into the dataset schema and its generation prompt together.

## Improve the prompt while you are at it

Grading reveals weaknesses; prompt changes fix them. Two upgrades target the format criterion directly. First, say the quiet part out loud in the prompt template — explicit instructions that the reply must contain only Python, JSON, or a plain regex, with no comments, commentary, or explanation. The naive v1 prompt never asked for clean output, so verbose replies were partly the prompt's fault, not the model's.

Second, apply the structured-data bracket with a generic fence. Since the expected format varies per case, prefill with a neutral code block opener rather than a language-specific one:

```python
add_assistant_message(messages, "```code")
output = chat(messages, stop_sequences=["```"])
```

CLD continues inside the block with whichever artifact the task requires, and the stop sequence ends generation at the closing fence — before any explanation can be appended. The harvested text is the raw artifact, ready for its validator.

## Combining the scores

A dispatcher picks the validator matching the case's declared format:

```python
def grade_syntax(output, test_case):
    if test_case["format"] == "json":
        return validate_json(output)
    if test_case["format"] == "python":
        return validate_python(output)
    return validate_regex(output)
```

Then `run_test_case` merges the two graders — the simple approach is a straight average:

```python
model_grade = grade_by_model(test_case, output)
model_score = model_grade["score"]
syntax_score = grade_syntax(output, test_case)
score = (model_score + syntax_score) / 2
```

Equal weighting says content quality and technical correctness matter equally. Adjust the weights to your use case: a pipeline feeding code into production might weight syntax heavily, or treat a syntax score of 0 as an automatic failure regardless of the model score, since unparseable output is unusable however insightful. Keep both component scores in the result record alongside the combined number, so a falling average can be attributed — format regressions and quality regressions call for different fixes.

## Baseline, then iterate

Run the full evaluation and record the average. The number itself is neither good nor bad in isolation; its value is as a baseline against which prompt revisions are measured. From here the loop from the workflow lesson takes over: inspect the lowest-scoring cases and their grader reasoning, hypothesize a prompt change, rerun, and keep what moves the score. You now have a quantitative instrument for prompt engineering instead of subjective impressions — which was the goal of the whole section.

One operational note from the lesson: if a cell dies with a `JSONDecodeError`, CLD returned invalid JSON somewhere a parse was expected — rerun the cell. Occasional malformed generations are a fact of life; pipelines should expect and handle them rather than assume perfection.

## Key takeaways

- Code graders verify format and valid syntax mechanically; the model grader judges task following. Use both.
- Validators parse and score 10 or 0: `json.loads` for JSON, `ast.parse` for Python (parse, never execute), `re.compile` for regex.
- Dataset records need a `format` field; add it to the generation prompt so cases arrive labeled.
- Sharpen the prompt with explicit no-commentary instructions and a generic ```` ```code ```` prefill plus stop sequence.
- Average model and syntax scores (weighting to taste), keep components for diagnosis, and treat the first run as a baseline for iteration.

---

Previous: [Model-based grading](../13-model-based-grading/README.md) · [Back to module index](../../README.md) · Next: [Prompt engineering](../15-prompt-engineering/README.md)
