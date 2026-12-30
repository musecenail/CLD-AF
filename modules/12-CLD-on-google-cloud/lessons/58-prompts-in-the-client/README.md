# Lesson 58: Prompts in the Client

> **Source:** [Prompts in the client on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/prompts-in-the-client), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Implement `list_prompts` and `get_prompt` on the client wrapper.
- Explain how prompt arguments are interpolated by the server.
- Invoke a prompt as a slash command in the CLI and trace what happens next.
- Describe the separation between prompt logic on the server and execution in the client.

## Completing the client

The client wrapper now handles tools (list and call) and resources (read). Prompts are the last primitive to wire up, and they follow the same discover-then-invoke pattern: list what the server offers so the UI can present commands, then fetch a specific prompt with argument values when the user picks one.

## Listing prompts

```python
async def list_prompts(self):
    result = await self.session().list_prompts()
    return result.prompts
```

As with `list_tools`, the wrapper unwraps the result and returns the prompts themselves — each with its name, description, and declared arguments. The CLI uses this list to populate its slash-command menu: type `/` and the available prompts appear as commands, with descriptions to help the user choose. Discovery-driven UI is the payoff of the protocol design; add a prompt to the server and it shows up in the client with no client code change.

## Getting a prompt with arguments

```python
async def get_prompt(self, prompt_name: str, args: dict[str, str]):
    result = await self.session().get_prompt(prompt_name, args)
    return result.messages
```

The interesting part is the argument dictionary. When the server defined the `format` prompt, its `doc_id` parameter became an interpolation variable. The client supplies values — `{"doc_id": "report.pdf"}` — and the server renders the complete prompt with those values substituted into the template. What comes back is `result.messages`: a list of user/assistant messages forming a conversation ready to send to CLD as-is.

Note where rendering happens: on the server. The client never sees the raw template, only the finished messages. That keeps prompt logic — wording, structure, few-shot examples — entirely server-side, where the author can revise it without shipping client updates. The client's job is transport and presentation: collect argument values from the user, fetch the rendered messages, hand them to CLD.

Argument values are strings in this interface, which fits the slash-command interaction model: everything the user types after the command name is text, parsed into named arguments by the client UI.

## Testing through the CLI

With both methods implemented, run the chatbot and type `/`. The prompt commands appear; highlight `format` with the arrow keys and press **space** — not Enter — to move on to choosing a document. (In the course project, pressing Enter before selecting a document crashes the app; highlight a document first, then press Enter. It is a starter-project quirk worth knowing so you do not mistake it for your own bug.) The sequence then runs:

1. The client retrieves the `format` prompt with your chosen `doc_id` interpolated.
2. The rendered messages go to CLD as the conversation start.
3. CLD follows the prompt's workflow, calling the read and edit tools through the client as instructed.
4. The formatted document comes back as the reply.

Watch the tool calls during step 3: this is the choreography the prompt was designed to produce, triggered by a two-word command. Compare the result quality and consistency with asking for the same thing in free text — that difference is the argument for server-published prompts.

## The separation of concerns

Step back and the architecture is clean:

- **The server** owns prompt logic: templates, arguments, wording, and the workflow they encode, alongside the tools and resources those workflows use.
- **The client** owns presentation and transport: menus, argument collection, fetching rendered messages, and running the conversation with CLD.
- **CLD** owns execution: reasoning through the prompt and calling tools as directed.
- **The user** owns intent: choosing the command and its arguments.

Because each layer is independent, a better prompt ships by updating the server, a better UI ships by updating the client, and neither disturbs the other. Prompts, in this light, are pre-built workflows — reusable, tested combinations of a server's tools and resources — exposed as simple commands. That is the standard to hold your own prompts to: high-quality, well-tested, and relevant to the server's purpose, or not published at all.

## Key takeaways

- `list_prompts` drives the slash-command menu; `get_prompt(name, args)` returns server-rendered messages ready for CLD.
- Arguments are interpolated on the server, keeping prompt logic server-side and clients thin.
- In the CLI, select the command with space, choose the document, then Enter.
- Prompts complete the client: tools, resources, and prompts now all flow through the wrapper.

## Edge cases to handle

A few client-side details separate a demo from a dependable implementation. If the user picks a prompt but supplies no argument, the client should ask for the missing value rather than sending an empty string to the server and letting the rendered prompt fail confusingly. If `get_prompt` returns an error — unknown prompt name, missing required argument — surface it in the UI with the server's message instead of crashing the chat loop. And cache the prompt list per connection, refreshing it on reconnect: prompts change when the server updates, and a stale menu offering a removed command is a needless papercut. These are small behaviors, but they are exactly where user trust in slash commands is won or lost.

---

[← Previous: Defining prompts](../57-defining-prompts/README.md) · [Module index](../../README.md) · [Next: MCP review →](../59-mcp-review/README.md)
