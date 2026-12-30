# Defining Prompts

> **Source:** [Defining prompts on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/defining-prompts) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain what MCP prompts are and why server-provided prompts beat ad-hoc user requests.
- Define a parameterized prompt with the `@mcp.prompt` decorator returning message objects.
- Build a document-formatting prompt that composes with the server's existing tools.
- Test prompt generation in the inspector before wiring up the client.

You've now seen two of MCP's three primitives: tools, which let CLD act, and resources, which let your application fetch data. In this lesson you'll add the third — prompts. A prompt lets your server publish instructions you've already worked out and tested, so clients can offer them to users instead of expecting everyone to write effective wording from scratch. Think of each one as a template that carries your expertise about a task your server exists to support.

## Why Use Prompts?

Say you want a document reformatted as Markdown. A user could simply type a one-line request to convert `report.pdf`, and CLD would probably produce something serviceable. But compare that with instructions you've refined yourself: explicit rules for headings, lists, and tables, a defined workflow for applying the edit, and a clear statement of what the final reply should contain. The second version wins on both quality and consistency.

That's the insight to hold onto. Users *can* get these tasks done unaided — a prompt isn't unlocking something impossible. What it does is spare them from having to discover the wording that works reliably. Every client that connects to your server offers the same tuned instructions, and when you improve them, the improvement reaches all of those clients at once.

## How Prompts Work

When you define a prompt, you're really defining a set of user and assistant messages. A client asks your server for the prompt, your server returns that list of messages, and the client can send them straight to CLD as the opening of a conversation.

The pieces you'll put together look like this:

- You declare the prompt with the `@mcp.prompt()` decorator.
- You give it a **name**, which is how clients and users refer to it — often surfaced as a slash command — and a **description**, so users can tell what it does before choosing it.
- Your function returns the list of messages that make up the prompt, and it can accept parameters the client supplies at request time, interpolating them into the template before returning it.
- The prompts you publish should earn their place: high quality, thoroughly tested, and tied to what your server is actually for.

Pay attention to who is in control, too. A prompt is **user-controlled** — nothing happens until someone explicitly picks it in the client interface. That sets prompts apart from tools, which the model invokes on its own initiative, and puts them closer to resources, which your application fetches. Prompts are the primitive for workflows a person deliberately kicks off.

## Building a Format Command

Your example prompt, named `format`, rewrites a document as clean, structured Markdown. Start by importing the SDK's base message types:

```python
from mcp.server.fastmcp.prompts import base
```

Then define the prompt function itself:

```python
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

A few design choices are packed into this short function, and each one generalizes. First, the parameter is the only variable part: the document ID changes from one invocation to the next, while the formatting guidance, the workflow, and the output requirements stay fixed, tested text. That parameterization is what lets a single prompt serve every document on your server.

Second, notice that your prompt composes with your tools. It tells CLD to apply the rewrite through your server's own `edit_document` tool — and a fuller version might also point CLD at `read_doc_contents` to fetch the original first. Prompts and tools from the same server are meant to be designed together: the prompt knows which capabilities exist and orchestrates them.

Third, the output contract is explicit. Asking for the final version only, with no explanation of the changes, removes any ambiguity about what the user will see. Vague instructions produce rambling replies; specifying the deliverable is most of the craft.

Finally, you return messages rather than a bare string — here, a list holding one `base.UserMessage`. That shape leaves room to include assistant messages as well, for instance to prime CLD with an example exchange, and it means the client receives a conversation fragment it can send as-is.

## Testing Your Prompts

Before you build any client support, verify your prompt in the MCP Inspector. Open its **Prompts** section, select `format`, and supply a document ID such as `outlook.pdf`. The inspector shows you the messages your server generates — you should see a single message with the user role, your instructions inside it, and the ID interpolated where it belongs.

That check isolates the template from everything downstream: it confirms your variables land correctly and the message structure matches what you expect, before any client or model behavior enters the picture. Try a second ID while you're there, just to prove the interpolation is genuinely parameterized rather than accidentally hard-coded.

## Best Practices

When you create prompts for your own servers, keep these habits in mind:

- **Stay central to your server's purpose.** A document server's prompts should be about documents; generic prompts just add noise to every client's interface.
- **Be detailed and specific.** Your entire advantage over a user's one-liner is precision — formatting rules, workflow steps, output shape — so write instructions, not vague requests.
- **Test across inputs.** A prompt tuned against one document may misbehave on another, so exercise it with varied parameters before you ship it.
- **Describe clearly.** The description is what users read when choosing, so say what will happen, not how it's implemented.
- **Design with your tools and resources in mind.** A prompt that orchestrates your server's other primitives delivers a workflow, not just wording.

Here's a useful test for whether a prompt earns its place: could a typical user, typing freehand, reliably get this result? If so, your prompt adds little. If the result depends on expertise you have as the server's author and users generally don't, then the prompt is doing exactly its job.

## Key takeaways

- MCP prompts are server-published, parameterized message templates that encode tested expertise for tasks central to the server's purpose.
- Define them with `@mcp.prompt(name=..., description=...)`; the function returns `list[base.Message]`, with client-supplied arguments interpolated in.
- Prompts are user-controlled — explicitly selected, often as slash commands — unlike model-invoked tools.
- Design prompts to compose with the server's tools and to state an explicit output contract.
- Verify rendering and interpolation in the inspector's Prompts section before building client support.

---

**Previous:** [Lesson 54: Accessing resources](../54-accessing-resources/README.md) · **Next:** [Lesson 56: Prompts in the client](../56-prompts-in-the-client/README.md) · [Back to module overview](../../README.md)
