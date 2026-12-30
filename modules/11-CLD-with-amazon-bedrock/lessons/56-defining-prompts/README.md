# Lesson 56: Defining prompts

**Source:** [Defining prompts — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/defining-prompts)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example code and prompt text. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- What MCP prompts are: pre-written, parameterized instruction templates published by a server
- Why server-authored prompts beat improvised user prompts for recurring tasks
- Defining a prompt with the `@mcp.prompt` decorator, returning a list of messages
- Building a document-formatting prompt that orchestrates the server's own tools
- Testing prompts in the inspector before any client consumes them

MCP servers can define prompts — pre-written, high-quality instructions that clients can use instead of writing their own prompts from scratch. Think of prompts as carefully crafted templates that give better results than what users might write on their own. Tools give CLD capabilities and resources give it data; prompts give it *instructions*.

## Why Use Prompts?

Let's say you want CLD to reformat a document into markdown. You could just ask "Convert report.pdf to markdown" and it would work fine. But you'd probably get much better results with a thoroughly tested, detailed prompt that covers edge cases and gives specific formatting instructions — preserve tables, infer heading levels from structure, don't invent content, save the result back, show the final version without commentary.

The idea is simple: as MCP server developers, we can spend time crafting and testing really good prompts, then make them available to anyone using our server. Users get better results without having to become prompt engineering experts themselves. This makes prompts the user-facing primitive of MCP: tools are model-controlled, resources are application-controlled, and prompts are user-controlled — typically surfaced as slash commands the user explicitly chooses. You do the prompt engineering; the user just picks the command and fills in a parameter or two.

## Defining a Prompt

Prompts use a similar decorator pattern to tools and resources. Here's the basic structure:

```python
from mcp.server.fastmcp.prompts import base


@server.prompt(
    name="format",
    description="Rewrite a document's contents using Markdown formatting.",
)
def format_document(
    doc_id: str = Field(description="Identifier of the document to format"),
) -> list[base.Message]:
    # Return a list of messages
    ...
```

Two things to note. First, the function returns a list of messages that can be sent directly to CLD — not a string. This lets you build complex prompts with multiple user and assistant messages if needed, staging a workflow across turns; simple prompts return a single `base.UserMessage`. Second, remember to import the base module for message types (`from mcp.server.fastmcp.prompts import base`); forgetting it is the most common stumble in this lesson.

## Building the Format Prompt

For our document server, we'll create a prompt that reformats documents into markdown. The prompt needs to:

- Take a document ID as input
- Use the read_doc_contents tool to get the document
- Reformat it with proper markdown syntax
- Save the changes back to the document

Here's how the implementation looks:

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

Observe what the template is doing beyond the user's one-liner. It sequences the tools (read before edit), sets a fidelity constraint (presentation, not content), names the structural elements to introduce, and controls the output format (final document, no commentary). It also refers to the server's own tools by role, which is the specialization advantage: as the prompt author you know exactly which tools exist and how they behave, so your instructions can be precise instead of generic.

Parameter interpolation is plain string formatting — the `doc_id` the user supplies lands inside the instructions. Keep parameters few and well-described; every parameter is a question the client UI must ask the user.

## Testing the Prompt

Once you've defined your prompt, you can test it using the MCP Inspector. Start the inspector (`uv run mcp dev mcp_server.py`, or the npx variant), navigate to the Prompts tab, select your prompt, and provide the required parameters — enter a document ID such as `outlook.pdf` and generate.

The inspector will show you the generated messages that would be sent to CLD. You can verify that parameter interpolation works correctly and that your prompt contains all the necessary instructions, reading the final text exactly as CLD will receive it. This is the prompt equivalent of the tool tests from earlier: catch a missing instruction or a broken placeholder here, not in a live conversation.

## Key Benefits

- **Quality Control** — server authors can test and refine prompts before users see them
- **Consistency** — everyone gets the same high-quality prompt instead of improvising variations
- **Specialization** — prompts can be tailored to your server's specific domain and capabilities, and can assume its tools
- **Reusability** — multiple client applications can use the same well-crafted prompts; the prompt travels with the capability

Prompts are particularly valuable when your MCP server has a specific focus area — like document management, data analysis, or code generation. You can provide users with battle-tested prompts that leverage your server's tools effectively. A generic server gains little from them; a specialized one can encode its expertise as commands.

## Key takeaways

- MCP prompts are server-published, parameterized instruction templates, typically invoked by users as slash commands.
- Define them with `@mcp.prompt(name, description)`; parameters use `Field` descriptions, and the function returns `list[base.Message]`.
- Import message types from `mcp.server.fastmcp.prompts.base`.
- Good templates sequence the server's tools, state constraints, and control output format — the details users would not think to specify.
- Verify generated messages in the inspector's Prompts tab before wiring up a client.

---

**Previous:** [Lesson 55: Accessing resources](../55-accessing-resources/README.md) · **Next:** [Lesson 57: Prompts in the client](../57-prompts-in-the-client/README.md) · [Back to module overview](../../README.md)
