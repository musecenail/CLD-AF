# Lesson 54: Defining resources

**Source:** [Defining resources — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/defining-resources)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example code. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- What resources are: read-only, URI-addressed data endpoints on an MCP server
- Direct resources versus templated resources, and how URI parameters reach your function
- Implementing both kinds with the `@mcp.resource()` decorator
- MIME types and the SDK's automatic serialization
- Testing resources in the inspector, and where resources fit in real applications

Resources in MCP servers allow you to expose data to clients, similar to GET request handlers in a typical HTTP server. They're perfect for scenarios where you need to fetch information rather than perform actions. Tools are for actions the model chooses to take; resources are the complementary primitive — data your *application* fetches on its own initiative, without side effects.

## Understanding Resources

Think of resources as read-only endpoints that can return any type of data — strings, JSON, binary files, and so on. You set a `mime_type` to give the client a hint about what kind of data you're returning, so it knows how to handle the payload appropriately.

Resources work by exposing data through URIs (essentially addresses). When a client needs data, it sends a ReadResourceRequest with the specific URI, and your server responds with the requested information. Notice who decides: your application, not CLD. That's exactly what features like `@document` mentions need — the user references a document, and your application pulls its contents into the prompt before the model is ever called.

## Two Types of Resources

There are two main types of resources you can create:

- **Direct Resources** — have static URIs that don't contain any parameters, like `docs://documents`. There is exactly one thing at that address: here, the list of all document IDs.
- **Templated Resources** — include parameters in their URIs, like `docs://documents/{doc_id}`. The URI is a pattern, and each concrete ID addresses a different document.

For templated resources, the Python SDK automatically parses parameters from the URI and passes them as keyword arguments to your function. The parameter name in the URI becomes the argument name in your function — so rename one without the other and the binding breaks.

A useful mental split: direct resources answer "what exists?" and templated resources answer "give me this one." The document project needs both — the list powers mention autocomplete, and the template fetches the mentioned document.

## Implementing Resources

Creating resources is straightforward using the `@mcp.resource()` decorator, passing the URI (or URI template) and a MIME type. Here's how to implement both types:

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

A few details are worth noting. First, return native Python data: the list resource returns a `list[str]`, not a JSON string. The MCP Python SDK automatically serializes whatever you return, consistent with the declared MIME type — you don't need to manually convert data to JSON strings, just return the appropriate Python data structure.

Second, choose honest MIME types: `application/json` for structured data, `text/plain` for document text. Clients use the hint to decide whether to parse, display, or pass content through to the model, and a wrong hint creates bugs downstream that are hard to trace back.

Third, errors behave like tool errors. Raising `ValueError` for an unknown ID surfaces as a proper protocol error to the client, which your application can present or recover from.

## Testing Your Resources

You can test resources using the MCP Inspector tool. Start your server with `uv run mcp dev mcp_server.py` and navigate to the web interface. If you set up without uv, activate your Python environment and run `npx @modelcontextprotocol/inspector mcp run mcp_server.py` instead.

The inspector separates direct resources from templated ones. Direct resources appear in the main "Resources" section, while templated resources show up under "Resource Templates" — a distinction worth internalizing, because client code also discovers them through different calls. You can click on any resource to test it and see the exact response structure your server returns: click the direct resource to see the JSON list of document IDs exactly as a client receives it, then supply a document ID to the template and read it back, and finally try an ID that doesn't exist to confirm your error surfaces cleanly. Inspecting the raw response structure here saves guesswork when you write the client code in the next lesson.

## Practical Use Cases

Resources are ideal for:

- Providing autocomplete data, like document lists behind `@` mentions
- Fetching file contents or database records to inject as context
- Exposing configuration data, schemas, or glossaries your application loads at startup
- Serving any read-only information your client needs, including mention expansion — resolving a user reference into full content before prompting

The key advantage is that resources allow clients to proactively fetch data without relying on tools or complex interactions. The client fetches without a model round-trip and without hoping CLD decides to ask, which makes them perfect for features like document mentions, where you want to automatically inject content into prompts based on user references. When your application already knows what context is needed — because the user pointed at it — a resource read is deterministic, cheaper, and easier to reason about than a tool call. Tools remain for the cases where the model must decide what to fetch or what to change.

## Key takeaways

- Resources are read-only, URI-addressed data endpoints — the GET handlers of MCP — fetched by the application, not chosen by the model.
- Direct resources have static URIs; templated resources take parameters the SDK binds to function arguments by name.
- `@mcp.resource(uri, mime_type=...)` defines them; return native Python data and let the SDK serialize.
- The inspector lists direct resources and resource templates separately; test both, including error cases.
- Use resources for autocomplete, mention expansion, and other proactive context fetching.

---

**Previous:** [Lesson 53: Implementing a client](../53-implementing-a-client/README.md) · **Next:** [Lesson 55: Accessing resources](../55-accessing-resources/README.md) · [Back to module overview](../../README.md)
