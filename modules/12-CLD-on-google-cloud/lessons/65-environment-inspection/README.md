# Lesson 65: Environment Inspection

> **Source:** [Environment inspection on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/environment-inspection), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain why agents act blindly without feedback from their environment.
- Describe how computer-use screenshots and read-before-write embody inspection.
- Build inspection steps into an agent's tools and system prompt.
- Apply the rule that every action should be followed by verification.

## Acting blind

An agent's actions change the world, but the model does not automatically perceive those changes. When CLD clicks a button or types into a field through a computer-use tool, the interface changes — a page navigates, a menu opens, text appears — yet from the model's seat, nothing has been observed. Did the click land? Did the form accept the input? Is the next step the one planned, or has the environment moved somewhere unexpected? Without a way to look, the agent is executing a plan against an imagined state of the world, and small divergences compound into failure.

**Environment inspection** is the discipline of closing that loop: after acting, observe the result, compare it with intent, and only then decide the next move. It is what turns a sequence of hopeful tool calls into a self-correcting system.

## Inspection built into tools

Good tool design returns observations, not just acknowledgments. Computer-use tools are the clearest example: after each click or keystroke they automatically return a screenshot of the resulting screen. CLD reads that snapshot to confirm the action's effect and to plan from the actual current state. The feedback is not an optional extra the model must remember to request; it is part of the tool's contract.

Apply the same thinking to your own tools. A tool that edits a file should return the resulting state (or a diff), not merely "success." A tool that starts a deployment should return status the agent can poll. A tool that queries a database should return enough context — row counts, truncation notices — for the model to know whether it saw everything. Every tool result is an inspection opportunity; design results as observations the agent can reason from.

## Reading before writing

The file-editing version of the principle: before modifying code, read what is there. An agent adding a route to `main.py` first reads the file to learn its structure, imports, and conventions, then writes an edit that fits. Skipping the read produces the classic agent failures — duplicated definitions, broken imports, edits anchored to text that does not exist. It seems obvious, yet it is one of the most commonly overlooked steps when developers build agents, because the *developer* already knows the codebase and forgets the model does not.

Generalize: before any consequential action, inspect current state. Before updating a record, fetch it. Before posting, check what is already published. Before deleting, list what matches. The inspection call is cheap insurance against acting on stale assumptions, and it gives the model the concrete details — exact names, current values — that make the subsequent action precise.

## Inspection in a complex workflow

Return to the video-creation agent. Generating and posting a video has many places to go quietly wrong, and each has a corresponding inspection:

- After generating content, verify output quality and timing rather than assuming the render succeeded.
- Check that audio and visuals align — narration landing on the right scenes.
- Before uploading, confirm file size and format meet the platform's requirements.
- After posting, confirm the post actually exists and is visible.

None of these checks require new capabilities; they require the agent to *look* at what it made. An agent that generates, inspects, and fixes is dramatically more reliable than one that generates and hopes, even with identical generation tools.

## Prompting for inspection

You can steer inspection behavior through the system prompt, naming concrete verification techniques for your domain. For the video agent, instructions in that spirit might direct CLD to:

- Run a speech-to-text tool (such as whisper.cpp via bash) to produce timestamped captions and verify dialogue placement against the visuals.
- Extract frames from the finished video at regular intervals with FFmpeg and examine them for visual quality.
- Check file sizes and formats before attempting any upload.

Note the form: specific tools, specific checks, tied to specific failure modes. Generic exhortations to "be careful" do little; a named inspection step the model can execute does a lot. Pair the prompt guidance with tools that make inspection easy — if checking requires five awkward calls, the agent will skip it under pressure; if it is one obvious call, it will not.

## The rule

Every action an agent takes should be followed by some form of verification that the desired outcome was achieved. Build that loop into tool results, into read-before-write habits, and into system-prompt instructions with concrete techniques. Agents built this way catch their own errors early, recover from unexpected results gracefully, and earn the autonomy the previous lesson described. Agents without it are open-loop systems, and open-loop systems fail silently.

## Key takeaways

- Agents act blindly unless tools and workflow return observations of the environment after each action.
- Computer-use screenshots and read-before-write are the canonical inspection patterns.
- Design tool results as observations — state, diffs, status — not bare acknowledgments.
- Use system prompts to mandate concrete, domain-specific verification steps, and make inspection easy to perform.

---

[← Previous: Agents and tools](../64-agents-and-tools/README.md) · [Module index](../../README.md) · [Next: Workflows vs agents →](../66-workflows-vs-agents/README.md)
