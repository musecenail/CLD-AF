# Defining Tools with MCP

> **Source:** [Defining tools with MCP on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/defining-tools-with-mcp) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Create an MCP server with the official Python SDK.
- Define tools with the `@mcp.tool` decorator instead of hand-written JSON schemas.
- Use type hints and Pydantic `Field` descriptions to generate schemas CLD can use.
- Implement read and edit tools over an in-memory document store, with clear error handling.
- Note the SDK version the project pins and why it matters for imports.

You'll find that building an MCP server gets a lot simpler once you lean on the official Python SDK. Without it, you'd be hand-writing a JSON schema for every tool — verbose, easy to get wrong, and disconnected from the Python function that actually does the work. With the SDK, you write ordinary annotated functions and let decorators and type hints carry the schema work for you. Your effort goes into the business logic; the SDK handles the wire.

In this lesson you'll build the document server from the setup lesson. It keeps its documents in memory and gives CLD two tools: one that reads a document's contents, and one that updates a document through find-and-replace.

## Setting Up the MCP Server

One version note before you touch any code: this project uses **version 1** of the MCP Python SDK, and its setup installs that version for you. If you scaffold your own project, pin it explicitly with `"mcp[cli]<2"`. Version 2 renamed the main server class from `FastMCP` to `MCPServer`, so the import you're about to see will fail on an unpinned latest install — a good reminder that your example code and your installed versions have to match.

Creating the server itself takes almost nothing. You give it a name — how it identifies itself to clients — and, in this project, a log level of `ERROR` so routine chatter doesn't pollute your CLI's output:

```python
from mcp.server.fastmcp import FastMCP
from pydantic import Field

server = FastMCP("DocumentMCP", log_level="ERROR")
```

Your documents live in a plain Python dictionary that maps document IDs to their text — a deposition, a report, financials, an outlook, a plan, a spec. In a production server you'd reach for a database or a document service; here the dictionary keeps your focus where it belongs. And because the store is in-memory and module-level, edits you make through tools persist for the life of the server process and vanish on restart — exactly the behavior the later testing lessons rely on.

```python
documents = {
    "deposition.md": "...",
    "report.pdf": "...",
    "financials.docx": "...",
    "outlook.pdf": "...",
    "plan.md": "...",
    "spec.txt": "...",
}
```

## Tool Definition with Decorators

Here's where the SDK earns its keep. Instead of authoring lengthy JSON schemas by hand, you'll define each tool as a Python function and mark it with a decorator. The decorator plus your type hints are enough for the SDK to derive the schema, validate inputs, and speak the protocol — turning what used to be a verbose chore into code that reads like the function it is.

## Creating the Document Reader Tool

Your first tool lets CLD read any document by its ID. The decorator takes the tool's public **name** and **description** — the text CLD reads when deciding whether this tool fits the user's request — while the function's signature defines its inputs:

```python
@server.tool(
    name="read_doc_contents",
    description="Return the full text of one document, looked up by its ID.",
)
def read_document(
    doc_id: str = Field(description="ID of the document to read, e.g. 'report.pdf'"),
) -> str:
    if doc_id not in documents:
        raise ValueError(f"No document exists with ID {doc_id!r}")
    return documents[doc_id]
```

Three things are doing quiet work for you here. First, the **type hint** (`str`) tells the SDK which JSON schema type to generate for the parameter. Second, **`Field(description=...)`** from Pydantic attaches a readable explanation to that parameter; CLD uses these descriptions to decide what value to pass, so they deserve the same care as the tool description itself. Third, whatever your function returns gets serialized by the SDK into the tool result — you hand back a Python string, not a protocol message.

Notice, too, that the public name doesn't have to match your Python function name. Exposing `read_doc_contents` while the function is called `read_document` is perfectly fine, and often useful when you want the model-facing name to be especially explicit about what the tool does.

## Building the Document Editor Tool

Your second tool performs find-and-replace editing. It takes three parameters — which document, the exact text to find, and what to put in its place — and the implementation is just Python's built-in string `replace()`:

```python
@server.tool(
    name="edit_document",
    description="Replace an exact string inside a document with new text.",
)
def edit_document(
    doc_id: str = Field(description="ID of the document to modify"),
    old_str: str = Field(description="Exact text to replace, including whitespace"),
    new_str: str = Field(description="Replacement text"),
) -> str:
    if doc_id not in documents:
        raise ValueError(f"No document exists with ID {doc_id!r}")
    if old_str not in documents[doc_id]:
        raise ValueError("The text to replace was not found in the document")
    documents[doc_id] = documents[doc_id].replace(old_str, new_str)
    return "Document updated."
```

Look closely at the description you give `old_str`: it carries a crucial contract, because matching is exact, whitespace included. Telling CLD that in the schema prevents a whole class of failed edits where the model paraphrases the target text instead of copying it. That's a general lesson in tool design you'll reuse constantly — constraints that live only in your head will be violated; constraints written into descriptions become part of how the model uses the tool. (The not-found check on `old_str` is a small hardening worth adding: silently replacing nothing and reporting success would mislead both CLD and the user.)

## Error Handling

Both of your tools raise a `ValueError` with a descriptive message when CLD hands them a document ID that doesn't exist. In MCP, a raised error isn't a crash — it becomes an error result that flows back to CLD, which can then react: apologize, ask the user to check the ID, or try a different document. That makes your error messages part of the tool's interface to the model. "No document exists with ID 'x'" is something CLD can act on; a bare stack trace or an empty string is not. So design your errors the way you design your descriptions: to help the model recover.

## Key Benefits of the SDK Approach

Step back and you'll see the decorator approach buying you several things at once:

- **Automatic JSON schema generation** from your type hints, so schemas can never drift out of sync with implementations.
- **Clean, readable code** that's easy to maintain — a tool reads like the Python function it is.
- **Built-in parameter validation** through Pydantic, before your function body runs.
- **Reduced boilerplate** compared to hand-authoring protocol messages and JSON schemas.
- **Type safety and IDE support**, since everything is ordinary annotated Python.

What used to be a complex process of writing tool definitions now feels natural for a Python developer: you focus on the business logic while the SDK handles the protocol details. In the next lesson you'll test these tools in isolation with the server inspector, before any client or model gets involved.

## Key takeaways

- The Python SDK turns tool definition into decorated, type-hinted functions; schemas are generated, not hand-written.
- The project pins SDK v1 (`mcp[cli]<2`); v2 renamed `FastMCP` to `MCPServer`, so imports are version-sensitive.
- Tool names, descriptions, and `Field` parameter descriptions are the interface CLD reasons over — write contracts (like exact-match editing) into them.
- Raise descriptive errors for bad inputs; they return to CLD as recoverable tool errors, not crashes.

---

**Previous:** [Lesson 49: Project setup](../49-project-setup/README.md) · **Next:** [Lesson 51: The server inspector](../51-the-server-inspector/README.md) · [Back to module overview](../../README.md)
