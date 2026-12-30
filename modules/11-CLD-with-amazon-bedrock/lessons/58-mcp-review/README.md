# Lesson 58: MCP review

**Source:** [MCP review — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/mcp-review)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- A recap of the three MCP server primitives built in this section
- The organizing insight: each primitive is controlled by a different part of the stack
- Concrete examples of each control model in real interfaces
- A decision guide for choosing the right primitive when designing a server

Now that we've built our MCP server, let's recap the three core server primitives and understand when to use each one. You've built all three into the document server and consumed all three from the client, and the cleanest way to remember them is not by their mechanics but by who decides when they fire. The key insight is that each primitive is controlled by a different part of your application stack:

| Primitive | Controlled by | In the document project |
|---|---|---|
| Tools | The model (CLD) | `read_document`, `edit_document` |
| Resources | The application | `docs://documents`, `docs://documents/{doc_id}` |
| Prompts | The user | `/format` |

Every design question in MCP reduces, sooner or later, to placing a capability in the right row of that table.

## Tools: Model-Controlled

Tools are controlled entirely by CLD. The Al model decides when to call these functions — whether to call one, which one, and with what arguments — and the results are used directly by CLD to accomplish tasks. Neither your application nor the user directs the call; they merely make the capability available and, in well-built applications, approve sensitive actions.

Use tools when you want to give CLD additional capabilities. For example, if you ask CLD to calculate the square root of 3 using JavaScript, CLD will automatically decide to use a JavaScript execution tool to provide the answer. The decision to use the tool was 100% model-controlled — CLD recognized it needed to execute code and chose the appropriate tool without any prompting from the application or user.

In the document project, the same pattern appears when you ask a question about a document you didn't mention: CLD chooses the read tool on its own initiative, and chooses the edit tool when you ask for a change. Use tools whenever the capability is an action or a fetch whose necessity only the model can judge mid-task — searching, calculating, querying, writing, calling other APIs.

The design obligations that come with model control follow from that: descriptions must be written for the model, arguments must be forgiving and well-documented, and errors must be recoverable, because the caller is reasoning probabilistically rather than following your code path.

## Resources: App-Controlled

Resources are controlled by your application code. Your app decides when to fetch resource data and how to use it, typically for UI purposes or to add context to conversations. CLD may ultimately read the content, but it never requests the fetch.

Use resources when you need to get data into your app. Common examples include:

- Populating autocomplete options in your UI
- Fetching documents to display in a file picker
- Adding context to messages before sending them to CLD

The document project's `@` mentions are the worked example: your app reads the document list to build the completion menu, then reads the chosen document and splices it into the prompt. In CLD's web interface, the "Add from Google Drive" feature demonstrates this perfectly. The application fetches a list of available documents and displays them in the UI, then injects the selected document's content into the chat context.

## Prompts: User-Controlled

Prompts are controlled by users. They decide when to trigger these predefined workflows through direct actions like clicking buttons, selecting menu options, or using slash commands.

Use prompts when you want to implement predefined workflows that users can easily access. In CLD's interface, you'll see workflow buttons below the chat input that let users quickly start common tasks like writing, learning, or coding. In the document project, `/format` is the example: nothing happens until you pick the command and supply a document, and then the server's tested instructions run the workflow.

## Choosing the Right Primitive

When building your MCP server, think about who needs to control each piece of functionality:

- **Need to extend CLD's capabilities?** Use tools
- **Need to get data into your app's UI?** Use resources
- **Need to offer users predefined workflows?** Use prompts

These are high-level guidelines to help you choose the right primitive based on your specific use case. Each serves a different part of the application stack — tools serve the model, resources serve the app, and prompts serve the users. When you're unsure where a capability belongs, ask who should decide that it fires, and the answer picks the primitive for you.

## Key takeaways

- Tools are model-controlled: CLD decides when to call them, so write descriptions and errors for the model.
- Resources are app-controlled: your code fetches data for UI and context, as with `@` mentions and file pickers.
- Prompts are user-controlled: predefined workflows triggered by buttons, menus, or slash commands.
- Choose by asking who needs to control the functionality — model, app, or user.

---

**Previous:** [Lesson 57: Prompts in the client](../57-prompts-in-the-client/README.md) · **Next:** [Lesson 59: CLD Code in action](../59-CLD-code-in-action/README.md) · [Back to module overview](../../README.md)
