# Lesson 56: Defining prompts

**Source:** [Defining prompts — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/defining-prompts)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example code and prompt text. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- What MCP prompts are: pre-written, parameterized instruction templates published by a server
- Why server-authored prompts beat improvised user prompts for recurring tasks
- Defining a prompt with the `@mcp.prompt` decorator, returning a list of messages
- Building a document-formatting prompt that orchestrates the server's own tools
- Testing prompts in the inspector before any client consumes them

## The case for published prompts

Tools give CLD capabilities; resources give it data. **Prompts** give it *instructions* — carefully written, tested templates that a server publishes for the workflows it knows best. The motivation is quality asymmetry. A user who wants a document converted to markdown will type something like "convert report.pdf to markdown," and CLD will do a reasonable job. A server author who has run that task a hundred times knows the edge cases: preserve tables, infer heading levels from structure, do not invent content, save the result back, show the final version without commentary. Encoding that knowledge once, in a template every client can invoke, beats hoping each user rediscovers it.

This makes prompts the user-facing primitive of MCP. Tools are model-controlled, resources are application-controlled, and prompts are user-controlled — typically surfaced as slash commands the user explicitly chooses. The server author does the prompt engineering; the user just picks the command and fills in a parameter or two.

## Defining a prompt

The decorator pattern matches tools and resources. A prompt function takes typed, described parameters and returns a list of messages ready to send to CLD:

```python
from mcp.server.fastmcp.prompts import base


@server.prompt(
    name="format",
    description="Rewrite a document's contents using Markdown formatting.",
)
def format_document(
    doc_id: str = Field(description="Identifier of the document to format"),
) -> list[base.Message]:
    ...
```

Two things to note. First, the return type is a **list of messages**, not a string. That allows multi-turn templates — a user message, a primed assistant reply, a follow-up — when a workflow benefits from staging. Simple prompts return a single `base.UserMessage`. Second, the `base` module import (`from mcp.server.fastmcp.prompts import base`) provides the message types; forgetting it is the most common stumble in this lesson.

## Building the format prompt

The document server's prompt reformats a document into markdown. The workflow it encodes: identify the document, read it with the server's read tool, restructure it with proper markdown, save it back with the edit tool, and present the result. The template interpolates the document ID into instructions that walk CLD through exactly that:

```python
@server.prompt(
    name="format",
    description="Rewrite a document's contents using Markdown formatting.",
)
def format_document(
    doc_id: str = Field(description="Identifier of the document to format"),
) -> list[base.Message]:
    instructions = f"""
You are reformatting a document so it is written in clean Markdown.

The document to reformat has this ID: {doc_id}

First read the document with the read tool. Then rewrite it with proper
Markdown structure: headings where sections begin, bullet or numbered
lists where items are enumerated, and tables where data is tabular.
Preserve all of the original information; change presentation, not content.

Save the reformatted version back using the edit tool. When you are done,
reply with the final formatted document only, without explaining your edits.
"""
    return [base.UserMessage(instructions)]
```

Observe what the template is doing beyond the user's one-liner. It sequences the tools (read before edit), sets a fidelity constraint (presentation, not content), names the structural elements to introduce, and controls the output format (final document, no commentary). It also refers to the server's own tools by role, which is the specialization advantage: the prompt author knows exactly which tools exist and how they behave, so the instructions can be precise instead of generic.

Parameter interpolation is plain string formatting — the `doc_id` the user supplies lands inside the instructions. Keep parameters few and well-described; every parameter is a question the client UI must ask the user.

## Testing in the inspector

Start the inspector (`uv run mcp dev mcp_server.py`, or the npx variant) and open the **Prompts** tab. Your `format` prompt appears with a form for its parameter; enter a document ID such as `outlook.pdf` and generate. The inspector displays the exact message list the prompt produces, so you can verify interpolation and read the final instructions as CLD will receive them. This is the prompt equivalent of the tool tests from earlier: catch a missing instruction or a broken placeholder here, not in a live conversation.

## Why this primitive matters

- **Quality control** — prompts are crafted and tested by the server author before users ever see them.
- **Consistency** — every user gets the same proven instructions instead of improvising variations.
- **Specialization** — templates can assume the server's domain and tools, and say so explicitly.
- **Reusability** — any client connected to the server can offer the same commands; the prompt travels with the capability.

Prompts pay off most when a server has a focused domain — document management, data analysis, code generation — where the author genuinely knows the best way to ask. A generic server gains little; a specialized one can encode its expertise as commands.

## Key takeaways

- MCP prompts are server-published, parameterized instruction templates, typically invoked by users as slash commands.
- Define them with `@mcp.prompt(name, description)`; parameters use `Field` descriptions, and the function returns `list[base.Message]`.
- Import message types from `mcp.server.fastmcp.prompts.base`.
- Good templates sequence the server's tools, state constraints, and control output format — the details users would not think to specify.
- Verify generated messages in the inspector's Prompts tab before wiring up a client.

---

**Previous:** [Lesson 55: Accessing resources](../55-accessing-resources/README.md) · **Next:** [Lesson 57: Prompts in the client](../57-prompts-in-the-client/README.md) · [Back to module overview](../../README.md)
