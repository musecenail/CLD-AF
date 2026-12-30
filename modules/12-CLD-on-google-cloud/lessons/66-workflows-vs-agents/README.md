# Lesson 66: Workflows vs Agents

> **Source:** [Workflows vs agents on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/workflows-vs-agents), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Compare workflows and agents on flexibility, reliability, testability, and user experience.
- State the default recommendation and the conditions that override it.
- Apply the choice to a new problem with a reliability-first mindset.

When you build an Al-powered application, one architectural choice sits above the rest: workflow or agent?

You have now seen both. Parallelization, chaining, routing, and evaluator-optimizer are workflow shapes. A goal plus abstract tools, with environment inspection to close the loop, is the agent shape. Each has real strengths, and each charges you for them somewhere else. This lesson puts them side by side so you can choose deliberately.

## Workflows

A workflow is a series of calls to CLD that you define in advance to solve a known problem, or a known family of problems.

Think of it as a recipe. You know the ingredients, and you know the steps, before you start cooking.

Reach for a workflow when you can picture the flow ahead of time. The core move is decomposition: take a big task and break it into much smaller, more specific subtasks, each with a prompt written for that subtask alone.

### Benefits of Workflows

- **Higher accuracy on each step.** CLD concentrates on one subtask at a time, with instructions written for exactly that subtask.
- **Far easier evaluation and testing.** You know every step, so you can build datasets and graders step by step, find the weak link, and improve it in isolation. The evaluation discipline from early in this course applies cleanly here.
- **Predictable, reliable execution.** Cost, latency, and behavior vary within narrow bounds, because the path is fixed.

### Downsides of Workflows

- **Inflexibility.** A workflow handles the task types it was designed for and little else. A new kind of request means a new pipeline.
- **A more constrained user experience.** The flow needs known inputs in known forms, so your product has to funnel users into the shapes the workflow accepts.

## Agents

With an agent, you give CLD a set of basic, abstract tools and a goal, and you expect it to work out a plan.

There is no predetermined path. CLD combines tools creatively, adapts to what it observes along the way, and asks for missing input when it needs it — the way it asked when your warranty started, back in the agents-and-tools lesson.

### Benefits of Agents

- **A more flexible user experience.** People state goals in their own words instead of filling in the slots your workflow defines.
- **Far more flexible task completion.** Tool combinations cover tasks nobody enumerated, including multi-step interactions that change shape halfway through.
- **Self-supplied inputs.** The agent can derive parameters from the request, fetch what it lacks, or simply ask you.

### Downsides of Agents

- **A lower task-completion rate.** Improvised paths sometimes wander, loop, or fail where a fixed pipeline would have succeeded.
- **Harder instrumentation, testing, and evaluation.** You often do not know in advance which steps the agent will take, so per-step datasets give way to end-to-end outcome evaluation, which is slower and noisier.
- **Variable cost and latency.** The step count is decided at runtime, so budgets need caps and monitoring rather than fixed arithmetic.

## Choosing the Right Approach

Agents are genuinely interesting to build. Keep that separate from your actual job.

As an engineer, your goal is to solve the problem reliably. Your users do not reward architectural cleverness. They reward a product that works every time.

So here is the recommendation, and it is deliberately unglamorous: implement workflows where you can, and turn to agents only when they are truly required. Workflows give you the predictability and reliability most production applications need. Agents give you flexibility for the cases where the path honestly cannot be laid out in advance.

"Truly required" has a recognizable shape. The task space is open-ended. The path cannot be predetermined. The variety of inputs defeats any attempt to enumerate them. A coding assistant, a research aide, an operations copilot facing novel incidents — those earn their agents. A document pipeline, a classification-and-response system, a content generator with known categories — those are workflows, perhaps with routing in front and chaining inside.

In practice, the boundary is a spectrum, and hybrids are common. You might build a workflow with one bounded agent step inside it. Or an agent whose tools include reliable, workflow-backed capabilities. Or routing that sends known request types down workflows and reserves the agent for the long tail.

The skill is allocating control on purpose: model autonomy exactly where its flexibility pays, and code control everywhere else, rather than picking a camp and defending it.

A short checklist helps when you face a new feature. Can you enumerate the request types? If so, routing plus workflows probably covers them. Can you picture the steps for each type? If so, encode them. Where does the unpredictability actually live — in the inputs, the path, or the outputs? Confine autonomy to that spot instead of the whole system. What does failure cost, and can a human catch it? High cost with no reviewer argues for workflow control. And can you evaluate it? If you cannot measure success yet, prefer the architecture whose steps you can test one at a time while you build that measurement.

Whichever shape you choose, the supporting disciplines from this section still apply: abstract, composable tools for agents; focused prompts and per-step evaluation for workflows; environment inspection and verification everywhere. And measure before you opine, so you revisit the choice with data as your product and the models evolve.

## Module complete

That closes *CLD on Google Cloud*: accessing CLD through Vertex Al, prompt evaluation and engineering, tool use, retrieval-augmented generation, advanced features, MCP clients and servers, and finally agents and workflows. The through-line is the same on every platform — judgment in the model, guarantees in the code, and architecture chosen for reliability first.

## Key takeaways

- Workflows: predefined steps, higher per-step accuracy, easy evaluation, predictable execution; inflexible and UX-constraining.
- Agents: goal plus abstract tools, flexible experience and task coverage; lower completion rates and harder testing.
- Default to workflows; use agents when the path truly cannot be predetermined.
- Hybrids allocate control deliberately — autonomy where it pays, code where it does not.

---

[← Previous: Environment inspection](../65-environment-inspection/README.md) · [Module index](../../README.md)

*Module complete — this is the final lesson of CLD on Google Cloud.*
