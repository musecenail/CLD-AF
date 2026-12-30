# Lesson 10: Prompt evaluation

**Source:** [Prompt evaluation — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/prompt-evaluation)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Distinguish prompt engineering (crafting prompts) from prompt evaluation (measuring them).
- Describe the three paths developers take after drafting a prompt, and why two are traps.
- Explain why evaluation comes before engineering techniques in this course.

## Two disciplines, often confused

Building reliable Al features takes two distinct skills:

- **Prompt engineering** is the craft of writing prompts that CLD understands precisely: clear instructions, examples, XML structure, role assignment, and the other techniques in the next section of this course. It answers "how do I ask better?"
- **Prompt evaluation** is measurement: automated testing that scores how well a prompt actually performs across many inputs. It answers "how do I know this works?"

Engineering without evaluation is guesswork with good taste. Evaluation without engineering is a scoreboard with no way to improve the score. You need both, and the order matters: this course teaches evaluation first so that when engineering techniques arrive, you can verify each one actually helps *your* prompt instead of adopting it on faith.

What evaluation gives you concretely:

- **Tests against expected behavior** — run the prompt over a dataset of representative inputs and check outputs against criteria.
- **Version comparison** — score prompt v1 vs. v2 on the same cases and keep the winner, ending arguments settled by anecdote.
- **Error review** — inspect the failures in aggregate to find systematic weaknesses rather than fixing whichever bad output you happened to see last.

## The three paths after drafting a prompt

Every prompt starts as a draft. What happens next usually follows one of three paths:

**Path 1: Test once, ship it.** You try the prompt, the output looks good, you move on. This is the highest-risk option: a single happy-path input tells you almost nothing, and the prompt breaks in production the moment a real user provides an input unlike your test.

**Path 2: Test a few times, patch a corner case or two.** Better, and still a trap. You have now covered the inputs *you* thought of. Users reliably produce inputs you did not think of — malformed, ambiguous, adversarial, or simply from a distribution you never imagined — and each unconsidered category is a production incident waiting for its first occurrence.

**Path 3: Run an evaluation pipeline, iterate on data.** Score the prompt across a dataset, look at where it fails, revise, and re-score. This costs more time and some API spend up front, and buys confidence that is actually warranted: you know the prompt's measured performance across a range of scenarios, and you can detect regressions when you change anything.

## Why smart engineers fall into paths 1 and 2

This is not a competence issue; it is a cognition issue. When you write a prompt, you test it with inputs that seem obvious *to the person who wrote the prompt* — inputs already shaped by your mental model of the task. Real users do not share that model. They paste in logs, ask compound questions, use jargon from their domain, omit the one detail you assumed, or ask for something adjacent to but outside the intended scope. Thorough-feeling manual testing systematically misses exactly the cases that matter, because the tester and the author are the same mind.

Systematic evaluation breaks that symmetry in two ways. The dataset forces breadth — dozens to thousands of cases, including ones generated to be unlike your examples. And the grader forces objectivity — a score computed the same way for every version, immune to your hope that the new wording is better.

## What "good" looks like

An evaluation setup does not need to be elaborate to be valuable. At minimum: a dataset of representative inputs, a way to run the prompt over all of them, a grader that scores outputs against explicit criteria, and an aggregate metric you can compare across versions. The next five lessons build exactly that, piece by piece: the workflow, dataset generation, the runner, model-based grading, and code-based grading.

Two expectations to set now. First, scores are comparative instruments, not absolute truths — a 7.7 vs. 8.7 gap between versions on the same dataset is meaningful; the 8.7 alone, without context, is not. Second, evaluation is a loop, not a gate you pass once: datasets grow as you discover failure modes, and every prompt or model change re-runs the pipeline.

## Common mistakes

- **Confusing a good demo with a good prompt.** One impressive output is marketing; a measured average over varied inputs is engineering.
- **Testing only inputs you invented while writing the prompt** — the blind spot evaluation exists to remove.
- **Adopting engineering techniques without measuring.** XML tags, examples, and role prompts usually help, but "usually" is what your eval is for.
- **Treating the first score as a verdict** instead of a baseline for iteration.
- **Skipping evaluation because the dataset is imperfect.** A small, imperfect dataset beats no dataset; improve it as failures surface.

## Key takeaways

- Prompt engineering crafts prompts; prompt evaluation measures them. You need both.
- Testing once, or a few times with corner-case patches, are traps that fail on real user inputs.
- An eval pipeline — dataset, runner, grader, aggregate score — enables objective iteration and regression detection.
- Learning evaluation first lets you verify every later engineering technique instead of trusting it.

---

[Module index](../../README.md) · Previous: [Lesson 9: Structured data](../09-structured-data/README.md) · Next: [Lesson 11: A typical eval workflow](../11-a-typical-eval-workflow/README.md)
