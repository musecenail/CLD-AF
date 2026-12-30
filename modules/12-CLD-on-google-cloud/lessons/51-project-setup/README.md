# Lesson 51: Project Setup

> **Source:** [Project setup on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/project-setup), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Describe the hands-on project for this section and its two components.
- Explain why the project builds both a client and a server even though real projects usually build one.
- Set up the starter project, configure credentials, install dependencies, and verify the basic chatbot runs.

## What you are building

The rest of this section is a build-along project: a command-line chatbot that lets a user work with a small collection of documents through natural language. It has two components that you will implement across the coming lessons:

- **An MCP client**, embedded in the chatbot application, which handles the conversation with the user, talks to CLD, and speaks the MCP protocol.
- **An MCP server**, which owns the documents and exposes them to CLD through tools.

The server offers CLD two tools: one to read a document's contents and one to update them. The documents themselves live in memory to keep the project focused on MCP mechanics rather than storage — a handful of pretend files with names like `document.pdf`, `spreadsheet.xlsx`, `report.txt`, and `spec.md`. When a user asks the chatbot to summarize the report or fix a paragraph in the spec, CLD decides which tool to call, the client forwards the call, and the server performs the read or edit.

This is a deliberately small system, but it exercises the full loop from the previous lesson: discovery, tool selection by the model, execution through the client/server pair, and results flowing back into the conversation. Later lessons extend the same project with resources and prompts, so the codebase you set up now carries through the whole section.

## An architecture note worth internalizing

In production work you almost always build **one side** of this pair:

- Build **only a server** when you want to expose your service's capabilities to Al applications that other people write. Your server is the product; clients you will never see connect to it.
- Build **only a client** when your application needs capabilities that existing servers already provide. You consume other developers' servers rather than writing your own.

Building both, as this project does, is an educational choice: implementing each side yourself is the fastest way to understand how they communicate, what each side is responsible for, and where the protocol boundary sits. Keep that framing in mind as you write code — in a real deployment these two components would typically live in different codebases, owned by different teams, versioned independently, and connected by configuration rather than by being developed side by side.

## Setting up the starter project

The lesson provides a downloadable starter archive (`cli_project.zip`) plus a completed version for checking your work. The setup sequence is:

1. **Download and extract** the starter project into your development directory and open the folder in your editor.
2. **Read the included README** — it carries the authoritative setup steps for the exact code you downloaded.
3. **Configure credentials.** The project reads its API key from a `.env` file in the project root:

   ```bash
   ANTHROPIC_API_KEY=your-key-here
   ```

   Treat that file as a secret: keep it out of version control (confirm `.env` is in `.gitignore`) and never paste its contents into prompts, issues, or logs.

4. **Install dependencies**, with `uv` recommended or plain `pip` as the alternative:

   ```bash
   # Recommended: uv manages the environment for you
   uv sync

   # Or with pip into your own virtual environment
   pip install -r requirements.txt
   ```

5. **Run the chatbot:**

   ```bash
   uv run main.py      # with uv
   python main.py      # with standard Python
   ```

6. **Smoke-test it.** At the chat prompt, ask something trivial like "what's 1+1?" A correct reply confirms credentials, dependencies, and the basic conversation loop all work before you add MCP machinery on top.

## What the starter already gives you

The starter is not an empty folder: basic chat with CLD already works, including the conversation loop you built earlier in the course. What it does not yet have is everything MCP — no server, no document tools, no client connection. That division is intentional. Each following lesson adds one layer: defining tools on the server, inspecting them, implementing the client, then resources and prompts. If the smoke test fails, fix it now; debugging credential or environment problems later, with protocol code in the mix, is much harder to untangle.

A note on credentials in this course context: the shared starter project is configured with an Anthropic API key in `.env`. When you adapt the project to run CLD through Vertex Al, the client-side model calls change (Google Cloud project, region, and application default credentials, as covered in the first section), while the MCP server and its document tools stay exactly the same — a practical demonstration of the transport- and provider-independence discussed earlier.

## Working habits for the section

- Keep the completed-project archive closed until you have attempted each step; comparing afterwards is where the learning consolidates.
- Run the chatbot after every lesson, not just at the end, so regressions are attributable to the last change.
- Watch which side of the boundary each new file belongs to. If a piece of code knows about documents, it belongs to the server; if it knows about the user or the conversation, it belongs to the client application.

## Key takeaways

- The section project is a CLI document chatbot: an MCP client in the app, an MCP server owning in-memory documents, with read and update tools.
- Real projects usually build only a client or only a server; building both here is for learning the protocol boundary.
- Setup is download, configure `.env`, install with `uv` or `pip`, run `main.py`, and smoke-test with a trivial question.
- The starter already chats with CLD; MCP capabilities are layered on lesson by lesson.

---

[← Previous: MCP clients](../50-mcp-clients/README.md) · [Module index](../../README.md) · [Next: Defining tools with MCP →](../52-defining-tools-with-mcp/README.md)
