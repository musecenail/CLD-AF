# Lesson 58: MCP review

**Source:** [MCP review — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/mcp-review)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- A recap of the three MCP server primitives built in this section
- The organizing insight: each primitive is controlled by a different part of the stack
- Concrete examples of each control model in real interfaces
- A decision guide for choosing the right primitive when designing a server

## The organizing insight: who is in control?

You have now built all three primitives into the document server and consumed all three from the client. The cleanest way to remember them is not by their mechanics but by **who decides when they fire**:

| Primitive | Controlled by | In the document project |
|---|---|---|
| Tools | The model (CLD) | `read_document`, `edit_document` |
| Resources | The application | `docs://documents`, `docs://documents/{doc_id}` |
| Prompts | The user | `/format` |

Every design question in MCP reduces, sooner or later, to placing a capability in the right row of that table.

## Tools: model-controlled

Tools extend what CLD can *do*. The model decides whether to call one, which one, and with what arguments; the result flows back into the model's context so it can continue the task. Neither the application nor the user directs the call — they merely make the capability available and, in well-built applications, approve sensitive actions.

The canonical illustration: ask CLD for the square root of 3 computed with JavaScript. If a code-execution tool is available, CLD recognizes the request calls for exact computation, selects the tool, runs it, and answers from the result. Nobody told it to; the decision was entirely the model's. In the document project, the same pattern appears when you ask a question about a document you did not mention — CLD chooses the read tool on its own initiative, and chooses the edit tool when you ask for a change. Use tools whenever the capability is an action or a fetch whose necessity only the model can judge mid-task: searching, calculating, querying, writing, calling other APIs.

The design obligations that come with model control: descriptions must be written for the model, arguments must be forgiving and well-documented, and errors must be recoverable, because the caller is reasoning probabilistically rather than following your code path.

## Resources: app-controlled

Resources move data into the *application*, which decides when to fetch and what to do with it — render it in the UI, cache it, or inject it into a prompt. CLD may ultimately read the content, but it never requests the fetch.

Typical uses are UI-shaped: populating autocomplete options, filling a file picker, loading reference data at startup, or adding context to a message before it is sent. The document project's `@` mentions are the worked example: the app reads the document list to build the completion menu, then reads the chosen document and splices it into the prompt. A familiar product analogue is an "Add from Google Drive" button in a chat interface: the application lists your files, you pick one, and the app injects its contents into the conversation. At no point did the model ask for any of it.

Choose resources when the data is read-only, addressable, and needed on the application's schedule — especially when fetching must be deterministic rather than model-dependent.

## Prompts: user-controlled

Prompts are predefined workflows the *user* triggers explicitly: a slash command, a button, a menu item. The server author supplies the tested instructions; the user supplies the intent and a parameter or two; the application mediates by fetching the interpolated messages and sending them.

Chat interfaces surface this pattern as workflow buttons beneath the input box — start a writing task, a learning session, a coding task — each one a curated prompt behind a friendly label. In the document project, `/format` is the same idea: the user decides a document should be reformatted, and the server's template supplies the detailed instructions the user would never type. Choose prompts when a task recurs, quality depends on how it is asked, and the user should remain the one who decides it happens.

## Choosing the right primitive

When designing a server, interrogate each capability with one question — who needs to control this?

- **Extending CLD's capabilities?** If the model must decide mid-task whether and how to act, build a **tool**.
- **Getting data into your app or its UI?** If your code knows when the data is needed, publish a **resource**.
- **Offering users a predefined workflow?** If a person should explicitly start it, define a **prompt**.

The same underlying data often appears in more than one row, and that is fine — the document contents are reachable both as a tool (model decides) and as a resource (app decides), because the control needs differ by situation. What you should avoid is forcing a capability into the wrong row: making the model call a tool for data the app already knows it needs wastes a round-trip and adds nondeterminism, while injecting everything as resources bloats context with material the model may never use. Tools serve the model, resources serve the app, prompts serve the user — keep that sentence and most MCP design decisions make themselves.

## Key takeaways

- The three primitives are distinguished by control: tools are model-controlled, resources app-controlled, prompts user-controlled.
- Tools extend CLD's capabilities; design their descriptions and errors for a probabilistic caller.
- Resources feed the application deterministically — autocomplete, pickers, context injection.
- Prompts package tested workflows behind explicit user actions like slash commands.
- The same data can legitimately be exposed through multiple primitives when control needs differ.

---

**Previous:** [Lesson 57: Prompts in the client](../57-prompts-in-the-client/README.md) · **Next:** [Lesson 59: CLD Code in action](../59-CLD-code-in-action/README.md) · [Back to module overview](../../README.md)
