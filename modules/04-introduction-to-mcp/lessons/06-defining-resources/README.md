# Lesson 6: Defining resources

> **Source:** [Defining resources — Introduction to Model Context Protocol, CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol/defining-resources). These are original study notes written to mirror the lesson, with equivalent code written from scratch; they are not Anthropic's lesson text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Explain what resources are for and how they differ from tools.
- Describe the `@`-mention feature that motivates resources in the course project.
- Trace a `ReadResourceRequest`/`ReadResourceResult` exchange between client and server.
- Define a direct resource and a templated resource with the `@mcp.resource()` decorator.
- Choose a `mime_type` and rely on the SDK's automatic serialization.
- Test both resource types in the Inspector's Resources tab.

## Data, not actions

Tools are how CLD *does* things. **Resources** are how a server *exposes data* for clients to fetch. The closest everyday analogy is a GET handler in an HTTP server: the client names what it wants, the server returns it, and nothing in the world changes as a side effect. Whenever the need is "fetch information" rather than "perform an action," a resource is the natural primitive.

The control difference matters as much as the read-only one. A tool call is CLD's decision, made mid-conversation. A resource read is the **application's** decision, made by your code at a moment you choose. That makes resources the right vehicle for context your application already knows is relevant: instead of hoping the model asks for the right document, you fetch it and put it in front of the model yourself.

## The motivating feature: `@`-mentions

The course project adds a document-mention feature to the chatbot. The user types `@` followed by a document name to reference a file, the way you might mention a person in a chat app. Two operations make that work:

1. **List all available documents**, to power the autocomplete that appears when the user types `@`.
2. **Fetch one document's contents**, when the user has mentioned it.

When the user sends a message like "What's in the @report.pdf file?", the application resolves the mention before CLD ever sees the question: it fetches the document through the client and injects the contents into the prompt, wrapped so CLD can tell document text from user text. CLD answers with the material already in context and never spends a tool call fetching it. Faster, more predictable, and the user explicitly chose what to include — three properties that follow directly from the application, not the model, being in control.

Notice that both operations are reads. Nothing is created, edited, or deleted. That is the signal that they belong in resources rather than tools — even though, mechanically, a "list documents" tool and a "read document" tool could do the same jobs. (Indeed, the read tool from Lesson 3 overlaps with the second operation; the difference is who decides to invoke it and when.)

## How a resource read flows

Resources follow the same request–response rhythm as tools. When your code needs data, it asks the MCP client to read a resource identified by a **URI**. The client sends a `ReadResourceRequest` carrying that URI; the server matches the URI to a registered resource, runs the corresponding function, and returns a `ReadResourceResult` containing the data. The client hands the result back to your code.

For the autocomplete, the sequence is: user types `@`, your code asks the client for the document list, the client sends a read request for the list resource's URI, the server returns the names, and your code renders them as suggestions. The URI is the address of the data — the resource equivalent of a URL path — and designing clear URIs is part of designing a good server.

## Direct resources

A **direct resource** has a static URI with no parameters. It always returns the same *kind* of thing (the current document list), and it suits operations that need no input. Definition mirrors tool definition, with the `@mcp.resource()` decorator:

```python
@mcp.resource("docs://documents", mime_type="application/json")
def list_docs() -> list[str]:
    return list(docs.keys())
```

The URI scheme (`docs://`) is yours to choose; pick something that namespaces your server's data sensibly. The function simply returns the list of document IDs. Note that it returns a Python list, not a JSON string — serialization is the SDK's job, as discussed below.

## Templated resources

A **templated resource** embeds parameters in its URI, in braces. The SDK parses an incoming URI against the template, extracts the parameter values, and passes them to your function as keyword arguments:

```python
@mcp.resource("docs://documents/{doc_id}", mime_type="text/plain")
def fetch_doc(doc_id: str) -> str:
    if doc_id not in docs:
        raise ValueError(f"Unknown document id: {doc_id}")
    return docs[doc_id]
```

A read of `docs://documents/report.pdf` therefore calls `fetch_doc` with `doc_id="report.pdf"`. The parameter name in the template must match the function parameter name — that is how the SDK knows where each extracted value goes. Error handling follows the same pattern as tools: raise `ValueError` for an unknown ID and the client receives a proper error instead of empty content.

The direct/templated pair maps exactly onto the mention feature's two operations: one static URI for the catalog, one template for individual documents. That pairing — list resource plus item template — is a pattern you will reuse constantly when exposing collections.

## MIME types and serialization

Resources can return essentially any data: strings, structured JSON, binary content. The `mime_type` parameter tells the client what kind of data to expect, so it can handle the result correctly:

- `"application/json"` for structured data, like the document list.
- `"text/plain"` for plain text, like a document's contents.
- `"application/pdf"` for binary files, and similarly for other binary formats.

Two practical points. First, the SDK serializes return values automatically: return a list or dict and it becomes JSON on the wire; you do not hand-convert objects to strings. Second, the MIME type is a contract with the client — Lesson 7 shows the client branching on it to decide whether to parse JSON or pass text through. Declaring it accurately is what makes that client code simple and reliable. A resource that returns JSON while claiming to be plain text will confuse every consumer downstream.

## Testing in the Inspector

As with tools, verify resources in the Inspector before wiring up client code. Start it against your server:

```bash
uv run mcp dev mcp_server.py
```

(Without `uv`, activate your environment and use `npx @modelcontextprotocol/inspector mcp run mcp_server.py` instead, as in Lesson 4.)

Connect, then open the **Resources** tab. It is organized into two sections that mirror the two resource types:

- **URIs** — your direct, static resources, listed by URI.
- **Templates** — your templated resources, listed by their URI pattern.

Click a direct resource to read it immediately. For a template, supply values for its parameters first, then execute. Either way, the Inspector shows the exact response structure your client will receive — the URI, the `mimeType`, and the serialized data — so you can confirm both the payload and its declared type before writing consuming code. Test the failure case too: request a document ID that does not exist and confirm the error comes back cleanly.

## Key takeaways

- Resources expose read-only data, like GET handlers; the application decides when to fetch, unlike tools, which CLD decides to call.
- The `@`-mention feature needs a document list (autocomplete) and document fetch (injection into the prompt), and both are reads — hence resources.
- Reads are URI-addressed: `ReadResourceRequest` in, `ReadResourceResult` out.
- Direct resources have static URIs; templated resources embed `{parameters}` that the SDK parses and passes as keyword arguments.
- Declare `mime_type` honestly (`application/json`, `text/plain`, `application/pdf`, …); the SDK serializes return values for you.
- The Inspector's Resources tab lists URIs and Templates separately and shows the exact response your client will get.

---

**Previous:** [Lesson 5: Implementing a client](../05-implementing-a-client/README.md) · **Next:** [Lesson 7: Accessing resources](../07-accessing-resources/README.md) · [Module overview](../../README.md)
