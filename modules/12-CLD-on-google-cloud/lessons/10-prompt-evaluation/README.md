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

Section 1 gave you the mechanics of calling CLD. Writing a good prompt, though, is only the beginning. From here the course splits into the two skills that decide whether your application is actually good: prompt engineering and prompt evaluation.

This section teaches evaluation *before* engineering, deliberately. Techniques without measurement are superstition — you cannot tell a genuine improvement from a change that merely looks better on the one example you tried. Learn measurement first and every later technique gets a way to prove itself.

## Prompt Engineering vs Prompt Evaluation

Prompt engineering is your toolkit for writing and improving prompts: being clear and direct, being specific, structuring with XML tags, providing examples, multishot prompting, and the other approaches the next section explores. Think of it as the craft of making CLD understand exactly what you are asking for and how you want it to respond.

Prompt evaluation is measurement. It is automated testing that scores your prompt against many inputs, so you know with numbers whether it works and whether a change helped. Instead of guessing, evaluation lets you:

- **Test against expected answers** across a dataset, not a single hand-picked input.
- **Compare different versions** of the same prompt head-to-head on identical inputs, so "better" is a measured difference rather than a vibe.
- **Review outputs for errors** — which inputs fail, and how — instead of discovering failures from your users.

## The Three Paths After Writing a Prompt

Once you have drafted a prompt, you face three options for what to do next. Most developers pick one without noticing they chose.

**Option 1: Test the prompt once and decide it's good enough.** Your prompt produced a good answer on your test input, so it ships. The risk is obvious in hindsight: that one input was the friendliest possible case, and real users immediately supply inputs you never imagined — ambiguous, malformed, adversarial, or simply different in format. The prompt breaks in production, in front of users.

**Option 2: Test the prompt a few times and tweak it to handle a corner case or two.** This is better: you try several inputs, spot a failure or two, and patch the prompt to handle them. But your tweaks are fitted to the failures you happened to find, and each patch can quietly break a case that previously worked, with no regression test to notice. Users still find the unconsidered inputs; there are always more of them than your afternoon of testing covers.

**Option 3: Run the prompt through an evaluation pipeline, score it, and iterate based on objective data.** You build a dataset of representative inputs, score the outputs automatically, and iterate against the score. This costs more upfront — time to build the dataset and grading logic, plus API spend on every evaluation run — and returns something the other paths cannot: objective evidence about reliability across diverse inputs, and a safety net that catches regressions when you change the prompt, the model, or the parameters.

## Why Most Engineers Fall Into Testing Traps

Options 1 and 2 are traps every engineer falls into. It feels natural to write a prompt, test it a couple of times with your own inputs, and think "this looks good enough." Manual testing even feels productive: you see good output with your own eyes.

Three biases make that feeling misleading:

- **Your inputs are not your users' inputs.** You test with well-formed, on-topic examples because you know what the prompt is for. Users paste partial data, ask adjacent questions, use different terminology, and combine tasks. You simply cannot predict all the ways they will interact with your prompt.
- **Small samples hide failure rates.** A prompt that fails 15% of the time will often pass three manual tests in a row. You conclude it works; production concludes otherwise, at scale.
- **You grade generously.** Reading your own prompt's output, you unconsciously forgive format drift and partial answers that a parser — or a paying user — would reject.

What looks perfect in your limited testing can fail completely under real-world usage patterns. Systematic evaluation removes all three biases: a fixed dataset broader than your imagination, enough cases for failure rates to show, and grading criteria applied the same way to every output.

## The Value of Systematic Evaluation

Option 3 gives you measurable scores for how well your prompt handles a variety of inputs, instead of gut feelings or limited manual testing. The rest of this section builds the pipeline piece by piece, but the shape is worth seeing now:

1. **Dataset:** a set of test cases — inputs, ideally with expected outputs or grading criteria — covering typical, edge, and adversarial usage.
2. **Run:** execute the prompt against every case, with concurrency so it stays fast.
3. **Grade:** score each output, by code where the check is mechanical and by a model where judgment is required.
4. **Iterate:** change the prompt, re-run, and compare scores. Keep the change only if the number improves.

That loop lets you iterate confidently: make a change and immediately see whether it helped or hurt. It is the difference between guessing and knowing whether your improvements actually work, and the investment pays back the first time it stops a regression — then again at every prompt change, model upgrade, and parameter tweak, each of which becomes a decision with evidence instead of an argument.

Not every prompt needs a pipeline. A one-off personal script can live on option 1. The calculus changes when real users depend on the output, downstream code parses it, other people will edit the prompt over time, or failure is expensive, embarrassing, or silent. In those conditions — which is to say, in production — evaluation is not overhead. It is the difference between hoping your prompt works and knowing how well it works, which is what reliable, production-ready prompts require.

## Key takeaways

- Prompt engineering writes better prompts; prompt evaluation measures whether they work. Learn measurement first.
- Option 1 (test once) and option 2 (test a few, patch) both break on unconsidered user inputs; option 3 (evaluation pipeline) trades upfront cost for objective reliability.
- Manual testing overestimates quality because your inputs are friendlier than users', small samples hide failure rates, and self-grading is generous.
- Evaluation enables version comparison and regression detection — the prerequisites for confident iteration.
- The pipeline: dataset, run, grade, iterate against the score.

---

**Previous:** [Lesson 9: Structured data](../09-structured-data/README.md) · **Next:** [Lesson 11: A typical eval workflow](../11-a-typical-eval-workflow/README.md) · [Back to Module 12 index](../../README.md)
