# Lesson 60: Agents and Workflows

> **Source:** [Agents and workflows on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/agents-and-workflows), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Define workflows and agents and state the criterion for choosing between them.
- Recognize that tool use earlier in the course was already agentic behavior.
- Walk through a realistic workflow decomposition.
- Describe the evaluator-optimizer pattern and why named patterns are valuable.

When you build applications with CLD, you will often hit tasks that cannot be finished in a single request. The work needs several steps: gather information, transform it, check it, revise it. That is where workflows and agents come in. They are the two broad strategies for handling complex, multi-step processes, and this final section is about structuring that work well.

You have actually been using these ideas throughout the course. Remember when you gave CLD tools and let it figure out how to complete a task — which document to read, what to edit, when it was done? That was an agent in action, whether or not it carried the label.

## Choosing Between Workflows and Agents

The decision comes down to how well you understand the task in advance:

- **Use workflows** when you can picture the exact flow or steps CLD should go through to solve a problem, or when your app's UX constrains users to a known set of tasks.
- **Use agents** when you are not sure exactly what task, or what task parameters, you will give to CLD — when the space of possible requests is open-ended and a fixed pipeline would need endless special cases.

A workflow is a series of calls to CLD, orchestrated by your code, that solves a specific problem through a predetermined set of steps. The path through the problem is designed in advance, by you. An agent works the other way: you give CLD a goal and a set of tools, and CLD figures out the sequence of actions that achieves the goal. The path is determined at runtime, by the model.

Each choice has its reward. Workflows give you predictability: every step can be tested, costed, and debugged on its own. Agents give you flexibility, paid for with less predictable cost, latency, and behavior. Neither is more advanced than the other; they are different allocations of control. Workflows put control in your code, agents delegate it to the model. Mature systems often mix both — a workflow skeleton with agentic steps inside it, or an agent whose tools include workflow-backed capabilities.

## A Real-World Workflow Example

Let's look at a practical example: an "Image to CAD" application. You drag and drop an image of a metal part, and the app creates a STEP file, the industry standard exchange format for 3D models.

Here is how you might break that down into workflow steps:

1. **Describe.** Feed the image into CLD and ask it to describe the object in detail — geometry, features, proportions.
2. **Model.** Based on that description, ask CLD to write CadQuery code, using the Python CAD library, that constructs the object.
3. **Render.** Execute the code and create a rendering of the resulting 3D model.
4. **Grade and iterate.** Ask CLD to grade the rendering against the original image. If there are issues, feed the critique back and repeat the modeling step until the grade passes.

This is a perfect workflow scenario, because you have a pretty good idea of exactly what to do when a user supplies an image file. You can write the whole thing out in code as a predefined series of steps. Each step is a focused call with a checkable output, and the loop in step 4 is bounded by your code: maximum iterations, acceptance criteria, escalation to a human. Nothing about the user's input changes the shape of the pipeline; only its content flows through.

## The Evaluator-Optimizer Pattern

The CAD example demonstrates a common workflow pattern called the evaluator-optimizer:

- **Producer** — takes input and creates output. Here, CLD modeling the part with CadQuery and rendering it.
- **Grader** — evaluates the output against explicit criteria. Here, fidelity to the original image.
- **Feedback loop** — if the grader rejects the output, its critique goes back to the producer for another attempt.
- **Acceptance** — the cycle continues until the grader accepts the output, or a budget you set runs out.

The pattern generalizes far beyond CAD: draft-and-review for writing, generate-and-test for code, translate-and-back-translate for localization. Its power comes from separation of concerns — the producer focuses on creating, the grader on judging, the loop on convergence — and from the grader being able to use information the producer did not, such as the original image, a test suite, or a rubric.

Two engineering cautions come with it. First, the grader's criteria define your quality ceiling; vague criteria produce endless or meaningless loops. Second, always bound the loop. An iteration cap and a fallback, such as best-so-far output or human review, turn a potential infinite regress into a predictable cost.

## Why Learn Workflow Patterns?

Identifying different workflows gives you a set of repeatable recipes for implementing your own features. The evaluator-optimizer is one pattern that has worked well for other engineers, so consider reaching for it in your own applications. Recognizing "this wants parallelization," as in the next lesson, likewise gives you a starting architecture, known failure modes, and a vocabulary for discussing the design.

Remember, workflows do not implement themselves. You still need to write the actual code: the orchestration, the prompts, and the checks. But starting from proven patterns can save you significant time and help you avoid common pitfalls that others have already solved.

The rest of this section covers the core patterns in turn: parallelization, chaining, and routing as workflow shapes; then agents with tools and environment inspection; and finally a direct comparison to sharpen the choice.

## Key takeaways

- Workflows are predetermined step sequences orchestrated by your code; agents pursue a goal with tools, choosing their own path.
- Choose workflows when the flow is knowable or the UX constrains tasks; choose agents when requests are open-ended.
- The image-to-CAD pipeline shows a workflow decomposition with a grade-and-revise loop.
- Evaluator-optimizer — producer, grader, feedback loop, acceptance — is a reusable pattern; bound its iterations and make criteria explicit.

---

[← Previous: MCP review](../59-mcp-review/README.md) · [Module index](../../README.md) · [Next: Parallelization workflows →](../61-parallelization-workflows/README.md)
