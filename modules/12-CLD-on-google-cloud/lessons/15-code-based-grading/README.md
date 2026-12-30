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

## Why code grading

A model grader can judge whether a solution addresses the task, but it is the wrong tool for questions with exact answers. Does this JSON parse? Is this Python syntactically valid? Does this regex compile? Code answers those perfectly, instantly, and for free — no API call, no inconsistency. For a code-generation prompt, the criteria from Lesson 14 split cleanly:

- **Format** — only the requested artifact, no explanation: code-checkable, because wrapped or fenced output fails parsing.
- **Valid syntax** — the artifact parses as its language: code-checkable by definition.
- **Task following** — the artifact does what was asked, accurately: judgment, handled by the model grader.

Together the two graders cover the full definition of a good output: technically valid *and* actually responsive to the task. Either alone leaves a hole — syntactically perfect code that solves the wrong problem, or a correct solution buried in prose your parser rejects.

## Syntax validators

Each validator attempts to parse the output as its format and returns 10 on success, 0 on failure — binary, because syntax is binary:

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

Notes on the choices:

- **`ast.parse` rather than `exec`.** Parsing checks syntax without running the code. Never execute model-generated code in your evaluation harness just to validate it; parsing gives the syntax signal with none of the risk. (Actually running generated code against test inputs is a stronger grader still, but it belongs in a sandbox, deliberately.)
- **Strip before parsing.** Leading/trailing whitespace and newlines are normal generation artifacts, not format failures. Anything beyond whitespace — fences, explanations — *should* fail, because clean output is the requirement being measured.
- **Binary scoring is honest here.** Partial credit for "almost valid JSON" would reward output your downstream parser still rejects. If you want gradient, add separate checks (for example, required keys present) as their own scored criteria rather than softening the parse check.

## The dataset needs a format field

The grader must know which validator applies to each case, so test cases gain an expected-format field alongside the task:

```json
{
  "task": "Create a Python function to validate an AWS IAM username",
  "format": "python"
}
```

Update the dataset generation prompt from Lesson 12 to emit this field — add it to the example output structure and instruct that format is one of `python`, `json`, or `regex` — then regenerate or annotate the dataset. This is a general pattern: whenever grading depends on a property of the case, that property belongs in the dataset schema, recorded at creation time rather than inferred later.

## Dispatching to the right validator

```python
def grade_syntax(output: str, test_case: dict) -> int:
    fmt = test_case["format"]
    if fmt == "json":
        return validate_json(output)
    if fmt == "python":
        return validate_python(output)
    return validate_regex(output)
```

## Improving the prompt, now that you can measure it

With both graders in place, prompt changes become experiments. The baseline prompt said nothing about format; the first revision states the requirement explicitly and adds the bracket from Lesson 9. The instructions, in essence:

- Respond only with Python, JSON, or a plain regex, as the task requires.
- Add no comments, commentary, or explanation.

And in `run_prompt`, prefill a generic code fence and stop at the closing fence:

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

The generic fence label is a neat detail: the expected format varies per case, and prefilling a specific language tag would bias generation toward that format. A neutral opener commits CLD to "code block contents only" without prejudging which language — the prompt and task determine that. The stop sequence then strips the closing fence, delivering exactly the artifact.

## Combining the scores

Merge the two graders in `run_test_case`. The lesson's approach is a simple average:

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

Equal weighting says content quality and technical validity matter equally. Adjust to your product: if unparseable output is a hard failure downstream, weight syntax more heavily, or treat syntax 0 as an overall 0 regardless of the model score. Whatever you choose, keep the component scores in the result record — the combined average drives iteration, but the components tell you *which* problem you have. A rising average driven by syntax while task following stagnates is a different situation from the reverse, and only the components reveal it.

## Reading the baseline

Run the full evaluation and record the average. The absolute number is neither good nor bad in itself; it is a baseline whose only job is to be beaten. What matters is the loop it enables: revise the prompt (the prompt-engineering section supplies the techniques), re-run the identical dataset, and keep changes that move the score. That quantitative loop, replacing subjective impressions of whether a prompt "feels better," is the section's whole point — and it is now fully assembled: dataset, runner, model grader, code grader, combined score.

## Key takeaways

- Code graders own format and syntax; model graders own task following. Together they cover validity and relevance.
- Validators parse and return 10 or 0: `json.loads`, `ast.parse` (never `exec` for validation), `re.compile`.
- Add an expected-format field to the dataset so each case dispatches to the right validator.
- Improve the prompt with explicit format instructions and a generic code-fence prefill plus stop sequence.
- Combine scores with deliberate weighting, keep components visible, and treat the first average as a baseline to beat.

---

**Previous:** [Lesson 14: Model-based grading](../14-model-based-grading/README.md) · **Next:** [Lesson 16: Prompt engineering](../16-prompt-engineering/README.md) · [Back to Module 12 index](../../README.md)
