# Accessing Resources

> **Source:** [Accessing resources on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/accessing-resources) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Implement `read_resource()` in the MCP client wrapper.
- Parse resource responses according to their MIME type (JSON versus plain text).
- Explain how `@`-mentions use resources to inject document contents directly into the prompt.
- Articulate why resource injection can be more efficient than a tool call for known context.

Last lesson you put two resources on your server: the JSON list of document IDs and the templated resource returning one document's text. Now you'll teach your client to ask for them, so server data can land directly in a prompt instead of waiting for CLD to request it through a tool call — a leaner way to hand an Al model context you already know it needs.

## Understanding Resource Requests

Your client sits between your application and the MCP server, and fetching resources is one more job for that bridge: it sends the request and turns the reply into data your application can use straight away.

Here's the journey you're wiring up: someone types `@report.pdf`, your application asks the client to fetch the matching resource URI, and the returned contents are embedded in the message sent to CLD. CLD never asks for the document; it arrives as context. Application decides, client fetches, prompt carries the result — that's the resource pattern.

## Implementing Resource Reading

You'll add one method, `read_resource`, to your client wrapper. It takes the URI of the resource you want, passes the request to the session, and then interprets what comes back:

```python
async def read_resource(self, uri: str) -> Any:
    result = await self.session().read_resource(AnyUrl(uri))
    resource = result.contents[0]
    # parse `resource` by MIME type, as shown below
```

Two details are worth slowing down for. First, you wrap the URI in Pydantic's `AnyUrl`, because the session expects a proper URL object, not a bare string — a small type-safety gate where a malformed URI fails at the boundary instead of deep in the protocol layer.

Second, `result.contents[0]`: a read response carries a *list* of content items, each with data plus metadata such as MIME type. This project's resources return exactly one item, so you take the first — but a resource you consume later might return several parts.

## Handling Different Content Types

What you do with that first item depends on what kind of data it holds, and the MIME type the server declared is your guide:

```python
    if isinstance(resource, types.TextResourceContents):
        if resource.mimeType == "application/json":
            return json.loads(resource.text)
        return resource.text

    raise ValueError(f"Unsupported resource content type: {type(resource)}")
```

This is where your careful `mime_type` declarations from the previous lesson pay off. A JSON payload gets parsed with `json.loads` into a real Python object, so your document list comes back as a `list[str]` your CLI can feed straight into autocomplete. Plain text passes through untouched as a string, ready to embed in a prompt. Either way, your method returns *usable data* rather than wire format, which keeps all the parsing logic in exactly one place.

You only handle text contents — reasonable here — but you say so loudly. A clear error beats silently returning `None`, which would resurface as a confusing failure during prompt assembly; if you add binary resources later, this error shows where the new handling belongs.

## Required Imports

To support the method, bring in two imports at the top of your client module:

```python
import json
from pydantic import AnyUrl
```

`json` parses JSON resources; `AnyUrl` gives the URI the type the session expects. You'll also rely on `types` from the MCP SDK for `TextResourceContents`, and `Any` from `typing`, since your return value is a list in one case and a string in the other.

## Testing Resource Access

With `read_resource` in place, you can exercise the whole mention feature through your CLI. Type `@` and you should see an autocomplete list, populated from your `docs://documents` resource. Pick a document, submit a question along the lines of "What's in the @report.pdf document?", and watch the sequence play out:

- The available documents appear for you to choose from.
- You select the one you want to reference.
- Your application fetches that document's contents automatically, through `docs://documents/report.pdf`.
- The fetched text is included in the prompt sent to CLD.

CLD then answers from content it was handed, rather than deciding to call your read tool. You can confirm the distinction the same way you have in earlier lessons: you know what the sample document says, so an answer reflecting its actual contents — reached without a tool round-trip — tells you the resource path is doing the work.

That directness is the advantage. When the user has named exactly which document matters, a tool call adds a needless decision point, an extra round-trip, and a chance CLD answers without fetching. Resource injection is deterministic: context present from the first message, faster interaction, user intent honored directly. Save tools for when CLD must decide, explore, or act — who decides is still the dividing line.

## Integration with Your Application

Finally, notice the architecture: `read_resource` is a building block, not a one-off — autocomplete uses it for the ID list, prompt assembly for document text, and future features could list resources or fold other server data into prompts, knowing nothing about sessions or MIME parsing beyond the URI requested.

That separation of concerns keeps your code clean: your client wrapper owns communication and parsing, while your application logic owns the user experience and decides how the data gets used. It's also why the prompts feature in the next lessons will slot in as a couple more wrapper methods, rather than protocol code tangled through your CLI.

## Key takeaways

- `read_resource(uri)` wraps the URI in `AnyUrl`, delegates to the session, and parses `result.contents[0]` by MIME type: JSON becomes Python objects, text stays a string.
- Declared MIME types on the server are what make this client-side branching reliable.
- `@`-mentions fetch document contents through resources and inject them directly into the prompt — deterministic context with no tool round-trip.
- Prefer resources when the user specifies the context; prefer tools when CLD must decide or act.
- The wrapper returns usable data, keeping protocol and parsing concerns out of application logic.

---

**Previous:** [Lesson 53: Defining resources](../53-defining-resources/README.md) · **Next:** [Lesson 55: Defining prompts](../55-defining-prompts/README.md) · [Back to module overview](../../README.md)
