# Lesson 33: The Web Search Tool

> **Source:** [The web search tool — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/the-web-search-tool)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Enable CLD's built-in web search with a schema stub and a `max_uses` cap.
- Explain how server-side execution differs from the custom tools you implemented.
- Identify the block types in a search response and what each contains.
- Restrict searches to allowed domains for source quality.
- Render results and citations so users can verify claims.

## Search without building search

The weather example that opened this section required your code to call an external API. Web search removes even that work. It is a built-in, server-side tool: you declare it in the tools list, and when CLD judges that a question needs current or specialized information, Anthropic's infrastructure performs the search, feeds results back into the model's context, and CLD answers from them — all within a single API request from your side. No search API key, no retrieval code, no extra loop iterations in your application.

Contrast the three tool categories you have now seen:

- **Custom tools** — your schema, your implementation (the reminder project).
- **Anthropic-defined, client-executed tools** — Anthropic's schema, your implementation (the text editor).
- **Server tools** — Anthropic's schema and Anthropic's execution (web search).

Each step trades control for convenience. Web search sits at the convenient end: you give up choosing the search provider and inspecting raw retrieval, and in return current information is one schema stub away. One deployment note: server-tool availability can depend on platform and model, so confirm web search is supported for the model and Vertex configuration you run before designing around it.

## Enabling it

The schema is a stub like the text editor's — a versioned `type`, the `name`, and optional controls:

```python
web_search_schema = {
    "type": "web_search_20250305",
    "name": "web_search",
    "max_uses": 5,
}
```

Include it in the `tools` list on your request, alongside any custom tools. CLD decides when to search based on the question: ask about the latest developments in a fast-moving field, or current best practice on a training question, and it will search; ask something timeless and it may answer directly. That discretion is usually what you want — search costs time and money, and CLD is reasonably good at knowing when its training knowledge is insufficient or stale.

`max_uses` caps how many searches CLD may perform in a single turn. CLD sometimes follows up — refining a query after seeing first results — and the cap keeps that diligence bounded. Five is a sensible starting ceiling; raise it for research-style tasks, lower it for latency-sensitive ones. Remember that each search adds tokens to the context, so the cap is also a cost control.

## Reading the response

A search-enabled response contains richer block types than plain text. Knowing them lets you render the answer properly instead of flattening everything to a string:

- **Text blocks** — CLD's prose: what it is doing, and the final answer.
- **Server tool-use blocks** — the searches CLD actually ran, including the exact queries. Useful for transparency ("searched for …") and for debugging why an answer came out as it did.
- **Web search tool-result blocks** — the container for what a search returned.
- **Web search result blocks** — individual results inside that container, each with a title and URL.
- **Citation locations** — markers attached to CLD's statements pointing at the specific source text supporting them.

The citations are the feature to build around. CLD does not just absorb search results and paraphrase from memory; it ties claims to sources, so your UI can show *which* page backs *which* sentence. For any application where trust matters — research, support, analysis — that claim-to-source linkage is the difference between an answer users must take on faith and one they can check.

## Restricting domains

Unrestricted search returns whatever the web offers, quality included. The `allowed_domains` field limits results to sources you trust:

```python
web_search_schema = {
    "type": "web_search_20250305",
    "name": "web_search",
    "max_uses": 5,
    "allowed_domains": ["nih.gov"],
}
```

For a health or fitness question, restricting to a domain like `nih.gov` means CLD grounds its answer in government health research rather than content-farm blogs. The same pattern serves other domains: your own documentation site for product support, regulatory sources for compliance questions, a shortlist of journals for scientific topics. Domain restriction is a quality policy expressed in one field — use it whenever the cost of a bad source exceeds the cost of a narrower search. (The API also supports blocking domains; check the current documentation for the exact fields your version accepts.)

## Rendering for trust

The response structure is designed for a transparent reading experience. A typical rendering:

- Show the answer text as regular content.
- Present the search results as a reference list — titles and URLs — near the answer.
- Render citations inline, linked to their sources, so each claim is one click from its evidence.
- Optionally surface the queries CLD ran, so users see how the information was gathered.

This is not decoration. Search-backed answers ask users to trust material neither they nor CLD wrote; visible sources and citations are how that trust is earned and how errors get caught. If your interface strips the response down to plain text, you have thrown away the tool's main advantage over the model's unaided memory.

## Where this fits

Web search closes the section's arc. You began with a model that could only refuse questions about the present; you end with three ways to connect it to the world — tools you build, tools Anthropic defines for you to run, and tools Anthropic runs entirely. The reminder assistant, structured extraction, file editing, and cited web answers are all the same underlying pattern at different points on the control–convenience spectrum. Choosing where a given capability should sit on that spectrum is now a design decision you can make deliberately.

## Key takeaways

- Web search is a server tool: declare the stub, Anthropic executes searches within your request.
- `max_uses` bounds searches per turn — a latency and cost control.
- Responses carry text, server tool-use, result, and citation blocks; render citations inline and sources as references.
- `allowed_domains` enforces source quality, e.g. `nih.gov` for health questions.
- Verify server-tool availability for your model/platform combination before depending on it.

---

**Previous:** [Lesson 32: The Text Edit Tool](../32-the-text-edit-tool/README.md) · **Next:** [Lesson 34: Introducing Retrieval Augmented Generation](../34-introducing-rag/README.md) · [Back to Module 12 index](../../README.md)
