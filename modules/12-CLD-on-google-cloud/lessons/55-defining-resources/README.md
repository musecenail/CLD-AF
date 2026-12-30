# Lesson 55: Defining Resources

> **Source:** [Defining resources on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/defining-resources), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain what MCP resources are and how they differ from tools.
- Define direct and templated resources with URIs and MIME types.
- Test resources in the inspector, including the Resources and Resource Templates sections.
- Describe the document-mention use case that motivates resources in this project.

## Resources: data, not actions

Tools are for doing things; resources are for fetching information. The closest analogy is an HTTP GET handler: a resource is a read-only endpoint identified by a URI, and when a client wants the data it sends a `ReadResourceRequest` naming that URI and receives a `ReadResourceResult` containing the content. The content can be text, JSON, or binary data, and you declare a `mime_type` so the client knows how to interpret what comes back.

The control model is the key difference from tools. CLD decides when to call a tool. Resources are pulled by the *application* — your code decides when to read them, typically because the user did something (like mentioning a document) or because your UI needs data (like a list for autocomplete). CLD never requests a resource directly; your application fetches it and places the content into the conversation. That makes resources the right primitive for data the application should supply proactively, without spending a model turn on fetching it.

## Direct versus templated resources

Resources come in two shapes:

- **Direct resources** have a fixed URI with no parameters, such as `docs://documents`. Reading it always means the same thing — here, "list every document ID."
- **Templated resources** embed parameters in the URI, such as `docs://documents/{doc_id}`. The SDK parses the parameter values out of the requested URI and passes them to your function as keyword arguments. The placeholder names in the URI must match your function's parameter names exactly, or the binding fails.

Templating is what lets one resource definition serve an unbounded set of items — every document, every record, every file — addressed by ID.

## Defining both kinds

With the Python SDK, resources use a decorator much like tools:

```python
@mcp.resource("docs://documents", mime_type="application/json")
def list_docs() -> list[str]:
    return list(docs.keys())

@mcp.resource("docs://documents/{doc_id}", mime_type="text/plain")
def fetch_doc(doc_id: str) -> str:
    if doc_id not in docs:
        raise ValueError(f"Doc with id {doc_id} not found")
    return docs[doc_id]
```

Details worth noting:

- **The URI scheme is yours to choose.** `docs://` is a made-up scheme that namespaces this server's resources; clients treat the URI as an identifier, not a network address.
- **`mime_type` is a hint to the client.** `application/json` for the ID list, `text/plain` for document contents. Clients use it to decide how to parse and present the payload.
- **Return Python objects.** The SDK serializes return values for you — return the list, not a hand-built JSON string — which keeps resource functions as simple as tool functions.
- **Errors work the same way.** Raising `ValueError` for an unknown ID produces a clean error result rather than empty content.

Notice the overlap with the tools from earlier lessons: `fetch_doc` returns the same content as the `read_doc_contents` tool. That duplication is intentional and instructive. The tool exists so *CLD* can fetch a document mid-reasoning; the resource exists so *your application* can fetch it on the user's behalf. Same data, different controller — choosing between them is a design decision about who initiates.

## Testing in the inspector

Start the inspector as before (`mcp dev mcp_server.py` with uv, or the `npx` equivalent without it) and connect. Resources now populate two sections:

- **Resources** lists direct resources — you should see `docs://documents`.
- **Resource Templates** lists templated ones — `docs://documents/{doc_id}`.

Click the direct resource to read it and confirm you get the JSON list of document IDs. For the template, supply a `doc_id` value and confirm the document text returns with its MIME type. The inspector shows the exact response structure your client will receive, so what you verify here is what your application code will parse in the next lesson. Test an invalid ID as well to see the error shape.

## The motivating use case: document mentions

Resources shine in chat interfaces with an "@-mention" pattern. When a user types `@`, the application needs the list of mentionable documents for autocomplete — a direct resource read, no model involvement. When the user selects one, the application fetches its contents through the templated resource and injects them into the prompt before CLD ever sees the message. CLD starts the conversation already holding the document, instead of spending its first turn calling a read tool to get it.

Generalize the pattern: whenever your application knows in advance what context CLD will need — the file the user attached, the record on screen, the configuration for this tenant — a resource lets you supply it deterministically. Tools remain for the cases where CLD must decide what to fetch based on how the conversation unfolds.

## Key takeaways

- Resources expose read-only data by URI; the application pulls them, unlike tools which CLD calls.
- Direct resources have fixed URIs; templated resources parse parameters from the URI into your function.
- Declare `mime_type`, return plain Python objects, and raise descriptive errors for missing items.
- The mention/autocomplete pattern — list via direct resource, fetch via templated resource, inject into the prompt — is the canonical resource use case.

---

[← Previous: Implementing a client](../54-implementing-a-client/README.md) · [Module index](../../README.md) · [Next: Accessing resources →](../56-accessing-resources/README.md)
