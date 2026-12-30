# Lesson 10: Prompt evaluation

**Source:** [Prompt evaluation — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/prompt-evaluation)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Distinguish prompt engineering (crafting prompts) from prompt evaluation (measuring them).
- Describe the three paths developers take after drafting a prompt, and why two are traps.
- Explain why evaluation comes before engineering techniques in this course.

Writing a good prompt is only half the job. You also need a way to tell whether it actually works. In this lesson, you'll separate prompt engineering from prompt evaluation, then look at the three paths developers take after drafting a prompt, and why two of them are traps.

## Prompt Engineering vs Prompt Evaluation

Building reliable Al features takes two distinct skills:

- **Prompt engineering** is the craft of writing prompts that CLD understands precisely: clear instructions, examples, XML structure, role assignment, and the other techniques in the next section of this course. It answers "how do I ask better?"
- **Prompt evaluation** is measurement. It's automated testing that scores how well a prompt actually performs across many inputs. It answers "how do I know this works?"

Engineering without evaluation is guesswork with good taste. Evaluation without engineering is a scoreboard with no way to improve the score. You need both, and the order matters.

That's why this course teaches evaluation first. When the engineering techniques arrive, you can verify that each one actually helps *your* prompt, instead of adopting it on faith.

Here's what evaluation gives you in concrete terms:

- **Tests against expected behavior** — you run the prompt over a dataset of representative inputs and check the outputs against criteria.
- **Version comparison** — you score prompt v1 against v2 on the same cases and keep the winner. That ends arguments settled by anecdote.
- **Error review** — you inspect the failures in aggregate and find systematic weaknesses, rather than fixing whichever bad output you happened to see last.

## The Three Paths After Writing a Prompt

Every prompt starts as a draft. Here's what usually happens next. You'll recognize one of these three paths:

**Path 1: Test once, ship it.** You try the prompt, the output looks good, and you move on. This is the highest-risk option. A single happy-path input tells you almost nothing, and your prompt breaks in production the moment a real user provides an input unlike your test.

**Path 2: Test a few times, patch a corner case or two.** This is better, and it's still a trap. You've now covered the inputs *you* thought of. Users reliably produce inputs you didn't think of: malformed, ambiguous, adversarial, or simply from a distribution you never imagined. Each unconsidered category is a production incident waiting for its first occurrence.

**Path 3: Run an evaluation pipeline, iterate on data.** You score the prompt across a dataset, look at where it fails, revise it, and re-score. This costs more time and some API spend up front. In return, you get confidence that's actually warranted. You know your prompt's measured performance across a range of scenarios, and you can detect regressions whenever you change anything.

## Why Most Engineers Fall Into Testing Traps

This isn't a competence issue. It's a cognition issue.

When you write a prompt, you test it with inputs that seem obvious *to the person who wrote the prompt*. Those inputs are already shaped by your mental model of the task. Real users don't share that model. They paste in logs, ask compound questions, use jargon from their domain, omit the one detail you assumed, or ask for something adjacent to, but outside, the intended scope.

So thorough-feeling manual testing systematically misses exactly the cases that matter. The tester and the author are the same mind.

Systematic evaluation breaks that symmetry in two ways. The dataset forces breadth: dozens to thousands of cases, including ones generated to be unlike your examples. And the grader forces objectivity: a score computed the same way for every version, immune to your hope that the new wording is better.

Here's what "good" looks like, and it doesn't need to be elaborate to be valuable. At a minimum, you need a dataset of representative inputs, a way to run the prompt over all of them, a grader that scores outputs against explicit criteria, and an aggregate metric you can compare across versions. The next five lessons build exactly that, piece by piece: the workflow, dataset generation, the runner, model-based grading, and code-based grading.

Set two expectations now. First, scores are comparative instruments, not absolute truths. A 7.7 versus 8.7 gap between versions on the same dataset is meaningful. The 8.7 on its own, without context, isn't. Second, evaluation is a loop, not a gate you pass once. Your datasets grow as you discover failure modes, and every prompt or model change re-runs the pipeline.

A few mistakes to avoid:

- **Confusing a good demo with a good prompt.** One impressive output is marketing. A measured average over varied inputs is engineering.
- **Testing only inputs you invented while writing the prompt.** That's the blind spot evaluation exists to remove.
- **Adopting engineering techniques without measuring.** XML tags, examples, and role prompts usually help, but "usually" is what your eval is for.
- **Treating the first score as a verdict** instead of a baseline for iteration.
- **Skipping evaluation because the dataset is imperfect.** A small, imperfect dataset beats no dataset. Improve it as failures surface.

## Key takeaways

- Prompt engineering crafts prompts, and prompt evaluation measures them. You need both.
- Testing once, or a few times with corner-case patches, are traps that fail on real user inputs.
- An eval pipeline, with a dataset, runner, grader, and aggregate score, enables objective iteration and regression detection.
- Learning evaluation first lets you verify every later engineering technique instead of trusting it.

---

[Module index](../../README.md) · Previous: [Lesson 9: Structured data](../09-structured-data/README.md) · Next: [Lesson 11: A typical eval workflow](../11-a-typical-eval-workflow/README.md)
