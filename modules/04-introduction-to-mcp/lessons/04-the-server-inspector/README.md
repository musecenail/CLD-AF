# Lesson 4: The server inspector

> **Source:** [The server inspector — Introduction to Model Context Protocol, CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol/the-server-inspector). These are original study notes written to mirror the lesson; they are not Anthropic's lesson text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Start the MCP Inspector against your server, with or without `uv`.
- Connect to the server in the Inspector UI and find the Tools, Prompts, and Resources tabs.
- Execute a tool by hand, supply its arguments, and read the success status and returned data.
- Test multi-step interactions (edit, then read back) and understand that server state persists between calls.
- Explain why testing the server in isolation beats debugging through a full application or the model.

You've built a server with two tools. Now, how do you know it actually works?

A server under development has two very different kinds of bugs. There are protocol-and-implementation bugs: a tool that throws, a schema that doesn't match the function, an argument the model can't fill in sensibly. And there are behavior bugs: the model picking the wrong tool or calling it with poor arguments.

If your only test harness is a full chat application, every failure is a mixture of both. You end up guessing which layer is at fault — tweaking a description and hoping, when the real problem was an exception in your code.

The Python MCP SDK ships a browser-based **Inspector** precisely to separate those layers. It acts as a manual MCP client: you connect it to your server, see exactly what the server advertises, and invoke tools, read resources, and preview prompts yourself, with no model and no application in the loop.

If it works in the Inspector, the server side is sound, and any remaining problem lives in descriptions, prompting, or client code. If it fails in the Inspector, you have a small, reproducible failure to fix.

## Starting the Inspector

Before you start, check two prerequisites:

- Your project's Python environment must be activated. Check the project README for the exact command for your setup.
- Node.js **22.19 or later** must be installed, because the Inspector's interface is a Node application even though your server is Python.

Then run:

```bash
mcp dev mcp_server.py
```

Here's one caveat. `mcp dev` uses `uv` to start your server. If you set the project up without `uv` — with plain `pip`, say — launch the Inspector directly with `npx` instead, telling it how to run the server:

```bash
npx @modelcontextprotocol/inspector mcp run mcp_server.py
```

Either way, the command starts the Inspector and prints a local URL beginning with `http://127.0.0.1:6274`. It may open your browser automatically. If not, copy the full printed URL into the browser yourself.

Use the full URL as printed rather than typing the bare address, since the printed one carries whatever the Inspector needs to connect you to the right session.

## Using the Inspector Interface

A version note first: the current Inspector is version 2, while the course video and screenshots show version 1. The layout differs, so navigate by landmarks rather than by matching the pictures:

- Your server appears as a **card with a switch**. Nothing is connected until you turn that switch on.
- Once connected, tabs for **Tools**, **Prompts**, and **Resources** become available.
- The Tools area combines a **listing** of the server's tools with a **testing panel** for the selected tool.

Flip the switch to start your server and connect. The status should change from "Disconnected" to "Connected".

If it doesn't, that itself is diagnostic: the server process likely failed to start, and the terminal running the Inspector is where the error will be visible. Fix startup errors there before anything else — no amount of UI clicking compensates for a server that won't launch.

## Testing Your Tools

Open the **Tools** tab. You should see the tools your server registered — in the course project, the document reader and the document editor from the previous lesson.

Selecting a tool shows its details: the name and description exactly as a client (and therefore CLD) will receive them, plus input fields generated from its argument schema.

Let's test the reader:

1. Select the `read_doc_contents` tool.
2. Enter a document ID in the `doc_id` field — one of the sample IDs, such as `deposition.md` in the course project.
3. Click **Execute Tool**.
4. Read the result panel: it shows both the success status and the actual data returned.

This round trip exercises the whole server path — discovery, argument validation, your function, and result formatting — with you playing the role CLD will later play.

It's also the fastest way to sanity-check your descriptions. Read them in the Inspector as if you were the model seeing them for the first time, because that is literally what they are.

Don't stop at the happy path. Enter an ID that doesn't exist and confirm you get the clear error your code raises, presented as a tool error rather than a hang or a blank result. Error behavior is part of your tool's contract, and the Inspector is where you verify it cheaply.

## Testing Tool Interactions

Single calls are necessary but not sufficient. Real usage is sequences.

The Inspector maintains your server's state between tool calls, because it's connected to one running server process — the same in-memory document dictionary persists across executions. That makes workflow tests straightforward:

1. Run the edit tool to change a passage in a document.
2. Immediately run the read tool on the same document.
3. Confirm the returned text reflects the edit.

If the edit silently did nothing — the classic exact-match failure, where the old text didn't match character-for-character — the read-back exposes it immediately. This edit-then-verify loop is the manual version of what CLD will do in conversation, and catching discrepancies here saves you from attributing them to the model later.

The same statefulness has a flip side to remember: restarting the server resets the in-memory documents to their initial contents. If a test result looks like your edit vanished, check whether the server process restarted between calls before suspecting your code.

## Development Workflow

With the Inspector in your loop, server development becomes tight and empirical:

- **Iterate quickly** on tool implementations: change code, reconnect, re-run.
- **Probe edge cases and error conditions** on demand — missing IDs, empty strings, passages that don't match.
- **Verify interactions and state management** across sequences of calls, not just isolated ones.
- **Debug in real time**, seeing the actual returned data instead of inferring it from a chat transcript.

The alternative — writing throwaway test scripts, or wiring the half-built server into a full application to see if it works — is slower, and mixes failure layers together.

Make the Inspector your first stop for every new tool, resource, and prompt you add in the coming lessons. Define it, inspect it, and only then involve the client and the model.

## Key takeaways

- The Inspector is a manual MCP client in the browser, letting you test a server without a full application or the model.
- Start it with `mcp dev mcp_server.py` (needs an activated environment, Node.js 22.19+, and `uv`), or via `npx @modelcontextprotocol/inspector mcp run mcp_server.py` without `uv`; it serves at a local `127.0.0.1:6274` URL.
- Connect with the switch on the server card; then use the Tools, Prompts, and Resources tabs (version 2 layout differs from older screenshots).
- Executing a tool shows success status and returned data; test error cases, not just successes.
- Server state persists between calls, so edit-then-read sequences verify real workflows — and a restart resets in-memory state.

---

**Previous:** [Lesson 3: Defining tools with MCP](../03-defining-tools-with-mcp/README.md) · **Next:** [Lesson 5: Implementing a client](../05-implementing-a-client/README.md) · [Module overview](../../README.md)
