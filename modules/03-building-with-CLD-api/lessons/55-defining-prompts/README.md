# Defining Prompts

> **Source:** [Defining prompts on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/defining-prompts) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain what MCP prompts are and why server-provided prompts beat ad-hoc user requests.
- Define a parameterized prompt with the `@mcp.prompt` decorator returning message objects.
- Build a document-formatting prompt that composes with the server's existing tools.
- Test prompt generation in the inspector before wiring up the client.

## The third primitive

Tools let CLD act; resources let the application fetch data. **Prompts** complete the trio: they let the server publish pre-built, carefully crafted instructions that clients can offer to users. A prompt is essentially a tested template — a set of user and assistant messages, possibly parameterized — that encodes the server author's expertise about how to get good results for a task the server supports.

The motivation is quality and consistency. A user who wants a document converted to Markdown might type a one-line request and get a serviceable result. But a prompt authored by the server's developers can do much better: it can specify the formatting rules, the structure to produce, how to handle tables and headings, which tools to use to apply the edit, and exactly what the final response should contain. Users *can* accomplish the task on their own; the prompt exists so they reliably get the best version of it without having to discover the magic wording themselves. Every consumer of the server benefits from the same tuned instructions, and improvements to the prompt propagate to all of them at once.

## How prompts work

A prompt definition has three parts: a **name** (how clients and users refer to it, often surfaced as a slash command), a **description** (so users understand what it does), and a **function** that returns a list of messages. The function may accept parameters — supplied by the client at request time — and interpolate them into the template. When a client requests the prompt with arguments, the server runs the function and returns the finished messages, ready to send to CLD as the start of a conversation.

Note the direction of control: prompts are **user-controlled**. Nothing runs until a user (through the client UI) explicitly selects one. That distinguishes them from tools, which the model invokes, and aligns them with resources, which the application fetches — prompts are the primitive for workflows a human deliberately kicks off.

## Building a format prompt

The project's example is a `format` prompt that rewrites a document as well-structured Markdown. It needs the SDK's base message types:

```python
from mcp.server.fastmcp.prompts import base


@server.prompt(
    name="format",
    description="Rewrite a document's contents as clean, structured Markdown.",
)
def format_document(
    doc_id: str = Field(description="ID of the document to reformat"),
) -> list[base.Message]:
    instructions = f"""
    Reformat the document with ID "{doc_id}" using Markdown syntax.

    - Read the current contents first if you need them.
    - Add headings, bullet points, and tables wherever they clarify structure.
    - Apply the result with the edit_document tool.
    - When finished, reply with the final version of the document only,
      without explaining your changes.
    """
    return [base.UserMessage(instructions)]
```

Several design choices are packed into this small function:

- **The parameter is the variable part.** Only the document ID changes between invocations; everything else — the formatting guidance, the workflow, the output contract — is fixed, tested text. Parameterization is what makes one prompt serve every document.
- **The prompt composes with tools.** It instructs CLD to apply the edit via the server's own `edit_document` tool. Prompts and tools from the same server are designed together: the prompt knows what capabilities exist and orchestrates them. (A fuller version might also direct CLD to read the document first via `read_doc_contents`.)
- **The output contract is explicit.** "Reply with the final version only, without explaining your changes" removes ambiguity about what the user will see. Vague prompts produce rambling responses; specifying the deliverable is most of the craft.
- **Messages, not strings.** Returning `list[base.Message]` — here a single `UserMessage` — means a prompt can also include assistant messages, for example to prime CLD with an example exchange. The client receives a conversation fragment it can send as-is.

## Testing in the inspector

Before building client support, verify the prompt in the MCP Inspector's **Prompts** section. Select `format`, supply a document ID such as `outlook.pdf`, and fetch the prompt. The inspector displays the generated messages — you should see one user-role message with the ID interpolated into the instructions. This confirms the template renders correctly and the message structure is what you expect, isolated from any client or model behavior. Try a second ID to confirm interpolation is genuinely parameterized and not accidentally hard-coded.

## Writing prompts worth publishing

The lesson's guidance on prompt quality generalizes well:

- **Stay central to the server's purpose.** A document server's prompts should be about documents; generic prompts add noise to every client's UI.
- **Be detailed and specific.** The entire value proposition over a user's one-liner is precision — formatting rules, workflow steps, output shape.
- **Test across inputs.** A prompt tuned on one document may misbehave on another; exercise it with varied parameters before shipping.
- **Describe clearly.** The description is what users see when choosing; it should say what happens, not how it is implemented.
- **Design with your tools and resources in mind.** Prompts that orchestrate the server's other primitives deliver workflows, not just wording.

A good test for whether a prompt earns its place: could a typical user, typing freehand, reliably get this result? If yes, the prompt adds little. If the result depends on expertise the server author has and users generally do not, the prompt is doing its job.

## Key takeaways

- MCP prompts are server-published, parameterized message templates that encode tested expertise for tasks central to the server's purpose.
- Define them with `@mcp.prompt(name=..., description=...)`; the function returns `list[base.Message]`, with client-supplied arguments interpolated in.
- Prompts are user-controlled — explicitly selected, often as slash commands — unlike model-invoked tools.
- Design prompts to compose with the server's tools and to state an explicit output contract.
- Verify rendering and interpolation in the inspector's Prompts section before building client support.

---

**Previous:** [Lesson 54: Accessing resources](../54-accessing-resources/README.md) · **Next:** [Lesson 56: Prompts in the client](../56-prompts-in-the-client/README.md) · [Back to module overview](../../README.md)
