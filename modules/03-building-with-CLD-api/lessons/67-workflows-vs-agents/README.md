# Lesson 67: Workflows vs Agents

**Source:** [Workflows vs agents on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/workflows-vs-agents)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Define workflows and agents precisely and contrast their control structures.
- List the benefits and downsides of each approach.
- Apply the default recommendation — workflows where possible, agents only when required — to real design decisions, including hybrids.

## The choice

Building Al-powered applications repeatedly forces an architectural decision: **workflow** or **agent**? This closing lesson of the course distills the trade-off you have been seeing from both sides — the workflow patterns of Lessons 61–64 and the agent principles of Lessons 65–66.

## What workflows are

A workflow is a predefined series of calls to CLD designed to solve a known problem or set of problems. You use one when you can picture the flow of steps ahead of time — when the exact sequence needed to complete the task is knowable in advance. Structurally, a workflow breaks a big task into much smaller, more specific sub-tasks, each focused on a single area, which lets CLD work precisely at every step. Parallelization, chaining, routing, and evaluator-optimizer are all workflow shapes: your code owns the control flow.

## What agents are

With an agent, CLD receives a set of basic, combinable tools and a goal, and formulates its own plan for using those tools to complete the task. You do not know exactly what tasks will be provided, so the system must be adaptive. Agents combine tools in unexpected ways, handle novel situations, inspect their environment, and ask the user for input when they need it. CLD owns the control flow; you own the goal, the tools, and the guardrails.

## Benefits of workflows

- **Accuracy through focus.** CLD concentrates on one sub-task at a time, which generally produces higher-quality results per step.
- **Evaluability.** Because every step is known, each can be tested and measured with the prompt-evaluation techniques from earlier in this course. You can find exactly which step regressed.
- **Predictability.** Execution is reliable and repeatable; cost and latency are bounded by the design.
- **Fit for well-defined problems.** When the problem is specific and stable, a workflow is simply the right tool.

## Benefits of agents

- **Flexible user experience.** Users can ask for things in their own words, including things you never anticipated.
- **Flexible task completion.** Tools combine in unplanned ways to cover a wide variety of tasks from one system.
- **Novelty handling.** Situations not anticipated during development can still be addressed, because the plan is formed at runtime.
- **Interactive clarification.** The agent can ask users for additional input when a request is underspecified, instead of failing or guessing.

## Downsides of workflows

- **Inflexibility.** A workflow solves the specific task types it was built for and nothing else; new request types need new flows.
- **Constrained experience.** You must know the exact inputs to the flow, which pushes structure onto the user or the calling system.
- **Upfront design cost.** Someone has to do the planning and decomposition work before anything runs.

## Downsides of agents

- **Lower completion rates.** Compared with a workflow for the same well-defined task, an agent succeeds less often — every self-chosen step is a chance to wander.
- **Harder instrumentation and evaluation.** You often do not know what sequence of steps the agent will execute, so testing means evaluating outcomes over many runs rather than asserting step behavior.
- **Unpredictability.** Behavior, latency, and cost vary run to run, which complicates capacity planning and user expectations.

## When to use each

Your primary goal as an engineer is to solve problems reliably. Users do not care that you built a fancy agent; they want a product that works consistently. Hence the course's general recommendation:

> **Implement workflows where possible, and resort to agents only when they are truly required.**

Workflows provide the reliability and predictability most production applications need. Agents earn their place when requirements genuinely cannot be predetermined — unpredictable, varied user requests that demand creative problem-solving.

In practice, the strongest architectures are often hybrids, and you now have the vocabulary to design them deliberately:

- A **workflow with an agent step**: fixed pipeline, but one stage (say, research) is delegated to an agent with search tools because its path cannot be predetermined.
- An **agent inside workflow guardrails**: open-ended task handling, but deterministic checks — validation, approval gates, budget caps — enforced by code around the loop.
- **Routing between the two**: classify the request (Lesson 64); known types go to workflows, everything else falls through to an agent.

Start from the workflow end. Add agent flexibility only at the points where unpredictability is real, and surround those points with environment inspection (Lesson 66) and combinable, abstract tools (Lesson 65). That progression — from single calls, through tools and retrieval and MCP, to workflows and finally agents — is the arc of this entire course, and the judgment to choose the least autonomous architecture that solves the problem is its main lesson.

## Key takeaways

- Workflows: predefined steps, your code in control — accurate, testable, predictable, but inflexible and design-heavy.
- Agents: goal plus tools, CLD in control — flexible and novelty-tolerant, but less reliable, harder to evaluate, less predictable.
- Default to workflows; use agents only where the task truly cannot be predetermined.
- Hybrids — agent steps inside workflows, guardrails around agents, routing between them — are usually the production answer.

---

**Module complete.** You have finished Building with the CLD API: from a first API call through prompting, evaluation, tool use, RAG, CLD's advanced features, MCP, Anthropic's own agent products, and the workflow/agent architecture decision. Return to the [Module 3 index](../../README.md) to review any lesson.

**Previous:** [Lesson 66: Environment Inspection](../66-environment-inspection/README.md) · [Back to Module 3 index](../../README.md)
