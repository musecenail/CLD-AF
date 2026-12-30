# Lesson 66: Environment Inspection

**Source:** [Environment inspection on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/environment-inspection)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Explain why an agent without environment inspection is operating blind.
- Apply the read-before-writing principle to file operations.
- Use system prompts to instruct an agent to verify its own output.
- Design inspection into your own agents by asking, for every action, how CLD will know it worked.

## Agents operate blind unless you give them eyes

Environment inspection is the most commonly overlooked concept in agent design. CLD does not inherently perceive the world it acts on. It knows what it *requested* — a tool call, a click, a file edit — but the result of that request exists only if your system reports it back. An agent that cannot observe the consequences of its actions is executing a plan open-loop, and open-loop execution fails the moment reality diverges from the plan, which is usually immediately.

Computer Use, from Lesson 57, is the clearest illustration. Every time CLD types text or clicks a button, it receives a fresh screenshot. That is not a convenience feature; it is the mechanism that makes the whole product possible. From CLD's perspective, a click might navigate to a new page, open a menu, trigger a dialog, or do nothing at all because the coordinates missed. Without seeing the resulting screen, it cannot tell success from failure or know what state it is now in. Even the screenshot can reveal partial effects — text half-typed into a field — that tell the agent to slow down or retry.

Generalize: **every action tool should be paired with an observation path.** Sometimes the tool result itself is the observation (a command's stdout, an API response). Sometimes you need a dedicated inspection step (a screenshot, a file re-read, a status query). If neither exists, you have a blind spot, and the agent will eventually fall into it.

## Reading before writing

The same principle governs file operations. Before modifying a file, CLD needs to understand its current contents. Asked to add an `/items` route to a Python application, a well-built agent first reads the existing module — imports, existing routes, conventions — and only then edits, so the new code fits the structure and does not break what is already there.

This sounds obvious, yet it is a pattern you must deliberately build in. When you design file tools, make reading cheap and encouraged; when you write system prompts, instruct the agent to inspect before it modifies; when you review agent transcripts, treat an edit made without a preceding read as a smell. The read is not overhead — it is the agent grounding its action in the actual state of the environment rather than its assumptions about that state. The same applies beyond files: query the database schema before writing SQL, fetch the current configuration before changing it, check what is already deployed before deploying.

## System prompts that mandate verification

Inspection does not happen by magic; you instruct it. System prompts are where you encode *how* the agent should verify its work, and for complex generative tasks this is where quality is won or lost.

Consider the video-creation agent from the previous lesson. Generating a video is easy to request and hard to get right: dialogue must land at the right timestamps, visuals must appear as intended, the final artifact must match the brief. A system prompt for such an agent might instruct it to:

- Run a speech-recognition tool (such as whisper.cpp via the bash tool) to generate timestamped captions from the finished audio, verifying dialogue placement against the script.
- Use FFmpeg to extract frames from the video at regular intervals and visually inspect them.
- Compare the generated content against the original requirements before declaring the task complete.

Notice what these instructions do: they convert vague quality goals ("make a good video") into concrete observation procedures the agent can execute with its existing tools. No new capability was added — bash plus instructions turned a generator into a self-checking system. This is the evaluator-optimizer pattern from Lesson 61, with the agent playing both producer and grader, and environment inspection supplying the grader's eyes.

An original sketch of such a system prompt:

```text
You are a video production agent. After assembling any video:
1. Transcribe the audio track with timestamps and confirm each
   scripted line appears within one second of its planned time.
2. Extract one frame every five seconds and inspect them for
   blank, corrupted, or off-brief visuals.
3. Re-read the original request and check every requirement
   against the finished artifact.
If any check fails, fix the cause and re-verify. Do not report
completion until all checks pass or you have tried three times.
```

The explicit attempt cap matters: verification loops need an exit, or an agent can polish forever.

## Benefits

When CLD can inspect its environment, four things improve:

- **Progress tracking** — it can gauge how close it is to the goal instead of guessing.
- **Error handling** — unexpected results are detected while they are still cheap to correct, rather than compounding silently.
- **Quality assurance** — output is verified against requirements before the task is called complete.
- **Adaptive behavior** — the agent adjusts its approach based on observations, which is the entire advantage of agents over fixed workflows.

## Practical implementation

When designing any agent, ask of every action: **"How will CLD know if this worked?"** Then provide the tools and instructions that answer the question:

- Read file contents before (and after) modifications.
- Screenshot after UI interactions.
- Check API responses for the expected data, not just a success status.
- Validate generated content against the original requirements.

If you cannot answer the question for some action, that action is a liability: either add an observation path, or constrain the agent so the action is only taken where failure is harmless or human-approved. Environment inspection is what transforms CLD from a blind executor of commands into an agent that understands and adapts to its working environment — and it is mostly a design discipline on your side, not a model capability you wait for.

## Key takeaways

- Agents are blind by default; observation of results must be designed in, as Computer Use's screenshot-after-every-action demonstrates.
- Read before writing: ground every modification in the environment's actual current state.
- System prompts should mandate concrete verification procedures, turning quality goals into executable checks — with an attempt cap.
- Inspection buys progress tracking, error handling, quality assurance, and adaptivity.
- For every action tool, answer: how will CLD know this worked?

---

**Previous:** [Lesson 65: Agents and Tools](../65-agents-and-tools/README.md) · **Next:** [Lesson 67: Workflows vs Agents](../67-workflows-vs-agents/README.md) · [Back to Module 3 index](../../README.md)
