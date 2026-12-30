# Lesson 52: Defining Tools with MCP

> **Source:** [Defining tools with MCP on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/defining-tools-with-mcp), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Create an MCP server with the official Python SDK.
- Define tools with decorators instead of hand-written JSON schemas.
- Use type hints and `Field` descriptions so CLD understands each parameter.
- Implement the project's document read and edit tools with basic error handling.

Building an MCP server gets a lot simpler when you use the official Python SDK. Earlier in the course, you defined a tool by writing its JSON schema by hand — parameter names, types, required fields, descriptions. That works, but it is verbose, and the schema can easily drift out of sync with the function it describes.

With the SDK, you write an ordinary typed Python function, mark it with a decorator, and let the SDK do the heavy lifting. It derives the schema CLD sees from your signature, and handles registration, protocol messages, and routing for you.

In this project you are building a document server with two core tools: one to read documents and one to update them. The documents live in memory as a simple dictionary, where each key is a document ID and each value is its content. Keeping storage that plain keeps the lesson about MCP, not databases.

## Setting Up the MCP Server

One version note before the code. This project uses version 1 of the MCP Python SDK, and its setup installs that version for you. If you set up your own project, install `"mcp[cli]<2"` to match. Version 2 renamed the main server class, so the import below only works on v1. If that import fails, checking which major version you have is your first debugging step.

Creating the server itself takes just a line or two:

```python
from mcp.server.fastmcp import FastMCP
from pydantic import Field

mcp = FastMCP("DocumentMCP", log_level="ERROR")
```

That single object is your server. Tools, resources, and prompts register against it, and it handles client connections and message routing. The name identifies your server to clients, and the log level keeps routine chatter out of your terminal while you develop.

## Tool Definition with Decorators

The decorator approach is what removes the manual schema writing. Here is a small tool that shows the whole pattern:

```python
@mcp.tool(
    name="add_ints",
    description="Add two integers together",
)
def add_numbers(
    a: int = Field(description="First number to add"),
    b: int = Field(description="Second number to add"),
) -> int:
    return a + b
```

Three things are doing the work here:

- `@mcp.tool(...)` registers the function and gives the tool its public name and description. Write that description for CLD, not for someone browsing your code — it is how the model decides whether this tool is the right one, so say what it does and when to use it.
- Type hints like `int` and `str` become the schema's parameter types, and they give you automatic validation of incoming arguments.
- `Field(description=...)` attaches an explanation to each parameter, and that explanation lands in the schema. This is where you put the details CLD needs to call correctly: formats, constraints, exact-match requirements.

Behind the scenes, the SDK generates the complete tool schema CLD needs to understand when and how to use your tool. Because the schema comes from the signature, the two can never disagree — change one and the other follows.

## Building the Document Reader Tool

Your first real tool reads a document by ID. It takes the identifier and returns the matching content from the in-memory dictionary:

```python
@mcp.tool(
    name="read_doc_contents",
    description="Read the contents of a document and return it as a string.",
)
def read_document(
    doc_id: str = Field(description="Id of the document to read"),
) -> str:
    if doc_id not in docs:
        raise ValueError(f"Doc with id {doc_id} not found")
    return docs[doc_id]
```

Notice the error handling. You raise a normal Python exception with a clear message, and the SDK turns it into a tool error result that flows back to CLD. CLD can then react — tell the user the document does not exist, or ask which file they meant. Failing loudly like this beats returning an empty string, which CLD might misread as an empty document.

When CLD calls this tool with a valid ID, it gets the full document content back as a string.

## Creating the Document Editor Tool

Your second tool does simple find-and-replace editing. It needs three parameters: the document ID, the text to find, and the replacement text.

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

This uses Python's built-in string replace, which needs an exact match, whitespace included. The tool changes the document in place in your dictionary, so a later read in the same server session shows the edit. Nothing survives a restart, though — restart the server and your edits are gone, which is worth remembering when you test.

The parameter descriptions carry real weight here. Telling CLD that `old_str` must match exactly shapes how it calls the tool: it will read the document first, copy the precise text, and pass that back, instead of paraphrasing from memory and silently replacing nothing. This is the tool-design lesson from earlier in the course, now expressed through `Field` — descriptions are instructions to the model, and precision in them prevents whole classes of failed calls.

## Key Benefits of the SDK Approach

- No manual JSON schema writing — your signature is the schema
- Type hints give you automatic parameter validation before your code runs
- `Field` descriptions help CLD understand how to use each parameter, and live next to the code they describe
- Error handling works naturally through Python exceptions, which become tool errors CLD can reason about
- Tool registration happens automatically through the decorator

The SDK turns tool creation from a schema-writing exercise into plain Python function definitions. Your server reads like ordinary, testable code — you can unit-test `read_document` and `edit_document` as regular functions — while CLD still gets all the metadata it needs to use them well.

## Key takeaways

- The Python SDK (v1 for this project) turns typed functions into MCP tools via `@mcp.tool`, generating schemas automatically.
- Tool descriptions and `Field` parameter descriptions are instructions to CLD; write them precisely, especially constraints like exact matching.
- Raise descriptive exceptions for invalid input; they return to CLD as tool errors it can handle.
- The document server's read and edit tools over an in-memory dictionary are the project's foundation for the rest of the section.

---

[← Previous: Project setup](../51-project-setup/README.md) · [Module index](../../README.md) · [Next: The server inspector →](../53-the-server-inspector/README.md)
