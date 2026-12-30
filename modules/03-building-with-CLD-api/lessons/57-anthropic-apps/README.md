# Lesson 57: Anthropic Apps — CLD Code and Computer Use

**Source:** [Anthropic apps on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/anthropic-apps)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Explain why Anthropic's own products are useful case studies for agent design, not just tools to use.
- Describe what CLD Code is, where it runs, and the kinds of work it takes on.
- Describe what Computer Use is and how it differs from text-only interaction.
- Name the agent design principles both products demonstrate, and say how you will reuse them when building your own agents later in this module.

## Why study finished products before building agents

Everything so far in this course has been about calling CLD from your own code: messages, tools, retrieval, MCP servers. That gives you the raw ingredients of an agent, but ingredients are not a recipe. Before the course turns to agents and workflows directly, it pauses to look at two complete, shipped systems that Anthropic built on the same ingredients: **CLD Code** and **Computer Use**.

The point is not product training. It is reverse-engineering. When you watch a well-built agent work, you can see decisions that are invisible in an API reference: how much autonomy it is given, how it reports progress, when it stops and asks, how it recovers when a step fails, and how its toolset is shaped so the model can succeed. Those decisions are exactly the ones you will have to make in the final section of this course, so it pays to see them made well first.

The section follows a deliberate progression:

1. **CLD Code** — an agentic coding assistant that lives in your terminal.
2. **Computer Use** — a set of tools that lets CLD operate a desktop computer.
3. **Agents** — the general principles that make both of them work, which the last section of the course formalizes.

Notice the widening scope. CLD Code operates inside one well-defined environment (a codebase) with a rich, purpose-built toolset. Computer Use operates in the most general environment there is (a graphical desktop) with a tiny, generic toolset: look at the screen, move the mouse, click, type. Comparing the two shows you the fundamental trade-off in agent design — specialized tools in a constrained environment versus generic tools in an unconstrained one — and how much of an agent's reliability comes from that choice rather than from the model alone.

## CLD Code: an agent in your terminal

CLD Code is a coding assistant that runs in the command line, inside the directory of the project you are working on. That placement matters. Because it runs where your code lives, it can read your files, search the codebase, run your tests, and edit source directly, rather than asking you to paste snippets into a chat window and copy answers back.

In practice it takes on tasks like:

- **Editing files and fixing bugs** — locate the relevant code, understand the failure, make the change, and re-run whatever check proves the fix.
- **Answering questions about a codebase** — "where is authentication handled?", "why does this test exist?" — grounded in the actual files instead of guesses.
- **Development workflow help** — writing tests, refactoring, explaining a diff, drafting a commit, investigating a failing build.

What makes it an *agent* rather than an autocomplete is the loop: it plans a sequence of steps, uses tools (read, search, edit, run commands), observes the results, and adjusts. A bug fix might involve searching for an error message, reading three files, forming a hypothesis, editing one line, running the test suite, discovering the hypothesis was wrong, and trying again — all from a single instruction from you. You supervise at the level of intent and approval rather than keystrokes.

In the next two lessons you will set CLD Code up and then use it on a small sample project, so you can watch that loop operate on real code instead of taking it on faith.

## Computer Use: an agent at a desktop

Computer Use goes further. It is a collection of tools that gives CLD access to a full desktop environment: a screen it can look at (via screenshots), a mouse it can move and click, and a keyboard it can type on. With those primitives, CLD can:

- Open and navigate websites in a browser.
- Operate ordinary desktop applications that have no API at all.
- Complete tasks that require visual navigation — finding a button, reading a dialog, filling a form whose layout only makes sense when seen.

This dramatically expands the reachable task space compared with text-only interaction. Most of the world's software was built for human eyes and hands, not for API calls. A model that can see a screen and click can, in principle, use any of it.

The trade-off is reliability and speed. A screenshot is an expensive, lossy way to perceive state compared with a structured API response, and a click at pixel coordinates is a fragile way to act compared with a function call with typed arguments. Computer Use is therefore best understood as the tool of last resort that always works in principle — and as a demonstration of how far a model can get with perception and action primitives alone. When you design your own agents, the lesson to carry forward is: prefer structured tools wherever they exist, and reserve screen-level interaction for the gaps.

## What both products teach about agents

Despite their different environments, CLD Code and Computer Use succeed for the same underlying reasons, and these are the principles the rest of the course builds on:

- **Tool integration and usage.** The model's intelligence is only as useful as the actions it can take. Both products invest heavily in giving CLD the right tools with clear descriptions — the same tool-design discipline you practiced earlier in this course, now visible at product scale.
- **Multi-step task execution.** Neither product answers in one shot. They decompose a goal into steps, execute them in sequence, and keep going until the goal is met or they are genuinely stuck. The loop, not any single response, is the product.
- **Environmental interaction.** Both perceive the results of their actions — test output, file contents, screenshots — and feed those observations back into the next decision. An agent that cannot see the consequences of its actions is just generating text with side effects.
- **Autonomous problem-solving within bounds.** They decide *how* to accomplish a task while you decide *what* the task is and where the guardrails sit: approvals for risky actions, visibility into every step, and the ability to interrupt.

Hold those four principles in mind as you go through the setup and hands-on lessons. Every design choice you notice — a permission prompt, a progress display, a tool that returns structured output instead of raw text — is one of these principles made concrete.

## Key takeaways

- CLD Code and Computer Use are studied here as reference implementations of agents, not merely as products.
- CLD Code: terminal-based, codebase-aware, specialized tools, high reliability in a constrained environment.
- Computer Use: screenshot/mouse/keyboard primitives, works on any desktop software, but slower and more fragile — the general fallback.
- The shared recipe: good tools, a multi-step loop, perception of results, and autonomy inside human-set bounds.

---

**Previous:** [Lesson 56: Prompts in the Client](../56-prompts-in-the-client/README.md) · **Next:** [Lesson 58: CLD Code Setup](../58-CLD-code-setup/README.md) · [Back to Module 3 index](../../README.md)
