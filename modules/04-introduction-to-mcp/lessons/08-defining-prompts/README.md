# Lesson 8: Defining prompts

> **Source:** [Defining prompts — Introduction to Model Context Protocol, CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol/defining-prompts). These are original study notes written to mirror the lesson, with equivalent code written from scratch; they are not Anthropic's lesson text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Explain what MCP prompts are and why server-authored templates beat ad-hoc user instructions.
- Describe the `/format` workflow from the user's point of view.
- Define a prompt with the `@mcp.prompt()` decorator, arguments via `Field`, and a return value of message objects.
- Compose prompt text that interpolates arguments, directs tool use, and constrains the response shape.
- Test a prompt in the Inspector and verify the interpolated messages.
- Judge which prompts belong on a server: specialized, domain-shaped workflows.

Tools give CLD actions to choose. Resources give your application data to supply. Prompts are the third primitive: pre-built, high-quality instruction templates your server publishes, so your users do not have to write instructions from scratch.

## Why Use Prompts?

Your users can already ask for almost anything directly. "Reformat report.pdf in markdown" is a reasonable request, and it will get a decent result.

Decent is not the ceiling. As the server author, you can invest in a thoroughly tested, specialized version of that instruction. You handle the edge cases, you encode the house style, and you evaluate it across many documents. Every user of every connected client then inherits that quality for free.

That is the point of prompts: prompting expertise becomes infrastructure, not folklore passed between users.

Control sets prompts apart, just as it did for the other primitives. A prompt is **user-controlled**. Nothing runs until a person deliberately invokes it.

So give prompts the workflows a person should consciously start, such as formatting, summarizing, or generating a report. Leave the steps CLD should improvise mid-task to tools.

## Building a Format Command

Your example adds a format command to the document server. Put yourself in your user's seat:

1. You type `/` and see the available commands.
2. You select `format` and specify a document ID.
3. CLD receives your server's pre-built prompt, reads the document, and reformats it.
4. You get clean markdown back, with headers, lists, and tables where they help.

Notice what you did not do. You wrote no instructions, specified no markdown conventions, and explained nothing about saving the result. You named a workflow and a target, and the template supplied everything else.

## Defining Prompts

You define a prompt with the same decorator pattern you used for tools and resources. One extra import gives you the message types:

```python
from mcp.server.fastmcp.prompts import base

@mcp.prompt(
    name="format",
    description="Rewrite a document's contents using Markdown formatting.",
)
def format_document(
    doc_id: str = Field(description="Id of the document to format"),
) -> list[base.Message]:
    instructions = f"""
Rewrite the document identified below so it uses clean Markdown.

<document_id>
{doc_id}
</document_id>

First read the document with the read_doc_contents tool. Then restructure
it: add headings where topics change, convert enumerations to bullet or
numbered lists, and use tables where the content is genuinely tabular.
Preserve every fact from the original; change presentation, not substance.

Save the result with the edit_document tool. When you are done, reply with
the final document text only, without commentary about what you changed.
"""
    return [base.UserMessage(instructions)]
```

Take the definition apart piece by piece.

Your `name="format"` is what users invoke, so keep it short, memorable, and command-like. In the client, it will surface as `/format`.

Your `description` tells users, and client interfaces, what the command does, so they can choose it confidently from a list.

Your arguments work exactly as they did in tools. Typed parameters with `Field` descriptions become the prompt's declared inputs. Here you have one: the document ID.

Your return value is a list of messages, in this case a single `base.UserMessage` holding the fully interpolated instructions. Those messages are what get sent to CLD when someone invokes your prompt.

Now read your template text closely, because that is where your expertise lives. You state the goal. You delimit the interpolated argument in tags, so CLD cannot confuse the ID with the surrounding instructions. You prescribe a workflow: read first, restructure, then save with the edit tool. You set quality criteria, headings at topic changes, lists for enumerations, tables only where the content is tabular, and substance preserved. And you constrain the reply to the final text only, with no commentary.

A user typing one line would specify almost none of that. Your template specifies all of it, every time, identically.

Notice, too, that your prompt directs tool use. Prompts, tools, and resources do not compete for the same job. A prompt is a script that orchestrates the other primitives, and your format workflow relies on the read and edit tools from Lesson 3, sequenced reliably by the template.

### Multi-message prompts

Returning a list is not ceremony. You can return several messages, mixing user and assistant turns, to stage a more elaborate conversation.

For example, you might open with a user message stating the task, follow with a canned assistant message establishing tone or format, and close with a user message carrying the specifics.

Most prompts need only one user message, as yours does. Whatever you return is sent to CLD as the conversation, so design it as carefully as any conversation you were about to start.

## Testing Your Prompts

Verify your prompt in the Inspector before your users rely on it. Follow the workflow from Lesson 4, this time on the **Prompts** tab.

Select the `format` prompt and supply a document ID. The Inspector shows you exactly which messages will be sent to CLD, with your argument interpolated into the template.

That preview catches the characteristic prompt bugs: a variable that failed to interpolate, instructions that turn ambiguous around a real ID, or formatting that collapses in transit.

Read the final text with fresh eyes, as CLD will receive it. If you could not follow it unambiguously, CLD cannot either.

## Key Benefits

Publish a prompt and you gain four things:

- **Consistency.** Every invocation uses the same tested instructions, so your results stay reliable across users and occasions.
- **Expertise.** You encode domain knowledge once, house style, review criteria, or report structure, from the people who actually have it.
- **Reusability.** Any client connected to your server can offer the same commands. Your workflow is not trapped inside one product's interface.
- **Maintenance.** You improve the prompt in one place, and every client and user gets the improvement, with no client release required.

Aim your prompts at your server's domain, where they work best. A document server offers formatting, summarizing, and analyzing. A data-analysis server offers report generation and visualization.

Generic prompts that could belong anywhere usually belong nowhere. Your value comes from your specific knowledge of the system and its workflows.

Set your bar accordingly: craft and test prompts so well that your users prefer them to writing their own instructions.

## Key takeaways

- MCP prompts are server-published instruction templates, invoked deliberately by users — the user-controlled primitive.
- They beat ad-hoc instructions because the author can craft, test, and evaluate them once for everyone.
- Define with `@mcp.prompt(name=..., description=...)`; arguments use `Field` as in tools; return a list of `base.Message` objects, typically one `base.UserMessage`.
- Good template text states the goal, delimits interpolated values, sequences tool use, sets quality criteria, and constrains the reply.
- Verify in the Inspector's Prompts tab, checking the interpolated messages exactly as CLD will receive them.
- Publish prompts specialized to your server's domain; consistency, expertise, reusability, and single-point maintenance are the payoff.

---

**Previous:** [Lesson 7: Accessing resources](../07-accessing-resources/README.md) · **Next:** [Lesson 9: Prompts in the client](../09-prompts-in-the-client/README.md) · [Module overview](../../README.md)
