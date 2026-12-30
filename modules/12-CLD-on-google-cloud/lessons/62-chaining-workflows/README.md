# Lesson 62: Chaining Workflows

> **Source:** [Chaining workflows on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/chaining-workflows), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Define chaining and distinguish it from parallelization.
- Decompose a multi-step product flow into a chain mixing model and non-model steps.
- Use a generate-then-revise chain to fix persistent constraint violations.
- Recognize when chaining is the right pattern.

Chaining can look too simple to be worth naming. In practice, you will reach for it again and again — especially when a job is complicated, or CLD keeps missing one of your rules. Instead of pushing harder on a single prompt, split the work up and let each request do one thing well.

## What is Chaining?

You take one big job and cut it into smaller pieces. Then you run those pieces in order.

That order matters. This is not parallelization, where independent pieces can run at the same time. In a chain, a later step needs what an earlier step produced, so it has to wait.

Picture a tool you are building to make short videos and post them for you. You could hand CLD one enormous instruction and hope. Or you could chain the work:

- Look up what topics are trending right now.
- Pick the topic with the most promise — a good job for CLD.
- Research that topic — CLD again, with tools if you give it any.
- Draft the script for a short video — CLD, focused only on the script.
- Turn the script into a video with an avatar and a text-to-speech service.
- Publish the finished video.

Notice how only some steps involve the model. Fetching trends, rendering, and posting are ordinary code and external services, sitting comfortably between CLD calls.

That gives you three things a single prompt cannot: dependent steps stay in sequence (no script until a topic exists), you get room for your own processing in between, and each CLD call has a narrow brief — picking a topic need not also explain scriptwriting.

Keep each step to one job; if you need "and" to describe it, consider splitting it. Make handoffs clean too: structured data where you can, clearly delimited text where you cannot.

## The Real-World Problem Chaining Solves

Here is where chaining earns its keep: prompts full of rules that CLD mostly follows, but not reliably.

Say you use CLD to draft technical articles. The first drafts are close, but something is off: it refers to itself as an Al, adds emojis, and sounds like marketing copy instead of engineering writing.

So you add rules — no self-reference, no emojis, no hype — then a few more for the new problems you spot. Before long, your prompt is a long list of things not to do. And still, now and then, a draft slips.

Do not read that as CLD being unable to follow instructions. Read it as a focus problem. In one pass, CLD has to research, organize, and write well while also policing a dozen prohibitions. Attention spent on the content is attention taken away from compliance, and "do not do X" is easy to violate while you are busy generating fluent text.

Adding yet another prohibition rarely fixes that. Splitting the work does.

## The Chaining Solution

Use two requests instead of one.

First, send your original prompt, rules and all, and accept that the draft you get back may be imperfect. You are not trying to get perfection here. You are trying to get a draft worth fixing.

Second, send that draft back with a short, specific revision brief. Write it in your own words, along these lines:

```text
Here is a draft article. Rewrite it, making only these fixes:
1. Delete any sentence where the writer presents itself as an Al.
2. Strip out every emoji.
3. Replace hype-driven phrasing with the plain register
   of a professional technical writer.

Draft:
<article>...</article>
```

Why does this work so much better? Because the second call has nothing else to do. CLD is no longer composing and complying at the same time. It is checking a finished text against a short checklist and repairing what fails. That is a much easier job to do reliably.

Once you see the shape, you will see it everywhere. Generate, then fact-check. Draft, then compress. Write, then localize. Produce code, then review it for one particular class of bug. Each extra pass should have exactly one clear job, stated plainly.

You can also put your own code between the steps. Before you spend a revision call, check what code can check for free: Is the output the right length? Does it contain a banned term? Does the JSON match your schema? If a check fails, pass the specific failures into the revision prompt. Save model calls for the parts that need judgment, and let deterministic checks handle the rest. That also catches problems early, before later steps build on bad output.

A chain is also not the same as chatting in one conversation, even though the revision step looks similar. Every step is a fresh request you designed, and intermediate results pass through your code, where you can inspect, transform, log, or discard them. That control is the point — and it lets each step use a different model, temperature, or tool set. Build chains as pipelines in code, not transcripts you hope stay on track.

## When to Use Chaining

Reach for a chain when:

- The task is complex and carries a lot of constraints.
- CLD follows your requirements most of the time, but not every time.
- You want to process, check, or transform the output between stages.
- Different parts of the job need different prompts, tools, or even models.

Yes, chaining costs you extra calls, and because the steps run in sequence, the latency adds up. So do not split for the sake of splitting. Merge steps that gain nothing from being separate, and keep each step testable on its own, with fixed inputs, so you can evaluate the script-writing step without running the whole pipeline.

But weigh that cost against what you get. A few focused calls usually beat one overloaded prompt on reliability by far more than they cost. That is why experienced builders use this pattern constantly.

## Key takeaways

- Chaining sequences focused subtasks where each output feeds the next; non-LLM steps slot between model steps.
- It solves persistent constraint violations via generate-then-revise: the second pass spends all its attention on compliance.
- Insert deterministic checks between steps and only spend model calls where judgment is needed.
- One job per step, explicit handoffs, independently testable stages.

---

[← Previous: Parallelization workflows](../61-parallelization-workflows/README.md) · [Module index](../../README.md) · [Next: Routing workflows →](../63-routing-workflows/README.md)
