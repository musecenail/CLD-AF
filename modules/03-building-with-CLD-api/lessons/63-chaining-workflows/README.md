# Lesson 63: Chaining Workflows

**Source:** [Chaining workflows on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/chaining-workflows)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Define chaining: sequential, focused sub-tasks that build on each other.
- Explain why chaining beats one big prompt, including the long-prompt constraint problem.
- Apply the generate-then-revise chain to constraint-heavy writing.
- Recognize when a task should be chained rather than parallelized or prompted once.

Chaining can look almost too obvious to bother naming, yet you'll reach for it constantly — especially for complex jobs, or long prompts CLD handles inconsistently.

## What is Workflow Chaining?

You take a large task and cut it into smaller steps that run one after another. Rather than asking CLD to handle the whole thing in a single pass, you give it one focused piece at a time, and each step builds on what came before it.

Picture a tool you are building to create short social videos and post them for you. One enormous prompt covering the whole pipeline would be hopeless. Split it up and every step becomes manageable:

- Find trending topics related to your niche
- Pick the most interesting one (CLD)
- Research that topic (CLD)
- Draft a short-form video script (CLD)
- Produce the video with an Al avatar and text-to-speech
- Publish it to social media

Notice that you are not calling the model at every step. Finding trends, rendering media, and posting are ordinary software work. That is part of what makes chaining so practical in real systems: between model calls you have natural places to slot in validation, formatting, database writes, or a human approval check — anything deterministic that you would rather not leave to the model.

## Why Chain Instead of One Big Prompt?

You might ask why you shouldn't simply merge the CLD steps into a single request. The answer is focus. Hand CLD one job and it can concentrate on that job; hand it five at once and it has to divide its attention among competing requirements.

Chaining buys you a few things at once:

- You break a large task into smaller sub-tasks that cannot be parallelized because each depends on the last
- You can run non-LLM processing between steps — check an output, transform it, or reject it and retry before it poisons everything downstream
- CLD stays focused on one aspect of the task at a time, which is where you get its most reliable work

Keep the contrast with parallelization in mind as you design. You parallelize work that is *independent*; you chain work that is *dependent*. Most real pipelines you build will be chains, with an occasional parallel fan-out tucked inside one step.

## The Long Prompt Problem

You'll see the value of chaining most clearly when you ask for writing under a pile of constraints. Say you want a technical article and you spell out the rules: never reveal that an Al wrote it, use no emojis, avoid clichéd or overly casual phrasing, and keep a professional technical tone throughout.

Even with every rule stated plainly, you may get back a draft that breaks several of them — emojis sprinkled through it, a cheerful introduction of itself as your friendly Al assistant, a tone that is anything but technical.

This isn't disobedience on CLD's part. In a single pass it is planning content, writing prose, and policing a list of negative constraints all at once, and something gets dropped. It is usually a constraint, because breaking one doesn't derail the text the way losing the topic would.

## The Chaining Solution

Instead of fighting that one massive prompt, split the work into two steps and let each step do one thing well.

**Step 1:** Send your original request and accept that the draft may come back imperfect. CLD concentrates on producing the article, and a few constraints may slip.

**Step 2:** Send a follow-up whose only job is to fix the violations. Give CLD the draft it just wrote, along with targeted revision instructions of your own, for example:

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

This works because checking finished text against a list is a far easier job than generating text that satisfies the list in the first place. In the revision call, CLD can devote itself entirely to compliance instead of balancing creation against your rules, so compliance jumps.

You'll find the same generate-then-check shape useful well beyond articles: draft then fact-check, extract then validate against a schema, translate then review the terminology. It is also a close cousin of the evaluator-optimizer loop you met earlier — chaining is the fixed two-step version, while evaluator-optimizer keeps looping until a grader accepts the result.

A small sketch of how you might wire it up:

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

Notice the hybrid approach: let your code check what code can check exactly, and let CLD handle the judgment calls. A gate like that between chain steps is often worth more than another round of prompt refinement.

## When to Use Chaining

Reach for a chain when:

- Your task carries multiple requirements that interact or compete for attention
- CLD keeps ignoring some of your constraints in a long prompt
- You need to process or validate outputs between steps
- You want each interaction focused, debuggable, and easy to improve on its own

You do pay for it in latency, since the steps run in sequence, and in extra calls to manage. Pay that price when the alternative is a single prompt that fails often — re-rolling a bad mega-prompt is rarely cheaper than a chain that succeeds the first time. The skill is recognizing when a task has grown complex enough to deserve being broken into focused, sequential steps.

## Key takeaways

- Chaining = sequential focused sub-tasks, each building on the last, with room for deterministic processing between steps.
- It beats one big prompt through focus, especially when many constraints compete — the long prompt problem.
- Generate-then-revise is the canonical fix for constraint violations: creation and compliance are separate calls.
- Independent sub-tasks parallelize; dependent sub-tasks chain.

---

**Previous:** [Lesson 62: Parallelization Workflows](../62-parallelization-workflows/README.md) · **Next:** [Lesson 64: Routing Workflows](../64-routing-workflows/README.md) · [Back to Module 3 index](../../README.md)
