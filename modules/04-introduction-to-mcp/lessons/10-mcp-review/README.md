# Lesson 10: MCP review

> **Source:** [MCP review — Introduction to Model Context Protocol, CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol/mcp-review). These are original study notes written to mirror the lesson; they are not Anthropic's lesson text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- State the three core MCP server primitives and who controls each one.
- Give a concrete example of each primitive from the course project and from CLD's own interface.
- Apply a simple decision guide to choose the right primitive for a new capability.
- Explain why the control distinction, not the data type, is the real dividing line.

You have built a complete MCP server and client: tools the model calls, resources your application reads, and prompts your user invokes.

This review distills the whole course into one organizing insight. Each primitive is controlled by a different part of your application stack:

| Primitive | Controlled by | Serves |
|-----------|---------------|--------|
| Tools | CLD (the model) | The model's ability to act |
| Resources | Your application code | The app's UI and context assembly |
| Prompts | The user | The user's chosen workflows |

Everything else you learned, decorators, URIs, and message types, is mechanics in service of that table.

So when you design a server and wonder how to expose a capability, ask your first question in the right order. Not "what does it return?" but "who should decide when this happens?" Your answer picks the primitive.

## Tools: Model-Controlled

Tools are controlled entirely by CLD. The model reads the tool definitions your server advertises, decides during its reasoning whether a call is needed, chooses the tool and its arguments, and uses the result to continue the task.

Your code executes faithfully and returns results; the initiative belongs to the model.

That makes tools your way to give CLD new capabilities it can use autonomously, without a human scripting each step.

Picture the canonical example. You ask CLD to calculate the square root of 3 using JavaScript. CLD decides to invoke a JavaScript execution tool and run the computation, rather than estimating the answer itself. Nobody pressed a "calculate" button. The model recognized a job for a tool and used it.

Your course project worked the same way. When you asked about a document's contents, CLD chose the read tool. When you asked for a change, it chose the edit tool, sequencing the two itself when a task needed both.

Draw the design consequence: because the model is your decision-maker, your tool names and descriptions are user interface for the model. Their clarity directly determines how reliably CLD uses each capability.

## Resources: App-Controlled

Resources are controlled by your application code. Your app decides when to fetch resource data and what to do with it.

You will use them in two canonical ways: populating your UI, and adding context to conversations. CLD does not request resources and may not even know they exist. It simply finds the resulting context in front of it.

Your course project used resources both ways:

- **Autocomplete data.** When you typed `@`, your application code read the document-list resource to populate the suggestion menu. That data served your interface, not the model, and CLD never saw the list.
- **Prompt augmentation.** When you mentioned a document, your application code read its contents through the templated resource and injected them into the prompt, so CLD answered with the material already in context.

You can see the same pattern in CLD's own interface, in features like "Add from Google Drive." Application code determines which documents to offer, fetches the chosen one's content, and injects it into the chat context.

Your user picks. Your app fetches. The model reads.

Whenever your application already knows what data is relevant, resources are your mechanism, and you spend no tool-call round trip getting it in front of CLD.

## Prompts: User-Controlled

Prompts are triggered by user actions: a button click, a menu selection, or a slash command.

Your user decides when a predefined workflow runs. Your server supplies the tested instructions. CLD executes them, typically by orchestrating tools.

That makes prompts your primitive for workflows users trigger on demand, the recurring, well-understood jobs where consistency beats improvisation.

Look at CLD's interface and you will see this idea made visible in the workflow buttons beneath the chat input. Each is a predefined, optimized workflow your user can start with a single click, instead of composing instructions.

Your course project had the same idea in miniature. `/format` was one command with one argument, and your carefully written template did the rest.

Draw the design consequence here too. Because a human starts the workflow, make your prompts discoverable and self-explanatory, with names users recognize and descriptions that say what will happen. Let your template carry all the detail your user would otherwise have to supply.

## Choosing the Right Primitive

When you face a new capability, run it through three questions:

- **Do you need to give CLD new capabilities?** Choose **tools**. If the model should decide, in the flow of reasoning, that an action or lookup is required, expose it as a tool.
- **Do you need to get data into your app, for UI or for context?** Choose **resources**. If your code knows when the data is needed, rendering a menu or assembling a prompt, read it as a resource.
- **Do you want predefined workflows users can trigger?** Choose **prompts**. If a human should consciously start a known procedure, publish it as a prompt.

Check the guide against your course project. Editing a document is an action CLD should sequence itself, so it is a tool. The document list for autocomplete is data your app needs to render UI, so it is a resource. Reformatting to markdown is a named workflow your user starts deliberately, so it is a prompt.

Notice that the same underlying system, your documents, legitimately appears in all three primitives. You choose per capability, by controller, not per data source.

Watch for two common misassignments. If you expose everything as tools, you force the model to discover context your app could have supplied and workflows your user should have triggered. If you use prompts for steps the model should improvise, you turn flexible reasoning into a rigid script. When a capability feels awkward in its primitive, the controller question usually reveals why.

You can see all three working together in CLD's official interface. Workflow buttons demonstrate prompts, the Google Drive integration shows resources, and code execution or calculation behind the scenes is tools.

Three primitives, three controllers, one coherent system. That is the architecture you have now built a small version of yourself.

### Course recap

Across these ten lessons, you have seen why MCP exists, shifting the integration burden into reusable servers, and traced the client–server message flow and its transport independence.

You defined tools, resources, and prompts with SDK decorators, tested each in the Inspector, and implemented the client methods to list and call tools, read resources with MIME-aware handling, and list and retrieve prompts with interpolation.

The final assessment follows this review in the Academy course.

## Key takeaways

- The three primitives divide by control: tools are model-controlled, resources are app-controlled, prompts are user-controlled.
- Tools give CLD autonomous capabilities (e.g., choosing to run JavaScript for a calculation).
- Resources serve the app: UI data like autocomplete, and context injection like document mentions or "Add from Google Drive."
- Prompts serve users: predefined workflows triggered by buttons, menus, or slash commands, like `/format`.
- Choose by asking who should decide: new capability for CLD → tool; data for the app → resource; workflow for the user → prompt.

---

**Previous:** [Lesson 9: Prompts in the client](../09-prompts-in-the-client/README.md) · [Module overview](../../README.md)
