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

## The third primitive

Tools are actions CLD chooses. Resources are data the application supplies. **Prompts** are the third primitive: pre-built, high-quality instruction templates that a server publishes for clients to use, instead of every user writing instructions from scratch.

The key insight is that users *can* already ask for almost anything directly. "Reformat report.pdf in markdown" is a perfectly reasonable request and will get a decent result. But decent is not the ceiling. A server author can invest in a thoroughly tested, specialized version of that instruction — one that handles edge cases, encodes house style, and has been evaluated across many documents — and every user of every connected client inherits that quality for free. Prompts are how prompting expertise becomes infrastructure rather than folklore.

Control is the distinguishing feature again: a prompt is **user-controlled**. Nothing runs until a human deliberately invokes it. That makes prompts the right home for workflows a person should consciously start — formatting, summarizing, generating a report — as opposed to steps the model should improvise mid-task.

## The `/format` command

The lesson's example adds a format command to the document server. From the user's seat, the workflow is:

1. Type `/` and see the available commands.
2. Select `format` and specify a document ID.
3. CLD receives the server's pre-built prompt, reads the document, and reformats it.
4. The result is clean markdown — headers, lists, tables where they help.

Note what the user did *not* do: write instructions, specify markdown conventions, or explain how to save the result. They named a workflow and a target. Everything else came from the template.

## Defining the prompt

Prompts use the same decorator pattern as tools and resources. One extra import provides the message types:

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

Anatomy of the definition:

- **`name="format"`** is what users invoke — short, memorable, command-like. In the client it will surface as `/format`.
- **`description`** tells users (and client UIs) what the command does, so they can choose it confidently from a list.
- **Arguments** work exactly as in tools: typed parameters with `Field` descriptions become the prompt's declared inputs. Here there is one, the document ID.
- **The return value** is a list of messages, here a single `base.UserMessage` containing the fully interpolated instructions. Those messages are what get sent to CLD when the prompt is invoked.

Look at what the template text itself is doing, because this is where the expertise lives. It states the goal, delimits the interpolated argument in tags so the model cannot confuse the ID with surrounding instructions, prescribes a workflow (read first, then restructure, then save via the edit tool), sets quality criteria (headings at topic changes, lists for enumerations, tables only where tabular, preserve substance), and constrains the reply shape (final text only, no commentary). A user typing one line would specify almost none of that; the template specifies all of it, every time, identically.

Also notice the composition: the prompt *directs tool use*. Prompts, tools, and resources are not alternatives competing for the same job — a prompt is a script that orchestrates the other primitives. The format workflow needs the read and edit tools from Lesson 3, and the template is what reliably sequences them.

## Multi-message prompts

Returning a list is not ceremony. A prompt can contain several messages, mixing user and assistant turns, to set up more elaborate conversation flows — for example, a user message stating the task, a canned assistant message establishing tone or format, and a follow-up user message with the specifics. Most prompts need only one user message, but the mechanism is there when a workflow benefits from a staged exchange. Whatever you return is sent to CLD as the conversation, so design it as you would design any conversation you were about to start.

## Testing in the Inspector

Before users rely on a prompt, verify it in the Inspector (Lesson 4's workflow, now on the **Prompts** tab). Select the `format` prompt, supply a document ID, and the Inspector shows exactly which messages will be sent to CLD, with your argument interpolated into the template.

This preview catches the characteristic prompt bugs: a variable that did not interpolate, instructions that read ambiguously once a real ID is in place, formatting that collapses in transit. It also lets you read the final text with fresh eyes — the same text the model will receive — and judge whether *you* could follow it unambiguously. If you cannot, neither can CLD.

## Why prompts are worth publishing

- **Consistency.** Every invocation uses the same tested instructions, so results are reliable across users and occasions.
- **Expertise.** Domain knowledge — house style, review criteria, report structure — is encoded once by the people who have it.
- **Reusability.** Any client application connected to the server can offer the same commands; the workflow is not trapped in one product's UI.
- **Maintenance.** Improve the prompt in one place and every client and user gets the improvement, with no client release required.

Prompts work best when they are specialized to the server's domain. A document server offers formatting, summarizing, and analyzing; a data-analysis server offers report generation and visualization. Generic prompts that could belong anywhere usually belong nowhere — the value comes from the server author's specific knowledge of the system and its workflows. The bar to aim for: prompts so well crafted and tested that users prefer them to writing their own instructions.

## Key takeaways

- MCP prompts are server-published instruction templates, invoked deliberately by users — the user-controlled primitive.
- They beat ad-hoc instructions because the author can craft, test, and evaluate them once for everyone.
- Define with `@mcp.prompt(name=..., description=...)`; arguments use `Field` as in tools; return a list of `base.Message` objects, typically one `base.UserMessage`.
- Good template text states the goal, delimits interpolated values, sequences tool use, sets quality criteria, and constrains the reply.
- Verify in the Inspector's Prompts tab, checking the interpolated messages exactly as CLD will receive them.
- Publish prompts specialized to your server's domain; consistency, expertise, reusability, and single-point maintenance are the payoff.

---

**Previous:** [Lesson 7: Accessing resources](../07-accessing-resources/README.md) · **Next:** [Lesson 9: Prompts in the client](../09-prompts-in-the-client/README.md) · [Module overview](../../README.md)
