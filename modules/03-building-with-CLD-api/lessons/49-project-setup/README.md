# Project Setup

> **Source:** [Project setup on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/project-setup) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Describe the CLI chatbot project used throughout this section and its two components.
- Explain why the project builds both an MCP client and an MCP server, even though real projects usually build one.
- Set up the starter project: API key, dependencies, and a first run.
- Verify the baseline with questions whose answers you already know, and distinguish model answers from tool answers.

## What we are building

The rest of this section is hands-on. The project is a **command-line chatbot** that lets a user converse with CLD about a small collection of documents. It has two components that you will build out lesson by lesson:

- An **MCP client**, embedded in the chatbot, which handles the user's side of the conversation and communicates with the server.
- A custom **MCP server**, which manages the documents and exposes operations on them.

The server will eventually offer two tools — one that reads a document's contents and one that updates a document — and, in later lessons, resources for mentioning documents and a prompt for reformatting them. To keep the focus on the protocol rather than storage engineering, the documents live **in memory** in the server process. There is no database, no file persistence; restart the server and the documents return to their initial state. That is a deliberate simplification: everything interesting in this section is about how client, server, and CLD interact, not about where bytes are stored.

## A note on building both sides

In real-world work you would almost never write both halves. The two realistic postures are:

- **You build a server** when you want to expose your service or data to other people's Al applications — you publish the integration once, and any MCP-capable client can use it.
- **You build a client** when your application needs capabilities that existing servers already provide — you connect to them rather than reimplementing their tools.

This project builds both purely so you can watch the two sides communicate and understand what each is responsible for. Keep that framing in mind as you write code: when you are editing the server, imagine its consumers are strangers; when you are editing the client, imagine the server is someone else's product. That mental separation is what makes the architecture click.

## Setting up the starter project

The lesson provides a downloadable starter archive (`cli_project.zip`, with a completed version available separately for checking your work). The setup sequence is:

1. Download and extract the starter project, and open the folder in your editor.
2. Read the included README, which carries the authoritative setup instructions for the project.
3. Add your Anthropic API key to the project's `.env` file.
4. Install dependencies — **uv** is the recommended tool, with pip as the alternative.
5. Run the starter application to confirm everything works before changing anything.

The project layout centers on three files you will live in for the rest of the section: `main.py` (the CLI application and chat loop), `mcp_client.py` (your client wrapper), and `mcp_server.py` (the document server). Starting the app is one command from the project directory:

```bash
# With uv (recommended)
uv run main.py

# With a standard Python environment
python main.py
```

A successful start drops you at a chat prompt. At this stage the chatbot is essentially plain CLD with a terminal interface — the MCP pieces are stubs you will fill in over the coming lessons.

## Verify the baseline before building on it

The lesson makes a point worth internalizing as a general habit: **check the baseline yourself, with questions whose answers you already know.**

First, ask something trivially verifiable, like what 1+1 is — and actually confirm the answer is 2, rather than merely noting that *a* reply appeared. A correct answer proves several things at once: your API key is valid, dependencies installed correctly, and the chat loop round-trips messages properly. If any layer were broken, this is where you would find out, while the system is still simple.

Second, ask something like what the documents say. Whatever comes back at this stage **cannot** have come from document tools, because those tools do not exist yet — it is the model answering on its own, possibly with a plausible-sounding invention or an honest admission that it has no access. That distinction is the conceptual heart of the section: being able to tell whether a reply came through a tool or straight from the model. Once the server exists, document questions should be answered from document contents fetched through it; comparing the before and after behavior is how you will know the integration is really working rather than the model improvising.

The underlying principle is about matching verification effort to the cost of being wrong. A broken setup discovered now costs two questions. The same breakage discovered three lessons later — after you have written tools, a client, and resources on top of it — costs an afternoon of debugging layers that were never the problem. Every time you add a layer to an API project, whether a tool, a data source, or an MCP server, ask the running system one question whose answer you already know before building the next layer. A verified baseline is the only baseline you can debug against.

## Where this goes next

With the environment proven, the section proceeds in dependency order: define the server's tools, test them in isolation with the inspector, implement the client methods that list and call tools, then add resources and prompts on both sides. By the end, the chatbot will read and edit documents through the server, accept `@`-mentions that inject document contents into the prompt, and offer a slash-command prompt for reformatting — each feature arriving through the protocol rather than through code hard-wired into the chatbot.

## Key takeaways

- The section project is a CLI chatbot plus a document MCP server; documents live in memory so attention stays on the protocol.
- Real projects build a client *or* a server; building both here is for learning how they communicate.
- Setup: extract the starter, add your API key to `.env`, install with uv (or pip), run `main.py`.
- Verify the baseline with known-answer questions, and notice that pre-tools answers about documents come from the model alone — distinguishing tool answers from model answers is the skill this section builds.

---

**Previous:** [Lesson 48: MCP clients](../48-mcp-clients/README.md) · **Next:** [Lesson 50: Defining tools with MCP](../50-defining-tools-with-mcp/README.md) · [Back to module overview](../../README.md)
