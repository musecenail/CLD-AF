# Lesson 50: Project setup

**Source:** [Project setup — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/project-setup)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version. Note: the lesson page states that the files mentioned in its video are not available on the page, so this project is rebuilt here from the described architecture.

## What this lesson covers

- The hands-on project for the MCP section: a CLI chatbot that chats over a set of documents
- The three components you will build and how they divide responsibilities
- The two core document tools, plus the `@mention` and `/command` interaction patterns
- Why building both client and server is a teaching choice, not the usual production shape

We're going to build our own CLI-based chatbot to better understand how MCP clients and servers work together. Reading about clients and servers only gets you so far — this hands-on project gives you practical experience with both sides of the MCP architecture, and makes every message from the previous lesson concrete, because you'll write both the sender and the receiver.

## What We're Building

Our chatbot will be a command-line interface that allows users to chat with a set of documents. Here's what the system will include:

- A CLI-based chatbot interface
- Document reading and editing capabilities for CLD
- Document "mention" functionality using `@doc_name` syntax
- Command execution with `/command_name` syntax
- A collection of fake documents stored in memory

Each feature is chosen deliberately, so that every MCP primitive gets exercised. When the user asks a question, CLD reads documents through tools when it needs their contents, and can update a document when asked to make an edit. Typing `@` in the prompt offers the available documents — `deposition.md`, `design.md`, `financials.md`, `outlook.md`, `plan.md`, `spec.md` — each labeled as a resource; selecting one pulls that document's contents into the conversation, which is the resources primitive, driven by you and the application rather than by the model. Slash commands invoke pre-written prompt templates published by the server — the prompts primitive, again user-triggered. And the corpus itself is a handful of invented documents held in memory, so nothing touches disk and your attention stays on the protocol rather than file handling.

A typical exchange shows why this matters. Ask for a summary of the plan document, and the CLI sends your question plus the server's tool definitions to CLD; CLD requests the read tool, the client forwards the call, the server returns the text, and CLD summarizes. Type `@plan.md summarize this` instead, and the application fetches the resource itself and includes the contents up front — no tool call needed. Contrasting those two paths is the pedagogical heart of the project.

## System Architecture

The project consists of three main components working together:

- **Our MCP Client** — handles user interaction and the chat interface. This is the host application: it renders the CLI, handles `@` mentions and `/` commands, talks to CLD on Bedrock, and contains the MCP client that connects to the server. In the architecture diagrams this whole piece is "our server" in the web-application sense — not to be confused with the MCP server.
- **Our MCP Server** — provides tools for document operations. It's a separate program that owns the document operations and exposes them over the protocol.
- **Document Storage** — an in-memory collection of various file types that the MCP server reads and mutates. Because it lives inside the server process, edits made through the update tool persist for the life of the session and are visible to subsequent reads — a simple way for you to observe state changing through tool calls.

The MCP server will implement two core tools:

- A tool to read document contents, returning a document's text given its identifier
- A tool to update document contents, replacing a document's text with new text

Later lessons add resources, so documents can be mentioned and fetched by URI, and prompts, so commands like "reformat this document" come from the server. All documents — PDFs, spreadsheets, text files, markdown files — will be stored in memory rather than on disk, keeping the project simple and focused on MCP concepts.

Your own version might be organized like this (illustrative, not the course's files):

```text
project/
  main.py          # CLI entry point: chat loop, @ mentions, / commands
  mcp_client.py    # wraps the client session: list/call tools, read resources, get prompts
  mcp_server.py    # document server: tools, resources, prompts over an in-memory store
  documents.py     # the fake corpus: name -> contents
```

The client launches the server as a subprocess and speaks to it over stdio, matching the local transport from the previous lesson.

## Important Architecture Note

In real-world projects, you typically implement either an MCP client or an MCP server — not both. You might:

- Build an MCP server to distribute a service to other developers — your company's data or service, exposed to many Al applications, including ones you don't control
- Build an MCP client that connects to existing third-party MCP servers, published by providers or by other teams

Our project implements both components in a single codebase purely for educational purposes, so you can see how clients and servers interact with each other. Keeping that in mind prevents a common design error: coupling your client and server so tightly that neither is reusable, which defeats the purpose of a standard protocol.

## Key takeaways

- The project is a CLI chatbot over in-memory documents, built to exercise tools, resources (`@mentions`), and prompts (`/commands`).
- The MCP server owns document storage and exposes read/update tools; the client/CLI owns the conversation with CLD.
- Comparing model-driven tool reads with user-driven resource mentions shows why MCP has separate primitives.
- Real projects usually build one side only; both sides here is an educational device.

---

**Previous:** [Lesson 49: MCP clients](../49-mcp-clients/README.md) · **Next:** [Lesson 51: Defining tools with MCP](../51-defining-tools-with-mcp/README.md) · [Back to module overview](../../README.md)
