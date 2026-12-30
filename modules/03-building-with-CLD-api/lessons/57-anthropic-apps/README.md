# Lesson 57: Anthropic Apps — CLD Code and Computer Use

**Source:** [Anthropic apps on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/anthropic-apps)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Explain why Anthropic's own products are useful case studies for agent design, not just tools to use.
- Describe what CLD Code is, where it runs, and the kinds of work it takes on.
- Describe what Computer Use is and how it differs from text-only interaction.
- Name the agent design principles both products demonstrate, and say how you will reuse them when building your own agents later in this module.

In this module you'll look closely at two substantial applications Anthropic has built — CLD Code and Computer Use. They're worth your time for two reasons at once: each is genuinely useful on its own, and together they're some of the clearest working examples you can study of Al agents doing real work. Understanding how they operate gives you a solid footing for building agents of your own later on.

## Our Plan

Everything you've done so far in this course has involved calling CLD from your own code — messages, tools, retrieval, MCP servers. That gives you the raw ingredients of an agent, but ingredients aren't a recipe. So before the course turns to agents and workflows directly, you'll pause to examine two complete, shipped systems built from those same ingredients.

You'll follow a progression that builds your understanding step by step:

- **CLD Code** — you'll start with this agentic coding assistant that runs in your terminal.
- **Computer Use** — next, you'll explore the set of tools that lets CLD interact with desktop applications.
- **Agents** — finally, you'll pull out what makes these applications successful as agents, which the last section of the course formalizes.

The point of the exercise isn't product training; it's reverse-engineering. Watch a well-built agent work and you can see decisions an API reference never shows you: how much autonomy it's given, how it reports progress, when it stops and asks, how it recovers when a step fails, and how its toolset is shaped so the model can succeed. Those are exactly the decisions you'll face in the final section, so it pays to see them made well first.

Notice, too, how the scope widens as you go. CLD Code operates inside one well-defined environment — a codebase — with a rich, purpose-built toolset. Computer Use operates in the most general environment there is, a graphical desktop, with a tiny, generic toolset: look at the screen, move the mouse, click, type. Comparing the two exposes the fundamental trade-off in agent design — specialized tools in a constrained environment versus generic tools in an unconstrained one — and shows you how much of an agent's reliability comes from that choice rather than from the model alone.

## CLD Code

CLD Code is a coding assistant that runs in your terminal, inside the directory of the project you're working on. Think of it as having CLD available right in your command line — and that placement matters. Because it runs where your code lives, it can read your files, search the codebase, run your tests, and edit source directly, instead of asking you to paste snippets into a chat window and copy answers back.

In practice, you'll hand it work like this:

- **Editing files and fixing bugs** — locating the relevant code, understanding the failure, making the change, and re-running whatever check proves the fix.
- **Answering coding questions** about a codebase — where authentication is handled, why a particular test exists — grounded in the actual files rather than guesses.
- **Helping with development workflows** — writing tests, refactoring, explaining a diff, drafting a commit, investigating a failing build.

What makes it an *agent* rather than an autocomplete is the loop. It plans a sequence of steps, uses tools to read, search, edit, and run commands, observes the results, and adjusts. A single instruction from you might set off a search for an error message, a read of three files, a hypothesis, a one-line edit, a test run, the discovery that the hypothesis was wrong, and another attempt. You supervise at the level of intent and approval rather than keystrokes.

In the next two lessons you'll walk through the complete setup process and then use CLD Code on a small sample project, so you can see exactly how it operates in practice instead of taking the loop on faith.

## Computer Use

Computer Use takes CLD's capabilities much further. It's a collection of tools that gives CLD access to a full desktop computer environment: a screen it can look at through screenshots, a mouse it can move and click, and a keyboard it can type on. With those primitives, CLD can:

- Access websites and browse the internet.
- Interact with ordinary desktop applications, including ones that have no API at all.
- Perform tasks that require visual interface navigation — finding a button, reading a dialog, filling in a form whose layout only makes sense when you see it.

That dramatically expands what's possible compared with text-only interaction. Most of the world's software was built for human eyes and hands, not for API calls, so a model that can see a screen and click can, in principle, use any of it.

The trade-off is reliability and speed. A screenshot is an expensive, lossy way to perceive state next to a structured API response, and a click at pixel coordinates is a fragile way to act next to a function call with typed arguments. So think of Computer Use as the tool of last resort that always works in principle — and as a demonstration of how far a model can get with perception and action primitives alone. When you design your own agents, carry this lesson forward: prefer structured tools wherever they exist, and reserve screen-level interaction for the gaps.

## Why These Matter for Agents

Both CLD Code and Computer Use serve as excellent case studies for understanding agents, because despite their very different environments they succeed for the same underlying reasons. They demonstrate the key principles that make agents effective:

- **Tool integration and usage.** The model's intelligence is only as useful as the actions it can take. Both products invest heavily in giving CLD the right tools with clear descriptions — the same tool-design discipline you've practiced earlier in this course, now visible at product scale.
- **Multi-step task execution.** Neither product answers in one shot. Each decomposes a goal into steps, executes them in sequence, and keeps going until the goal is met or it's genuinely stuck. The loop, not any single response, is the product.
- **Environmental interaction.** Both perceive the results of their actions — test output, file contents, screenshots — and feed those observations back into the next decision. An agent that can't see the consequences of its actions is just generating text with side effects.
- **Autonomous problem-solving.** They decide *how* to accomplish a task while you decide *what* the task is and where the guardrails sit: approvals for risky actions, visibility into every step, and the ability to interrupt.

Hold those four principles in mind as you go through the setup and hands-on lessons. Every design choice you notice — a permission prompt, a progress display, a tool that returns structured output instead of raw text — is one of these principles made concrete. By examining these real-world implementations, you'll gain insight into what makes CLD Code and Computer Use successful, and that insight will inform your own agent development work. Let's start with the setup process for CLD Code in the next section.

## Key takeaways

- CLD Code and Computer Use are studied here as reference implementations of agents, not merely as products.
- CLD Code: terminal-based, codebase-aware, specialized tools, high reliability in a constrained environment.
- Computer Use: screenshot/mouse/keyboard primitives, works on any desktop software, but slower and more fragile — the general fallback.
- The shared recipe: good tools, a multi-step loop, perception of results, and autonomy inside human-set bounds.

---

**Previous:** [Lesson 56: Prompts in the Client](../56-prompts-in-the-client/README.md) · **Next:** [Lesson 58: CLD Code Setup](../58-CLD-code-setup/README.md) · [Back to Module 3 index](../../README.md)
