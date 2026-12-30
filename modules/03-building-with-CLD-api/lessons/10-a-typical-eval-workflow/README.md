# A typical eval workflow

> **Source:** [A typical eval workflow on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/a-typical-eval-workflow) — Building with the CLD API, Section 2: Prompt evaluation.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- The five steps of a standard prompt-evaluation workflow: draft, dataset, generate, grade, iterate
- A concrete miniature example — a question-answering prompt scored over three test questions
- How per-case scores combine into a single objective number for comparing prompt versions
- Why the workflow matters more than any particular tool

A typical prompt evaluation workflow follows five key steps that help you improve your prompts systematically, through objective measurement. You will find many ways to assemble these workflows, and plenty of open-source and paid tools to assemble them with — but the core process underneath is always the same loop:

1. Draft a prompt
2. Create an eval dataset
3. Feed each case through CLD
4. Feed the outputs through a grader
5. Change the prompt and repeat

Learn the loop and you can start small — twenty lines of Python will do — then scale up only when the simple version stops being enough.

## Step 1: Draft a Prompt

Start by writing the initial prompt you want to improve, as a template with a placeholder where the variable input goes. For this example, keep it deliberately simple — a generic question answerer:

```python
prompt = f"""
Please answer the user's question:
{question}
"""
```

Nothing about this prompt is known to be good or bad yet, and that is the point. It is your baseline, and the workflow exists to replace your opinions about it with a measurement. In your real work the draft might be a system prompt plus a user template; the mechanics stay identical.

## Step 2: Create an Eval Dataset

Your evaluation dataset holds sample inputs that represent the kinds of questions or requests your prompt will handle in production. Each record is a question you will interpolate into your prompt template.

For this miniature example, your dataset is just three questions:

- "What's 2+2?"
- "How do I make oatmeal?"
- "How far away is the Moon?"

Three cases are enough to show you the mechanics. In real-world evaluations you might have tens, hundreds, or even thousands of records, because your score is only as trustworthy as your dataset is representative.

You can assemble a dataset by hand, harvest one from real usage, or use CLD to generate it for you — the next lesson covers generation. What matters at this step is the discipline: you fix the dataset *before* you start tuning, so every version of your prompt faces exactly the same test.

## Step 3: Feed Through CLD

Now take each question from your dataset, merge it into your prompt template to form a complete prompt, and send each one to CLD to get a response.

Your first case becomes:

```
Please answer the user's question:
What's 2+2?
```

CLD might respond with "2 + 2 = 4" for the math question, give you oatmeal cooking instructions for the second, and state the distance to the Moon for the third. When this step ends, you hold a list of input–output pairs: raw material for grading, with no judgment applied yet.

Two practical notes as you run this. Hold your generation settings constant across runs — same model, same temperature, kept low for stability — so score differences reflect your prompt rather than sampling noise. And remember that this step is where evaluation costs money: every case is an API call, so your dataset size trades directly against run cost and time.

## Step 4: Feed Through a Grader

Your grader examines each original question alongside CLD's answer and scores the quality of the response. Scores typically run from 1 to 10, where 10 represents a perfect answer and lower scores show you where there is room to improve.

In this example, your grader might assign:

- Math question: **10** — a perfect answer
- Oatmeal question: **4** — an answer, but one that needs improvement
- Moon question: **9** — a very good answer

Average those per-case scores and you get a single objective measurement of this prompt version on this dataset: (10 + 4 + 9) ÷ 3 = **7.66**. That headline number is the workflow's product — the figure you will compare against every later version.

How you implement grading — a model judging, or code checking — is the subject of two later lessons. For now, treat your grader as a black box that turns outputs into scores consistently.

And do not throw the per-case scores away once you have your average. The average tells you *whether* a change helped; the individual low scores tell you *where* your prompt is weak and what to fix next. That oatmeal 4 is more actionable than the 7.66.

## Step 5: Change Prompt and Repeat

With your baseline score recorded, you modify your prompt — one deliberate change at a time — and run the entire process again to see whether your change improved performance.

Suppose the weak oatmeal answer tells you responses need more substance. You add a line of guidance to your template:

```python
prompt = f"""
Please answer the user's question:
{question}

Answer the question with ample detail
"""
```

Run this revised prompt through the same evaluation — same dataset, same grader — and you might get a higher average, say 8.7. The jump from 7.66 to 8.7 is evidence, not vibes, that your added instruction helped CLD give better responses. Had the score dropped instead, you would revert the change with equal confidence.

Then you loop: inspect your new lowest-scoring cases, form your next hypothesis, change the prompt, and measure again.

## Prompt Scoring

The key benefit of this workflow is that you get objective measurements of prompt performance. With scores in hand, you can:

- Compare different prompt versions numerically
- Use the version with the best score
- Continue iterating to find even better approaches

Your prompt versions become numbers you can rank — v1 at 7.66, v2 at 8.7 — and the best-scoring version is the one you ship. That removes the guesswork that makes prompt engineering feel like folklore. "Adding 'step by step' usually helps" becomes "on our dataset, this change moved the score from 7.66 to 8.7, driven by these cases." It also protects you against regressions: a change that fixes the case in front of you while breaking others shows up as a flat or falling average, not as a surprise in production.

Keep the limits in view, too. Your score is only as meaningful as the dataset and grader behind it. A tiny or unrepresentative dataset gives you precise-looking numbers that generalize poorly, and optimizing too hard against one dataset can overfit to it. The workflow gives you objective measurement; judging what is worth measuring remains your job.

This systematic approach gives you confidence that your changes are actual improvements, rather than just different variations.

## Key takeaways

- The eval loop is: draft prompt → build dataset → generate outputs → grade → change prompt and repeat.
- Fix the dataset and generation settings so prompt versions are compared on identical terms.
- Per-case scores (1–10) average into a headline number; the low cases guide the next improvement.
- Iterate one change at a time and keep what measurably helps — that is what removes guesswork from prompt engineering.

---

Previous: [Prompt evaluation](../09-prompt-evaluation/README.md) · [Back to module index](../../README.md) · Next: [Generating test datasets](../11-generating-test-datasets/README.md)
