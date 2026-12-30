# Lesson 55: Defining Resources

> **Source:** [Defining resources on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/defining-resources), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain what MCP resources are and how they differ from tools.
- Define direct and templated resources with URIs and MIME types.
- Test resources in the inspector, including the Resources and Resource Templates sections.
- Describe the document-mention use case that motivates resources in this project.

Resources let your MCP server expose data to clients, much like GET request handlers in a typical HTTP server. Tools are for doing things; resources are for fetching information. They are perfect for the moments when you need to get data rather than perform an action.

## Understanding Resources

Think of a resource as a read-only endpoint. It can return almost any kind of data — a string, JSON, a binary file, and so on. You set a `mime_type` to hint to the client what kind of data you are returning, so it knows how to interpret what comes back.

Each resource is identified by a URI, a bit like a URL. When a client needs the data, it sends a `ReadResourceRequest` naming that URI, and your server replies with a `ReadResourceResult` holding the content.

The control model is the key difference from tools. CLD decides when to call a tool. Resources are pulled by your application — your code decides when to read them, usually because the user did something, like mentioning a document, or because your UI needs data, like a list for autocomplete. CLD never requests a resource directly; your application fetches it and places the content into the conversation. That makes resources the right primitive for data you should supply up front, without spending a model turn on fetching it.

## Two Types of Resources

There are two main types of resources you can create:

- **Direct Resources** — these have static URIs with no parameters, like `docs://documents`. Reading one always means the same thing — here, "list every document ID."
- **Templated Resources** — these include parameters in their URIs, like `docs://documents/{doc_id}`, which get parsed and passed to your function.

For a templated resource, the Python SDK pulls the parameter values out of the requested URI and passes them to your function as keyword arguments. The parameter names in the URI must match your function's parameter names exactly, or the binding fails.

Templating is what lets one resource definition serve an open-ended set of items — every document, every record, every file — each addressed by its ID.

## Creating Resources

Here is how you implement both types, using a decorator much like the one for tools:

```python
@mcp.resource(
    "docs://documents",
    mime_type="application/json",
)
def list_docs() -> list[str]:
    return list(docs.keys())

@mcp.resource(
    "docs://documents/{doc_id}",
    mime_type="text/plain",
)
def fetch_doc(doc_id: str) -> str:
    if doc_id not in docs:
        raise ValueError(f"Doc with id {doc_id} not found")
    return docs[doc_id]
```

A few details are worth noting:

- The URI scheme is yours to choose. `docs://` is a made-up scheme that namespaces this server's resources; clients treat the URI as an identifier, not a network address.
- `mime_type` is a hint to the client — `application/json` for the ID list, `text/plain` for document contents. Clients use it to decide how to parse and present the payload.
- Errors work the same way as with tools. Raising `ValueError` for an unknown ID gives a clean error result instead of empty content.

The SDK also serializes whatever you return. You do not need to convert data to JSON strings by hand — just return Python objects, like the list above, and the SDK handles the conversion. That keeps resource functions as simple as tool functions.

Notice the overlap with your earlier tools: `fetch_doc` returns the same content as the `read_doc_contents` tool. That duplication is intentional. The tool exists so CLD can fetch a document mid-reasoning; the resource exists so your application can fetch it on the user's behalf. Same data, different controller — choosing between them is a design decision about who initiates.

## Testing Your Resources

You can test resources with the MCP Inspector, just as you tested tools. Start your server with:

```bash
uv run mcp dev mcp_server.py
```

If you set up without uv, activate your Python environment and run `npx @modelcontextprotocol/inspector mcp run mcp_server.py` instead.

Then connect in your browser. Resources now populate two sections:

- **Resources** — lists your direct, static resources; you should see `docs://documents`
- **Resource Templates** — shows your templated resources, here `docs://documents/{doc_id}`

Click the direct resource to read it, and confirm you get the JSON list of document IDs. For the template, supply a `doc_id` value and confirm the document text comes back with its MIME type. Test an invalid ID as well, so you can see the error shape.

The inspector shows you the exact response structure your client will receive, including the MIME type and the serialized data. So what you verify here is what your application code will parse in the next lesson.

## Practical Use Cases

Resources are ideal for features like document mentions in a chat application. When a user types "@" to mention a document, you could:

1. Use a direct resource to fetch the list of all available documents, for autocomplete — no model involvement needed
2. Use a templated resource to fetch the contents of the document the user picks

This lets you inject document content into the prompt ahead of time, before CLD ever sees the message. CLD starts the conversation already holding the document, instead of spending its first turn calling a read tool to get it.

Generalize the pattern: whenever your application knows in advance what context CLD will need — the file the user attached, the record on screen, the configuration for this tenant — a resource lets you supply it deterministically. Tools remain for the cases where CLD has to decide what to fetch based on how the conversation unfolds.

## Key takeaways

- Resources expose read-only data by URI; the application pulls them, unlike tools which CLD calls.
- Direct resources have fixed URIs; templated resources parse parameters from the URI into your function.
- Declare `mime_type`, return plain Python objects, and raise descriptive errors for missing items.
- The mention/autocomplete pattern — list via direct resource, fetch via templated resource, inject into the prompt — is the canonical resource use case.

---

[← Previous: Implementing a client](../54-implementing-a-client/README.md) · [Module index](../../README.md) · [Next: Accessing resources →](../56-accessing-resources/README.md)
