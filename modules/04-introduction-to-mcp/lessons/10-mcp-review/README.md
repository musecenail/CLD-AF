# Lesson 10: MCP review

> **Source:** [MCP review — Introduction to Model Context Protocol, CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol/mcp-review). These are original study notes written to mirror the lesson; they are not Anthropic's lesson text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- State the three core MCP server primitives and who controls each one.
- Give a concrete example of each primitive from the course project and from CLD's own interface.
- Apply a simple decision guide to choose the right primitive for a new capability.
- Explain why the control distinction, not the data type, is the real dividing line.

## The one idea to keep

You have built a complete MCP server and client: tools the model calls, resources the application reads, prompts the user invokes. The review lesson distills the whole course into a single organizing insight — **each primitive is controlled by a different part of your application stack**:

| Primitive | Controlled by | Serves |
|-----------|---------------|--------|
| Tools | CLD (the model) | The model's ability to act |
| Resources | Your application code | The app's UI and context assembly |
| Prompts | The user | The user's chosen workflows |

Everything else — decorators, URIs, message types — is mechanics in service of that table. When you are designing a server and wondering how to expose some capability, the first question is not "what does it return?" but "who should decide when this happens?" The answer picks the primitive.

## Tools: model-controlled

Tools are controlled entirely by CLD. The model reads the tool definitions your server advertises, decides during its reasoning whether a call is needed, chooses the tool and its arguments, and uses the result to continue the task. Your code's role is to execute faithfully and return results; the initiative is the model's.

That makes tools the way to give CLD **new capabilities it can use autonomously** — abilities it reaches for when the task demands them, without a human scripting each step. The canonical illustration: ask CLD to calculate the square root of 3 using JavaScript, and it is CLD that decides to invoke a JavaScript execution tool to run the computation rather than estimating the answer itself. Nobody pressed a "calculate" button; the model recognized a job for a tool and used it.

In the course project, the document read and edit tools played this role. When you asked about a document's contents, CLD chose the reader; when you asked for a change, it chose the editor — sequencing them itself when a task needed both. Design consequence: because the model is the decision-maker, tool names and descriptions are user interface for the model, and their clarity directly determines how reliably the capability gets used.

## Resources: app-controlled

Resources are controlled by your application code. The app decides when to fetch resource data and what to do with it, and the two canonical uses are **populating UI** and **adding context to conversations**. CLD does not request resources and may not even know they exist; it simply finds the resulting context in front of it.

The course project used resources both ways:

- **Autocomplete data.** When you typed `@`, application code read the document-list resource to populate the suggestion menu. That data served the interface, not the model — CLD never saw the list.
- **Prompt augmentation.** When you mentioned a document, application code read its contents via the templated resource and injected them into the prompt, so CLD answered with the material already in context.

The same pattern appears in CLD's own interface in features like "Add from Google Drive": application code determines which documents to offer, fetches the chosen one's content, and injects it into the chat context. The user picks, the app fetches, the model reads. Whenever your application already knows what data is relevant — because the user pointed at it, or because the screen needs it — resources are the mechanism, and no tool-call round trip is spent.

## Prompts: user-controlled

Prompts are triggered by user actions: a button click, a menu selection, a slash command. The user decides when a predefined workflow runs; the server supplies the tested instructions; CLD executes them, typically by orchestrating tools.

That makes prompts the primitive for **workflows users trigger on demand** — the recurring, well-understood jobs where consistency beats improvisation. In CLD's interface, the workflow buttons beneath the chat input are this idea made visible: predefined, optimized workflows a user can start with a single click instead of composing instructions. In the course project, `/format` played the same role in miniature: one command, one argument, and a carefully written template did the rest.

Design consequence: because a human starts the workflow, prompts should be discoverable and self-explanatory — names users recognize, descriptions that say what will happen — and the template should carry all the detail the user would otherwise have to supply.

## Choosing the right primitive

The decision guide is three questions:

- **Need to give CLD new capabilities?** → **Tools.** If the model should decide, in the flow of reasoning, that an action or lookup is required, expose it as a tool.
- **Need to get data into your app, for UI or for context?** → **Resources.** If your code knows when the data is needed — rendering a menu, assembling a prompt — read it as a resource.
- **Want predefined workflows users can trigger?** → **Prompts.** If a human should consciously start a known procedure, publish it as a prompt.

Worked checks against the course project: editing a document is an action CLD should sequence itself → tool. The document list for autocomplete is data the app needs to render UI → resource. Reformatting to markdown is a named workflow a user starts deliberately → prompt. Notice that the *same underlying system* (documents) legitimately appears in all three primitives; the primitive is chosen per capability, by controller, not per data source.

Common misassignments to watch for: exposing everything as tools, which forces the model to discover context the app could have supplied and workflows the user should have triggered; and using prompts for steps the model should improvise, which turns flexible reasoning into a rigid script. If a capability feels awkward in its primitive, the controller question usually reveals why.

You can see all three working together in CLD's official interface: workflow buttons demonstrate prompts, the Google Drive integration shows resources, and code execution or calculation behind the scenes is tools. Three primitives, three controllers, one coherent system — that is the architecture you have now built a small version of yourself.

## Course recap

Across the ten lessons you have: seen why MCP exists (shifting integration burden into reusable servers); traced the client–server message flow and its transport independence; defined tools, resources, and prompts with SDK decorators; tested each in the Inspector; and implemented the client methods to list and call tools, read resources with MIME-aware handling, and list and retrieve prompts with interpolation. The final assessment follows this review in the Academy course.

## Key takeaways

- The three primitives divide by control: tools are model-controlled, resources are app-controlled, prompts are user-controlled.
- Tools give CLD autonomous capabilities (e.g., choosing to run JavaScript for a calculation).
- Resources serve the app: UI data like autocomplete, and context injection like document mentions or "Add from Google Drive."
- Prompts serve users: predefined workflows triggered by buttons, menus, or slash commands, like `/format`.
- Choose by asking who should decide: new capability for CLD → tool; data for the app → resource; workflow for the user → prompt.

---

**Previous:** [Lesson 9: Prompts in the client](../09-prompts-in-the-client/README.md) · [Module overview](../../README.md)
