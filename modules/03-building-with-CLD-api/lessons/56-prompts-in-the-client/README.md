# Prompts in the Client

> **Source:** [Prompts in the client on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/prompts-in-the-client) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Implement `list_prompts()` and `get_prompt()` in the MCP client wrapper.
- Explain how prompt arguments flow from the client into the server-side prompt function.
- Use prompts from the CLI as slash commands, including argument selection.
- Recap prompt design best practices from the client's perspective.

Your server now publishes all three primitives — tools, resources, and the `format` prompt you defined in the last lesson — and your client wrapper already handles the first two. In this lesson you'll add the final pair of methods, so your CLI can discover the prompts a server offers and fetch one with its arguments filled in. As before, a prompt is a set of user and assistant messages your client can use directly, and it should be high quality, well tested, and relevant to what the server is for. The code you're about to write will feel familiar, and that consistency is deliberate: once you've implemented one primitive's client methods, the others follow the same shape.

## Implementing List Prompts

Discovery comes first. Your `list_prompts` method asks the server what prompts it offers and hands back the list:

```python
async def list_prompts(self) -> list[types.Prompt]:
    result = await self.session().list_prompts()
    return result.prompts
```

That's the whole implementation — a thin async delegation to the session, unwrapping the result down to the part your application needs. Each prompt definition you get back carries its name, its description, and the specifications for its arguments. That's everything your CLI needs to present prompts as selectable commands and to know what inputs to collect for each one, without hard-coding knowledge of any particular prompt.

Notice the parallel with tools, and the difference. You fetch the tool list so you can offer definitions to CLD; you fetch the prompt list so you can offer choices to the human. Same discovery pattern, different audience.

## Getting Individual Prompts

Once a user has picked a prompt and supplied its arguments, your `get_prompt` method retrieves the rendered messages:

```python
async def get_prompt(
    self, prompt_name: str, args: dict[str, str]
) -> list[types.PromptMessage]:
    result = await self.session().get_prompt(prompt_name, args)
    return result.messages
```

What comes back is the finished list of messages, ready to feed into CLD as the opening of a conversation. Your client does no templating of its own — rendering happens on the server, which keeps the prompt's wording under the server author's control even as the number of clients grows.

## How Prompt Arguments Work

The flexibility in this design comes from arguments. On the server side, your prompt function can accept parameters — your formatting prompt expects a `doc_id`:

```python
def format_document(doc_id: str):
    # the doc_id is interpolated into the instructions
```

When your client calls `get_prompt`, the dictionary you pass should contain the keys that function expects — for `format`, something like `{"doc_id": "plan.md"}`. The server passes those entries into the prompt function as keyword arguments, and the function interpolates them into its template, so dynamic content lands inside otherwise fixed instructions.

That split is what makes prompts flexible rather than canned. The structure and expertise are settled by the author; the specifics — which document, which target, which options — come from the user at invocation time. A prompt with no arguments is a fixed instruction set, while a parameterized prompt is a small workflow with inputs, and your client's responsibility is simply to collect those inputs and forward them faithfully. Because the argument names have to match what the server-side function expects, the argument metadata in the definitions from `list_prompts()` matters: your interface can build its input collection from the definition itself.

## Testing Prompts in the CLI

With both methods in place, you can try prompts end to end in your command-line interface, where they surface as slash commands. Type `/` and the available prompts appear. Then mind the interaction details, because they're easy to trip over in this project's CLI: highlight a prompt with the arrow keys, then press **space** — not Enter — to reveal its argument options, such as the document IDs. Highlight an option before you press Enter to send; pressing Enter too early, before an option is chosen, crashes the app in the starter code. Small UX sharp edges like that are common in teaching projects — what matters is the flow they enable:

1. You select a prompt, such as `/format`.
2. The CLI asks for the required argument — which document to format.
3. Your client fetches the rendered messages from the server, arguments already interpolated.
4. Those messages go to CLD, which carries out the workflow, using tools to fetch or edit the document as needed, and returns the reformatted result.

Watching that output is your verification step. A properly Markdown-structured document, produced without you having written any of the formatting instructions yourself, confirms the whole chain works together: discovery, argument passing, server-side rendering, and tool composition.

## Prompt Best Practices

The authoring guidance from the previous lesson is worth revisiting now that you can see it from the consuming side. When you create prompts for an MCP server:

- **Keep them relevant to the server's purpose,** because every prompt you publish shows up in every client's interface.
- **Test them thoroughly before deployment** — render them with varied arguments, in the inspector first and then through the real client, before you rely on them.
- **Use clear, specific instructions,** since that precision is the entire value over a freehand user request.
- **Design them to work with your available tools** — and resources — so a prompt orchestrates the server's other primitives instead of merely wording a request.
- **Consider what arguments users will need to provide,** choosing inputs people naturally have and naming parameters so clients can present them intelligibly.

Prompts bridge the gap between predefined functionality and dynamic user needs: they give CLD a structured starting point for a complex task while staying flexible through parameterization. That also completes this section's build. Your document server exposes tools CLD can call, resources your application can inject, and a prompt users can invoke, and your client wrapper offers symmetric methods for all three — `list_tools`/`call_tool`, `read_resource`, and now `list_prompts`/`get_prompt`. The recurring shape is the real lesson: MCP standardizes how capabilities are published and consumed, so each new server you connect to, and each new primitive you adopt, fits patterns you already know. A short quiz on the section follows in the course; the next section turns to Anthropic's own applications built on these ideas.

## Key takeaways

- `list_prompts()` discovers prompt definitions for the UI; `get_prompt(name, args)` returns rendered messages with arguments interpolated server-side.
- Arguments travel as a dictionary and become keyword arguments to the server's prompt function — structure fixed by the author, specifics supplied by the user.
- In the CLI, prompts appear as slash commands; select with arrows, press space for argument options, highlight an option, then Enter.
- Client methods for all three primitives share one shape: thin async delegation to the session, unwrapping the useful part of the result.

---

**Previous:** [Lesson 55: Defining prompts](../55-defining-prompts/README.md) · **Next:** [Lesson 57: Anthropic apps](../57-anthropic-apps/README.md) · [Back to module overview](../../README.md)
