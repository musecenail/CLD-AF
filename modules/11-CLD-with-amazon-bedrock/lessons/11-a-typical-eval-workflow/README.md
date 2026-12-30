# Lesson 11: A typical eval workflow

**Source:** [A typical eval workflow — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/a-typical-eval-workflow)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- List the five steps of a prompt evaluation workflow.
- Explain the roles of the prompt template, dataset, runner, and grader.
- Interpret an average score and use it to compare prompt versions.

Here's the good news: you don't need a special platform to evaluate a prompt. A small script and a commercial tool follow the same five steps, which you'll walk through with a question-answering example.

## Step 1: Draft Your Initial Prompt

Start by writing your prompt as a template, with a placeholder for each new input:

```python
def build_prompt(question: str) -> str:
    return f"""Please answer the user's question:

{question}
"""
```

Don't worry about making this version great — it's just your baseline. You don't know if it works well yet, and that's fine: this workflow replaces that guess with a measurement. Polishing before you measure wastes effort on changes that may not help.

## Step 2: Create an Evaluation Dataset

Next, you need sample inputs: your evaluation dataset. Each record fills the template's placeholder, so here you need sample questions. Three are enough to see how it works:

- "What's 2+2?"
- "How do I make oatmeal?"
- "How far away is the Moon?"

You can write cases yourself, pull them from real usage, or have CLD generate them (Lesson 12). Real evaluations use tens, hundreds, or thousands of cases; three is fine for learning.

What matters is representativeness: your dataset should resemble production inputs, including awkward ones, or your score will flatter you.

## Step 3: Feed Through CLD

Now merge each record into the template, send it to CLD, and collect the response. Here's what you might get: "2 + 2 = 4" for the arithmetic question, cooking instructions of some depth for oatmeal, and a distance plus extra context for the Moon.

You now have inputs and outputs paired, but no quality judgment yet. That's deliberate — generation and grading are separate jobs, so each can improve independently.

## Step 4: Feed Through a Grader

Next, send each pair to a grader, which scores it, conventionally from 1 to 10:

- **10** — perfect, with no room for improvement.
- **4** — clearly weak, with definite room to improve.
- **1** — poor or incorrect.

Suppose the answers score 10, 4, and 9 — perhaps the oatmeal answer was too terse to use. Average them: (10 + 4 + 9) / 3 = **7.66**. That average measures your prompt; the per-case scores show where it's struggling.

Graders can be code, a model, or a person (Lessons 14–15). For now, treat the grader as a black box: pairs in, scores out.

## Step 5: Change Prompt and Repeat

Now improve the prompt, changing one thing at a time so score movement is attributable. For example, ask for more detail:

```python
def build_prompt(question: str) -> str:
    return f"""Please answer the user's question:

{question}

Answer the question with ample detail.
"""
```

Re-run the pipeline with the same dataset and grader, then compare averages. If v1 scored 7.66 and v2 scores 8.7, the change helped — probably by fixing the thin oatmeal answer — so you keep v2 and iterate again. If the score dropped, you'd revert, having learned cheaply instead of shipping a regression.

## Prompt Scoring and Iteration

Here's why this loop works:

- **Comparability.** With dataset and grader fixed, score changes reflect prompt changes, not measurement drift.
- **Localization.** Per-case scores show *which* inputs fail, turning "the prompt feels off" into a fixable list.
- **Compounding.** Each round starts from your best measured version, so improvements accumulate.

Know the limits, too: your score is only as representative as your dataset and as trustworthy as your grader. Adding real failure cases and sharpening criteria keeps the loop honest.

Dataset size trades confidence against speed and cost, since each case costs a generation call plus grading. A common rhythm is a small smoke set for rapid iteration and the full set before shipping — same workflow, two scales.

Watch out for these mistakes:

- **Changing several things between runs.** You won't know which change moved the score.
- **Changing the dataset or grader mid-comparison.** Your two scores are no longer comparable.
- **Reading too much into a tiny dataset.** Three cases show you the mechanics. Decisions need more.
- **Chasing the average and ignoring individual failures.** A prompt can average well and still fail badly on one important category.
- **Polishing before you have a baseline.** You spend effort with no measurement to show for it.

## Key takeaways

- Five steps: draft prompt → build dataset → run through CLD → grade → revise and repeat.
- The average score compares versions; per-case scores locate failures.
- Keep dataset and grader fixed during a comparison; change one prompt variable at a time.
- Start small and simple; sophistication belongs in dataset quality and grading criteria.

---

[Module index](../../README.md) · Previous: [Lesson 10: Prompt evaluation](../10-prompt-evaluation/README.md) · Next: [Lesson 12: Generating test datasets](../12-generating-test-datasets/README.md)
