# Lesson 63: Chaining Workflows

**Source:** [Chaining workflows on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/chaining-workflows)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Define chaining: sequential, focused sub-tasks that build on each other.
- Explain why chaining beats one big prompt, including the long-prompt constraint problem.
- Apply the generate-then-revise chain to constraint-heavy writing.
- Recognize when a task should be chained rather than parallelized or prompted once.

## What chaining is

A chaining workflow breaks a large, complex task into smaller **sequential** sub-tasks. Instead of asking CLD to do everything at once, you split the work into focused steps where each step's output becomes the next step's input. It sounds obvious — and it is one of the most useful patterns in this course, especially for complex tasks and long prompts that CLD handles inconsistently in a single pass.

Consider a social media marketing tool that creates and posts short videos automatically. As one massive prompt, it is hopeless. As a chain, each step is tractable:

1. Find related trending topics.
2. Select the most interesting topic (CLD).
3. Research the topic (CLD).
4. Write a short-form video script (CLD).
5. Generate the video with an Al avatar and text-to-speech.
6. Post the video to social media.

Notice that not every step is an LLM call. Steps 1, 5, and 6 are ordinary software — APIs, media generation, posting. Chaining gives you natural seams to insert **non-LLM processing between model calls**: validation, formatting, database writes, human approval, anything deterministic. That interleaving is a large part of the pattern's value in real systems.

## Why not one big prompt?

Focus. Given one specific task, CLD concentrates on doing that task well instead of juggling many requirements at once. The advantages compound:

- Large tasks split into smaller, non-parallelizable sub-tasks, each individually promptable and testable.
- Deterministic processing can run between steps — check the output, transform it, reject it and retry — before it contaminates downstream steps.
- CLD stays focused on one aspect of the overall task at a time, which is where its reliability is highest.

The contrast with the previous lesson is the dependency structure. Parallelization splits work that is *independent*. Chaining splits work that is *dependent* — each step needs the previous result. Most real pipelines are chains with occasional parallel fan-outs inside a step.

## The long prompt problem

Chaining earns its keep most visibly with constraint-heavy generation. Suppose you ask CLD for a technical article with rules: never mention it was written by an Al, no emojis, no clichéd or overly casual language, professional technical tone throughout. The constraints are stated clearly — and the result may still violate several of them, arriving decorated with emojis and cheerfully introducing itself as your friendly Al assistant.

This is not disobedience; it is attention economics. In one pass, CLD is simultaneously planning content, writing prose, and policing a list of negative constraints. Something gets dropped, and it is usually a constraint, because violating one does not derail the text the way losing the topic would.

## The chaining solution: generate, then revise

Split creation from compliance:

**Step 1 — Generate.** Send the initial prompt and accept an imperfect draft. CLD focuses on producing the article; some constraints may slip.

**Step 2 — Revise.** Make a follow-up request whose *only* job is fixing violations. Hand CLD the draft with targeted revision instructions, for example:

```text
Revise the article below, changing nothing else:
1. Remove any place where the text identifies the author as an Al.
2. Find and remove every emoji.
3. Replace casual or clichéd phrasing with language a technical
   writer would use.

<article>
...
</article>
```

This works because the revision call has one job and the full text in front of it. Checking existing text against a list is a much easier task than generating text that satisfies the list, so compliance jumps. The same generate-then-check shape generalizes: draft then fact-check, extract then validate against schema, translate then review for terminology. It is also a close cousin of the evaluator-optimizer loop from Lesson 61 — chaining is the fixed two-step version; evaluator-optimizer adds the loop until the grader accepts.

A minimal implementation sketch:

```python
def write_article(subject: str) -> str:
    draft = ask(f"Write a technical article about {subject}. "
                "Professional tone, no emojis, never mention Al authorship.")
    # deterministic check between steps: cheap and certain
    if "🤖" in draft or "as an Al" in draft.lower():
        draft = ask(f"Revise this article: remove emojis and any "
                    f"mention of Al authorship.\n\n{draft}")
    return draft
```

Note the hybrid: code checks what code can check exactly, and the model handles the judgment calls. Inserting that kind of gate between chain steps is often worth more than another prompt refinement.

## When to use chaining

Reach for it when:

- The task has multiple requirements that interact or compete for attention.
- CLD consistently ignores some constraints in a long prompt.
- Outputs need processing or validation between steps.
- You want each interaction focused, debuggable, and individually improvable.

The costs are latency (steps run in sequence) and more calls to manage. Pay them when a single prompt's failure rate is the alternative — re-rolling a bad mega-prompt is rarely cheaper than a chain that succeeds the first time.

## Key takeaways

- Chaining = sequential focused sub-tasks, each building on the last, with room for deterministic processing between steps.
- It beats one big prompt through focus, especially when many constraints compete — the long prompt problem.
- Generate-then-revise is the canonical fix for constraint violations: creation and compliance are separate calls.
- Independent sub-tasks parallelize; dependent sub-tasks chain.

---

**Previous:** [Lesson 62: Parallelization Workflows](../62-parallelization-workflows/README.md) · **Next:** [Lesson 64: Routing Workflows](../64-routing-workflows/README.md) · [Back to Module 3 index](../../README.md)
