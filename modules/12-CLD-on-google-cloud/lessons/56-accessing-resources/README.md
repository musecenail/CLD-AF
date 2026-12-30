# Lesson 56: Accessing Resources

> **Source:** [Accessing resources on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/accessing-resources), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Trace the resource flow from a user mention to content in the prompt.
- Implement `read_resource` on the client wrapper.
- Parse resource contents correctly based on type and MIME type.
- Decide when a resource beats a tool for supplying context.

## The flow, from mention to prompt

The previous lesson defined resources on the server; this one consumes them from the client. The motivating interaction is the document mention: the user types `@` in the chat input, picks a document from an autocomplete list, and its contents ride along with their message.

Behind that interaction, your application code — not CLD — drives everything:

1. The user starts a mention, so your code needs the list of document names for autocomplete.
2. The MCP client sends a `ReadResourceRequest` for `docs://documents`.
3. The server replies with a `ReadResourceResult` carrying the JSON list of IDs.
4. When the user selects a document, your code reads `docs://documents/{doc_id}` the same way.
5. Your code places the returned content directly into the prompt it sends CLD.

CLD's first turn already contains the document. No tool call, no extra round trip, no chance for the model to fetch the wrong file — the application knew what was needed and supplied it deterministically.

## Implementing `read_resource`

Add a method to the client wrapper alongside `list_tools` and `call_tool`. It needs two imports: `json` for parsing, and `AnyUrl` from pydantic, because the SDK expects a URL object rather than a bare string.

```python
import json
from pydantic import AnyUrl

async def read_resource(self, uri: str):
    result = await self.session().read_resource(AnyUrl(uri))
    resource = result.contents[0]
    ...
```

The result's `contents` is a list — a resource read can in principle return multiple content items — and for this project the first item is the payload. What remains is interpreting it, which is where the MIME type you declared on the server earns its keep.

## Handling content types

Resource contents arrive as typed objects. For text-based resources you check the type, then branch on the MIME type:

```python
    if isinstance(resource, types.TextResourceContents):
        if resource.mimeType == "application/json":
            return json.loads(resource.text)
        return resource.text
    raise ValueError(f"Unsupported resource content: {type(resource).__name__}")
```

This handles the two cases the project produces:

- **JSON** (`docs://documents`) — parse the text into a Python list your autocomplete code can use directly.
- **Plain text** (a document's contents) — return the string as-is for prompt injection.

The explicit failure for anything else matters. Resources can also carry binary content (a blob type with base64 data), and silently returning something unusable would surface later as a garbled prompt. Failing at the parsing boundary, with the type named, keeps the bug where it belongs. If you later add binary resources — images, PDFs — this branch is where their handling goes, and the MIME type tells you how to decode them.

A subtlety to keep straight: the server serialized your Python list to JSON text, and the client parses it back. That round trip is the protocol doing its job — the wire format is text, and each side works with native objects.

## Verifying in the application

With `read_resource` wired into the chatbot, test the mention flow directly: type `@` and confirm the autocomplete offers the document names from the server; select one, ask a question about it, and confirm CLD answers from its contents without any tool call appearing in the exchange. You can cross-check the raw payloads in the inspector — reading `docs://documents/report.pdf` there shows the `text/plain` MIME type and the report text your client receives.

If autocomplete is empty, debug in order: does the inspector list the resource, does the harness-level `read_resource("docs://documents")` return the list, and only then look at the UI code. Layer-by-layer isolation, as with tools.

## Resources versus tools, as a design rule

Both primitives can deliver the same document; the choice is about who decides and when.

Reach for a **resource** when:

- The content is static or semi-static and referenced frequently.
- Your application already knows CLD will need it, so it should be in the prompt from the start.
- You want to save the model turns and API calls that tool-based fetching would cost.
- The user explicitly selected the content, as with a mention — their intent should not be re-decided by the model.

Reach for a **tool** when:

- Whether to fetch depends on how the conversation unfolds, and CLD is best placed to judge.
- The operation is dynamic — a search with model-chosen parameters, a computation, a write.
- The data is large or numerous enough that injecting it speculatively would waste context.

In the document project both coexist deliberately: mentions use resources for user-selected context, while the read/edit tools remain for CLD-driven work during a task. That combination — application-supplied context plus model-driven actions — is the shape of most real MCP applications.

## Key takeaways

- The application reads resources through the client and injects content into prompts; CLD spends no turn fetching.
- `read_resource` wraps the session call, takes an `AnyUrl`, and parses `result.contents[0]` by type and MIME type — JSON parsed, text returned as-is, anything else an explicit error.
- The mention flow (list for autocomplete, fetch on selection) is the canonical client-side resource pattern.
- Resources suit known, user-selected, frequently referenced context; tools suit model-decided, dynamic access.

---

[← Previous: Defining resources](../55-defining-resources/README.md) · [Module index](../../README.md) · [Next: Defining prompts →](../57-defining-prompts/README.md)
