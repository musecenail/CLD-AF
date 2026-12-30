# Lesson 66: Workflows vs Agents

> **Source:** [Workflows vs agents on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/workflows-vs-agents), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Compare workflows and agents on flexibility, reliability, testability, and user experience.
- State the default recommendation and the conditions that override it.
- Apply the choice to a new problem with a reliability-first mindset.

## The two architectures, side by side

This closing lesson consolidates the section into a decision. The patterns you have studied — parallelization, chaining, routing, evaluator-optimizer — are workflow shapes. The goal-plus-tools design, with abstract tools and environment inspection, is the agent shape. Choosing between them is the main architectural decision in CLD application design.

## Workflows

A workflow is a predefined series of calls to CLD that solves a known problem or family of problems — a recipe whose ingredients and steps you specify in advance. Its essence is decomposition: a big task broken into much smaller, specific subtasks, each with its own focused prompt.

**Benefits:**

- **Higher accuracy per step.** CLD concentrates on one subtask at a time, with instructions written for exactly that subtask.
- **Far easier evaluation and testing.** You know every step, so you can build datasets and graders per step, find the weak link, and improve it in isolation — the evaluation discipline from early in the course applies cleanly.
- **Predictable, reliable execution.** Cost, latency, and behavior vary within narrow bounds because the path is fixed.

**Downsides:**

- **Inflexibility.** A workflow solves the task types it was designed for and little else; new request shapes need new pipelines.
- **Constrained user experience.** The flow needs known inputs in known forms, so the product must funnel users into the shapes the workflow accepts.

## Agents

An agent receives basic, abstract tools and a goal, and formulates its own plan — combining tools creatively, adapting to what it observes, asking for missing input when needed.

**Benefits:**

- **Flexible user experience.** Users express goals in their own words rather than filling the workflow's slots.
- **Flexible task completion.** Tool combinations cover tasks nobody enumerated, including multi-step interactions that change shape mid-conversation.
- **Self-supplied inputs.** The agent can derive parameters from the query, fetch what it lacks, or ask the user — the warranty-expiry behavior from the agents-and-tools lesson.

**Downsides:**

- **Lower task-completion rate.** Improvised paths sometimes wander, loop, or fail where a fixed pipeline would have succeeded.
- **Harder instrumentation, testing, and evaluation.** You often do not know in advance what sequence of steps the agent will execute, so per-step datasets give way to end-to-end outcome evaluation, which is slower and noisier.
- **Variable cost and latency.** Step count is decided at runtime, so budgets need caps and monitoring rather than fixed arithmetic.

## Choosing: reliability first

The lesson's recommendation is deliberately unglamorous: **implement workflows where possible, and resort to agents only when truly required.** Agents are fascinating to build, but users do not reward architectural cleverness — they reward a product that works every time. Predictability and reliability are what most production applications need, and workflows supply both.

"Truly required" has a recognizable shape: the task space is open-ended, the path genuinely cannot be predetermined, or the input variety defeats enumeration. A coding assistant, a research aide, an operations copilot facing novel incidents — these earn their agents. A document pipeline, a classification-and-response system, a content generator with known categories — these are workflows, possibly with routing in front and chaining inside.

In practice the boundary is a spectrum, and hybrids are common: a workflow whose one step is a bounded agent; an agent whose tools include reliable workflow-backed capabilities; routing that sends known request types down workflows and reserves the agent for the long tail. The design skill is allocating control deliberately — model autonomy exactly where its flexibility pays, code control everywhere else — rather than picking a camp.

Whichever shape you choose, the section's supporting disciplines still apply: abstract, composable tools for agents; focused prompts and per-step evaluation for workflows; environment inspection and verification everywhere; and measurement before opinion, so the choice is revisited with data as your product and the models evolve.

## Module complete

That closes *CLD on Google Cloud*: accessing CLD through Vertex Al, prompt evaluation and engineering, tool use, retrieval-augmented generation, advanced features, MCP clients and servers, and finally agents and workflows. The through-line is the same on every platform — judgment in the model, guarantees in the code, and architecture chosen for reliability first.

## Key takeaways

- Workflows: predefined steps, higher per-step accuracy, easy evaluation, predictable execution; inflexible and UX-constraining.
- Agents: goal plus abstract tools, flexible experience and task coverage; lower completion rates and harder testing.
- Default to workflows; use agents when the path truly cannot be predetermined.
- Hybrids allocate control deliberately — autonomy where it pays, code where it does not.

## A practical decision checklist

When facing a new feature, ask: Can I enumerate the request types? If yes, routing plus workflows probably covers them. Can I picture the steps for each type? If yes, encode them. Where exactly does unpredictability live — in the inputs, the path, or the outputs? Confine autonomy to that spot rather than the whole system. What does failure cost, and can a human catch it? High cost and no reviewer argue for workflow control. Finally, can I evaluate it? If you cannot measure success, prefer the architecture whose steps you can test individually while you build that measurement.

---

[← Previous: Environment inspection](../65-environment-inspection/README.md) · [Module index](../../README.md)

*Module complete — this is the final lesson of CLD on Google Cloud.*
