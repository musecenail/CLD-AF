# Lesson 67: Workflows vs Agents

**Source:** [Workflows vs agents on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/workflows-vs-agents)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Define workflows and agents precisely and contrast their control structures.
- List the benefits and downsides of each approach.
- Apply the default recommendation — workflows where possible, agents only when required — to real design decisions, including hybrids.

When you build Al-powered applications, you'll repeatedly face an architectural choice: **workflow** or **agent**? Each approach has distinct advantages and trade-offs that suit it to different scenarios. This closing lesson distills the tension you have been seeing from both sides — the workflow patterns of the earlier lessons in this section and the agent principles of the two lessons just before this one.

## What Are Workflows?

A workflow is a predefined series of calls to CLD designed to solve a known problem or set of problems. You reach for one when you can picture the flow of steps ahead of time — when you know the exact sequence needed to complete the task.

Think of a workflow as breaking a big task down into much smaller, more specific sub-tasks. Each step focuses on a single area, which lets CLD work precisely at every stage. Parallelization, chaining, routing, and evaluator-optimizer are all workflow shapes: your code owns the control flow.

## What Are Agents?

With an agent, CLD gets a set of basic, combinable tools and a goal, and it formulates its own plan for using those tools to complete the task. You don't know exactly what tasks will be provided, so your system needs to be adaptive.

Agents combine tools in unexpected ways, handle novel situations, inspect their environment, and ask you for input when they need it. CLD owns the control flow; you own the goal, the tools, and the guardrails.

## Benefits of Workflows

- **Accuracy through focus.** CLD concentrates on one sub-task at a time, which generally gives you higher-quality results per step.
- **Evaluability.** Because you know each exact step, you can test and measure every one with the prompt-evaluation techniques from earlier in this course, and find exactly which step regressed.
- **Predictability.** Execution is reliable and repeatable, and your cost and latency are bounded by the design.
- **Fit for well-defined problems.** When your problem is specific and stable, a workflow is simply the right tool.

## Benefits of Agents

- **Flexible user experience.** Your users can ask for things in their own words, including things you never anticipated.
- **Flexible task completion.** Tools combine in unplanned ways, so one system covers a wide variety of tasks.
- **Novelty handling.** Situations you didn't anticipate during development can still be addressed, because the plan is formed at runtime.
- **Interactive clarification.** The agent can ask your users for additional input when a request is underspecified, instead of failing or guessing.

## Downsides of Workflows

- **Inflexibility.** A workflow solves the specific task types you built it for and nothing else; new request types need new flows from you.
- **Constrained experience.** You need to know the exact inputs to the flow, which pushes structure onto your user or the calling system.
- **Upfront design cost.** Someone — you — has to do the planning and decomposition work before anything runs.

## Downsides of Agents

- **Lower completion rates.** Compared with a workflow for the same well-defined task, an agent succeeds less often, because every self-chosen step is a chance to wander.
- **Harder instrumentation and evaluation.** You often don't know what sequence of steps the agent will execute, so testing means evaluating outcomes over many runs rather than asserting step behavior.
- **Unpredictability.** Behavior, latency, and cost vary from run to run, which complicates your capacity planning and your users' expectations.

## When to Use Each Approach

Your primary goal as an engineer is to solve problems reliably. Your users probably don't care that you built a fancy agent; they want a product that works consistently.

So follow the general recommendation:

> **Implement workflows where possible, and resort to agents only when they are truly required.**

Workflows give you the reliability and predictability most production applications need. Agents earn their place when your requirements genuinely can't be predetermined — unpredictable, varied user requests that demand creative problem-solving. Consider workflows when you have well-defined processes, and agents when you need to handle requests you can't enumerate in advance.

In practice, the strongest architectures you'll build are often hybrids, and you now have the vocabulary to design them deliberately:

- A **workflow with an agent step**: a fixed pipeline, but one stage — say, research — is delegated to an agent with search tools because its path can't be predetermined.
- An **agent inside workflow guardrails**: open-ended task handling, but with deterministic checks — validation, approval gates, budget caps — enforced by your code around the loop.
- **Routing between the two**: classify the request first; known types go to workflows, and everything else falls through to an agent.

Start from the workflow end. Add agent flexibility only at the points where unpredictability is real, and surround those points with environment inspection and combinable, abstract tools. That progression — from single calls, through tools and retrieval and MCP, to workflows and finally agents — is the arc of this entire course, and the judgment to choose the least autonomous architecture that solves your problem is its main lesson.

## Key takeaways

- Workflows: predefined steps, your code in control — accurate, testable, predictable, but inflexible and design-heavy.
- Agents: goal plus tools, CLD in control — flexible and novelty-tolerant, but less reliable, harder to evaluate, less predictable.
- Default to workflows; use agents only where the task truly cannot be predetermined.
- Hybrids — agent steps inside workflows, guardrails around agents, routing between them — are usually the production answer.

---

**Module complete.** You have finished Building with the CLD API: from a first API call through prompting, evaluation, tool use, RAG, CLD's advanced features, MCP, Anthropic's own agent products, and the workflow/agent architecture decision. Return to the [Module 3 index](../../README.md) to review any lesson.

**Previous:** [Lesson 66: Environment Inspection](../66-environment-inspection/README.md) · [Back to Module 3 index](../../README.md)
