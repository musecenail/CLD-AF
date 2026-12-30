# Defining Resources

> **Source:** [Defining resources on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/defining-resources) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain what MCP resources are and how they differ from tools.
- Distinguish direct resources from templated resources.
- Define both kinds with the `@mcp.resource` decorator, including MIME types.
- Test resources in the inspector and read the response structure your client will receive.

So far you've given your server tools — things CLD can decide to run. Now you'll add resources: a way for your client to pull data from a server by address, much like a `GET` handler in an HTTP app. You reach for a resource to retrieve information, not to get something done.

## Understanding Resources Through an Example

Picture the feature you're building toward: document mentions. Someone using your CLI types `@`, picks a document from the list that appears, and its contents get folded into the message sent to CLD.

That small interaction quietly needs two separate lookups:

- First, you need every available document name, so you can offer autocomplete choices the moment `@` appears.
- Then, once a message containing something like `@report.pdf` is submitted, you need the text of that one document so you can inject it into the prompt yourself.

Notice who is in charge: CLD isn't deciding to fetch anything — your application is preparing context because the user asked for it. Tools fire when the model chooses to act; resources are fetched when your app, or its user, wants data brought in.

## How Resources Work

The exchange itself is simple request and response. Your client asks the server to read a resource and names it with a URI; the server looks up what sits at that address and sends the data back. If tools are verbs your server offers, a URI is closer to a noun — it identifies a particular piece of data you can ask for.

Because the client drives this, you can use resources for anything your interface needs around a conversation: populating a picker, preloading context, or letting someone browse what's available.

## Types of Resources

You'll define resources in two shapes, and you'll need both for mentions:

- **Direct resources** sit at one fixed address that never changes, such as `docs://documents`. One URI, one dataset — in your case, the full list of document IDs.
- **Templated resources** bake a parameter into the address, such as `docs://documents/{doc_id}`. A single pattern covers many datasets, and the value filled in for the parameter picks out which one you get.

You don't parse templated URIs yourself: the Python SDK extracts the parameter values and passes them to your function as keyword arguments, matching template names to parameter names. Ask for `docs://documents/report.pdf` and your function receives `doc_id` set to that file name.

## Implementing Resources

You declare a resource by decorating a plain function with `@mcp.resource()`, passing the URI or URI template plus a MIME type that describes what comes back.

### Direct Resource (List Documents)

Your first resource returns the document IDs your autocomplete needs:

```python
@server.resource("docs://documents", mime_type="application/json")
def list_documents() -> list[str]:
    return list(documents.keys())
```

There's no parameter to fill in, because the answer is always the same kind of thing: the keys of your in-memory document store, as a list.

### Templated Resource (Fetch Document)

Your second resource takes the ID from the URI and returns that document's text:

```python
@server.resource("docs://documents/{doc_id}", mime_type="text/plain")
def fetch_document(doc_id: str) -> str:
    if doc_id not in documents:
        raise ValueError(f"No document exists with ID {doc_id!r}")
    return documents[doc_id]
```

If someone asks for an ID you don't have, raise a clear error — the same style as your tools — rather than returning something empty. Otherwise, hand back the stored text.

Notice what you *didn't* write: no hand-encoded JSON, no response envelope, no content-type headers. The SDK turns your return value into the wire format, guided by the MIME type you declared.

## MIME Types

A resource isn't limited to one kind of payload — you can return strings, structured JSON, binary data, and more. The `mime_type` argument is how you tell clients which kind they're getting:

- `application/json` for structured data a client should parse into objects.
- `text/plain` for raw text it can use as-is.
- Any other valid MIME type when your data follows a different format.

Treat that declaration as part of your resource's contract, on par with a tool's description. Next lesson your client will branch on it — parsing JSON, passing text through — so mislabeling leaves every consumer guessing. Declare it accurately and the SDK's automatic serialization does the rest.

## Testing Resources

Before you write any client code, check your resources in the MCP Inspector, launched the same way you launched it for tools:

```bash
uv run mcp dev mcp_server.py
# or, without uv:
npx @modelcontextprotocol/inspector mcp run mcp_server.py
```

Connect in your browser and open the Resources area. You'll see the two shapes kept apart:

- **Resources** lists your direct resources, so `docs://documents` appears here.
- **Resource Templates** shows the parameterized pattern, `docs://documents/{doc_id}`, waiting for you to supply a value.

Click a resource to read it and study the exact response — for your list resource, a JSON array of file names. That raw structure is precisely what your client's `read_resource` will receive next lesson, so knowing its shape now means no surprises when you write the parsing code. Try the templated resource with a real ID and with a bogus one; the second should surface your error cleanly.

One last judgment call to carry forward: if CLD should decide when to fetch or act, build a tool; if your application or its user decides — an autocomplete list, an `@`-mention, context loaded into a prompt — build a resource. The same data can sit behind both, and in this project it does. CLD can pull a document through your `read_doc_contents` tool when it chooses, and the user can inject that same document through the templated resource when *they* choose. The two primitives complement each other rather than competing.

## Key takeaways

- Resources expose data by URI for the application to fetch; tools perform actions the model chooses to invoke.
- Direct resources have static URIs; templated resources embed parameters (`{doc_id}`) that the SDK parses into function arguments.
- `@mcp.resource(uri, mime_type=...)` defines a resource; the SDK serializes return values automatically.
- MIME types are a contract telling clients how to parse payloads — declare them accurately.
- Verify in the inspector, where direct resources and templates are listed separately, and inspect the raw response your client will consume.

---

**Previous:** [Lesson 52: Implementing a client](../52-implementing-a-client/README.md) · **Next:** [Lesson 54: Accessing resources](../54-accessing-resources/README.md) · [Back to module overview](../../README.md)
