# Lesson 10: Prompt Evaluation

> **Source:** [Prompt evaluation — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/prompt-evaluation)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Distinguish prompt engineering (writing better prompts) from prompt evaluation (measuring how well they work).
- Describe the three paths developers take after drafting a prompt, and the risk profile of each.
- Explain why informal manual testing systematically overestimates prompt quality.
- Articulate what an evaluation pipeline buys you and what it costs.

## Two disciplines, one loop

Section 1 gave you the mechanics of calling CLD. From here the course splits into the two skills that determine whether an application is actually good:

- **Prompt engineering** is the craft of writing prompts CLD can act on precisely — being clear and direct, being specific, structuring with XML tags, providing examples. It is the subject of the next section.
- **Prompt evaluation** is measurement: automated testing that scores a prompt against many inputs so you know, with numbers, whether it works and whether a change helped.

This section teaches evaluation *before* engineering, deliberately. Techniques without measurement are superstition: you cannot tell a genuine improvement from a change that merely looks better on the one example you tried. Evaluation first gives every later technique a way to prove itself.

What evaluation lets you do that eyeballing does not:

- **Test against expected answers** across a dataset, not a single hand-picked input.
- **Compare versions** of a prompt head-to-head on identical inputs, so "better" is a measured difference rather than a vibe.
- **Review outputs for error patterns** — which inputs fail, and how — instead of discovering failures from users.

## The three paths after drafting a prompt

Every developer, having written a prompt, chooses one of three paths, usually without noticing the choice:

**Path 1: Try it once, ship it.** The prompt produced a good answer on your test input, so it goes to production. The risk is obvious in hindsight: your one input was the friendliest possible case, and real users immediately supply inputs you never imagined — ambiguous, malformed, adversarial, or simply different in format. The prompt breaks in production, in front of users.

**Path 2: Try it a few times, patch the corner cases.** Better: you test several inputs, notice a failure or two, and tweak the prompt to handle them. But the tweaks are fitted to the failures you happened to find, and each patch can quietly break a case that previously worked — you have no regression test to notice. Users still find the unconsidered inputs; there are always more of them than your afternoon of testing covers.

**Path 3: Run an evaluation pipeline.** Build a dataset of representative inputs, score the prompt's outputs automatically, and iterate against the score. This costs more upfront — time to build the dataset and grading logic, plus API spend for every evaluation run — and returns something the other paths cannot: objective evidence about reliability across diverse inputs, and a safety net that catches regressions when you change the prompt, the model, or the parameters.

## Why smart engineers fall into paths 1 and 2

The traps are not a competence problem; they are the path of least resistance, and everyone takes them sometimes. Manual testing feels productive: you see good output with your own eyes. Three biases make it misleading:

- **Your inputs are not your users' inputs.** You test with well-formed, on-topic examples because you know what the prompt is for. Users paste partial data, ask adjacent questions, use different terminology, and combine tasks.
- **Small samples hide failure rates.** A prompt that fails 15% of the time will often pass three manual tests in a row. You conclude it works; production concludes otherwise, at scale.
- **You grade generously.** Reading your own prompt's output, you unconsciously forgive format drift and partial answers that a parser — or a paying user — would reject.

Systematic evaluation removes all three: a fixed dataset broader than your imagination, enough cases for failure rates to show, and grading criteria applied the same way to every output.

## What the pipeline looks like

The rest of this section builds the pipeline piece by piece, but the shape is worth seeing now:

1. **Dataset:** a set of test cases — inputs, ideally with expected outputs or grading criteria — covering typical, edge, and adversarial usage.
2. **Run:** execute the prompt against every case (with concurrency, so it is fast).
3. **Grade:** score each output, by code where the check is mechanical and by a model where judgment is required.
4. **Iterate:** change the prompt, re-run, and compare scores. Keep the change only if the number improves.

The investment pays back the first time it stops a regression, and every time thereafter: prompt changes, model upgrades, and parameter tuning all become decisions with evidence instead of arguments.

## When is evaluation worth it?

Not every prompt needs a pipeline. A one-off personal script can live on path 1. The calculus changes when any of these hold: real users depend on the output; downstream code parses it; the prompt will be edited over time by people who did not write it; or failure is expensive, embarrassing, or silent. In those conditions — which is to say, in production — evaluation is not overhead. It is the difference between hoping a prompt works and knowing how well it works.

## Key takeaways

- Prompt engineering writes better prompts; prompt evaluation measures whether they work. Learn measurement first.
- Path 1 (test once) and path 2 (test a few, patch) both break on unconsidered user inputs; path 3 (evaluation pipeline) trades upfront cost for objective reliability.
- Manual testing overestimates quality because your inputs are friendlier than users', small samples hide failure rates, and self-grading is generous.
- Evaluation enables version comparison and regression detection — the prerequisites for confident iteration.
- The pipeline: dataset → run → grade → iterate against the score.

---

**Previous:** [Lesson 9: Structured data](../09-structured-data/README.md) · **Next:** [Lesson 11: A typical eval workflow](../11-a-typical-eval-workflow/README.md) · [Back to Module 12 index](../../README.md)
