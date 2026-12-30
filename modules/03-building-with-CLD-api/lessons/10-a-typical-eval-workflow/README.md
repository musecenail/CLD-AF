# A typical eval workflow

> **Source:** [A typical eval workflow on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/a-typical-eval-workflow) — Building with the CLD API, Section 2: Prompt evaluation.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- The five steps of a standard prompt-evaluation workflow: draft, dataset, generate, grade, iterate
- A concrete miniature example — a question-answering prompt scored over three test questions
- How per-case scores combine into a single objective number for comparing prompt versions
- Why the workflow matters more than any particular tool

## The shape of the workflow

Prompt evaluation tools vary — open-source frameworks, paid platforms, or a script you write yourself — but underneath they all implement the same loop. Learn the loop and you can start with twenty lines of Python and scale up only when the simple version stops being enough. The five steps:

1. Draft a prompt
2. Create an evaluation dataset
3. Feed each case through CLD
4. Feed the outputs through a grader
5. Change the prompt and repeat

## Step 1: Draft a prompt

Start with the prompt you want to improve, written as a template with placeholders for the variable input. The lesson's deliberately minimal example is a generic question answerer:

```python
prompt = f"""
Please answer the user's question:
{question}
"""
```

Nothing about this prompt is known to be good or bad yet — that is the point. It is a baseline, and the workflow exists to replace opinions about it with a measurement. In real work the draft might be a system prompt plus a user template; the mechanics are identical.

## Step 2: Create an eval dataset

The dataset holds sample inputs representing what the prompt will face in production — here, questions to interpolate into the template. The miniature example uses three:

- "What's 2+2?"
- "How do I make oatmeal?"
- "How far away is the Moon?"

Three cases suffice to demonstrate the mechanics; real evaluations use tens, hundreds, or thousands of records, because the score is only as trustworthy as the dataset is representative. Datasets can be written by hand, harvested from real usage, or generated with CLD's help — the next lesson covers generation. What matters at this step is the concept: the dataset is fixed *before* you start tuning, so every prompt version faces exactly the same test.

## Step 3: Feed through CLD

For each dataset record, merge the input into the prompt template to form a complete prompt, send it to CLD, and collect the response. The first case becomes "Please answer the user's question: What's 2+2?" and CLD replies with the sum; the oatmeal question gets cooking instructions; the Moon question gets a distance. At the end of this step you hold a list of (input, output) pairs — raw material for grading, with no judgment applied yet.

Two practical notes. Generation settings should be held constant across runs — same model, same temperature (low, for stability) — so score differences reflect the prompt, not sampling noise. And this step is where evaluation costs money: every case is an API call, so dataset size trades directly against run cost and time.

## Step 4: Feed through a grader

The grader examines each question alongside CLD's answer and assigns an objective score, conventionally 1 to 10, where 10 is a perfect response. In the example, grading might produce:

- Math question: **10** — exactly right
- Oatmeal question: **4** — answer present but thin or unhelpful
- Moon question: **9** — very good

Averaging gives a single headline number: (10 + 4 + 9) / 3 = **7.66**. That average is the workflow's product — a comparable, objective measurement of this prompt version on this dataset. How grading is implemented (a model judging, or code checking) is the subject of two later lessons; here, treat the grader as a black box that turns outputs into scores consistently.

Do not discard the per-case scores once you have the average. The average tells you *whether* a change helped; the individual low scores tell you *where* the prompt is weak and what to fix next. The oatmeal 4 is more actionable than the 7.66.

## Step 5: Change the prompt and repeat

With a baseline score recorded, modify the prompt — one deliberate change at a time — and rerun the entire pipeline on the same dataset. Suppose the weak oatmeal answer suggests responses need more substance, so the template gains an instruction:

```python
prompt = f"""
Please answer the user's question:
{question}

Answer the question with ample detail
"""
```

Rerun generation and grading, and the new average might come back 8.7. The increase from 7.66 to 8.7 is evidence — not vibes — that the added instruction improved responses on this dataset. If the score had dropped, you would revert the change with equal confidence. Then loop: inspect the new lowest-scoring cases, form the next hypothesis, change, re-measure.

## Why scoring changes the work

The workflow's power is comparative. Prompt versions become numbers that can be ranked; the best-scoring version ships; iteration continues from evidence. This removes the guesswork that makes prompt engineering feel like folklore — "add 'step by step,' it usually helps" becomes "on our dataset, this change moved the score from 7.66 to 8.7, driven by these cases." It also protects against regressions: a change that fixes the case in front of you while breaking others shows up as a flat or falling average, not as a surprise in production.

Keep the limitations in view, too. A score is only as meaningful as the dataset and grader behind it; a tiny or unrepresentative dataset yields precise-looking numbers that generalize poorly, and optimizing too hard against one dataset can overfit to it. The workflow gives you objective measurement — judgment about what to measure remains yours.

## Key takeaways

- The eval loop is: draft prompt → build dataset → generate outputs → grade → change prompt and repeat.
- Fix the dataset and generation settings so prompt versions are compared on identical terms.
- Per-case scores (1–10) average into a headline number; the low cases guide the next improvement.
- Iterate one change at a time and keep what measurably helps — that is what removes guesswork from prompt engineering.

---

Previous: [Prompt evaluation](../09-prompt-evaluation/README.md) · [Back to module index](../../README.md) · Next: [Generating test datasets](../11-generating-test-datasets/README.md)
