# Prompts in the Client

> **Source:** [Prompts in the client on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/prompts-in-the-client) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Implement `list_prompts()` and `get_prompt()` in the MCP client wrapper.
- Explain how prompt arguments flow from the client into the server-side prompt function.
- Use prompts from the CLI as slash commands, including argument selection.
- Recap prompt design best practices from the client's perspective.

## Completing the client

The server now exposes all three primitives — tools, resources, and the `format` prompt — and the client wrapper already handles tools and resources. This lesson adds the final pair of methods so the CLI can discover prompts and fetch them with arguments filled in. The pattern will feel familiar: thin async delegations to the session, unwrapping the result into the part the application needs. That consistency is itself a design feature of MCP; once you have implemented one primitive's client methods, the others follow the same shape.

## Listing prompts

Discovery comes first. `list_prompts()` asks the server what prompts it offers:

```python
async def list_prompts(self) -> list[types.Prompt]:
    result = await self.session().list_prompts()
    return result.prompts
```

Each returned prompt definition includes its name, description, and argument specifications — everything the CLI needs to render prompts as selectable commands and to know what inputs to collect for each. Just as the tool list is fetched before offering tools to CLD, the prompt list is fetched so the interface can present choices to the user. The difference is the audience: tool definitions are for the model, prompt definitions are for the human.

## Getting a prompt with arguments

When the user selects a prompt and supplies its arguments, `get_prompt()` retrieves the rendered messages:

```python
async def get_prompt(
    self, prompt_name: str, args: dict[str, str]
) -> list[types.PromptMessage]:
    result = await self.session().get_prompt(prompt_name, args)
    return result.messages
```

The `args` dictionary carries the parameter values — for the format prompt, something like `{"doc_id": "plan.md"}`. On the server side, those entries are passed as keyword arguments into the prompt function, which interpolates them into its template. What comes back is the finished list of messages, ready to feed into CLD as the opening of a conversation. The client does no templating of its own; rendering is the server's job, which keeps the prompt's wording under the server author's control even as clients multiply.

This argument mechanism is what makes prompts flexible rather than canned. The structure and expertise are fixed by the author; the specifics — which document, which target, which options — come from the user at invocation time. A prompt with no arguments is a fixed instruction set; a parameterized prompt is a small workflow with inputs, and the client's responsibility is simply to collect and forward them faithfully. Argument names must match what the server-side function expects, which is why the prompt definitions returned by `list_prompts()` include argument metadata: the client can build its input collection from the definition instead of hard-coding knowledge of each prompt.

## Using prompts in the CLI

With both methods implemented, prompts surface in the chatbot as **slash commands**. Typing `/` lists the available prompts; selecting `format` prompts for its argument, with document IDs offered for completion. The interaction details in this project's CLI are worth noting because they are easy to trip over: highlight a prompt with the arrow keys, then press **space** — not Enter — to reveal its argument options; highlight an option before pressing Enter to send. Pressing Enter too early, before an option is chosen, crashes the app in the starter code. Small UX sharp edges like this are common in teaching projects; the important thing is the flow they enable:

1. The user selects a prompt (`/format`).
2. The CLI collects the required argument (which document).
3. The client fetches the rendered messages from the server, arguments interpolated.
4. Those messages go to CLD, which executes the workflow — reading and editing the document via tools — and returns the reformatted result.

Watching the output is the verification step: a properly Markdown-structured document, produced without you having written any of the formatting instructions yourself, confirms the whole chain — discovery, argument passing, server-side rendering, and tool composition — works together.

## Prompt best practices, revisited

The lesson closes by restating the authoring guidance, now visible from the consuming side:

- **Relevance:** prompts should serve the server's core purpose, because every one appears in every client's UI.
- **Testing:** render prompts with varied arguments (inspector first, then the real client) before relying on them.
- **Specificity:** clear, detailed instructions are the value over freehand user requests.
- **Tool awareness:** prompts should be designed to work with the tools and resources the same server provides.
- **Argument design:** think about what inputs users will naturally have, and name parameters so clients can present them intelligibly.

## Section wrap-up

This lesson completes the section's build. The document server exposes tools CLD can call, resources the application can inject, and a prompt users can invoke; the client wrapper provides symmetric methods for all three — `list_tools`/`call_tool`, `read_resource`, `list_prompts`/`get_prompt`. The recurring shape is the real lesson: MCP standardizes how capabilities are published and consumed, so each new server you connect to, and each new primitive you adopt, fits patterns you already know. A short quiz on the section follows in the course; the next section turns to Anthropic's own applications built on these ideas.

## Key takeaways

- `list_prompts()` discovers prompt definitions for the UI; `get_prompt(name, args)` returns rendered messages with arguments interpolated server-side.
- Arguments travel as a dictionary and become keyword arguments to the server's prompt function — structure fixed by the author, specifics supplied by the user.
- In the CLI, prompts appear as slash commands; select with arrows, press space for argument options, highlight an option, then Enter.
- Client methods for all three primitives share one shape: thin async delegation to the session, unwrapping the useful part of the result.

---

**Previous:** [Lesson 55: Defining prompts](../55-defining-prompts/README.md) · **Next:** [Lesson 57: Anthropic apps](../57-anthropic-apps/README.md) · [Back to module overview](../../README.md)
