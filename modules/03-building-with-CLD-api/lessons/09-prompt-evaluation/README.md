# Prompt evaluation

> **Source:** [Prompt evaluation on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/prompt-evaluation) — Building with the CLD API, Section 2: Prompt evaluation.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- The distinction between prompt engineering (writing better prompts) and prompt evaluation (measuring whether they work)
- The three paths developers take after drafting a prompt, and why the first two are traps
- Why production inputs break prompts that looked solid in casual testing
- The evaluation-first approach and what it buys you

Writing a good prompt is only where your work starts. If you want to build reliable Al applications with CLD, you need two distinct skills: prompt engineering, which gives you techniques for writing better prompts, and prompt evaluation, which helps you measure how well those prompts actually work.

Keep the two separate in your mind. Confusing them — assuming a well-written prompt is automatically a proven one — is behind a great many production failures.

## Prompt Engineering vs Prompt Evaluation

Prompt engineering is your toolkit for crafting effective prompts. It includes techniques like:

- Multishot prompting — showing CLD examples of what you want
- Structuring with XML tags
- Being clear and specific, assigning roles through system prompts, and the many other best practices this course teaches

These techniques help CLD understand exactly what you are asking for and how you want it to respond. Prompt engineering answers your question: "How do I ask well?"

Prompt evaluation takes a different approach. Instead of asking how you write the prompt, it measures how effective the prompt is, through automated testing. With an evaluation setup, you can:

- Test against expected answers
- Compare different versions of the same prompt
- Review outputs for errors, systematically rather than anecdotally

Think of it the way engineering treats any component: run the prompt against many test cases through an automated pipeline, score what comes back, and compare versions. Evaluation answers a different question: "How well does this actually work — and is the new version better than the old one?"

You need both. Engineering without evaluation is guesswork with good taste; evaluation without engineering is measurement with no way to improve. That is also why this course teaches evaluation before the prompt-engineering techniques: when you learn each technique later, you will be able to verify what it does instead of taking it on faith.

## Three Paths After Writing a Prompt

Once you have drafted a prompt, you face three options for what to do next. Every developer hits this same fork.

**Option 1:** Test the prompt once and decide it is good enough. This is your fastest path and your riskiest. One successful sample tells you almost nothing about the inputs real users will supply, so your prompt carries a significant risk of breaking in production on the first unexpected case.

**Option 2:** Test the prompt a few times and tweak it to handle a corner case or two. That is better than option 1 — but the corner cases you imagine are a biased sample. Your users will provide very unexpected inputs, in phrasings you would never choose, and your prompt's robustness beyond your handful of tests stays unknown.

**Option 3:** Run the prompt through an evaluation pipeline to score it, then iterate on the prompt based on objective metrics. This approach requires more work and more cost up front — a dataset, automated scoring, API spend on every run. In exchange, it gives you much more confidence in your prompt's reliability.

## Why Most Engineers Fall Into Testing Traps

Options 1 and 2 are common traps that all engineers fall into, the instructor included — so do not read them as a sign of laziness. It is natural to write a prompt for a serious application and not test it thoroughly enough. You tend to underestimate how many edge cases your real users will encounter.

Several forces push you that way. A prompt that produces a beautiful answer once *feels* proven; the fluency of the output masquerades as evidence. Imagining edge cases is genuinely hard, because your mental model of the input space is anchored on the examples you designed for. And evaluation infrastructure has a real setup cost that is easy to defer when a demo is due.

The reality waiting for you in production is less forgiving. Your users will interact with your prompt in ways you never anticipated: malformed text pasted in, requests outside the intended scope, other languages, contradictory instructions. They explore the input space far more thoroughly than your test session did. What seemed solid during your limited testing can quickly break down under that variety — and the failures reach you as user complaints, the most expensive feedback channel there is.

There is a second, quieter failure mode to watch for: regression. Without a scored baseline, every prompt "improvement" you make is a coin flip. You fix the case in front of you and silently break three others. Evaluation turns that gamble into a checkable claim.

## The Evaluation-First Approach

Option 3 is a more systematic way to develop prompts. You run your prompt through an evaluation pipeline and get objective metrics on its performance across a broader range of test cases. That data-driven loop lets you:

- Identify weaknesses before they become production issues, because your dataset deliberately includes hard and adversarial cases
- Compare different prompt versions objectively, instead of arguing about which wording feels better
- Iterate with confidence, keeping each change only when the measured improvement is real
- Build more reliable Al applications, because reliability was tested rather than assumed

Yes, the approach asks for more upfront investment in time and testing infrastructure. It pays you back in the reliability and robustness of your final application: you catch problems during development, when they are cheap, rather than after your users encounter them, when they are incidents.

The rest of this section builds the machinery piece by piece — a typical workflow, generating test datasets, running the eval, and grading with models and with code — so that "evaluate the prompt" becomes a concrete pipeline you own, not a slogan.

One last note on proportionality: scale your evaluation effort to the stakes. A throwaway script summarizing your own notes does not need a hundred-case dataset. A customer-facing feature, or a pipeline feeding decisions where wrong output is costly or embarrassing, does. Your skill is recognizing which situation you are in before production tells you.

## Key takeaways

- Prompt engineering writes better prompts; prompt evaluation measures whether they work. Reliable applications need both.
- Testing once, or a few times with corner-case patches, are traps: real users supply inputs you never imagined.
- An evaluation pipeline scores a prompt across many cases, enabling objective version comparison and confident iteration.
- Without a measured baseline, prompt changes risk silent regressions.
- Catch problems in development, where they are cheap — and scale evaluation effort to the stakes.

---

Previous: [Structured data](../08-structured-data/README.md) · [Back to module index](../../README.md) · Next: [A typical eval workflow](../10-a-typical-eval-workflow/README.md)
