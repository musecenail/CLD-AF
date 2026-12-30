# Lesson 51: Defining tools with MCP

**Source:** [Defining tools with MCP — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/defining-tools-with-mcp)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example code. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- Why the official MCP Python SDK makes server-building far simpler than hand-written schemas
- Setting up a document MCP server, including an important SDK version pin
- Implementing a read tool and an edit tool with the `@mcp.tool` decorator
- The implementation details that make tools usable by the model: names, descriptions, typed parameters, error handling
- A look-alike decorator in a different SDK that is easy to confuse with this one

## Why use the SDK

Earlier in the course, defining a tool meant writing its JSON schema by hand and keeping it in sync with the function that executes it. The MCP project publishes official SDKs for several languages, and the Python SDK removes most of that friction:

- **Minimal boilerplate** to stand up a server.
- **Automatic schema generation** — the JSON schema CLD sees is derived from your Python function signature.
- **Decorator-based tool definition** — annotate a function and it becomes a tool.
- **Validation and error handling** — arguments are checked against the declared types before your code runs, and exceptions you raise are turned into proper protocol errors.

The net effect: a tool definition shrinks from dozens of lines of schema to a decorated function whose signature *is* the schema.

## Setting up the server

One version detail matters. The course targets **version 1** of the MCP Python SDK, where the high-level server class is `FastMCP`. Version 2 renamed that class, so the import below fails there. Pin the SDK below version 2:

```bash
uv add "mcp[cli]<2"
# or, with pip:
pip install "mcp[cli]<2"
```

The server itself is a few lines. Documents live in a plain dictionary mapping document IDs to content strings — the in-memory store from the project setup:

```python
from mcp.server.fastmcp import FastMCP
from pydantic import Field

server = FastMCP("DocumentServer", log_level="ERROR")

documents = {
    "kickoff.md": "Notes from the project kickoff meeting...",
    "budget.xlsx": "Quarterly budget figures and forecasts...",
    "roadmap.pdf": "The product roadmap for the next two quarters...",
    "runbook.txt": "Operational procedures for the on-call rotation...",
}
```

Setting `log_level="ERROR"` keeps routine server chatter out of the terminal, which matters because the server will be launched as a subprocess of the CLI and its output would otherwise interleave with the chat.

## The read tool

The first tool lets CLD fetch a document by ID:

```python
@server.tool(
    name="read_document",
    description="Return the full text contents of a document, looked up by its ID.",
)
def read_document(
    doc_id: str = Field(description="Identifier of the document to read, e.g. 'kickoff.md'"),
) -> str:
    if doc_id not in documents:
        raise ValueError(f"No document with id {doc_id!r}")
    return documents[doc_id]
```

Every element of this definition earns its place:

- **Name** — a clear verb phrase the model can match against its intent.
- **Description** — one sentence explaining what the tool does; this is what CLD reads when deciding whether to call it.
- **Typed parameter with a `Field` description** — the `str` annotation becomes the schema's type, and the description tells the model what value to supply, including an example format.
- **Error handling** — an unknown ID raises `ValueError` with a message naming the bad ID. The SDK converts that into a tool error the model can see and react to, rather than crashing the server.

## The edit tool

The second tool performs find-and-replace editing:

```python
@server.tool(
    name="edit_document",
    description="Edit a document by replacing an exact passage of its text with new text.",
)
def edit_document(
    doc_id: str = Field(description="Identifier of the document to edit"),
    old_text: str = Field(description="Exact text to replace; must match the document precisely, including whitespace"),
    new_text: str = Field(description="Replacement text to insert"),
) -> str:
    if doc_id not in documents:
        raise ValueError(f"No document with id {doc_id!r}")
    if old_text not in documents[doc_id]:
        raise ValueError("The text to replace was not found in the document")
    documents[doc_id] = documents[doc_id].replace(old_text, new_text)
    return f"Updated {doc_id}"
```

Three parameters — which document, what to find, what to put in its place — and the implementation is Python's built-in string replacement. Two details are worth copying into your own tools. First, the `old_text` description warns that matching is exact, whitespace included; models edit far more reliably when the contract is stated in the schema rather than discovered through failures. Second, checking that `old_text` actually occurs turns a silent no-op into an explicit error the model can correct, typically by re-reading the document and trying again with the real text.

## Implementation checklist

- Import `Field` from pydantic for parameter descriptions.
- Annotate every parameter with a type hint; the SDK builds the JSON schema from the signature.
- Give each tool a descriptive name and a description written for the model, not for a human API consumer.
- Validate inputs and raise errors with messages that help the model recover.
- Remember the schema is generated — if the model's calls look wrong, inspect the generated schema (the next lesson's inspector does exactly this).

## Not to be confused with the Agent SDK's `@tool`

The `@mcp.tool` decorator and its signature-driven schema generation belong to the MCP Python SDK. The CLD Agent SDK offers a separate `@tool` decorator for custom tools, and it works differently: you pass an explicit `input_schema` argument instead of annotating parameters with pydantic `Field`. In Python that schema is a dict mapping parameter names to types — `{"latitude": float}` — which the Agent SDK expands into JSON Schema, or a full JSON Schema dict when you need enums, ranges, optional fields, or nested objects. The decorators look alike, so when reading tool code, check which SDK it imports before assuming how the schema is defined.

## Key takeaways

- The MCP Python SDK turns decorated, type-hinted functions into tools with generated schemas and validation.
- Pin `mcp[cli]<2` for the `FastMCP` API used here; version 2 renamed the class.
- Tool quality lives in the name, description, and per-parameter `Field` descriptions — that text is the model's user interface.
- Raise descriptive errors for bad inputs so the model can self-correct.
- `@mcp.tool` (MCP SDK, signature-based) is not `@tool` (Agent SDK, explicit `input_schema`).

---

**Previous:** [Lesson 50: Project setup](../50-project-setup/README.md) · **Next:** [Lesson 52: The server inspector](../52-the-server-inspector/README.md) · [Back to module overview](../../README.md)
