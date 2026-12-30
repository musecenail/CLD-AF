# Lesson 51: Project Setup

> **Source:** [Project setup on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/project-setup), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Describe the hands-on project for this section and its two components.
- Explain why the project builds both a client and a server even though real projects usually build one.
- Set up the starter project, configure credentials, install dependencies, and verify the basic chatbot runs.

We're going to build a chatbot you run from the command line. It shows how an MCP client and an MCP server work together, and building it gives you hands-on practice with both sides of the architecture.

## What We're Building

Your chatbot lets a user work with a small collection of documents just by talking to it in plain language. It has two main parts, and you will build both across the coming lessons:

- An MCP client, inside the chatbot application, that handles the conversation with the user, talks to CLD, and speaks the MCP protocol
- An MCP server that owns the documents and gives CLD tools for working with them

The server exposes two tools to CLD:

- A tool to read a document's contents
- A tool to update a document's contents

To keep the focus on MCP rather than storage, the documents live in memory. They are pretend files with names like `document.pdf`, `spreadsheet.xlsx`, `report.txt`, and `spec.md`.

So when a user asks the chatbot to summarize the report or fix a paragraph in the spec, CLD picks the tool, the client forwards the call, and the server does the read or the edit. It is a small system on purpose, but it runs the full loop from the previous lesson: discovery, tool selection by the model, execution through the client and server, and results flowing back into the conversation. Later lessons extend this same project with resources and prompts, so the code you set up now carries you through the whole section.

## Important Architecture Note

In a real project, you usually build one side of this pair, not both. You might build:

- Just an MCP server, to expose what your service can do to Al applications that other people write. Your server is the product, and clients you never see connect to it.
- Just an MCP client, to connect your application to servers other developers have already built, instead of writing your own.

Here you build both purely to learn. Implementing each side yourself is the quickest way to see how they communicate, what each side is responsible for, and where the protocol boundary sits.

Keep that in mind as you write code. In a real deployment, these two components would usually live in different codebases, owned by different teams, versioned independently, and joined by configuration — not developed side by side like this.

## Project Setup

Download `cli_project.zip` from the Downloads section at the end of the lesson. Extract it into the directory where you like to work, and open the project folder in your code editor.

There is also a completed version of the project for checking your work. Keep that archive closed until you have tried each step yourself — comparing afterwards is where the learning sticks.

## Configuration

The project comes with a README.md that has the detailed setup steps for the exact code you downloaded, so read it first. In short, you need to:

1. Add your Anthropic API key to the `.env` file
2. Install dependencies with uv (recommended) or pip

Your `.env` file should contain:

```bash
ANTHROPIC_API_KEY=your-key-here
```

Treat that file as a secret. Keep it out of version control — check that `.env` is listed in `.gitignore` — and never paste its contents into prompts, issues, or logs.

For dependencies, uv manages the environment for you:

```bash
# Recommended: uv manages the environment for you
uv sync

# Or with pip into your own virtual environment
pip install -r requirements.txt
```

One note on credentials in this course: the shared starter is set up with an Anthropic API key in `.env`. If you later adapt the project to run CLD through Vertex Al, only the client-side model calls change — Google Cloud project, region, and application default credentials, as you covered in the first section. The MCP server and its document tools stay exactly the same. That is the transport and provider independence from the last lesson, in practice.

## Running the Project

Once setup is done, go to your project directory in the terminal and run:

```bash
# If using uv (recommended)
uv run main.py

# If using standard Python
python main.py
```

You should see a chat prompt. Test it with a simple question like "what's 1+1?" A correct reply tells you your credentials, dependencies, and basic conversation loop all work before you add any MCP machinery on top.

The starter already includes basic chat with CLD, including the conversation loop from earlier in the course. What it does not have yet is anything MCP — no server, no document tools, no client connection. That split is deliberate. Each following lesson adds one layer: defining tools on the server, inspecting them, implementing the client, then resources and prompts.

If the smoke test fails, fix it now. Untangling a credential or environment problem later, with protocol code in the mix, is much harder. And as you go, run the chatbot after every lesson, not just at the end, so any breakage points at the last change you made. Watch which side of the boundary each new file belongs to, too: if code knows about documents, it belongs to the server; if it knows about the user or the conversation, it belongs to the client application.

## Downloads

- **Starter project (`cli_project.zip`)** — the chatbot project you build on for the rest of this section.
- **Completed project (`cli_project_COMPLETE.zip`)** — the finished version, for checking your work.

## Key takeaways

- The section project is a CLI document chatbot: an MCP client in the app, an MCP server owning in-memory documents, with read and update tools.
- Real projects usually build only a client or only a server; building both here is for learning the protocol boundary.
- Setup is download, configure `.env`, install with `uv` or `pip`, run `main.py`, and smoke-test with a trivial question.
- The starter already chats with CLD; MCP capabilities are layered on lesson by lesson.

---

[← Previous: MCP clients](../50-mcp-clients/README.md) · [Module index](../../README.md) · [Next: Defining tools with MCP →](../52-defining-tools-with-mcp/README.md)
