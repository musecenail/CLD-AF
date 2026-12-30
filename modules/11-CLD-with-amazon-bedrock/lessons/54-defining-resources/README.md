# Lesson 54: Defining resources

**Source:** [Defining resources — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/defining-resources)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example code. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- What resources are: read-only, URI-addressed data endpoints on an MCP server
- Direct resources versus templated resources, and how URI parameters reach your function
- Implementing both kinds with the `@mcp.resource()` decorator
- MIME types and the SDK's automatic serialization
- Testing resources in the inspector, and where resources fit in real applications

## Tools act; resources inform

Tools are for actions the model chooses to take. **Resources** are the complementary primitive: data the *application* fetches on its own initiative. The closest analogy is a GET handler in an HTTP server — a read-only endpoint that returns information without side effects. A resource can return text, JSON, or binary content; you declare a `mime_type` so the client knows what kind of payload it is receiving and can handle it appropriately.

Each resource is addressed by a URI. When a client wants the data, it sends a `ReadResourceRequest` naming that URI, and the server responds with the contents. The application — not CLD — decides when to make that request, which is exactly what features like `@document` mentions need: the user references a document, and the application pulls its contents into the prompt before the model is ever called.

## Direct and templated resources

There are two shapes:

- **Direct resources** have a fixed, static URI with no parameters — for example `docs://documents`, which might return the list of all document IDs. There is exactly one thing at that address.
- **Templated resources** embed parameters in the URI — for example `docs://documents/{doc_id}`. The URI is a pattern; each concrete ID addresses a different document. The Python SDK parses the parameter out of the requested URI and passes it to your function as a keyword argument whose name matches the placeholder.

A useful mental split: direct resources answer "what exists?" and templated resources answer "give me this one." The document project needs both — the list powers mention autocomplete, and the template fetches the mentioned document.

## Implementing both

Resources are defined with the `@mcp.resource()` decorator, passing the URI (or URI template) and a MIME type:

```python
@server.resource("docs://documents", mime_type="application/json")
def list_document_ids() -> list[str]:
    return list(documents.keys())


@server.resource("docs://documents/{doc_id}", mime_type="text/plain")
def fetch_document(doc_id: str) -> str:
    if doc_id not in documents:
        raise ValueError(f"No document with id {doc_id!r}")
    return documents[doc_id]
```

Details worth noting:

- **Return native Python data.** The list resource returns a `list[str]`, not a JSON string. The SDK serializes return values for you, consistent with the declared MIME type, so you never hand-roll encoding.
- **Parameter names must match.** The `{doc_id}` placeholder and the `doc_id` argument are bound by name; rename one without the other and the binding breaks.
- **Errors behave like tool errors.** Raising `ValueError` for an unknown ID surfaces as a proper protocol error to the client, which the application can present or recover from.
- **Choose honest MIME types.** `application/json` for structured data, `text/plain` for document text. Clients use the hint to decide whether to parse, display, or pass content through to the model — a wrong hint creates bugs downstream that are hard to trace back.

## Testing in the inspector

Launch the inspector as before:

```bash
uv run mcp dev mcp_server.py
# or, without uv (environment activated):
npx @modelcontextprotocol/inspector mcp run mcp_server.py
```

The Resources area separates the two kinds: direct resources appear under **Resources**, templated ones under **Resource Templates** — a distinction worth internalizing, because client code also discovers them through different calls. Click the direct resource to see the JSON list of document IDs exactly as a client receives it. For the template, supply a document ID and read it back; then try an ID that does not exist and confirm your error surfaces cleanly. Inspecting the raw response structure here saves guesswork when you write the client code in the next lesson.

## Where resources earn their place

Resources suit any read-only information the client needs proactively:

- **Autocomplete and pickers** — the document list behind `@` mentions.
- **Content fetching** — file contents or database records to inject as context.
- **Configuration and reference data** — settings, schemas, or glossaries the application loads at startup.
- **Mention expansion** — resolving a user reference into full content before prompting.

The key advantage over tools is initiative: the client fetches without a model round-trip and without hoping CLD decides to ask. When the application already knows what context is needed — because the user pointed at it — a resource read is deterministic, cheaper, and easier to reason about than a tool call. Tools remain for the cases where the model must decide what to fetch or what to change.

## Key takeaways

- Resources are read-only, URI-addressed data endpoints — the GET handlers of MCP — fetched by the application, not chosen by the model.
- Direct resources have static URIs; templated resources take parameters the SDK binds to function arguments by name.
- `@mcp.resource(uri, mime_type=...)` defines them; return native Python data and let the SDK serialize.
- The inspector lists direct resources and resource templates separately; test both, including error cases.
- Use resources for autocomplete, mention expansion, and other proactive context fetching.

---

**Previous:** [Lesson 53: Implementing a client](../53-implementing-a-client/README.md) · **Next:** [Lesson 55: Accessing resources](../55-accessing-resources/README.md) · [Back to module overview](../../README.md)
