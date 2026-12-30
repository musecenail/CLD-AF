# Lesson 65: Environment Inspection

> **Source:** [Environment inspection on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/environment-inspection), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain why agents act blindly without feedback from their environment.
- Describe how computer-use screenshots and read-before-write embody inspection.
- Build inspection steps into an agent's tools and system prompt.
- Apply the rule that every action should be followed by verification.

CLD cannot see what its actions did unless you show it.

That sounds obvious once you say it, but it is easy to forget when you build an agent. The practice of letting CLD observe its surroundings — environment inspection — is one of the things that separates agents that recover from agents that fail silently.

## Why Environment Inspection Matters

Put yourself in CLD's position while it drives a computer. It clicks a button, or types into a field, and the interface changes. Maybe a new page loaded. Maybe a menu opened. Maybe nothing happened at all.

From CLD's seat, none of that is visible by default. It does not know whether the click landed, whether the form accepted the input, or whether the next step it planned still makes sense. Without a way to look, it is running a plan against an imagined version of the world, and small mismatches compound into failure.

That is why computer-use tools hand back a screenshot after every action. CLD reads that snapshot, confirms what actually happened, and plans its next move from the real current state rather than the state it expected.

Take the same idea into your own tool design. Return observations, not just acknowledgments.

A tool that edits a file should return the resulting state, or a diff — not a bare "success." A tool that starts a deployment should return status the agent can poll. A tool that queries a database should say how many rows came back and whether the results were truncated, so CLD knows if it saw everything.

Every tool result is a chance for CLD to inspect. Design those results as observations it can reason from, and the feedback loop closes itself instead of depending on CLD remembering to ask.

## Reading Before Writing

The same principle shows up in file work, in a form you have probably already seen.

Before CLD changes code, it needs to know what is already there. So it reads the file first. Adding a route to `main.py`, for example, starts with reading `main.py` to learn its structure, its imports, and its conventions. Only then does it write an edit that fits.

Skip the read and you get the classic agent failures: a function defined twice, imports broken, an edit anchored to text that does not exist. It seems too obvious to mention, yet developers overlook it constantly — usually because *you* already know the codebase, and you forget that CLD does not.

Generalize the habit. Before any consequential action, inspect the current state. Before updating a record, fetch it. Before posting, check what is already published. Before deleting, list what matches.

The inspection call is cheap insurance against acting on stale assumptions. It also gives CLD the concrete details — exact names, current values — that make the action that follows precise instead of approximate.

## Practical Applications

Inspection matters most when the workflow is long and has many places to go quietly wrong. The video-creation agent is a good example. As it generates a video and posts it, there is a check worth making at every stage:

- Generate the content with its various tools.
- Verify the output quality and timing, rather than assuming the render succeeded.
- Check that the audio and the visuals line up, so the narration lands on the right scenes.
- Confirm the file size and format meet the platform's requirements before uploading.
- After posting, confirm the post actually exists and is visible.

None of those checks needs a new capability. They just need the agent to look at what it made.

That is the difference in practice. An agent that generates, inspects, and fixes is far more reliable than one that generates and hopes — even when both have exactly the same generation tools.

## System Prompts for Inspection

You can also steer this behavior from the system prompt. Name concrete verification techniques for your domain, rather than telling CLD in general terms to be careful.

For the video agent, instructions in that spirit might direct CLD to:

- Run a speech-to-text tool such as whisper.cpp through `bash` to produce timestamped captions, then check the dialogue placement against the visuals.
- Extract frames from the finished video at regular intervals with FFmpeg and examine them for visual quality.
- Check file sizes and formats before attempting any upload.

Notice the form. Each instruction names a specific tool, a specific check, and the failure it is meant to catch. A generic plea to "be careful" gives CLD nothing to execute. A named inspection step does.

Pair that guidance with tools that make checking easy. If verifying takes five awkward calls, the agent will skip it under pressure. If it is one obvious call, it will not.

Build inspection in this way and you get an agent that catches its own errors early and handles unexpected results gracefully, instead of pressing on regardless.

So keep the rule in front of you as you design: every action your agent takes should be followed by some form of verification that the outcome you wanted actually happened. Build that loop into your tool results, into read-before-write habits, and into system-prompt instructions with concrete techniques. Agents built this way earn the autonomy the previous lesson described. Agents without it are open-loop systems, and open-loop systems fail silently.

## Key takeaways

- Agents act blindly unless tools and workflow return observations of the environment after each action.
- Computer-use screenshots and read-before-write are the canonical inspection patterns.
- Design tool results as observations — state, diffs, status — not bare acknowledgments.
- Use system prompts to mandate concrete, domain-specific verification steps, and make inspection easy to perform.

---

[← Previous: Agents and tools](../64-agents-and-tools/README.md) · [Module index](../../README.md) · [Next: Workflows vs agents →](../66-workflows-vs-agents/README.md)
