# Lesson 59: MCP Review

> **Source:** [MCP review on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/mcp-review), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Name the three MCP primitives and who controls each one.
- Choose the right primitive for a given feature using the control question.
- Recognize all three primitives in a real product interface.
- Recap how the section project used each primitive.

Now that you have built your MCP server, let's review the three core primitives and when to reach for each one. The key insight is who controls each primitive, and what purpose it serves in your application. Ask "who is in control here?" and the right primitive usually names itself.

| Primitive | Controlled by | Serves | In the project |
|---|---|---|---|
| Tools | The model | CLD's capabilities | `read_doc_contents`, `edit_document` |
| Resources | Your application | UI and context | Document list for autocomplete, contents for mentions |
| Prompts | The user | Predefined workflows | The `/format` command |

## Tools: Model-Controlled

Tools are controlled entirely by CLD. The model decides whether and when to call them, based on the conversation, and uses the results directly in its reasoning to get the task done.

Use tools when you want to give CLD additional capabilities. Ask CLD to calculate the square root of 3 using JavaScript, for example, and it will decide on its own to use a JavaScript execution tool to give you an accurate answer. Nobody clicked anything, and your application code did not pre-fetch the result. That autonomy is the point: tools handle the open-ended middle of a task, where the next step depends on what the model just learned.

Design implications follow from model control. Descriptions must persuade and instruct the model, arguments must be forgiving of model-generated values, and errors must come back as information CLD can act on. You are designing an interface for a reasoning agent, not for a deterministic caller.

## Resources: App-Controlled

Resources are controlled by your application code. Your app decides when to fetch resource data and how to use it, typically for UI purposes or to add context to a conversation before it reaches CLD.

Use resources when you need to get data into your app. Common examples include:

- Populating autocomplete options in your UI
- Adding context to messages before sending them to CLD
- Displaying lists of available documents or files

In the project, you used resources to fetch autocomplete suggestions and to augment prompts with document contents. The application, responding to the user's typing, knows exactly what is needed and when — which is why the document list and mention contents are resources rather than tools.

Design implications: resources should be cheap, predictable reads with clear URIs and MIME types, shaped for your UI and prompt-assembly code. Determinism is a feature; the application expects the same answer every time.

## Prompts: User-Controlled

Prompts are triggered by user actions. Users decide when to run these predefined workflows, through UI interactions like button clicks, menu selections, or slash commands. The server supplies the engineered instructions, and CLD executes them.

Use prompts for workflows users should be able to trigger on demand. They are perfect for:

- Predefined conversation starters
- Common task templates
- Specialized workflows optimized for specific use cases

The `/format` command is the project example: a specialized, tested workflow the user invokes explicitly instead of describing it from scratch.

Design implications: prompts are product surface. Name them like commands, describe them like features, keep the set small and excellent, and maintain the wording as models and tools evolve.

## Real-World Examples

You can see all three primitives in action in CLD's own interface. The conversation starter buttons below the chat input are prompts in spirit: user-controlled workflows that begin predefined interactions.

The "Add from Google Drive" option shows resources at work. When you click it, the application fetches a list of your documents and displays them in the UI. That is app-controlled behavior serving the interface, and CLD is not involved until you pick something.

And when you ask CLD to perform a calculation or execute code, you are seeing tools. CLD automatically decides to use an available tool, such as JavaScript execution, to provide an accurate result in the middle of its reasoning.

## Choosing the Right Primitive

Here is a quick decision guide. When you design a feature, ask in order:

- **Need to extend CLD's capabilities?** Should CLD decide to do this, mid-task, based on context? Use tools.
- **Need data for your app's UI or context?** Does your application need it to render something or assemble context? Use resources.
- **Want to offer predefined workflows to users?** Should the user trigger this as a named, repeatable workflow? Use prompts.

Treat these as high-level guidelines for choosing the right approach, not rules that forbid overlap. Edge cases exist: the document contents in this project are reachable as both a tool and a resource, deliberately, because both controllers legitimately need them. What the guide prevents is the common category errors — making CLD spend turns fetching data your app already knew it needed (that should be a resource), hard-coding a workflow into your UI that users cannot discover or reuse (that should be a prompt), or burying a capability in prompt text that CLD cannot reliably invoke (that should be a tool).

Across this section you built both sides of MCP: a server exposing tools, resources, and a prompt; an inspector-verified development loop; and a client wrapper for each primitive, ending in a chatbot where mentions inject context, commands trigger workflows, and CLD edits documents through tools. The same architecture scales to production — only servers, transports, and credentials change.

Remember the shorthand: each primitive serves a different part of your application ecosystem. Tools serve the model, resources serve your app, and prompts serve your users.

## Key takeaways

- Tools are model-controlled and extend CLD's capabilities; resources are application-controlled and feed UI/context; prompts are user-controlled predefined workflows.
- Choose by asking who decides: CLD, your code, or the user.
- Overlap is legitimate when two controllers need the same data; category errors are the thing to avoid.
- Tools serve the model, resources serve your app, prompts serve your users.

---

[← Previous: Prompts in the client](../58-prompts-in-the-client/README.md) · [Module index](../../README.md) · [Next: Agents and workflows →](../60-agents-and-workflows/README.md)
