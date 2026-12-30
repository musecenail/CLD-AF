# Lesson 59: MCP Review

> **Source:** [MCP review on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/mcp-review), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Name the three MCP primitives and who controls each one.
- Choose the right primitive for a given feature using the control question.
- Recognize all three primitives in a real product interface.
- Recap how the section project used each primitive.

## The organizing insight: who is in control

You have now built all three MCP primitives into the document project. The review's core idea is that they are distinguished less by their mechanics than by **who decides to invoke them**. Ask "who is in control here?" and the right primitive usually names itself.

| Primitive | Controlled by | Serves | In the project |
|---|---|---|---|
| Tools | The model | CLD's capabilities | `read_doc_contents`, `edit_document` |
| Resources | Your application | UI and context | Document list for autocomplete, contents for mentions |
| Prompts | The user | Predefined workflows | The `/format` command |

## Tools: model-controlled

Tools exist to extend what CLD can do. CLD decides whether and when to call them, based on the conversation, and consumes their results directly in its reasoning. Ask for the square root of 3 computed precisely and CLD reaches for a code-execution tool on its own initiative — nobody clicked anything, and your application code did not pre-fetch the answer. That autonomy is the point: tools handle the open-ended middle of a task, where the next step depends on what the model just learned.

Design implications follow from model control. Descriptions must persuade and instruct the model, arguments must be forgiving of model-generated values, and errors must return as information CLD can act on. You are designing an interface for a reasoning agent, not for a deterministic caller.

## Resources: application-controlled

Resources exist to get data into your application. Your code decides when to read them and what to do with the result: populate an autocomplete list, render a file picker, or inject context into a message before it reaches CLD. In the project, the document list and mention contents are resources precisely because the application — responding to the user's typing — knows exactly what is needed and when.

Design implications: resources should be cheap, predictable reads with clear URIs and MIME types, shaped for your UI and prompt-assembly code. Determinism is a feature; the application is in charge and expects the same answer every time.

## Prompts: user-controlled

Prompts exist to offer predefined workflows that users trigger on demand — slash commands, buttons, menu items. The user decides to run one; the server supplies engineered instructions; CLD executes. The `/format` command is the project example: a specialized, tested workflow the user invokes explicitly rather than describing from scratch.

Design implications: prompts are product surface. Name them like commands, describe them like features, keep the set small and excellent, and maintain the wording as models and tools evolve.

## Seeing all three in a real interface

CLD's own chat interface demonstrates the trio. The conversation-starter buttons beneath the input are prompts in spirit: user-triggered, predefined ways to begin an interaction. An "Add from Google Drive" option is resource behavior: the application fetches your document list and renders it in the UI, app-controlled and model-free until you pick something. And when CLD runs code to answer a calculation, that is a tool call — model-controlled execution in the middle of reasoning. Once you see the pattern, most Al product features sort themselves into one of the three buckets.

## A decision guide

When designing a feature, ask in order:

1. **Should CLD decide to do this, mid-task, based on context?** → Tool.
2. **Does my application need this data for its UI or to assemble context?** → Resource.
3. **Should the user trigger this as a named, repeatable workflow?** → Prompt.

Edge cases exist — the document contents in this project are reachable as both a tool and a resource, deliberately, because both controllers legitimately need them. The guide is a starting point for reasoning, not a rule that forbids overlap. What it prevents is the common category errors: making CLD spend turns fetching data your app already knew it needed (should be a resource), hard-coding a workflow into your UI that users cannot discover or reuse (should be a prompt), or burying a capability in prompt text that CLD cannot reliably invoke (should be a tool).

## Section recap

Across this section you built both sides of MCP: a server exposing tools, resources, and a prompt over in-memory documents; an inspector-verified development loop; and a client wrapper implementing list/call/read/get operations for each primitive, ending in a chatbot where mentions inject context, commands trigger workflows, and CLD edits documents through tools. The same architecture scales from this toy to production integrations — only the servers, transports, and credentials change.

## Key takeaways

- Tools are model-controlled and extend CLD's capabilities; resources are application-controlled and feed UI/context; prompts are user-controlled predefined workflows.
- Choose by asking who decides: CLD, your code, or the user.
- Overlap is legitimate when two controllers need the same data; category errors are the thing to avoid.
- Tools serve the model, resources serve your app, prompts serve your users.

---

[← Previous: Prompts in the client](../58-prompts-in-the-client/README.md) · [Module index](../../README.md) · [Next: Agents and workflows →](../60-agents-and-workflows/README.md)
