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

You have used tools to let CLD act. Now you will expose data your application can fetch on its own schedule.

Think of a resource as a GET handler. Your client asks for something by name, your server hands it back, and nothing changes as a side effect. When you need information rather than an action, reach for a resource.

Control is the deeper difference. CLD decides when to call a tool, in the middle of a conversation. Your code decides when to read a resource, at a moment you choose. So when your application already knows which context matters, you can fetch it yourself and place it in front of CLD, instead of hoping CLD asks for it.

## Understanding Resources Through an Example

In this project, you will add document mentions to the chatbot. Your user types `@` plus a document name, much as they would mention a person in a chat app.

That one feature needs two operations from your server:

1. List every available document, so your interface can show autocomplete suggestions as soon as `@` is typed.
2. Fetch the contents of one document once your user has mentioned it.

Say your user sends, "What's in the @report.pdf file?" Your application resolves that mention before CLD sees the question. It fetches the document through the client, then injects the contents into the prompt, wrapped so CLD can separate document text from user text.

CLD now answers with the material already in context. It spends no tool call fetching anything. You get a faster, more predictable exchange, and your user explicitly chose what to include. All three properties come from your application being in control.

Notice that both operations only read. Nothing gets created, edited, or deleted. That is your signal to use resources, even though tools could mechanically do the same jobs. Your read tool from Lesson 3 overlaps with the second operation; who decides to invoke it, and when, is what sets them apart.

## How Resources Work

A resource read follows the same request-and-response rhythm you saw with tools.

Your code asks the MCP client for data identified by a **URI**. The client sends a `ReadResourceRequest` carrying that URI. Your server matches the URI to a registered resource, runs the matching function, and returns a `ReadResourceResult` with the data. The client passes that result back to your code.

Trace the autocomplete through that flow. Your user types `@`. Your code asks the client for the document list. The client sends a read request for the list resource's URI, your server returns the names, and your code renders them as suggestions.

Treat the URI as the address of your data, the resource equivalent of a URL path. Choosing clear URIs is part of designing a server other people can use without guessing.

## Types of Resources

You will define one resource of each type, and together they cover the two operations above.

### Direct Resources

A direct resource has a static URI and takes no parameters. It always returns the same kind of thing, here the current document list, so it suits operations that need no input.

You define it with the `@mcp.resource()` decorator, much as you defined tools:

```python
@mcp.resource("docs://documents", mime_type="application/json")
def list_docs() -> list[str]:
    return list(docs.keys())
```

The `docs://` scheme is yours to choose. Pick one that namespaces your server's data sensibly. Your function simply returns the document IDs, and note the return type: you hand back a Python list, not a JSON string. Serialization is the SDK's job, as you will see below.

### Templated Resources

A templated resource embeds parameters in its URI, inside braces. When a read arrives, the SDK matches the URI against your template, extracts each value, and passes it to your function as a keyword argument:

```python
@mcp.resource("docs://documents/{doc_id}", mime_type="text/plain")
def fetch_doc(doc_id: str) -> str:
    if doc_id not in docs:
        raise ValueError(f"Unknown document id: {doc_id}")
    return docs[doc_id]
```

Read `docs://documents/report.pdf` and the SDK calls `fetch_doc` with `doc_id="report.pdf"`. Keep the name in your template identical to your function parameter name, because that match is how the SDK knows where each extracted value belongs.

Handle errors the way you did with tools. Raise `ValueError` for an unknown ID, and your client receives a proper error instead of empty content.

Step back and you have a reusable pattern: one static URI for a catalog, one template for individual items. You will pair a list resource with an item template again and again when you expose collections.

## Implementation Details

Your resources can return almost any data: strings, structured JSON, or binary content. You declare what you are returning with `mime_type`, so your client knows how to handle the result:

- `"application/json"` for structured data, like your document list.
- `"text/plain"` for plain text, like a document's contents.
- `"application/pdf"` for binary files, and likewise for other binary formats.

Two details will save you work. First, the SDK serializes your return values automatically. Return a list or a dict and it becomes JSON on the wire; you never hand-convert objects to strings.

Second, your declared type is a contract with your client. In the next lesson, your client code branches on it to decide whether to parse JSON or pass text through. Declare it accurately and that client code stays simple. Return JSON while claiming plain text, and you will confuse every consumer downstream.

## Testing Your Resources

Verify your resources in the Inspector before you write any client code. Start it against your server:

```bash
uv run mcp dev mcp_server.py
```

Without `uv`, activate your environment and use `npx @modelcontextprotocol/inspector mcp run mcp_server.py` instead, as you did in Lesson 4.

Connect, then open the **Resources** tab. You will find two sections that mirror the two types you just defined:

- **URIs** lists your direct resources by their static URI.
- **Templates** lists your templated resources by their URI pattern.

Click a direct resource and you read it immediately. For a template, fill in values for its parameters first, then execute it.

Either way, the Inspector shows you the exact response your client will receive: the URI, the `mimeType`, and the serialized data. Confirm both the payload and its declared type now, while fixing them is cheap.

Test the failure case too. Request a document ID that does not exist and check that the error comes back cleanly.

## Key takeaways

- Resources expose read-only data, like GET handlers; the application decides when to fetch, unlike tools, which CLD decides to call.
- The `@`-mention feature needs a document list (autocomplete) and document fetch (injection into the prompt), and both are reads — hence resources.
- Reads are URI-addressed: `ReadResourceRequest` in, `ReadResourceResult` out.
- Direct resources have static URIs; templated resources embed `{parameters}` that the SDK parses and passes as keyword arguments.
- Declare `mime_type` honestly (`application/json`, `text/plain`, `application/pdf`, …); the SDK serializes return values for you.
- The Inspector's Resources tab lists URIs and Templates separately and shows the exact response your client will get.

---

**Previous:** [Lesson 5: Implementing a client](../05-implementing-a-client/README.md) · **Next:** [Lesson 7: Accessing resources](../07-accessing-resources/README.md) · [Module overview](../../README.md)
