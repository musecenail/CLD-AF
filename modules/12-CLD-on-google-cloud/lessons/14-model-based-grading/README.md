# Lesson 14: Model-based Grading

> **Source:** [Model based grading — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/model-based-grading)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Compare the three grader types — code, model, and human — and match criteria to the right type.
- Define evaluation criteria before implementing any grader.
- Implement a model grader that returns structured JSON: strengths, weaknesses, reasoning, and a 1–10 score.
- Integrate the grader into the test-case runner and aggregate an average score.
- Recognize model graders' weaknesses and mitigate them.

Graders give you an objective signal about output quality. A grader takes a model output, with its test case, and returns measurable feedback — typically a score from 1 to 10, where 10 is high quality and 1 is poor.

This is the component that turns your Lesson 13 pipeline, which could only collect outputs, into a measurement system. Your evaluation quality reduces to grader quality: a bad grader produces confident numbers that steer your prompt iteration in the wrong direction.

## Types of Graders

You have three main approaches:

- **Code graders** — you evaluate outputs programmatically, with checks you write yourself
- **Model graders** — you use another Al model to assess quality
- **Human graders** — people review and score outputs manually

Model and human graders can also work comparatively. Given two versions of an output, you pick the better one, which is sometimes easier to judge reliably than assigning absolute scores.

### Code Graders

You can implement any programmatic check you can imagine. Common uses include:

- output length within bounds
- presence or absence of required or forbidden words or markers
- syntax validity for JSON, Python, or regex
- readability or other computed metrics

Code graders are fast, free per run, and perfectly consistent. They are limited to what code can verify.

### Model Graders

You make an additional API call and ask a model to judge the output. That buys you flexibility to assess qualities code cannot:

- overall response quality
- instruction following
- completeness
- helpfulness
- safety

The trade-off is cost and consistency: you pay an API call per case, and scores can vary between runs. You address both below.

### Human Graders

Humans can judge anything, including taste and domain correctness. But at dataset scale the work is slow and tedious.

You use humans best for calibration. Hand-grade a sample, check that your automated graders agree with people, then let automation carry the volume.

## Defining Evaluation Criteria

You define what "good" means before you implement any grader. For your AWS code assistant, three criteria cover the requirement from Lesson 12:

- **Format** — returns only Python, JSON, or regex, with no explanation, headers, or footers
- **Valid Syntax** — the produced artifact parses or compiles
- **Task Following** — the solution directly addresses the requested task, accurately

Your criteria sort naturally by grader type. Format and syntax are mechanical, so code checks them exactly in the next lesson. Task following requires judgment — does this function really extract the region from an ARN? — and that is model-grader territory.

Splitting criteria this way keeps each grader doing what it is good at. When a score drops, you know which dimension failed.

## Implementing a Model Grader

Model graders are often the easiest to build. Yours is a prompt plus structured extraction:

```python
import json

def grade_by_model(test_case: dict, output: str) -> dict:
    eval_prompt = f"""
You are an expert code reviewer evaluating an Al-generated solution.

Task:
{test_case["task"]}

Solution:
{output}

Respond with a JSON object containing:
- "strengths": array of 1-3 key strengths
- "weaknesses": array of 1-3 key areas for improvement
- "reasoning": a concise explanation of your assessment
- "score": a number from 1 to 10, where 10 is excellent and 1 is poor
"""

    history = []
    add_user_turn(history, eval_prompt)
    add_assistant_turn(history, "```json")

    text = send(history, temperature=0.0, stop_sequences=["```"])
    return json.loads(text.strip())
```

Your grading prompt needs four things: a clear role for the grader, the original task, the solution under review, and a precise output format.

Ask for more than a bare score. When you request strengths, weaknesses, and reasoning alongside the number, you force the grader to articulate evidence before scoring, which produces more thoughtful, better-spread evaluations. Asked for a number alone, models drift toward safe middling values like 6.

Your extraction reuses the Lesson 9 bracket: prefill the JSON fence, stop at the closing fence, parse. Low temperature keeps grading as consistent as the model allows.

The returned dictionary gives you the score for aggregation and the reasoning for debugging. When a case scores low, the weaknesses field usually tells you exactly what prompt change to try next.

## Integrating Graders into Your Workflow

You replace the placeholder score in `run_test_case` with the real grader, and you carry the reasoning into the result record:

```python
def run_test_case(test_case: dict) -> dict:
    output = run_prompt(test_case)
    grade = grade_by_model(test_case, output)
    return {
        "output": output,
        "test_case": test_case,
        "score": grade["score"],
        "reasoning": grade["reasoning"],
    }
```

Then you aggregate in `run_eval` and calculate an average score:

```python
from statistics import mean

def run_eval(dataset: list[dict]) -> list[dict]:
    results = [run_test_case(case) for case in dataset]
    average = mean(r["score"] for r in results)
    print(f"Average score: {average:.2f}")
    return results
```

That average is the number your prompt iteration optimizes. With the naive baseline prompt, expect it to be unimpressive: verbose, explanation-wrapped output should score poorly on format. That low baseline is useful, because it quantifies the problem the prompt-engineering section will fix.

Treat the model grader as a starting point, not an oracle, and mitigate its weaknesses:

- **Inconsistency.** The same output can score differently across runs. You counter with low temperature, explicit criteria and rubric anchors in the grading prompt, and enough test cases that noise averages out.
- **Bias toward fluent, verbose answers.** A grader model may reward confident explanation even when your requirement is bare code. State your criteria explicitly — penalize explanation if format demands none — rather than assuming the grader shares your definition of good.
- **Cost and latency.** Grading doubles your API calls per case. Use a fast model where its judgment suffices, and reserve stronger models for subtle criteria.
- **Uncalibrated scores.** Hand-check a sample of graded cases periodically. If you disagree with the grader systematically, fix the grading prompt before you trust the trends.

Even with those caveats, you have transformed iteration: changes become measurable within minutes, and the reasoning field turns failures into a to-do list.

## Key takeaways

- Graders return measurable scores; grader quality bounds evaluation quality.
- Code graders for mechanical criteria (format, syntax), model graders for judgment (task following, completeness, helpfulness), humans for calibration.
- Define criteria first and assign each to the grader type that can actually check it.
- Ask the model grader for strengths, weaknesses, and reasoning plus the score — evidence before number, extracted as JSON via the bracket technique.
- Aggregate to an average for iteration, keep per-case reasoning for diagnosis, and calibrate against human judgment.

---

**Previous:** [Lesson 13: Running the eval](../13-running-the-eval/README.md) · **Next:** [Lesson 15: Code-based grading](../15-code-based-grading/README.md) · [Back to Module 12 index](../../README.md)
