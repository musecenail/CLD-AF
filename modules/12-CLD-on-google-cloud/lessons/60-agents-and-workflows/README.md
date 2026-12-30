# Lesson 60: Agents and Workflows

> **Source:** [Agents and workflows on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/agents-and-workflows), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Define workflows and agents and state the criterion for choosing between them.
- Recognize that tool use earlier in the course was already agentic behavior.
- Walk through a realistic workflow decomposition.
- Describe the evaluator-optimizer pattern and why named patterns are valuable.

## Beyond a single request

Many useful tasks cannot be completed in one model call. The work needs several steps: gather information, transform it, check it, revise it. This final section is about the two broad strategies for structuring that multi-step work — **workflows** and **agents** — and the patterns that recur inside each.

You have already met one of them. Every time earlier in this course you gave CLD tools and let it decide how to complete a task — which document to read, what to edit, when it was done — that was an agent in action, whether or not it was labeled as one.

## The distinction

- A **workflow** is a predetermined series of steps, orchestrated by your code, in which CLD is called at defined points to do defined sub-tasks. The path through the problem is designed in advance by you.
- An **agent** is given a goal and a set of tools, and CLD itself figures out the sequence of actions that achieves the goal. The path is determined at runtime by the model.

The choice turns on how well you understand the task in advance:

- **Choose a workflow** when you can picture the exact flow CLD should follow, or when your application's UX constrains users to a known set of tasks. Predictability is the reward: each step can be tested, costed, and debugged independently.
- **Choose an agent** when you do not know exactly what task, or what parameters, will arrive — when the space of possible requests is open-ended and a fixed pipeline would need endless special cases. Flexibility is the reward, paid for with less predictable cost, latency, and behavior.

Neither is more advanced than the other; they are different allocations of control. Workflows put control in your code, agents delegate it to the model. Mature systems often mix both: a workflow skeleton with agentic steps inside it, or an agent whose tools include workflow-backed capabilities.

## A workflow in the wild: image to CAD

Consider an application that turns a photo of a metal part into a STEP file, the standard exchange format for 3D CAD models. A user drags in an image; the app produces the model. The steps are knowable in advance, which makes it a natural workflow:

1. **Describe.** Send the image to CLD and ask for a detailed description of the object — geometry, features, proportions.
2. **Model.** Ask CLD to write CadQuery code (a Python CAD library) that constructs the object from that description.
3. **Render.** Execute the code and render the resulting 3D model to an image.
4. **Grade and iterate.** Ask CLD to compare the rendering against the original photo. If they diverge, feed the critique back and repeat the modeling step until the grade passes.

Each step is a focused call with a checkable output, and the loop in step 4 is bounded by your code — maximum iterations, acceptance criteria, escalation to a human. Nothing about the user's input changes the shape of the pipeline; only its content flows through.

## The evaluator-optimizer pattern

Step 4 exemplifies a named, reusable pattern: **evaluator-optimizer**.

- A **producer** creates output from input — here, CLD modeling and rendering the part.
- A **grader** (evaluator) judges the output against explicit criteria — here, fidelity to the original image.
- A **feedback loop** returns the grader's critique to the producer for another attempt.
- The cycle repeats until the grader **accepts**, or a budget you set runs out.

The pattern generalizes far beyond CAD: draft-and-review for writing, generate-and-test for code, translate-and-back-translate for localization. Its power comes from separation of concerns — the producer can focus on creating, the grader on judging, and the loop on convergence — and from the grader being able to use information the producer did not, such as the original image, a test suite, or a rubric.

Two engineering cautions accompany it. First, the grader's criteria define your quality ceiling; vague criteria produce endless or meaningless loops. Second, always bound the loop: an iteration cap and a fallback (best-so-far output, human review) turn a potential infinite regress into a predictable cost.

## Why learn named patterns

Workflow patterns are recipes other engineers have already debugged. Recognizing "this is an evaluator-optimizer" or "this wants parallelization" (next lesson) gives you a starting architecture, known failure modes, and a vocabulary for discussing the design. The patterns do not implement themselves — you still write the orchestration code, the prompts, and the checks — but starting from a proven shape saves significant time and avoids pitfalls that have already been solved elsewhere.

The rest of this section covers the core patterns in turn: parallelization, chaining, and routing as workflow shapes; then agents with tools and environment inspection; and finally a direct comparison to sharpen the choice.

## Key takeaways

- Workflows are predetermined step sequences orchestrated by your code; agents pursue a goal with tools, choosing their own path.
- Choose workflows when the flow is knowable or the UX constrains tasks; choose agents when requests are open-ended.
- The image-to-CAD pipeline shows a workflow decomposition with a grade-and-revise loop.
- Evaluator-optimizer — producer, grader, feedback loop, acceptance — is a reusable pattern; bound its iterations and make criteria explicit.

---

[← Previous: MCP review](../59-mcp-review/README.md) · [Module index](../../README.md) · [Next: Parallelization workflows →](../61-parallelization-workflows/README.md)
