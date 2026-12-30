# Lesson 61: Agents and Workflows

**Source:** [Agents and workflows on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/agents-and-workflows)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Define workflows and agents as the two strategies for tasks too big for a single CLD request.
- Decide which strategy fits a problem based on how well you understand the task in advance.
- Walk through a concrete workflow example end to end.
- Explain the evaluator-optimizer pattern and why named workflow patterns are worth learning.

Many of the tasks you will want to build cannot be completed in a single request to CLD. They need multiple steps, intermediate checks, tools, or iteration. Workflows and agents are your two strategies for structuring that extra work — and you have already been building both throughout this course. Every time you gave CLD tools and let it figure out how to complete a task, you built a small agent, whether or not you called it that.

## When to Use Workflows vs Agents

The decision comes down to how well you understand the task in advance:

- **Use workflows** when you can picture the exact flow or steps CLD should go through to solve a problem, or when your app's user experience already constrains your users to a known set of tasks. If you can enumerate the steps, encode them. You get predictability and testability, and usually lower cost, because you spend no model call deciding what to do next.
- **Use agents** when you are not sure exactly what task, or what task parameters, you will give to CLD. If the space of possible requests is open-ended and the right sequence depends on what CLD discovers along the way, hand over the goal and the tools and let CLD navigate.

Keep the definitions straight, because the distinction is about who decides the sequence of steps. A **workflow** is a series of calls to CLD that your code arranges in a predetermined order to solve a specific problem: you designed the flow, and CLD performs the steps. An **agent** receives a goal and a set of tools, and CLD decides the sequence — which tool to call, in what order, how many times — until the goal is met.

Neither strategy is more advanced than the other. They are different allocations of control, and choosing well is mostly a matter of being honest with yourself about how predictable your problem is. Try this test: attempt to write the flowchart. If you can draw it completely, branches and all, build a workflow. If your honest flowchart contains a box labeled "figure out what to do here," that box is an agent — possibly one embedded inside an otherwise structured workflow.

## Example: Image to CAD Workflow

Let's look at a practical workflow example. Imagine you build a web app where your users drag and drop an image of a metal part, and you return a STEP file — the industry-standard format for 3D models — in exchange.

This makes a perfect workflow candidate for you, because the process is the same for every upload. You have a good idea of exactly what to do when a user supplies an image file, and you can write all of it out in code as a predefined series of steps. Here is how your workflow breaks down:

1. **Describe** — feed the image to CLD and ask it for a precise description of the object: its shape, features, and proportions.
2. **Model** — based on that description, ask CLD to write CadQuery code (a Python library for parametric CAD) that models the part.
3. **Render** — execute the code and produce a rendering of the resulting model.
4. **Grade and fix** — ask CLD to compare the rendering against the original image. If there are discrepancies, send it back to step 2 with the critique, and repeat until the rendering matches.

Notice what your code owns here: the order, the loop, and the stopping condition. CLD owns the judgment inside each step — interpreting the photo, writing the modeling code, assessing visual similarity. That division of labor is the workflow style in miniature.

## The Evaluator-Optimizer Pattern

Your CAD workflow is an example of a named pattern worth recognizing: **evaluator-optimizer**. Here is how it works:

- **Producer** — takes input and creates output. In your example, that is CLD using CadQuery to model the part and create a rendering.
- **Grader** — evaluates the output against some criteria. Here CLD compares the rendering to the photo, though your grader could equally be code, a test suite, or a separate model call working from a rubric.
- **Feedback loop** — if the grader does not accept the output, its feedback goes back to the producer for improvement.
- **Iteration** — the cycle repeats until the grader accepts the output.

Reach for this pattern whenever generating is easier than getting it right in one pass, but checking is comparatively reliable: code against tests, translations against source meaning, drafts against a style rubric, extractions against a schema. You have seen the same structure already in the test-driven CLD Code workflow from Lesson 59, generalized: clear success criteria plus a feedback loop beats hoping for a perfect first attempt.

Two engineering details will make or break it in your implementation. First, make your grader's feedback actionable — "the flange is on the wrong side" drives a fix, while "try harder" does not. Second, cap your iterations. A loop with no budget can spend unbounded time and money polishing, or oscillate between two flawed versions. Decide in advance what "good enough" and "give up gracefully" look like for your app.

## Why Learn Workflow Patterns

Identifying a workflow pattern does not implement anything for you by itself — you still have to write the actual code. The value is that these patterns give you a set of repeatable recipes that have worked well for other engineers. When you recognize "this is an evaluator-optimizer problem" or "this wants parallelization," you inherit a known structure, known failure modes, and a vocabulary for discussing your design.

So consider the evaluator-optimizer for your own app, and keep learning the catalog. The next several lessons cover the core patterns: parallelization, chaining, and routing, and then agents proper — their tools, environment inspection, and the final workflows-versus-agents decision. These patterns have proven successful for many engineers, so they are worth understanding and applying to your own projects.

## Key takeaways

- Workflows: your code predetermines the steps; CLD executes them. Agents: CLD gets a goal and tools and decides the steps.
- Choose based on task predictability — enumerable flow means workflow; open-ended task space means agent.
- The image-to-CAD example shows a workflow with a grading loop; generalized, that is the evaluator-optimizer pattern.
- Make grader feedback actionable and cap iterations.
- Named patterns are recipes: recognizing one gives you structure and known pitfalls for free.

---

**Previous:** [Lesson 60: Enhancements with MCP Servers](../60-enhancements-with-mcp-servers/README.md) · **Next:** [Lesson 62: Parallelization Workflows](../62-parallelization-workflows/README.md) · [Back to Module 3 index](../../README.md)
