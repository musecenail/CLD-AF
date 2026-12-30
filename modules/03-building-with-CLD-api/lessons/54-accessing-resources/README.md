# Accessing Resources

> **Source:** [Accessing resources on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/accessing-resources) — Building with the CLD API, Section 7 (Model Context Protocol).
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Implement `read_resource()` in the MCP client wrapper.
- Parse resource responses according to their MIME type (JSON versus plain text).
- Explain how `@`-mentions use resources to inject document contents directly into the prompt.
- Articulate why resource injection can be more efficient than a tool call for known context.

## From definition to use

The previous lesson defined two resources on the server: a JSON list of document IDs and a templated text resource for individual documents. Definitions alone do nothing; the client needs a way to request them, and the application needs the returned data in a form it can use. This lesson adds that capability to the client wrapper, completing the path from a user typing `@report.pdf` to CLD receiving the document's contents inside the prompt.

The flow at a high level: the user references a document, the application asks the MCP client to fetch the corresponding resource URI, the client sends the read request to the server and parses the response, and the application embeds the contents in the message it sends to CLD. CLD never has to ask for the document — it arrives as context, which is the defining trait of the resource pattern.

## Implementing `read_resource`

The wrapper method takes a URI string, delegates to the session, and then interprets the result:

```python
import json
from typing import Any

from pydantic import AnyUrl


async def read_resource(self, uri: str) -> Any:
    result = await self.session().read_resource(AnyUrl(uri))
    resource = result.contents[0]

    if isinstance(resource, types.TextResourceContents):
        if resource.mimeType == "application/json":
            return json.loads(resource.text)
        return resource.text

    raise ValueError(f"Unsupported resource content type: {type(resource)}")
```

Several details are worth pausing on:

- **`AnyUrl` wrapping.** The session expects a proper URL object rather than a bare string, so the URI is wrapped with Pydantic's `AnyUrl`. This is a small type-safety gate: malformed URIs fail here, at the boundary, instead of deep in the protocol layer.
- **`result.contents[0]`.** A read response carries a *list* of content items, each with its data and metadata such as MIME type. For this project's resources there is exactly one item, so the method takes the first. Knowing the list exists matters if you later consume resources that return multiple parts.
- **Branching on MIME type.** This is where the server's `mime_type` declarations pay off. JSON payloads are parsed with `json.loads` into real Python objects — the document list comes back as a `list[str]` the CLI can feed to autocomplete. Plain text passes through as a string, ready to embed in a prompt. The client returns *usable data*, not wire format, which keeps parsing logic in exactly one place.
- **Imports.** The method needs `json` for parsing and `AnyUrl` from Pydantic; `types` (from the MCP SDK) provides `TextResourceContents` for the isinstance check.

Handling only text contents is a reasonable scope for this project, but note the explicit error for anything else. Silently returning `None` for an unhandled content type would surface later as a confusing failure in prompt assembly; failing loudly at the point of parsing tells you precisely what to implement next if you add binary resources.

## The mention flow in the CLI

With `read_resource` in place, the mention feature works end to end. Typing `@` in the chat triggers an autocomplete list populated from the `docs://documents` resource. Selecting a document and submitting a question like "What's in the @report.pdf document?" causes the application to fetch `docs://documents/report.pdf` through the client and include the returned text in the prompt. CLD then answers from content it was handed, rather than deciding to call the read tool.

You can verify the distinction the same way as in earlier lessons: you know what the sample document says, so an answer reflecting its actual contents — arrived at without a tool round-trip — confirms the resource path is doing the work.

## Why inject instead of tool-call?

Both paths can get document text in front of CLD, so why prefer resources here? When the *user* has already specified exactly which document matters, a tool call adds a needless decision point: CLD must choose to call the tool, the conversation spends a round-trip, and there is a chance the model answers without fetching. Resource injection is deterministic — the context is present from the first message, the interaction is faster, and the user's intent is honored directly. Tools remain the right choice when *CLD* must decide what it needs, explore, or act. The two primitives divide labor by who decides: user-specified context flows through resources; model-directed action flows through tools.

## Separation of concerns

Finally, notice the architectural payoff. `read_resource` becomes a building block: the autocomplete feature uses it for the ID list, prompt assembly uses it for document text, and future features can reuse it without knowing anything about sessions, URIs beyond the one they request, or MIME parsing. The client wrapper owns communication and parsing; application logic owns user experience. That boundary is what will let the prompts feature in the next lessons slot in as two more wrapper methods rather than a tangle of protocol code in the CLI.

## Key takeaways

- `read_resource(uri)` wraps the URI in `AnyUrl`, delegates to the session, and parses `result.contents[0]` by MIME type: JSON becomes Python objects, text stays a string.
- Declared MIME types on the server are what make this client-side branching reliable.
- `@`-mentions fetch document contents through resources and inject them directly into the prompt — deterministic context with no tool round-trip.
- Prefer resources when the user specifies the context; prefer tools when CLD must decide or act.
- The wrapper returns usable data, keeping protocol and parsing concerns out of application logic.

---

**Previous:** [Lesson 53: Defining resources](../53-defining-resources/README.md) · **Next:** [Lesson 55: Defining prompts](../55-defining-prompts/README.md) · [Back to module overview](../../README.md)
