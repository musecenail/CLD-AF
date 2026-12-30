# Lesson 64: Agents and Tools

> **Source:** [Agents and tools on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/agents-and-tools), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain how agents differ from workflows in where control lives.
- Show how simple tools combine to cover diverse requests.
- Argue for reasonably abstract tools over hyper-specialized ones, with CLD Code as evidence.
- Design a tool set for an example agent at the right level of abstraction.

Agents are a change of direction from the workflows you have seen so far. A workflow is at its best when you already know the steps; an agent, when you do not. Instead of encoding a sequence, you hand CLD a goal and a set of tools, and let it work out how to combine those tools to get there — planning, acting, looking at what happened, and adjusting.

That is attractive for a simple reason. You build the agent once, check that it behaves reasonably, and then point it at a wide range of tasks you never listed in advance. The trade-offs are real — reliability is harder to guarantee when the path is improvised, and cost depends on how many steps the model decides to take — and the final lesson takes them up directly. Here, focus on the design choice that most decides whether an agent works at all: its tools.

## How Tools Make the Agent

The power of an agent is not any single tool. It is the way simple tools combine in ways you did not spell out.

Take three small datetime tools from earlier in the course:

- `get_current_datetime` — tells you the current date and time.
- `add_duration_to_datetime` — shifts a date by some interval.
- `set_reminder` — creates a reminder for a given time.

On their own, none of them does much. Together, in CLD's hands, they cover a surprising range of requests:

- "What's the time?" One call to `get_current_datetime`, and you are done.
- "What day of the week is it in 11 days?" Get today's date first, then add eleven days to it.
- "Remind me to go to the gym next Wednesday." Now all three tools come into play: find today, work out which date next Wednesday is, then set the reminder.
- "Set a reminder for March 21, 2030 at 8 AM." Just `set_reminder`. There is nothing to compute, so CLD skips straight to it.

CLD can also tell when it is missing something. Ask "When does my 90-day warranty expire?" and it cannot answer yet, because it does not know when the warranty started. So it asks you, takes your answer, and adds ninety days to it.

That last case is quietly the most agentic of the lot. CLD spotted that the goal was underspecified, gathered the missing input from you, and only then acted. No workflow branch anticipated that exact exchange. It fell out of a goal, three composable tools, and a model that can plan.

## Tools Should Be Abstract

Here is the central idea of this lesson: give your agent reasonably abstract tools, not hyper-specialized ones.

CLD Code is the clearest example you can look at. Its tools are generic:

- `bash` — run shell commands.
- `glob` — find files by pattern.
- `grep` — search inside files.
- `read` — read a file.
- `write` — create a file.
- `edit` — change a file.
- `webfetch` — fetch a URL.

Now notice what is missing. There is no "refactor" tool. No "run tests" tool. No "install dependencies" tool. And yet CLD Code does all of those things, by composing the basics. To install dependencies, for instance, it reads the project configuration to learn how the project is set up, then runs the right install command through `bash`.

Specialized tools feel helpful, but they quietly box the agent in. Every one of them is a bet that a particular operation will be needed in a particular shape. Abstract tools make no such bet, so they compose into operations you never foresaw.

Aim for the middle. A tool should be general enough to be useful in many situations, and specific enough to do meaningful work. A file editor hits that mark. A byte-flipper is too small to matter, and a migration generator is too narrow to reuse.

There are limits, of course. A single `bash` tool is as general as it gets, and also as dangerous as it gets. That is why real agents pair abstract tools with guardrails: scope credentials to the minimum each tool needs, sandbox shell execution, ask for confirmation before anything irreversible, and cap the number of steps and the spend per task. Log every tool call with its arguments, too, so you have an audit trail for a path nobody planned in advance.

And some operations really do deserve a dedicated tool — when correctness needs a constrained interface, when an action cannot be undone and needs structured confirmation, or when a specialized tool encodes hard-won reliability. Treat abstraction as your default, not a dogma. Start abstract, and specialize where the evidence tells you to.

## Best Practice: Provide Reasonably Abstract Tools

Apply that thinking to a social media video agent. A good tool set looks like this:

- `bash` — general execution, which among other things reaches FFmpeg for stitching images and audio into a video.
- `generate_image` — create an image from a text prompt.
- `text_to_speech` — turn a script into narration audio.
- `post_media` — publish the finished content.

Four tools, and none of them is "make a video." Yet the agent can handle "Create and post a video on Python programming" end to end: script, images, narration, assembly, publishing, sequenced by CLD itself.

The same tools also support a very different interaction. Suppose you want to approve an initial image before anything else happens. The agent generates a sample, shows it to you, waits for your go-ahead, and only then builds the video.

Same tools, two shapes of interaction, chosen at runtime in response to what you asked for. That flexibility is exactly what the right level of abstraction buys you, and it is what a rigid workflow — or a shelf of narrow, specialized tools — would struggle to match.

So when you design a tool set, ask of each tool: could CLD combine this with the others to do something I have not thought of? If the answer is yes, you are probably at the right level.

## Key takeaways

- Agents receive a goal and tools and determine their own path; workflows encode the path in your code.
- Simple, composable tools combine into coverage far beyond their individual purposes, including recognizing missing information.
- Prefer reasonably abstract tools — CLD Code's generic set is the model — and specialize only where safety or reliability demands.
- The right abstraction level yields emergent flexibility: full automation or step-by-step collaboration from the same tool set.

---

[← Previous: Routing workflows](../63-routing-workflows/README.md) · [Module index](../../README.md) · [Next: Environment inspection →](../65-environment-inspection/README.md)
