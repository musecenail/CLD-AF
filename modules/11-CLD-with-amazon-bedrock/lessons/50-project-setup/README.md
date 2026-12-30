# Lesson 50: Project setup

**Source:** [Project setup — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/project-setup)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version. Note: the lesson page states that the files mentioned in its video are not available on the page, so this project is rebuilt here from the described architecture.

## What this lesson covers

- The hands-on project for the MCP section: a CLI chatbot that chats over a set of documents
- The three components you will build and how they divide responsibilities
- The two core document tools, plus the `@mention` and `/command` interaction patterns
- Why building both client and server is a teaching choice, not the usual production shape

## Why build both sides?

Reading about clients and servers only gets you so far. The MCP section therefore switches to a project: you will implement an MCP server that exposes document operations, and an MCP client inside a command-line chatbot that consumes them, with CLD (via Bedrock) deciding when to read or edit. Building both ends of the protocol in one codebase makes every message from the previous lesson concrete — you will see the tool list being requested, the call being forwarded, and the result coming back, because you wrote both the sender and the receiver.

## What the finished chatbot does

The application is a terminal chat interface over a small collection of documents. Its feature set is deliberately chosen so that each MCP primitive gets exercised:

- **Chat with document access.** The user asks questions; CLD reads documents through tools when it needs their contents, and can also update a document when asked to make an edit.
- **Document mentions with `@doc_name`.** Typing `@` in the prompt offers the available documents (for example `deposition.md`, `design.md`, `financials.md`, `outlook.md`, `plan.md`, `spec.md`), each labeled as a resource. Selecting one pulls that document's contents into the conversation — this is the resources primitive, driven by the user and the application rather than by the model.
- **Commands with `/command_name`.** Slash commands invoke pre-written prompt templates published by the server — the prompts primitive, again user-triggered.
- **Fake in-memory documents.** The corpus is a handful of invented documents of mixed types (markdown, text, and stand-ins for PDFs and spreadsheets) held in memory. Nothing touches disk, which keeps setup trivial and keeps attention on the protocol rather than file handling.

## System architecture

Three components, with a clean split:

1. **The MCP client and CLI.** This is the host application. It renders the chat interface, handles `@` mentions and `/` commands, talks to CLD on Bedrock, and contains the MCP client that connects to the server. In the architecture diagrams this whole piece is "our server" in the web-application sense — not to be confused with the MCP server.
2. **The MCP server.** A separate program that owns the document operations and exposes them over the protocol. It starts with two core tools:
   - a **read tool** that returns a document's contents given its identifier;
   - an **update tool** that replaces a document's contents with new text.
   Later lessons add resources (so documents can be mentioned and fetched by URI) and prompts (so commands like "reformat this document" come from the server).
3. **Document storage.** The in-memory dictionary of documents that the MCP server reads and mutates. Because it lives inside the server process, edits made through the update tool persist for the life of the session and are visible to subsequent reads — a simple way to observe state changing through tool calls.

A typical exchange: the user asks for a summary of the plan document. The CLI sends the question and the server's tool definitions to CLD; CLD requests the read tool; the client forwards the call; the server returns the document text; CLD summarizes. If the user instead types `@plan.md summarize this`, the application fetches the resource itself and includes the contents up front, and no tool call is needed. Contrasting those two paths is the pedagogical heart of the project.

## A realistic sketch of the layout

Your own version might be organized like this (illustrative, not the course's files):

```text
project/
  main.py          # CLI entry point: chat loop, @ mentions, / commands
  mcp_client.py    # wraps the client session: list/call tools, read resources, get prompts
  mcp_server.py    # document server: tools, resources, prompts over an in-memory store
  documents.py     # the fake corpus: name -> contents
```

The client launches the server as a subprocess and speaks to it over stdio, matching the local transport from the previous lesson.

## The important caveat: normally you build one side

In production work you almost always implement **either** a client **or** a server, not both:

- Build a **server** when you want to distribute a capability — your company's data or service — to many Al applications, including ones you do not control.
- Build a **client** (inside your application) when you want to consume servers that already exist, whether published by providers or by other teams.

This project implements both purely so the interaction is visible end to end. Keeping that in mind prevents a common design error: coupling your client and server so tightly that neither is reusable, which defeats the purpose of a standard protocol.

## Key takeaways

- The project is a CLI chatbot over in-memory documents, built to exercise tools, resources (`@mentions`), and prompts (`/commands`).
- The MCP server owns document storage and exposes read/update tools; the client/CLI owns the conversation with CLD.
- Comparing model-driven tool reads with user-driven resource mentions shows why MCP has separate primitives.
- Real projects usually build one side only; both sides here is an educational device.

---

**Previous:** [Lesson 49: MCP clients](../49-mcp-clients/README.md) · **Next:** [Lesson 51: Defining tools with MCP](../51-defining-tools-with-mcp/README.md) · [Back to module overview](../../README.md)
