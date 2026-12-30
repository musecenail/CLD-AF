# Lesson 3: Defining tools with MCP

> **Source:** [Defining tools with MCP — Introduction to Model Context Protocol, CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol/defining-tools-with-mcp). These are original study notes written to mirror the lesson, with equivalent code written from scratch; they are not Anthropic's lesson text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Set up the course starter project and know which SDK version it depends on.
- Create an MCP server instance with the Python SDK.
- Define tools with decorators, type hints, and Pydantic `Field` descriptions instead of hand-written JSON schemas.
- Implement a read tool and an edit tool over an in-memory document store, with sensible error handling.
- Explain what the SDK generates for you and why descriptions matter to the model.

In this lesson you'll build your first MCP server using the Python SDK.

The server you'll create manages a handful of documents. It will expose two tools: one to read a document, and one to edit it. There's no database and no filesystem involved — documents live in memory, in a plain dictionary whose keys are document IDs and whose values are the document text.

That simplicity is deliberate. It keeps the focus on how tools are defined, which is the transferable skill. Swapping the dictionary for a real store later changes the function bodies, not the tool definitions.

This server is part of one small system you'll build across the rest of the course: a command-line chatbot whose application contains an MCP client, plus the MCP server you write yourself. The server will grow, lesson by lesson, to expose tools, resources, and prompts. The chatbot will grow to consume all three.

## Getting the Project

Download the starter project archive, `cli_project.zip`, from the lesson's Downloads section, and extract it somewhere you like to develop. A completed version of the project is also provided, which is useful for checking your work when something doesn't behave.

Now follow the project's README to set it up:

1. Add your Anthropic API key to the `.env` file. The chatbot application needs it to talk to CLD.
2. Install dependencies with `uv` (recommended) or `pip`.
3. Mind the SDK version. The project uses **version 1 of the MCP Python SDK**, and its setup installs that version for you.

If you create your own project instead, install `"mcp[cli]<2"`. This matters because version 2 renamed the server class — `FastMCP` became `MCPServer` — so the imports in this course fail on version 2.

Here's a tip worth remembering: when example code from any MCP tutorial doesn't import, a version mismatch like this is the first thing to check.

## Setting Up the MCP Server

Open `mcp_server.py` in the project. Creating the server takes a single line, plus one import you'll need for argument descriptions:

```python
from mcp.server.fastmcp import FastMCP
from pydantic import Field

mcp = FastMCP("DocumentMCP", log_level="ERROR")
```

The name identifies your server to clients. Setting the log level to `ERROR` keeps the server's own chatter out of the way. That's worth doing because, over the stdio transport, stray output isn't just noise — the same streams carry protocol messages.

Your document store is just a dictionary. Here's an equivalent set of sample documents:

```python
docs = {
    "kickoff.md": "Kickoff notes: scope, owners, and the first milestone.",
    "budget.xlsx": "The budget sheet lists projected spend by quarter.",
    "summary.pdf": "A two-page summary of the inspection findings.",
    "roadmap.md": "Roadmap: phase one ships the importer, phase two the dashboard.",
    "spec.txt": "Specification: tolerances, materials, and acceptance tests.",
    "hiring.docx": "Hiring plan for the next two quarters.",
}
```

IDs look like filenames, which makes them easy for both humans and the model to refer to. But nothing in MCP requires that — an ID is simply the key your tools agree to use.

## Tool Definition with Decorators

From CLD's perspective, a tool is a name, a description, and an argument schema. Writing that schema as raw JSON by hand is error-prone and tedious.

The Python SDK removes that work. You write an ordinary Python function, annotate it with type hints, attach descriptions with Pydantic's `Field`, and register it with the `@mcp.tool()` decorator. The SDK inspects the function and generates the JSON schema CLD receives.

Each part of the definition has a distinct job:

- **`name`** — the identifier CLD uses when it calls the tool. Choose something unambiguous and verb-like.
- **`description`** — guidance for the model about what the tool does and when to reach for it. This is not a code comment; it is read by a decision-maker at runtime.
- **Parameters with type hints** — these become the argument schema, including types, so invalid calls can be caught before your code runs.
- **`Field(description=...)`** — per-argument guidance explaining what each parameter expects. This is where you prevent whole categories of mistakes, such as the model guessing an ID format.

Let's see it in action with your first tool.

## Creating a Document Reader Tool

Here's the reader:

```python
@mcp.tool(
    name="read_doc_contents",
    description="Fetch a document by its id and return its full text.",
)
def read_document(
    doc_id: str = Field(description="Id of the document to fetch"),
) -> str:
    if doc_id not in docs:
        raise ValueError(f"Unknown document id: {doc_id}")
    return docs[doc_id]
```

Let's walk through what happens when CLD calls this.

The decorator has already registered the tool, so it appears in the server's tool list with a schema saying it takes one required string argument, `doc_id`, described as the id of the document to fetch. When a call arrives, the SDK validates the arguments against that schema and invokes your function.

If the ID is unknown, raising `ValueError` is the right move. The SDK turns the exception into an error result, and CLD sees a clear message it can react to — for example, by asking which document was meant — instead of a crash or, worse, an empty string that looks like an empty document.

On success, the returned string becomes the tool result.

## Building a Document Editor Tool

Your second tool performs find-and-replace editing:

```python
@mcp.tool(
    name="edit_document",
    description="Change a document by swapping one exact passage of text for new text.",
)
def edit_document(
    doc_id: str = Field(description="Id of the document to change"),
    old_str: str = Field(
        description="Passage to replace; it must match the document exactly, whitespace included"
    ),
    new_str: str = Field(description="Text to put in place of the old passage"),
) -> str:
    if doc_id not in docs:
        raise ValueError(f"Unknown document id: {doc_id}")
    docs[doc_id] = docs[doc_id].replace(old_str, new_str)
    return docs[doc_id]
```

Three parameters, each with its own description. Look closely at the description on `old_str`: it warns that the match must be exact, including whitespace.

That single sentence does real work. Without it, a model might supply a paraphrase of the passage and be confused when nothing changes. With it, the model knows to copy the text verbatim — typically by reading the document first, which is exactly the read-then-edit workflow these two tools are designed to support together.

Returning the updated document is also a deliberate choice. It lets CLD verify the edit landed as intended, without spending another tool call re-reading. In general, a tool should return enough for the model to judge success and plan its next step.

The implementation itself is intentionally plain: check the ID exists, do a string replacement, store the result. Real systems would add persistence, permissions, and concurrency handling inside the function body — none of which changes the tool's outward definition.

## Key Benefits of the SDK Approach

Let's list what the SDK is doing for you, because these are the things you'd otherwise build by hand:

- **Schema generation.** No manual JSON schema writing; type hints and `Field` metadata become the schema.
- **Validation.** Type hints give automatic checking of incoming arguments before your code executes.
- **Model-facing descriptions.** Parameter descriptions travel with the schema, so CLD understands what each argument expects.
- **Error integration.** Ordinary Python exceptions become proper tool error results.
- **Registration.** The decorator registers the tool automatically; there is no separate manifest to keep in sync.

The net effect is that defining a tool feels like defining a well-documented Python function, while CLD still receives a properly formatted, machine-readable specification. That ergonomics gap is a large part of why building servers is practical at all: the protocol stays rigorous, but the authoring experience stays simple.

Here are a few habits to carry forward. Write descriptions for the model, not for yourself: say what the tool does, when to use it, and what each argument must look like. Treat unknown IDs and invalid input as expected cases with clear errors, not as crashes. Keep the store behind the tools replaceable — the definitions are the contract, the implementation is yours to evolve. And check your SDK version before debugging import errors.

## Downloads

The starter project (`cli_project.zip`) and a completed version are in the lesson's Downloads section; use the completed version to check your work.

## Key takeaways

- The course project pairs a CLI chatbot (with an MCP client) with a document MCP server you build up across lessons; it pins MCP Python SDK v1 (`"mcp[cli]<2"`), where the server class is `FastMCP`.
- A server is one line to create; documents can start as an in-memory dictionary keyed by ID.
- `@mcp.tool()` plus type hints and `Field` descriptions generate the schema CLD sees — no hand-written JSON.
- Raising `ValueError` for an unknown document gives CLD a usable error instead of a silent failure.
- Precise descriptions, especially about exact-match editing, directly improve how reliably the model uses your tools.

---

**Previous:** [Lesson 2: MCP clients](../02-mcp-clients/README.md) · **Next:** [Lesson 4: The server inspector](../04-the-server-inspector/README.md) · [Module overview](../../README.md)
