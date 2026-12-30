# Model-based grading

> **Source:** [Model-based grading on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/model-based-grading) — Building with the CLD API, Section 2: Prompt evaluation.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- What a grader is, and the three kinds: code graders, model graders, and human graders
- Defining evaluation criteria first, and matching each criterion to the grader type that suits it
- Implementing `grade_by_model`: an evaluation prompt that returns strengths, weaknesses, reasoning, and a 1–10 score as JSON
- Why asking for reasoning alongside the score matters
- Wiring the grader into `run_test_case` and averaging scores in `run_eval`

Before you start, grab `notebooks.zip` from the Downloads section at the end of the lesson and unzip it. Put `001_prompt_evals_grader.ipynb` — the completed notebook for this lesson — in the same folder as your `.env` file.

The notebook needs an older Anthropic Python SDK. Run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the kernel.

When you build prompt evaluation workflows, grading is what gives you an objective signal about output quality. A grader takes a model's output and returns measurable feedback — typically a number from 1 to 10, where 10 means high quality and 1 means poor. It's the component that turns "the replies look better" into a metric you can track.

## Types of graders

You have three main approaches to grading model outputs:

- **Code graders** — evaluate outputs programmatically, with custom logic you write
- **Model graders** — use another Al model to assess quality
- **Human graders** — have people manually review and score outputs

### Code graders

With a code grader, you can implement any programmatic check you can imagine. Common uses include:

- Checking output length
- Verifying the output does or doesn't contain certain words
- Syntax validation for JSON, Python, or regex
- Readability scores

Your only requirement is that your code returns some usable signal, usually a number between 1 and 10. In return you get checks that are fast, free, and deterministic — but limited to properties code can verify.

### Model graders

A model grader feeds your original output into another API call for evaluation. That buys you tremendous flexibility for assessing things code can't judge:

- Response quality
- Quality of instruction following
- Completeness
- Helpfulness
- Safety

The cost is an extra API call per case, plus some inherent variability in the judgments.

### Human graders

Human graders give you the most flexibility of all, but they're time-consuming and tedious. They're useful for evaluating:

- General response quality
- Comprehensiveness
- Depth
- Conciseness
- Relevance

At scale they're slow and expensive, so your best use for them is usually calibrating your automated graders and spot-checking what your pipeline produces.

One extra capability model and human graders share, which code graders lack: comparing two versions of an output head-to-head and picking the better one. Sometimes that's easier to judge reliably than assigning an absolute score.

## Defining evaluation criteria

Before you implement any grader, get clear on your evaluation criteria. Ask yourself: how will you know if your prompt is producing good outputs?

For your code generation prompt, three criteria cover it:

- **Format** — the reply returns only Python, JSON, or a regex, without explanation
- **Valid syntax** — the produced code actually parses or compiles
- **Task following** — the response directly addresses the user's task, with accurate code

Now match each criterion to a grader type. Format and valid syntax are mechanical properties, so they work well with a code grader. Task following is a judgment call — does this code actually do what was asked? — so it belongs with a model grader, thanks to its flexibility.

Writing criteria first protects you from a common failure: building a grader that measures whatever is easy instead of what matters.

## Implementing a model grader

Here's how you build your model grader function. It's itself a prompt, sent through the same `chat` helper, asking CLD to act as an expert reviewer of the generated solution:

```python
def grade_by_model(test_case, output):
    # Build the evaluation prompt
    eval_prompt = f"""
    You are an expert code reviewer. Assess this Al-generated solution.

    Task: {test_case["task"]}

    Solution: {output}

    Reply with a structured JSON object containing:
    - "strengths": an array of 1-3 key strengths
    - "weaknesses": an array of 1-3 key areas for improvement
    - "reasoning": a concise explanation of your assessment
    - "score": a number between 1 and 10
    """

    messages = []
    add_user_message(messages, eval_prompt)
    add_assistant_message(messages, "```json")
    eval_text = chat(messages, stop_sequences=["```"])
    return json.loads(eval_text)
```

Several design choices are packed into this function. The role assignment — "expert code reviewer" — frames the judgment the way a system prompt frames behavior. The grader sees full context, both the original task and the solution, because grading output without the task it was meant to satisfy is meaningless. And the verdict comes back as a JSON object, extracted with the prefill-plus-stop-sequence technique, so your pipeline consumes fields programmatically instead of parsing prose.

The key insight is asking for strengths, weaknesses, and reasoning alongside the score. Without that context, models tend to default to middling scores around 6, which compresses your metric until prompt versions become indistinguishable. Forcing the grader to articulate strengths and weaknesses first makes it actually analyze the solution — and the weaknesses list doubles as debugging material, telling you what to fix next.

## Integrating grading into your workflow

Update your test case runner to call the grader, replacing the placeholder score and carrying the reasoning through in the result record:

```python
def run_test_case(test_case):
    output = run_prompt(test_case)

    # Grade the output
    model_grade = grade_by_model(test_case, output)
    score = model_grade["score"]
    reasoning = model_grade["reasoning"]

    return {
        "output": output,
        "test_case": test_case,
        "score": score,
        "reasoning": reasoning,
    }
```

Finally, calculate an average score across all your test cases:

```python
from statistics import mean

def run_eval(dataset):
    results = []
    for test_case in dataset:
        result = run_test_case(test_case)
        results.append(result)
    average_score = mean([result["score"] for result in results])
    print(f"Average score: {average_score}")
    return results
```

That average is your objective metric to track as you iterate: run the eval, change your prompt, run it again, compare. Note that your cost structure has doubled — each case now needs a generation call plus a grading call — which is part of why dataset size and grader model choice deserve thought. A smaller, cheaper model often grades adequately.

Model graders can be somewhat capricious: the same output may score slightly differently across runs, and the grader has biases — toward verbosity, toward its own style — that a thoughtful rubric must counteract. Low grading temperature, explicit criteria in your eval prompt, anchored score descriptions, and periodic human spot-checks all help. Even so, a model grader gives you a consistent enough baseline for measuring improvement. You're not seeking absolute truth about quality; you're seeking a signal stable enough to tell better prompts from worse ones, and that bar it clears.

## Key takeaways

- Graders convert output into a 1–10 signal; code, model, and human graders trade flexibility against cost and speed.
- Define criteria first, then assign each to the grader type that can actually judge it — format and syntax to code, task following to a model.
- `grade_by_model` prompts CLD as an expert reviewer and returns strengths, weaknesses, reasoning, and score as parseable JSON.
- Requiring reasoning prevents default middling scores and yields actionable weaknesses.
- Average the scores in `run_eval` to get the objective metric you iterate against, accepting some grader variability.

---

Previous: [Running the eval](../12-running-the-eval/README.md) · [Back to module index](../../README.md) · Next: [Code-based grading](../14-code-based-grading/README.md)
