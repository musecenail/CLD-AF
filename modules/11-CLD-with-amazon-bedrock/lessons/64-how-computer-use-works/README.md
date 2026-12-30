# Lesson 64: How computer use works

**Source:** [How computer use works — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/how-computer-use-works)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- Computer use as ordinary tool use with a different kind of tool
- A refresher on the standard tool-use loop
- The minimal computer tool schema you send and the detailed specification it expands into
- The execution environment: a containerized desktop your infrastructure drives on CLD's behalf
- Getting started with the reference implementation, including credential and port-binding safety details

Computer use in CLD works exactly like regular tool use — it's built on the same foundation you're already familiar with. The key difference is that instead of calling a weather API or database function, CLD is making requests to control a computer interface. CLD doesn't reach out and move a mouse; it emits tool-use requests, your infrastructure executes them against a desktop environment, and the results — usually screenshots — come back as tool results. Understanding that indirection is the key to both using computer use well and reasoning about its safety: every action passes through code you control, where it can be logged, constrained, or refused.

## Tool Use Refresher

Before diving into computer use, let's quickly review how standard tool use works. When you want CLD to use a tool, you send a request that includes both a user message and a tool schema. The tool schema describes the additional functionality you want to expose to CLD.

Here's the typical flow:

1. You send CLD a question along with available tool schemas
2. CLD analyzes the request and decides it needs to use a tool
3. CLD responds with a tool use request containing the tool name and required inputs
4. Your server executes the tool function and returns the result
5. You send the tool result back to CLD, which continues — answering, or requesting another tool

For example, if you ask about weather in San Francisco, CLD might call a `get_weather` function with the location parameter, your server fetches the weather data, and you return the result to CLD. Nothing in that loop is specific to weather: swap the function and you have database access, code execution, or — the case at hand — desktop control.

## Computer Use: Same Flow, Different Tool

Computer use follows this exact same pattern. The difference is in what the "tool" actually does — instead of fetching weather data, it simulates computer interactions like mouse clicks and keyboard input.

When you enable computer use, you send CLD a special tool schema that gets automatically expanded behind the scenes. What starts as a simple schema on your end — essentially a versioned tool type, such as `computer_20250124`, plus the display dimensions CLD should assume — becomes a comprehensive interface that tells CLD it can perform actions like:

- Mouse movements and clicks, with coordinates
- Keyboard input and key combinations
- Taking screenshots
- Scrolling and other interface interactions
- Parameters such as the action to perform, target coordinates, text to type, and durations for waits or drags

The tool schema you send is minimal, but it automatically converts into a detailed specification that includes all the computer interaction capabilities CLD needs. The display size you declare matters because coordinates are interpreted against it — screenshots returned to CLD and click coordinates it emits share that frame of reference, so the declared dimensions must match the actual desktop your environment renders.

## The Technical Implementation

To make computer use work, you need a computing environment that can programmatically execute the actions CLD requests. The reference implementation uses a Docker container running Firefox, along with code that can simulate keypresses and mouse movements — the usual X11 automation tooling — and capture screenshots.

When CLD decides to interact with the computer, it sends a tool use request just like any other tool. Your server receives this request and executes the corresponding action in the containerized environment — whether that's clicking a button, typing text, or taking a screenshot. The resulting screenshot returns as the tool result, CLD looks at the new state, and decides what to do next.

The important thing to understand is that CLD isn't directly controlling a computer. It's making tool requests, and your infrastructure translates those requests into actual computer interactions.

## Getting Started

You don't need to build this infrastructure from scratch. Anthropic provides a reference implementation that handles all the complex parts for you.

To set up computer use, you need:

1. A Docker runtime installed on your system
2. An AWS access key that can only call CLD on Bedrock
3. The reference implementation from the Anthropic quickstarts repository

Set it up with the guide's access key command and a Bedrock-only key, because CLD can read any key you pass in. A key scoped to Bedrock alone limits the damage if it's ever exposed inside the container.

Before you run the command:

- If your key has no session token, delete both `AWS_SESSION_TOKEN` lines.
- Add `127.0.0.1:` to all four ports to keep them local, as in `-p 127.0.0.1:5900:5900`, so the desktop and chat interfaces aren't reachable from your network.

Once you have these prerequisites, you can start the Docker container with a single command. This gives you access to the same interface shown in the demonstrations — a chat interface on the left where you can talk to CLD, and a browser environment on the right where CLD can interact with web pages and applications. The demo itself warns never to give access to sensitive accounts or data, which is worth taking literally.

The setup process is straightforward, and the full setup guide is available in the Anthropic quickstarts repository on GitHub. This reference implementation provides everything you need to start experimenting with CLD's computer use capabilities.

## Key takeaways

- Computer use is ordinary tool use: CLD requests actions, your infrastructure executes them, screenshots return as tool results.
- You send a minimal, versioned computer tool schema plus display size; it expands into the full action vocabulary CLD was trained to use.
- Declared display dimensions must match the real desktop, since coordinates and screenshots share that frame.
- The reference implementation runs a containerized desktop with Firefox; you don't build the glue yourself.
- Use a Bedrock-only AWS key, drop session-token lines if you have no token, and bind all ports to `127.0.0.1:`.

---

**Previous:** [Lesson 63: Computer use](../63-computer-use/README.md) · **Next:** [Lesson 65: Qualities of agents](../65-qualities-of-agents/README.md) · [Back to module overview](../../README.md)
