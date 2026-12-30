# Model-based grading

> **Source:** [Model-based grading on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/model-based-grading) — Building with the CLD API, Section 2: Prompt evaluation.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- What a grader is, and the three kinds: code graders, model graders, and human graders
- Defining evaluation criteria first, and matching each criterion to the grader type that suits it
- Implementing `grade_by_model`: an evaluation prompt that returns strengths, weaknesses, reasoning, and a 1–10 score as JSON
- Why asking for reasoning alongside the score matters
- Wiring the grader into `run_test_case` and averaging scores in `run_eval`

## Graders: turning output into a signal

A grader takes a model's output and returns measurable feedback — typically a number from 1 to 10, where 10 is excellent and 1 is poor. It is the component that converts "the replies look better" into a trackable metric. There are three families:

**Code graders** evaluate with programmatic checks you write yourself. Anything computable qualifies: output length, presence or absence of required or forbidden words, syntax validation for JSON, Python, or regex, readability scores. They are fast, free, deterministic, and limited to properties code can verify.

**Model graders** send the output to another model call for judgment. They are flexible enough to assess qualities code cannot: overall response quality, instruction following, completeness, helpfulness, safety. The cost is an extra API call per case and some inherent variability in the judgments.

**Human graders** are people reviewing and scoring outputs. They offer the most flexibility and the best judgment on quality, comprehensiveness, depth, conciseness, and relevance — and they are slow, expensive, and tedious at scale. Their best use is usually calibrating the automated graders and spot-checking what the pipeline produces.

Model and human graders share one extra capability code graders lack: comparing two versions of an output head-to-head and picking the better one, which is sometimes easier to judge reliably than absolute scoring.

## Criteria before code

Before implementing any grader, state what "good" means for this prompt. For the AWS code-generation example, three criteria cover it:

- **Format** — the reply contains only Python, JSON, or a regex, with no explanation or decoration.
- **Valid syntax** — the produced artifact actually parses or compiles.
- **Task following** — the solution directly and accurately addresses the requested task.

The criteria then sort themselves by grader type. Format and syntax are mechanical properties, ideal for a code grader (next lesson). Task following is a judgment call — does this code actually do what was asked? — and belongs to a model grader. Writing criteria first prevents the common failure of building a grader that measures whatever is easy rather than what matters.

## Implementing the model grader

The grader is itself a prompt, sent through the same `chat` helper, asking CLD to act as an expert reviewer of the generated solution:

```python
def grade_by_model(test_case, output):
    eval_prompt = f"""
    You are an expert code reviewer. Assess this Al-generated solution.

    Task: {test_case["task"]}

    Solution: {output}

    Reply with a JSON object containing:
    - "strengths": array of 1-3 key strengths
    - "weaknesses": array of 1-3 areas for improvement
    - "reasoning": a concise explanation of your assessment
    - "score": a number from 1 to 10
    """

    messages = []
    add_user_message(messages, eval_prompt)
    add_assistant_message(messages, "```json")
    eval_text = chat(messages, stop_sequences=["```"])
    return json.loads(eval_text)
```

Several design choices are packed into this function:

- **Role assignment.** "Expert code reviewer" frames the judgment the same way system prompts frame behavior.
- **Full context.** The grader sees both the original task and the solution; grading output without the task it was meant to satisfy is meaningless.
- **Structured verdict.** The reply is a JSON object, extracted with the prefill-plus-stop-sequence technique, so the pipeline consumes fields programmatically instead of parsing prose.
- **Reasoning before score.** This is the key insight: asking for strengths, weaknesses, and reasoning alongside the number forces the grader to actually analyze the solution. Ask for a bare score and models default to safe, middling values around 6, which compresses your metric until prompt versions become indistinguishable. The qualitative fields also double as debugging material — the weaknesses list tells you what to fix next.

## Integrating into the pipeline

Replace the placeholder score in `run_test_case` with the model grade, and carry the reasoning through in the result record:

```python
def run_test_case(test_case):
    output = run_prompt(test_case)
    model_grade = grade_by_model(test_case, output)
    return {
        "output": output,
        "test_case": test_case,
        "score": model_grade["score"],
        "reasoning": model_grade["reasoning"],
    }
```

Then average across the dataset in `run_eval`:

```python
from statistics import mean

def run_eval(dataset):
    results = []
    for test_case in dataset:
        results.append(run_test_case(test_case))
    average_score = mean([result["score"] for result in results])
    print(f"Average score: {average_score}")
    return results
```

The pipeline now produces a genuine objective metric: run it, change the prompt, run it again, and compare averages. Note the cost structure has doubled — each case now needs a generation call plus a grading call — which is part of why dataset size and model choice for grading deserve thought. A smaller, cheaper model often grades adequately.

## Living with a model grader

Model graders can be capricious: the same output may score slightly differently across runs, and the grader has biases (toward verbosity, toward its own style) that a thoughtful rubric must counteract. Mitigations include low grading temperature, explicit criteria in the eval prompt, anchored score descriptions, and periodic human spot-checks of grader verdicts. Even with those caveats, a model grader provides a consistent enough baseline to measure improvement — which is the purpose. You are not seeking absolute truth about quality; you are seeking a signal stable enough to tell better prompts from worse ones, and that bar it clears.

## Key takeaways

- Graders convert output into a 1–10 signal; code, model, and human graders trade flexibility against cost and speed.
- Define criteria first, then assign each to the grader type that can actually judge it — format and syntax to code, task following to a model.
- `grade_by_model` prompts CLD as an expert reviewer and returns strengths, weaknesses, reasoning, and score as parseable JSON.
- Requiring reasoning prevents default middling scores and yields actionable weaknesses.
- Average the scores in `run_eval` to get the objective metric you iterate against, accepting some grader variability.

---

Previous: [Running the eval](../12-running-the-eval/README.md) · [Back to module index](../../README.md) · Next: [Code-based grading](../14-code-based-grading/README.md)
