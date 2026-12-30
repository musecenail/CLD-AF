# Lesson 9: Prompts in the client

> **Source:** [Prompts in the client — Introduction to Model Context Protocol, CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol/prompts-in-the-client). These are original study notes written to mirror the lesson, with equivalent code written from scratch; they are not Anthropic's lesson text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Implement `list_prompts()` and `get_prompt()` on your client wrapper.
- Explain how arguments travel from the client into the server's prompt function and get interpolated.
- Use slash commands in the CLI, including the selection keystrokes and their quirk.
- Describe the full prompt workflow from authoring on the server to messages arriving at CLD.
- Say what makes a prompt worth publishing: quality, testing, and relevance to the server's purpose.

## Completing the client

Your `MCPClient` wrapper already lists and calls tools (Lesson 5) and reads resources (Lesson 7). The final piece is prompts: the client must be able to **discover** which prompts the server offers, so the interface can present them as commands, and **retrieve** a specific prompt with its variables filled in, so the resulting messages can be sent to CLD. Two methods, mirroring the tool pair's discovery-then-invocation rhythm.

## Listing prompts

Discovery first:

```python
async def list_prompts(self) -> list[types.Prompt]:
    response = await self.session().list_prompts()
    return response.prompts
```

The shape should feel familiar by now: delegate to the session, unwrap the result, return the list. Each `Prompt` entry describes an available prompt — its name, its description, and the arguments it expects — which is everything a client needs to render a command menu and, once a command is chosen, to know what inputs to collect. As with tools, the client does not hard-code what exists; it asks the server, so connecting a different server changes the available commands with no client code changes.

## Getting a prompt with arguments

Retrieval is where interpolation happens:

```python
async def get_prompt(
    self, prompt_name: str, args: dict[str, str]
) -> list[types.PromptMessage]:
    response = await self.session().get_prompt(prompt_name, args)
    return response.messages
```

You pass the prompt's name and a dictionary of argument values. On the server, those values are delivered to the prompt function as keyword arguments — matching the parameter names declared with `Field` in Lesson 8 — the function builds its template with the values interpolated, and the returned messages travel back to the client. The wrapper unwraps and returns just the message list, ready to hand to CLD as the conversation.

Concretely: the `format` prompt expects a `doc_id`. To format the plan document, the client calls `get_prompt("format", {"doc_id": "plan.md"})`, and back come the formatting instructions with `plan.md` woven into exactly the places the template put it. The client never sees the template itself, only the finished messages — the server's prompting craft stays on the server, and clients consume results. That encapsulation is what allows prompt improvements to ship server-side and benefit every client immediately.

Argument values are strings in this interface, which fits how users supply them (typed or picked from a list) and how templates consume them (interpolated into text). If a workflow needs structured input, the convention is to pass it as a string the template knows how to present, keeping the prompt interface uniformly textual.

## Testing in the CLI

With both methods in place, prompts surface in the chatbot as slash commands. Type `/` and the available prompts appear as a command list — populated by `list_prompts()`. Highlight `format` with the arrow keys, then press **space**, not Enter, to move on to choosing a document; the document list appears, you highlight one, and then press Enter to run it.

That keystroke detail is a real quirk of the course CLI worth knowing before it bites: pressing Enter before a document is highlighted crashes the app. So the reliable sequence is slash, arrow to the command, space, arrow to the document, Enter. (In a production client you would fix that crash; in the course project, knowing the dance is enough.)

Once you confirm, the application calls `get_prompt` with the chosen document ID, receives the interpolated messages, and sends them to CLD. CLD now has both the formatting instructions and the document ID, and it proceeds to use the available tools — reading the document, then editing it — exactly as the template directs. Watch that sequence and you are seeing all three primitives compose: a user-invoked prompt scripting model-invoked tools, with resources having supplied context earlier in the session.

## The prompt workflow, whole

Stepping back, the lifecycle of a prompt looks like this:

1. **Author and evaluate** a prompt that is relevant to the server's functionality — relevant being the operative word; prompts earn their place by encoding domain-specific workflow knowledge.
2. **Define it on the server** with the `@mcp.prompt` decorator, declaring its arguments.
3. **Clients request it whenever needed** — discovery via listing, retrieval by name.
4. **Client-supplied arguments become keyword arguments** in the prompt function.
5. **The function returns formatted messages**, ready for the model, with variables interpolated.

The result is a reusable, parameterized instruction set: consistent in structure and quality, customizable through its variables. That combination is precisely what complex workflows need — the guarantee that CLD receives properly structured instructions every single time, without depending on each user to reconstruct them.

Quality bar, restated from the server side: prompts should be high-quality, well-tested, and relevant to the server's purpose. The client machinery in this lesson is deliberately thin; all the value sits in what the server author put into the template. A client that faithfully delivers a mediocre prompt has still delivered a mediocre prompt — which is why Lesson 8's craft and Inspector testing matter as much as this lesson's plumbing.

## Where this leaves the client

Your wrapper now covers the full primitive set:

| Method | Primitive | Purpose |
|--------|-----------|---------|
| `list_tools()` / `call_tool()` | Tools | Discover actions; execute CLD's chosen calls |
| `read_resource()` | Resources | Fetch application-chosen context by URI |
| `list_prompts()` / `get_prompt()` | Prompts | Discover commands; retrieve interpolated messages |

That symmetry is the protocol's design showing through: three primitives, each with discovery and use, each with a different controller. The final lesson reviews how to choose among them.

## Key takeaways

- `list_prompts()` discovers the server's prompts for display as commands; `get_prompt(name, args)` retrieves one with variables interpolated.
- Argument values become keyword arguments in the server's prompt function; the client receives finished messages, never the raw template.
- In the CLI: `/`, arrow to `format`, **space** (not Enter) to pick a document, then Enter — Enter too early crashes the course app.
- The workflow runs author → define with `@mcp.prompt` → client requests → arguments interpolate → messages go to CLD.
- Prompts should be high-quality, well-tested, and relevant to the server's domain; the client's job is faithful delivery.

---

**Previous:** [Lesson 8: Defining prompts](../08-defining-prompts/README.md) · **Next:** [Lesson 10: MCP review](../10-mcp-review/README.md) · [Module overview](../../README.md)
