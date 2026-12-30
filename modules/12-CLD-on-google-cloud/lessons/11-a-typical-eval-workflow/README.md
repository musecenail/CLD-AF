# Lesson 11: A Typical Eval Workflow

> **Source:** [A typical eval workflow — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/a-typical-eval-workflow)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Name and execute the five steps of a prompt evaluation workflow.
- Treat a prompt as a template with input slots that dataset records fill in.
- Build a small evaluation dataset and scale it up appropriately.
- Score outputs with a grader and aggregate scores into a comparable number.
- Iterate: change one thing, re-run, and keep the change only if the score improves.

A typical prompt evaluation workflow follows five steps that help you improve your prompts through objective measurement. Plenty of tools exist for this, open-source and commercial, but they all assemble the same core loop.

Learn the loop and you can start small — a notebook and a spreadsheet-sized dataset — then scale up and adopt tooling when the work demands it.

## Step 1: Draft a Prompt

Start with the simplest prompt that could work; it becomes your baseline. For this example, you will use a question-answering prompt with one input slot:

```python
def build_prompt(question: str) -> str:
    return f"""Please answer the user's question:

{question}
"""
```

Two ideas are embedded here. First, a prompt under evaluation is a **template**: fixed instructions plus placeholders where dataset values get substituted. Making that substitution explicit — a function, an f-string, a template file — is what lets you run the identical prompt against many inputs.

Second, your baseline does not need to be good. Its job is to produce the first score, against which every improvement is measured. You will not know whether it is effective until you evaluate it objectively, and that is precisely the point of the workflow.

## Step 2: Create an Evaluation Dataset

Your dataset holds sample inputs matching the template's slots. Since this prompt takes one input — a question — your dataset is a collection of questions to merge into it.

Start with three deliberately varied ones:

- What's 2+2?
- How do I make oatmeal?
- How far away is the Moon?

You can assemble datasets by hand, harvest them from real usage, or generate them with CLD's help, which the next lesson covers. Real-world evaluations run to tens, hundreds, or even thousands of records; three is enough to learn the mechanics, not enough to trust the score.

What matters even at small scale is **variety**. A trivial arithmetic question, a how-to question, and a factual question with a numeric answer stress different weaknesses, while a dataset of near-identical inputs measures only one narrow behavior.

## Step 3: Feed Through CLD

Now take each record, merge it into your template to form a complete prompt, send it to CLD, and collect the responses:

```python
dataset = [
    "What's 2+2?",
    "How do I make oatmeal?",
    "How far away is the Moon?",
]

results = []
for question in dataset:
    history = []
    add_user_turn(history, build_prompt(question))
    answer = send(history, temperature=0.0)
    results.append({"question": question, "answer": answer})
```

The first question becomes a complete prompt, and CLD returns an answer along the lines of "2 + 2 = 4". Repeat for every record and you hold input/output pairs for the whole dataset.

Note the low temperature. During evaluation you want the prompt's typical behavior, not sampling noise, so your results stay comparable between runs. The running-the-eval lesson adds concurrency later, so larger datasets do not take forever.

## Step 4: Feed Through a Grader

Next comes the crucial step: measuring quality objectively. You feed each question-answer pair into a **grader**, which scores the response.

In this example the grader scores from 1 to 10:

- 10 = a perfect answer with no room for improvement
- 4 = adequate, but definitely room for improvement
- Lower scores = poor responses

Your grader might be code checking exact properties, or another model judging quality against criteria; the two grading lessons later in this section cover each approach.

Then aggregate the per-case scores into a single number, typically the mean. If your three answers score 10, 4, and 9, your prompt's score is 7.66 — an objective measurement of this prompt version on this dataset.

Keep the per-case scores too. The average tells you *whether* to iterate; the individual low scores tell you *what* to fix.

## Step 5: Change Prompt and Repeat

With your baseline established, modify the prompt and run the entire process again. Change one thing at a time, so you know what caused any movement, and re-run the identical dataset through the identical grader.

Here, version 2 adds a single instruction asking for ample detail:

```python
def build_prompt_v2(question: str) -> str:
    return f"""Please answer the user's question:

{question}

Answer the question with ample detail.
"""
```

If the score improves, keep v2 as your new baseline and iterate again. If a change lowers the score, revert it — the discipline of this workflow is that the number, not your attachment to the edit, decides. Stop when the score and the remaining failures are acceptable for your use case.

## Prompt Scoring

The power of this workflow lies in objective measurements you can compare across prompt versions. In the example:

- Prompt v1 scored 7.66
- Prompt v2 scored 8.7

That higher score is objective evidence that asking for ample detail improved performance on this dataset, by this grader. You can ship the better version or keep iterating toward even higher scores.

Read scores responsibly, though:

- **Scores are relative.** 8.7 means "better than 7.66 on this dataset and grader," not "87% correct" in any absolute sense. Comparisons hold only while dataset and grader stay fixed.
- **Small datasets give noisy scores.** With three cases, one answer swinging moves the average by a third of its range. Grow the dataset before trusting small differences.
- **The grader defines quality.** If your grader rewards detail, your prompts will get more detailed — including where detail hurts. Grading criteria deserve as much thought as the prompt.
- **Watch the failures, not just the mean.** A rising average can hide a catastrophic failure on one important case type. Review your low-scoring outputs every iteration.

There is real complexity in building effective graders, but this loop removes the guesswork from prompt improvement and gives you a reliable foundation for your own evaluation system.

## Key takeaways

- Five steps: draft, dataset, run, grade, change and repeat.
- A prompt under evaluation is a template; dataset records fill its slots.
- Start small but varied; scale the dataset before trusting small score differences.
- Aggregate grader scores into one comparable number, and keep per-case results for diagnosis.
- Change one thing at a time and let the score decide whether the change stays.

---

**Previous:** [Lesson 10: Prompt evaluation](../10-prompt-evaluation/README.md) · **Next:** [Lesson 12: Generating test datasets](../12-generating-test-datasets/README.md) · [Back to Module 12 index](../../README.md)
