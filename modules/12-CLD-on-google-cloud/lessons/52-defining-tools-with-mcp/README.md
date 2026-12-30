# Lesson 52: Defining Tools with MCP

> **Source:** [Defining tools with MCP on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/defining-tools-with-mcp), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Create an MCP server with the official Python SDK.
- Define tools with decorators instead of hand-written JSON schemas.
- Use type hints and `Field` descriptions so CLD understands each parameter.
- Implement the project's document read and edit tools with basic error handling.

## Why the SDK matters

Earlier in the course, defining a tool meant writing its JSON schema by hand: parameter names, types, required fields, descriptions. That works, but it is verbose and easy to let drift out of sync with the function it describes. The official MCP Python SDK removes that chore. You write an ordinary typed Python function, mark it with a decorator, and the SDK derives the schema CLD sees from your signature — names, types, and the descriptions you attach to each parameter. Registration, protocol handling, and message routing come with it.

One version note before the code: this project pins version 1 of the SDK (install `"mcp[cli]<2"` in your own projects to match). Version 2 renamed the main server class, so the import shown below only works on v1. Checking which major version you have installed is the first debugging step if the import fails.

## Creating the server

Server setup is a few lines:

```python
from mcp.server.fastmcp import FastMCP
from pydantic import Field

mcp = FastMCP("DocumentMCP", log_level="ERROR")
```

That single object is your server: tools, resources, and prompts register against it, and it handles client connections and protocol messages. The name identifies the server to clients; the log level keeps routine chatter out of your terminal while you develop. The documents themselves live in a plain in-memory dictionary mapping document IDs to their text content — deliberately simple storage so the lesson stays about MCP, not databases.

## The decorator pattern

A minimal tool shows the whole pattern:

```python
@mcp.tool(name="add_ints", description="Add two integers together")
def add(a: int = Field(description="First number to add"),
        b: int = Field(description="Second number to add")) -> int:
    return a + b
```

Three things are doing the work:

- **`@mcp.tool(...)`** registers the function and supplies the tool's public name and description. The description is written for CLD, not for humans browsing code — it is how the model decides when this tool is the right one, so say what it does and when to use it.
- **Type hints** (`int`, `str`, and so on) become the schema's parameter types and give you automatic validation of incoming arguments.
- **`Field(description=...)`** attaches a per-parameter explanation that lands in the schema. Parameter descriptions are where you encode the details CLD needs to call correctly: formats, constraints, exact-match requirements.

Behind the scenes the SDK generates the complete tool schema from this definition, so the schema can never disagree with the function signature — change one and the other follows.

## Tool one: reading a document

The project's first real tool fetches a document by ID:

```python
@mcp.tool(
    name="read_doc_contents",
    description="Read the contents of a document and return it as a string.",
)
def read_document(doc_id: str = Field(description="Id of the document to read")) -> str:
    if doc_id not in docs:
        raise ValueError(f"Doc with id {doc_id} not found")
    return docs[doc_id]
```

Note the error handling style: raise a normal Python exception with a clear message. The SDK converts it into a tool error result that flows back to CLD, which can then react — for instance by telling the user the document does not exist or asking which file they meant. Failing loudly with a descriptive message beats returning an empty string that CLD might misread as an empty document.

## Tool two: editing a document

The second tool performs find-and-replace editing:

```python
@mcp.tool(
    name="edit_document",
    description="Edit a document by replacing a string in the document's content with a new string.",
)
def edit_document(
    doc_id: str = Field(description="Id of the document that will be edited"),
    old_str: str = Field(description="The text to replace. Must match exactly, including whitespace."),
    new_str: str = Field(description="The new text to insert in place of the old text."),
) -> str:
    if doc_id not in docs:
        raise ValueError(f"Doc with id {doc_id} not found")
    if old_str not in docs[doc_id]:
        raise ValueError("Text to replace was not found in the document")
    docs[doc_id] = docs[doc_id].replace(old_str, new_str, 1)
    return f"Edited {doc_id}"
```

The parameter descriptions carry real weight here. Telling CLD that `old_str` must match exactly, whitespace included, shapes how it calls the tool: it will first read the document, copy the precise text, and pass it back — rather than paraphrasing from memory and silently replacing nothing. This is the general lesson of tool design from earlier in the course, now expressed through `Field`: descriptions are instructions to the model, and precision in them prevents whole classes of failed calls.

The edit mutates the in-memory dictionary in place, so a subsequent read reflects the change within the same server session. Nothing persists across restarts, which is fine for the project and worth remembering when you test: restart the server and your edits are gone.

## What the SDK approach buys you

- **No manual schemas** — the signature is the schema.
- **Validation for free** — type hints reject malformed arguments before your code runs.
- **Descriptions where they belong** — tool and parameter guidance lives next to the code it describes.
- **Natural error handling** — Python exceptions become tool errors CLD can reason about.
- **Automatic registration** — decorating a function is all it takes to expose it.

The result is that an MCP server reads like ordinary, testable Python. You can unit-test `read_document` and `edit_document` as plain functions, and the protocol layer stays out of your way.

## Key takeaways

- The Python SDK (v1 for this project) turns typed functions into MCP tools via `@mcp.tool`, generating schemas automatically.
- Tool descriptions and `Field` parameter descriptions are instructions to CLD; write them precisely, especially constraints like exact matching.
- Raise descriptive exceptions for invalid input; they return to CLD as tool errors it can handle.
- The document server's read and edit tools over an in-memory dictionary are the project's foundation for the rest of the section.

---

[← Previous: Project setup](../51-project-setup/README.md) · [Module index](../../README.md) · [Next: The server inspector →](../53-the-server-inspector/README.md)
