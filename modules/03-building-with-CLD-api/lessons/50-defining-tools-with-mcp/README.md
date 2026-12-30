# Defining Tools with MCP

> **Source:** [Defining tools with MCP on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/defining-tools-with-mcp) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Create an MCP server with the official Python SDK.
- Define tools with the `@mcp.tool` decorator instead of hand-written JSON schemas.
- Use type hints and Pydantic `Field` descriptions to generate schemas CLD can use.
- Implement read and edit tools over an in-memory document store, with clear error handling.
- Note the SDK version the project pins and why it matters for imports.

## Why the SDK changes the work

Writing an MCP server from the raw protocol would mean constructing JSON schema definitions for every tool by hand — verbose, error-prone, and disconnected from the Python functions that implement them. The **official MCP Python SDK** removes that layer: you write ordinary Python functions, annotate them, and the SDK derives the schemas, validates inputs, and speaks the protocol. Your effort goes into business logic; the SDK handles the wire.

One version note before the code: the project uses **version 1** of the Python SDK, and its setup installs that version for you. If you scaffold your own project, pin it explicitly with `mcp[cli]<2`. Version 2 renamed the main server class from `FastMCP` to `MCPServer`, so the import shown below will fail on an unpinned latest install — a good reminder that example code and installed versions must match.

## Creating the server and the document store

A server instance takes a name (how it identifies itself to clients) and, in this project, a log level set to `ERROR` so routine chatter does not pollute the CLI's output:

```python
from mcp.server.fastmcp import FastMCP
from pydantic import Field

server = FastMCP("DocumentMCP", log_level="ERROR")
```

The documents themselves are a plain dictionary mapping document IDs to their text content — a deposition, a report, financials, an outlook, a plan, a spec. In a production server this would be a database or a document service; here the dictionary keeps the example focused. Note that because the store is in-memory and module-level, edits made through tools persist for the life of the server process and vanish on restart, which is exactly the behavior the later testing lessons rely on.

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

## Defining the read tool

A tool is a function plus the `@mcp.tool` decorator. The decorator accepts the tool's public **name** and **description** — the text CLD reads when deciding whether this tool fits the user's request — while the function's signature defines its inputs:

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

Three things are doing quiet work here. First, the **type hint** (`str`) tells the SDK what JSON schema type to generate for the parameter. Second, **`Field(description=...)`** attaches a human-and-model-readable explanation to that parameter; CLD uses these descriptions to decide what value to pass, so they deserve the same care as the tool description itself. Third, the function's return value is serialized by the SDK into the tool result — you return a Python string, not a protocol message.

The public name need not match the Python function name. Exposing `read_doc_contents` while the function is `read_document` is fine, and often useful when you want model-facing names to be especially explicit about what the tool does.

## Defining the edit tool

The second tool performs find-and-replace editing. It takes three parameters — which document, the exact text to find, and what to put in its place:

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

The parameter description for `old_str` carries a crucial contract: matching is exact, whitespace included. Telling CLD that in the schema prevents a whole class of failed edits where the model paraphrases the target text instead of copying it. This is a general lesson in tool design — constraints that live only in your head will be violated; constraints written into descriptions become part of how the model uses the tool. (The not-found check on `old_str` is a small hardening worth adding: silently replacing nothing and reporting success would mislead both CLD and the user.)

## Error handling as communication

Both tools raise `ValueError` with a descriptive message when given an unknown document ID. In MCP, a raised error is not a crash; it becomes an error result that flows back to CLD, which can then react — apologize, ask the user to check the ID, or try a different document. Error messages are therefore part of your tool's interface to the model. "No document exists with ID 'x'" is actionable; a bare stack trace or an empty string is not. Design errors the way you design descriptions: to help the model recover.

## What the SDK gives you

Stepping back, the decorator approach buys several things at once:

- **Automatic schema generation** from type hints, so schemas can never drift out of sync with implementations.
- **Parameter validation** through Pydantic before your function body runs.
- **Readable, maintainable code** — a tool reads like the Python function it is.
- **Type safety and IDE support**, since everything is ordinary annotated Python.
- **Far less boilerplate** than hand-authoring protocol messages and JSON schemas.

The next lesson tests these tools in isolation with the server inspector, before any client or model is involved.

## Key takeaways

- The Python SDK turns tool definition into decorated, type-hinted functions; schemas are generated, not hand-written.
- The project pins SDK v1 (`mcp[cli]<2`); v2 renamed `FastMCP` to `MCPServer`, so imports are version-sensitive.
- Tool names, descriptions, and `Field` parameter descriptions are the interface CLD reasons over — write contracts (like exact-match editing) into them.
- Raise descriptive errors for bad inputs; they return to CLD as recoverable tool errors, not crashes.

---

**Previous:** [Lesson 49: Project setup](../49-project-setup/README.md) · **Next:** [Lesson 51: The server inspector](../51-the-server-inspector/README.md) · [Back to module overview](../../README.md)
