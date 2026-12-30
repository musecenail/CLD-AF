# Lesson 15: Code-based grading

**Source:** [Code based grading — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/code-based-grading)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain the two criteria code grading checks: format compliance and valid syntax.
- Write validators for JSON, Python, and regex using built-in parsers.
- Add an expected-format field to test cases and dispatch to the right validator.
- Combine code and model scores into one metric and interpret it correctly.

## The mechanical half of quality

Lesson 14's model grader judges whether the output *solves the task*. It is comparatively unreliable at the mechanical questions: is this *only* code, with no explanation wrapped around it, and does it *parse*? Those are exactly the questions code answers perfectly. Code-based grading adds that layer:

- **Format compliance** — the output contains only the requested artifact (Python, JSON, or regex), no headers, commentary, or fences.
- **Valid syntax** — the artifact actually parses or compiles.

Scoring is binary and unapologetic: parses → 10, fails → 0. There is no partial credit for almost-valid JSON, because downstream systems offer none either.

## Validators from built-in parsers

Python's standard library already contains a parser for each format; the validators are thin wrappers:

```python
import ast
import json
import re

def validate_json(text: str) -> int:
    try:
        json.loads(text.strip())
        return 10
    except json.JSONDecodeError:
        return 0

def validate_python(text: str) -> int:
    try:
        ast.parse(text.strip())
        return 10
    except SyntaxError:
        return 0

def validate_regex(text: str) -> int:
    try:
        re.compile(text.strip())
        return 10
    except re.error:
        return 0
```

Notes on each: `json.loads` fully parses, so trailing commentary after the JSON object fails — which is precisely the format violation you want to catch. `ast.parse` builds an abstract syntax tree without executing anything, making it safe on untrusted model output; never `exec` generated code just to check it. `re.compile` validates pattern syntax (a pattern can compile and still match the wrong things — that semantic layer remains the model grader's job). The `strip()` calls forgive surrounding whitespace while still rejecting substantive extra content.

## Test cases must declare their format

Dispatching requires knowing what each case expects, so the dataset schema grows a field:

```json
{
  "task": "Description of the task",
  "format": "python"
}
```

`format` is one of `"json"`, `"python"`, or `"regex"`. Update the dataset-generation prompt (Lesson 12) to emit it, and regenerate or annotate the dataset once — then freeze it again for comparability. This is a general pattern: as grading criteria sharpen, test cases accrete the metadata graders need (expected format today; perhaps expected values or difficulty tags tomorrow).

## Help the prompt pass its own eval

Code grading also tells you how to improve the prompt under test. Make the format contract explicit in the instructions:

- Respond only with Python, JSON, or a plain regex, as the task requires.
- No comments, commentary, or explanation.

And apply Lesson 9's mechanism where appropriate: prefill the opening code fence and stop on the closing fence so the harvested output is the bare artifact. Watch the code-grader score respond as you iterate — format compliance is usually the fastest criterion to drive to near-perfect once instructions and mechanism align.

## Dispatch and score combination

Select the validator by the case's declared format:

```python
def grade_syntax(output: str, test_case: dict) -> int:
    fmt = test_case["format"]
    if fmt == "json":
        return validate_json(output)
    if fmt == "python":
        return validate_python(output)
    return validate_regex(output)
```

Then merge with the model score inside `run_test_case`. The simple, defensible default is an unweighted average:

```python
model_grade = grade_by_model(test_case, output)
model_score = model_grade["score"]
syntax_score = grade_syntax(output, test_case)
score = (model_score + syntax_score) / 2
```

Equal weighting says semantic quality and technical correctness matter equally. Adjust when your use case disagrees — a pipeline that crashes on invalid JSON might weight syntax higher, or treat syntax 0 as an automatic overall failure regardless of model score. The weighting is a product decision; make it explicitly rather than by accident. Keep both component scores in the result record alongside the combined one, so a falling average can be attributed to format, syntax, or task-following.

## Interpreting the combined score

The combined metric now reflects both halves of quality: does it solve the task (model grader), and is it clean, parseable output (code grader). As always, a single number in isolation means little. Its value is comparative — this prompt version vs. the last, on the same frozen dataset with the same graders. Use the baseline to test each prompt change, keep what measurably helps, and let per-case component scores tell you *which* criterion a change affected. A change that lifts syntax to 10s while denting task-following is a trade-off to decide with eyes open, not a mystery.

## Common mistakes

- **Executing generated code to validate it** instead of parsing with `ast.parse` — unsafe and unnecessary.
- **Forgetting the `format` field** in dataset generation, leaving the dispatcher guessing.
- **Averaging away a hard failure** when your system truly cannot tolerate invalid syntax; consider gating instead of averaging.
- **Storing only the combined score**, losing attribution between semantic and mechanical failures.
- **Reading meaning into one run's absolute number** rather than version-to-version movement.

## Key takeaways

- Code grading checks format compliance and valid syntax with binary 10/0 scoring.
- Built-in parsers do the work: `json.loads`, `ast.parse`, `re.compile` — parse, never execute.
- Test cases declare expected `format`; dispatch selects the matching validator.
- Average code and model scores (weighting is a product decision), keep components for attribution, and judge by comparison across versions.

---

[Module index](../../README.md) · Previous: [Lesson 14: Model-based grading](../14-model-based-grading/README.md) · Next: [Lesson 16: Prompt engineering](../16-prompt-engineering/README.md)
