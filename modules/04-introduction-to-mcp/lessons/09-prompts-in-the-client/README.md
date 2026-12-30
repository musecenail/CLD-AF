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

Your `MCPClient` wrapper already lists and calls tools from Lesson 5, and reads resources from Lesson 7. Prompts are the final piece.

Your client needs two abilities. It must discover which prompts your server offers, so your interface can present them as commands. And it must retrieve one prompt with its variables filled in, so you can send the resulting messages to CLD.

You will add one method for each, mirroring the discovery-then-invocation rhythm you used for tools.

## Implementing List Prompts

Start with discovery:

```python
async def list_prompts(self) -> list[types.Prompt]:
    response = await self.session().list_prompts()
    return response.prompts
```

The shape should feel familiar by now. You delegate to the session, unwrap the result, and return the list.

Each `Prompt` entry describes one available prompt: its name, its description, and the arguments it expects. That is everything your client needs to render a command menu and, once your user picks a command, to know which inputs to collect.

Notice what you do not do: hard-code what exists. As with tools, your client asks the server. Connect a different server and your available commands change with no client code changes from you.

## Getting Individual Prompts

Retrieval is where interpolation happens:

```python
async def get_prompt(
    self, prompt_name: str, args: dict[str, str]
) -> list[types.PromptMessage]:
    response = await self.session().get_prompt(prompt_name, args)
    return response.messages
```

You pass the prompt's name and a dictionary of argument values. On the server, those values reach the prompt function as keyword arguments, matching the parameter names you declared with `Field` in Lesson 8.

Your server-side function then builds its template with the values interpolated, and the finished messages travel back to your client. Your wrapper unwraps the response and returns just the message list, ready to hand to CLD as the conversation.

Make it concrete. Your `format` prompt expects a `doc_id`, so to format the plan document your client calls:

```python
messages = await client.get_prompt("format", {"doc_id": "plan.md"})
```

Back come the formatting instructions with `plan.md` woven into exactly the places your template put it.

Your client never sees the template itself, only the finished messages. Your prompting craft stays on the server, and your clients consume results. That encapsulation is what lets you ship prompt improvements server-side and benefit every client immediately.

One detail to note: argument values are strings in this interface. That fits how your users supply them, typed or picked from a list, and how your templates consume them, interpolated into text. If a workflow needs structured input, pass it as a string your template knows how to present, and keep the prompt interface uniformly textual.

## Testing Prompts in Action

With both methods in place, prompts surface in your chatbot as slash commands. Type `/` and the available prompts appear as a command list, populated by `list_prompts()`.

Highlight `format` with the arrow keys. Then press **space**, not Enter, to move on to choosing a document. The document list appears, you highlight one, and only then do you press Enter to run it.

Learn that keystroke detail before it bites you. In the course CLI, pressing Enter before a document is highlighted crashes the app. Your reliable sequence is slash, arrow to the command, space, arrow to the document, Enter. In a production client you would fix that crash; in this project, knowing the dance is enough.

Once you confirm, your application calls `get_prompt` with the chosen document ID, receives the interpolated messages, and sends them to CLD.

CLD now has both the formatting instructions and the document ID. It proceeds to use the available tools, reading the document and then editing it, exactly as your template directs.

Watch that sequence closely. You are seeing all three primitives compose: a user-invoked prompt scripting model-invoked tools, with resources having supplied context earlier in your session.

## How Prompts Work

Step back and trace the full lifecycle of a prompt:

1. You author and evaluate a prompt relevant to your server's functionality. Relevant is the operative word, because prompts earn their place by encoding domain-specific workflow knowledge.
2. You define it on the server with the `@mcp.prompt` decorator, declaring its arguments.
3. Your clients request it whenever they need it, discovering prompts by listing and retrieving one by name.
4. The arguments your client supplies become keyword arguments in your prompt function.
5. Your function returns formatted messages, ready for the model, with its variables interpolated.

What you get is a reusable, parameterized instruction set: consistent in structure and quality, customizable through its variables. That combination is exactly what complex workflows need. CLD receives properly structured instructions every single time, without depending on each user to reconstruct them.

Hold yourself to the quality bar from the server side. Your prompts should be high-quality, well-tested, and relevant to your server's purpose.

Your client machinery in this lesson is deliberately thin, because all the value sits in what you put into the template. A client that faithfully delivers a mediocre prompt has still delivered a mediocre prompt. That is why the craft and Inspector testing from Lesson 8 matter as much as this lesson's plumbing.

Your wrapper now covers the full primitive set:

| Method | Primitive | Purpose |
|--------|-----------|---------|
| `list_tools()` / `call_tool()` | Tools | Discover actions; execute CLD's chosen calls |
| `read_resource()` | Resources | Fetch application-chosen context by URI |
| `list_prompts()` / `get_prompt()` | Prompts | Discover commands; retrieve interpolated messages |

That symmetry is the protocol's design showing through: three primitives, each with discovery and use, each with a different controller. Your final lesson reviews how you choose among them.

## Key takeaways

- `list_prompts()` discovers the server's prompts for display as commands; `get_prompt(name, args)` retrieves one with variables interpolated.
- Argument values become keyword arguments in the server's prompt function; the client receives finished messages, never the raw template.
- In the CLI: `/`, arrow to `format`, **space** (not Enter) to pick a document, then Enter — Enter too early crashes the course app.
- The workflow runs author → define with `@mcp.prompt` → client requests → arguments interpolate → messages go to CLD.
- Prompts should be high-quality, well-tested, and relevant to the server's domain; the client's job is faithful delivery.

---

**Previous:** [Lesson 8: Defining prompts](../08-defining-prompts/README.md) · **Next:** [Lesson 10: MCP review](../10-mcp-review/README.md) · [Module overview](../../README.md)
