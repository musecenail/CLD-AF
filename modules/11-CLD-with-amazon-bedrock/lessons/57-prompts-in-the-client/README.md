# Lesson 57: Prompts in the client

**Source:** [Prompts in the client — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/prompts-in-the-client)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example code. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- Completing the client wrapper with prompt support: `list_prompts` and `get_prompt`
- How argument interpolation works when a prompt is retrieved
- The slash-command user experience in the CLI, including its keyboard details
- The full author-to-user workflow for MCP prompts

## The last piece of the client

The client wrapper now handles tools (discovery and execution) and resources (reading by URI). Prompts complete the trio. The client needs two operations: enumerate the prompts a server offers, so the UI can present them as commands, and fetch a specific prompt with arguments filled in, so the resulting messages can be sent to CLD. Both follow the established thin-wrapper pattern over the SDK session.

## Listing prompts

Discovery mirrors `list_tools` exactly — call the session, unwrap the result:

```python
async def list_prompts(self) -> list[types.Prompt]:
    result = await self._session.list_prompts()
    return result.prompts
```

Each returned `Prompt` carries the name, description, and argument definitions the server declared. That metadata is what a client UI renders: the name becomes the slash command, the description becomes the help text beside it, and the arguments tell the UI what to ask the user for. In the document project there is one prompt, `format`, taking a `doc_id` — but the client code is generic and would list ten prompts just as happily.

## Getting a prompt with arguments

Retrieval is where interpolation happens. The client passes the prompt name and a dictionary of argument values; the server runs the prompt function with those values as keyword arguments, and returns the finished message list:

```python
async def get_prompt(
    self, prompt_name: str, args: dict[str, str]
) -> list[types.PromptMessage]:
    result = await self._session.get_prompt(prompt_name, args)
    return result.messages
```

Note the division of labor. The client never sees the template and never does string substitution; it supplies values and receives ready-to-send messages. The server owns the wording, which is precisely the quality-control argument from the previous lesson — improve the template server-side and every client benefits on its next fetch, with no client update. The returned messages form a conversation fragment (here, a single user message with the document ID woven into the formatting instructions) that the application appends to its history and sends to CLD on Bedrock like any other turn.

Argument values travel as strings, matching how a UI collects them. If a prompt needs structured input, the template function is responsible for parsing and validating what it receives — one more reason to keep prompt parameters few and simple.

## The slash-command experience

Run the CLI and type `/`. The available prompts appear as commands, with descriptions — `/format` and its one-line summary. The interaction details matter:

1. Highlight the `format` command.
2. Press **space**, not Enter. Space confirms the command and moves to argument entry; the CLI then lists the documents (sourced from the resources work earlier) for you to pick from.
3. Highlight a document and press **Enter** to execute.

Behind that keystroke sequence, the application calls `get_prompt("format", {"doc_id": <chosen>})`, receives the interpolated instructions, and sends them to CLD as a user message. CLD now holds both the detailed formatting instructions and the document ID; it uses the read tool to fetch the contents, the edit tool to save the reformatted version, and replies with the result — the full workflow the template encoded, triggered by two keystrokes. Pressing Enter at step 2 instead of space is the classic fumble: it submits prematurely rather than advancing to the argument picker.

## The prompt workflow, end to end

Stepping back, the lifecycle of an MCP prompt is:

1. **Author and evaluate** a prompt that fits the server's purpose — write it, test it against real cases, refine it.
2. **Define it in the server** with `@mcp.prompt`, declaring its parameters.
3. **Clients discover it** through `list_prompts` and surface it in their UI, typically as a slash command.
4. **Users invoke it with arguments**, which the client passes through `get_prompt`.
5. **The server interpolates** the arguments into the template and returns messages; the client forwards them to the model.

Because the template lives with the server, the same battle-tested prompt is shared across every client and use case that connects — a CLI today, an IDE extension or web app tomorrow — without copy-pasting instruction text into each codebase, where it would inevitably drift.

Two implementation details are worth carrying into your own clients. First, prompt discovery can be cached for the session: the list of commands rarely changes while the application runs, so fetching it once at startup and rendering the slash menu from memory keeps the UI instant. Second, validate arguments before calling `get_prompt` where you can — if a prompt requires a document ID and the user has not selected one, the UI should prompt for it rather than sending an empty value to the server and surfacing a protocol error. The server remains the authority on its template, but the client owns the experience of collecting its inputs, and a clean argument flow is most of what makes slash commands feel effortless.

## Key takeaways

- `list_prompts` discovers server prompts for the UI; `get_prompt(name, args)` fetches one with arguments interpolated server-side.
- The client supplies values and receives finished messages — it never sees or edits the template.
- In the CLI, `/` lists commands; space advances to argument selection, Enter executes.
- Prompts complete the client's coverage of all three MCP primitives: tools, resources, and prompts.

---

**Previous:** [Lesson 56: Defining prompts](../56-defining-prompts/README.md) · **Next:** [Lesson 58: MCP review](../58-mcp-review/README.md) · [Back to module overview](../../README.md)
