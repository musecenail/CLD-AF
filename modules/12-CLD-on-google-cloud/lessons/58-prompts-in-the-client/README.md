# Lesson 58: Prompts in the Client

> **Source:** [Prompts in the client on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/prompts-in-the-client), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Implement `list_prompts` and `get_prompt` on the client wrapper.
- Explain how prompt arguments are interpolated by the server.
- Invoke a prompt as a slash command in the CLI and trace what happens next.
- Describe the separation between prompt logic on the server and execution in the client.

The last step in building your MCP client is prompt support. You will list the prompts the server offers, then fetch a specific one with its variables filled in. Your wrapper already handles tools (list and call) and resources (read); prompts follow the same discover-then-invoke pattern, so the UI can present commands first and fetch one when the user picks it.

## Implementing List Prompts

The `list_prompts` method is straightforward. Call the session's method and return the prompts it gives back:

```python
async def list_prompts(self) -> list[types.Prompt]:
    result = await self.session().list_prompts()
    return result.prompts
```

As with `list_tools`, you unwrap the result and hand back the prompts themselves, each with its name, description, and declared arguments. The CLI uses that list to build its slash-command menu: type `/` and the available prompts appear as commands, with descriptions to help you choose. This discovery-driven UI is the payoff of the protocol design. Add a prompt to the server and it shows up in the client with no client code change.

## Getting Individual Prompts

The `get_prompt` method is more interesting, because it handles argument interpolation. When you request a prompt, you pass arguments that get injected into the prompt function. If your server's `format` prompt expects a `doc_id`, you supply that value in the arguments dictionary:

```python
async def get_prompt(self, prompt_name: str, args: dict[str, str]):
    result = await self.session().get_prompt(prompt_name, args)
    return result.messages
```

What comes back is `result.messages`: a list of user and assistant messages forming a conversation you can feed directly into CLD, exactly as returned.

## How Prompt Arguments Work

When you define a prompt function in your MCP server, its parameters become interpolation variables. The dictionary you pass to `get_prompt` provides values for those parameters — `{"doc_id": "report.pdf"}`, say — and the server generates the complete prompt with your values substituted in the right places.

Notice where the rendering happens: on the server. Your client never sees the raw template, only the finished messages. That keeps prompt logic — wording, structure, few-shot examples — entirely server-side, where the author can revise it without shipping client updates. The client's job is transport and presentation: collect argument values from the user, fetch the rendered messages, and hand them to CLD.

Argument values are strings in this interface, which fits the slash-command model. Everything the user types after the command name is text, and the client UI parses it into named arguments.

## Testing the Implementation

Once both methods are in place, test prompts through the CLI. Run the chatbot and type a forward slash. The available prompts appear as commands. Highlight `format` with the arrow keys, then press the space bar — not Enter — to list the documents. Pressing Enter before you pick a document crashes the app in the course project, so highlight a document first and then press Enter. That is a starter-project quirk worth knowing, so you do not mistake it for your own bug.

From there, the system runs the sequence for you:

1. It retrieves the `format` prompt with your chosen `doc_id` interpolated.
2. It sends the complete, rendered prompt to CLD as the start of the conversation.
3. CLD follows the prompt's workflow, making the necessary tool calls through the client — reading the document, then editing it.
4. The formatted document comes back as the reply.

Watch the tool calls in step 3. That choreography is what the prompt was designed to produce, triggered by a two-word command. Compare the quality and consistency with asking for the same thing in free text; that difference is the argument for server-published prompts.

## Prompts in Practice

Prompts define reusable sets of user and assistant messages that clients can invoke. Hold yours to a clear standard: high-quality, well-tested, and relevant to your server's purpose, or not published at all. Think of each one as a pre-built workflow that combines your server's tools and resources to accomplish a specific task.

The design also gives you a clean separation of concerns:

- **The server** owns prompt logic: templates, arguments, wording, and the workflow they encode, alongside the tools and resources those workflows use.
- **The client** owns presentation and transport: menus, argument collection, fetching rendered messages, and running the conversation.
- **CLD** owns execution: reasoning through the prompt and calling tools as directed.
- **The user** owns intent: choosing the command and its arguments.

Because each layer is independent, a better prompt ships by updating the server and a better UI ships by updating the client, and neither disturbs the other. That is what makes sophisticated, multi-step workflows triggerable with simple commands.

A few client-side details separate a demo from a dependable implementation. If the user picks a prompt but supplies no argument, ask for the missing value rather than sending an empty string and letting the rendered prompt fail confusingly. If `get_prompt` returns an error — an unknown prompt name, a missing required argument — surface it in the UI with the server's message instead of crashing the chat loop. And cache the prompt list per connection, refreshing it on reconnect: prompts change when the server updates, and a stale menu offering a removed command is a needless papercut. Small behaviors, but exactly where user trust in slash commands is won or lost.

## Key takeaways

- `list_prompts` drives the slash-command menu; `get_prompt(name, args)` returns server-rendered messages ready for CLD.
- Arguments are interpolated on the server, keeping prompt logic server-side and clients thin.
- In the CLI, select the command with space, choose the document, then Enter.
- Prompts complete the client: tools, resources, and prompts now all flow through the wrapper.

---

[← Previous: Defining prompts](../57-defining-prompts/README.md) · [Module index](../../README.md) · [Next: MCP review →](../59-mcp-review/README.md)
