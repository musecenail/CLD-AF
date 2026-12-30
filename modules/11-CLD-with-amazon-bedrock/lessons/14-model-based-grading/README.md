# Lesson 14: Model-based grading

**Source:** [Model based grading — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/model-based-grading)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Compare code, model, and human graders and what each is good at.
- Define explicit evaluation criteria and assign each to the right grader type.
- Implement a model grader returning structured strengths/weaknesses/reasoning/score.
- Integrate it into `run_test_case` and compute the average score.

## Graders: where the signal comes from

A grader consumes a test case and the model's output and returns measurable feedback, conventionally a 1–10 score where 10 is excellent and 1 is poor. There are three families:

- **Code graders** — programmatic checks you write: output length, presence or absence of words, syntax validation for JSON/Python/regex, readability metrics. Deterministic, free to run, limited to what code can verify. The only requirement is a measurable signal.
- **Model graders** — a second model call that assesses the first output: overall quality, instruction following, completeness, helpfulness, safety. Flexible and semantic, at the cost of an extra API call and some inconsistency.
- **Human graders** — people scoring outputs manually. Maximum flexibility and judgment for quality, comprehensiveness, depth, conciseness, relevance — and slow, tedious, and expensive at scale. Best reserved for calibrating the other two.

Mature eval systems mix all three: code for what is checkable, models for what is judgmental, humans to audit both. Model and human graders can also be run comparatively — show two prompt versions' outputs and ask which is better — though this lesson uses absolute scoring.

## Criteria before code

Grading without explicit criteria produces numbers without meaning. For the running code-generation example, three criteria cover the goal:

- **Format** — only Python, JSON, or regex; no explanation or wrapping.
- **Valid syntax** — the artifact parses/compiles.
- **Task following** — the artifact actually solves the user's task, accurately.

The assignment is natural: format and syntax are mechanically checkable, so they belong to a code grader (Lesson 15). Task following requires understanding intent and correctness — model grader territory. Splitting criteria this way keeps each grader doing what it is reliable at, instead of asking a model to count characters or asking regex to judge quality.

## Implementing the model grader

The grader is itself a prompt, engineered with the same techniques as any other, plus structured output extraction:

```python
import json

def grade_by_model(test_case: dict, output: str) -> dict:
    eval_prompt = f"""
You are an expert code reviewer. Evaluate this Al-generated solution.

Task: {test_case["task"]}

Solution:
{output}

Respond with a JSON object containing:
- "strengths": array of 1-3 key strengths
- "weaknesses": array of 1-3 key areas for improvement
- "reasoning": a concise explanation of your assessment
- "score": a number from 1 to 10
"""
    messages = []
    add_user_message(messages, eval_prompt)
    add_assistant_message(messages, "```json")
    eval_text = chat(messages, stop_sequences=["```"])
    return json.loads(eval_text.strip())
```

The load-bearing detail is asking for **strengths, weaknesses, and reasoning alongside the score**. A model asked for a bare number tends to cluster around a noncommittal 6. Forcing it to articulate what is good and bad first — reasoning before verdict — produces scores that spread out and correlate with actual quality, and the reasoning text doubles as debugging output when a score surprises you. The prefill-plus-stop extraction (Lesson 9) makes the reply parseable JSON rather than prose about JSON.

## Wiring it into the pipeline

Replace Lesson 13's placeholder inside `run_test_case`:

```python
def run_test_case(test_case: dict) -> dict:
    output = run_prompt(test_case)
    model_grade = grade_by_model(test_case, output)
    return {
        "output": output,
        "test_case": test_case,
        "score": model_grade["score"],
        "reasoning": model_grade["reasoning"],
    }
```

Keeping `reasoning` in the result record matters: when you later ask "why did this case score 4?", the answer is in the data, not lost. Then aggregate in `run_eval`:

```python
from statistics import mean

def run_eval(dataset: list[dict]) -> list[dict]:
    results = [run_test_case(case) for case in dataset]
    average = mean(r["score"] for r in results)
    print(f"Average score: {average:.2f}")
    return results
```

That average is the headline metric for comparing prompt versions (Lesson 11). Track it over iterations; a rising average on a fixed dataset with a fixed grader is real progress.

## Honest limitations

Model graders are somewhat inconsistent: the same output can score differently across runs, and the grader has biases (verbosity, style) of its own. Mitigations include low temperature for grading calls, explicit criteria and score anchors in the grader prompt, reasoning-before-score as above, and periodic human spot-checks of grader judgments. None of this disqualifies the approach — an imperfect but consistent-enough signal, applied uniformly, beats unaided intuition — but treat scores as measurements with error bars, especially small differences on small datasets.

Cost is the other consideration: grading doubles your API calls (one to generate, one to judge). Using a fast model for grading where quality allows, and reserving human review for samples, keeps the loop affordable enough to run often — and an eval you run often beats a perfect one you run rarely.

## Common mistakes

- **Asking for a bare score** and getting a pile of 6s; require strengths/weaknesses/reasoning first.
- **Grading without written criteria**, so the model invents its own standards per call.
- **Assigning mechanical checks to the model grader** (or semantic judgment to code) instead of splitting criteria by grader strength.
- **Discarding reasoning**, losing the explanation when scores look wrong.
- **Over-trusting small deltas** on tiny datasets given grader variance.

## Key takeaways

- Code, model, and human graders complement each other; assign criteria to the grader that can actually verify them.
- For code generation: format + syntax → code grader; task following → model grader.
- Elicit strengths, weaknesses, and reasoning before the score to avoid middling-score collapse.
- Integrate into `run_test_case`, average across the dataset, and compare versions on that metric.

---

[Module index](../../README.md) · Previous: [Lesson 13: Running the eval](../13-running-the-eval/README.md) · Next: [Lesson 15: Code-based grading](../15-code-based-grading/README.md)
