# Lesson 61: Agents and Workflows

**Source:** [Agents and workflows on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/agents-and-workflows)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Define workflows and agents as the two strategies for tasks too big for a single CLD request.
- Decide which strategy fits a problem based on how well you understand the task in advance.
- Walk through a concrete workflow example end to end.
- Explain the evaluator-optimizer pattern and why named workflow patterns are worth learning.

## Beyond a single request

Many useful tasks cannot be completed in one call to CLD. They need multiple steps, intermediate checks, tools, or iteration. **Workflows** and **agents** are the two strategies for structuring that extra work — and, as the lesson points out, you have already been building both throughout this course. Every time you gave CLD tools and let it figure out how to complete a task, you built a small agent, whether or not you called it that.

The distinction is about who decides the sequence of steps:

- A **workflow** is a series of CLD calls arranged by *your code* in a predetermined order to solve a specific problem. You designed the flow; CLD performs the steps.
- An **agent** receives a goal and a set of tools, and *CLD* decides the sequence — which tool to call, in what order, how many times — until the goal is met.

Neither is more advanced than the other. They are different allocations of control, and choosing well is mostly a matter of being honest about how predictable your problem is.

## When to use which

The decision comes down to how well you understand the task:

- **Use a workflow** when you can picture the exact flow CLD should go through, or when your application's user experience already constrains people to a known set of tasks. If the steps are enumerable, encode them. You get predictability, testability, and usually lower cost, because no model call is spent deciding what to do next.
- **Use an agent** when you are not sure exactly what task — or what task parameters — CLD will be given. If the space of possible requests is open-ended and the right sequence depends on what CLD discovers along the way, hand over the goal and the tools and let it navigate.

A useful test: try to write the flowchart. If you can draw it completely, including the branches, build a workflow. If the honest flowchart has a box labeled "figure out what to do here," that box is an agent — possibly embedded inside an otherwise structured workflow.

## Example: image to CAD file

Imagine a web app where a user drags in a photo of a metal part and receives a STEP file — the industry-standard format for 3D models — in return. This is a workflow candidate because the process is the same for every upload, and you can write it down in advance:

1. **Describe** — feed the image to CLD and ask for a precise description of the object: shape, features, proportions.
2. **Model** — based on the description, ask CLD to write CadQuery code (a Python library for parametric CAD) that models the part.
3. **Render** — execute the code and produce a rendering of the resulting model.
4. **Grade and fix** — ask CLD to compare the rendering against the original image. If there are discrepancies, send it back to step 2 with the critique; repeat until the rendering matches.

Notice what your code owns: the order, the loop, the stopping condition. CLD owns the judgment inside each step — interpreting the photo, writing modeling code, assessing visual similarity. That division is the workflow style in miniature.

## The evaluator-optimizer pattern

The CAD example instantiates a named pattern worth recognizing: **evaluator-optimizer**.

- A **producer** takes input and creates output (here, CLD modeling the part and rendering it).
- A **grader** evaluates the output against criteria (here, CLD comparing rendering to photo — though graders can equally be code, tests, or a different model call with a rubric).
- A **feedback loop** returns the grader's critique to the producer when the output falls short.
- **Iteration** continues until the grader accepts, or until a budget of attempts runs out.

The pattern shines whenever generating is easier than getting it right in one pass, but checking is comparatively reliable: code against tests, translations against source meaning, drafts against a style rubric, extractions against a schema. It is the same structure as the test-driven CLD Code workflow from Lesson 59, generalized: clear success criteria plus a feedback loop beats hoping for a perfect first attempt.

Two engineering details make or break it in practice. First, the grader's feedback must be *actionable* — "the flange is on the wrong side" drives a fix; "try harder" does not. Second, cap the iterations. A loop with no budget can spend unbounded time and money polishing, or oscillate between two flawed versions. Decide in advance what "good enough" and "give up gracefully" look like.

## Why learn named patterns

Identifying a workflow pattern does not implement anything by itself — you still write the code. The value is that these patterns are repeatable recipes that have worked for many engineers. When you recognize "this is an evaluator-optimizer problem" or "this wants parallelization," you inherit a known structure, known failure modes, and a vocabulary for discussing the design. The next several lessons cover the core catalog: parallelization, chaining, routing, and then agents proper — their tools, environment inspection, and the final workflows-versus-agents decision.

## Key takeaways

- Workflows: your code predetermines the steps; CLD executes them. Agents: CLD gets a goal and tools and decides the steps.
- Choose based on task predictability — enumerable flow means workflow; open-ended task space means agent.
- The image-to-CAD example shows a workflow with a grading loop; generalized, that is the evaluator-optimizer pattern.
- Make grader feedback actionable and cap iterations.
- Named patterns are recipes: recognizing one gives you structure and known pitfalls for free.

---

**Previous:** [Lesson 60: Enhancements with MCP Servers](../60-enhancements-with-mcp-servers/README.md) · **Next:** [Lesson 62: Parallelization Workflows](../62-parallelization-workflows/README.md) · [Back to Module 3 index](../../README.md)
