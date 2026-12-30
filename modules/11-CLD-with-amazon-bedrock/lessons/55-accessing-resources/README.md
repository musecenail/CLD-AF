# Lesson 55: Accessing resources

**Source:** [Accessing resources — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/accessing-resources)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example code. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- The resource flow behind `@` mention autocomplete and prompt injection
- Adding a `read_resource` method to your MCP client wrapper
- Handling content types correctly: parsing JSON, passing text through
- Testing mentions end to end in the CLI
- When resources beat tools, and when they do not

Resources in MCP allow your server to expose data that can be directly included in prompts, rather than requiring tool calls to access information. This creates a more efficient way to provide context to Al models like CLD. In the previous lesson your server learned to publish data at URIs; in this one, you'll consume it — and the payoff is efficiency and determinism. Instead of CLD spending a tool call to fetch a document the user already pointed at, your application reads the resource itself and places the contents directly into the prompt: one model call, no discovery round-trip, and the context is guaranteed present rather than dependent on the model's choice.

## Understanding the Resource Flow

When a user types something like "What's in the @..." in your application, the system needs to fetch a list of available resources for autocomplete. The MCP client sends a ReadResourceRequest to the server, which responds with a list of document names that can be referenced.

Two moments in the CLI use this. First, autocomplete: when the user types `@`, your application reads the direct resource (`docs://documents`) through the client, and the returned IDs populate the completion menu. Second, mention expansion: when the user submits a message containing `@plan.md`, your application reads the templated resource (`docs://documents/plan.md`) and splices the document text into the prompt before sending it to CLD on Bedrock.

## Implementing Resource Reading

The core functionality happens in the `read_resource` method of your MCP client. This method takes a URI parameter that identifies which resource to fetch from the server, and it follows the same thin-wrapper pattern as `list_tools` and `call_tool`.

First, add the necessary imports to handle JSON parsing and URL validation:

```python
import json
from typing import Any

from mcp import types
from pydantic import AnyUrl
```

The main implementation makes a request to the MCP server and processes the response:

```python
async def read_resource(self, uri: str) -> Any:
    result = await self._session.read_resource(AnyUrl(uri))
    content = result.contents[0]
    ...
```

Walk through the moving parts. `AnyUrl(uri)` validates and normalizes the address before it reaches the session — the SDK session expects a validated URL object rather than a bare string — so malformed URIs fail locally with a clear error instead of confusing the server. And `result.contents[0]` takes the first content item; a read can return multiple items, and while this project uses the first, production code should decide explicitly whether extra items are an error or should be concatenated.

## Handling Different Content Types

Resources can return different types of content, so you need to check the MIME type to handle the response appropriately:

```python
    if isinstance(content, types.TextResourceContents):
        if content.mimeType == "application/json":
            return json.loads(content.text)
        return content.text

    return content
```

This approach ensures that JSON resources are properly parsed, while plain text resources are returned as-is. Anything that isn't text content — binary or blob content, for example — falls through and is returned untouched for the caller to handle.

This is where the previous lesson's honest MIME types pay off: your client's branching is only as reliable as the server's declarations. `docs://documents` declared `application/json`, so autocomplete receives a real list; `docs://documents/{doc_id}` declared `text/plain`, so mention expansion receives a string ready to embed.

## Testing the Implementation

Once implemented, you can test the resource functionality by running your CLI application:

```bash
uv run main.py
```

When you type "@" followed by a resource name, the system will:

- Show available resources in an autocomplete list, populated from the resource read
- Allow you to select a resource using arrow keys and space, inserting the mention into your message
- Include the resource content directly in the prompt sent to CLD

This means CLD receives the document content immediately without needing to make additional tool calls, making the interaction much more efficient. The telling observation is what does *not* happen: CLD answers without a tool call, because the document text was already in the prompt. Compare that with asking about a document you didn't mention — now CLD must use the read tool, and you can watch the extra round-trip occur. Same server, same data, two different primitives, chosen by who initiates: the user via resources, the model via tools.

## Key Benefits

Resources provide several advantages over tools for accessing static information:

- Content is included directly in prompts, reducing latency — no tool round-trip
- No additional API calls needed during conversation — one model invocation instead of two or more
- Better user experience with autocomplete functionality, making the available context discoverable and explicit
- Cleaner separation between static data and dynamic operations

The boundary is equally clear. Resources can't act, can't take model-chosen arguments beyond the URI, and are fetched whether or not the model ends up needing them — so stuffing every document into every prompt wastes context. If the model must decide what to fetch, search, or change, that's tool territory. A mature application uses both: resources for what the user or application already knows is relevant, tools for what the model must figure out.

A few robustness notes complete the picture. Resource reads can fail — an unknown document ID, a server that has died — so your CLI should treat a failed mention expansion as a user-visible error rather than silently sending the prompt without the context the user asked for; a missing document the user explicitly referenced changes the meaning of their question. Caching is the other consideration: the autocomplete list is read repeatedly as the user types, and while the in-memory store makes that free in this project, a server backed by a database or network service would make naive re-reading wasteful. Cache the list for the session, refresh it when documents change, and read document contents fresh at submission time so edits made through the update tool are always reflected.

Resources work best for relatively static information that you want to make easily accessible to Al models, such as documentation, reports, or reference materials.

## Key takeaways

- `read_resource(uri)` on the client wrapper fetches server data by URI, validating the address with `AnyUrl`.
- Branch on content type and MIME type: parse `application/json`, pass `text/plain` through, return other content untouched.
- Autocomplete reads the direct list resource; mention expansion reads the templated document resource and injects it into the prompt.
- Resources cut latency and model calls for static, user-referenced context; tools remain for model-directed fetching and actions.

---

**Previous:** [Lesson 54: Defining resources](../54-defining-resources/README.md) · **Next:** [Lesson 56: Defining prompts](../56-defining-prompts/README.md) · [Back to module overview](../../README.md)
