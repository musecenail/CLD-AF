# Lesson 57: Prompts in the client

**Source:** [Prompts in the client — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/prompts-in-the-client)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example code. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- Completing the client wrapper with prompt support: `list_prompts` and `get_prompt`
- How argument interpolation works when a prompt is retrieved
- The slash-command user experience in the CLI, including its keyboard details
- The full author-to-user workflow for MCP prompts

The final step in building our MCP client is implementing prompt functionality. This allows us to list all available prompts from the server and retrieve specific prompts with variables interpolated into them. Your wrapper already handles tools (discovery and execution) and resources (reading by URI); prompts complete the trio, and both operations follow the established thin-wrapper pattern over the SDK session.

## Implementing List Prompts

The `list_prompts` method is straightforward. We call the session's list prompts method and return the prompts:

```python
async def list_prompts(self) -> list[types.Prompt]:
    result = await self._session.list_prompts()
    return result.prompts
```

Discovery mirrors `list_tools` exactly — call the session, unwrap the result. Each returned `Prompt` carries the name, description, and argument definitions the server declared, and that metadata is what your client UI renders: the name becomes the slash command, the description becomes the help text beside it, and the arguments tell the UI what to ask the user for. In the document project there is one prompt, `format`, taking a `doc_id` — but your client code is generic and would list ten prompts just as happily.

## Getting Individual Prompts

The `get_prompt` method is more interesting because it handles argument interpolation. When we request a specific prompt, we pass arguments that get injected into the prompt function. For example, if our server has a "format" prompt that expects a `doc_id` parameter, that value gets passed through and interpolated into the actual prompt text.

```python
async def get_prompt(
    self, prompt_name: str, args: dict[str, str]
) -> list[types.PromptMessage]:
    result = await self._session.get_prompt(prompt_name, args)
    return result.messages
```

The method returns messages that form a conversation ready to be fed directly into CLD — here, a single user message with the document ID woven into the formatting instructions, which your application appends to its history and sends to CLD on Bedrock like any other turn.

Note the division of labor. Your client never sees the template and never does string substitution; you supply values and receive ready-to-send messages. The server owns the wording, which is precisely the quality-control argument from the previous lesson — improve the template server-side and every client benefits on its next fetch, with no client update. Argument values travel as strings, matching how a UI collects them, so if a prompt needs structured input, the template function is responsible for parsing and validating what it receives — one more reason to keep prompt parameters few and simple.

## Testing Prompts in Action

When you run the client and type a forward slash, you'll see available prompts as commands, with their descriptions — `/format` and its one-line summary. The interaction details matter:

1. Highlight a prompt like "format".
2. Press the space bar, not Enter, to list the documents. Space confirms the command and moves to argument entry; the CLI then lists the documents (sourced from the resources work earlier) for you to pick from.
3. Highlight a document, then press Enter to execute.

The system then:

- Takes the prompt with the document ID interpolated
- Feeds it directly to CLD as a user message
- CLD receives both the instructions and the document ID
- CLD uses available tools to fetch the document content, and the edit tool to save the reformatted version
- CLD responds with the reformatted result

That's the full workflow the template encoded, triggered by two keystrokes. Pressing Enter at step 2 instead of space is the classic fumble: it submits prematurely rather than advancing to the argument picker.

## How Prompts Work

Prompts define a set of user and assistant messages that can be used by the client. These prompts should be high quality, well-tested, and relevant to the overall purpose of your MCP server.

The workflow is:

1. Write and evaluate a prompt relevant to your MCP server's purpose — write it, test it against real cases, refine it
2. Define the prompt inside your MCP server using the `@mcp.prompt` decorator, declaring its parameters
3. Your client can request that prompt at any time, discovering it through `list_prompts` and surfacing it in the UI, typically as a slash command
4. When requesting the prompt, provide arguments that get passed as keyword arguments to the prompt function
5. The function uses those arguments to customize the prompt content, and the client forwards the resulting messages to the model

This system creates reusable, parameterized prompts that can be shared across different clients and use cases, making your MCP server more versatile and powerful. Because the template lives with the server, the same battle-tested prompt is shared across every client and use case.

## Key takeaways

- `list_prompts` discovers a server's prompts and their argument definitions for your UI; `get_prompt(name, args)` returns interpolated, ready-to-send messages.
- The client supplies argument values; the server owns the template wording and does the interpolation.
- In the CLI, `/` lists prompts; press space (not Enter) to move to argument selection, then Enter to run.
- The lifecycle runs author → define in server → discover → invoke with arguments → interpolate → send to CLD.

---

**Previous:** [Lesson 56: Defining prompts](../56-defining-prompts/README.md) · **Next:** [Lesson 58: MCP review](../58-mcp-review/README.md) · [Back to module overview](../../README.md)
