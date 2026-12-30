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

Before you start, grab `notebooks.zip` from the Downloads section at the end of the lesson and unzip it. Put `001_prompt_evals_fns.ipynb` — the completed notebook for this lesson — in the same folder as your `.env` file.

The notebook needs an older Anthropic Python SDK. Run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the kernel.

After this lesson, you can also try `001_prompt_evals_complete.ipynb`, which gives each test case its own grading criteria. Copy that notebook from the zip into the same folder as your `.env` file.

One troubleshooting note: if a cell stops with a `JSONDecodeError`, CLD returned invalid JSON somewhere a parse was expected. Just run that cell again — occasional malformed generations are a fact of life, and your pipelines should expect them rather than assume perfection.

When you evaluate Al models that generate code, checking whether the response makes sense isn't enough. You also need to verify that the generated code actually has valid syntax and follows the correct format. That's where code-based grading comes in.

## How code grading works

Your previous lesson's model grader can tell whether a solution addresses the task, but it's a poor tool for certifying that code parses or that the reply contains *only* the artifact. Those are mechanical properties with exact answers, and checking them with an LLM call is slower, costlier, and less reliable than checking them with a parser.

So code grading validates two of your three criteria:

- **Format** — the response returns only the requested code type (Python, JSON, or regex), without explanations
- **Valid syntax** — the generated code actually parses correctly as the intended language
- **Task following** — the response directly addresses what was asked and is accurate

The first two are handled by your code grader, while task following stays with your model grader. Together they give you a comprehensive evaluation: code verifies the artifact is well-formed and clean, and the model verifies it's the right artifact.

## Syntax validation functions

To check whether generated code has valid syntax, write three helper functions that each try to parse the output:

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

Each function tries to parse the text as its format. If parsing succeeds, you return a perfect score of 10; if it fails with an error, the syntax is invalid and you return 0. Binary scoring fits here — syntax is not a matter of degree.

Three details are worth noticing. First, you `strip()` the text before parsing, so stray leading or trailing whitespace — common where a code fence was removed by a stop sequence — doesn't cause false failures. Second, you check Python with `ast.parse`, which builds the abstract syntax tree without executing anything. You validate the generated code; you never run it. Running untrusted model output inside your evaluation pipeline would be a security hole, while parsing is safe. Third, format checking comes almost for free: if CLD wraps JSON in explanation, `json.loads` fails on the prose, so the same test enforces your format criterion. Commentary around Python likewise breaks `ast.parse`. Your one soft spot is regex, where almost any string compiles — a chatty reply might still be a "valid" regex — so format discipline for regex cases leans more on your prompt and your model grader.

## Dataset format requirements

For your code grader to know which validator to use, each test case needs to specify the expected output format:

```json
{
  "task": "Create a Python function to validate an AWS IAM username",
  "format": "python"
}
```

Don't edit your records by hand. Instead, update your dataset generation prompt to include the `format` field automatically, by adding it to the example output structure. Your generated cases then arrive labeled. This is a general pattern worth remembering: when evaluation needs metadata, bake it into your dataset schema and its generation prompt together.

## Improving prompt clarity

Grading reveals weaknesses; prompt changes fix them. To get better results, make your prompt instructions more specific about the expected output format:

```text
* Respond only with Python, JSON, or a plain Regex
* Do not add any comments or commentary or explanation
```

Your naive v1 prompt never asked for clean output, so verbose replies were partly your prompt's fault, not the model's. Say the quiet part out loud.

You can also prefill the assistant message with a code block to encourage the model to return just the raw code:

```python
add_assistant_message(messages, "```code")
output = chat(messages, stop_sequences=["```"])
```

Since the expected format varies per case, you use a generic fence rather than a language-specific one. That tells CLD to start generating code content without having to specify ahead of time whether it's Python, JSON, or regex — and the stop sequence ends generation at the closing fence, before any explanation can be appended. What you harvest is the raw artifact, ready for its validator.

## Combining scores

First, pick the validator that matches each test case:

```python
def grade_syntax(output, test_case):
    if test_case["format"] == "json":
        return validate_json(output)
    if test_case["format"] == "python":
        return validate_python(output)
    return validate_regex(output)
```

Then merge your model grader score with your code grader score inside `run_test_case`. A simple approach is to take the average:

```python
model_grade = grade_by_model(test_case, output)
model_score = model_grade["score"]
syntax_score = grade_syntax(output, test_case)
score = (model_score + syntax_score) / 2
```

That gives equal weight to content quality and technical correctness. Adjust the weights based on what matters more for your use case: a pipeline feeding code into production might weight syntax heavily, or treat a syntax score of 0 as an automatic failure regardless of the model score, since unparseable output is unusable however insightful it is. Keep both component scores in your result record alongside the combined number, so a falling average can be attributed — format regressions and quality regressions call for different fixes.

## Testing your implementation

Once you've implemented code grading, run your evaluation to get a baseline score. The score itself isn't inherently good or bad — what matters is whether you can improve it by refining your prompts. From here the loop takes over: inspect your lowest-scoring cases and their grader reasoning, hypothesize a prompt change, rerun, and keep what moves the score.

You now have a quantitative way to measure prompt engineering progress instead of relying on subjective assessment — which was the goal of this whole section.

## Key takeaways

- Code graders verify format and valid syntax mechanically; the model grader judges task following. Use both.
- Validators parse and score 10 or 0: `json.loads` for JSON, `ast.parse` for Python (parse, never execute), `re.compile` for regex.
- Dataset records need a `format` field; add it to the generation prompt so cases arrive labeled.
- Sharpen the prompt with explicit no-commentary instructions and a generic ```` ```code ```` prefill plus stop sequence.
- Average model and syntax scores (weighting to taste), keep components for diagnosis, and treat the first run as a baseline for iteration.

---

Previous: [Model-based grading](../13-model-based-grading/README.md) · [Back to module index](../../README.md) · Next: [Prompt engineering](../15-prompt-engineering/README.md)
