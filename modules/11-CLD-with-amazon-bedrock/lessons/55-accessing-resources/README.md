# Lesson 55: Accessing resources

**Source:** [Accessing resources — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/accessing-resources)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example code. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- The resource flow behind `@` mention autocomplete and prompt injection
- Adding a `read_resource` method to your MCP client wrapper
- Handling content types correctly: parsing JSON, passing text through
- Testing mentions end to end in the CLI
- When resources beat tools, and when they do not

## Why read resources from the client?

In the previous lesson the server learned to publish data at URIs. This lesson consumes it. The payoff is efficiency and determinism: instead of CLD spending a tool call to fetch a document the user already pointed at, the application reads the resource itself and places the contents directly into the prompt. One model call, no discovery round-trip, and the context is guaranteed present rather than dependent on the model's choice.

Two moments in the CLI use this:

1. **Autocomplete.** When the user types `@`, the application needs the list of mentionable documents. It reads the direct resource (`docs://documents`) through the client, and the returned IDs populate the completion menu.
2. **Mention expansion.** When the user submits a message containing `@plan.md`, the application reads the templated resource (`docs://documents/plan.md`) and splices the document text into the prompt before sending it to CLD on Bedrock.

## Implementing `read_resource`

The wrapper class from the client lesson gains one more method, following the same thin-wrapper pattern. Two imports support it: `json` for parsing structured payloads, and pydantic's `AnyUrl`, because the SDK session expects a validated URL object rather than a bare string.

```python
import json
from typing import Any

from mcp import types
from pydantic import AnyUrl


class DocumentClient:
    # ... list_tools / call_tool from the earlier lesson ...

    async def read_resource(self, uri: str) -> Any:
        result = await self._session.read_resource(AnyUrl(uri))
        content = result.contents[0]

        if isinstance(content, types.TextResourceContents):
            if content.mimeType == "application/json":
                return json.loads(content.text)
            return content.text

        return content
```

Walk through the moving parts:

- **`AnyUrl(uri)`** validates and normalizes the address before it reaches the session, so malformed URIs fail locally with a clear error instead of confusing the server.
- **`result.contents[0]`** — a read can return multiple content items; this project uses the first. Production code should decide explicitly whether extra items are an error or should be concatenated.
- **Type check before parsing.** Text resources arrive as `TextResourceContents` with a `mimeType`. JSON payloads are parsed into Python objects with `json.loads`; plain text is returned as-is. Anything that is not text content (binary/blob content, for example) falls through and is returned untouched for the caller to handle.

This is where the previous lesson's honest MIME types pay off: the client's branching is only as reliable as the server's declarations. `docs://documents` declared `application/json`, so autocomplete receives a real list; `docs://documents/{doc_id}` declared `text/plain`, so mention expansion receives a string ready to embed.

## Testing in the CLI

Run the application and exercise the mention path:

```bash
uv run main.py
```

Type `@` and the autocomplete list should appear, populated from the resource read. Arrow keys move through the documents and space (or enter, depending on the CLI) selects one, inserting the mention into your message. Ask a question about the mentioned document and submit. The telling observation is what does *not* happen: CLD answers without a tool call, because the document text was already in the prompt. Compare that with asking about a document you did not mention — now CLD must use the read tool, and you can watch the extra round-trip occur. Same server, same data, two different primitives, chosen by who initiates: the user via resources, the model via tools.

## Benefits, and the boundary

Resources are the better tool for relatively static, reference-like information — documentation, reports, configuration, catalogs:

- **Lower latency** — content rides in the first prompt; no tool round-trip.
- **Fewer API calls** — one model invocation instead of two or more.
- **Better UX** — autocomplete and mentions make the available context discoverable and explicit.
- **Cleaner architecture** — static data flows through resources; dynamic operations stay in tools.

The boundary is equally clear. Resources cannot act, cannot take model-chosen arguments beyond the URI, and are fetched whether or not the model ends up needing them — so stuffing every document into every prompt wastes context. If the model must decide what to fetch, search, or change, that is tool territory. A mature application uses both: resources for what the user or application already knows is relevant, tools for what the model must figure out.

A few robustness notes complete the picture. Resource reads can fail — an unknown document ID, a server that has died — so the CLI should treat a failed mention expansion as a user-visible error rather than silently sending the prompt without the context the user asked for; a missing document the user explicitly referenced changes the meaning of their question. Caching is the other consideration: the autocomplete list is read repeatedly as the user types, and while the in-memory store makes that free in this project, a server backed by a database or network service would make naive re-reading wasteful. Cache the list for the session, refresh it when documents change, and read document contents fresh at submission time so edits made through the update tool are always reflected.

## Key takeaways

- `read_resource(uri)` on the client wrapper fetches server data by URI, validating the address with `AnyUrl`.
- Branch on content type and MIME type: parse `application/json`, pass `text/plain` through, return other content untouched.
- Autocomplete reads the direct list resource; mention expansion reads the templated document resource and injects it into the prompt.
- Resources cut latency and model calls for static, user-referenced context; tools remain for model-directed fetching and actions.

---

**Previous:** [Lesson 54: Defining resources](../54-defining-resources/README.md) · **Next:** [Lesson 56: Defining prompts](../56-defining-prompts/README.md) · [Back to module overview](../../README.md)
