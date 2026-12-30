# Defining Resources

> **Source:** [Defining resources on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/defining-resources) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain what MCP resources are and how they differ from tools.
- Distinguish direct resources from templated resources.
- Define both kinds with the `@mcp.resource` decorator, including MIME types.
- Test resources in the inspector and read the response structure your client will receive.

## Data exposure, not action

Tools are for *doing* things: reading a document on CLD's initiative, editing it, calling an API. **Resources** are for *exposing data*: they let a client fetch information from the server by address, much like GET handlers in an HTTP server. The distinction matters because the two primitives are triggered differently. Tools are invoked by the model when it decides it needs them. Resources are fetched by the application, typically because the user or the UI asked for that data to be included.

The motivating feature in this project is **document mentions**. In the CLI, typing `@` should pop up a list of available documents for autocomplete; selecting one — say `@report.pdf` — should pull that document's contents into the prompt sent to CLD. That requires two data operations: enumerate what documents exist, and fetch a specific document's text. Neither is an action CLD should decide to take; both are the application preparing context. That is precisely the resource use case.

## How resources are addressed

A resource is identified by a **URI**, which acts as its address. The client sends a read request naming a URI; the server responds with the data at that address. There are two shapes:

- **Direct resources** have a fixed, static URI, such as `docs://documents` — one address, one dataset (here, the list of document IDs).
- **Templated resources** have parameters embedded in the URI, such as `docs://documents/{doc_id}` — one pattern that addresses many datasets, with the parameter selecting which.

For templated resources, the Python SDK parses the parameter values out of the requested URI and passes them to your function as keyword arguments, matching parameter names to function argument names. You write a function that takes `doc_id`; the SDK handles extracting it from `docs://documents/report.pdf`.

## Defining the two resources

Resources are declared with the `@mcp.resource()` decorator, giving the URI (or URI template) and a MIME type describing the payload:

```python
@server.resource("docs://documents", mime_type="application/json")
def list_documents() -> list[str]:
    return list(documents.keys())


@server.resource("docs://documents/{doc_id}", mime_type="text/plain")
def fetch_document(doc_id: str) -> str:
    if doc_id not in documents:
        raise ValueError(f"No document exists with ID {doc_id!r}")
    return documents[doc_id]
```

The direct resource returns the list of IDs — exactly what an autocomplete UI needs. The templated resource returns one document's text, raising a descriptive error for an unknown ID, consistent with the tools' error style.

Notice what you did *not* write: no JSON encoding of the list, no response envelope, no content-type headers. The SDK serializes return values automatically based on the declared MIME type. Returning a Python list from a JSON resource yields JSON on the wire; returning a string from a text resource yields plain text.

## MIME types as a contract

The `mime_type` parameter is a hint to clients about how to interpret the payload: `application/json` for structured data they should parse, `text/plain` for raw text, or any other valid MIME type for other formats (resources can carry binary data too). Declaring it accurately matters because the client side — next lesson — will branch on it: parse JSON into objects, pass text through as a string. A resource that returns JSON while claiming to be plain text (or vice versa) forces every consumer to guess. Treat the MIME type as part of the resource's public contract, like a tool's description.

## Testing in the inspector

As with tools, verify resources in the MCP Inspector before building client support. Launch it the same way:

```bash
uv run mcp dev mcp_server.py
# or, without uv:
npx @modelcontextprotocol/inspector mcp run mcp_server.py
```

Connect and open the Resources section. It presents the two kinds separately: **Resources** lists your direct resources (`docs://documents`), and **Resource Templates** shows the parameterized pattern (`docs://documents/{doc_id}`). Clicking a resource reads it and displays the exact response structure — for the list resource, a JSON array of file names. Reading that raw response now is worthwhile: it is precisely what your client's `read_resource` will receive next lesson, so there will be no surprises about its shape when you write the parsing code.

Also test the templated resource with a real ID and with a bogus one. The first should return the document text; the second should surface your error message cleanly.

## Choosing between tools and resources

A useful rule of thumb emerges from this project. If the **model** should decide when to fetch or act, make it a tool. If the **application or user** decides — autocomplete lists, `@`-mentions, preloading context into a prompt — make it a resource. The same underlying data can be exposed both ways, and here it is: CLD can read a document via the `read_doc_contents` tool when it chooses, while the user can inject a document via the templated resource when *they* choose. The primitives complement rather than compete.

## Key takeaways

- Resources expose data by URI for the application to fetch; tools perform actions the model chooses to invoke.
- Direct resources have static URIs; templated resources embed parameters (`{doc_id}`) that the SDK parses into function arguments.
- `@mcp.resource(uri, mime_type=...)` defines a resource; the SDK serializes return values automatically.
- MIME types are a contract telling clients how to parse payloads — declare them accurately.
- Verify in the inspector, where direct resources and templates are listed separately, and inspect the raw response your client will consume.

---

**Previous:** [Lesson 52: Implementing a client](../52-implementing-a-client/README.md) · **Next:** [Lesson 54: Accessing resources](../54-accessing-resources/README.md) · [Back to module overview](../../README.md)
