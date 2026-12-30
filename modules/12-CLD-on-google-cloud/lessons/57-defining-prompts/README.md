# Lesson 57: Defining Prompts

> **Source:** [Defining prompts on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/defining-prompts), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain what MCP prompts are and why servers publish them.
- Define a prompt with the SDK decorator, arguments, and message list.
- Build the project's `/format` command prompt.
- Test prompts in the inspector and see exactly what CLD will receive.

Prompts in an MCP server let you ship ready-made, high-quality instructions that clients can offer instead of asking each user to write their own from scratch. Picture them as carefully built templates that tend to beat whatever a user would improvise on the spot.

## Why Use Prompts?

Say you want CLD to reformat a document as Markdown. A user could simply type a request like "convert report.pdf to markdown" and get a decent result. They would likely get a much better one from a specialist prompt you designed and tested for exactly that job — one that sets a role, states the formatting rules, names the tools to use, and pins down the shape of the output.

That is the core idea. Users can usually get these tasks done on their own, but prompt quality is a real variable in output quality, and most people will not invest in engineering a great prompt for a routine task. You, as the server author, know the domain and can test what works. Prompts let you make that investment once, centrally, and every user of every client connected to your server benefits.

Prompts also complete the set of MCP primitives. Tools are model-controlled, resources are application-controlled, and prompts are **user-controlled**: the user explicitly invokes one, typically as a slash command.

## How Prompts Work

A prompt defines a set of user and assistant messages that a client can use directly. When a client requests a prompt by name, passing values for its arguments, your server renders the messages and returns them as a list, ready to send straight to CLD as the start of a conversation.

Arguments declared on the function are filled in by the user, or by the client, at invocation time and interpolated into the message text. And because the return value is a message list rather than a single string, a prompt can carry few-shot examples as prior assistant turns, not just instructions.

With the Python SDK, the pattern mirrors tools:

```python
@mcp.prompt(
    name="format",
    description="Rewrites the contents of a document in Markdown format",
)
def format_document(
    doc_id: str = Field(description="Id of the document to format"),
) -> list[base.Message]:
    # Return a list of messages
    ...
```

The name becomes the command users type. The description explains it in client UIs. Each `Field` description documents an argument, just as with tools.

## Building a Format Command

Here is a practical example. You will create a format command so users can type `/format doc_id` to reformat any document into Markdown syntax.

The implementation builds detailed instructions for CLD and returns them as a user message. Here is an original rendering of that idea:

```python
def format_document(
    doc_id: str = Field(description="Id of the document to format"),
) -> list[base.Message]:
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

Study what this template encodes that a user's one-liner would not: a role, an explicit workflow (read, rewrite, save, reply), a preservation constraint, and an output contract — the final document, with no explanation of the changes. It also composes with your server's own tools. You know `read_doc_contents` and `edit_document` exist because you built them, so you can direct CLD to use them in sequence. That composition is a large part of the value: prompts are where a server's tools, resources, and domain knowledge get choreographed into a one-command workflow.

Note what the prompt does not do: it does not embed the document's contents. CLD fetches them with the read tool, which keeps the prompt small and always current. Injecting the content through a resource would be the alternative design; either works, and the choice mirrors the resource-versus-tool reasoning from the previous lesson.

## Testing Your Prompts

You can test prompts with the MCP Inspector. Go to the Prompts tab, select `format`, supply a `doc_id`, and fetch the prompt.

The inspector shows you exactly which messages will be sent to CLD, with your parameters interpolated into the prompt text. That is your chance to proofread the rendered instruction the way the model will read it. Check that the document ID landed in the right place, that no template placeholders survived, and that the instructions are unambiguous. Prompt bugs are usually wording bugs, and reading the rendered output is how you catch them.

## Key Benefits

- **Quality control** — you can test and refine the wording before users depend on it, and fix it in one place.
- **Consistency** — every invocation starts from the same engineered instructions, so users get reliable results in character every time.
- **Specialization** — prompts encode domain knowledge specific to your server: its tools, its data shapes, its conventions.
- **Reusability** — any MCP client can surface your prompts, so the investment travels with the server.

## Implementation Details

Do not forget to import the `base` module, which provides the message types such as `base.UserMessage` and `base.AssistantMessage`:

```python
from mcp.server.fastmcp import FastMCP
from mcp.server.fastmcp.prompts import base
```

Publish only prompts that are genuinely good. Yours should be high quality, well tested, and relevant to your server's overall purpose. In this document management example, a formatting prompt makes perfect sense, because the server specializes in document operations. A grab-bag of generic prompts would not. Treat each prompt like a product feature with a maintenance cost, since wording that works today may need revisiting as models evolve.

## Key takeaways

- Prompts are user-invoked, server-authored instruction templates — the user-controlled primitive alongside model-controlled tools and application-controlled resources.
- A prompt function returns a list of messages; arguments are interpolated at invocation, and few-shot turns are possible.
- Good prompts encode role, workflow, constraints, and output contract, and choreograph the server's own tools.
- Verify rendered messages in the inspector's Prompts tab before shipping.

---

[← Previous: Accessing resources](../56-accessing-resources/README.md) · [Module index](../../README.md) · [Next: Prompts in the client →](../58-prompts-in-the-client/README.md)
