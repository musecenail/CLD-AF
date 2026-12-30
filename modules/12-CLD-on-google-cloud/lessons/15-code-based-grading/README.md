# Lesson 15: Code-based Grading

> **Source:** [Code based grading — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/code-based-grading)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain which evaluation criteria belong to code graders and which to model graders.
- Write syntax validators for JSON, Python, and regex outputs.
- Extend the dataset schema with an expected-format field so the right validator runs per case.
- Improve the prompt itself — explicit format instructions plus a generic code-fence prefill — and measure the effect.
- Combine model and code scores into a single metric with deliberate weighting.

When you evaluate Al-generated code, checking that a response makes sense is not enough. You also verify that the code has valid syntax and follows the correct format. That is where code-based grading comes in.

## How Code Grading Works

Your criteria from Lesson 14 split cleanly between the two graders:

- **Format** — only the requested artifact (Python, JSON, or regex), no explanation. Code-checkable, because wrapped or fenced output fails parsing.
- **Valid Syntax** — the artifact parses as its language. Code-checkable by definition.
- **Task Following** — the artifact does what was asked, accurately. This needs judgment, so your model grader handles it.

A model grader can judge whether a solution addresses the task, but it is the wrong tool for questions with exact answers. Does this JSON parse? Is this Python syntactically valid? Does this regex compile? Code answers those perfectly, instantly, and for free — no API call, no inconsistency.

Together, your two graders cover the full definition of a good output: technically valid *and* actually responsive to the task. Either alone leaves a hole — syntactically perfect code that solves the wrong problem, or a correct solution buried in prose your parser rejects.

## Syntax Validation Functions

You write three helpers, one per format. Each tries to parse the output and returns 10 on success, 0 on failure — binary, because syntax is binary:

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

Three choices in this code deserve your attention:

- **You parse with `ast.parse`, not `exec`.** Parsing checks syntax without running the code. Never execute model-generated code in your evaluation harness just to validate it; parsing gives you the syntax signal with none of the risk. Actually running generated code against test inputs is a stronger grader still, but it belongs in a sandbox, deliberately.
- **You strip before parsing.** Leading and trailing whitespace and newlines are normal generation artifacts, not format failures. Anything beyond whitespace — fences, explanations — *should* fail, because clean output is the requirement you are measuring.
- **Binary scoring is honest here.** Partial credit for "almost valid JSON" rewards output your downstream parser still rejects. If you want gradient, add separate checks, such as required keys present, as their own scored criteria rather than softening the parse check.

## Dataset Format Requirements

Your grader must know which validator applies to each case, so your test cases gain an expected-format field alongside the task:

```json
{
  "task": "Create a Python function to validate an AWS IAM username",
  "format": "python"
}
```

You update the dataset generation prompt from Lesson 12 to emit this field: add it to the example output structure and instruct that format is one of `python`, `json`, or `regex`. Then you regenerate or annotate the dataset.

This is a general pattern. Whenever grading depends on a property of the case, that property belongs in your dataset schema, recorded at creation time rather than inferred later.

## Improving Prompt Clarity

With both graders in place, your prompt changes become experiments. Your baseline prompt said nothing about format, so your first revision states the requirement explicitly:

```
- Respond only with Python, JSON, or a plain regex.
- Do not add comments, commentary, or explanation.
```

You also add the bracket from Lesson 9. In `run_prompt`, you prefill a generic code fence and stop at the closing fence:

```python
def run_prompt(test_case: dict) -> str:
    prompt = f"""Please solve the following task:

{test_case["task"]}

- Respond only with Python, JSON, or a plain regex.
- Do not add comments, commentary, or explanation.
"""
    history = []
    add_user_turn(history, prompt)
    add_assistant_turn(history, "```code")
    return send(history, temperature=0.0, stop_sequences=["```"])
```

The generic fence label is a neat detail. Your expected format varies per case, and prefilling a specific language tag would bias generation toward that format. A neutral opener commits CLD to "code block contents only" without prejudging which language — your prompt and task determine that. Your stop sequence then strips the closing fence, delivering exactly the artifact.

## Combining Scores

First, you pick the validator that matches each test case:

```python
def grade_syntax(output: str, test_case: dict) -> int:
    fmt = test_case["format"]
    if fmt == "json":
        return validate_json(output)
    if fmt == "python":
        return validate_python(output)
    return validate_regex(output)
```

Then you merge the model and code scores in `run_test_case`. A simple approach is to average them:

```python
def run_test_case(test_case: dict) -> dict:
    output = run_prompt(test_case)

    model_grade = grade_by_model(test_case, output)
    syntax_score = grade_syntax(output, test_case)

    score = (model_grade["score"] + syntax_score) / 2

    return {
        "output": output,
        "test_case": test_case,
        "score": score,
        "model_score": model_grade["score"],
        "syntax_score": syntax_score,
        "reasoning": model_grade["reasoning"],
    }
```

Equal weighting says content quality and technical validity matter equally. Adjust it to your product: if unparseable output is a hard failure downstream, weight syntax more heavily, or treat syntax 0 as an overall 0 regardless of the model score.

Whatever you choose, keep the component scores in the result record. The combined average drives iteration, but the components tell you *which* problem you have. A rising average driven by syntax while task following stagnates is a different situation from the reverse, and only the components reveal it.

## Testing Your Implementation

Now you run the full evaluation and record the average. The absolute number is neither good nor bad in itself; it is a baseline whose only job is to be beaten.

What matters is the loop it enables: revise the prompt, re-run the identical dataset, and keep changes that move the score. The prompt-engineering section supplies the techniques.

That quantitative loop replaces subjective impressions of whether a prompt "feels better," and it is now fully assembled: dataset, runner, model grader, code grader, combined score.

## Key takeaways

- Code graders own format and syntax; model graders own task following. Together they cover validity and relevance.
- Validators parse and return 10 or 0: `json.loads`, `ast.parse` (never `exec` for validation), `re.compile`.
- Add an expected-format field to the dataset so each case dispatches to the right validator.
- Improve the prompt with explicit format instructions and a generic code-fence prefill plus stop sequence.
- Combine scores with deliberate weighting, keep components visible, and treat the first average as a baseline to beat.

---

**Previous:** [Lesson 14: Model-based grading](../14-model-based-grading/README.md) · **Next:** [Lesson 16: Prompt engineering](../16-prompt-engineering/README.md) · [Back to Module 12 index](../../README.md)
