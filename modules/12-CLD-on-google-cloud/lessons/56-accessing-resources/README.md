# Lesson 56: Accessing Resources

> **Source:** [Accessing resources on CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/accessing-resources), part of *CLD on Google Cloud*. These are original study notes written to mirror the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Trace the resource flow from a user mention to content in the prompt.
- Implement `read_resource` on the client wrapper.
- Parse resource contents correctly based on type and MIME type.
- Decide when a resource beats a tool for supplying context.

Resources let your server share data that you can place straight into a prompt, so CLD does not have to spend a tool call fetching it first. That makes them a leaner way to hand the model context.

In the last lesson you defined resources on the server. Now you will consume them from the client. The interaction to picture is a document mention: you type `@` in the chat box, choose a file from the autocomplete list, and its contents travel with your message.

## Understanding the Resource Flow

When you want resource content in a prompt, the steps look like this:

- You mention a document, for example by typing `@report.pdf`.
- Your code needs the document names so it can fill the autocomplete list.
- The MCP client sends a `ReadResourceRequest` for `docs://documents` to the server.
- The server replies with a `ReadResourceResult` that carries the list of document IDs as JSON.
- When you pick a document, your code reads `docs://documents/{doc_id}` the same way.
- Your code puts the returned content directly into the prompt you send to CLD.

Notice who is in charge here: your application code, not CLD. CLD's first turn already contains the document. There is no tool call, no extra round trip, and no chance for the model to fetch the wrong file, because your code knew what was needed and supplied it deterministically.

## Implementing Resource Reading

Add a `read_resource` method to your client wrapper, next to `list_tools` and `call_tool`. You will need two imports first: `json` for parsing, and `AnyUrl` from pydantic, because the SDK expects a URL object rather than a plain string.

```python
import json
from pydantic import AnyUrl
```

The method itself asks your MCP session for the resource and pulls out the first content item:

```python
async def read_resource(self, uri: str):
    result = await self.session().read_resource(AnyUrl(uri))
    resource = result.contents[0]
    ...
```

`result.contents` is a list, since one read can in principle return several content items. For this project, the first item is the payload you care about. The remaining work is interpreting it, and that is where the MIME type you declared on the server earns its keep.

## Handling Different Resource Types

Resource contents arrive as typed objects, and different resources carry different kinds of data. Check the type first, then branch on the MIME type so you parse each one the right way:

```python
    if isinstance(resource, types.TextResourceContents):
        if resource.mimeType == "application/json":
            return json.loads(resource.text)
        return resource.text
    raise ValueError(f"Unsupported resource content: {type(resource).__name__}")
```

That covers the two cases this project produces:

- **JSON** (`docs://documents`) — parse the text into a Python list your autocomplete code can use directly.
- **Plain text** (a document's contents) — return the string as-is, ready to drop into the prompt.

Keep the explicit failure for anything else. Resources can also carry binary content, as a blob type with base64 data, and quietly returning something unusable would only surface later as a garbled prompt. Failing at the parsing boundary, with the type named in the error, keeps the bug where it belongs. If you later add binary resources such as images or PDFs, this branch is where their handling goes, and the MIME type tells you how to decode them.

One detail to keep straight: the server serialized your Python list to JSON text, and the client parses it back. That round trip is the protocol doing its job. The wire format is text, and each side works with native objects.

## Testing Resource Access

Once `read_resource` is wired into the chatbot, try the mention flow end to end. Type `@` and confirm the autocomplete offers the document names from the server. Select one, ask a question about it, and confirm CLD answers from its contents with no tool call appearing in the exchange.

You can cross-check the raw payloads in the inspector. Reading `docs://documents/report.pdf` there shows the `text/plain` MIME type alongside the report text your client receives.

If the autocomplete comes up empty, debug in order. Does the inspector list the resource? Does a harness-level `read_resource("docs://documents")` return the list? Only then look at the UI code. Isolate layer by layer, just as you did with tools.

The payoff of this design is efficiency. CLD gets the document right away, in the prompt itself, instead of spending turns and API calls retrieving it.

## Resource vs Tool Usage

Both primitives can deliver the same document. The choice comes down to who decides, and when.

Reach for a resource when:

- You have static or semi-static content that gets referenced often.
- Your application already knows CLD will need it, so it should sit in the prompt from the start.
- You want to cut down on API calls and the turns tool-based fetching would cost.
- The user explicitly selected the content, as with a mention. Their intent should not be re-decided by the model.

Reach for a tool when:

- Whether to fetch depends on how the conversation unfolds, and CLD is best placed to judge.
- The operation is dynamic: a search with model-chosen parameters, a computation, a write.
- The data is large or numerous enough that injecting it speculatively would waste context.

In the document project, both coexist on purpose. Mentions use resources for user-selected context, while the read and edit tools remain for CLD-driven work during a task. That pairing — application-supplied context plus model-driven actions — is the shape of most real MCP applications.

## Key takeaways

- The application reads resources through the client and injects content into prompts; CLD spends no turn fetching.
- `read_resource` wraps the session call, takes an `AnyUrl`, and parses `result.contents[0]` by type and MIME type — JSON parsed, text returned as-is, anything else an explicit error.
- The mention flow (list for autocomplete, fetch on selection) is the canonical client-side resource pattern.
- Resources suit known, user-selected, frequently referenced context; tools suit model-decided, dynamic access.

---

[← Previous: Defining resources](../55-defining-resources/README.md) · [Module index](../../README.md) · [Next: Defining prompts →](../57-defining-prompts/README.md)
