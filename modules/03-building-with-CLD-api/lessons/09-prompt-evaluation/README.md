# Prompt evaluation

> **Source:** [Prompt evaluation on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/prompt-evaluation) — Building with the CLD API, Section 2: Prompt evaluation.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- The distinction between prompt engineering (writing better prompts) and prompt evaluation (measuring whether they work)
- The three paths developers take after drafting a prompt, and why the first two are traps
- Why production inputs break prompts that looked solid in casual testing
- The evaluation-first approach and what it buys you

## Two different skills

Building reliable applications on CLD requires two complementary disciplines, and confusing them is the root of many production failures.

**Prompt engineering** is the craft of writing prompts that elicit good behavior: giving examples (multishot prompting), structuring input with XML tags, being clear and specific, assigning roles through system prompts, and the other techniques this course teaches. It answers the question "how do I ask well?"

**Prompt evaluation** is measurement. It treats a prompt the way engineering treats any component: run it against many test cases through an automated pipeline, score the outputs, compare versions against expected answers, and review failures systematically. It answers the question "how well does this actually work, and is the new version better than the old one?"

Engineering without evaluation is guesswork with good taste. Evaluation without engineering is measurement with no way to improve. The course order is deliberate: this section teaches evaluation *before* the prompt-engineering techniques, so that when you learn each technique you can verify what it does instead of taking it on faith.

## Three paths after drafting a prompt

Every developer, having written a prompt that seems to work, faces the same fork:

**Option 1: test once, ship it.** Run the prompt a single time, see a good answer, and declare it done. This is the fastest path and the riskiest: one successful sample says almost nothing about the distribution of inputs real users will supply, and the prompt is likely to break in production on the first unexpected case.

**Option 2: test a few times, patch the corner cases.** Try several inputs, notice a failure or two, tweak the prompt to handle them, and ship. Better — but the corner cases *you* imagine are a biased sample. Users will produce inputs you never considered, in phrasings you would never choose, and the prompt's robustness beyond your handful of tests remains unknown.

**Option 3: evaluate, then iterate on metrics.** Run the prompt through an evaluation pipeline: a dataset of test cases, automated scoring, and an aggregate score. Then improve the prompt and re-measure, keeping changes that move the number. This costs more time, infrastructure, and API spend up front, and in exchange gives justified confidence in the prompt's reliability.

## Why the traps are so easy to fall into

Options 1 and 2 are not signs of laziness; they are the default behavior of nearly every engineer, including experienced ones. Several forces push that way. A prompt that produces a beautiful answer once *feels* proven — the fluency of the output masquerades as evidence. Imagining edge cases is genuinely hard: your mental model of the input space is anchored on the examples you designed for. And evaluation infrastructure has a real setup cost that is easy to defer when a demo is due.

The countervailing reality is that production input variety is brutal. Users paste malformed text, ask for things outside the intended scope, write in other languages, include contradictory instructions, and generally explore the space far more thoroughly than any developer's test session. A prompt tuned on five friendly examples meets that variety unprepared, and failures surface as user complaints rather than test reports — the most expensive possible feedback channel.

There is a second, quieter failure mode: regression. Without a scored baseline, every prompt "improvement" is a coin flip. You fix the case in front of you and silently break three others. Evaluation converts that gamble into a checkable claim.

## The evaluation-first approach

Option 3 systematizes what good engineers do informally. A prompt goes through a pipeline — dataset, generation, grading, score — and development becomes a loop driven by objective metrics across a broad range of cases. Concretely, it lets you:

- **Find weaknesses before users do**, because the dataset deliberately includes hard and adversarial cases.
- **Compare prompt versions objectively**, replacing arguments about which wording "feels better" with scores.
- **Iterate with confidence**, since each change is kept or reverted based on measured improvement rather than hope.
- **Ship more reliable applications**, because reliability was tested rather than assumed.

The investment is real: building datasets, writing graders, and paying for evaluation runs. The return is that problems are caught during development, when they are cheap, instead of after launch, when they are incidents. The rest of this section builds the machinery piece by piece — a typical workflow, generating test datasets, running the eval, and grading with models and with code — so that by the end, "evaluate the prompt" is a concrete pipeline you own, not a slogan.

A note on proportionality: evaluation effort should scale with stakes. A throwaway script summarizing your own notes does not need a hundred-case dataset. A customer-facing feature, a data pipeline feeding decisions, or anything where wrong output is costly or embarrassing does. The skill is recognizing which situation you are in before production tells you.

## Key takeaways

- Prompt engineering writes better prompts; prompt evaluation measures whether they work. Reliable applications need both.
- Testing once, or a few times with corner-case patches, are traps: real users supply inputs you never imagined.
- An evaluation pipeline scores a prompt across many cases, enabling objective version comparison and confident iteration.
- Without a measured baseline, prompt changes risk silent regressions.
- Catch problems in development, where they are cheap — and scale evaluation effort to the stakes.

---

Previous: [Structured data](../08-structured-data/README.md) · [Back to module index](../../README.md) · Next: [A typical eval workflow](../10-a-typical-eval-workflow/README.md)
