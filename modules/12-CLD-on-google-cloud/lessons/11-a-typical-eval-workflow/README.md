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

## The workflow at a glance

Many tools exist for evaluation, open-source and commercial, but they all implement the same core loop. Understanding the loop lets you start with a notebook and a spreadsheet-sized dataset, then adopt tooling when scale demands it. The five steps:

1. **Draft a prompt** — the baseline you intend to improve.
2. **Create an evaluation dataset** — representative inputs to test against.
3. **Feed through CLD** — run the prompt on every dataset record, collect outputs.
4. **Feed through a grader** — score each output, aggregate into one number.
5. **Change the prompt and repeat** — compare the new score with the baseline.

## Step 1: Draft a prompt

Start with the simplest prompt that could work; it becomes your baseline. The lesson's example is a question-answering prompt with one input slot:

```python
def build_prompt(question: str) -> str:
    return f"""Please answer the user's question:

{question}
"""
```

Two ideas are embedded here. First, a prompt under evaluation is a **template**: fixed instructions plus placeholders where dataset values are substituted. Making the substitution explicit (a function, an f-string, a template file) is what lets you run the identical prompt against many inputs. Second, the baseline does not need to be good. Its job is to produce the first score, against which every improvement is measured. You will not know whether it is effective until it is scored — that is the point of the workflow.

## Step 2: Create an evaluation dataset

The dataset holds sample inputs matching the template's slots. Since this prompt takes one input — a question — the dataset is a list of questions. The lesson starts with three deliberately varied ones: a trivial arithmetic question ("What's 2+2?"), a how-to question ("How do I make oatmeal?"), and a factual question with a numeric answer ("How far away is the Moon?").

Datasets can be written by hand, harvested from real usage, or generated with CLD's help (the next lesson covers generation). Real evaluations use tens to thousands of records; three is enough to learn the mechanics, not enough to trust the score. What matters even at small scale is **variety**: different question types stress different weaknesses, and a dataset of near-identical inputs measures only one narrow behavior.

## Step 3: Feed through CLD

Merge each record into the template and send the completed prompt to CLD, collecting the responses. Conceptually:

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

Note the low temperature: during evaluation you want the prompt's typical behavior, not sampling noise, so results are comparable between runs. (The running-the-eval lesson adds concurrency so larger datasets do not take forever.) At the end of this step you hold input/output pairs for the whole dataset.

## Step 4: Feed through a grader

Now measure quality. A **grader** examines each input/output pair and assigns a score — in the lesson's example, 1 to 10, where 10 is a perfect answer with no room for improvement, a middling score like 4 means adequate but clearly improvable, and low scores mean poor responses. The grader might be code checking exact properties, or another model judging quality against criteria; the two grading lessons later in this section cover each.

Aggregate the per-case scores into a single number, typically the mean. If the three answers score 10, 4, and 9, the prompt's score is 7.66. That single number is the workflow's product: an objective, comparable measurement of this prompt version on this dataset. Keep the per-case scores too — the average tells you *whether* to iterate, the individual low scores tell you *what* to fix.

## Step 5: Change the prompt and repeat

With a baseline established, modify the prompt — one change at a time, so you know what caused any movement — and re-run the identical dataset through the identical grader. The lesson's v2 adds a single instruction asking for ample detail:

```python
def build_prompt_v2(question: str) -> str:
    return f"""Please answer the user's question:

{question}

Answer the question with ample detail.
"""
```

Suppose v2 scores 8.7 against v1's 7.66. You now have objective evidence the change helped, on this dataset, by this grader. Keep v2 as the new baseline and iterate again, or stop when the score and the remaining failures are acceptable for your use case. If a change lowers the score, revert it — the workflow's discipline is that the number, not your attachment to the edit, decides.

## Reading scores responsibly

- **Scores are relative.** 8.7 means "better than 7.66 on this dataset and grader," not "87% correct" in any absolute sense. Comparisons are valid when dataset and grader are held fixed.
- **Small datasets, noisy scores.** With three cases, one answer swinging moves the average by a third of its range. Grow the dataset before trusting small differences.
- **The grader defines quality.** If the grader rewards detail, prompts will get more detailed — including where detail hurts. Grading criteria deserve as much thought as the prompt.
- **Watch the failures, not just the mean.** A rising average can hide a catastrophic failure on one important case type. Review low-scoring outputs every iteration.

## Key takeaways

- Five steps: draft, dataset, run, grade, change and repeat.
- A prompt under evaluation is a template; dataset records fill its slots.
- Start small but varied; scale the dataset before trusting small score differences.
- Aggregate grader scores into one comparable number, and keep per-case results for diagnosis.
- Change one thing at a time and let the score decide whether the change stays.

---

**Previous:** [Lesson 10: Prompt evaluation](../10-prompt-evaluation/README.md) · **Next:** [Lesson 12: Generating test datasets](../12-generating-test-datasets/README.md) · [Back to Module 12 index](../../README.md)
