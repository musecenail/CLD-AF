# Lesson 64: Agents and Tools

> **Source:** [Agents and tools on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/agents-and-tools), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain how agents differ from workflows in where control lives.
- Show how simple tools combine to cover diverse requests.
- Argue for reasonably abstract tools over hyper-specialized ones, with CLD Code as evidence.
- Design a tool set for an example agent at the right level of abstraction.

## From fixed paths to goals

Workflows shine when the steps are known. Agents shine when they are not. Instead of encoding a sequence, you give CLD a goal and a set of tools, and it works out how to combine those tools to reach the objective — planning, acting, observing results, and adapting as it goes.

The attraction is leverage: build the agent once, verify it behaves reasonably, and deploy it against a wide variety of tasks you did not enumerate in advance. The costs are real and get their own treatment in the final lesson — reliability is harder to guarantee when the path is improvised, and cost varies with how many steps the model takes. This lesson focuses on the design lever that most determines whether an agent succeeds: its tools.

## Simple tools, unexpected combinations

Consider three small datetime tools: `get_current_datetime` (what time is it now), `add_duration_to_datetime` (shift a date by an interval), and `set_reminder` (create a reminder at a given time). Individually trivial; combined by the model, they cover a surprising range:

- "What's the time?" → one call to `get_current_datetime`.
- "What day of the week is it in 11 days?" → get the current date, then add eleven days.
- "Remind me to go to the gym next Wednesday" → get today, compute next Wednesday, set the reminder — all three tools in sequence.
- "Set a reminder for March 21, 2030 at 8 AM" → `set_reminder` alone; no computation needed.
- "When does my 90-day warranty expire?" → CLD recognizes missing information, asks when the warranty started, then adds ninety days to the answer.

That last case is quietly the most agentic: the model identified an underspecified goal, gathered the missing input from the user, and only then acted. No workflow branch anticipated that exact exchange; it emerged from a goal, three composable tools, and a model that can plan.

## The abstraction principle

The lesson's central claim: **give agents reasonably abstract tools, not hyper-specialized ones.** CLD Code is the Exhibit A. Its tool set is generic — run shell commands, find files by pattern, search file contents, read, write, and edit files, fetch URLs. Conspicuously absent are specialized tools like "refactor," "run tests," or "install dependencies." Yet it does all of those things, by composition: to install dependencies it reads the project configuration to learn the setup, then runs the appropriate install command through the shell.

Hyper-specialized tools feel helpful but constrain the agent to the futures you imagined. Every specialized tool is a bet that a specific operation will be needed in a specific shape; abstract tools make no such bet and compose into operations you never foresaw. The right level is "general enough to be useful in many contexts, specific enough to accomplish meaningful work" — a file editor, not a byte-flipper and not a migration generator.

There are limits to abstraction, of course. A single `bash` tool is maximally general and maximally dangerous; guardrails, permissions, and sandboxing are how real agents reconcile power with safety. And some operations genuinely deserve dedicated tools — when correctness demands a constrained interface, when an action is irreversible and needs structured confirmation, or when a specialized tool encodes hard-won reliability. The principle is a default, not a dogma: start abstract, specialize where evidence demands.

## Designing a tool set: the video agent

Apply the principle to a social-media video agent. An effective, abstract tool set:

- `bash` — general execution, which among other things reaches FFmpeg for stitching images and audio into video.
- `generate_image` — create an image from a text prompt.
- `text_to_speech` — convert a script to narration audio.
- `post_media` — publish finished content.

Four tools, none of them "make a video." Yet the agent can execute "create and post a video on Python programming" end to end — script, images, narration, assembly, publishing — sequencing the tools itself. It can also collaborate: if the user wants to approve an initial image first, the agent generates a sample, shows it, waits for confirmation, and proceeds. Same tools, different interaction shape, chosen at runtime in response to the user. That emergent flexibility is exactly what abstract tools buy, and what a rigid workflow or a shelf of specialized tools would struggle to match.

## Key takeaways

- Agents receive a goal and tools and determine their own path; workflows encode the path in your code.
- Simple, composable tools combine into coverage far beyond their individual purposes, including recognizing missing information.
- Prefer reasonably abstract tools — CLD Code's generic set is the model — and specialize only where safety or reliability demands.
- The right abstraction level yields emergent flexibility: full automation or step-by-step collaboration from the same tool set.

## Guardrails for abstract tools

Abstract tools concentrate power, so pair them with controls proportional to their reach. Scope credentials to the minimum each tool needs, sandbox shell execution, require confirmation for irreversible actions, and cap the agent's step count and spend per task. Logging every tool call with its arguments gives you the audit trail that improvised paths otherwise lack. None of this contradicts the abstraction principle; it is what makes abstract tools safe to deploy. Design the tool set and its guardrails together, as one surface, rather than bolting restrictions on after an incident.

---

[← Previous: Routing workflows](../63-routing-workflows/README.md) · [Module index](../../README.md) · [Next: Environment inspection →](../65-environment-inspection/README.md)
