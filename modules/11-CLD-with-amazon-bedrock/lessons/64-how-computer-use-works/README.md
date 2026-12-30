# Lesson 64: How computer use works

**Source:** [How computer use works — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/how-computer-use-works)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- Computer use as ordinary tool use with a different kind of tool
- A refresher on the standard tool-use loop
- The minimal computer tool schema you send and the detailed specification it expands into
- The execution environment: a containerized desktop your infrastructure drives on CLD's behalf
- Getting started with the reference implementation, including credential and port-binding safety details

## The core idea: same foundation

Computer use feels like a new capability, but mechanically it is the tool use you have used all course. CLD does not reach out and move a mouse. It emits tool-use requests, your infrastructure executes them against a desktop environment, and the results — usually screenshots — come back as tool results. Understanding that indirection is the key to both using computer use well and reasoning about its safety: every action passes through code you control, where it can be logged, constrained, or refused.

## Tool use refresher

The standard loop, with a weather tool as the example:

1. You send CLD a user message plus the schemas of the tools it may use.
2. CLD decides a tool is needed to answer.
3. CLD responds with a tool-use request: the tool name and its inputs (for example, `get_weather` with a location).
4. Your server executes the function and obtains the result.
5. You return the result to CLD, which continues — answering, or requesting another tool.

Nothing in that loop is specific to weather. Swap the function and you have database access, code execution, or — the case at hand — desktop control.

## The computer tool schema

Enabling computer use means including a special, deliberately minimal tool definition in your request: essentially a tool type (versioned, such as `computer_20250124`) plus the display dimensions CLD should assume. Behind the scenes that stub expands into a comprehensive specification describing the full action vocabulary:

- mouse movement and clicks, with coordinates;
- keyboard input, including key combinations;
- screenshots;
- scrolling and other interface interactions;
- parameters such as the action to perform, target coordinates, text to type, and durations for waits or drags.

You send the small schema; the platform supplies the detailed one CLD was trained to use. The display size you declare matters because coordinates are interpreted against it — screenshots returned to CLD and click coordinates it emits share that frame of reference, so the declared dimensions must match the actual desktop your environment renders.

## The execution environment

Something must turn tool requests into real input events. The reference implementation runs a Docker container containing a desktop environment with Firefox, plus the glue code that simulates keypresses and mouse movements (via the usual X11 automation tooling) and captures screenshots. The loop then runs exactly as the refresher described: CLD requests "click at (x, y)" or "type this text" or "screenshot"; your server executes it inside the container; the resulting screenshot returns as the tool result; CLD looks at the new state and decides the next action.

Two consequences follow. First, latency and cost scale with steps: every action is a model round-trip with an image attached, so computer use suits tasks measured in dozens of steps, not thousands. Second, your infrastructure is the enforcement point — you decide which environment CLD can touch, what network it can reach, and which actions are permitted.

## Getting started safely

You do not need to build this yourself; Anthropic's quickstarts repository contains a reference implementation with a full setup guide. Prerequisites:

1. A Docker runtime on your machine.
2. An AWS access key for calling CLD on Bedrock.
3. The reference implementation itself.

Two safety details in the setup deserve emphasis, because they are easy to skim past:

- **Use a Bedrock-only key.** CLD operating the desktop can read anything visible in the environment, including credentials passed into the container. Scope the key so that calling CLD on Bedrock is all it can do; a leaked or misused key then has minimal blast radius. Follow the guide's access-key command to create such a key.
- **Bind ports to localhost.** The container exposes several ports (for the chat UI, the desktop view, and related services). Prefix each port mapping with `127.0.0.1:` — for example `-p 127.0.0.1:5900:5900` — so the environment is reachable only from your machine, not from your network. If your key has no session token, also remove the `AWS_SESSION_TOKEN` lines from the command so stale or empty values are not passed through.

With that done, a single Docker command starts the environment: a chat panel on one side where you instruct CLD, and the browser desktop on the other where it acts — the same interface used in the previous lesson's QA demonstration, including its warning never to grant access to sensitive accounts or data.

## Key takeaways

- Computer use is standard tool use; the "tool" simulates desktop input and returns screenshots.
- You send a minimal versioned schema with display dimensions; it expands into the full action specification.
- Your infrastructure executes CLD's requests inside an isolated container — you are the enforcement point.
- Start from Anthropic's reference implementation; use a Bedrock-only AWS key and bind all ports to `127.0.0.1`.
- Cost and latency scale per step, so computer use fits dozens-of-steps tasks, not thousands.

---

**Previous:** [Lesson 63: Computer use](../63-computer-use/README.md) · **Next:** [Lesson 65: Qualities of agents](../65-qualities-of-agents/README.md) · [Back to module overview](../../README.md)
