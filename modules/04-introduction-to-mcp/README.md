# Module 4: Introduction to Model Context Protocol

The Model Context Protocol (MCP) is a standard way for Al applications to connect to external systems — databases, document stores, ticketing tools, code hosts, internal APIs — without every application writing custom integration code for every system. This module teaches the architecture (host, client, server), the three primitives a server can offer (tools, resources, prompts), and how to build and test both sides of the connection with the Python SDK, using a small document-management project as the running example.

> **Source:** [Introduction to Model Context Protocol — CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol) (10 lessons). These are original study notes that mirror the course structure; they are not Anthropic's course text. Work through the Academy lessons for the full treatment and the hands-on project.

## Table of contents

- [Course map](#course-map)
- [Why MCP exists: the M×N problem](#why-mcp-exists-the-mn-problem)
- [Architecture: host, client, server](#architecture-host-client-server)
- [The three primitives and who controls them](#the-three-primitives-and-who-controls-them)
- [Tools: model-controlled actions](#tools-model-controlled-actions)
- [Resources: application-controlled data](#resources-application-controlled-data)
- [Prompts: user-controlled workflows](#prompts-user-controlled-workflows)
- [Transports: stdio and streamable HTTP](#transports-stdio-and-streamable-http)
- [Building and debugging: the Inspector](#building-and-debugging-the-inspector)
- [Worked example: a support system](#worked-example-a-support-system)
- [Common mistakes](#common-mistakes)
- [Key takeaways](#key-takeaways)

## Course map

| # | Lesson | What it covers |
|---|--------|----------------|
| 1 | Introducing MCP | The integration burden MCP removes; servers as standardized interfaces to outside services |
| 2 | MCP clients | Transport-agnostic communication, message types, and the full request–response flow |
| 3 | Defining tools with MCP | Building a document server with the Python SDK: decorators, type hints, `Field` descriptions |
| 4 | The server inspector | Testing tools, resources, and prompts in a browser before involving the model |
| 5 | Implementing a client | Wrapping a client session: `list_tools()` and `call_tool()` in your own application |
| 6 | Defining resources | Direct vs. templated resources, URIs, MIME types, the `@`-mention pattern |
| 7 | Accessing resources | Reading resources in the client and handling JSON vs. plain-text content |
| 8 | Defining prompts | Pre-crafted instruction templates published by the server (the `/format` example) |
| 9 | Prompts in the client | Listing prompts, interpolating arguments, invoking them as slash commands |
| 10 | MCP review | Choosing the right primitive: tools for the model, resources for the app, prompts for the user |

The course closes with a final assessment. Prerequisites are basic Python, comfort with `async`/`await`, familiarity with APIs, and an Anthropic API key for the chat application built along the way.

## Why MCP exists: the M×N problem

A language model on its own can reason and write, but it cannot look up your records, read your documents, or file a ticket. For that it needs tools and data, and every tool and data source sits behind some interface.

Imagine five Al applications and ten systems they might connect to. Without a standard, each application needs its own integration for each system: 5 × 10 = 50 integrations, each handling discovery, authentication, calling conventions, and error shapes its own way. A standard protocol turns multiplication into addition. Each application implements the protocol once, each system implements it once, and 5 + 10 pieces of work yield the same 50 possible connections.

## Architecture: host, client, server

Three roles structure every MCP system:

- **Host** — the Al application the user interacts with: CLD Code, a desktop assistant, or a product you build. The host owns the user experience, the conversation, and the decision about which servers are connected at all.
- **Client** — inside the host, one client maintains a one-to-one connection with a single server. Connect to four servers and the host runs four clients, keeping each relationship separate. That separation matters for security and for keeping one server's capabilities from bleeding into another's.
- **Server** — a small, focused program that exposes capabilities from one system: your documents, your database, your internal API. The design intent is many small servers, each wrapping one system well, rather than one giant server exposing everything a company owns.

The message rhythm is: **negotiate, discover, invoke, stay informed.** Client and server initialize by agreeing on a protocol version and declaring capabilities. The client then discovers what the server offers — its tools, resources, and prompts — and calls them. Servers can send notifications when something changes. Because everything the host needs is described by the server at connection time, a host can connect to a server it has never seen and still use it sensibly.

The core message pairs mirror that rhythm: a list request and result for discovery (`ListToolsRequest` / `ListToolsResult`), and a call request and result for execution (`CallToolRequest` / `CallToolResult`), with equivalents for resources and prompts.

Here is the full flow for a user asking "What repositories do I have?":

1. The user submits the question to your application (the host).
2. Your application asks its MCP client what tools are available.
3. The client sends a list-tools request to the server and gets the tool definitions back.
4. Your application sends the question plus those tool definitions to CLD.
5. CLD decides a tool call is needed and specifies which tool, with arguments.
6. Your application asks the client to execute that call; the client forwards it to the server.
7. The server makes the real API call to the external service and returns the result.
8. Your application passes the tool result back to CLD, which composes the final answer.

## The three primitives and who controls them

A server can offer three kinds of things, and the difference between them is really about **who is in control**:

| Primitive | Controlled by | Think of it as |
|-----------|---------------|----------------|
| Tools | The model | Actions CLD decides to take |
| Resources | The application | Data CLD is given |
| Prompts | The user | Workflows a human triggers on purpose |

If you remember one sentence from this module, make it that table. It gives you a design test for every capability you expose: if the model should decide in the flow of reasoning, it is a tool; if the application should supply it as context, it is a resource; if a human should start it deliberately, it is a prompt.

## Tools: model-controlled actions

A tool is an action CLD can choose to take: search the documents, look up an order, create a ticket. Because the model makes that choice, the tool's description does enormous work. The name, the explanation of when to use it, the meaning of each argument, and the shape of what comes back are effectively a user interface — except the user is the model. A vague description produces vague behavior, and if two tools sound alike, the model will sometimes pick the wrong one. That is usually a design failure, not a model failure.

The Python SDK makes definition ergonomic: decorators plus type hints generate the JSON schema for you, and Pydantic `Field` descriptions become guidance the model reads. The course's running project is a document server with read and edit tools over an in-memory dictionary of documents:

```python
from mcp.server.fastmcp import FastMCP
from pydantic import Field

mcp = FastMCP("notes", log_level="ERROR")

notes = {
    "standup.md": "Notes from Tuesday's standup...",
    "roadmap.txt": "Q1 priorities...",
}

@mcp.tool(
    name="read_note",
    description="Read the full contents of a note by its id and return it as text.",
)
def read_note(note_id: str = Field(description="Id of the note to read")) -> str:
    if note_id not in notes:
        raise ValueError(f"No note with id {note_id}")
    return notes[note_id]

@mcp.tool(
    name="edit_note",
    description="Edit a note by replacing an exact string with new text.",
)
def edit_note(
    note_id: str = Field(description="Id of the note to edit"),
    old_text: str = Field(description="Exact text to replace, including whitespace"),
    new_text: str = Field(description="Replacement text"),
) -> str:
    if note_id not in notes:
        raise ValueError(f"No note with id {note_id}")
    notes[note_id] = notes[note_id].replace(old_text, new_text)
    return notes[note_id]
```

Note the editorial judgment in the descriptions. Search and read are different jobs, and descriptions should say so: search when you don't yet know which document you need, read when you already have an identifier. Return values deserve the same care — a search tool should return titles and short excerpts so the model can judge relevance, not dump entire documents into the conversation, because everything returned costs context and attention. Return what the model needs to reason about the next step, in a form it can reason about, and no more.

One version note from the course: the starter project pins version 1 of the MCP Python SDK (`mcp[cli]<2`), where the server class is `FastMCP`. Version 2 renamed it, so check which SDK version your project installs before copying import lines.

## Resources: application-controlled data

A resource is read-only data exposed by a URI: a document, a set of records, a schema, a configuration file. The application — not the model — decides when to pull it into context. A tool is something CLD *does*; a resource is something CLD *is given*.

The motivating example is an `@`-mention feature: the user types `@` and gets an autocomplete list of documents; selecting one injects its contents directly into the prompt, so CLD never has to spend a tool call fetching it. That feature needs two operations, and they map to the two resource types:

- **Direct resources** have a fixed URI and take no parameters — for example, the list of all document ids that powers autocomplete.
- **Templated resources** include parameters in the URI, and the SDK parses them and passes them to your function as arguments — for example, fetching one document by id.

```python
@mcp.resource("notes://index", mime_type="application/json")
def list_notes() -> list[str]:
    return list(notes.keys())

@mcp.resource("notes://notes/{note_id}", mime_type="text/plain")
def fetch_note(note_id: str) -> str:
    if note_id not in notes:
        raise ValueError(f"No note with id {note_id}")
    return notes[note_id]
```

On the client side, reading a resource means sending the URI and then handling the response according to its MIME type: parse JSON into objects, pass plain text through as-is. The result carries a `contents` list; typically you take the first item, check whether it is text content, and branch on `mimeType`. Resources shine when the host already knows what context is relevant — attach the project files, the database schema, or the runbook up front instead of hoping the model asks for them.

## Prompts: user-controlled workflows

An MCP prompt is a pre-crafted instruction template for a common workflow: reformat this document in our house style, draft a reply following our support guidelines, review this change against our checklist. Users *could* type those instructions themselves, but a server author can craft, test, and evaluate a much better version once, and every user inherits it. That is an organization's hard-won prompting knowledge turned into reusable infrastructure.

Prompts use the same decorator pattern and return a list of messages:

```python
from mcp.server.fastmcp.prompts import base

@mcp.prompt(
    name="summarize",
    description="Summarize a note into three bullet points for a status update.",
)
def summarize_note(
    note_id: str = Field(description="Id of the note to summarize")
) -> list[base.Message]:
    text = (
        f"Read the note with id {note_id} using the read_note tool, then "
        "summarize it as exactly three bullet points, each under twenty words. "
        "Lead with decisions, then blockers, then next steps."
    )
    return [base.UserMessage(text)]
```

In the client, you list available prompts and fetch a specific one with arguments; the arguments are interpolated into the template and the finished messages are ready to send to the model. In a chat interface this surfaces as slash commands: the user types `/`, picks the workflow, supplies the argument, and the expert-written instructions do the rest. Prompts work best when they are specialized to the server's domain — formatting and summarizing for a document server, report generation for a data server.

## Transports: stdio and streamable HTTP

MCP is transport-agnostic: the messages are the same regardless of how they travel. Two transports matter in practice:

- **stdio** — the host launches the server as a local subprocess and exchanges messages over its standard streams. No network, no port, no separate deployment. Ideal for local tools: your files, a local database, a wrapped command-line utility. This is how the course project runs.
- **Streamable HTTP** — for remote servers shared across many users. Now authentication, sessions, scaling, and deployment are your concerns, because the server is a real network service holding real access.

## Building and debugging: the Inspector

The SDK ships a browser-based Inspector for testing a server without a full application around it. With the project's environment active (and Node.js available), `mcp dev mcp_server.py` starts it and prints a local URL; connect, and you get tabs for Tools, Prompts, and Resources. You can list tools, fill in arguments, execute them, read resources (direct URIs and templates are shown separately), and preview exactly what messages a prompt will send, with variables interpolated. Server state persists between calls in the Inspector, so you can edit a document and immediately read it back to verify the change.

Use it religiously. Most integration bugs are schema mistakes, unclear descriptions, or server errors, visible in the Inspector in seconds. The expensive habit is debugging through the model — changing a description and guessing whether behavior improved. Test the server as a server first.

## Worked example: a support system

A support agent needs customer records, order history, and escalation. Build one server per system:

- A **customer server** offers a tool to look up a customer by verified identifier, plus a resource exposing the support policy document, which the host attaches to every conversation.
- An **orders server** offers a tool to fetch recent orders, returning the five fields that matter rather than forty fields of noise.
- A **ticketing server** offers a tool to create an escalation, and a prompt that formats a handoff summary the way the human team likes it.

Each server is small, each description is precise, credentials are scoped per system, and the host decides which servers a given deployment connects to. That is the shape of a well-built MCP system: boring in the best way, each piece doing one job clearly.

## Common mistakes

- **One mega-server** exposing every system at once, recreating integration sprawl inside a single process.
- **Everything as a tool**, including data the application could have supplied as a resource and workflows a user should trigger as a prompt. The agent then has to discover its own context by trial and error.
- **Tool descriptions written like code comments** instead of guidance for a decision-maker, including near-duplicate descriptions that invite misrouting.
- **Enormous raw payloads** that flood the context window with markup and irrelevant fields.
- **Skipping validation** because "the caller is just a model."
- **Building a custom server** for a system that already has a maintained one — reuse is exactly the leverage the protocol promises.

## Key takeaways

- MCP turns M×N integrations into M+N by standardizing how Al applications and systems talk.
- Hosts run clients; each client connects one-to-one with a small, focused server.
- Servers offer three primitives divided by control: **tools** the model calls, **resources** the application supplies, **prompts** the user invokes.
- Descriptions are behavior: names, argument guidance, and return shapes steer live decisions.
- The same server can run locally over stdio or remotely over HTTP; transport is deployment, not design.
- Verify with the Inspector before debugging through the model.
- Design small, describe clearly, validate everything, scope credentials tightly.

**Next module:** [Module 5: CLD Code in Action](../05-CLD-code-in-action/README.md) — CLD Code is itself an MCP host, and now you know what that means.

## Lessons

Full lesson-by-lesson notes, in course order:

| # | Lesson | Notes |
|---|--------|-------|
| 1 | Introducing MCP | [lessons/01-introducing-mcp](lessons/01-introducing-mcp/README.md) |
| 2 | MCP clients | [lessons/02-mcp-clients](lessons/02-mcp-clients/README.md) |
| 3 | Defining tools with MCP | [lessons/03-defining-tools-with-mcp](lessons/03-defining-tools-with-mcp/README.md) |
| 4 | The server inspector | [lessons/04-the-server-inspector](lessons/04-the-server-inspector/README.md) |
| 5 | Implementing a client | [lessons/05-implementing-a-client](lessons/05-implementing-a-client/README.md) |
| 6 | Defining resources | [lessons/06-defining-resources](lessons/06-defining-resources/README.md) |
| 7 | Accessing resources | [lessons/07-accessing-resources](lessons/07-accessing-resources/README.md) |
| 8 | Defining prompts | [lessons/08-defining-prompts](lessons/08-defining-prompts/README.md) |
| 9 | Prompts in the client | [lessons/09-prompts-in-the-client](lessons/09-prompts-in-the-client/README.md) |
| 10 | MCP review | [lessons/10-mcp-review](lessons/10-mcp-review/README.md) |
