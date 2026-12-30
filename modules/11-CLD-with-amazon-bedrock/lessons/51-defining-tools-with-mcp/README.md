# Lesson 51: Defining tools with MCP

**Source:** [Defining tools with MCP — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/defining-tools-with-mcp)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example code. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- Why the official MCP Python SDK makes server-building far simpler than hand-written schemas
- Setting up a document MCP server, including an important SDK version pin
- Implementing a read tool and an edit tool with the `@mcp.tool` decorator
- The implementation details that make tools usable by the model: names, descriptions, typed parameters, error handling
- A look-alike decorator in a different SDK that is easy to confuse with this one

Building an MCP server becomes much simpler when you use the official MCP Python SDK. Instead of manually writing complex JSON schemas for tools — and keeping them in sync with the functions that execute them, the way you did earlier in this course — you define tools with decorators and let the SDK handle the heavy lifting.

In this example, we're creating an MCP server that manages document operations. The server will have two main tools: one to read document contents and another to update them. All documents exist in memory as a simple dictionary where keys are document IDs and values are the content strings.

## MCP Python SDK Benefits

The MCP project provides official SDKs for building servers and clients across multiple programming languages. Using the Python SDK offers several advantages:

- Creates MCP servers with minimal boilerplate code
- Automatically generates JSON schemas from Python function signatures — the schema CLD sees is derived from your function
- Simplifies tool definition through decorators: annotate a function and it becomes a tool
- Handles type validation and error handling — arguments are checked against the declared types before your code runs, and exceptions you raise become proper protocol errors

Here's how easy it is to define a tool with the SDK. The `@mcp.tool` decorator, combined with type hints and field descriptions, automatically creates the proper tool schema that CLD can understand and use. A tool definition shrinks from dozens of lines of schema to a decorated function whose signature *is* the schema.

## Setting Up the Server

This course uses version 1 of the MCP Python SDK, where the high-level server class is `FastMCP`. Version 2 renamed that class, so the import below fails there. If you set up the project yourself, keep the SDK below version 2:

```bash
uv add "mcp[cli]<2"
```

With pip, the same pin is `pip install "mcp[cli]<2"`.

The basic server setup requires just a few lines:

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

Setting `log_level="ERROR"` keeps routine server chatter out of your terminal, which matters because the server will be launched as a subprocess of the CLI and its output would otherwise interleave with the chat.

## Implementing the Read Tool

The first tool allows CLD to read document contents by providing a document ID:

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

The tool definition includes:

- A clear name that describes the action — a verb phrase the model can match against its intent
- A description explaining what the tool does — this is what CLD reads when deciding whether to call it
- Typed parameters with field descriptions — the `str` annotation becomes the schema's type, and the description tells the model what value to supply, including an example format
- Error handling for invalid document IDs — an unknown ID raises `ValueError` naming the bad ID, and the SDK converts that into a tool error the model can see and react to, rather than crashing the server

## Implementing the Edit Tool

The second tool performs simple find-and-replace operations on document content:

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

This tool takes three parameters: the document ID, the text to find, and the replacement text. The implementation uses Python's built-in string `replace()` method for simplicity. Two details are worth copying into your own tools. First, the `old_text` description warns that matching is exact, whitespace included — models edit far more reliably when the contract is stated in the schema rather than discovered through failures. Second, checking that `old_text` actually occurs turns a silent no-op into an explicit error the model can correct, typically by re-reading the document and trying again with the real text.

## Key Implementation Details

When defining tools with the MCP SDK, remember these important points:

- Import `Field` from pydantic to add parameter descriptions
- Use type hints to specify parameter types — the SDK builds the JSON schema from the signature
- Include error handling for edge cases, with messages that help the model recover
- Write clear, descriptive tool names and descriptions, written for the model rather than for a human API consumer
- The MCP Python SDK automatically converts your function signature into the proper JSON schema — so if the model's calls look wrong, inspect the generated schema (the next lesson's inspector does exactly this)

The MCP Python SDK dramatically reduces the complexity of creating tools compared to manually writing JSON schemas. What used to require dozens of lines of schema definition now takes just a few lines of decorated Python functions.

One warning before you move on: the `@mcp.tool` decorator and its signature-based schema generation come from the MCP Python SDK. The CLD Agent SDK provides a separate `@tool` decorator for defining custom tools, and it expects an explicit `input_schema` argument rather than pydantic `Field` annotations on the function signature. In Python that schema is a dict mapping parameter names to types, like `{"latitude": float}`, which the Agent SDK converts to JSON Schema for you, or a full JSON Schema dict when you need enums, ranges, optional fields, or nested objects. When you read tool code elsewhere, check which SDK it imports, since the two decorators are easy to confuse.

## Key takeaways

- The MCP Python SDK turns decorated, type-hinted functions into tools with generated schemas and validation.
- Pin `mcp[cli]<2` for the `FastMCP` API used here; version 2 renamed the class.
- Tool quality lives in the name, description, and per-parameter `Field` descriptions — that text is the model's user interface.
- Raise descriptive errors for bad inputs so the model can self-correct.
- `@mcp.tool` (MCP SDK, signature-based) is not `@tool` (Agent SDK, explicit `input_schema`).

---

**Previous:** [Lesson 50: Project setup](../50-project-setup/README.md) · **Next:** [Lesson 52: The server inspector](../52-the-server-inspector/README.md) · [Back to module overview](../../README.md)
