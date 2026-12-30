# Lesson 66: Environment Inspection

**Source:** [Environment inspection on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/environment-inspection)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Explain why an agent without environment inspection is operating blind.
- Apply the read-before-writing principle to file operations.
- Use system prompts to instruct an agent to verify its own output.
- Design inspection into your own agents by asking, for every action, how CLD will know it worked.

When you build Al agents, one crucial concept is easy to overlook: environment inspection. CLD operates blindly by default — it needs a way to observe and understand the results of its own actions if it is going to work effectively. It knows what it *requested*, whether that is a tool call, a click, or a file edit, but the result of that request exists for it only if your system reports it back. An agent that can't observe the consequences of its actions is executing a plan open-loop, and open-loop execution fails the moment reality diverges from the plan, which is usually immediately.

## Why Environment Inspection Matters

Think about how CLD works with computer use. Every time it types text or clicks a button, it immediately receives a fresh screenshot showing what happened. That isn't a nice-to-have feature; it is the mechanism that makes the whole product possible.

From CLD's perspective, a click might navigate to a new page, open a menu, trigger a dialog, or do nothing at all because the coordinates missed. Without seeing the resulting screen, it has no way to tell success from failure or to know what state it is now in. Even a screenshot showing a partial effect — text half-typed into a field — tells the agent something useful, like to slow down or retry.

Generalize this for your own designs: **every action tool should be paired with an observation path.** Sometimes the tool result itself is the observation, like a command's stdout or an API response. Sometimes you need a dedicated inspection step, like a screenshot, a file re-read, or a status query. If neither exists, you have a blind spot, and your agent will eventually fall into it.

## Reading Before Writing

The same principle applies to file operations. Before CLD modifies a file, it needs to understand the current contents. This might seem obvious, but it is a pattern you have to deliberately build in when you design agents.

Say you ask an agent to add an `/items` route to a Python application. A well-built agent first reads the existing module — its imports, existing routes, and conventions — and only then edits, so the new code fits the structure and doesn't break what is already there.

You can encourage this from several directions: make reading cheap and easy in your file tools, instruct the agent in its system prompt to inspect before it modifies, and treat an edit made without a preceding read as a smell when you review agent transcripts. The read isn't overhead; it is the agent grounding its action in the actual state of the environment rather than its assumptions about that state. The same goes well beyond files — query the database schema before writing SQL, fetch the current configuration before changing it, check what is already deployed before deploying.

## System Prompts for Environment Inspection

Inspection doesn't happen by magic; you instruct it. Your system prompt is where you encode *how* the agent should verify its work, and for complex generative tasks this is where quality is won or lost.

Consider the video-creation agent from the previous lesson. Generating a video is easy to request and hard to get right, so the agent needs to:

- Generate video content using tools like FFmpeg
- Verify that audio dialogue is placed correctly, at the right timestamps
- Check that visual elements appear as expected
- Compare the finished artifact against the original brief

You might include system prompt instructions like these:

- Use the bash tool to run a speech-recognition tool such as whisper.cpp and generate timestamped captions from the finished audio, so you can verify dialogue placement against the script
- Use FFmpeg to extract frames from the video at regular intervals and visually inspect them
- Compare the generated content against the original requirements before declaring the task complete

Notice what these instructions do for you: they turn vague quality goals like "make a good video" into concrete observation procedures the agent can execute with tools it already has. You added no new capability — bash plus instructions turned a generator into a self-checking system. This is the evaluator-optimizer pattern from earlier in the course, with the agent playing both producer and grader and environment inspection supplying the grader's eyes.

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

The explicit attempt cap matters to you as the designer: verification loops need an exit, or an agent can polish forever.

## Benefits of Environment Inspection

When CLD can inspect its environment, several things improve:

- **Better progress tracking** — it can gauge how close it is to completing a task instead of guessing
- **Error handling** — unexpected results get detected while they are still cheap to correct, rather than compounding silently
- **Quality assurance** — output is verified against requirements before the task is called complete
- **Adaptive behavior** — the agent adjusts its approach based on what it observes, which is the entire advantage of agents over fixed workflows

## Practical Implementation

When you design your own agents, always ask: **"How will CLD know if this action worked?"** Whether you are working with files, APIs, or user interfaces, provide the tools and instructions that let CLD observe the results of its actions.

That might mean:

- Reading file contents before (and after) modifications
- Taking screenshots after UI interactions
- Checking API responses for the expected data, not just a success status
- Validating generated content against the original requirements

If you can't answer the question for some action, that action is a liability: either add an observation path, or constrain the agent so the action is only taken where failure is harmless or human-approved. Environment inspection is what transforms CLD from a blind executor of commands into an agent that can truly understand and adapt to its working environment — and it is mostly a design discipline on your side, not a model capability you wait for.

## Key takeaways

- Agents are blind by default; observation of results must be designed in, as Computer Use's screenshot-after-every-action demonstrates.
- Read before writing: ground every modification in the environment's actual current state.
- System prompts should mandate concrete verification procedures, turning quality goals into executable checks — with an attempt cap.
- Inspection buys progress tracking, error handling, quality assurance, and adaptivity.
- For every action tool, answer: how will CLD know this worked?

---

**Previous:** [Lesson 65: Agents and Tools](../65-agents-and-tools/README.md) · **Next:** [Lesson 67: Workflows vs Agents](../67-workflows-vs-agents/README.md) · [Back to Module 3 index](../../README.md)
