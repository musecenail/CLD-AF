# Lesson 15: Code-based grading

**Source:** [Code based grading — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/code-based-grading)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain the two criteria code grading checks: format compliance and valid syntax.
- Write validators for JSON, Python, and regex using built-in parsers.
- Add an expected-format field to test cases and dispatch to the right validator.
- Combine code and model scores into one metric and interpret it correctly.

Your model grader judges whether an output solves the task. Now you'll add the mechanical half with code: exact format and syntax checks, combined into one metric.

## How Code Grading Works

Here's the gap: a model grader is comparatively unreliable on mechanical questions. Is this *only* code, with no explanation wrapped around it? Does it *parse*? Code answers those perfectly, checking two things:

- **Format compliance** — the output contains only the requested artifact, whether that's Python, JSON, or regex. No headers, commentary, or fences.
- **Valid syntax** — the artifact actually parses or compiles.

Scoring is binary: parses → 10, fails → 0. There's no partial credit for almost-valid JSON, because downstream systems offer none either.

## Setting Up Validation Functions

Here's the good news: Python's standard library already has a parser for each format, so your validators are thin wrappers:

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

Here's what each gives you. `json.loads` fully parses, so trailing commentary after the JSON fails — precisely the violation you want to catch. `ast.parse` builds a syntax tree without executing anything, making it safe on untrusted output; never `exec` generated code just to check it. `re.compile` validates pattern syntax, though a pattern can compile and still match the wrong things — that semantic layer stays with the model grader. The `strip()` calls forgive surrounding whitespace while rejecting substantive extra content.

## Adding Format Information to Test Cases

To dispatch correctly, you need to know what each case expects, so the dataset schema grows a field:

```json
{
  "task": "Description of the task",
  "format": "python"
}
```

`format` is one of `"json"`, `"python"`, or `"regex"`. Update the dataset-generation prompt (Lesson 12) to emit it, regenerate or annotate the dataset once, then freeze it again for comparability.

This is a general pattern: as criteria sharpen, test cases accrete the metadata graders need — expected format today, perhaps expected values or difficulty tags tomorrow.

## Improving Your Prompt

Code grading also tells you how to improve the prompt under test. Make the format contract explicit:

- Respond only with Python, JSON, or a plain regex, as the task requires.
- No comments, commentary, or explanation.

Where it fits, apply Lesson 9's mechanism too: prefill the opening code fence and stop on the closing fence, so you harvest the bare artifact. Watch the code-grader score as you iterate — format compliance is usually fastest to drive near-perfect once instructions and mechanism align.

## Combining Scores

First, select the validator by the case's declared format:

```python
def grade_syntax(output: str, test_case: dict) -> int:
    fmt = test_case["format"]
    if fmt == "json":
        return validate_json(output)
    if fmt == "python":
        return validate_python(output)
    return validate_regex(output)
```

Then merge it with the model score inside `run_test_case`. The simple, defensible default is an unweighted average:

```python
model_grade = grade_by_model(test_case, output)
model_score = model_grade["score"]
syntax_score = grade_syntax(output, test_case)
score = (model_score + syntax_score) / 2
```

Equal weighting says semantic quality and technical correctness matter equally. Adjust when your use case disagrees: a pipeline that crashes on invalid JSON might weight syntax higher, or treat syntax 0 as automatic overall failure regardless of model score. The weighting is a product decision — make it explicitly, not by accident.

Keep both component scores alongside the combined one, so a falling average can be attributed to format, syntax, or task following.

## Interpreting Results

Your combined metric now reflects both halves: does it solve the task (model grader), and is it clean, parseable output (code grader)? As always, a single number alone means little; its value is comparative — this version vs. the last, on the same frozen dataset with the same graders.

Test each change against your baseline, keep what measurably helps, and let per-case components show *which* criterion a change affected. A change lifting syntax to 10s while denting task following is a trade-off to decide with eyes open, not a mystery.

Watch out for these common mistakes:

- **Executing generated code to validate it.** Parse with `ast.parse` instead. It's safer, and execution is unnecessary.
- **Forgetting the `format` field in dataset generation.** Your dispatcher will be left guessing.
- **Averaging away a hard failure.** If your system truly can't tolerate invalid syntax, consider gating instead of averaging.
- **Storing only the combined score.** You lose attribution between semantic and mechanical failures.
- **Reading meaning into one run's absolute number.** Judge by version-to-version movement instead.

## Key takeaways

- Code grading checks format compliance and valid syntax with binary 10/0 scoring.
- Built-in parsers do the work: `json.loads`, `ast.parse`, `re.compile` — parse, never execute.
- Test cases declare expected `format`; dispatch selects the matching validator.
- Average code and model scores (weighting is a product decision), keep components for attribution, and judge by comparison across versions.

---

[Module index](../../README.md) · Previous: [Lesson 14: Model-based grading](../14-model-based-grading/README.md) · Next: [Lesson 16: Prompt engineering](../16-prompt-engineering/README.md)
