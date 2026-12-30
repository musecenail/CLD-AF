# Project Setup

> **Source:** [Project setup on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/project-setup) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Describe the CLI chatbot project used throughout this section and its two components.
- Explain why the project builds both an MCP client and an MCP server, even though real projects usually build one.
- Set up the starter project: API key, dependencies, and a first run.
- Verify the baseline with questions whose answers you already know, and distinguish model answers from tool answers.

For the rest of this section, you'll learn MCP by building with it. You're going to put together a chatbot that runs in your terminal, and along the way you'll get hands-on time with both halves of the architecture — the client side and the server side — so you can watch them talk to each other.

By the time your setup is done, you'll be able to do two things: say what the client is responsible for and what the server is responsible for, and look at a reply and tell whether it arrived through a tool or came straight from the model.

## What We're Building

Let's say you want to chat with CLD about a small pile of documents — asking what's in them, asking for edits. That's exactly the app you'll build: a **command-line chatbot** whose users converse with CLD about a document collection. It has two main components, and you'll build both of them out lesson by lesson:

- An **MCP client**, embedded in the chatbot, which handles the user's side of the conversation and communicates with the server.
- A custom **MCP server**, which manages the documents and exposes operations on them.

Your server will eventually offer two tools — one that reads a document's contents and one that updates a document — and, in later lessons, resources for mentioning documents and a prompt for reformatting them. To keep your attention on the protocol rather than on storage engineering, you'll keep the documents **in memory** inside the server process. There's no database and no file persistence, so if you restart the server, the documents return to their initial state. That's a deliberate simplification: everything interesting in this section is about how client, server, and CLD interact, not about where bytes are stored.

## Important Architecture Note

Before you write any code, there's something you should know about how this project differs from the real world: out there, you'll almost never build both halves. You'll typically pick one of two postures:

- **You build a server** when you want to expose your service or data to other people's Al applications — you publish the integration once, and any MCP-capable client can use it.
- **You build a client** when your application needs capabilities that existing servers already provide — you connect to them rather than reimplementing their tools.

So why are you building both here? Purely so you can watch the two sides communicate and understand what each one is responsible for. Keep that framing in mind as you write code: when you're editing the server, imagine its consumers are strangers; when you're editing the client, imagine the server is someone else's product. That mental separation is what makes the architecture click.

## Project Setup

You'll start from a downloadable starter archive, `cli_project.zip`, with a completed version available separately for checking your work. Here's your setup sequence:

1. Download and extract the starter project, and open the folder in your editor.
2. Read the included README, which carries the authoritative setup instructions for the project.
3. Add your Anthropic API key to the project's `.env` file.
4. Install dependencies — **uv** is the recommended tool, with pip as the alternative.
5. Run the starter application to confirm everything works before you change anything.

## Running the Application

Head to your project directory in the terminal and you'll see the three files you'll live in for the rest of the section: `main.py` (the CLI application and chat loop), `mcp_client.py` (your client wrapper), and `mcp_server.py` (the document server). Starting the app takes one command:

```bash
# With uv (recommended)
uv run main.py

# With a standard Python environment
python main.py
```

If everything worked, you'll land at a chat prompt. At this stage your chatbot is essentially plain CLD with a terminal interface — the MCP pieces are stubs you'll fill in over the coming lessons.

Now **check the baseline yourself, with questions whose answers you already know.** First, ask something trivially verifiable, like what 1+1 is — and actually confirm the answer is 2, rather than merely noting that *a* reply appeared. A correct answer proves several things at once: your API key is valid, your dependencies installed correctly, and the chat loop round-trips messages properly. If any layer were broken, this is where you'd find out, while the system is still simple.

Second, ask something like what the documents say. Whatever comes back at this stage **cannot** have come from document tools, because those tools don't exist yet — it's the model answering on its own, possibly with a plausible-sounding invention or an honest admission that it has no access. Notice which component will own that work once it exists: the server manages document operations, and the client handles your side of the conversation. That distinction is the conceptual heart of the section: being able to tell whether a reply came through a tool or straight from the model. Once your server exists, document questions should be answered from contents fetched through it, and comparing the before and after behavior is how you'll know the integration is really working rather than the model improvising.

## A check worth keeping

The habit behind those two questions is worth carrying beyond this project: match how carefully you verify to the cost of being wrong. A broken setup discovered now costs you two questions. The same breakage discovered three lessons later — after you've written tools, a client, and resources on top of it — costs you an afternoon of debugging layers that were never the problem.

So every time you add a layer to an API project, whether it's a tool, a data source, or an MCP server, ask the running system one question whose answer you already know before you build the next layer. A verified baseline is the only baseline you can debug against.

With your environment proven, you're ready to start implementing MCP features. The section proceeds in dependency order: you'll define the server's tools, test them in isolation with the inspector, implement the client methods that list and call tools, then add resources and prompts on both sides. By the end, your chatbot will read and edit documents through the server, accept `@`-mentions that inject document contents into the prompt, and offer a slash-command prompt for reformatting — each feature arriving through the protocol rather than through code hard-wired into the chatbot.

## Downloads

- **Starter project (`cli_project.zip`)** — the chatbot project you'll build on for the rest of this section.
- **Completed project (`cli_project_COMPLETE.zip`)** — the finished version, for checking your work.

## Key takeaways

- The section project is a CLI chatbot plus a document MCP server; documents live in memory so attention stays on the protocol.
- Real projects build a client *or* a server; building both here is for learning how they communicate.
- Setup: extract the starter, add your API key to `.env`, install with uv (or pip), run `main.py`.
- Verify the baseline with known-answer questions, and notice that pre-tools answers about documents come from the model alone — distinguishing tool answers from model answers is the skill this section builds.

---

**Previous:** [Lesson 48: MCP clients](../48-mcp-clients/README.md) · **Next:** [Lesson 50: Defining tools with MCP](../50-defining-tools-with-mcp/README.md) · [Back to module overview](../../README.md)
