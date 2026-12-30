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

Your server now offers two resources: a direct one listing document IDs, and a templated one returning a document's text. In this lesson you build the consuming side, the client method that reads them, and finish the `@`-mention feature in your chatbot.

First, remind yourself why you are doing this. Data fetched by tool call costs you a round trip: CLD decides to fetch, your code executes, the result returns, and only then does CLD answer. Data your application read up front is simply part of the initial context.

Your user asked about a specific document. That document is already there. CLD answers immediately.

You have turned context CLD must go and get into context your application provides. That is faster, and it is more deterministic.

End to end, your flow looks like this. Your user mentions a document. Your code recognizes the mention as a resource request. Your client sends a `ReadResourceRequest` with the right URI, your server returns a `ReadResourceResult`, and your code folds that content into the prompt you send to CLD.

## Implementing Resource Reading

Add one method to your `MCPClient` wrapper in `mcp_client.py`, next to `list_tools()` and `call_tool()`. Start with two imports:

```python
import json
from pydantic import AnyUrl
```

Now write the method itself:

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

Walk through it line by line.

Your application works with plain strings, such as `"docs://documents"` or `"docs://documents/report.pdf"`. The session expects a URL type instead, so you wrap your string in Pydantic's `AnyUrl` before the call. Your wrapper absorbs that SDK detail so your callers never have to.

Next, `self.session().read_resource(...)` performs the protocol exchange and gives you back the result object.

You then unwrap it. The result carries a `contents` list, and you take the first element, because in this application each read targets exactly one resource.

Finally, you check what came back. If the content is text, its `mimeType` decides your handling: you parse JSON into Python objects, and you return anything else as raw text. Non-text content, such as binary data, you return as-is for your caller to deal with.

Your return type is `Any` because it genuinely varies. You get a list of document IDs from the catalog resource, a string from a document, and potentially bytes elsewhere. Your callers know which URI they asked for, so they know what shape to expect.

## Understanding the Response Structure

Once you see what your server sends, the unwrapping logic above should feel obvious.

A read result holds a `contents` list. Each item in that list carries three things:

- The content itself: text for text resources, data for binary ones.
- A MIME type declaring how you should interpret that content.
- Metadata about the resource, such as its URI.

You might wonder why you get a list when you only ever take the first element. The protocol allows one read to return several content items. Most simple servers return exactly one, and this application needs only one, so indexing `[0]` is the right call here. But treat it as a choice, not a protocol requirement. If you later consume a server that returns several items per read, this is the line you will change.

Pay special attention to the MIME type, because it is the contract you set up in Lesson 6. Your server declared `application/json` for the document list and `text/plain` for document contents. Your client now branches on exactly that declaration.

Neither side hard-codes assumptions about the other. The type travels with the data, and each side does its half: you declare honestly on the server, and you interpret faithfully on the client.

## Content Type Handling

Your two branches map directly onto your two resources.

For structured data (`application/json`), the catalog arrives as JSON text. You run it through `json.loads` and get a Python list of strings your autocomplete can iterate over directly.

For plain text (`text/plain`), a document's contents are already exactly what you want to inject into the prompt. You pass them through untouched.

That small dispatch is what lets one method serve both resources, and by extension any future resource whose type you handle. When you add a new content kind later, you add one branch here, in one place, instead of scattering parsing logic across your application.

## Testing Resource Access

With `read_resource()` in place, your mention feature works in the chatbot. Run the application and type `@`:

1. An autocomplete list of available documents appears, populated by reading your catalog resource.
2. You select one with the arrow keys and confirm with space.
3. The selected document's content is included directly in your prompt when you send the message.
4. CLD answers with that context already present, and spends no tool calls fetching it.

Compare that with the tool-based path from Lesson 5, where CLD first had to decide to read the document. You reach the same answer either way, but the resource path is immediate, and the inclusion is explicit. Your user chose the document, your application fetched it, and the model simply used it.

That contrast, model-initiated fetching versus application-provided context, is the design judgment resources ask you to make, feature by feature.

Try a two-part test. First mention a document and ask a question only its contents can answer. Then ask for an edit, and watch CLD switch back to tools, because changing data is an action, not a read.

Your two primitives compose: resources supply context, and tools perform work.

## Key takeaways

- Reading resources into the prompt up front avoids tool-call round trips and makes context inclusion explicit and deterministic.
- `read_resource(uri)` wraps the string in `AnyUrl`, calls the session, and unwraps `result.contents[0]`.
- Each content item carries the data, a MIME type, and metadata; the list can hold multiple items, though simple servers return one.
- Branch on `mimeType`: parse `application/json` with `json.loads`, return plain text as-is.
- In the CLI, `@` triggers autocomplete from the catalog resource, selection injects the document into the prompt, and CLD answers without fetching.

---

**Previous:** [Lesson 6: Defining resources](../06-defining-resources/README.md) · **Next:** [Lesson 8: Defining prompts](../08-defining-prompts/README.md) · [Module overview](../../README.md)
