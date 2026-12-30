# Lesson 57: Defining Prompts

> **Source:** [Defining prompts on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/defining-prompts), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain what MCP prompts are and why servers publish them.
- Define a prompt with the SDK decorator, arguments, and message list.
- Build the project's `/format` command prompt.
- Test prompts in the inspector and see exactly what CLD will receive.

## The third primitive

Tools are model-controlled, resources are application-controlled, and prompts complete the set: they are **user-controlled**. A prompt is a pre-built, carefully engineered instruction template that the server publishes and the user explicitly invokes — typically as a slash command. The server author, who knows the domain and has tested what works, writes the prompt once; every user of every client connected to that server benefits.

The motivating comparison: a user typing "convert report.pdf to markdown" will get a decent result. The same user invoking a `/format` command backed by a specialist prompt — one that sets a role, states formatting rules, specifies which tools to use, and defines the expected output shape — gets a reliably better one. Prompt quality is a real variable in output quality, and most users will not invest in engineering a great prompt for a routine task. Prompts let the server author make that investment once, centrally.

## How prompts work mechanically

A prompt definition is a function that returns a list of messages — user and assistant turns — ready to send to CLD. Arguments declared on the function are filled in by the user (or the client) at invocation time and interpolated into the message text. The client asks the server for the prompt by name with argument values; the server returns the rendered messages; the client sends them to CLD as the start of a conversation. Because the return value is a message list rather than a single string, a prompt can include few-shot examples as prior assistant turns, not just instructions.

With the Python SDK the pattern mirrors tools:

```python
from mcp.server.fastmcp import FastMCP
from mcp.server.fastmcp.prompts import base

@mcp.prompt(
    name="format",
    description="Rewrites the contents of a document in Markdown format",
)
def format_document(
    doc_id: str = Field(description="Id of the document to format"),
) -> list[base.Message]:
    ...
```

The `base` module provides the message types (`base.UserMessage`, `base.AssistantMessage`). The name becomes the command users type; the description explains it in client UIs; `Field` descriptions document each argument, just as with tools.

## Building the format command

The project's prompt reformats a document as Markdown. A well-built version of the instruction text does several jobs at once — here is an original rendering of that idea:

```python
def format_document(doc_id: str = Field(description="Id of the document to format")) -> list[base.Message]:
    instructions = f"""
You are a document formatting specialist. Rewrite the document with id
"{doc_id}" using clean Markdown syntax.

- First read the document with the read_doc_contents tool.
- Add headings, lists, and tables wherever the content's structure calls for them.
- Preserve every fact and number; change presentation, not substance.
- Save the result with the edit_document tool.
- Reply with the final formatted document only, without commentary.
"""
    return [base.UserMessage(instructions)]
```

Study what this template encodes that a user's one-liner would not: a role, an explicit workflow (read, rewrite, save, reply), a preservation constraint, and an output contract (final document, no explanation). It also composes with the server's own tools — the prompt author knows `read_doc_contents` and `edit_document` exist because they built them, and can direct CLD to use them in sequence. That composition is a large part of the value: prompts are where a server's tools, resources, and domain knowledge get choreographed into a one-command workflow.

Note also what the prompt does not do: it does not embed the document's contents. CLD fetches them with the read tool, keeping the prompt small and always current. (Injecting content via a resource would be the alternative design; either works, and the choice mirrors the resource-versus-tool reasoning from the previous lesson.)

## Testing in the inspector

Open the inspector's Prompts tab, select `format`, supply a `doc_id`, and fetch the prompt. The inspector displays the exact messages that will be sent to CLD, with arguments interpolated — your chance to proofread the rendered instruction as the model will read it. Check that the document ID landed in the right place, that no template placeholders survived, and that the instructions are unambiguous. Prompt bugs are usually wording bugs, and reading the rendered output is how you catch them.

## Why prompts are worth publishing

- **Quality control** — you test and refine the wording before users depend on it, and fix it in one place.
- **Consistency** — every invocation starts from the same engineered instructions, so results are reproducible in character.
- **Specialization** — prompts encode domain knowledge specific to your server: its tools, its data shapes, its conventions.
- **Reusability** — any MCP client can surface your prompts; the investment travels with the server.

The corresponding obligation: publish only prompts that are genuinely good. A server's prompts should be high-quality, tested, and relevant to its purpose — a document server offering a formatting command makes sense; a grab-bag of generic prompts does not. Treat each prompt like a product feature with a maintenance cost, because wording that works today may need revisiting as models evolve.

## Key takeaways

- Prompts are user-invoked, server-authored instruction templates — the user-controlled primitive alongside model-controlled tools and application-controlled resources.
- A prompt function returns a list of messages; arguments are interpolated at invocation, and few-shot turns are possible.
- Good prompts encode role, workflow, constraints, and output contract, and choreograph the server's own tools.
- Verify rendered messages in the inspector's Prompts tab before shipping.

---

[← Previous: Accessing resources](../56-accessing-resources/README.md) · [Module index](../../README.md) · [Next: Prompts in the client →](../58-prompts-in-the-client/README.md)
