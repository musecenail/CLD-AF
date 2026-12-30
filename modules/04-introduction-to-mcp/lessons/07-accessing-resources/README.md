# Lesson 7: Accessing resources

> **Source:** [Accessing resources — Introduction to Model Context Protocol, CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol/accessing-resources). These are original study notes written to mirror the lesson, with equivalent code written from scratch; they are not Anthropic's lesson text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Explain why reading resources into the prompt is more efficient than fetching the same data via tool calls.
- Implement `read_resource()` on your client wrapper, including the `AnyUrl` conversion.
- Describe the response structure: a `contents` list whose items carry content, MIME type, and metadata.
- Handle JSON versus plain-text content by branching on the MIME type.
- Use the `@`-mention flow in the CLI: autocomplete, selection, and prompt injection.

## From defining to consuming

Lesson 6 put two resources on the server: a direct resource listing document IDs, and a templated resource returning one document's text. This lesson builds the consuming side — the client method that reads them — and completes the `@`-mention feature in the chatbot.

The payoff is worth restating. When data arrives via a tool call, the conversation spends a round trip: CLD must decide to fetch, your code executes, the result returns, and only then does CLD answer. When data arrives via a resource your application read up front, it is simply part of the initial context. The user asked about a specific document; the document is already there; CLD answers immediately. Resources turn "context the model must go and get" into "context the application provides," which is both faster and more deterministic.

The flow, end to end: the user types a message mentioning a document, your code recognizes the mention as a resource request, the client sends a `ReadResourceRequest` with the appropriate URI, the server returns a `ReadResourceResult` with the content, and your code folds that content into the prompt sent to CLD.

## Implementing `read_resource()`

Add the method to your `MCPClient` wrapper in `mcp_client.py`, alongside `list_tools()` and `call_tool()`. Two imports are needed:

```python
import json
from pydantic import AnyUrl
```

The method itself:

```python
async def read_resource(self, uri: str) -> Any:
    result = await self.session().read_resource(AnyUrl(uri))
    contents = result.contents[0]

    if isinstance(contents, types.TextResourceContents):
        if contents.mimeType == "application/json":
            return json.loads(contents.text)
        return contents.text

    return contents
```

Walk through it line by line:

- **URI conversion.** Your application works with plain strings (`"docs://documents"` or `"docs://documents/report.pdf"`), but the session expects a URL type, so the string is wrapped in Pydantic's `AnyUrl` before the call. This is a small example of the wrapper absorbing SDK details so callers do not have to.
- **The session call.** `self.session().read_resource(...)` performs the protocol exchange and returns the result object.
- **Unwrapping.** The result carries a `contents` list; the method takes the first element, because in this application each read targets exactly one resource.
- **Type and MIME checks.** If the content is text, its `mimeType` decides the handling: JSON gets parsed into Python objects, anything else is returned as raw text. Non-text content (binary data, for instance) is returned as-is for the caller to deal with.

The return type is `Any` because it genuinely varies: a list of document IDs for the catalog resource, a string for a document, potentially bytes elsewhere. Callers know which URI they asked for, so they know what shape to expect back.

## The response structure

Understanding what the server sends makes the unwrapping logic obvious. A read result contains a `contents` list, and each item in it carries:

- **The content itself** — text for text resources, data for binary ones.
- **A MIME type** declaring how that content should be interpreted.
- **Metadata** about the resource, such as its URI.

Why a list, if we only ever take the first element? Because the protocol allows a single read to return multiple content items. Most simple servers return exactly one, and this application only needs one, so indexing `[0]` is appropriate — but it is a choice, not a protocol requirement. If you later consume a server that returns several items per read, this is the line that changes.

The MIME type deserves emphasis because it is the contract Lesson 6 set up. The server declared `application/json` for the document list and `text/plain` for document contents; the client now branches on exactly that declaration. Neither side hard-codes assumptions about the other — the type travels with the data, and each side does its half: honest declaration on the server, faithful interpretation on the client.

## JSON versus plain text

The two branches correspond to the two resources:

- **Structured data** (`application/json`): the catalog arrives as JSON text; `json.loads` turns it into a Python list of strings your autocomplete can iterate over directly.
- **Plain text** (`text/plain`): a document's contents are already exactly what you want to inject into the prompt, so they pass through untouched.

This tiny dispatch is what lets one method serve both resources — and, by extension, any future resource whose type you handle. Adding a new content kind later means adding a branch here, in one place, rather than scattering parsing logic across the application.

## Testing through the CLI

With `read_resource()` implemented, the mention feature works in the chatbot. Run the application and type `@`:

1. An **autocomplete list** of available documents appears — populated by reading the catalog resource.
2. You **select** one with the arrow keys and confirm with space.
3. The selected document's content is **included directly in your prompt** when you send the message.
4. CLD answers with that context already present — **no tool calls** are spent fetching it.

Compare that experience with the tool-based path from Lesson 5, where CLD first had to decide to read the document. Both reach the same answer, but the resource path is immediate and the inclusion is explicit: the user chose the document, the application fetched it, and the model simply used it. That contrast — model-initiated fetching versus application-provided context — is the core design judgment resources ask you to make, feature by feature.

A good test sequence: mention a document and ask a question only its contents can answer; then ask a question requiring an *edit*, and observe CLD switching back to tools, because changing data is an action, not a read. The two primitives compose: resources supply context, tools perform work.

## Key takeaways

- Reading resources into the prompt up front avoids tool-call round trips and makes context inclusion explicit and deterministic.
- `read_resource(uri)` wraps the string in `AnyUrl`, calls the session, and unwraps `result.contents[0]`.
- Each content item carries the data, a MIME type, and metadata; the list can hold multiple items, though simple servers return one.
- Branch on `mimeType`: parse `application/json` with `json.loads`, return plain text as-is.
- In the CLI, `@` triggers autocomplete from the catalog resource, selection injects the document into the prompt, and CLD answers without fetching.

---

**Previous:** [Lesson 6: Defining resources](../06-defining-resources/README.md) · **Next:** [Lesson 8: Defining prompts](../08-defining-prompts/README.md) · [Module overview](../../README.md)
